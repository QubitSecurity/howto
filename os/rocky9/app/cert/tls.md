# 사설 TLS 인증서 발급 및 HAProxy 적용

이 절차는 Linux CA 서버 한 대에서 루트 CA와 사이트 인증서를 발급하고, HAProxy에는 운영용 PEM 하나를 전달하는 방식입니다. 예시는 `example.com`과 `*.example.com`을 포함하며, 루트 CA 키와 사이트 키 모두 RSA 3072비트를 사용합니다. 실제 배포 전에 예시 도메인, SSH 계정, IP, 경로를 환경에 맞게 바꾸세요. Linux 명령은 Bash에서 실행하세요.

현재 인증서와 PEM이 이미 준비된 환경에서는 필요한 적용·검증 단계로 이동하세요. 이미 클라이언트에 등록한 루트 CA로 새 사이트 인증서를 발급할 때는 1단계를 건너뛰고 기존 `rootCA.crt`와 `rootCA.key`를 사용합니다.

## 1. 루트 CA 생성

**CA 서버**에서 관리자 권한으로 실행하세요. 이 단계는 최초 한 번만 수행합니다. 작업 폴더가 이미 있으면 `mkdir`에서 멈춥니다.

```bash
(
  set -euo pipefail
  umask 077
  mkdir -m 700 /root/private-ca
  cd /root/private-ca

  cat > root-ca.cnf <<'EOF'
[req]
distinguished_name = dn
prompt = no
x509_extensions = root_ca

[dn]
C = KR
O = Example Organization
CN = Example Private Root CA

[root_ca]
basicConstraints = critical,CA:TRUE,pathlen:0
keyUsage = critical,keyCertSign,cRLSign
subjectKeyIdentifier = hash
EOF

  openssl genpkey -algorithm RSA -aes-256-cbc \
    -pkeyopt rsa_keygen_bits:3072 -out rootCA.key

  openssl req -x509 -new -key rootCA.key -sha256 -days 3650 \
    -config root-ca.cnf -out rootCA.crt

  openssl x509 -in rootCA.crt -noout -subject -dates \
    -ext basicConstraints,keyUsage
  openssl x509 -in rootCA.crt -noout -sha256 -fingerprint
)
```

`rootCA.key`를 만들 때 설정한 암호를 이후 서명 시 입력합니다. `bad decrypt`가 발생하면 CA 서버에서 `openssl pkey -in /root/private-ca/rootCA.key -check -noout`으로 키 암호를 확인하세요. 사이트 발급 중 남은 폴더는 구분해 두고, 재시도할 때 새 `SITE_DIR`를 사용합니다. 출력에서 `CA:TRUE, pathlen:0`과 `Certificate Sign, CRL Sign`을 확인하세요. [OpenSSL 루트 인증서 생성 및 확장 설정](https://docs.openssl.org/3.0/man5/x509v3_config/)

## 2. 같은 서버에서 사이트 인증서 발급

**CA 서버**에서 계속 실행합니다. 갱신할 때는 `SITE_DIR`에 새 작업 폴더 이름을 정하고, 3단계의 PEM 생성과 SCP 명령에도 그 폴더 경로를 사용하세요. 사이트 키는 HAProxy가 무인으로 reload할 수 있도록 암호 입력이 없는 형태로 만들고, 작업 폴더와 파일 권한으로 보호합니다.

```bash
(
  set -euo pipefail
  umask 077
  CA_DIR=/root/private-ca
  SITE_DIR="$CA_DIR/site-issue"

  test -s "$CA_DIR/rootCA.key"
  test -s "$CA_DIR/rootCA.crt"
  mkdir -m 700 "$SITE_DIR"
  cd "$SITE_DIR"

  openssl genpkey -algorithm RSA \
    -pkeyopt rsa_keygen_bits:3072 -out example.com.key

  openssl req -new -key example.com.key -sha256 \
    -subj '/C=KR/O=Example Organization/CN=example.com' -out example.com.csr

  cat > server.ext <<'EOF'
[server_cert]
basicConstraints = critical,CA:FALSE
keyUsage = critical,digitalSignature,keyEncipherment
extendedKeyUsage = serverAuth
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid,issuer
subjectAltName = @alt_names

[alt_names]
DNS.1 = example.com
DNS.2 = *.example.com
EOF

  openssl x509 -req -in example.com.csr \
    -CA "$CA_DIR/rootCA.crt" -CAkey "$CA_DIR/rootCA.key" \
    -CAserial "$CA_DIR/rootCA.srl" -CAcreateserial \
    -out example.com.crt -days 397 -sha256 \
    -extfile server.ext -extensions server_cert

  for name in example.com blog.example.com; do
    openssl verify -CAfile "$CA_DIR/rootCA.crt" -purpose sslserver \
      -verify_hostname "$name" example.com.crt
  done

  openssl x509 -in example.com.crt -noout -subject -issuer -dates \
    -ext basicConstraints,extendedKeyUsage,subjectAltName
  openssl x509 -in example.com.crt -noout -sha256 -fingerprint
)
```

두 검증이 모두 `OK`이고, SAN에 `DNS:example.com`와 `DNS:*.example.com`가 있는지 확인하세요. 와일드카드는 `blog.example.com`처럼 한 단계 아래 이름을 포함합니다. `example.com`에는 별도 SAN이 필요하며, `a.b.example.com`도 별도로 지정해야 합니다. 마지막에 표시된 **사이트 인증서 SHA-256 지문**은 적용 확인에 사용합니다. [OpenSSL 인증서 발급](https://docs.openssl.org/3.0/man1/openssl-x509/) · [OpenSSL 인증서 검증](https://docs.openssl.org/3.0/man1/openssl-verify/)

## 3. HAProxy용 PEM 만들고 전달하기

**CA 서버**에서 사이트 인증서와 사이트 개인키의 공개키 지문이 일치하는지 확인한 뒤, 인증서를 앞에 두고 PEM을 만듭니다. 이 구성에서는 루트 CA가 사이트 인증서를 직접 서명하므로 PEM에는 **사이트 인증서와 사이트 개인키** 두 블록만 들어갑니다. [HAProxy 인증서 설정](https://docs.haproxy.org/2.6/configuration.html#5.1-crt)

```bash
(
  set -euo pipefail
  umask 077
  cd /root/private-ca/site-issue

  cert_public=$(openssl x509 -in example.com.crt -pubkey -noout |
    openssl pkey -pubin -outform DER | sha256sum)
  key_public=$(openssl pkey -in example.com.key -pubout -outform DER |
    sha256sum)
  test "$cert_public" = "$key_public"

  set -o noclobber
  cat example.com.crt example.com.key > example.com.pem
  chmod 600 example.com.pem
  grep '^-----BEGIN ' example.com.pem
)
```

표시는 `BEGIN CERTIFICATE`, `BEGIN PRIVATE KEY` 순서입니다. `example.com.pem`에는 개인키가 들어 있으므로, 인증된 SSH 전송 경로를 사용하세요. 아래 예시에서 호스트 이름이 해석되지 않으면 관리용 SSH 주소로 바꿉니다.

```bash
HAPROXY_SSH=deploy@haproxy.example.com
ssh "$HAPROXY_SSH" 'mkdir -p -m 700 ~/tls-inbox && chmod 700 ~/tls-inbox' &&
scp -p /root/private-ca/site-issue/example.com.pem \
  "$HAPROXY_SSH:tls-inbox/"
```

## 4. HAProxy에 적용하고 확인하기

### 운영 PEM 경로 확인

**HAProxy 서버**에서 관리자 권한으로 실행합니다. 먼저 실행 중인 프로세스의 `-f` 옵션에서 구성 파일과 디렉터리를 확인하고, 443번 `bind` 줄이 참조하는 `crt-list` 경로를 찾으세요. 아래 예시는 `/etc/haproxy/haproxy.cfg`와 `/etc/haproxy/conf.d`를 함께 사용합니다. 명령에 나오는 인증서 목록 경로와 구성 검사 옵션은 실제 환경에 맞추세요.

```bash
ps -eo pid,args | grep '[h]aproxy'
awk 'NF && $1 !~ /^#/ { print NR ": " $0 }' /etc/haproxy/certs/crt-list.txt
systemctl show haproxy.service -p CanReload -p ExecReload
```

목록 줄에서 `example.com`와 대상 하위 도메인에 사용되는 **실제 PEM 파일 경로**를 찾으세요. 같은 PEM이 다른 이름에도 쓰인다면 새 인증서의 SAN으로 그 이름들을 검증하세요. 아래 명령은 목록에 있는 **기존 PEM 파일 하나를 같은 경로에서 교체**하는 경우입니다. 파일 추가나 SNI 규칙 변경이 필요한 환경에서는 해당 목록 설정을 먼저 확인하세요. [HAProxy 인증서 목록과 SNI](https://docs.haproxy.org/2.6/configuration.html#5.1-crt-list)

### 기존 PEM 백업과 교체

`PEM_PATH`를 위에서 확인한 운영 경로로 지정하세요. `SOURCE_PEM`은 실제 수신 위치입니다. `EXPECTED_FINGERPRINT`에는 2단계에서 기록한 사이트 인증서의 SHA-256 값만 입력하세요. 일치할 때 기존 파일의 소유권·권한·보안 속성을 복사한 임시 파일로 교체합니다. 출력되는 **백업 경로**와 **기존 지문**을 기록하세요.

```bash
(
  set -euo pipefail
  umask 077
  PEM_PATH='/path/to/active/example.com.pem'
  SOURCE_PEM=/home/deploy/tls-inbox/example.com.pem
  EXPECTED_FINGERPRINT='2단계에서 기록한 사이트 인증서 SHA-256 값'

  test -s "$PEM_PATH"
  test -s "$SOURCE_PEM"
  SOURCE_FINGERPRINT=$(openssl x509 -in "$SOURCE_PEM" -noout -sha256 \
    -fingerprint | cut -d= -f2)
  if [[ "$SOURCE_FINGERPRINT" != "$EXPECTED_FINGERPRINT" ]]; then
    echo '수신한 PEM의 인증서 지문이 발급본과 다릅니다.' >&2
    exit 1
  fi
  PEM_PATH=$(realpath -e -- "$PEM_PATH")
  BACKUP_DIR=$(mktemp -d /root/haproxy-cert-backup.XXXXXX)
  cp -a -- "$PEM_PATH" "$BACKUP_DIR/previous.pem"
  printf '백업 PEM: %s\n' "$BACKUP_DIR/previous.pem"
  openssl x509 -in "$BACKUP_DIR/previous.pem" -noout -sha256 -fingerprint

  NEXT_PEM=$(mktemp -- "$PEM_PATH.new.XXXXXX")
  cp -a -- "$PEM_PATH" "$NEXT_PEM"
  cat -- "$SOURCE_PEM" > "$NEXT_PEM"
  mv -fT -- "$NEXT_PEM" "$PEM_PATH"
  openssl x509 -in "$PEM_PATH" -noout -sha256 -fingerprint
)
```

운영 파일 지문이 2단계의 새 사이트 인증서 지문과 일치하는지 확인하세요. 루트 CA가 바뀌는 환경이면 영향을 받는 클라이언트에 5단계의 루트 신뢰 등록을 먼저 마치세요. `CanReload=yes`를 확인하고, 실행 중인 서비스와 같은 설정 경로로 검사해서 성공한 경우 reload합니다. [HAProxy 구성 검사와 reload](https://www.haproxy.com/blog/testing-your-haproxy-configuration)

```bash
/usr/sbin/haproxy -c -Ws \
  -f /etc/haproxy/haproxy.cfg -f /etc/haproxy/conf.d &&
  systemctl reload haproxy.service &&
  systemctl is-active haproxy.service
```

### 실제 TLS 응답 확인

`rootCA.crt`가 있는 **관리용 Linux PC 또는 CA 서버**에서 실행하세요. `HAPROXY_IP`를 이 배포의 실제 접속 IP로 바꾸고, `ROOT_CRT`에 공개 루트 인증서 경로를 지정합니다. 두 연결의 지문이 모두 2단계의 새 사이트 인증서 지문과 같아야 합니다.

```bash
(
  set -eo pipefail
  HAPROXY_IP='192.0.2.10'
  ROOT_CRT=/root/private-ca/rootCA.crt

  for name in example.com blog.example.com; do
    printf '\n%s\n' "$name"
    openssl s_client -connect "$HAPROXY_IP:443" \
      -servername "$name" -verify_hostname "$name" \
      -CAfile "$ROOT_CRT" -verify_return_error -showcerts </dev/null |
      openssl x509 -noout -issuer -sha256 -fingerprint
  done

  curl --noproxy blog.example.com \
    --resolve "blog.example.com:443:$HAPROXY_IP" \
    --cacert "$ROOT_CRT" -v https://blog.example.com/
)
```

`curl --cacert`가 `openssl s_client -CAfile`에 해당합니다. 위 curl은 프록시 설정이 있어도 해당 호스트만 직접 접속하고, URL 호스트 이름을 유지한 채 지정된 HAProxy IP로 연결합니다. 응답이 서비스에서 기대하는 HTTP 상태나 리디렉션인지 확인하세요. TLS 1.3 또는 PQC 그룹 협상 확인은 별도입니다. 해당 기능을 검증할 환경에서 양쪽이 지원하는 경우에만 `s_client -tls1_3 -groups X25519MLKEM768` 옵션을 추가하세요. [OpenSSL TLS 클라이언트](https://docs.openssl.org/3.0/man1/openssl-s_client/) · [curl 옵션](https://curl.se/docs/manpage.html)

### 실패 시 복구

설정 검사나 reload가 실패하면 `journalctl -u haproxy.service -n 40 --no-pager`로 오류를 확인하세요. 라이브 지문이 예상과 다르면 먼저 연결 IP, SNI, `crt-list.txt`의 선택 경로를 확인하세요. 기존 인증서로 돌아갈 때는 아래 두 경로를 실제 값으로 지정합니다.

```bash
(
  set -euo pipefail
  PEM_PATH='/path/to/active/example.com.pem'
  BACKUP_PEM='/root/haproxy-cert-backup.XXXXXX/previous.pem'

  test -s "$BACKUP_PEM"
  PEM_PATH=$(realpath -e -- "$PEM_PATH")
  RESTORE_PEM=$(mktemp -- "$PEM_PATH.restore.XXXXXX")
  cp -a -- "$BACKUP_PEM" "$RESTORE_PEM"
  mv -fT -- "$RESTORE_PEM" "$PEM_PATH"

  /usr/sbin/haproxy -c -Ws \
    -f /etc/haproxy/haproxy.cfg -f /etc/haproxy/conf.d
  systemctl reload haproxy.service
)
```

기존 인증서가 신뢰되던 방식으로 다시 접속하고, 라이브 지문을 백업 시 기록한 기존 지문과 대조하세요. 별도로 `crt-list.txt`를 변경했다면 구성 검사 전에 그 목록도 백업본으로 복원합니다.

## 5. Windows 11 Firefox 및 EDR에 배포

세 대상에 전달하는 기본 파일은 **CA 서버의 `/root/private-ca/rootCA.crt`**입니다. 공개 인증서라 전달할 수 있습니다. 수신자가 다른 인증서를 신뢰하도록 바꿔치기되는 일을 막기 위해, CA 서버에서 확인한 루트 인증서 SHA-256 지문을 별도의 신뢰할 수 있는 채널로 전달하세요. [루트 CA 지문 확인 지침](https://www.rfc-editor.org/rfc/rfc9810.html#section-6.7.2)
Windows 11, Firefox, EDR에 전달하는 인증서 파일은 **CA 서버의 `/root/private-ca/rootCA.crt` 하나**입니다. 수신자가 등록 전에 대조할 수 있도록, CA 서버에서 확인한 루트 인증서 SHA-256 지문을 별도의 신뢰할 수 있는 채널로 알려주세요. [루트 CA 지문 확인 지침](https://www.rfc-editor.org/rfc/rfc9810.html#section-6.7.2)

### Windows 11과 Chrome

`rootCA.crt`를 그대로 사용합니다. 관리자 권한으로 `certlm.msc`를 열고 **로컬 컴퓨터 → 신뢰할 수 있는 루트 인증 기관 → 인증서**에서 가져오기 마법사를 실행하세요. `.cer` 제출이 필요한 도구를 쓸 때는 CA 서버에서 아래 명령으로 DER 사본을 만들면 됩니다. 두 형식의 인증서 지문은 같습니다. [Microsoft 인증서 저장소](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/local-machine-and-current-user-certificate-stores) · [OpenSSL 인증서 인코딩](https://docs.openssl.org/3.0/man1/openssl-x509/)
PowerShell에서 받은 `rootCA.crt`의 SHA-256 지문을 확인하세요. 아래 경로는 파일을 저장한 위치에 맞게 바꿉니다. [Microsoft X.509 인증서 데이터 문서](https://learn.microsoft.com/dotnet/api/system.security.cryptography.x509certificates.x509certificate2.rawdata)

```bash
cd /root/private-ca
openssl x509 -in rootCA.crt -outform DER -out rootCA.cer
```

Windows에서 OpenSSL 없이 PEM `.crt`의 인증서 지문을 대조하려면 임시 DER 파일을 만들어 SHA-256을 계산하세요. 받은 DER `.cer`에는 `Get-FileHash`를 바로 실행할 수 있습니다. 출력에서 콜론 서식만 다를 수 있습니다. [Microsoft Certutil 문서](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/certutil)

```powershell
certutil -decode C:\Temp\rootCA.crt C:\Temp\root-check.der
Get-FileHash -Algorithm SHA256 C:\Temp\root-check.der
$cert = [System.Security.Cryptography.X509Certificates.X509Certificate2]::new('C:\Temp\rootCA.crt')
$sha256 = [System.Security.Cryptography.SHA256]::Create()
[BitConverter]::ToString($sha256.ComputeHash($cert.RawData)).Replace('-', ':')
```

지문이 일치하면 관리자 권한으로 `certlm.msc`를 열고 **로컬 컴퓨터 → 신뢰할 수 있는 루트 인증 기관 → 인증서**에서 `rootCA.crt`를 가져오세요. [Microsoft 인증서 저장소](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/local-machine-and-current-user-certificate-stores)

### Mozilla Firefox

Windows에서 **설치한 타사 루트 인증서를 자동으로 신뢰**하는 옵션이 활성화되어 있으면 시스템에 등록한 CA를 사용할 수 있습니다. Firefox 프로필에 직접 추가할 때는 **설정 → 개인 정보 및 보안 → 인증서 보기 → Authorities(인증 기관) → 가져오기**에서 `rootCA.crt`를 선택하고 웹사이트 식별에 대한 신뢰를 설정하세요. 이 가져오기는 CA 인증서용입니다. `CA:FALSE`인 기존 사이트 인증서를 선택하면 인증 기관으로 가져올 수 없다는 오류가 뜹니다. [Mozilla Firefox 사설 CA 설정](https://support.mozilla.org/en-US/kb/setting-certificate-authorities-firefox)

### EDR 에이전트 개발자

개발자에게 **`rootCA.crt`, 루트 SHA-256 지문, 테스트 호스트 이름과 포트**를 전달하세요. Windows 시스템 신뢰를 사용하는 빌드는 위 시스템 저장소에 등록하고, 자체 CA 저장소를 쓰는 빌드는 에이전트의 CA 설정에 추가합니다. 인증서 핀닝을 이미 사용한다면 교체에 맞춰 해당 설정을 확인하세요. 실제 에이전트 서비스에서 체인과 호스트 이름을 모두 검증해 연결되는지 확인합니다.

## 6. 보관할 것과 전달할 것

| 위치 또는 대상 | 파일 |
| --- | --- |
| CA 서버 | 암호화된 `rootCA.key`와 보호된 백업, `rootCA.crt`, `rootCA.srl`, `root-ca.cnf`. 발급 기록으로 `example.com.csr`, `example.com.crt`와 `server.ext`를 보관합니다. |
| HAProxy 서버 | 사이트 키가 포함된 운영 `example.com.pem`과 이전 PEM 백업. |
| Windows 11, Firefox, EDR 개발자 | 공개 `rootCA.crt` 또는 같은 인증서의 DER `.cer` 사본, 루트 인증서 지문. |
| Windows 11, Firefox, EDR 개발자 | 공개 인증서 파일 `rootCA.crt` 하나. 루트 SHA-256 지문은 별도 채널로 전달합니다. |

루트 개인키는 CA 서버와 보호된 백업에 보관하세요. 사이트 개인키가 들어 있는 `example.com.key`와 `example.com.pem`은 운영자만 접근할 수 있게 유지합니다. 롤백용 PEM을 확보하고 새 인증서의 적용 확인까지 마치면 CA 서버의 임시 사이트 키·PEM 사본과 HAProxy 수신 폴더의 중복 PEM을 정리할 수 있습니다. [X.509 개인키 보호 지침](https://www.rfc-editor.org/rfc/rfc5280.html#section-8)

공개 저장소에는 문서와 예시 설정을 올리세요. 실제 배포 파일인 개인키, 키가 포함된 PEM, 인증서 및 백업은 각 환경에서 관리합니다.
