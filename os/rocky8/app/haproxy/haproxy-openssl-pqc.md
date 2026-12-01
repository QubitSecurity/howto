# Rocky Linux 8에서 HAProxy 3.4 LTS + OpenSSL 3.5 LTS 설치

이 매뉴얼은 Rocky Linux 8.10 x86_64에서 HAProxy 3.4.9에 OpenSSL 3.5.9를 정적으로 링크하고, 수신 연결을 TLS 1.3 및 `X25519MLKEM768`로 제한하는 절차입니다. `X25519MLKEM768`은 X25519와 ML-KEM-768을 결합한 하이브리드 키 교환 그룹입니다. 버전 기준일은 2026-12-01입니다. [HAProxy 3.4 배포](https://www.haproxy.org/download/3.4/src/) · [OpenSSL 3.5 LTS 배포](https://www.openssl-library.org/source/) · [샘플 매뉴얼](https://github.com/QubitSecurity/howto/tree/main/os/rocky8/app/haproxy)

| 구성 | 경로 |
|---|---|
| OpenSSL CLI | `/opt/xwaf-pqc/openssl/3.5.9/bin/openssl` |
| OpenSSL 정적 라이브러리 | `/opt/xwaf-pqc/openssl/3.5.9/lib` |
| HAProxy 바이너리 | `/opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.9/sbin/haproxy` |
| 시험 endpoint | `127.0.0.1:18443` |
| 운영 endpoint | `blog.plura.io` · `210.116.76.138:443` |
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

Rocky Linux 8 BaseOS와 AppStream에서 아래 패키지와 해결된 의존성을 준비합니다. OpenSSL 설정에는 Rocky 8에서 별도 패키지인 `Time::Piece`가 필요합니다. 다음 명령으로 빌드에 필요한 Perl 모듈이 현재 스트림에서 로드되는지 확인합니다. [OpenSSL Perl 요구 사항](https://github.com/openssl/openssl/blob/openssl-3.5.9/NOTES-PERL.md) · [Rocky AppStream 패키지](https://dl.rockylinux.org/pub/rocky/8/AppStream/x86_64/os/Packages/p/)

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

인터넷에 연결된 준비 장비에서 소스와 OpenSSL 서명, 공식 키를 다운로드합니다. 대상 서버에 직접 다운로드할 수 없는 경우 `xwaf-pqc-input` 디렉터리 전체를 SSH로 전송합니다. 체크섬과 서명은 대상에서도 확인합니다. [HAProxy 배포](https://www.haproxy.org/download/3.4/src/) · [OpenSSL 3.5.9 릴리스](https://github.com/openssl/openssl/releases/tag/openssl-3.5.9) · [OpenSSL 공식 서명 키](https://www.openssl-library.org/source/)

```bash
mkdir -p "$HOME/xwaf-pqc-input"
cd "$HOME/xwaf-pqc-input"
curl -fLO https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
curl -fLO https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz.sha256
curl -fLO https://github.com/openssl/openssl/releases/download/openssl-3.5.9/openssl-3.5.9.tar.gz
curl -fLO https://github.com/openssl/openssl/releases/download/openssl-3.5.9/openssl-3.5.9.tar.gz.asc
curl -fLO https://www.openssl-library.org/source/pubkeys.asc
```

준비 장비에서 이 장비로 파일을 옮길 때는 다음과 같이 전송합니다. 대상에 이미 같은 파일이 있으면 별도 입력 디렉터리를 사용하고 이후 `INPUT` 경로도 맞춥니다.

```bash
scp -P 22 -o StrictHostKeyChecking=yes -r "$HOME/xwaf-pqc-input" sysadmin@10.100.10.138:
```

대상 서버에서 체크섬, 서명 및 키 지문을 확인합니다. OpenSSL `VALIDSIG`의 기본 키 지문은 `B146647E45A7B33947AB226B2A2C87D161692D40`입니다.

```bash
cd "$HOME/xwaf-pqc-input"
sha256sum -c haproxy-3.4.9.tar.gz.sha256
sha256sum -c <<'EOF'
896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320  haproxy-3.4.9.tar.gz
603f5602e2eef00d77fbd429d34dcd5822bb301757a1bc9cdb24c670f1eb859a  openssl-3.5.9.tar.gz
EOF
KEYRING=$(mktemp -d)
gpg --homedir "$KEYRING" --batch --import pubkeys.asc
gpg --homedir "$KEYRING" --batch --status-fd 1 --verify \
    openssl-3.5.9.tar.gz.asc openssl-3.5.9.tar.gz > "$KEYRING/verify.status" &&
    awk '$2=="VALIDSIG" && $NF=="B146647E45A7B33947AB226B2A2C87D161692D40" { print; ok=1 }
         END { exit !ok }' "$KEYRING/verify.status"
```

## 2. 설치

### 2.1 OpenSSL 3.5.9

일반 계정에서 빌드와 테스트를 진행합니다. `make test`가 성공하면 관리자 권한으로 버전별 경로에 설치합니다. `no-shared`는 HAProxy 링크에 사용될 `libssl.a`와 `libcrypto.a`를 생성합니다. [OpenSSL 빌드 매뉴얼](https://github.com/openssl/openssl/blob/openssl-3.5.9/INSTALL.md)

```bash
INPUT="$HOME/xwaf-pqc-input"
WORK=$(mktemp -d /var/tmp/xwaf-pqc-build.XXXXXX)
SSL_PREFIX=/opt/xwaf-pqc/openssl/3.5.9
HA_PREFIX=/opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.9
SSL="$SSL_PREFIX/bin/openssl"
HA="$HA_PREFIX/sbin/haproxy"

tar -C "$WORK" -xzf "$INPUT/openssl-3.5.9.tar.gz"
cd "$WORK/openssl-3.5.9"
./Configure no-shared --prefix="$SSL_PREFIX" \
    --openssldir="$SSL_PREFIX/ssl" --libdir=lib
make -j 2
HARNESS_JOBS=2 make test
```

```bash
sudo sh -c 'umask 022; exec make install_sw install_ssldirs'
"$SSL" version
"$SSL" list -tls1_3 -tls-groups | grep -F X25519MLKEM768
ls -l "$SSL_PREFIX/lib/libssl.a" "$SSL_PREFIX/lib/libcrypto.a"
find "$SSL_PREFIX/lib" -maxdepth 1 \( -name 'libssl.so*' -o -name 'libcrypto.so*' \) -print
```

마지막 `find`의 출력은 비어 있어야 합니다.

### 2.2 HAProxy 3.4.9

같은 Bash에서 전용 OpenSSL의 헤더와 정적 아카이브 디렉터리를 지정합니다. 라이브러리 경로에 OpenSSL의 정적 아카이브만 있으므로 HAProxy가 해당 아카이브로 링크됩니다. [HAProxy 공식 소스](https://www.haproxy.org/download/3.4/src/) · [HAProxy 빌드 옵션](https://github.com/haproxy/haproxy/blob/master/INSTALL)

```bash
tar -C "$WORK" -xzf "$INPUT/haproxy-3.4.9.tar.gz"
cd "$WORK/haproxy-3.4.9"
HA_BUILD=( TARGET=linux-glibc USE_OPENSSL=1 USE_PCRE2=1 USE_PCRE2_JIT=1 USE_ZLIB=1
           SSL_INC="$SSL_PREFIX/include" SSL_LIB="$SSL_PREFIX/lib" )
make -j 2 "${HA_BUILD[@]}"
sudo sh -c 'umask 022; exec make "$@"' sh "${HA_BUILD[@]}" PREFIX="$HA_PREFIX" install
"$HA" -vv
readelf -d "$HA" | grep NEEDED
ldd "$HA"
sudo sha256sum -c "$BACKUP/os-openssl.sha256"
```

`haproxy -vv`에서 HAProxy `3.4.9`와 `Built with SSL library version` 및 `Running on SSL library version` 두 항목의 `OpenSSL 3.5.9`를 확인합니다. `readelf`와 `ldd` 결과에 `libssl.so` 및 `libcrypto.so` 항목이 없어야 하고 `ldd`의 모든 동적 의존성 경로가 해석되어야 합니다. 배포판 OpenSSL 바이너리와 라이브러리 체크섬은 백업 값과 일치해야 합니다.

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
ExecStartPre=/opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.9/sbin/haproxy -c -f /etc/xwaf-pqc/canary/haproxy.cfg
ExecStart=/opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.9/sbin/haproxy -Ws -f /etc/xwaf-pqc/canary/haproxy.cfg -p /run/haproxy-pqc-canary/haproxy.pid
ExecReload=/opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.9/sbin/haproxy -c -f /etc/xwaf-pqc/canary/haproxy.cfg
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
systemctl is-active haproxy-pqc-canary.service
sudo rm -f -- "$CERT_DIR/key.pem" "$CERT_DIR/site.pem"
```

## 5. 운영 endpoint 적용

### 5.1 138번 서버의 `blog.plura.io` 구성

굵은 선은 Rocky9에서 직접 검증한 경로입니다. 점선은 실제 xWAF 연동 검증이 남은 구간입니다.

```mermaid
flowchart LR
  C["Rocky9 · 외부 시험<br/>SNI / Host: blog.plura.io"]
  W["xWAF"]
  H["138-haproxy<br/>ens224: 210.116.76.138:443<br/>ens192: 10.100.10.138:443<br/>HAProxy 3.4.9 + OpenSSL 3.5.9"]
  B["BLOG-200 · nginx<br/>10.100.10.200:80"]
  C ==>|"TLS 1.3 · X25519MLKEM768<br/>인증서 검증 OK · HTTP 200"| H
  H ==>|"HTTP 80 · Host: blog.plura.io"| B
  W -.->|"원본 방향 TLS 및 HTTP 응답 검증 대기"| H
```

138번의 공인 주소 `210.116.76.138/26`은 `ens224`에 직접 할당하고, 사설 주소 `10.100.10.138/24`는 `ens192`에 둡니다. 운영 기동 전에 두 주소의 할당과 외부 클라이언트로의 반환 경로를 확인합니다. [RHEL 8 정적 IPv4 설정](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/html/configuring_basic_system_settings/assembly_configuring-and-managing-network-access_configuring-basic-system-settings)

3.2의 `global`과 `defaults`를 사용하고 `/etc/xwaf-pqc/haproxy.cfg`의 운영 frontend와 backend를 다음과 같이 작성합니다. 양쪽 443은 TLS 1.3과 `X25519MLKEM768`을 사용합니다. HAProxy는 TLS를 종료한 뒤 `BLOG-200`으로 HTTP를 전달합니다.

```haproxy
frontend myfrontend_secure
    bind 10.100.10.138:443 ssl crt /etc/xwaf-pqc/SSL/plura.io.pem ssl-min-ver TLSv1.3 ssl-max-ver TLSv1.3 curves X25519MLKEM768 alpn http/1.1
    bind 210.116.76.138:443 ssl crt /etc/xwaf-pqc/SSL/plura.io.pem ssl-min-ver TLSv1.3 ssl-max-ver TLSv1.3 curves X25519MLKEM768 alpn http/1.1

    acl blog_host hdr(host) -i blog.plura.io blog.plura.io:443
    http-request deny unless blog_host
    default_backend BLOG

backend BLOG
    balance roundrobin
    option forwardfor
    server BLOG-200 10.100.10.200:80 check
```

`/etc/xwaf-pqc/SSL/plura.io.pem`은 서버 인증서와 대응하는 개인키를 포함하는 HAProxy용 PEM입니다. 발급 체인이 있는 인증서는 필요한 중간 인증서도 포함합니다. 파일은 root 소유 `0600`으로 관리합니다.

사설망 상태 페이지를 구성할 경우 `listen stats`에 `bind 10.100.10.138:8088`, `mode http`, `stats enable`, `stats uri /haproxy?stats`, `stats show-node`를 설정하고 승인된 관리 인증 정보를 `stats auth`에 지정합니다. `BLOG-200`의 `L4OK`는 백엔드 TCP 상태를 나타냅니다. HTTP 응답은 5.3의 외부 요청으로 확인합니다.

### 5.2 운영 서비스 기동과 reload

3.3의 unit을 `/etc/systemd/system/haproxy-pqc.service`로 작성합니다. 운영용 `Description`, `RuntimeDirectory=haproxy-pqc`, PID 경로 `/run/haproxy-pqc/haproxy.pid`, 구성 경로 `/etc/xwaf-pqc/haproxy.cfg`를 적용합니다. unit을 최초 등록할 때는 설정과 unit을 검사한 뒤 기동합니다.

```bash
HA=/opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.9/sbin/haproxy
sudo "$HA" -c -f /etc/xwaf-pqc/haproxy.cfg &&
sudo systemd-analyze verify /etc/systemd/system/haproxy-pqc.service &&
sudo systemctl daemon-reload &&
sudo systemctl start haproxy-pqc.service
```

실행 중인 서비스에 `haproxy.cfg` 변경을 반영할 때는 아래와 같이 reload합니다. `ss`에서 공인·사설 443을 수신하는 새 worker를 확인한 뒤 외부 시험을 실행합니다.

```bash
HA=/opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.9/sbin/haproxy
sudo "$HA" -c -f /etc/xwaf-pqc/haproxy.cfg &&
sudo systemctl reload haproxy-pqc.service
sudo journalctl -u haproxy-pqc.service -n 30 --no-pager
sudo ss -lntp 'sport = :443'
```

### 5.3 운영 인증서 배포와 Rocky9 직접 시험

138번에서 HAProxy가 사용하는 **자체 서명 X.509 서버 공개 인증서**를 추출합니다. `openssl x509`는 `CERTIFICATE` 블록만 출력합니다. 이 `.crt`를 신뢰된 경로로 Rocky9의 `/root/blog-origin.crt`에 복사합니다. 개인키가 포함된 HAProxy용 PEM은 서버에서 관리합니다. `--cacert`와 `-CAfile`은 해당 시험에서 공개 인증서를 신뢰 앵커로 지정합니다. [OpenSSL x509](https://docs.openssl.org/3.5/man1/openssl-x509/) · [OpenSSL 신뢰 앵커](https://docs.openssl.org/3.5/man1/openssl-verification-options/#trust-anchors)

```bash
# 138번 서버의 root 셸
openssl x509 -in /etc/xwaf-pqc/SSL/plura.io.pem -out /root/blog-origin.crt
```

Rocky9의 PQC 지원 OpenSSL에서 공인 IP로 직접 연결해 협상 그룹과 서버 이름을 확인합니다.

```bash
openssl s_client -connect 210.116.76.138:443 \
    -servername blog.plura.io -tls1_3 -groups X25519MLKEM768 \
    -CAfile /root/blog-origin.crt -verify_hostname blog.plura.io \
    -verify_return_error -brief </dev/null
```

`Protocol version: TLSv1.3`, `Verification: OK`, `Negotiated TLS1.3 group: X25519MLKEM768`을 확인합니다. `ClientHello`에서 그룹을 제안하고 `ServerHello`의 `key_share`에서 그룹을 선택합니다. `TLS_AES_256_GCM_SHA384`는 데이터 암호화에 쓰인 암호 스위트입니다. [TLS 1.3 키 교환](https://www.rfc-editor.org/rfc/rfc8446.html#section-4.2.8)

같은 클라이언트에서 HTTPS 요청이 HTTP 백엔드까지 전달되는지 확인합니다. `--resolve`는 SNI와 HTTP Host를 `blog.plura.io`로 유지하며 공인 원본 IP를 시험합니다.

```bash
curl -v --noproxy '*' \
    --resolve blog.plura.io:443:210.116.76.138 \
    --tlsv1.3 --tls-max 1.3 --curves X25519MLKEM768 \
    --cacert /root/blog-origin.crt \
    --connect-timeout 5 --max-time 15 \
    -o /dev/null -w '\nHTTP %{http_code}\n' https://blog.plura.io/
```

### 5.4 실제 xWAF 원본 연동

xWAF의 원본 연결 대상은 `210.116.76.138:443`, SNI와 HTTP Host는 `blog.plura.io`입니다. xWAF의 원본 방향 TLS 클라이언트가 `X25519MLKEM768`을 지원하고 서버 인증서를 신뢰하도록 설정합니다. 실제 xWAF에서 원본으로 보낸 요청에서 PQC 협상, 인증서 검증, HTTP 응답을 확인합니다.

xWAF 출발지의 TCP 443을 허용해야 할 때는 실제 egress CIDR과 `ens224`의 firewalld zone을 확정해 적용합니다. 아래는 IPv4 허용 규칙입니다. xWAF 출발지로 접근을 제한하려면 같은 zone의 기존 `https` 서비스, 443 포트 및 다른 허용 규칙도 함께 확인합니다. [firewalld rich rule 문법](https://firewalld.org/documentation/man-pages/firewalld.richlanguage.html)

```bash
sudo firewall-cmd --get-active-zones
ZONE='__ACTUAL_ZONE__'
XWAF_CIDR='__ACTUAL_XWAF_IPV4_CIDR__'
BIND_IP='210.116.76.138'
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
- 기존 PQC 구성을 갱신한 경우 1.1에서 보존한 설정과 unit 경로에서 직전 버전을 복원합니다. 바이너리와 설정 파일 경로가 일치하는지 확인한 뒤 `haproxy -c`, `systemctl daemon-reload`, 해당 unit 재기동과 `ss` 검사를 수행합니다.
- 자체 서명 서버 인증서를 교체할 때는 새 공개 인증서를 xWAF와 시험 클라이언트의 신뢰 설정에 먼저 추가합니다. 서버 PEM을 교체하고 reload한 뒤 5.3의 검증을 반복합니다.
- OpenSSL 패치 버전을 교체할 때는 새 버전을 별도 경로에 설치하고 그 정적 아카이브로 HAProxy를 다시 빌드합니다. ELF 의존성 확인과 새 루프백 시험을 통과한 바이너리의 경로로 systemd unit을 갱신한 뒤 재기동합니다.

## 7. 대상 장비에서 확인한 결과

2026-12-01에 `138-haproxy`(Rocky Linux 8.10 x86_64)에서 HAProxy 3.4.9와 OpenSSL 3.5.9를 설치하고 동작을 확인했습니다.

| 확인 항목 | 결과 |
|---|---|
| OpenSSL 전체 시험 | 347개 테스트 파일, 4,043개 테스트, `PASS` |
| HAProxy 링크 | 빌드·실행 SSL 라이브러리 OpenSSL 3.5.9, `libssl.so`·`libcrypto.so` 의존성 없음 |
| 성공 연결 | `127.0.0.1:18443`에서 TLS 1.3 + `X25519MLKEM768`, 인증서 검증 성공, HTTP 200 |
| 거절 연결 | X25519 단독, TLS 1.2, 잘못된 호스트 이름 모두 거절 |
| reload | master `73457` 유지, worker `73459`에서 `73510`으로 교체, 네 시험 재통과 |
| 종료 및 기존 상태 비교 | 시험 서비스 `inactive`·`disabled`, 18443 해제, OS OpenSSL·기존 리스너·방화벽·보안 정책이 작업 전과 일치 |
| 운영 443 수신 | `210.116.76.138:443` 및 `10.100.10.138:443`에서 HAProxy 수신 확인 |
| 공인 원본 직접 검증 | Rocky9에서 `Negotiated TLS1.3 group: X25519MLKEM768`, 인증서 검증 성공, `HTTP/1.1 200 OK` 확인 |
| 공인 원본 거절 시험 | 별도의 외부 시험에서 X25519 단독 제안이 `handshake failure`로 거절됨 |
| 실제 xWAF → 고객 HAProxy | 실제 xWAF 발신 요청 검증 대기 |

Rocky9의 공인 원본 직접 시험은 2026-12-01 15:24 KST에 확인했습니다. 설치와 루프백 시험의 서버 로그는 `/var/lib/xwaf-pqc/reports/20261201T043527Z/`에 있습니다.

## 참고 문서

- [QubitSecurity Rocky Linux 8 HAProxy 매뉴얼](https://github.com/QubitSecurity/howto/tree/main/os/rocky8/app/haproxy)
- [HAProxy 3.4 구성 매뉴얼](https://docs.haproxy.org/3.4/configuration.html)
- [HAProxy 3.4 관리 매뉴얼](https://docs.haproxy.org/3.4/management.html)
- [OpenSSL 3.5.9 소스 빌드](https://github.com/openssl/openssl/blob/openssl-3.5.9/INSTALL.md)
