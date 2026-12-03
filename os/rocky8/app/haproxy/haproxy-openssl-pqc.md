# Rocky Linux 8에서 HAProxy 3.4 LTS + OpenSSL 3.5 LTS 설치

이 매뉴얼은 Rocky Linux 8.10 x86_64에서 HAProxy 3.4.9에 OpenSSL 3.5.10를 정적으로 링크하고, 수신 연결을 TLS 1.3 및 `X25519MLKEM768`로 제한하는 절차입니다. `X25519MLKEM768`은 X25519와 ML-KEM-768을 결합한 하이브리드 키 교환 그룹입니다. 버전 기준일은 2026-12-04입니다. [HAProxy 3.4 배포](https://www.haproxy.org/download/3.4/src/) · [OpenSSL 3.5 LTS 배포](https://www.openssl-library.org/source/) · [샘플 매뉴얼](https://github.com/QubitSecurity/howto/tree/main/os/rocky8/app/haproxy)

기존 OpenSSL 3.5.9 운영 설치의 갱신은 **8절**부터 진행합니다. 7절에는 기존 설치의 실측 결과를 기록했습니다.

| 구성 | 경로 |
|---|---|
| OpenSSL CLI | `/opt/xwaf-pqc/openssl/3.5.10/bin/openssl` |
| OpenSSL 정적 라이브러리 | `/opt/xwaf-pqc/openssl/3.5.10/lib` |
| HAProxy 바이너리 | `/opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.10/sbin/haproxy` |
| 시험 endpoint | `127.0.0.1:18443` |
| 운영 endpoint | `blog.plura.io:443` · 바인드 및 원본 접속 주소 확인은 5.1 참조 |
| 운영 설정·unit | `/etc/xwaf-pqc/haproxy.cfg` · `/etc/systemd/system/haproxy-pqc.service` |
| 서비스 계정 | `haproxy-pqc` |

## 1. 다운로드 및 준비

### 1.1 서버 상태 확인과 백업

대상에 SSH로 접속한 Bash에서 진행합니다. 이 장비의 접속 명령은 `ssh -p 22 -o StrictHostKeyChecking=yes sysadmin@10.100.10.138`입니다. 설치 전 OS OpenSSL, 실행 중인 리스너, 기존 HAProxy 설정 및 systemd unit을 확인합니다. 이미 리스너가 있으면 바인드 주소와 포트를 대조합니다.

```bash
cat /etc/rocky-release
uname -m
/usr/bin/openssl version
rpm -q openssl openssl-libs
systemctl list-unit-files 'haproxy*'
sudo ss -ltnp
getenforce
cat /proc/sys/crypto/fips_enabled

STAMP=$(date -u +%Y%m%dT%H%M%SZ)
BACKUP=/var/backups/xwaf-pqc/$STAMP
sudo install -d -m 0700 "$BACKUP"
sha256sum /usr/bin/openssl /usr/lib64/libssl.so.1.1 /usr/lib64/libcrypto.so.1.1 |
    sudo tee "$BACKUP/os-openssl.sha256"
rpm -q openssl openssl-libs | sudo tee "$BACKUP/os-openssl-rpm.txt"
sudo ss -ltnp | sudo tee "$BACKUP/listeners.txt"
for p in /etc/haproxy /etc/xwaf-pqc /etc/systemd/system/haproxy-pqc.service /etc/firewalld; do
    if sudo test -e "$p"; then sudo cp -a --parents -- "$p" "$BACKUP"; fi
done
if systemctl is-active --quiet firewalld; then
    sudo firewall-cmd --list-all-zones | sudo tee "$BACKUP/firewalld.txt"
fi
```

### 1.2 빌드 의존성 설치

Rocky Linux 8 BaseOS와 AppStream에서 아래 패키지와 해결된 의존성을 준비합니다. OpenSSL 설정에는 Rocky 8에서 별도 패키지인 `Time::Piece`가 필요합니다. 다음 명령으로 빌드에 필요한 Perl 모듈이 현재 스트림에서 로드되는지 확인합니다. [OpenSSL Perl 요구 사항](https://github.com/openssl/openssl/blob/openssl-3.5.10/NOTES-PERL.md) · [Rocky AppStream 패키지](https://dl.rockylinux.org/pub/rocky/8/AppStream/x86_64/os/Packages/p/)

인터넷 연결이 있는 Rocky 8 서버에서는 해당 저장소를 사용합니다.

```bash
sudo dnf install gcc make binutils tar gzip curl ca-certificates gnupg2 pcre2-devel zlib-devel \
    perl-interpreter perl-Time-Piece perl-IPC-Cmd perl-Test-Harness perl-Test-Simple
perl -MTime::Piece -MIPC::Cmd -MTest::Harness -MTest::More -e 'print "Perl modules OK\n"'
```

네트워크에 연결된 동일 아키텍처·Rocky 8 버전·Perl 스트림의 준비 장비에서 오프라인 RPM을 수집합니다. `dnf-plugins-core`는 준비 장비에 설치합니다. 현재 대상의 패키지 버전을 유지할 수 있도록 대상에서 설치 트랜잭션을 먼저 확인합니다.

```bash
sudo dnf install dnf-plugins-core
mkdir -p "$HOME/xwaf-pqc-input/rpms"
cd "$HOME/xwaf-pqc-input/rpms"
dnf download --resolve --alldeps --arch=x86_64,noarch \
    gcc make binutils tar gzip curl ca-certificates gnupg2 pcre2-devel zlib-devel \
    perl-interpreter perl-Time-Piece perl-IPC-Cmd perl-Test-Harness perl-Test-Simple
sha256sum ./*.rpm > SHA256SUMS
```

RPM과 체크섬을 SSH로 전송한 뒤 대상 서버에서 실행합니다. 지원하는 공식 키는 Rocky 배포 문서의 지문으로 확인합니다. 미리 보기에서 배포판 OpenSSL이나 Perl 스트림 등 기존 패키지의 교체가 예정되면 대상 서버와 일치하는 패키지 버전을 다시 확보합니다. [Rocky GPG 키](https://rockylinux.org/resources/gpg-key-info) · [DNF download 명령](https://dnf-plugins-core.readthedocs.io/en/latest/download.html)

`--assumeno`는 트랜잭션을 표시하고 취소합니다. 목록을 확인한 뒤 다음 명령으로 테스트 트랜잭션을 수행합니다.

```bash
cd "$HOME/xwaf-pqc-input/rpms"
sha256sum -c SHA256SUMS
rpm -Kv ./*.rpm
sudo dnf -C --disablerepo='*' --setopt=localpkg_gpgcheck=1 \
    --setopt=install_weak_deps=False --assumeno install ./*.rpm
sudo dnf -C --disablerepo='*' --setopt=localpkg_gpgcheck=1 \
    --setopt=install_weak_deps=False --setopt=tsflags=test install ./*.rpm
sudo dnf -C --disablerepo='*' --setopt=localpkg_gpgcheck=1 \
    --setopt=install_weak_deps=False install ./*.rpm
perl -MTime::Piece -MIPC::Cmd -MTest::Harness -MTest::More -e 'print "Perl modules OK\n"'
```

이 장비에서 누락된 `perl(Time::Piece)`의 제공자는 `perl-Time-Piece-1.31-423.el8_10.1.x86_64.rpm`입니다. 대상 Rocky 메타데이터의 SHA-256 값은 `b206bbf430f78a565b1d956927338b928814da3a39241410c53acde5981772e3`입니다. `Can't locate Time/Piece.pm`이 출력되면 위의 모듈 로드 검사를 먼저 통과시킨 뒤 OpenSSL 설정을 다시 실행합니다. [Rocky 공식 RPM](https://dl.rockylinux.org/pub/rocky/8/AppStream/x86_64/os/Packages/p/perl-Time-Piece-1.31-423.el8_10.1.x86_64.rpm)

다른 빌드 의존성이 이미 설치된 대상에서는 RPM이 있는 디렉터리에서 이 패키지만 확인하고 추가합니다. `rpm -Kv` 출력에는 `key ID 6d745a60: OK`가 있어야 합니다.

```bash
TIME_RPM=perl-Time-Piece-1.31-423.el8_10.1.x86_64.rpm
printf '%s  %s\n' b206bbf430f78a565b1d956927338b928814da3a39241410c53acde5981772e3 "$TIME_RPM" |
    sha256sum -c -
rpm -Kv "$TIME_RPM"
sudo dnf -C --disablerepo='*' --setopt=localpkg_gpgcheck=1 --setopt=tsflags=test install "./$TIME_RPM"
sudo dnf -C --disablerepo='*' --setopt=localpkg_gpgcheck=1 install "./$TIME_RPM"
perl -MTime::Piece -e 'print "$Time::Piece::VERSION\n"'
```

### 1.3 소스 다운로드와 서명 검증

인터넷에 연결된 준비 장비에서 소스와 OpenSSL 서명, 공식 키를 다운로드합니다. 대상 서버에 직접 다운로드할 수 없는 경우 `xwaf-pqc-input` 디렉터리 전체를 SSH로 전송합니다. 체크섬과 서명은 대상에서도 확인합니다. [HAProxy 배포](https://www.haproxy.org/download/3.4/src/) · [OpenSSL 3.5.10 릴리스](https://github.com/openssl/openssl/releases/tag/openssl-3.5.10) · [OpenSSL 공식 서명 키](https://www.openssl-library.org/source/)

```bash
mkdir -p "$HOME/xwaf-pqc-input"
cd "$HOME/xwaf-pqc-input"
curl -fLO https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
curl -fLO https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz.sha256
curl -fLO https://github.com/openssl/openssl/releases/download/openssl-3.5.10/openssl-3.5.10.tar.gz
curl -fLO https://github.com/openssl/openssl/releases/download/openssl-3.5.10/openssl-3.5.10.tar.gz.asc
curl -fLO https://www.openssl-library.org/source/pubkeys.asc
```

준비 장비에서 이 장비로 파일을 옮길 때는 다음과 같이 전송합니다. 대상에 이미 같은 파일이 있으면 별도 입력 디렉터리를 사용하고 이후 `INPUT` 경로도 맞춥니다.

```bash
scp -P 22 -o StrictHostKeyChecking=yes -r "$HOME/xwaf-pqc-input" sysadmin@10.100.10.138:
```

대상 서버에서 체크섬, 서명 및 키 지문을 확인합니다. OpenSSL `VALIDSIG`의 기본 키 지문은 `B146647E45A7B33947AB226B2A2C87D161692D40`입니다. 마지막 검증 완료 메시지가 나온 뒤 2절로 진행합니다.

```bash
(
    set -euo pipefail
    cd "$HOME/xwaf-pqc-input"
    sha256sum -c haproxy-3.4.9.tar.gz.sha256
    sha256sum -c <<'EOF'
896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320  haproxy-3.4.9.tar.gz
809c73022dfbda5dc7c6c6908cb838d59cbbace61c02f4e6b5cbf0b3c456ca03  openssl-3.5.10.tar.gz
EOF
    KEYRING=$(mktemp -d)
    gpg --homedir "$KEYRING" --batch --import pubkeys.asc
    gpg --homedir "$KEYRING" --batch --no-auto-key-retrieve --status-fd 1 --verify \
        openssl-3.5.10.tar.gz.asc openssl-3.5.10.tar.gz > "$KEYRING/verify.status"
    awk '$2=="VALIDSIG" && $NF=="B146647E45A7B33947AB226B2A2C87D161692D40" { print; ok=1 }
         END { exit !ok }' "$KEYRING/verify.status"
    echo '소스 체크섬 및 OpenSSL 서명 검증 완료'
)
```

## 2. 설치

### 2.1 OpenSSL 3.5.10

일반 계정에서 빌드와 테스트를 진행합니다. `make test`를 통과한 산출물을 `DESTDIR`에 준비합니다. `no-shared`는 HAProxy 링크에 사용될 `libssl.a`와 `libcrypto.a`를 생성합니다. [OpenSSL 빌드 매뉴얼](https://github.com/openssl/openssl/blob/openssl-3.5.10/INSTALL.md)

```bash
INPUT="$HOME/xwaf-pqc-input"
WORK=$(mktemp -d /var/tmp/xwaf-pqc-build.XXXXXX)
STAGE="$WORK/stage"
SSL_PREFIX=/opt/xwaf-pqc/openssl/3.5.10
HA_PREFIX=/opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.10
SSL="$SSL_PREFIX/bin/openssl"
HA="$HA_PREFIX/sbin/haproxy"

(
    set -euo pipefail
    tar -C "$WORK" -xzf "$INPUT/openssl-3.5.10.tar.gz"
    cd "$WORK/openssl-3.5.10"
    ./Configure no-shared --prefix="$SSL_PREFIX" \
        --openssldir="$SSL_PREFIX/ssl" --libdir=lib
    make -j 2
    HARNESS_JOBS=2 make test
    make DESTDIR="$STAGE" install_sw install_ssldirs
    export OPENSSL_CONF="$STAGE$SSL_PREFIX/ssl/openssl.cnf"
    "$STAGE$SSL" version
    "$STAGE$SSL" list -tls1_3 -tls-groups | grep -F X25519MLKEM768
    ls -l "$STAGE$SSL_PREFIX/lib/libssl.a" "$STAGE$SSL_PREFIX/lib/libcrypto.a"
    test -z "$(find "$STAGE$SSL_PREFIX/lib" -maxdepth 1 \( -name 'libssl.so*' -o -name 'libcrypto.so*' \) -print -quit)"
)
```

임시 경로의 OpenSSL로 시험 인증서를 발급하려면 `OPENSSL_CONF="$STAGE$SSL_PREFIX/ssl/openssl.cnf"`를 해당 명령에 지정합니다.

### 2.2 HAProxy 3.4.9

같은 Bash에서 준비해 둔 OpenSSL 헤더와 정적 아카이브를 사용해 HAProxy를 빌드합니다. 관리자 권한은 검증이 끝난 두 산출물을 버전별 경로에 복사할 때 사용합니다. [HAProxy 공식 소스](https://www.haproxy.org/download/3.4/src/) · [HAProxy 빌드 옵션](https://github.com/haproxy/haproxy/blob/master/INSTALL)

```bash
(
    set -euo pipefail
    tar -C "$WORK" -xzf "$INPUT/haproxy-3.4.9.tar.gz"
    cd "$WORK/haproxy-3.4.9"
    HA_BUILD=( TARGET=linux-glibc USE_OPENSSL=1 USE_PCRE2=1 USE_PCRE2_JIT=1 USE_ZLIB=1
               SSL_INC="$STAGE$SSL_PREFIX/include" SSL_LIB="$STAGE$SSL_PREFIX/lib" )
    make -j 2 "${HA_BUILD[@]}"
    make "${HA_BUILD[@]}" PREFIX="$HA_PREFIX" DESTDIR="$STAGE" install
    "$STAGE$HA" -vv
    readelf -d "$STAGE$HA" | grep NEEDED
    ldd "$STAGE$HA"
)
```

`haproxy -vv`에서 HAProxy `3.4.9`와 `Built with SSL library version` 및 `Running on SSL library version` 두 항목의 `OpenSSL 3.5.10`을 확인합니다. `readelf`와 `ldd` 결과에 `libssl.so` 및 `libcrypto.so` 항목이 없어야 하고 `ldd`의 모든 동적 의존성 경로가 해석되어야 합니다.

같은 Bash에서 두 산출물을 설치합니다. 동일한 버전 경로가 이미 있으면 설치 명령이 멈춥니다. 8.1에서 기존 설치의 버전과 unit 경로를 확인합니다.

```bash
(
    set -euo pipefail
    test -x "$STAGE$SSL"
    test -x "$STAGE$HA"
    for prefix in "$SSL_PREFIX" "$HA_PREFIX"; do
        sudo test ! -e "$prefix"
        sudo test ! -L "$prefix"
    done
    sudo install -d -m 0755 -- "$(dirname "$SSL_PREFIX")" "$(dirname "$HA_PREFIX")"
    sudo cp -a --no-preserve=ownership -- "$STAGE$SSL_PREFIX" "$SSL_PREFIX"
    sudo cp -a --no-preserve=ownership -- "$STAGE$HA_PREFIX" "$HA_PREFIX"
    sudo chmod -R go-w,go+rX -- "$SSL_PREFIX" "$HA_PREFIX"
    sudo restorecon -R "$SSL_PREFIX" "$HA_PREFIX"
    cmp "$STAGE$SSL" "$SSL"
    cmp "$STAGE$HA" "$HA"
    sudo sha256sum -c "$BACKUP/os-openssl.sha256"
)
```

## 3. 루프백 서비스 구성

### 3.1 서비스 계정과 시험 인증서

SSH로 접속한 서버에서 `127.0.0.1:18443`이 비어 있는지 확인합니다. 아래 절차는 신규 시험 구성용입니다. 같은 경로의 시험 인증서나 unit이 있으면 먼저 내용을 확인해 재사용 또는 백업합니다.

```bash
sudo ss -H -ltn 'sport = :18443'
getent group haproxy-pqc || sudo groupadd -r haproxy-pqc
getent passwd haproxy-pqc || sudo useradd -r -M -g haproxy-pqc -s /sbin/nologin haproxy-pqc
CERT_DIR=/etc/xwaf-pqc/canary
sudo install -d -m 0700 -o root -g root "$CERT_DIR"
sudo "$SSL" req -x509 -newkey rsa:3072 -noenc -sha256 -days 2 \
    -subj '/CN=pqc-canary.invalid' -addext 'subjectAltName=DNS:pqc-canary.invalid' \
    -keyout "$CERT_DIR/key.pem" -out "$CERT_DIR/cert.pem"
sudo sh -c 'umask 077; cat "$1/cert.pem" "$1/key.pem" > "$1/site.pem"' sh "$CERT_DIR"
sudo chmod 0600 "$CERT_DIR/key.pem" "$CERT_DIR/site.pem"
```

### 3.2 HAProxy 설정

`/etc/xwaf-pqc/canary/haproxy.cfg`를 아래 내용으로 작성합니다. `curves`에 허용 그룹 하나만 지정합니다. 로그에는 연결마다 실제 TLS 버전과 협상 그룹이 기록됩니다. [HAProxy 3.4 bind 설정](https://docs.haproxy.org/3.4/configuration.html#5.1-curves) · [TLS 그룹 로그 필드](https://docs.haproxy.org/3.4/configuration.html#7.3.4-ssl_fc_curve)

```haproxy
global
    log stdout format raw local0
    user haproxy-pqc
    group haproxy-pqc

defaults
    mode http
    log global
    timeout connect 5s
    timeout client 30s
    timeout server 30s
    timeout http-request 10s
    log-format "src=%ci:%cp frontend=%ft status=%ST tls=%[ssl_fc_protocol] group=%[ssl_fc_curve]"

frontend pqc_canary
    bind 127.0.0.1:18443 ssl crt /etc/xwaf-pqc/canary/site.pem ssl-min-ver TLSv1.3 ssl-max-ver TLSv1.3 curves X25519MLKEM768 alpn http/1.1
    http-request return status 200 content-type text/plain string "pqc-canary-ok"
```

```bash
sudo "$HA" -c -f /etc/xwaf-pqc/canary/haproxy.cfg
```

### 3.3 systemd 등록

`/etc/systemd/system/haproxy-pqc-canary.service`를 작성합니다. `-Ws`는 systemd에서 master-worker 방식으로 실행하는 옵션입니다. `ExecReload`는 설정을 검사한 뒤 master에 `SIGUSR2`를 보냅니다. [HAProxy 관리 매뉴얼](https://docs.haproxy.org/3.4/management.html)

```ini
[Unit]
Description=HAProxy PQC loopback validation
After=network-online.target
Wants=network-online.target

[Service]
Type=notify
RuntimeDirectory=haproxy-pqc-canary
RuntimeDirectoryMode=0750
ExecStartPre=/opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.10/sbin/haproxy -c -f /etc/xwaf-pqc/canary/haproxy.cfg
ExecStart=/opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.10/sbin/haproxy -Ws -f /etc/xwaf-pqc/canary/haproxy.cfg -p /run/haproxy-pqc-canary/haproxy.pid
ExecReload=/opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.10/sbin/haproxy -c -f /etc/xwaf-pqc/canary/haproxy.cfg
ExecReload=/bin/kill -USR2 $MAINPID
KillMode=mixed
Restart=on-failure
RestartSec=2
TimeoutStopSec=60
LimitNOFILE=65536
UMask=0027

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemd-analyze verify /etc/systemd/system/haproxy-pqc-canary.service
sudo systemctl daemon-reload
sudo systemctl start haproxy-pqc-canary.service
sudo systemctl status --no-pager haproxy-pqc-canary.service
sudo ss -H -ltnp 'sport = :18443'
```

## 4. PQC 연결 검증

명령은 대상 서버의 Bash에서 전용 OpenSSL CLI로 실행합니다. 시험마다 새 연결을 열고, 이름 검증에 시험 인증서를 신뢰 앵커로 지정합니다. 아래 출력의 `exit=124`는 타임아웃입니다. 거절 시험은 해당 TLS 경고 또는 검증 오류와 비정상 종료가 함께 확인되어야 통과입니다. [OpenSSL s_client 옵션](https://docs.openssl.org/3.5/man1/openssl-s_client/)

```bash
CANARY_ADDR=127.0.0.1:18443
CANARY_DNS=pqc-canary.invalid
CANARY_CA=/etc/xwaf-pqc/canary/cert.pem
CLIENT=( -connect "$CANARY_ADDR" -servername "$CANARY_DNS"
         -CAfile "$CANARY_CA" -no-CApath -no-CAstore -verify_return_error -brief )
```

### 4.1 TLS 1.3 및 X25519MLKEM768 성공

```bash
printf 'GET / HTTP/1.1\r\nHost: pqc-canary.invalid\r\nConnection: close\r\n\r\n' |
    sudo timeout 15s "$SSL" s_client "${CLIENT[@]}" \
        -tls1_3 -groups X25519MLKEM768 -verify_hostname "$CANARY_DNS" \
        -ign_eof -ignore_unexpected_eof
```

TLS 1.3, 협상 그룹 `X25519MLKEM768`, 인증서 검증 성공, HTTP 200 및 본문 `pqc-canary-ok`를 확인합니다.

### 4.2 X25519 단독 거절

```bash
sudo timeout 15s "$SSL" s_client "${CLIENT[@]}" \
    -tls1_3 -groups X25519 -verify_hostname "$CANARY_DNS" </dev/null
printf 'exit=%s\n' "$?"
```

그룹이 일치하지 않아 handshake failure 경고가 발생해야 합니다.

### 4.3 TLS 1.2 거절

```bash
sudo timeout 15s "$SSL" s_client "${CLIENT[@]}" \
    -tls1_2 -groups X25519 -verify_hostname "$CANARY_DNS" </dev/null
printf 'exit=%s\n' "$?"
```

TLS 버전 제한으로 protocol version 경고가 발생해야 합니다.

### 4.4 잘못된 호스트 이름 거절

```bash
sudo timeout 15s "$SSL" s_client "${CLIENT[@]}" \
    -tls1_3 -groups X25519MLKEM768 -verify_hostname incorrect.invalid </dev/null
printf 'exit=%s\n' "$?"
```

서버가 제공한 인증서와 검증 대상 이름이 달라 `hostname mismatch`가 발생해야 합니다.

### 4.5 reload 후 재확인

```bash
UNIT=haproxy-pqc-canary.service
MASTER=$(systemctl show -p MainPID --value "$UNIT")
ps -o pid,ppid,args --ppid "$MASTER"
sudo systemctl reload "$UNIT"
sudo journalctl -u "$UNIT" -n 30 --no-pager
systemctl is-active "$UNIT"
MASTER=$(systemctl show -p MainPID --value "$UNIT")
ps -o pid,ppid,args --ppid "$MASTER"
sudo ss -H -ltnp 'sport = :18443'
```

reload 명령이 끝난 뒤 18443 포트를 새 worker가 수신할 때까지 `ss`로 확인합니다. 기존 worker는 진행 중인 연결을 마치고 종료할 수 있습니다. 새 worker가 수신하면 4.1~4.4를 반복하고, 성공한 HTTP 요청이 로그에 `tls=TLSv1.3` 및 `group=X25519MLKEM768`로 남는지 확인합니다.

시험을 마치면 다음 명령으로 서비스를 중지합니다. 마지막 명령의 출력은 비어 있어야 합니다.

```bash
sudo systemctl stop haproxy-pqc-canary.service
sudo ss -H -ltn 'sport = :18443'
```

포트 해제와 `inactive` 상태를 확인한 뒤 이 시험에서 생성한 개인키와 결합 PEM을 정리합니다. 다음 시험에서 새 시험 인증서와 키를 생성합니다.

```bash
if [ "$(systemctl show haproxy-pqc-canary.service -p ActiveState --value)" = inactive ] &&
    [ -z "$(sudo ss -H -ltn 'sport = :18443')" ]; then
    sudo rm -f -- /etc/xwaf-pqc/canary/key.pem /etc/xwaf-pqc/canary/site.pem
fi
```

## 5. 운영 endpoint 적용

### 5.1 138번 서버의 `blog.plura.io` 구성

굵은 선은 2026-12-04에 Rocky 9에서 직접 검증한 운영 경로입니다. 점선은 실제 xWAF에서 검증할 구간입니다.

```mermaid
flowchart LR
  C["Rocky9 · 외부 시험<br/>SNI / Host: blog.plura.io"]
  W["xWAF"]
  H["138-haproxy<br/>ens224: 211.116.75.138:443<br/>ens192: 10.100.10.138:443<br/>HAProxy 3.4.9 + OpenSSL 3.5.10"]
  B["BLOG-200 · nginx<br/>10.100.10.200:80"]
  C ==>|"TLS 1.3 · X25519MLKEM768<br/>인증서 검증 OK · HTTP 200"| H
  H ==>|"HTTP 80 · Host: blog.plura.io"| B
  W -.->|"원본 방향 TLS 및 HTTP 응답 검증 대기"| H
```

2026-12-04에 `ens224`의 `211.116.75.138/26`, `ens192`의 `10.100.10.138/24`와 두 주소의 443 리스너를 확인했습니다. Rocky 9의 원본 직접 시험은 공개 주소 `211.116.75.138`을 사용했습니다. 주소를 바꾼 경우 `ip -br -4 addr`와 `sudo ss -lntp 'sport = :443'`로 인터페이스와 리스너를 확인합니다. NAT 또는 VIP를 사용하면 로컬 바인드 주소와 외부 접속 주소가 다를 수 있습니다. [RHEL 8 정적 IPv4 설정](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/html/configuring_basic_system_settings/assembly_configuring-and-managing-network-access_configuring-basic-system-settings)

3.2의 `global`과 `defaults`를 사용하고 `/etc/xwaf-pqc/haproxy.cfg`의 운영 frontend와 backend를 다음과 같이 작성합니다. 양쪽 443은 TLS 1.3과 `X25519MLKEM768`을 사용합니다. HAProxy는 TLS를 종료한 뒤 `BLOG-200`으로 HTTP를 전달합니다.

```haproxy
frontend myfrontend_secure
    bind 10.100.10.138:443 ssl crt /etc/xwaf-pqc/SSL/plura.io.pem ssl-min-ver TLSv1.3 ssl-max-ver TLSv1.3 curves X25519MLKEM768 alpn http/1.1
    bind 211.116.75.138:443 ssl crt /etc/xwaf-pqc/SSL/plura.io.pem ssl-min-ver TLSv1.3 ssl-max-ver TLSv1.3 curves X25519MLKEM768 alpn http/1.1

    acl blog_host hdr(host) -i blog.plura.io blog.plura.io:443
    http-request deny unless blog_host
    default_backend BLOG

backend BLOG
    balance roundrobin
    option forwardfor
    server BLOG-200 10.100.10.200:80 check
```

`/etc/xwaf-pqc/SSL/plura.io.pem`은 서버 인증서와 대응하는 개인키를 포함합니다. 2026-12-04 운영 시험에는 기존 자체 서명 서버 인증서를 사용했습니다. 5.2에서 사설 루트 CA가 직접 서명한 인증서로 교체할 때도 PEM에 서버 인증서와 개인키를 넣습니다. 중간 CA를 도입하는 경우 필요한 중간 인증서를 함께 넣습니다. PEM은 root 소유 `0600`으로 관리합니다. [HAProxy TLS 설정](https://www.haproxy.com/documentation/haproxy-configuration-tutorials/security/ssl-tls/basics-enable-tls/)

`option forwardfor`는 연결 출발지 IP를 `X-Forwarded-For` 목록 끝에 추가합니다. xWAF를 경유하면 그 주소가 xWAF의 출발지일 수 있습니다. 백엔드에서 최종 사용자 IP가 필요하면 xWAF에서 정리한 헤더를 신뢰할 조건과 신뢰하는 프록시 주소 범위를 정합니다. 외부 클라이언트가 전달한 헤더 값을 그대로 IP 기반 접근제어에 사용하면 임의의 주소로 판단될 수 있습니다. [HAProxy 전달 헤더 동작](https://docs.haproxy.org/3.4/configuration.html#4-option%20forwardfor)

사설망 상태 페이지를 구성할 경우 `listen stats`에 `bind 10.100.10.138:8088`, `mode http`, `stats enable`, `stats uri /haproxy?stats`, `stats show-node`를 설정하고 승인된 관리 인증 정보를 `stats auth`에 지정합니다. `BLOG-200`의 `L4OK`는 백엔드 TCP 상태를 나타냅니다. HTTP 응답은 5.3의 외부 요청으로 확인합니다.

### 5.2 운영 서비스 기동과 reload

#### 갱신 PEM 준비

CA 서버에서 발급한 `plura.io.renewed.crt`와 공개 `rootCA.crt`를 138번의 `/root/plura-site-certificate/`에 저장합니다. CA 서버에서 확인한 각 인증서의 SHA-256 지문과 대조합니다. 인증서 SAN에는 `plura.io`와 `*.plura.io`가 들어 있어야 합니다. 발급 시 `-days 3650`은 발급일부터 3,650일을 뜻합니다. 기존 루트 CA를 쓰는 경우 남은 유효기간 안에서 서버 인증서 만료일을 정합니다. [OpenSSL 인증서 발급 옵션](https://docs.openssl.org/3.5/man1/openssl-x509/)

138번의 root Bash에서 실행합니다. 이 예시는 운영 PEM의 기존 개인키를 재사용합니다. 최초 설치에서 대응하는 서버 개인키가 `/root/plura-site-certificate/plura.io.key`에 있다면 `KEY_SOURCE=plura.io.key`로 지정합니다. 갱신 인증서에 다른 키를 사용했다면 해당 개인키를 보유한 서버에서 키 일치를 확인하고 PEM을 조립한 뒤, 완성된 PEM을 138번의 보호된 경로로 전송합니다.

```bash
(
    set -euo pipefail
    umask 077
    cd /root/plura-site-certificate
    SSL=/opt/xwaf-pqc/openssl/3.5.10/bin/openssl
    CERT=plura.io.renewed.crt
    KEY_SOURCE=/etc/xwaf-pqc/SSL/plura.io.pem
    STAGED=plura.io.renewed.pem

    for host in plura.io blog.plura.io; do
        "$SSL" verify -CAfile rootCA.crt -purpose sslserver -verify_hostname "$host" "$CERT"
    done
    "$SSL" x509 -in "$CERT" -noout -dates -ext subjectAltName
    "$SSL" x509 -in "$CERT" -noout -sha256 -fingerprint
    "$SSL" x509 -in rootCA.crt -noout -dates -sha256 -fingerprint

    work=$(mktemp -d .plura-pem.XXXXXX)
    trap 'rm -f -- "$work/key.pem" "$work/site.pem"; rmdir -- "$work"' EXIT
    "$SSL" pkey -in "$KEY_SOURCE" -out "$work/key.pem"
    cert_pub=$("$SSL" x509 -in "$CERT" -noout -pubkey)
    key_pub=$("$SSL" pkey -in "$work/key.pem" -pubout)
    if [[ "$cert_pub" != "$key_pub" ]]; then
        echo '갱신 인증서와 운영 개인키가 일치하지 않습니다.' >&2
        exit 1
    fi
    "$SSL" x509 -in "$CERT" -outform PEM > "$work/site.pem"
    cat "$work/key.pem" >> "$work/site.pem"
    ln -T -- "$work/site.pem" "$STAGED"
    ls -l "$STAGED"
)
```

#### 최초 기동

3.3의 unit을 `/etc/systemd/system/haproxy-pqc.service`로 작성합니다. 운영용 `Description`, `RuntimeDirectory=haproxy-pqc`, PID 경로 `/run/haproxy-pqc/haproxy.pid`, 구성 경로 `/etc/xwaf-pqc/haproxy.cfg`를 적용합니다. 최초 설치에서는 5.1의 운영 경로에 PEM을 설치한 뒤 설정과 unit을 검사합니다.

```bash
HA=/opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.10/sbin/haproxy
LIVE=/etc/xwaf-pqc/SSL/plura.io.pem
sudo test ! -e "$LIVE" &&
sudo test ! -L "$LIVE" &&
sudo install -d -m 0700 /etc/xwaf-pqc/SSL &&
sudo install -o root -g root -m 0600 /root/plura-site-certificate/plura.io.renewed.pem "$LIVE" &&
sudo restorecon "$LIVE" &&
sudo "$HA" -c -f /etc/xwaf-pqc/haproxy.cfg &&
sudo systemd-analyze verify /etc/systemd/system/haproxy-pqc.service &&
sudo systemctl daemon-reload &&
sudo systemctl start haproxy-pqc.service
```

#### 설치된 운영 서비스 기동

8.5처럼 운영 PEM과 unit이 이미 준비된 경우, 운영 443 시험을 진행하기로 한 시점에 아래를 실행합니다. 이어서 5.3의 직접 접속과 5.4의 xWAF 경유 접속을 시험합니다.

```bash
sudo /opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.10/sbin/haproxy -c -f /etc/xwaf-pqc/haproxy.cfg &&
sudo systemctl start haproxy-pqc.service &&
systemctl is-active haproxy-pqc.service &&
sudo ss -lntp 'sport = :443'
```

#### 운영 PEM 교체

138번의 root Bash에서 실행합니다. 현재 unit과 설정 경로를 `systemctl cat haproxy-pqc.service`로 확인합니다. 직전 PEM을 백업하고 갱신 PEM을 반영합니다. 설정 검사가 실패하면 디스크의 기존 PEM을 즉시 복원합니다. 실행 중인 서비스는 reload하고, 중지 상태에서는 다음 기동에 사용할 PEM을 준비합니다.

```bash
(
    set -euo pipefail
    umask 077
    HA=/opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.10/sbin/haproxy
    CFG=/etc/xwaf-pqc/haproxy.cfg
    UNIT=haproxy-pqc.service
    STAGED=/root/plura-site-certificate/plura.io.renewed.pem
    LIVE=$(readlink -e -- /etc/xwaf-pqc/SSL/plura.io.pem)
    state=$(systemctl show "$UNIT" -p ActiveState --value)
    test "$state" = active || test "$state" = inactive
    test -s "$STAGED"
    test -f "$LIVE"

    install -d -m 0700 /var/backups/xwaf-pqc
    backup_dir=$(mktemp -d /var/backups/xwaf-pqc/pem.XXXXXX)
    backup="$backup_dir/plura.io.pem"
    cp -a -- "$LIVE" "$backup"
    printf '직전 PEM 백업 %s\n' "$backup"

    next=$(mktemp -- "$(dirname -- "$LIVE")/.plura.io.pem.XXXXXX")
    trap 'rm -f -- "$next"' EXIT
    install -o root -g root -m 0600 -- "$STAGED" "$next"
    if selinuxenabled; then chcon --reference="$LIVE" "$next"; fi
    test "$(systemctl show "$UNIT" -p ActiveState --value)" = "$state"
    mv -T -- "$next" "$LIVE"
    if ! "$HA" -c -f "$CFG"; then
        cp -a -- "$backup" "$next"
        mv -T -- "$next" "$LIVE"
        echo '설정 검사 실패로 직전 PEM을 복원했습니다.' >&2
        exit 1
    fi
    if [ "$state" = active ]; then
        systemctl reload "$UNIT"
        journalctl -u "$UNIT" -n 30 --no-pager
    fi
    systemctl show "$UNIT" -p ActiveState -p MainPID
    ss -lntp 'sport = :443'
)
```

서비스가 실행 중이면 5.3의 새 연결에서 갱신 인증서 지문과 HTTP 200을 확인합니다. 중지 중에 PEM을 반영한 경우 이 검증은 다음 기동 후에 실행합니다. reload 또는 새 연결 검증에 실패하면 6절의 백업 복원 절차를 사용합니다.

### 5.3 Rocky 9 원본 직접 접속과 PQC 그룹 확인

2026-12-04 Rocky 9 시험에는 기존 자체 서명 서버 인증서인 **`/root/blog-origin.crt`**를 사용했습니다. 138번에서 확인한 당시 서버 인증서의 SHA-256 지문은 `23:83:E2:9F:11:91:EC:AE:DE:9D:C5:AD:74:CB:EC:75:91:9D:87:FC:EE:3F:37:6E:C8:E1:30:8D:38:AD:35:DA`입니다.

5.2에서 사설 루트 CA가 직접 서명한 서버 인증서로 전환한 뒤에는 CA 서버의 공개 `rootCA.crt`를 Rocky 9에 `/root/rootCA.crt`로 복사하고, CA 서버에서 확인한 지문과 대조합니다. 아래 `TRUST_FILE`에 이 경로를 지정합니다. 같은 CA를 신뢰해야 하는 Windows PC, Firefox 및 EDR에도 공개 `rootCA.crt`를 전달합니다. [OpenSSL 신뢰 앵커](https://docs.openssl.org/3.5/man1/openssl-verification-options/#trust-anchors)

```bash
# Rocky 9 시험 클라이언트의 root Bash
ORIGIN_IP=211.116.75.138
TRUST_FILE=/root/blog-origin.crt
openssl x509 -in "$TRUST_FILE" -noout -subject -sha256 -fingerprint
```

#### OpenSSL로 실제 협상 그룹 확인

같은 셸에서 PQC를 지원하는 OpenSSL을 사용합니다. 인증서 교체 후 지문을 대조할 때는 5.2에서 기록한 갱신 인증서 지문을 기준으로 삼습니다.

```bash
openssl s_client -connect "${ORIGIN_IP}:443" \
    -servername blog.plura.io -tls1_3 -groups X25519MLKEM768 \
    -CAfile "$TRUST_FILE" -verify_hostname blog.plura.io \
    -verify_return_error -brief </dev/null

(
    set -o pipefail
    openssl s_client -connect "${ORIGIN_IP}:443" \
        -servername blog.plura.io -tls1_3 -groups X25519MLKEM768 \
        -CAfile "$TRUST_FILE" -verify_hostname blog.plura.io \
        -verify_return_error </dev/null |
        openssl x509 -noout -dates -sha256 -fingerprint
)
```

`Protocol version: TLSv1.3`, `Verification: OK`, **`Negotiated TLS1.3 group: X25519MLKEM768`**과 서버 인증서 지문을 확인합니다. `ClientHello`에서 그룹을 제안하고 `ServerHello`의 `key_share`에서 그룹을 선택합니다. `TLS_AES_256_GCM_SHA384`는 데이터 암호화에 쓰인 암호 스위트입니다. [OpenSSL s_client](https://docs.openssl.org/3.5/man1/openssl-s_client/) · [TLS 1.3 키 교환](https://www.rfc-editor.org/rfc/rfc8446.html#section-4.2.8)

#### curl로 원본의 HTTPS 응답 확인

`--noproxy blog.plura.io`는 이 시험에서 프록시를 건너뜁니다. `--resolve`는 SNI와 HTTP Host를 `blog.plura.io`로 유지한 채 지정한 원본 IP에 연결합니다. `--curves X25519MLKEM768`은 OpenSSL 기반 curl이 제안하는 그룹을 하나로 제한합니다. [curl 옵션](https://curl.se/docs/manpage.html#--curves)

```bash
curl -v --noproxy blog.plura.io \
    --resolve "blog.plura.io:443:$ORIGIN_IP" \
    --tlsv1.3 --tls-max 1.3 --curves X25519MLKEM768 \
    --cacert "$TRUST_FILE" \
    --connect-timeout 5 --max-time 15 \
    -o /dev/null -w '\nHTTP %{http_code}\n' https://blog.plura.io/
```

curl 출력에서 원본 IP로 연결됐는지, `SSL certificate verify ok.`와 `HTTP 200`이 나오는지 확인합니다. 시험에 사용한 curl 7.76.1의 `-v`는 TLS 버전과 암호 스위트까지만 표시합니다. 협상 그룹 이름의 출력은 위 OpenSSL 절차에서 확인합니다. [curl 7.76.1의 TLS 로그 출력](https://github.com/curl/curl/blob/curl-7_76_1/lib/vtls/openssl.c#L3154-L3157)

### 5.4 실제 xWAF 원본 연동

xWAF의 원본 연결 대상은 xWAF에서 확인한 원본 IP의 443 포트입니다. SNI, 인증서 검증 대상 이름 및 HTTP Host에 `blog.plura.io`를 사용합니다. 현재 자체 서명 운영 인증서를 사용할 때는 xWAF가 그 인증서를 직접 신뢰할 수 있는지 확인합니다. 사설 CA가 서명한 인증서로 전환한 뒤에는 원본 연결용 신뢰 저장소에 `rootCA.crt`를 등록합니다. 실제 xWAF에서 원본으로 요청해 `X25519MLKEM768` 협상, 인증서 검증 성공, HTTP 200을 확인합니다.

xWAF 출발지의 TCP 443을 허용해야 할 때는 실제 egress CIDR과 `ens224`의 firewalld zone을 확정해 적용합니다. 아래는 IPv4 허용 규칙입니다. xWAF 출발지로 접근을 제한하려면 같은 zone의 기존 `https` 서비스, 443 포트 및 다른 허용 규칙도 함께 확인합니다. [firewalld rich rule 문법](https://firewalld.org/documentation/man-pages/firewalld.richlanguage.html)

```bash
sudo firewall-cmd --get-active-zones
ZONE='__ACTUAL_ZONE__'
XWAF_CIDR='__ACTUAL_XWAF_IPV4_CIDR__'
read -r -p '138번 인터페이스에 할당된 HAProxy 바인드 IPv4 주소: ' BIND_IP
PORT='443'
RULE="rule family=\"ipv4\" source address=\"$XWAF_CIDR\" destination address=\"$BIND_IP\" port port=\"$PORT\" protocol=\"tcp\" accept"
sudo firewall-cmd --zone="$ZONE" --add-rich-rule="$RULE"
```

실제 xWAF 원본 요청이 성공하고 HAProxy의 협상 그룹 로그가 `X25519MLKEM768`로 확인되면 승인된 방화벽 규칙과 서비스를 영속화합니다.

```bash
sudo firewall-cmd --permanent --zone="$ZONE" --add-rich-rule="$RULE"
sudo systemctl enable haproxy-pqc.service
```

## 6. 복구와 업데이트

- 신규 운영 listener를 해제하려면 `sudo systemctl disable --now haproxy-pqc.service`를 실행합니다. 추가했던 firewalld 규칙은 같은 `ZONE`과 `RULE`로 `--remove-rich-rule="$RULE"`을 런타임과 `--permanent`에 각각 적용합니다.
- 기존 PQC 구성을 갱신한 경우 1.1의 백업에서 직전 설정과 unit을 복원합니다. 바이너리와 설정 파일 경로를 확인한 뒤 `haproxy -c`와 `systemctl daemon-reload`를 실행합니다. 재기동 여부는 변경 전 서비스 상태에 따릅니다.
- 같은 루트 CA가 서명한 서버 인증서를 갱신할 때는 새 PEM을 배포합니다. 루트 CA를 변경하면 새 PEM을 적용하기 전에 xWAF와 시험 클라이언트에 새 `rootCA.crt`를 등록합니다.
- OpenSSL 패치 버전 교체와 직전 바이너리로의 복구는 8.3과 8.4를 따릅니다.

### 인증서 교체 복구

138번의 root Bash에서 5.2가 출력한 직전 PEM 백업 경로를 입력합니다. 복원 후 설정을 검사합니다. 서비스가 실행 중이면 reload하고 실제 연결을 검증합니다.

```bash
(
    set -euo pipefail
    umask 077
    UNIT=haproxy-pqc.service
    state=$(systemctl show "$UNIT" -p ActiveState --value)
    test "$state" = active || test "$state" = inactive
    read -r -p '직전 PEM 백업 전체 경로: ' backup
    test -s "$backup"
    LIVE=$(readlink -e -- /etc/xwaf-pqc/SSL/plura.io.pem)
    next=$(mktemp -- "$(dirname -- "$LIVE")/.plura.io.pem.XXXXXX")
    trap 'rm -f -- "$next"' EXIT
    cp -a -- "$backup" "$next"
    mv -T -- "$next" "$LIVE"
    /opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.10/sbin/haproxy -c -f /etc/xwaf-pqc/haproxy.cfg
    if [ "$state" = active ]; then
        systemctl reload "$UNIT"
        journalctl -u "$UNIT" -n 30 --no-pager
    fi
    systemctl show "$UNIT" -p ActiveState -p MainPID
)
```

5.3의 시험을 다시 실행해 복원한 서버 인증서 지문을 확인합니다. 복원한 PEM이 과거 자체 서명 인증서를 제공하는 경우 해당 인증서용으로 사전에 검증한 기존 신뢰 파일을 사용합니다.

## 7. 대상 장비에서 확인한 결과

다음 결과는 2026-12-01에 `138-haproxy`(Rocky Linux 8.10 x86_64)에서 당시 설치 구성과 자체 서명 운영 인증서로 확인한 기록입니다.

| 확인 항목 | 결과 |
|---|---|
| OpenSSL 전체 시험 | 347개 테스트 파일, 4,043개 테스트, `PASS` |
| HAProxy 링크 | 빌드·실행 SSL 라이브러리 OpenSSL 3.5.9, `libssl.so`·`libcrypto.so` 의존성 없음 |
| 성공 연결 | `127.0.0.1:18443`에서 TLS 1.3 + `X25519MLKEM768`, 인증서 검증 성공, HTTP 200 |
| 거절 연결 | X25519 단독, TLS 1.2, 잘못된 호스트 이름 모두 거절 |
| reload | master `73457` 유지, worker `73459`에서 `73510`으로 교체, 네 시험 재통과 |
| 종료 및 기존 상태 비교 | 시험 서비스 `inactive`·`disabled`, 18443 해제, OS OpenSSL·기존 리스너·방화벽·보안 정책이 작업 전과 일치 |
| 운영 443 수신 | `211.43.76.138:443` 및 `10.100.10.138:443`에서 HAProxy 수신 확인 |
| 공인 원본 직접 검증 | Rocky9에서 `Negotiated TLS1.3 group: X25519MLKEM768`, 인증서 검증 성공, `HTTP/1.1 200 OK` 확인 |
| 공인 원본 거절 시험 | 별도의 외부 시험에서 X25519 단독 제안이 `handshake failure`로 거절됨 |
| 실제 xWAF → 고객 HAProxy | 실제 xWAF 발신 요청 검증 대기 |

Rocky9의 공인 원본 직접 시험은 2026-12-01 15:24 KST에 확인했습니다. 설치와 루프백 시험의 서버 로그는 `/var/lib/xwaf-pqc/reports/20261201T043527Z/`에 있습니다.

3.5.10 설치 후 기존 자체 서명 인증서로 수행한 운영 직접 시험은 8.6에 기록했습니다. 사설 CA가 서명한 갱신 PEM을 적용하면 같은 항목을 다시 확인합니다.

## 8. 운영 OpenSSL 3.5.9를 3.5.10으로 갱신

관련 보안 권고는 2026-11-24에 공개됐고, 보안 릴리스 3.5.10은 2026-12-01에 공개됐습니다. 정적 링크 구성에서는 OpenSSL을 병행 설치한 뒤 HAProxy를 다시 빌드하고 새 바이너리로 서비스를 시작해야 패치가 적용됩니다. [OpenSSL 보안 권고](https://www.openssl-library.org/news/secadv/20261124.txt) · [OpenSSL 3.5 릴리스 노트](https://www.openssl-library.org/news/openssl-3.5-notes/)

### 8.1 현재 설치 확인

`sysadmin@10.100.10.138`에서 실행합니다. 실행 중이면 실제 프로세스의 바이너리를, 중지 중이면 unit에 등록된 다음 기동 바이너리를 확인합니다. 운영 서비스가 실행 중인 경우 5.3의 방식으로 인증서 지문, PQC 협상, HTTP 응답을 기록합니다. 자체 서명 서버 인증서를 제공한다면 해당 인증서용으로 이미 검증한 신뢰 파일을 사용합니다.

```bash
(
    set -euo pipefail
    UNIT=haproxy-pqc.service
    systemctl show "$UNIT" -p ActiveState -p UnitFileState -p FragmentPath -p DropInPaths -p MainPID -p ExecStart
    sudo systemctl cat "$UNIT"
    pid=$(systemctl show "$UNIT" -p MainPID --value)
    if [ "$pid" -gt 0 ]; then
        HA=$(sudo readlink -e "/proc/$pid/exe")
    else
        HA=$(systemctl show "$UNIT" -p ExecStart --value | sed -n 's/^{ path=\([^ ;]*\) ;.*/\1/p')
    fi
    sudo test -x "$HA"
    printf '확인할 HAProxy %s\n' "$HA"
    sudo "$HA" -vv | grep -E 'HAProxy version|Built with (SSL library|OpenSSL) version|Running on (SSL library|OpenSSL) version'
    sudo ss -lntp 'sport = :443'
)
```

### 8.2 운영 서비스와 병행 빌드

1. 1.1의 설정 백업과 OS OpenSSL 체크섬 기록을 실행합니다.
2. 1.3의 OpenSSL 3.5.10 및 HAProxy 3.4.9 소스와 서명을 확보합니다. 폐쇄망이면 인터넷이 연결된 준비 장비에서 받은 파일을 전송한 뒤 대상 서버에서 SHA-256과 서명을 검증합니다. [공식 릴리스 자산](https://github.com/openssl/openssl/releases/expanded_assets/openssl-3.5.10) · [공식 OpenSSL 서명키](https://www.openssl-library.org/source/)
3. 2.1과 2.2의 빌드 절차를 실행합니다. OpenSSL 3.5.10은 `no-shared` 빌드와 전체 `make test`를 통과한 뒤 `/opt/xwaf-pqc/openssl/3.5.10`에 설치합니다. 운영 빌드 옵션과 새 라이브러리로 HAProxy 3.4.9를 재빌드합니다. 새 HAProxy의 빌드·실행 SSL 버전이 모두 3.5.10인지, ELF의 동적 의존성에 `libssl.so`와 `libcrypto.so`가 없는지 확인합니다.
4. 3~4절에서 루프백 PQC 접속 성공과 X25519 단독·TLS 1.2·잘못된 이름 거절을 확인합니다.

### 8.3 운영 전환과 확인

8.1에서 운영 unit 경로가 `/etc/systemd/system/haproxy-pqc.service`이고 구성 경로가 `/etc/xwaf-pqc/haproxy.cfg`인지 확인합니다. drop-in에서 실행 경로를 설정하는 경우 실제 유효한 설정을 백업하고 그 경로를 갱신합니다. 기본 구성에서는 138번의 root Bash에서 아래를 실행합니다. 후보 unit과 새 바이너리로 운영 설정을 검증한 뒤 교체합니다. 실행 중인 서비스의 재시작은 점검 시간에 작업합니다. [HAProxy 관리 매뉴얼](https://docs.haproxy.org/3.4/management.html)

```bash
(
    set -euo pipefail
    umask 077
    UNIT=haproxy-pqc.service
    UNIT_FILE="/etc/systemd/system/$UNIT"
    OLD_HA=/opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.9/sbin/haproxy
    NEW_HA=/opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.10/sbin/haproxy
    test "$(systemctl show "$UNIT" -p FragmentPath --value)" = "$UNIT_FILE"
    test -z "$(systemctl show "$UNIT" -p DropInPaths --value)"
    test -f "$UNIT_FILE"
    test ! -L "$UNIT_FILE"
    previous_state=$(systemctl show "$UNIT" -p ActiveState --value)
    test "$previous_state" = active || test "$previous_state" = inactive
    grep -Fq -- "$OLD_HA" "$UNIT_FILE"
    "$NEW_HA" -c -f /etc/xwaf-pqc/haproxy.cfg

    install -d -m 0700 /var/backups/xwaf-pqc
    backup_dir=$(mktemp -d /var/backups/xwaf-pqc/openssl-upgrade.XXXXXX)
    backup="$backup_dir/$UNIT"
    cp -a -- "$UNIT_FILE" "$backup"
    printf '복구용 unit %s\n변경 전 상태 %s\n' "$backup" "$previous_state"

    work=$(mktemp -d /etc/systemd/system/.haproxy-pqc-unit.XXXXXX)
    candidate="$work/$UNIT"
    trap 'rm -f -- "$candidate"; rmdir -- "$work"' EXIT
    sed "s|/opt/xwaf-pqc/haproxy/3[.]4[.]9-openssl-3[.]5[.]9/sbin/haproxy|$NEW_HA|g" "$backup" > "$candidate"
    grep -Fq -- "$NEW_HA" "$candidate"
    chmod --reference="$UNIT_FILE" "$candidate"
    chown --reference="$UNIT_FILE" "$candidate"
    systemd-analyze verify "$candidate"
    cmp -s "$UNIT_FILE" "$backup"
    test "$(systemctl show "$UNIT" -p ActiveState --value)" = "$previous_state"
    mv -T -- "$candidate" "$UNIT_FILE"
    restorecon "$UNIT_FILE"
    systemctl daemon-reload
    if [ "$previous_state" = active ]; then systemctl restart "$UNIT"; fi
    systemctl show "$UNIT" -p ActiveState -p MainPID -p ExecStart
)
```

설치된 HAProxy의 `-vv` 출력과 unit의 다음 기동 경로를 확인합니다. 서비스가 실행 중이면 8.1에서 실제 PID의 실행 경로를 확인하고, 새 연결에서 기존 인증서 지문, `Verification: OK`, `X25519MLKEM768`, HTTP 200을 검증합니다. xWAF가 운영 경로라면 실제 xWAF 요청도 확인합니다. OS OpenSSL 체크섬은 1.1의 기준값과 비교합니다.

### 8.4 전환 실패 시 복구

138번의 root Bash에서 8.3이 출력한 unit 백업과 변경 전 서비스 상태를 입력합니다. 백업 unit과 3.5.9 바이너리로 설정을 검사한 뒤 복원합니다. 전환 전에 서비스가 실행 중이었다면 재시작합니다.

```bash
(
    set -euo pipefail
    umask 077
    read -r -p '8.3에서 기록한 unit 백업 전체 경로: ' backup
    read -r -p '전환 직전 상태(active 또는 inactive): ' previous_state
    test "$previous_state" = active || test "$previous_state" = inactive
    UNIT=haproxy-pqc.service
    UNIT_FILE="/etc/systemd/system/$UNIT"
    OLD_HA=/opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.9/sbin/haproxy
    test -s "$backup"
    "$OLD_HA" -c -f /etc/xwaf-pqc/haproxy.cfg
    work=$(mktemp -d /etc/systemd/system/.haproxy-pqc-restore.XXXXXX)
    candidate="$work/$UNIT"
    trap 'rm -f -- "$candidate"; rmdir -- "$work"' EXIT
    cp -a -- "$backup" "$candidate"
    systemd-analyze verify "$candidate"
    mv -T -- "$candidate" "$UNIT_FILE"
    restorecon "$UNIT_FILE"
    systemctl daemon-reload
    if [ "$previous_state" = active ]; then
        systemctl restart "$UNIT"
        systemctl is-active "$UNIT"
        pid=$(systemctl show "$UNIT" -p MainPID --value)
        test "$(readlink -e "/proc/$pid/exe")" = "$OLD_HA"
    fi
    systemctl show "$UNIT" -p ActiveState -p MainPID -p ExecStart
)
```

서비스가 실행 중이면 복구 후 8.1의 TLS·HTTP 기준 시험을 다시 실행합니다.

### 8.5 2026-12-04 설치 결과

- `138-haproxy`에서 공식 소스 SHA-256과 OpenSSL 서명을 확인했습니다. OpenSSL 테스트는 349개 파일, 총 4,053개가 통과했습니다.
- HAProxy 3.4.9를 OpenSSL 3.5.10으로 정적 링크해 설치했습니다. 설치본의 SHA-256을 루프백 시험에 사용한 빌드와 대조하고 실제 운영 설정의 구문 검사를 통과했습니다.
- 설치된 바이너리로 `127.0.0.1:18443`에서 TLS 1.3, `X25519MLKEM768`, 인증서 검증 성공 및 HTTP 200을 확인했습니다. X25519 단독, TLS 1.2, 잘못된 호스트 이름은 거절됐습니다. 시험 종료 후 18443 포트가 해제됐습니다.
- `haproxy-pqc.service`의 다음 기동 경로를 갱신했습니다. 설치 검증 시점에 서비스는 `inactive`, `disabled`였습니다. 이후 운영 기동과 외부 시험은 8.6에 기록했습니다. 직전 unit 백업은 `/var/backups/xwaf-pqc/openssl-upgrade.VVugfgTt/haproxy-pqc.service`입니다.

### 8.6 2026-12-04 운영 기동과 최종 직접 검증

| 확인 항목 | 결과 |
|---|---|
| 서비스 및 부팅 자동 시작 | `haproxy-pqc.service`가 `active`, `enabled` 상태로 확인됐습니다. `multi-user.target.wants`의 등록 링크로 다음 부팅 시 자동 시작 설정을 확인했습니다. |
| 서버 직접 TLS 시험 | 138번에서 `10.100.10.138:443`, `211.116.75.138:443` 양쪽에 직접 연결했습니다. OpenSSL 출력에서 TLS 1.3, `Verification: OK`, `Negotiated TLS1.3 group: X25519MLKEM768` 및 HTTP 200을 확인했습니다. |
| Rocky 9에서 공개 원본 직접 시험 | 08:03:52 KST 응답 기록에서 `--noproxy blog.plura.io`로 `211.116.75.138:443`에 직접 연결했습니다. 기존 `/root/blog-origin.crt`로 인증서 검증이 성공했고, TLS 1.3과 `HTTP/1.1 200 OK`가 확인됐습니다. |
| Rocky 9에서 프록시를 경유한 시험 | 프록시 `172.16.11.205:3128`는 CONNECT에 200을 반환했고, 이어진 TLS 핸드셰이크는 실패했습니다. 원본 직접 시험에는 5.3의 프록시 제외 옵션을 사용합니다. |
| 실제 xWAF 원본 연동 | xWAF 발신 요청의 협상 그룹과 HTTP 응답은 5.4에서 검증합니다. |

## 참고 문서

- [QubitSecurity Rocky Linux 8 HAProxy 매뉴얼](https://github.com/QubitSecurity/howto/tree/main/os/rocky8/app/haproxy)
- [HAProxy 3.4 구성 매뉴얼](https://docs.haproxy.org/3.4/configuration.html)
- [HAProxy 3.4 관리 매뉴얼](https://docs.haproxy.org/3.4/management.html)
- [OpenSSL 3.5.10 소스 빌드](https://github.com/openssl/openssl/blob/openssl-3.5.10/INSTALL.md)
