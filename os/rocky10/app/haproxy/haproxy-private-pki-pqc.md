# Rocky Linux 10.3 HAProxy 사설 인증서 설치와 PQC 운영 매뉴얼

HAProxy 3.4.9와 OpenSSL 3.5.10을 설치한 Rocky Linux 10.3에서 사설 CA로 **RSA 3072비트 서버 인증서**를 발급하고, TLS 1.3의 **X25519MLKEM768**을 사용합니다. RSA가 서버 인증을 담당하고, X25519와 ML-KEM-768을 결합한 그룹이 세션 키를 합의합니다. 이 구성에서 양자 내성 적용 범위는 키 교환입니다. **사실 확인 기준일은 2026-12-12 KST**입니다. [IETF 하이브리드 TLS 표준](https://www.rfc-editor.org/rfc/rfc10024.html) · [TLS 1.3 서명 알고리즘](https://www.rfc-editor.org/rfc/rfc8446.html#section-4.2.3)

## 1. 적용 범위와 준비

| 구성 | 이 매뉴얼의 예시 |
|---|---|
| 외부 고객 → 공개 HTTPS | 고객 장비의 신뢰 저장소에서 인정하는 공개 CA 인증서 |
| xWAF → HAProxy HTTPS | xWAF가 사설 루트를 신뢰하고 백엔드 이름을 검증하는 관리 구간 |
| 서버 이름 | origin-pqc.plura.io를 실제 백엔드 SNI 및 검증 이름으로 교체 |
| 루트 CA | 오프라인, 암호화된 RSA 4096 키, 유효기간 5년 |
| 발급 CA | HAProxy와 분리, 암호화된 RSA 3072 키, 유효기간 2년 |
| HAProxy 서버 인증서 | RSA 3072, 서버 인증 용도, 유효기간 90일 |
| 시험 리스너 | 127.0.0.1:18443 |
| 운영 설정·unit | /etc/xwaf-pqc/haproxy.cfg · haproxy-pqc.service |
| 운영 PEM 예시 | /etc/xwaf-pqc/SSL/origin-pqc.plura.io-private.pem |

키 크기와 유효기간은 사설 PKI의 운영 예시입니다. RSA 3072는 약 128비트의 고전적 보안 강도를 제공하며, 신규 RSA 서버 인증서에 적절한 과도기 선택입니다. Let’s Encrypt도 2026-12-03에 RSA 인증서를 요청하는 ACME 클라이언트에 RSA 3072 기본값을 권고했습니다. [NIST SP 800-57 Part 1 Rev. 5, 표 2](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) · [Let’s Encrypt 알고리즘 권고](https://letsencrypt.org/2026/12/03/crypto-algorithms)

인증서의 DNS SAN은 xWAF가 검증하는 백엔드 이름과 맞춥니다. xWAF가 백엔드에 IP로 연결해도 DNS SNI와 DNS 이름 검증을 각각 지정할 수 있습니다. 검증 대상이 IP 주소 자체라면 해당 IP를 SAN의 IP 항목으로 발급합니다. [RFC 9525 서비스 이름 검증](https://www.rfc-editor.org/rfc/rfc9525.html)

아래 HAProxy 명령은 마스터 프로세스가 root로 시작하는 unit과 관리자 Bash를 기준으로 합니다. 실제 바이너리, 실행 계정, 설정 경로와 사용 포트를 확인합니다. 이후 블록은 각 장비에서 지정한 변수를 유지하는 같은 Bash 세션에서 실행합니다.

~~~bash
HA=/opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.10/sbin/haproxy
SSL=/opt/xwaf-pqc/openssl/3.5.10/bin/openssl
CFG=/etc/xwaf-pqc/haproxy.cfg
UNIT=haproxy-pqc.service

"$HA" -vv | grep -E 'HAProxy version|SSL library version|OpenSSL version'
"$SSL" version
"$SSL" list -tls1_3 -tls-groups | grep -w X25519MLKEM768
systemctl show "$UNIT" -p FragmentPath -p User -p ExecStart -p ExecReload
ss -H -ltn '( sport = :443 or sport = :18443 )'
getenforce
~~~

## 2. 사설 CA 초기화

기존 사설 PKI가 있으면 해당 PKI로 §4의 CSR을 처리합니다. 아래는 새 PKI의 **수동 발급 예시**입니다. OpenSSL ca에는 자체 동시 실행 제어가 없으므로 모든 CA 명령을 아래 잠금 함수로 실행합니다. 다수 운영자나 자동화가 필요한 경우에는 발급·감사·폐기를 지원하는 사설 CA 서비스를 사용합니다. [OpenSSL ca 기능과 제한](https://docs.openssl.org/3.5/man1/openssl-ca/)

오프라인 루트에서 아래 블록을 최초 한 번 실행합니다. **별도 발급 CA 장비**에서도 블록을 실행하되 CA_DIR을 그 장비의 $HOME/xwaf-issuing-ca로 지정합니다. 새 세션에서 운영할 때는 CA_DIR, SSL과 ca 함수만 다시 정의합니다. 디렉터리가 이미 존재하면 초기화가 중단됩니다.

~~~bash
CA_DIR="$HOME/xwaf-root-ca"
SSL=openssl
(
    set -euo pipefail
    umask 077
    mkdir -m 0700 "$CA_DIR"
    mkdir -m 0700 "$CA_DIR/private" "$CA_DIR/newcerts" "$CA_DIR/export"
    : > "$CA_DIR/index.txt"
    printf 'unique_subject = no\n' > "$CA_DIR/index.txt.attr"
    "$SSL" rand -hex 16 > "$CA_DIR/serial"
    printf '1000\n' > "$CA_DIR/crlnumber"
    cat > "$CA_DIR/openssl.cnf" <<'CNF'
[ ca ]
default_ca = local_ca

[ local_ca ]
dir = $ENV::CA_DIR
database = $dir/index.txt
new_certs_dir = $dir/newcerts
certificate = $dir/ca.crt
private_key = $dir/private/ca.key
serial = $dir/serial
crlnumber = $dir/crlnumber
default_md = sha256
default_days = 90
default_crl_days = 14
policy = approved_subject
copy_extensions = none

[ approved_subject ]
commonName = supplied

[ req ]
distinguished_name = dn

[ dn ]
commonName = Common Name

[ root_ca ]
basicConstraints = critical,CA:TRUE,pathlen:1
keyUsage = critical,keyCertSign,cRLSign
subjectKeyIdentifier = hash

[ crl_ext ]
authorityKeyIdentifier = keyid:always
CNF
)
ca() {
    CA_DIR="$CA_DIR" flock -x "$CA_DIR/.lock" \
        "$SSL" ca -config "$CA_DIR/openssl.cnf" "$@"
}
~~~

## 3. 오프라인 루트와 발급 CA 구성

### 3.1 루트 인증서 생성

루트 장비에서 키의 암호를 대화형 프롬프트에 입력합니다. 루트 키와 CA 상태 백업은 오프라인에 보관합니다.

~~~bash
(
    set -euo pipefail
    umask 077
    test ! -e "$CA_DIR/private/ca.key"
    test ! -e "$CA_DIR/ca.crt"
    "$SSL" genpkey -algorithm RSA -aes-256-cbc \
        -pkeyopt rsa_keygen_bits:4096 -out "$CA_DIR/private/ca.key"
    CA_DIR="$CA_DIR" "$SSL" req -new -x509 -sha256 -days 1825 \
        -config "$CA_DIR/openssl.cnf" -extensions root_ca \
        -subj '/CN=xWAF Private Root CA 01' \
        -key "$CA_DIR/private/ca.key" -out "$CA_DIR/ca.crt"
    "$SSL" x509 -in "$CA_DIR/ca.crt" -noout -subject -dates -sha256 -fingerprint
)
~~~

### 3.2 발급 CA CSR 생성과 서명

발급 CA 장비에서 다음 블록을 실행합니다. issuing.csr만 루트 장비의 CA_DIR에 전달하고, SHA-256을 별도 채널로 대조합니다.

~~~bash
(
    set -euo pipefail
    umask 077
    test ! -e "$CA_DIR/private/ca.key"
    "$SSL" genpkey -algorithm RSA -aes-256-cbc \
        -pkeyopt rsa_keygen_bits:3072 -out "$CA_DIR/private/ca.key"
    "$SSL" req -new -sha256 -subj '/CN=xWAF Private Issuing CA 01' \
        -key "$CA_DIR/private/ca.key" -out "$CA_DIR/issuing.csr"
    sha256sum "$CA_DIR/issuing.csr"
)
~~~

루트에서 CSR의 서명, 공개키와 승인한 이름을 확인합니다. **CRL_BASE를 검증 클라이언트에서 접근할 실제 게시 주소로 교체**하고 서명합니다. 이 주소는 발급된 인증서에서 폐기 목록을 찾을 때 사용합니다. 중간 CA의 pathlen:0은 그 아래의 추가 중간 CA를 제한합니다. [RFC 5280 인증서 경로](https://www.rfc-editor.org/rfc/rfc5280.html#section-4.2.1.9) · [OpenSSL X.509 확장](https://docs.openssl.org/3.5/man5/x509v3_config/)

~~~bash
CRL_BASE=http://pki.example.internal/crl
(
    set -euo pipefail
    umask 077
    test "$CRL_BASE" != 'http://pki.example.internal/crl'
    test ! -e "$CA_DIR/export/issuing-ca.crt"
    "$SSL" req -in "$CA_DIR/issuing.csr" -noout -verify -subject
    "$SSL" req -in "$CA_DIR/issuing.csr" -noout -pubkey |
        "$SSL" rsa -pubin -text -noout | grep -F 'Public-Key: (3072 bit)'
    "$SSL" x509 -in "$CA_DIR/ca.crt" -noout -checkend "$((731 * 86400))"
    cat > "$CA_DIR/issuing-ext.cnf" <<EOF
[ issuing_ca ]
basicConstraints = critical,CA:TRUE,pathlen:0
keyUsage = critical,keyCertSign,cRLSign
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid:always
crlDistributionPoints = URI:$CRL_BASE/xwaf-root-ca.crl
EOF
    ca -notext -days 730 -extfile "$CA_DIR/issuing-ext.cnf" -extensions issuing_ca \
        -in "$CA_DIR/issuing.csr" -out "$CA_DIR/export/issuing-ca.crt"
    "$SSL" verify -x509_strict -trusted "$CA_DIR/ca.crt" "$CA_DIR/export/issuing-ca.crt"
    cp -- "$CA_DIR/ca.crt" "$CA_DIR/export/root-ca.crt"
)
~~~

root-ca.crt와 issuing-ca.crt를 발급 CA 장비로 전달합니다. 루트 지문을 오프라인 기록과 대조한 후 CA_DIR에 root-ca.crt를 두고, issuing-ca.crt는 ca.crt로 설치합니다. 발급 CA에서 인증서와 개인키의 공개키가 일치하는지 확인합니다.

~~~bash
(
    set -euo pipefail
    cert_pub=$("$SSL" x509 -in "$CA_DIR/ca.crt" -noout -pubkey)
    key_pub=$("$SSL" pkey -in "$CA_DIR/private/ca.key" -pubout)
    test "$cert_pub" = "$key_pub"
    "$SSL" verify -x509_strict -trusted "$CA_DIR/root-ca.crt" "$CA_DIR/ca.crt"
)
~~~

## 4. RSA 3072 서버 인증서 발급

### 4.1 HAProxy에서 키와 CSR 생성

NAME을 실제 백엔드 DNS 이름으로 지정합니다. HAProxy가 무인 기동할 때 사용하는 개인키는 root 전용 디렉터리에서 생성합니다. 서버 키는 TLS 종료 서버에 보관하고 **server.csr**만 발급 CA에 전달합니다.

~~~bash
NAME=origin-pqc.plura.io
KEY_HOME=/root/xwaf-pki-work
install -d -m 0700 "$KEY_HOME"
REQ_DIR=$(mktemp -d "$KEY_HOME/request.XXXXXXXX")
(
    set -euo pipefail
    umask 077
    "$SSL" genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:3072 \
        -out "$REQ_DIR/server.key"
    "$SSL" req -new -sha256 -subj "/CN=$NAME" -addext "subjectAltName=DNS:$NAME" \
        -key "$REQ_DIR/server.key" -out "$REQ_DIR/server.csr"
    "$SSL" req -in "$REQ_DIR/server.csr" -noout -verify -subject
    sha256sum "$REQ_DIR/server.csr"
)
~~~

### 4.2 발급 CA에서 승인된 SAN으로 서명

발급 CA에서 아래 첫 세 줄로 작업 디렉터리를 만든 뒤, 전달받은 server.csr을 그 안에 둡니다. CSR 지문, 승인된 요청 이름과 RSA 3072 공개키를 대조합니다. CA는 승인된 SAN을 자체 프로필에 기록합니다. TLS 1.3 서버 인증용 프로필의 키 사용은 digitalSignature, 확장 키 사용은 serverAuth입니다. [RFC 8446 서버 인증서](https://www.rfc-editor.org/rfc/rfc8446.html#section-4.4.2.2)

~~~bash
NAME=origin-pqc.plura.io
CRL_BASE=http://pki.example.internal/crl
ISSUE_DIR=$(mktemp -d "$CA_DIR/request.XXXXXXXX")
# 승인된 server.csr을 $ISSUE_DIR/server.csr에 놓은 뒤 다음 블록을 실행합니다.
(
    set -euo pipefail
    umask 077
    test "$CRL_BASE" != 'http://pki.example.internal/crl'
    [[ "$NAME" =~ ^[a-z0-9]([a-z0-9-]*[a-z0-9])?(\.[a-z0-9]([a-z0-9-]*[a-z0-9])?)+$ ]]
    test ! -e "$ISSUE_DIR/server.crt"
    sha256sum "$ISSUE_DIR/server.csr"
    "$SSL" req -in "$ISSUE_DIR/server.csr" -noout -verify -subject
    "$SSL" req -in "$ISSUE_DIR/server.csr" -noout -pubkey |
        "$SSL" rsa -pubin -text -noout | grep -F 'Public-Key: (3072 bit)'
    for cert in "$CA_DIR/ca.crt" "$CA_DIR/root-ca.crt"; do
        "$SSL" x509 -in "$cert" -noout -checkend "$((91 * 86400))"
    done
    cat > "$ISSUE_DIR/server-ext.cnf" <<EOF
[ server_leaf ]
basicConstraints = critical,CA:FALSE
keyUsage = critical,digitalSignature
extendedKeyUsage = serverAuth
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid:always
subjectAltName = DNS:$NAME
crlDistributionPoints = URI:$CRL_BASE/xwaf-issuing-ca.crl
EOF
    ca -notext -days 90 -extfile "$ISSUE_DIR/server-ext.cnf" -extensions server_leaf \
        -in "$ISSUE_DIR/server.csr" -out "$ISSUE_DIR/server.crt"
    "$SSL" verify -x509_strict -purpose sslserver -verify_hostname "$NAME" \
        -trusted "$CA_DIR/root-ca.crt" -untrusted "$CA_DIR/ca.crt" "$ISSUE_DIR/server.crt"
)
~~~

server.crt, issuing-ca.crt(발급 CA의 ca.crt), root-ca.crt를 HAProxy의 REQ_DIR로 전달합니다. 발급 이력에 이름, 일련번호, 만료 시각, 승인자와 배포 대상을 기록합니다.

## 5. 신뢰 배포, 폐기 확인과 PEM 생성

### 5.1 CRL 생성과 배포

최초 사용 전에 두 CA의 인증서 폐기 목록(CRL)을 게시합니다. 각 CA에서 아래 블록을 실행합니다. 루트는 CRL_NAME을 xwaf-root-ca, CRL_DAYS를 180으로 사용합니다. 발급 CA는 xwaf-issuing-ca와 14를 사용합니다. 서명된 DER 파일을 §3.2와 §4.2에서 지정한 URL에 게시합니다. 게시 실패와 nextUpdate를 감시하고, 예시로 루트는 30일 전, 발급 CA는 3일 전에 갱신합니다. [OpenSSL CRL 옵션](https://docs.openssl.org/3.5/man1/openssl-ca/#crl-options) · [RFC 5280 CRL](https://www.rfc-editor.org/rfc/rfc5280.html#section-5)

~~~bash
CRL_NAME=xwaf-root-ca
CRL_DAYS=180
(
    set -euo pipefail
    umask 077
    out=$(mktemp -d "$CA_DIR/export/crl.XXXXXXXX")
    ca -gencrl -crlexts crl_ext -crldays "$CRL_DAYS" -out "$out/$CRL_NAME.crl.pem"
    "$SSL" crl -in "$out/$CRL_NAME.crl.pem" -noout -verify -CAfile "$CA_DIR/ca.crt"
    "$SSL" crl -in "$out/$CRL_NAME.crl.pem" -outform DER -out "$out/$CRL_NAME.crl"
    "$SSL" crl -in "$out/$CRL_NAME.crl.pem" -noout -issuer -lastupdate -nextupdate
    printf '게시 산출물 %s\n' "$out/$CRL_NAME.crl"
)
~~~

xWAF의 백엔드 TLS 신뢰 저장소에 공개 루트 인증서 root-ca.crt를 등록합니다. 제품이 백엔드별 신뢰 정책을 제공하면 이 구간에 적용합니다. 기존 인증서를 직접 고정하는 방식이면 새 체인으로 전환할 수 있는지 먼저 확인합니다. 실제 폐기 검사는 클라이언트의 검증 설정에 따릅니다.

### 5.2 배포 파일 확인과 PEM 결합

HAProxy에서 두 CRL의 PEM을 REQ_DIR에 xwaf-root-ca.crl.pem, xwaf-issuing-ca.crl.pem 이름으로 놓습니다. DER로 받은 파일은 OpenSSL crl의 -inform DER와 -out 옵션으로 변환할 수 있습니다. 신뢰 루트, 체인, 호스트 이름, 폐기 상태와 키 쌍을 확인한 뒤 **서버 인증서 → 중간 CA 인증서 → 서버 개인키** 순서로 묶습니다. 루트 인증서는 클라이언트의 신뢰 저장소에 배포합니다. [HAProxy crt 옵션](https://docs.haproxy.org/3.4/configuration.html#5.1-crt) · [OpenSSL 인증서 검증](https://docs.openssl.org/3.5/man1/openssl-verify/)

~~~bash
(
    set -euo pipefail
    umask 077
    cd "$REQ_DIR"
    cat xwaf-root-ca.crl.pem xwaf-issuing-ca.crl.pem > crls.pem
    "$SSL" verify -x509_strict -purpose sslserver -verify_hostname "$NAME" \
        -trusted root-ca.crt -untrusted issuing-ca.crt \
        -CRLfile crls.pem -crl_check_all server.crt
    "$SSL" x509 -in server.crt -noout -subject -issuer -serial -dates \
        -ext subjectAltName,extendedKeyUsage -sha256 -fingerprint
    "$SSL" x509 -in server.crt -pubkey -noout |
        "$SSL" pkey -pubin -text -noout | grep -F 'Public-Key: (3072 bit)'
    cert_pub=$("$SSL" x509 -in server.crt -pubkey -noout)
    key_pub=$("$SSL" pkey -in server.key -pubout)
    test "$cert_pub" = "$key_pub"
    cat server.crt issuing-ca.crt server.key > site.pem
    chmod 0600 site.pem
)
~~~

## 6. 루프백 시험과 운영 반영

### 6.1 루프백에서 PQC 협상 확인

운영과 같은 바이너리로 임시 HAProxy를 실행합니다. 인증서 체인, 서버 이름, TLS 1.3, 하이브리드 그룹과 HTTP 응답을 확인합니다. X25519만 제안한 연결, TLS 1.2 연결과 잘못된 이름은 각각 거절되어야 합니다. 루프백 리스너는 시험이 끝나면 정리됩니다. [HAProxy TLS 그룹 설정](https://docs.haproxy.org/3.4/configuration.html#5.1-curves) · [OpenSSL s_client](https://docs.openssl.org/3.5/man1/openssl-s_client/)

~~~bash
(
    set -euo pipefail
    umask 077
    test -z "$(ss -H -ltn 'sport = :18443')"
    canary=$(mktemp -d "$KEY_HOME/canary.XXXXXXXX")
    cat > "$canary/haproxy.cfg" <<EOF
global
    maxconn 32
defaults
    mode http
    timeout connect 5s
    timeout client 10s
    timeout server 10s
frontend pqc_private_canary
    bind 127.0.0.1:18443 ssl crt $REQ_DIR/site.pem ssl-min-ver TLSv1.3 ssl-max-ver TLSv1.3 curves X25519MLKEM768 alpn http/1.1
    http-request return status 200 content-type text/plain string "private-pqc-ok"
EOF
    "$HA" -c -f "$canary/haproxy.cfg"
    "$HA" -db -f "$canary/haproxy.cfg" > "$canary/server.log" 2>&1 &
    pid=$!
    trap 'kill "$pid" 2>/dev/null || true; wait "$pid" 2>/dev/null || true' EXIT
    for attempt in 1 2 3 4 5; do
        kill -0 "$pid"
        if [ -n "$(ss -H -ltn 'sport = :18443')" ]; then break; fi
        sleep 1
    done
    test -n "$(ss -H -ltn 'sport = :18443')"

    conn=(-connect 127.0.0.1:18443 -servername "$NAME" -verifyCAfile "$REQ_DIR/root-ca.crt"
        -no-CAfile -no-CApath -no-CAstore -verify_return_error -brief)
    printf 'GET / HTTP/1.1\r\nHost: %s\r\nConnection: close\r\n\r\n' "$NAME" |
        timeout 15 "$SSL" s_client "${conn[@]}" -tls1_3 -groups X25519MLKEM768 \
            -verify_hostname "$NAME" -ign_eof -ignore_unexpected_eof > "$canary/ok.log" 2>&1
    for expected in 'Protocol version: TLSv1.3' 'Verification: OK' 'HTTP/1.1 200' 'private-pqc-ok'; do
        grep -Fm1 "$expected" "$canary/ok.log"
    done
    grep -Em1 '^(Negotiated TLS1\.3 group|Peer Temp Key|Server Temp Key): X25519MLKEM768([, ]|$)' "$canary/ok.log"

    reject() {
        local label=$1 expected=$2 status=0
        shift 2
        timeout 10 "$SSL" s_client "${conn[@]}" "$@" </dev/null > "$canary/$label.log" 2>&1 || status=$?
        test "$status" -gt 0
        test "$status" -ne 124
        grep -Eim1 "$expected" "$canary/$label.log"
    }
    reject x25519-only 'handshake failure' -tls1_3 -groups X25519 -verify_hostname "$NAME"
    reject tls12 'protocol version' -tls1_2 -groups X25519 -verify_hostname "$NAME"
    reject wrong-name 'hostname mismatch' -tls1_3 -groups X25519MLKEM768 -verify_hostname incorrect.invalid
    printf '시험 로그 %s\n' "$canary"
)
~~~

### 6.2 기존 리스너에 적용

새 루트를 신뢰하는 xWAF가 TLS 1.3과 X25519MLKEM768을 지원하는지 실제 장비로 확인합니다. 운영 변경은 한 작업자가 이어서 수행합니다. 아래 명령은 새 PEM을 설치하고 기존 설정과 같은 경로의 이전 PEM을 백업합니다. 처음 적용할 때는 기존 공개 PEM을 원래 경로에 보관합니다.

~~~bash
PEM=/etc/xwaf-pqc/SSL/origin-pqc.plura.io-private.pem
BACKUP=$(mktemp -d "$KEY_HOME/deploy.XXXXXXXX")
(
    set -euo pipefail
    umask 077
    systemctl is-active --quiet "$UNIT"
    test -d "$(dirname "$PEM")"
    cp -a -- "$CFG" "$BACKUP/haproxy.cfg"
    if [ -f "$PEM" ]; then cp -a -- "$PEM" "$BACKUP/site.pem"; fi
    tmp=$(mktemp "$(dirname "$PEM")/.private-pem.XXXXXXXX")
    trap 'rm -f -- "$tmp"' EXIT
    install -o root -g root -m 0600 "$REQ_DIR/site.pem" "$tmp"
    mv -fT -- "$tmp" "$PEM"
    restorecon "$PEM"
    printf '복구 파일 %s\n' "$BACKUP"
)
~~~

처음 적용할 때는 전환할 **내부 바인드**의 crt를 새 PEM으로 지정합니다. 192.0.2.10은 문서용 주소이므로 현재 리스너의 실제 내부 주소를 사용합니다. 기존 애플리케이션의 ALPN, ACL, 백엔드 요구사항을 확인합니다. 공개 리스너는 공개 CA 인증서 경로를 사용합니다.

~~~haproxy
bind 192.0.2.10:443 ssl crt /etc/xwaf-pqc/SSL/origin-pqc.plura.io-private.pem ssl-min-ver TLSv1.3 ssl-max-ver TLSv1.3 curves X25519MLKEM768 alpn http/1.1
~~~

설정 검사에 성공하면 해당 unit을 reload합니다. unit의 ExecReload가 원하는 바이너리와 설정을 참조하는지 §1에서 확인합니다. [HAProxy 관리 가이드](https://docs.haproxy.org/3.4/management.html)

~~~bash
"$HA" -c -f "$CFG" &&
    systemctl reload "$UNIT" &&
    systemctl is-active "$UNIT"
journalctl -u "$UNIT" --since '-5 min' --no-pager
~~~

관리 또는 실제 xWAF 경로에서 새 TLS 연결을 열어 확인합니다. TARGET에는 전환한 내부 IP와 포트를 적습니다. TLS 그룹과 검증 결과를 확인하고, 제공된 인증서 지문이 발급본과 일치하는지 점검합니다. 실제 xWAF 요청의 응답과 로그도 함께 확인합니다.

~~~bash
TARGET=192.0.2.10:443
(
    set -euo pipefail
    test "$TARGET" != '192.0.2.10:443'
    probe=(-connect "$TARGET" -servername "$NAME" -verify_hostname "$NAME" -verify_return_error
        -verifyCAfile "$REQ_DIR/root-ca.crt" -no-CAfile -no-CApath -no-CAstore
        -tls1_3 -groups X25519MLKEM768)
    timeout 15 "$SSL" s_client "${probe[@]}" -brief </dev/null
    served=$(timeout 15 "$SSL" s_client "${probe[@]}" -showcerts </dev/null |
        "$SSL" x509 -noout -sha256 -fingerprint)
    expected=$("$SSL" x509 -in "$REQ_DIR/server.crt" -noout -sha256 -fingerprint)
    test "$served" = "$expected"
    printf '운영 인증서 %s\n' "$served"
)
~~~

### 6.3 장애 복구

신규 검증이 실패하면 유효하고 키 유출 이력이 없는 직전 구성을 사용합니다. 백업한 설정을 복원하고, 같은 PEM 경로를 갱신한 경우 이전 PEM도 복원합니다. 첫 적용 때 추가한 PEM의 정리는 기존 바인드가 복구된 뒤 진행합니다.

~~~bash
(
    set -euo pipefail
    restore_file() (
        set -e
        source=$1
        target=$2
        tmp=$(mktemp "$(dirname "$target")/.rollback.XXXXXXXX")
        trap 'rm -f -- "$tmp"' EXIT
        cp -a -- "$source" "$tmp"
        mv -fT -- "$tmp" "$target"
        restorecon "$target"
    )
    if [ -f "$BACKUP/site.pem" ]; then restore_file "$BACKUP/site.pem" "$PEM"; fi
    restore_file "$BACKUP/haproxy.cfg" "$CFG"
    "$HA" -c -f "$CFG"
    systemctl reload "$UNIT"
    systemctl is-active "$UNIT"
)
~~~

복구 후 직전 신뢰 체인으로 새 연결을 열고 이전 인증서 지문과 애플리케이션 응답을 확인합니다.

## 7. 갱신, 폐기와 구형 고객 운영

| 상황 | 운영 절차 |
|---|---|
| 서버 인증서 만료 접근 | 예시로 30일 전 갱신을 시작하고 14일·7일 전에 미완료 건을 알립니다. §4에서 새 키·CSR을 만들고 §5–6 순서로 검증·교체합니다. |
| 서버 키 유출 | 새 키로 교체하고 기존 인증서를 발급한 CA에서 아래 명령으로 폐기합니다. 새 CRL 게시 후 폐기 검사를 강제한 클라이언트에서 거절되는지 확인합니다. |
| CA 만료 또는 교체 | 새 루트를 먼저 배포하고 새 인증서 체인으로 전환합니다. 이전 체인 사용 현황과 CRL 제공 기간을 확인한 뒤 이전 신뢰를 제거합니다. 루트 키 유출 시 신뢰 저장소를 별도로 교체합니다. |
| 발급 상태 백업 | 동일한 CA 잠금을 사용해 설정, 인증서, index, serial, crlnumber, newcerts와 암호화된 CA 키를 일관된 시점으로 백업합니다. 별도 복구 환경에서 DB와 CRL 재발행을 점검합니다. |
| TLS 1.0 고객 | 고객 장비가 협상할 수 있는 가장 높은 버전을 확인합니다. TLS 1.0이 필수라면 고객 전용 접점에서 RSA 인증서, 공통 암호 제품군, SNI 지원과 신뢰 체인을 시험합니다. |

TLS 1.0은 IETF가 폐기했고 OpenSSL 3.x 기본 보안 정책에서 제한합니다. 구형 고객의 TLS_RSA 제품군에는 RSA 키 교환용 keyEncipherment가 필요합니다. 해당 요건이 있다면 고객 전용 접점의 인증서 프로필과 암호 정책을 별도로 검증합니다. PQC 리스너는 TLS 1.3과 하이브리드 그룹을 사용합니다. [TLS 1.0 폐기 표준](https://www.rfc-editor.org/rfc/rfc8996.html) · [RSA 키 교환의 인증서 요건](https://www.rfc-editor.org/rfc/rfc5246.html#section-7.4.2) · [OpenSSL 3.5 마이그레이션 문서](https://docs.openssl.org/3.5/man7/ossl-guide-migration/)

폐기 예시의 대상은 발급 CA 기록에서 확인한 인증서 파일입니다.

~~~bash
ca -revoke "$ISSUE_DIR/server.crt" -crl_reason keyCompromise
# §5.1의 발급 CA CRL 생성 및 게시 절차를 이어서 실행합니다.
~~~

## 8. Let’s Encrypt의 2027년 전환 계획

| 발표·예정일 | 확인한 내용 | 운영 적용 |
|---|---|---|
| 2026-12-03 발표 | ML-DSA 기반 Merkle Tree Certificates(MTC)의 **일반 제공 목표는 2027년 2월 초**입니다. 구현 진척과 브라우저·루트 프로그램과의 조율에 따라 일정이 달라집니다. | 일반 제공 공지와 실제 발급 프로필을 확인한 후 시험합니다. [공식 발표](https://letsencrypt.org/2026/12/03/crypto-algorithms) |
| 2026-12-10 발표 | ISRG는 MTC 구현을 앞당겨 진행 중이라고 밝혔습니다. | 공개 인증 인프라 전환 계획으로 추적합니다. [ISRG 연말 서한](https://letsencrypt.org/2026/12/10/eoy-letter-2026) |
| 2027-02-10 예정 | Let’s Encrypt 신규·갱신 인증서의 기본 유효기간이 64일로 단축됩니다. | 공개 인증서 갱신 주기와 만료 알림을 점검합니다. 사설 인증서 유효기간은 내부 정책을 따릅니다. [64일 유효기간 공지](https://letsencrypt.org/2026/10/07/64-day-certs.html) |

공개 MTC를 적용할 때는 **ACME 발급 도구의 프로필 지원**, **HAProxy와 TLS 라이브러리의 제공 기능**, **실제 고객 클라이언트의 신뢰·검증 동작**을 확인합니다. OpenSSL의 ML-DSA 구현과 MTC 제공 기능의 지원 여부는 각각 확인합니다. [OpenSSL 3.5 릴리스](https://www.openssl-library.org/news/openssl-3.5-notes/) · [IETF MTC 초안](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/) · [NCSC TLS 지침](https://www.ncsc.gov.uk/guidance/using-tls-to-protect-data)

## 9. 운영 승인 기록

| 확인 대상 | 기록할 결과 |
|---|---|
| 인증서 | SAN, RSA 3072, serverAuth, 일련번호, 만료일, SHA-256 지문, 키 일치 |
| 신뢰와 폐기 | 실제 xWAF의 신뢰 등록, CRL 조회·유효기간, 폐기 인증서 거절 결과 |
| HAProxy | 사용한 바이너리·설정 경로, 설정 검사 및 reload 결과, 제공된 인증서 지문 |
| TLS·HTTP | TLS 1.3, X25519MLKEM768, 서버 이름 확인, 실제 HTTP 응답, 음성 시험 결과 |
| 복구 | 이전 인증서 만료일, 백업 경로, 복구 후 연결 확인 결과 |

### 작성 시 검증 범위

격리된 Linux의 OpenSSL 3.0.13에서 루트·발급 CA와 RSA 3072 서버 인증서 발급, 서버 이름·용도·키 쌍·CRL 검증, 같은 이름의 갱신, 기존 인증서 폐기를 재현했습니다. OpenSSL 3.5.6 루프백 시험에서는 RSA-PSS 서버 서명과 TLS 1.3 X25519MLKEM768 키 교환, 인증서 검증, HTTP 200을 확인했습니다. X25519 단독, TLS 1.2와 잘못된 이름은 거절되었습니다. HAProxy 3.4.9와 OpenSSL 3.5.10 조합의 시험 절차는 첨부 설치 문서의 구성을 기준으로 했으며, 이 매뉴얼의 사설 체인을 설치한 대상 서버에서 §6을 실행해 실제 리스너와 xWAF 경로를 확인합니다.
