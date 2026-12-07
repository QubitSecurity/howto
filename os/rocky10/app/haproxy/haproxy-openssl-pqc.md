# Rocky Linux 10.3에 HAProxy 3.4.9 LTS와 OpenSSL 3.5.10 LTS 설치

이 매뉴얼은 Rocky Linux 10.3 x86_64에서 OpenSSL 3.5.10을 빌드하고, HAProxy 3.4.9에 정적으로 링크해 TLS 1.3의 하이브리드 키 교환 그룹 `X25519MLKEM768`을 사용하는 절차입니다. [Rocky Linux 릴리스](https://docs.rockylinux.org/releases/) · [HAProxy 3.4 릴리스](https://www.haproxy.org/download/3.4/src/) · [OpenSSL 3.5 릴리스](https://www.openssl-library.org/news/openssl-3.5-notes/)

| 구성 | 설치 위치 |
|---|---|
| OpenSSL CLI | `/opt/xwaf-pqc/openssl/3.5.10/bin/openssl` |
| OpenSSL 정적 라이브러리 | `/opt/xwaf-pqc/openssl/3.5.10/lib` |
| HAProxy | `/opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.10/sbin/haproxy` |
| 시험 리스너 | `127.0.0.1:18443` |
| 운영 설정과 unit | `/etc/xwaf-pqc/haproxy.cfg` · `/etc/systemd/system/haproxy-pqc.service` |

빌드와 루프백 검증은 일반 Bash에서 수행하고, 패키지와 `/opt` 산출물 설치에 `sudo`를 사용합니다. 안내된 명령의 경로 변수를 사용할 수 있도록 대상 서버에서는 같은 Bash 세션으로 진행합니다.

## 1. 설치 준비

### 1.1 서버 상태 확인과 기준값 저장

대상 서버에 SSH로 로그인합니다. 첫 접속이라면 서버 콘솔에서 확인한 호스트 키 지문을 SSH가 표시하는 값과 대조합니다. 기존 443 서비스와 시험용 18443 포트를 확인합니다.

```bash
cat /etc/rocky-release
uname -m
nproc
free -m
df -h /var/tmp /opt
getenforce
rpm -q openssl-libs
systemctl list-unit-files 'haproxy*' --no-pager
ss -H -ltn '( sport = :443 or sport = :18443 )'
```

신규 빌드 작업 디렉터리와 설치 경로를 지정합니다. 복구나 설치 후 대조에 사용할 배포판 라이브러리의 현재 값도 기록합니다.

```bash
WORK=$(mktemp -d /var/tmp/rocky10-pqc-build.XXXXXXXX)
INPUT="$HOME/rocky10-pqc-sources"
STAGE="$WORK/stage"
SSL_PREFIX=/opt/xwaf-pqc/openssl/3.5.10
HA_PREFIX=/opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.10
SSL="$SSL_PREFIX/bin/openssl"
HA="$HA_PREFIX/sbin/haproxy"
JOBS=2

rpm -q openssl-libs > "$WORK/os-openssl.rpm"
sha256sum /usr/lib64/libssl.so.3 /usr/lib64/libcrypto.so.3 > "$WORK/os-openssl.sha256"
printf '작업 및 검증 기록 %s\n' "$WORK"
```

### 1.2 빌드 의존성 설치

Rocky 10에서 HAProxy의 `USE_ZLIB=1`을 사용할 때는 `zlib-ng-compat-devel`을 설치합니다. OpenSSL에 필요한 `FindBin` 등 Perl 코어 모듈은 `perl-core`로 준비합니다. [Rocky 10 AppStream 패키지](https://dl.rockylinux.org/pub/rocky/10/AppStream/x86_64/os/Packages/z/) · [OpenSSL Perl 요구 사항](https://github.com/openssl/openssl/blob/openssl-3.5.10/NOTES-PERL.md)

```bash
BUILD_PKGS=(
    gcc make binutils tar gzip curl ca-certificates gnupg2
    pcre2-devel zlib-ng-compat-devel libxcrypt-devel perl-core
)
sudo dnf --setopt=install_weak_deps=False install "${BUILD_PKGS[@]}"
```

Rocky 미러 목록 조회가 시간 초과하고 서버의 기존 프록시로 공식 원본에 접속할 수 있다면, 아래 명령으로 설치합니다. 프록시 환경 변수는 이 명령에 전달되고, 저장소 주소 변경은 이 실행에만 적용됩니다. [Rocky BaseOS](https://dl.rockylinux.org/pub/rocky/10/BaseOS/x86_64/os/) · [Rocky AppStream](https://dl.rockylinux.org/pub/rocky/10/AppStream/x86_64/os/)

```bash
BASEOS=https://dl.rockylinux.org/pub/rocky/10/BaseOS/x86_64/os/
APPSTREAM=https://dl.rockylinux.org/pub/rocky/10/AppStream/x86_64/os/
PROXY_ENV=https_proxy,http_proxy,all_proxy,no_proxy,HTTPS_PROXY,HTTP_PROXY,ALL_PROXY,NO_PROXY

sudo --preserve-env="$PROXY_ENV" curl -fLsS --connect-timeout 5 --max-time 15 \
    -o /dev/null -w 'Rocky BaseOS HTTP %{http_code}\n' "$BASEOS/repodata/repomd.xml" &&
sudo --preserve-env="$PROXY_ENV" dnf \
    --disablerepo='*' --enablerepo=baseos,appstream \
    --setopt=baseos.mirrorlist= --setopt=baseos.metalink= --setopt=baseos.baseurl="$BASEOS" \
    --setopt=appstream.mirrorlist= --setopt=appstream.metalink= --setopt=appstream.baseurl="$APPSTREAM" \
    --setopt=baseos.gpgcheck=1 --setopt=appstream.gpgcheck=1 \
    --setopt=install_weak_deps=False install "${BUILD_PKGS[@]}"
```

설치 후 Perl의 구성·시험 모듈을 확인합니다.

```bash
perl -MFindBin -MTime::Piece -MIPC::Cmd -MTest::Harness -MTest::More \
    -e 'print "OpenSSL build modules OK\n"'
```

### 1.3 공식 소스 다운로드와 서명 검증

인터넷 접속이 가능한 Bash에서 파일을 받습니다. 대상 서버에서 직접 받기 어렵다면 준비 장비에서 내려받아 아래 파일 네 개를 검증된 SSH 연결로 대상 서버의 `$HOME/rocky10-pqc-sources/`에 복사합니다. 검증 명령은 대상 서버에서 실행합니다. [HAProxy 배포 파일](https://www.haproxy.org/download/3.4/src/) · [OpenSSL 3.5.10 배포 파일](https://github.com/openssl/openssl/releases/expanded_assets/openssl-3.5.10) · [OpenSSL 공식 서명 키](https://www.openssl-library.org/source/)

```bash
mkdir -p "$HOME/rocky10-pqc-sources"
(
    set -euo pipefail
    cd "$HOME/rocky10-pqc-sources"
    curl -fLO https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
    curl -fLO https://github.com/openssl/openssl/releases/download/openssl-3.5.10/openssl-3.5.10.tar.gz
    curl -fLO https://github.com/openssl/openssl/releases/download/openssl-3.5.10/openssl-3.5.10.tar.gz.asc
    curl -fLO https://www.openssl-library.org/source/pubkeys.asc
)
```

```bash
(
    set -euo pipefail
    cd "$INPUT"
    sha256sum -c <<'CHECKSUMS'
896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320  haproxy-3.4.9.tar.gz
809c73022dfbda5dc7c6c6908cb838d59cbbace61c02f4e6b5cbf0b3c456ca03  openssl-3.5.10.tar.gz
CHECKSUMS
    keyring=$(mktemp -d "$WORK/pgp.XXXXXXXX")
    gpg --batch --homedir "$keyring" --import pubkeys.asc
    gpg --batch --homedir "$keyring" --no-auto-key-retrieve --status-fd 1 \
        --verify openssl-3.5.10.tar.gz.asc openssl-3.5.10.tar.gz > "$WORK/pgp-status.log"
    awk '$2=="VALIDSIG" && ($3=="B146647E45A7B33947AB226B2A2C87D161692D40" || $NF=="B146647E45A7B33947AB226B2A2C87D161692D40") {found=1} END {exit !found}' \
        "$WORK/pgp-status.log"
    touch "$WORK/sources-verified"
)
```

## 2. 소스 빌드와 설치 파일 준비

### 2.1 OpenSSL 3.5.10 컴파일

`no-shared`로 `libssl.a`와 `libcrypto.a`를 생성합니다. 배포판 OpenSSL 라이브러리 경로와 별도의 `/opt` 설치 경로를 지정합니다. [OpenSSL 3.5.10 빌드 문서](https://github.com/openssl/openssl/blob/openssl-3.5.10/INSTALL.md)

```bash
(
    set -euo pipefail
    test -f "$WORK/sources-verified"
    tar -C "$WORK" -xzf "$INPUT/openssl-3.5.10.tar.gz"
    cd "$WORK/openssl-3.5.10"
    ./Configure no-shared --prefix="$SSL_PREFIX" \
        --openssldir="$SSL_PREFIX/ssl" --libdir=lib
    make -j "$JOBS"
)
```

### 2.2 OpenSSL 시험과 IPv6 비활성 서버의 확인 절차

아래에서 먼저 전체 시험을 실행합니다. 서버가 `ipv6.disable=1`로 부팅돼 IPv6 UDP 소켓을 만들 수 없는 경우, `04-test_bio_dgram.t` 한 파일에서만 실패했는지 확인합니다. 그 조건에서 해당 시험의 IPv4 반복 1과 3을 다시 실행합니다. 이 경우 전체 시험의 실패 로그와 IPv4 재시험 결과를 함께 보존합니다. 다른 항목이 실패하면 해당 원인을 해결한 후 다음 절로 진행합니다. [OpenSSL 시험 안내](https://github.com/openssl/openssl/blob/openssl-3.5.10/test/README.md)

```bash
(
    set -euo pipefail
    cd "$WORK/openssl-3.5.10"
    if HARNESS_JOBS="$JOBS" make test > "$WORK/openssl-test.log" 2>&1; then
        printf 'full-suite-pass\n' > "$WORK/openssl-test-result"
    else
        tail -n 22 "$WORK/openssl-test.log"
        mapfile -t failures < <(sed -n '/^Test Summary Report/,$p' "$WORK/openssl-test.log" | grep 'Wstat:')
        test "${#failures[@]}" -eq 1
        grep -Fq '04-test_bio_dgram.t' <<< "${failures[0]}"
        grep -qE '(^| )ipv6\.disable=1( |$)' /proc/cmdline
        grep -Fq 'Address family not supported by protocol' "$WORK/openssl-test.log"
        for iteration in 1 3; do
            ./test/bio_dgram_test -iter "$iteration" | tee "$WORK/bio-dgram-ipv4-$iteration.log"
        done
        printf 'ipv4-udp-retest-pass; IPv6 unavailable with ipv6.disable=1\n' > "$WORK/openssl-test-result"
    fi
    cat "$WORK/openssl-test-result"
)
```

### 2.3 HAProxy 3.4.9 정적 링크 빌드

OpenSSL 시험 기록을 확인하고 `DESTDIR`에 설치 파일을 준비합니다. HAProxy는 이 작업 디렉터리의 OpenSSL 헤더와 정적 아카이브를 사용합니다. 관리자 권한은 3절의 산출물 복사에 사용합니다. [HAProxy 빌드 문서](https://github.com/haproxy/haproxy/blob/v3.4.9/INSTALL)

```bash
(
    set -euo pipefail
    test -s "$WORK/openssl-test-result"
    cd "$WORK/openssl-3.5.10"
    make DESTDIR="$STAGE" install_sw install_ssldirs
    test -s "$STAGE$SSL_PREFIX/lib/libssl.a"
    test -s "$STAGE$SSL_PREFIX/lib/libcrypto.a"
    test -z "$(find "$STAGE$SSL_PREFIX/lib" -maxdepth 1 \( -name 'libssl.so*' -o -name 'libcrypto.so*' \) -print -quit)"
    OPENSSL_CONF="$STAGE$SSL_PREFIX/ssl/openssl.cnf" \
        "$STAGE$SSL" list -tls1_3 -tls-groups | grep -w X25519MLKEM768

    tar -C "$WORK" -xzf "$INPUT/haproxy-3.4.9.tar.gz"
    cd "$WORK/haproxy-3.4.9"
    HA_BUILD=(TARGET=linux-glibc USE_OPENSSL=1 USE_PCRE2=1 USE_PCRE2_JIT=1 USE_ZLIB=1
        SSL_INC="$STAGE$SSL_PREFIX/include" SSL_LIB="$STAGE$SSL_PREFIX/lib")
    make -j "$JOBS" "${HA_BUILD[@]}"
    make "${HA_BUILD[@]}" PREFIX="$HA_PREFIX" DESTDIR="$STAGE" install

    "$STAGE$HA" -vv > "$WORK/haproxy-version.log"
    grep -E '^HAProxy version 3\.4\.9' "$WORK/haproxy-version.log"
    grep -E '^Built with (SSL library|OpenSSL) version.*OpenSSL 3\.5\.10' "$WORK/haproxy-version.log"
    grep -E '^Running on (SSL library|OpenSSL) version.*OpenSSL 3\.5\.10' "$WORK/haproxy-version.log"
    readelf -d "$STAGE$HA" > "$WORK/haproxy-dynamic.log"
    if grep -Eq 'NEEDED.*lib(ssl|crypto)\.so' "$WORK/haproxy-dynamic.log"; then
        echo 'OpenSSL이 동적으로 링크되어 설치를 중단합니다.' >&2
        exit 1
    fi

    tar -C "$STAGE" -czf "$WORK/verified-stage.tar.gz" \
        opt/xwaf-pqc/openssl/3.5.10 opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.10
    sha256sum "$WORK/verified-stage.tar.gz" > "$WORK/verified-stage.sha256"
)
```

## 3. 버전별 경로에 설치

아래 절차는 신규 버전 경로에만 설치합니다. 대상 경로가 이미 있으면 설치가 중단됩니다. 기존 설치본의 버전과 체크섬을 확인한 뒤, 버전이 같으면 검증 절차를 실행합니다.

```bash
(
    set -euo pipefail
    sha256sum -c "$WORK/verified-stage.sha256"
    archive_hash=$(awk 'NR==1 {print $1}' "$WORK/verified-stage.sha256")

    sudo bash -s -- "$WORK/verified-stage.tar.gz" "$archive_hash" <<'ROOT'
set -euo pipefail
umask 077
archive=$1
expected=$2
ssl_prefix=/opt/xwaf-pqc/openssl/3.5.10
ha_prefix=/opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.10
[[ "$expected" =~ ^[0-9a-f]{64}$ ]]
for base in /opt /opt/xwaf-pqc /opt/xwaf-pqc/openssl /opt/xwaf-pqc/haproxy; do
    test ! -L "$base"
    if [ -e "$base" ]; then
        test -d "$base"
        test "$(stat -c %u -- "$base")" = 0
        mode=$(stat -c %a -- "$base")
        (( (8#$mode & 8#022) == 0 ))
    else
        install -d -m 0755 "$base"
    fi
done
for prefix in "$ssl_prefix" "$ha_prefix"; do
    test ! -e "$prefix"
    test ! -L "$prefix"
done

root_stage=$(mktemp -d /opt/xwaf-pqc/.install-3510.XXXXXXXX)
trap 'rm -rf -- "$root_stage"' EXIT
install -m 0600 -- "$archive" "$root_stage/bundle.tar.gz"
printf '%s  %s\n' "$expected" "$root_stage/bundle.tar.gz" | sha256sum -c -
mkdir "$root_stage/files"
tar -xzf "$root_stage/bundle.tar.gz" -C "$root_stage/files" --no-same-owner --no-same-permissions
tsget="$root_stage/files$ssl_prefix/ssl/misc/tsget"
test -L "$tsget"
test "$(readlink -- "$tsget")" = tsget.pl
test -f "$tsget.pl"
test ! -L "$tsget.pl"
test -z "$(find "$root_stage/files" ! -type f ! -type d ! -path "$tsget" -print -quit)"

for prefix in "$ssl_prefix" "$ha_prefix"; do
    staged="$root_stage/files$prefix"
    chmod -R go-w,go+rX -- "$staged"
    mv -T -n -- "$staged" "$prefix"
    test ! -e "$staged"
done
chmod 0700 -- "$ssl_prefix/ssl/private"
restorecon -R "$ssl_prefix" "$ha_prefix"
ROOT

    cmp "$STAGE$SSL" "$SSL"
    cmp "$STAGE$HA" "$HA"
    "$SSL" version
    "$HA" -vv | grep -E '^HAProxy version|^(Built with|Running on) SSL library version'
    sha256sum -c "$WORK/os-openssl.sha256"
)
```

`Built with SSL library version`과 `Running on SSL library version`이 모두 `OpenSSL 3.5.10`인지 확인합니다. 서버에서 패키지가 동시에 갱신된 경우에는 기준값과 다른 파일을 먼저 확인합니다.

## 4. 설치본으로 PQC 협상 검증

아래 명령은 임시 시험 인증서와 TLS 리스너를 만듭니다. 시험이 끝나면 리스너를 내리고 개인키가 포함된 시험 파일을 정리합니다. 설치본으로 직접 인증서 검증, TLS 1.3, `X25519MLKEM768`, HTTP 200을 확인합니다. [HAProxy TLS 그룹 설정](https://docs.haproxy.org/3.4/configuration.html#5.1-curves) · [OpenSSL s_client](https://docs.openssl.org/3.5/man1/openssl-s_client/)

```bash
(
    set -euo pipefail
    umask 077
    test -z "$(ss -H -ltn 'sport = :18443')"
    canary=$(mktemp -d "$WORK/loopback.XXXXXXXX")
    name=pqc-canary.invalid
    pid=
    cleanup() {
        if [ -n "$pid" ]; then
            kill "$pid" 2>/dev/null || true
            wait "$pid" 2>/dev/null || true
            pid=
        fi
        rm -f -- "$canary/key.pem" "$canary/site.pem"
    }
    trap cleanup EXIT

    "$SSL" req -x509 -newkey rsa:3072 -noenc -sha256 -days 1 \
        -subj "/CN=$name" -addext "subjectAltName=DNS:$name" \
        -keyout "$canary/key.pem" -out "$canary/cert.pem"
    cat "$canary/cert.pem" "$canary/key.pem" > "$canary/site.pem"
    cat > "$canary/haproxy.cfg" <<EOF
global
    maxconn 32
defaults
    mode http
    timeout connect 5s
    timeout client 10s
    timeout server 10s
frontend pqc_canary
    bind 127.0.0.1:18443 ssl crt $canary/site.pem ssl-min-ver TLSv1.3 ssl-max-ver TLSv1.3 curves X25519MLKEM768 alpn http/1.1
    http-request return status 200 content-type text/plain string "pqc-rocky10-ok"
EOF

    "$HA" -c -f "$canary/haproxy.cfg"
    "$HA" -db -f "$canary/haproxy.cfg" > "$canary/server.log" 2>&1 &
    pid=$!
    for attempt in 1 2 3 4 5; do
        kill -0 "$pid"
        if [ -n "$(ss -H -ltn 'sport = :18443')" ]; then break; fi
        sleep 1
    done
    test -n "$(ss -H -ltn 'sport = :18443')"

    conn=(-connect 127.0.0.1:18443 -servername "$name" -CAfile "$canary/cert.pem" -verify_return_error -brief)
    printf 'GET / HTTP/1.1\r\nHost: pqc-canary.invalid\r\nConnection: close\r\n\r\n' |
        timeout 15 "$SSL" s_client "${conn[@]}" -tls1_3 -groups X25519MLKEM768 \
            -verify_hostname "$name" -ign_eof -ignore_unexpected_eof > "$canary/https.log" 2>&1
    for expected in 'Protocol version: TLSv1.3' 'Verification: OK' \
        'Negotiated TLS1.3 group: X25519MLKEM768' 'HTTP/1.1 200' 'pqc-rocky10-ok'; do
        grep -Fm1 "$expected" "$canary/https.log"
    done

    reject() {
        local label=$1 expected=$2 status=0
        shift 2
        timeout 10 "$SSL" s_client "${conn[@]}" "$@" </dev/null > "$canary/$label.log" 2>&1 || status=$?
        test "$status" -gt 0
        test "$status" -ne 124
        grep -Eim1 "$expected" "$canary/$label.log"
    }
    reject x25519-only 'handshake failure' -tls1_3 -groups X25519 -verify_hostname "$name"
    reject tls12 'protocol version' -tls1_2 -groups X25519 -verify_hostname "$name"
    reject wrong-name 'hostname mismatch' -tls1_3 -groups X25519MLKEM768 -verify_hostname incorrect.invalid
    cleanup
    trap - EXIT
    test -z "$(ss -H -ltn 'sport = :18443')"
    printf '루프백 시험 기록 %s\n' "$canary"
)
```

## 5. 운영 service 등록

운영 주소, 도메인, 인증서 PEM과 백엔드가 준비됐을 때 진행합니다. `/etc/xwaf-pqc/haproxy.cfg`의 운영 `bind`에는 확정한 주소·포트와 PEM을 사용합니다. 운영 HAProxy가 TLS 1.3과 하이브리드 그룹만 허용해야 하는 경우, 4절과 같은 `ssl-min-ver TLSv1.3 ssl-max-ver TLSv1.3 curves X25519MLKEM768` 옵션을 붙입니다.

`/etc/systemd/system/haproxy-pqc.service`를 작성합니다. HAProxy 설정에 권한을 낮출 worker 계정을 지정할 경우 해당 사용자와 그룹이 대상 서버에 있어야 합니다. [HAProxy systemd 실행 방식](https://docs.haproxy.org/3.4/management.html)

```ini
[Unit]
Description=HAProxy PQC
Wants=network-online.target
After=network-online.target

[Service]
Type=notify
RuntimeDirectory=haproxy-pqc
ExecStartPre=/opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.10/sbin/haproxy -c -f /etc/xwaf-pqc/haproxy.cfg
ExecStart=/opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.10/sbin/haproxy -Ws -f /etc/xwaf-pqc/haproxy.cfg -p /run/haproxy-pqc/haproxy.pid
ExecReload=/opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.10/sbin/haproxy -c -f /etc/xwaf-pqc/haproxy.cfg
ExecReload=/bin/kill -USR2 $MAINPID
KillMode=mixed
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

운영 기동을 진행할 때는 설정 검증, 기동, 부팅 자동 시작 순서로 실행합니다. 실제 요청을 보내 운영 주소의 TLS 협상, 인증서와 HTTP 응답도 확인합니다.

```bash
sudo "$HA" -c -f /etc/xwaf-pqc/haproxy.cfg &&
sudo systemd-analyze verify /etc/systemd/system/haproxy-pqc.service &&
sudo systemctl daemon-reload &&
sudo systemctl start haproxy-pqc.service &&
systemctl is-active haproxy-pqc.service &&
sudo systemctl enable haproxy-pqc.service &&
systemctl is-enabled haproxy-pqc.service
```

버전 교체 전에는 기존 unit과 설정을 백업합니다. 새 바이너리와 설정을 검증한 뒤 unit의 세 HAProxy 경로를 함께 변경합니다. 복구할 때는 이전 unit과 바이너리 경로를 복원하고 `systemctl daemon-reload`를 실행합니다. 변경 전 서비스가 실행 중이었다면 점검 시간에 재시작하고 운영 TLS를 재검증합니다.

## 6. 2026-12-07 실측 기록

| 항목 | Rocky Linux 10.3 대상에서 확인한 결과 |
|---|---|
| 대상 | `172010024-haproxy` · `172.16.10.24` · x86_64 |
| 빌드 환경 | Rocky 공식 원본 저장소와 기존 프록시로 의존성 설치. `perl-core`에서 `FindBin`을 확보했고 `zlib-ng-compat-devel`을 사용했습니다. |
| OpenSSL 시험 | 349개 파일, 총 4,053개 시험을 실행했습니다. `ipv6.disable=1` 환경에서 `04-test_bio_dgram.t`의 IPv6 반복만 실패했습니다. IPv4 반복 1과 3은 개별 재시험에 통과했습니다. |
| 설치본 | HAProxy 3.4.9가 OpenSSL 3.5.10으로 정적 링크됐습니다. 시스템 `openssl-libs-3.5.9-1.el10_3`의 SSL·crypto 라이브러리 SHA-256이 설치 전과 일치했습니다. |
| PQC | `127.0.0.1:18443`에서 TLS 1.3, `X25519MLKEM768`, `Verification: OK`, HTTP 200을 확인했습니다. X25519 단독, TLS 1.2, 잘못된 호스트 이름은 거절됐습니다. |
| 종료 상태 | 시험 포트가 해제됐고 SELinux는 `Enforcing`이었습니다. 운영 443과 부팅 자동 시작은 5절의 설정 적용 단계입니다. |
| 작업 기록 | `/var/tmp/rocky10-pqc-build.AJGKL9Um/` |

구성과 운영 검증 형식은 [기존 Rocky 8 매뉴얼](./haproxy-openssl-pqc.md)을 참조했습니다.
