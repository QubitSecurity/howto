# xWAF ↔ HAProxy Gateway 사설 PKI·PQC 운영 매뉴얼
**인증서·TLS 인증 서명·키 교환 적용 / ChatGPT Desktop 실행용**

- 개정: v2.0 · 2026-12-13 KST
- 대상: **xWAF TLS Client ↔ HAProxy 기반 Managed Origin Gateway TLS Server**
- 기준 첨부: `haproxy-private-pki-pqc(2).md`, `xwaf_landing_page_ko_v12.html`
- 기준 조합: 첨부의 Rocky Linux 10.3 / HAProxy 3.4.9 / OpenSSL 3.5.10. 실제 설치 상태·연결 라이브러리·기능은 실행 전에 확인한다.
- 목표: 새 ML-DSA-65 사설 PKI + TLS 1.3 / ML-DSA 인증 서명 / X25519MLKEM768 하이브리드 키 교환.
- 서버 인증서: **90일**, 만료 **30일 전 갱신 시작**, **Gateway 노드별 개인키 현지 생성·보관**.

이 문서는 기존 RSA 사설 인증서 발급 절차를 새 PQC 인증 체계로 바꾼 개정본이다. 기존 RSA CA의 키를 재사용하지 않고 별도 PKI 세대를 만든다. 문서의 명령은 역할별 장비에서 단계적으로 실행한다. 이 파일 전체를 하나의 셸 스크립트로 실행하지 않는다.

최신 v12 랜딩의 구간·키 관리·90일 정책을 따른다. v12가 설명하던 “키 교환 PQC”에 **인증서와 인증 서명 PQC를 추가하는 구현 목표**다. 실제 노드에서 검증하기 전에는 서비스 적용 완료로 표시하지 않는다.

## 0. ChatGPT Desktop 실행 지시

이 문서와 작업 대상 접속 정보를 제공하고 아래처럼 지시한다. 읽기 전용 조사로 알아낼 수 있는 값은 직접 확인한다. 실제 접속 권한이나 필수 업무 값이 없을 때만 누락 항목을 구체적으로 요청한다.

~~~text
이 문서에 따라 xWAF ↔ HAProxy 기반 xWAF Gateway 구간에
인증서·CA/CRL 서명·TLS 인증 서명·키 교환까지 PQC를 적용해 주세요.

실제 xWAF와 Gateway의 실행 바이너리·TLS 라이브러리·서비스·설정·노드 목록을
먼저 조사하고, 이 문서의 입력표와 작업 대상을 확정해 주세요.
새 ML-DSA-65 Root/Issuing CA와 Gateway별 서버 인증서를 구성하고,
Gateway 개인키는 해당 노드에서 생성·보관해 주세요.

격리 시험 → 실제 xWAF 엔진의 시험 연결 → 운영 반영 → 노드별 검증 순서로
작업을 완료해 주세요. TLS 1.3, mldsa65, X25519MLKEM768,
TLS_AES_256_GCM_SHA384를 확인하고, 잘못된 이름·신뢰·폐기 상태와
일반 알고리즘만 가능한 연결이 거절되는지 확인해 주세요.

작업 범위는 이 원본 연결 구간입니다. 기존 공개 HTTPS/Let's Encrypt와
Gateway 뒤 고객 웹 서버의 인증서·통신 방식은 이번 변경에 포함하지 않습니다.
기본은 서버 인증 TLS이며 mTLS는 별도로 선택된 경우의 확장입니다.

지원되지 않는 기능을 RSA/ECDSA나 일반 X25519로 대체하여 완료 처리하지 마세요.
실제 운영 설정, 적용 노드, 인증서 지문, TLS 결과, 갱신·CRL 운영,
복구 상태와 미완료 항목을 보고해 주세요.
개인키·암호·토큰과 개인키가 든 PEM은 채팅이나 결과 ZIP에 넣지 마세요.
~~~

### 실행 순서

| No. | 단계 | 다음 단계로 진행할 조건 |
|---:|---|---|
| 1 | 1–2장: 범위·입력·실행 환경 확인 | 실제 양단과 CA 역할, 관리 경로, TLS 기능 확인 |
| 2 | 3–6장: ML-DSA PKI·노드별 인증서·CRL 준비 | 체인·알고리즘·SAN·기간·용도·키 쌍·CRL 검증 성공 |
| 3 | 7장: 같은 HAProxy 바이너리의 격리 리스너 시험 | PEM 로드 및 PQC 전체 핸드셰이크, 음성 시험 성공 |
| 4 | 8장: 실제 xWAF 원본 TLS 엔진 시험 | 올바른 대상 접속 성공, 잘못된 대상·폐기 인증서 거절 |
| 5 | 9장: 단계적 운영 반영·복구 확인 | 모든 대상 노드에 정상 적용, 실제 업무 응답 확인 |
| 6 | 10–11장: 운영·완료 보고 | 갱신·CRL 담당/일정·증빙·미완료 상태 기록 |

## 1. 적용 범위, 인증서 이름과 암호 프로필

### 1.1 통신·인증 역할

**xWAF가 TLS 접속을 시작하는 클라이언트이고, 고객 HAProxy Gateway가 TLS 서버다.** 요청과 응답은 같은 TLS 연결로 보호한다. 기본 구성은 xWAF가 Gateway 서버의 신원을 검증하는 TLS다.

이번 작업의 변경 대상은 해당 원본 연결, 새 CA 발급 환경, 신뢰·CRL 배포다. 사용자 브라우저 ↔ xWAF 공개 HTTPS, Gateway ↔ 고객 웹 서버, Keepalived/VIP 토폴로지 재설계는 범위에 포함하지 않는다. 기존 이중화 노드와 VIP를 통해 정상 연결되는지 확인하는 작업은 포함한다.

이 구간은 HAProxy가 TLS를 종료하는 `bind ... ssl` 구성이어야 한다. 순수 TCP 패스스루라면 실제 TLS 종료 위치부터 확인한다. `mode tcp`에서도 `bind ... ssl`로 TLS를 종료할 수 있으므로, “L4”라는 이름만으로 종료 여부를 판단하지 않는다.

사설 CA는 고객/테넌트와 PKI 세대에 연결하여 관리하고, 해당 사이트·원본의 xWAF 신뢰 정책에만 등록한다. 같은 CA를 다른 테넌트에 자동 공유하지 않는다.

### 1.2 파일 이름과 배포 위치

| No. | 정확한 역할·이름 | 파일 | 보관·배포 |
|---:|---|---|---|
| 1 | xWAF PQC Root CA 인증서 | `root-ca.crt` | xWAF 원본 연결의 신뢰 기준. CA·검증 장비에도 공개 사본 보관 |
| 2 | xWAF PQC Root CA 개인키 | CA 디렉터리의 `private/ca.key` | 오프라인 루트 CA 영역만 |
| 3 | xWAF PQC Issuing CA 인증서 | `issuing-ca.crt` | Gateway가 서버 체인에 포함; CA·검증 장비도 보관 |
| 4 | xWAF PQC Issuing CA 개인키 | 발급 CA 디렉터리의 `private/ca.key` | 별도 발급 CA 영역만 |
| 5 | xWAF Gateway Server 인증서 | `server.crt` | 해당 Gateway; xWAF에는 관리 메타데이터/공개 사본을 보관할 수 있음 |
| 6 | xWAF Gateway Server 개인키 | `server.key` | 생성한 Gateway에만 보관. 노드 간 공유하지 않음 |
| 7 | Gateway 인증서 발급 요청 | `server.csr` | Gateway → 발급 CA |
| 8 | HAProxy 서버 인증서 묶음 | `site.pem` | 서버 인증서 + 발급 CA 인증서 + 서버 개인키. **Gateway 전용 비밀 파일** |
| 9 | xWAF 폐기 검사용 CRL 묶음 | `crls.pem` | 루트 CA CRL + 발급 CA CRL. xWAF에 최신본 배포 |
| 10 | xWAF Client 인증서·개인키 | 기본 구성에서는 발급하지 않음 | mTLS 확장 시 별도 `clientAuth` 프로필로 관리 |

`rootCA.cer` 또는 `plura-rootca.crt`라는 이름은 다른 CA의 파일일 수 있다. 파일명 대신 지문과 CA 키를 대조한다. **기존 RSA 루트 파일을 이름만 바꾸어 새 PQC 루트로 사용하지 않는다.** 인증서는 공개 가능하지만, 신뢰 등록 전에 루트의 출처와 SHA-256 지문을 확인한다.

### 1.3 이번에 고정할 암호 프로필

| No. | 항목 | 목표 |
|---:|---|---|
| 1 | Root / Issuing / Gateway 키 | `ML-DSA-65` |
| 2 | 인증서·CSR·CRL 서명 | `ML-DSA-65` |
| 3 | TLS CertificateVerify | `mldsa65` |
| 4 | TLS 버전 | TLS 1.3 |
| 5 | 키 교환 그룹 | `X25519MLKEM768` |
| 6 | TLS 1.3 암호 제품군 | `TLS_AES_256_GCM_SHA384` |
| 7 | 운영 최종 정책 | 위 조건 필수. 고전 서명·고전 키 교환으로 자동 대체하지 않음 |
| 8 | Root / Issuing / Server 기간 | 1,825일 / 730일 / 90일 |
| 9 | 서버 인증서 용도 | `CA:FALSE`, `digitalSignature`, `serverAuth`, 승인된 DNS SAN |
| 10 | 기본 인증 모드 | `server-only` |

ML-DSA의 키 생성 이름과 TLS 이름은 다르다. 키 생성은 `-algorithm ML-DSA-65`, TLS 서명 제한은 `-sigalgs mldsa65`다. ML-DSA-87 등 다른 조합을 쓰려면 체인·TLS 허용 알고리즘까지 함께 재검증한다. [S1–S4]

ML-DSA는 서명, X25519MLKEM768은 키 합의, AES-256-GCM은 데이터 암호화 역할이다. SHA-256 인증서 지문·파일 무결성 해시와 ML-DSA 서명을 혼동하지 않는다.

## 2. 실행 환경과 사전 확인

### 2.1 작업 입력표

다음 값은 현황에서 확인하여 작업 기록에 남긴다. 문서의 `.invalid` 도메인과 `192.0.2.0/24` 주소는 자리표시자이며 그대로 적용하지 않는다.

| No. | 입력 | 확인 내용 |
|---:|---|---|
| 1 | 고객/테넌트·사이트·원본·Gateway ID | 적용 대상과 새 PKI 세대 식별자 |
| 2 | xWAF 실제 원본 TLS 엔진 | 실행 파일/컨테이너 이미지, 버전, 연결 TLS 라이브러리·provider |
| 3 | HAProxy 실행 환경 | 실제 바이너리·설정·실행 계정·unit 또는 컨테이너 배포 방식 |
| 4 | xWAF 노드와 Gateway 노드 | 각 노드 주소·포트, VIP/LB 주소, 실제 연결 매트릭스 |
| 5 | 관리 접속·데이터 경로 | 승인된 SSH/관리 경로, xWAF egress와 Gateway 수신 주소 |
| 6 | SNI·인증서 검증 이름 | 하나의 승인된 DNS 이름을 기본으로 사용. IP 접속이어도 DNS SNI/검증 이름 지정 |
| 7 | HTTP Host·점검 URL | 현재 서비스의 Host, 안전한 읽기 전용 URL, 기대 응답 코드 |
| 8 | Root·Issuing CA 장비 | Gateway와 분리된 역할, 저장 경로, 키 보호/백업 방식 |
| 9 | CRL 게시·배포 방식 | URL, xWAF의 로컬 PEM 경로, 배포 주기·담당·감시 |
| 10 | 배포와 복구 | 기존 설정/PEM/신뢰/CRL 백업, 변경 revision, 노드 순서 |
| 11 | 인증 모드 | 기본 server-only. mTLS가 선택되었는지 별도 기록 |
| 12 | 실행 증빙 위치 | 비밀을 제외한 보고서·검증 로그 저장 경로 |

SNI/검증 이름과 HTTP Host는 용도가 다르다. 예를 들어 연결 대상은 Gateway IP, 검증 이름은 `origin-pqc.customer.example`, HTTP Host는 실제 서비스 도메인일 수 있다. 기존 애플리케이션 라우팅에 맞는 값을 사용한다. DNS 이름을 검증하는 본문 절차와 달리 IP 자체를 검증해야 한다면 IP SAN과 클라이언트의 IP 검증 절차로 조정한다. [S5]

### 2.2 Gateway 읽기 전용 점검

아래 경로는 기존 첨부의 예시다. 실제 실행 중인 unit/컨테이너와 다르면 조사한 값을 사용한다. 이 문서는 OS OpenSSL을 덮어쓰거나 공유 시스템 라이브러리를 바꾸는 설치 지시가 아니다. 미지원 바이너리는 격리 경로/이미지의 지원 빌드로 준비하고 동일 시험을 통과시킨다.

~~~bash
HA=/opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.10/sbin/haproxy
SSL=/opt/xwaf-pqc/openssl/3.5.10/bin/openssl
CFG=/etc/xwaf-pqc/haproxy.cfg
UNIT=haproxy-pqc.service

test -x "$HA"
test -x "$SSL"
"$HA" -vv
"$SSL" version -a
"$SSL" list -providers
"$SSL" list -signature-algorithms
"$SSL" list -tls-signature-algorithms
"$SSL" list -tls1_3 -tls-groups
systemctl show "$UNIT" -p FragmentPath -p User -p ExecStart -p ExecReload
ss -H -ltn
getenforce
timedatectl show -p NTPSynchronized
~~~

`ML-DSA-65`, TLS `mldsa65`, `X25519MLKEM768`의 지원 여부를 확인한다. 목록 확인은 사전 조건이며 **실제 인증서 로드와 핸드셰이크 시험을 대체하지 않는다**. `haproxy -vv`의 빌드/실행 OpenSSL 버전을 모두 기록한다. 다른 `openssl` CLI가 동작해도 HAProxy의 지원이 입증되지는 않는다.

설정과 프로세스는 해당 서비스에 한정하여 조사한다. 인증서 키 내용, 환경 변수 전체, 토큰이 섞인 설정을 채팅에 덤프하지 않는다. SELinux/방화벽을 끄는 방법으로 시험을 통과시키지 말고 필요한 파일 레이블과 승인된 연결 경로를 맞춘다.

진단 명령에는 Bash, OpenSSL, `flock`, `timeout`, `ss`, `awk`, `sha256sum`, `rg`가 필요하다. `rg`가 없으면 출력 검사는 동등한 `grep -E`/`grep -F`로 수행한다. 도구 미설치를 암호 정책 실패로 기록하지 않는다.

### 2.3 xWAF와 CA 사전 조건

- xWAF: **실제 데이터플레인에서 원본 HTTPS를 수행하는 엔진**을 찾는다. NGINX이면 그 바이너리의 `-V`, 컨테이너 이미지, 실제 로딩 라이브러리, 원본 TLS 설정을 확인한다. 관리 서버의 CLI 시험만으로 대신하지 않는다.
- 양단: ML-DSA 인증서 체인 검증, ML-DSA TLS 인증, X25519MLKEM768, 지정 cipher suite, CRL 검증 기능을 각각 확인한다.
- CA: 이 문서의 수동 OpenSSL CA 예시는 ML-DSA를 지원하는 OpenSSL 3.5 계열을 사용한다. HSM/PKCS#11/원격 CA를 쓰면 키 생성·CSR/인증서/CRL 서명과 백업까지 해당 구현에서 확인한다.
- 시간: 발급 CA와 양단의 시간이 맞아야 한다. 잘못된 시각을 인증서 검증 해제로 해결하지 않는다.
- 운영 중인 CA가 RSA이면 3장의 **별도 ML-DSA PKI 세대**를 만든다. 이미 승인된 ML-DSA PKI가 있으면 알고리즘·체인·기간·CRL·테넌트 범위를 검증한 뒤 재사용할 수 있다.
- CA 키의 암호는 대화형으로 입력하거나 승인된 비밀 공급 방식으로 제공한다. `-pass pass:...`, 채팅, 셸 명령 기록에 실물 암호를 넣지 않는다.

아래 CA 단계는 **오프라인 Root / 별도 Issuing / Gateway** 역할로 나뉜다. 장비를 바꾸거나 SSH 세션을 다시 열면 해당 역할의 `SSL`, `CA_DIR`, `NAME` 등 변수를 다시 설정한다.

## 3. ML-DSA-65 사설 CA 초기화

이 절의 대상은 **xWAF가 TLS 클라이언트이고 고객 Gateway의 HAProxy가 TLS 서버인 구간**입니다. 루트 CA, 발급 CA, Gateway는 구분된 실행 환경입니다. CA 개인키는 xWAF나 Gateway로 전달하지 않습니다. 기존 RSA CA에서 발급한 인증서는 이 절의 새 ML-DSA-65 체인을 대신할 수 없습니다.

| No. | 실행 환경 | 개인키·인증서 | 기본 유효기간 |
|---:|---|---|---|
| 1 | 오프라인 루트 CA | AES-256-CBC로 암호화한 ML-DSA-65 루트 개인키, 자체 서명한 루트 인증서 | 1,825일, 약 5년 |
| 2 | Gateway와 분리된 발급 CA | AES-256-CBC로 암호화한 ML-DSA-65 발급 CA 개인키, 루트가 서명한 발급 CA 인증서 | 730일, 약 2년 |
| 3 | 고객 Gateway | Gateway에서 생성한 ML-DSA-65 서버 개인키, 발급 CA가 서명한 서버 인증서 | 90일 |
| 4 | xWAF | 공개 루트 CA 인증서를 담은 백엔드 전용 신뢰 저장소 | CA 교체 정책에 따름 |

아래 CA 절차는 소규모 수동 운영 예시입니다. 발급·폐기·감사 자동화에서는 동일한 정책을 CA 서비스에 구현합니다. `openssl ca`는 자체 동시 실행 제어가 없으므로 **모든 발급·폐기·CRL 생성은 `ca` 함수를 통해 실행**합니다. 이 함수는 CA별 파일 잠금을 사용합니다. [OpenSSL ca](https://docs.openssl.org/3.5/man1/openssl-ca/)

### 3.1 CA 장비에서 실행 환경 선택

**오프라인 루트 CA 장비**에서 새 Bash 세션을 열 때 다음을 실행합니다. `SSL`은 이 장비에 설치한 검증된 OpenSSL 3.5 이상 바이너리로 지정합니다. Gateway의 바이너리 경로를 CA 장비에 그대로 적용하지 않습니다.

~~~bash
CA_DIR="$HOME/xwaf-pqc-root-ca-v2"
SSL=openssl
"$SSL" version
"$SSL" list -signature-algorithms
~~~

**별도 발급 CA 장비**에서는 위 블록 대신 다음을 실행합니다.

~~~bash
CA_DIR="$HOME/xwaf-pqc-issuing-ca-v2"
SSL=openssl
"$SSL" version
"$SSL" list -signature-algorithms
~~~

두 장비 모두 `ML-DSA-65`를 지원해야 합니다. 위 경로는 한 테넌트·한 PKI 세대의 예시입니다. 여러 테넌트를 같은 CA 호스트에서 관리하면 승인된 테넌트 식별자를 경로와 CA 운영 기록에 추가하여 분리합니다. 새 CA 디렉터리의 `pqc`·`v2` 표기는 기존 RSA CA의 상태와 키를 분리하기 위한 이름입니다. 기존 CA 디렉터리를 재사용하지 않습니다. 선택한 장비에서 다음 함수를 정의합니다. **새 세션에서는 위 역할별 변수 설정과 아래 함수 정의를 다시 실행**합니다. 이후의 초기화 블록은 다시 실행하지 않습니다.

~~~bash
ca() {
    (
        umask 077
        test -f "$CA_DIR/openssl.cnf" || exit 1
        CA_DIR="$CA_DIR" flock -x "$CA_DIR/.lock" \
            "$SSL" ca -config "$CA_DIR/openssl.cnf" "$@"
    )
}
~~~

### 3.2 각 CA의 상태 디렉터리 최초 생성

각 CA 장비에서 최초 한 번만 실행합니다. `mkdir`가 기존 디렉터리를 감지하면 중단하므로 기존 CA 데이터베이스·일련번호를 초기화하지 않습니다. 실패한 초기화를 재시도할 때도 기존 디렉터리를 지우지 말고 생성된 파일과 실패 원인을 먼저 확인합니다.

~~~bash
(
    set -euo pipefail
    umask 077
    command -v flock >/dev/null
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
default_md = default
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
authorityKeyIdentifier = keyid:always

[ crl_ext ]
authorityKeyIdentifier = keyid:always
CNF
)
~~~

ML-DSA에는 RSA 예제의 `-sha256` 서명 옵션을 붙이지 않습니다. CA 설정의 `default_md = default`를 사용합니다. 반면 파일 전송 확인용 `sha256sum`과 인증서 지문 출력의 `-sha256 -fingerprint`는 그대로 사용합니다. 이 지문은 인증서 서명 알고리즘을 RSA로 바꾸지 않습니다. [OpenSSL ML-DSA](https://docs.openssl.org/3.5/man7/EVP_SIGNATURE-ML-DSA/) · [OpenSSL ca의 default_md](https://docs.openssl.org/3.5/man1/openssl-ca/)

## 4. 오프라인 루트와 ML-DSA-65 발급 CA 구성

### 4.1 루트 인증서 생성 — 오프라인 루트 CA

§3.1의 **루트 CA** 환경을 선택한 상태에서 실행합니다. 키 생성·서명 시 표시되는 프롬프트에 암호를 입력합니다. 암호를 명령 인수, 스크립트, 환경변수, 채팅에 넣지 않습니다. CA 개인키와 CA 상태의 백업을 함께 보호하고 루트 키는 오프라인에 보관합니다.

~~~bash
(
    set -euo pipefail
    umask 077
    exec 9>"$CA_DIR/.lock"
    flock -x 9
    test ! -e "$CA_DIR/private/ca.key"
    test ! -e "$CA_DIR/ca.crt"
    "$SSL" genpkey -algorithm ML-DSA-65 -aes-256-cbc \
        -out "$CA_DIR/private/ca.key"
    CA_DIR="$CA_DIR" "$SSL" req -new -x509 -days 1825 \
        -config "$CA_DIR/openssl.cnf" -extensions root_ca \
        -subj '/CN=xWAF Private ML-DSA-65 Root CA 01' \
        -key "$CA_DIR/private/ca.key" -out "$CA_DIR/ca.crt"
    "$SSL" verify -x509_strict -check_ss_sig \
        -trusted "$CA_DIR/ca.crt" "$CA_DIR/ca.crt"
    "$SSL" x509 -in "$CA_DIR/ca.crt" -noout -subject -dates \
        -sha256 -fingerprint
    "$SSL" x509 -in "$CA_DIR/ca.crt" -noout -text |
        awk '/Public Key Algorithm:|Signature Algorithm:/ { print }'
    cp -- "$CA_DIR/ca.crt" "$CA_DIR/export/root-ca.crt"
)
~~~

출력의 `Public Key Algorithm`과 두 `Signature Algorithm`이 모두 `ML-DSA-65`여야 합니다. 공개 루트 인증서의 SHA-256 지문을 별도 신뢰 경로에 기록합니다.

### 4.2 발급 CA 키와 CSR 생성 — 발급 CA

§3.1의 **발급 CA** 환경에서 실행합니다. 암호화된 발급 CA 개인키는 이 장비에 남깁니다. 루트 장비로 전달하는 것은 **`issuing.csr`만**입니다.

~~~bash
(
    set -euo pipefail
    umask 077
    exec 9>"$CA_DIR/.lock"
    flock -x 9
    test ! -e "$CA_DIR/private/ca.key"
    test ! -e "$CA_DIR/issuing.csr"
    "$SSL" genpkey -algorithm ML-DSA-65 -aes-256-cbc \
        -out "$CA_DIR/private/ca.key"
    "$SSL" req -new -subj '/CN=xWAF Private ML-DSA-65 Issuing CA 01' \
        -key "$CA_DIR/private/ca.key" -out "$CA_DIR/issuing.csr"
    "$SSL" req -in "$CA_DIR/issuing.csr" -noout -verify -subject
    sha256sum "$CA_DIR/issuing.csr"
)
~~~

### 4.3 발급 CA CSR 승인과 서명 — 오프라인 루트 CA

루트 장비에서 §3.1의 루트 환경을 다시 확인합니다. 전달받은 CSR을 `$CA_DIR/issuing.csr`에 놓고 SHA-256을 발급 CA 운영자에게 받은 값과 별도 경로로 대조합니다. 아래의 `CRL_BASE`를 실제 게시 주소로 바꿉니다. 예시 주소가 남아 있으면 중단합니다.

CSR의 자체 서명은 요청자가 해당 개인키를 보유함을 검사합니다. 발급 권한·조직 소유권의 승인을 대신하지 않습니다. 다음 블록의 `awk`는 **CSR 공개키 알고리즘과 CSR 자체 서명 알고리즘이 각각 정확히 ML-DSA-65인지** 검사합니다. `copy_extensions = none`이므로 발급 CA 권한과 경로 길이는 CA가 작성한 프로필에서만 부여됩니다.

~~~bash
CRL_BASE=http://pki.example.internal/crl
(
    set -euo pipefail
    umask 077
    test "$CRL_BASE" != 'http://pki.example.internal/crl'
    [[ "$CRL_BASE" =~ ^https?://[^[:space:]]+$ ]]
    test ! -e "$CA_DIR/export/issuing-ca.crt"
    sha256sum "$CA_DIR/issuing.csr"
    "$SSL" req -in "$CA_DIR/issuing.csr" -noout -verify -subject
    "$SSL" req -in "$CA_DIR/issuing.csr" -noout -text |
        awk -F ': ' '
          /Public Key Algorithm:/ { print; p++; if ($2 != "ML-DSA-65") bad=1 }
          /Signature Algorithm:/ { print; s++; if ($2 != "ML-DSA-65") bad=1 }
          END { exit !(p == 1 && s == 1 && !bad) }'
    "$SSL" x509 -in "$CA_DIR/ca.crt" -noout -checkend "$((731 * 86400))"
    cat > "$CA_DIR/issuing-ext.cnf" <<EOF
[ issuing_ca ]
basicConstraints = critical,CA:TRUE,pathlen:0
keyUsage = critical,keyCertSign,cRLSign
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid:always
crlDistributionPoints = URI:$CRL_BASE/xwaf-root-ca.crl
EOF
    ca -notext -days 730 -subj '/CN=xWAF Private ML-DSA-65 Issuing CA 01' \
        -extfile "$CA_DIR/issuing-ext.cnf" -extensions issuing_ca \
        -in "$CA_DIR/issuing.csr" -out "$CA_DIR/export/issuing-ca.crt"
    "$SSL" verify -x509_strict -check_ss_sig \
        -trusted "$CA_DIR/ca.crt" "$CA_DIR/export/issuing-ca.crt"
    cp -- "$CA_DIR/ca.crt" "$CA_DIR/export/root-ca.crt"
)
~~~

`ca`가 표시하는 subject·인증서 내용을 확인한 뒤 승인합니다. 루트 인증서의 남은 수명이 731일보다 짧으면 730일 발급을 중단합니다. 루트를 교체하거나 승인된 짧은 기간으로 다시 설계해야 합니다. OpenSSL이 하위 인증서의 만료일을 자동으로 상위 CA 만료일에 맞추어 줄 것으로 가정하지 않습니다.

### 4.4 발급 CA 인증서 설치 — 발급 CA

루트가 반환한 공개 파일 두 개를 발급 CA 장비의 `$CA_DIR/export/root-ca.crt`, `$CA_DIR/export/issuing-ca.crt`에 놓습니다. 루트 지문을 §4.1에서 기록한 값과 대조한 다음 실행합니다. 프롬프트에는 **발급 CA 개인키의 암호**를 입력합니다.

~~~bash
(
    set -euo pipefail
    umask 077
    exec 9>"$CA_DIR/.lock"
    flock -x 9
    test ! -e "$CA_DIR/ca.crt"
    "$SSL" x509 -in "$CA_DIR/export/root-ca.crt" -noout -sha256 -fingerprint
    cert_pub=$("$SSL" x509 -in "$CA_DIR/export/issuing-ca.crt" -noout -pubkey)
    key_pub=$("$SSL" pkey -in "$CA_DIR/private/ca.key" -pubout)
    test "$cert_pub" = "$key_pub"
    "$SSL" verify -x509_strict -check_ss_sig \
        -trusted "$CA_DIR/export/root-ca.crt" "$CA_DIR/export/issuing-ca.crt"
    cp -- "$CA_DIR/export/root-ca.crt" "$CA_DIR/root-ca.crt"
    cp -- "$CA_DIR/export/issuing-ca.crt" "$CA_DIR/ca.crt"
    "$SSL" x509 -in "$CA_DIR/ca.crt" -noout -text |
        awk '/Public Key Algorithm:|Signature Algorithm:/ { print }'
)
~~~

공개키·서명 알고리즘은 모두 `ML-DSA-65`여야 합니다. 발급 CA 개인키, 루트 CA 개인키, `index.txt`, `serial`, `crlnumber` 및 `newcerts`를 Gateway나 xWAF에 배포하지 않습니다.

## 5. ML-DSA-65 Gateway 서버 인증서 발급

### 5.1 키와 CSR 생성 — 고객 Gateway

서버 개인키는 **Gateway마다 해당 Gateway에서 생성**합니다. `NAME`은 xWAF가 SNI 및 인증서 검증에 사용할 승인된 DNS 이름입니다. 예시인 `origin-pqc.example.invalid`를 실제 현황 조사로 확정한 이름으로 바꾸어야 하며, 예시가 남아 있으면 키 생성·발급 블록이 중단됩니다. 이 실행 예시는 단일 DNS SAN용이며, IP SAN·와일드카드·다중 SAN은 별도 승인 프로필이 필요합니다. Gateway가 무인 기동해야 하므로 서버 키에는 암호를 걸지 않고 root 전용 디렉터리와 파일 권한으로 보호합니다.

새 Gateway 관리자 Bash 세션에서는 `SSL`, `NAME`을 아래처럼 다시 지정합니다. 이어지는 `REQ_DIR` 생성은 **신규 발급 또는 키 교체당 한 번** 수행하며, 이후 단계·세션에서는 출력된 기존 경로를 다시 지정합니다.

~~~bash
SSL=/opt/xwaf-pqc/openssl/3.5.10/bin/openssl
NAME=origin-pqc.example.invalid
KEY_HOME=/root/xwaf-pki-work
install -d -m 0700 "$KEY_HOME"
REQ_DIR=$(mktemp -d "$KEY_HOME/request.XXXXXXXX")
printf 'Gateway 작업 경로: %s\n' "$REQ_DIR"
(
    set -euo pipefail
    umask 077
    test "$NAME" != 'origin-pqc.example.invalid'
    [[ "$NAME" =~ ^[a-z0-9]([a-z0-9-]*[a-z0-9])?(\.[a-z0-9]([a-z0-9-]*[a-z0-9])?)+$ ]]
    test -n "$REQ_DIR"
    test -d "$REQ_DIR"
    test ! -e "$REQ_DIR/server.key"
    "$SSL" genpkey -algorithm ML-DSA-65 -out "$REQ_DIR/server.key"
    "$SSL" req -new -subj "/CN=$NAME" -addext "subjectAltName=DNS:$NAME" \
        -key "$REQ_DIR/server.key" -out "$REQ_DIR/server.csr"
    "$SSL" req -in "$REQ_DIR/server.csr" -noout -verify -subject
    sha256sum "$REQ_DIR/server.csr"
)
~~~

발급 CA로 전달하는 파일은 **`server.csr`만**입니다. `server.key`를 CA나 xWAF에 보내지 않습니다.

### 5.2 요청 준비 — 발급 CA

발급 CA 장비에서 §3.1의 `CA_DIR`, `SSL`, `ca` 함수를 설정합니다. `NAME`은 CSR에 적힌 값을 자동으로 사용하지 않고 발급 요청에서 승인한 값으로 입력합니다. 아래 준비 블록을 실행한 뒤, 전달받은 `server.csr`을 출력된 `$ISSUE_DIR`에 놓습니다.

~~~bash
NAME=origin-pqc.example.invalid
CRL_BASE=http://pki.example.internal/crl
ISSUE_DIR=$(mktemp -d "$CA_DIR/request.XXXXXXXX")
printf 'CA 요청 경로: %s\n' "$ISSUE_DIR"
~~~

새 세션에서 요청 처리를 이어 갈 때는 `ISSUE_DIR`을 기존 경로로 지정합니다. `mktemp`를 다시 실행하면 다른 빈 디렉터리가 생깁니다.

### 5.3 승인한 SAN으로 서명 — 발급 CA

발급 요청의 소유자, Gateway 식별자, 승인 DNS 이름, CSR SHA-256을 확인한 뒤 다음 블록을 실행합니다. CSR에서 SAN·CA 권한을 복사하지 않습니다. 승인한 `NAME`으로 subject와 SAN을 CA가 직접 작성합니다. 서버 인증 프로필은 `CA:FALSE`, `digitalSignature`, `serverAuth`입니다. [RFC 8446 서버 인증서](https://www.rfc-editor.org/rfc/rfc8446.html#section-4.4.2.2)

~~~bash
(
    set -euo pipefail
    umask 077
    test "$CRL_BASE" != 'http://pki.example.internal/crl'
    [[ "$CRL_BASE" =~ ^https?://[^[:space:]]+$ ]]
    test "$NAME" != 'origin-pqc.example.invalid'
    [[ "$NAME" =~ ^[a-z0-9]([a-z0-9-]*[a-z0-9])?(\.[a-z0-9]([a-z0-9-]*[a-z0-9])?)+$ ]]
    test -n "$ISSUE_DIR"
    test -d "$ISSUE_DIR"
    test ! -e "$ISSUE_DIR/server.crt"
    sha256sum "$ISSUE_DIR/server.csr"
    "$SSL" req -in "$ISSUE_DIR/server.csr" -noout -verify -subject
    "$SSL" req -in "$ISSUE_DIR/server.csr" -noout -text |
        awk -F ': ' '
          /Public Key Algorithm:/ { print; p++; if ($2 != "ML-DSA-65") bad=1 }
          /Signature Algorithm:/ { print; s++; if ($2 != "ML-DSA-65") bad=1 }
          END { exit !(p == 1 && s == 1 && !bad) }'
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
    ca -notext -days 90 -subj "/CN=$NAME" \
        -extfile "$ISSUE_DIR/server-ext.cnf" -extensions server_leaf \
        -in "$ISSUE_DIR/server.csr" -out "$ISSUE_DIR/server.crt"
    "$SSL" verify -x509_strict -check_ss_sig -purpose sslserver \
        -verify_hostname "$NAME" -trusted "$CA_DIR/root-ca.crt" \
        -untrusted "$CA_DIR/ca.crt" "$ISSUE_DIR/server.crt"
    cp -- "$CA_DIR/ca.crt" "$ISSUE_DIR/issuing-ca.crt"
    cp -- "$CA_DIR/root-ca.crt" "$ISSUE_DIR/root-ca.crt"
    "$SSL" x509 -in "$ISSUE_DIR/server.crt" -noout -serial -dates \
        -ext subjectAltName,extendedKeyUsage -sha256 -fingerprint
)
~~~

루트 또는 발급 CA의 남은 수명이 91일보다 짧으면 90일 서버 인증서 발급을 중단합니다. CA 교체가 필요한지 판단한 뒤 유효기간 정책을 다시 승인합니다.

Gateway의 기존 `$REQ_DIR`로 공개 파일 `server.crt`, `issuing-ca.crt`, `root-ca.crt`를 반환합니다. 발급 이력에 Gateway 식별자, 승인 DNS 이름, CSR SHA-256, 인증서 일련번호, 만료 시각, 승인자와 배포 대상을 기록합니다. 기본 갱신 시점은 만료 30일 전이며, 갱신 시에도 Gateway에서 새 키와 CSR을 생성합니다.

## 6. ML-DSA-65 CRL, 신뢰 배포와 Gateway PEM 생성

### 6.1 초기 CRL 생성과 정기 갱신 — 각 CA

서비스를 처음 사용하기 전에 **빈 CRL이라도 두 CA에서 생성하고 게시**합니다. 이후 동일한 절차로 주기적으로 갱신하고, 인증서를 폐기하면 즉시 다시 생성합니다. CRL은 해당 CA의 ML-DSA-65 키로 서명합니다. [OpenSSL CRL 옵션](https://docs.openssl.org/3.5/man1/openssl-ca/#crl-options)

루트 CA 장비에서 §3.1의 루트 환경을 선택하고 다음 변수를 설정합니다.

~~~bash
CRL_NAME=xwaf-root-ca
CRL_DAYS=180
~~~

발급 CA 장비에서는 §3.1의 발급 CA 환경을 선택하고 다음 변수를 설정합니다.

~~~bash
CRL_NAME=xwaf-issuing-ca
CRL_DAYS=14
~~~

선택한 CA에서 다음 공통 블록을 실행합니다. CA 개인키 암호를 프롬프트에 입력합니다. `CRL_DAYS`보다 CA 인증서의 남은 수명이 짧으면 중단합니다.

~~~bash
(
    set -euo pipefail
    umask 077
    "$SSL" x509 -in "$CA_DIR/ca.crt" -noout \
        -checkend "$(((CRL_DAYS + 1) * 86400))"
    out=$(mktemp -d "$CA_DIR/export/crl.XXXXXXXX")
    ca -gencrl -crlexts crl_ext -crldays "$CRL_DAYS" \
        -out "$out/$CRL_NAME.crl.pem"
    "$SSL" crl -in "$out/$CRL_NAME.crl.pem" -noout \
        -verify -CAfile "$CA_DIR/ca.crt"
    "$SSL" crl -in "$out/$CRL_NAME.crl.pem" -noout -text |
        awk -F ': ' '
          /Signature Algorithm:/ { print; n++; if ($2 != "ML-DSA-65") bad=1 }
          END { exit !(n == 2 && !bad) }'
    "$SSL" crl -in "$out/$CRL_NAME.crl.pem" -outform DER \
        -out "$out/$CRL_NAME.crl"
    "$SSL" crl -inform DER -in "$out/$CRL_NAME.crl" -noout \
        -verify -CAfile "$CA_DIR/ca.crt" -issuer -lastupdate -nextupdate
    printf 'DER 게시 파일: %s\nPEM 검증 파일: %s\n' \
        "$out/$CRL_NAME.crl" "$out/$CRL_NAME.crl.pem"
)
~~~

출력된 DER 파일을 인증서의 CRL Distribution Points와 정확히 일치하는 `$CRL_BASE/xwaf-root-ca.crl`, `$CRL_BASE/xwaf-issuing-ca.crl`에 각각 게시합니다. PEM 파일은 OpenSSL 검증 및 PEM 기반 클라이언트 설정에 사용합니다. `.crl` 확장자만 바꾸어 DER로 간주하지 않습니다. 파일 내용을 실제 변환해야 합니다.

게시 성공, 클라이언트에서의 실제 다운로드, CRL 서명, `thisUpdate`/`nextUpdate`를 감시합니다. 기본 갱신 여유는 루트 CRL 만료 30일 전, 발급 CA CRL 만료 3일 전입니다. URL이 인증서에 있어도 xWAF의 폐기 검사가 자동 활성화되는 것은 아닙니다. **xWAF 데이터 경로의 CRL 로딩·갱신·만료 처리·폐기 시 연결 거부를 별도 구현하고 검증**해야 합니다.

### 6.2 Gateway에서 받은 파일·체인·키 확인과 PEM 결합

Gateway의 원래 발급 작업 경로 `REQ_DIR`에서 실행합니다. 새 세션에서는 §5.1의 `SSL`, `NAME`과 **이미 생성한 `REQ_DIR` 경로**를 다시 지정합니다. `server.key`는 해당 경로에 원래 생성한 키입니다. CA에서 받은 공개 파일과 두 CRL의 PEM을 다음 이름으로 놓습니다.

| No. | 파일 | 용도 |
|---:|---|---|
| 1 | `server.crt` | ML-DSA-65 Gateway 서버 인증서 |
| 2 | `issuing-ca.crt` | ML-DSA-65 발급 CA 인증서; HAProxy가 전송할 중간 체인 |
| 3 | `root-ca.crt` | ML-DSA-65 루트 CA 인증서; 신뢰 앵커 |
| 4 | `server.key` | Gateway에서만 생성·보관한 ML-DSA-65 서버 개인키 |
| 5 | `xwaf-root-ca.crl.pem` | 루트가 서명한 CRL; 발급 CA의 폐기 상태 확인 |
| 6 | `xwaf-issuing-ca.crl.pem` | 발급 CA가 서명한 CRL; 서버 인증서의 폐기 상태 확인 |

CRL을 DER 파일로 받았다면 다음 블록으로 PEM을 생성합니다. 이미 PEM 파일을 받았다면 건너뜁니다.

~~~bash
(
    set -euo pipefail
    umask 077
    cd "$REQ_DIR"
    "$SSL" crl -inform DER -in xwaf-root-ca.crl -outform PEM \
        -out xwaf-root-ca.crl.pem
    "$SSL" crl -inform DER -in xwaf-issuing-ca.crl -outform PEM \
        -out xwaf-issuing-ca.crl.pem
)
~~~

루트 지문을 별도 신뢰 경로의 기록과 대조한 다음, 체인·호스트 이름·폐기 상태·키 일치·세 인증서의 알고리즘을 확인합니다. SHA-256 지문 확인은 단순히 수신 파일에서 지문을 출력하는 것과 다릅니다. 미리 신뢰한 값과 실제로 대조해야 합니다.

~~~bash
(
    set -euo pipefail
    umask 077
    cd "$REQ_DIR"
    "$SSL" x509 -in root-ca.crt -noout -sha256 -fingerprint
    cat xwaf-root-ca.crl.pem xwaf-issuing-ca.crl.pem > crls.pem
    "$SSL" verify -x509_strict -check_ss_sig -purpose sslserver \
        -verify_hostname "$NAME" -trusted root-ca.crt \
        -untrusted issuing-ca.crt -CRLfile crls.pem -crl_check_all server.crt
    for cert in root-ca.crt issuing-ca.crt server.crt; do
        printf '알고리즘 확인: %s\n' "$cert"
        "$SSL" x509 -in "$cert" -noout -text |
            awk -F ': ' '
              /Public Key Algorithm:/ { print; p++; if ($2 != "ML-DSA-65") bad=1 }
              /Signature Algorithm:/ { print; s++; if ($2 != "ML-DSA-65") bad=1 }
              END { exit !(p == 1 && s == 2 && !bad) }'
    done
    "$SSL" x509 -in server.crt -noout -subject -issuer -serial -dates \
        -ext subjectAltName,extendedKeyUsage -sha256 -fingerprint
    cert_pub=$("$SSL" x509 -in server.crt -pubkey -noout)
    key_pub=$("$SSL" pkey -in server.key -pubout)
    test "$cert_pub" = "$key_pub"
    test ! -e site.pem
    cat server.crt issuing-ca.crt server.key > site.pem
    chmod 0600 site.pem
)
~~~

`site.pem`은 **서버 인증서 → 발급 CA 인증서 → 서버 개인키** 순서입니다. 루트 인증서를 HAProxy가 보내는 체인에 포함하지 않습니다. `site.pem`은 개인키를 포함한 비밀 파일이므로 Gateway 안에서 운영 경로에 설치하며 xWAF로 전달하지 않습니다. [HAProxy crt 옵션](https://docs.haproxy.org/3.4/configuration.html#5.1-crt)

### 6.3 xWAF에 등록하는 공개 파일

xWAF의 이 Gateway 전용 백엔드 신뢰 저장소에는 **`root-ca.crt`**를 등록합니다. xWAF는 Gateway가 보내는 `server.crt → issuing-ca.crt` 체인을 이 루트에 연결하고, 승인된 SAN·유효기간·용도·서명·폐기 상태를 검증합니다. xWAF의 실제 신뢰 저장소와 CRL 적용 방식은 제품의 데이터 경로에 맞추어 구현해야 합니다. 프런트엔드 브라우저 사용자에게 이 사설 루트를 설치하게 하는 절차는 이 문서의 범위에 포함하지 않습니다.

`rootCA.cer`는 별도 역할의 인증서가 아닙니다. 같은 루트 인증서를 이름·인코딩만 달리하여 제공할 때 사용할 수 있는 파일명입니다. 수신 제품이 DER을 요구할 때만 다음처럼 변환합니다. PEM의 `root-ca.crt`를 지원하는 xWAF라면 두 파일을 중복 등록하지 않습니다.

~~~bash
(
    set -euo pipefail
    cd "$REQ_DIR"
    "$SSL" x509 -in root-ca.crt -outform DER -out rootCA.cer
    "$SSL" x509 -inform DER -in rootCA.cer -noout -sha256 -fingerprint
)
~~~

`.crt`·`.cer` 확장자가 암호 알고리즘이나 공개/비밀 여부를 결정하지는 않습니다. 이 절에서 변환하는 파일은 **공개 루트 인증서만**이며 CA 개인키가 아닙니다. 공개 루트 인증서를 배포할 수는 있지만, 신뢰 저장소에 등록하기 전에 출처와 지문의 무결성을 확인해야 합니다.

## 7. HAProxy 검증용 리스너와 PQC 협상

### 7.1 실제 실행 파일과 검증 범위

이 단계의 통과 조건은 **운영에 사용할 HAProxy가 ML-DSA PEM을 읽고 실제 TLS 연결을 완료하는 것**이다. OpenSSL의 알고리즘 목록, 설정 파일 검사, 실제 리스너 시험은 서로 다른 확인 단계다. 설치 경로에 쓰인 버전 번호만으로 통과시키지 않는다. HAProxy는 OpenSSL을 사용하는 빌드여야 하며, 관리 서비스의 실행 파일·환경·provider·공유 라이브러리와 시험 환경을 일치시킨다.

앞 단계에서 정한 `HA`, `SSL`, `NAME`, `REQ_DIR`를 같은 Bash 세션에서 사용한다. `REQ_DIR`에는 `root-ca.crt`, `issuing-ca.crt`, `server.crt`, `server.key`, `site.pem`, `crls.pem`이 있어야 한다. `site.pem`은 leaf → issuing CA → Gateway 개인키 순서이며 루트 인증서는 보내지 않는다. 개인키 원문과 TLS traffic secret은 채팅·로그에 출력하지 않는다.

~~~bash
: "${HA:?실제 HAProxy 실행 파일을 지정하세요}"
: "${SSL:?검증할 OpenSSL 실행 파일을 지정하세요}"
: "${NAME:?승인된 Gateway DNS SAN을 지정하세요}"
: "${REQ_DIR:?Gateway 번들 작업 디렉터리를 지정하세요}"
test "$NAME" != 'origin-pqc.example.invalid'
"$HA" -vv
"$SSL" version -a
"$SSL" list -providers
"$SSL" list -tls1_3 -tls-groups
"$SSL" list -tls1_3 -tls-signature-algorithms
~~~

목록에서 `X25519MLKEM768`과 `mldsa65`를 확인한다. OpenSSL 키 생성 이름 `ML-DSA-65`와 TLS signature scheme 이름 `mldsa65`를 구별한다. 네이티브 ML-DSA와 관련 TLS 기능은 OpenSSL 3.5 계열에 존재하지만 빌드 옵션·provider·실제 연결 결과까지 이 목록이 보장하지는 않는다. [OpenSSL 3.5 ML-DSA](https://docs.openssl.org/3.5/man7/EVP_SIGNATURE-ML-DSA/) · [OpenSSL 3.5 TLS scheme 등록 소스](https://github.com/openssl/openssl/blob/openssl-3.5.0/providers/common/capabilities.c)

인증서 정적 검증에는 모든 체인의 공개키 알고리즘·서명 알고리즘 검사와 승인된 DNS SAN 검사가 포함된다. `-verify_hostname` 하나만으로 SAN 존재까지 증명했다고 쓰지 않는다. 발급 프로필과 별도 SAN 검사로 `NAME`에 대한 DNS SAN을 필수로 만든다. 다음은 최신 두 CA CRL이 번들에 들어 있다는 전제의 경로·용도·이름·폐기 확인이다.

~~~bash
"$SSL" verify -x509_strict -purpose sslserver -verify_hostname "$NAME" \
    -no-CAfile -no-CApath -no-CAstore \
    -trusted "$REQ_DIR/root-ca.crt" \
    -untrusted "$REQ_DIR/issuing-ca.crt" \
    -CRLfile "$REQ_DIR/crls.pem" -crl_check_all \
    "$REQ_DIR/server.crt"
~~~

`openssl verify -CRLfile`은 복수 CRL을 읽을 수 있다. 이 명령의 성공은 준비된 파일의 확인이며, 실제 xWAF가 같은 CRL을 읽어 폐기를 집행한다는 증거는 §8에서 별도로 확보한다. [OpenSSL verify](https://docs.openssl.org/3.5/man1/openssl-verify/)

### 7.2 같은 HAProxy 바이너리로 loopback 리스너 실행

다음 블록은 `127.0.0.1:18443`에만 별도 프로세스를 연다. 기존 서비스 설정을 수정하거나 reload하지 않는다. 사용자 지정 provider 설정을 사용하는 서비스라면 필요한 provider 설정과 실행 환경을 시험 프로세스에도 동일하게 적용한 후 실행한다. SELinux·파일 접근 권한 때문에 실패하면 해당 원인을 해결하며 검증을 끄지 않는다.

`curves X25519MLKEM768`은 PQC 구성요소가 필수인 **하이브리드 키 교환**이다. `sigalgs mldsa65`는 인증 서명 정책이고, `TLS_AES_256_GCM_SHA384`는 TLS 데이터 암호화/해시 정책이다. 이 세 설정을 각각 확인한다. [HAProxy 3.4 bind 옵션](https://docs.haproxy.org/3.4/configuration.html#5.1)

~~~bash
(
    set -euo pipefail
    umask 077
    for f in root-ca.crt issuing-ca.crt server.crt server.key site.pem crls.pem; do
        test -s "$REQ_DIR/$f"
    done
    test -z "$(ss -H -ltn '( sport = :18443 )')"
    TEST_DIR=$(mktemp -d "$REQ_DIR/transport-test.XXXXXXXX")
    TEST_PID=''
    stop_test() {
        if test -n "$TEST_PID"; then
            kill "$TEST_PID" 2>/dev/null || true
            wait "$TEST_PID" 2>/dev/null || true
        fi
    }
    trap stop_test EXIT

    cat > "$TEST_DIR/haproxy.cfg" <<EOF
global
    log stdout format raw local0
defaults
    mode http
    log global
    timeout connect 3s
    timeout client 10s
    timeout server 10s
frontend pqc_loopback
    bind 127.0.0.1:18443 ssl crt $REQ_DIR/site.pem ssl-min-ver TLSv1.3 ssl-max-ver TLSv1.3 curves X25519MLKEM768 sigalgs mldsa65 ciphersuites TLS_AES_256_GCM_SHA384 alpn http/1.1
    option httpclose
    log-format "source=%ci:%cp tls=%[ssl_fc_protocol] group=%[ssl_fc_curve] cipher=%[ssl_fc_cipher] resumed=%[ssl_fc_is_resumed] cert=%[ssl_fc_crtname] leaf_key=%[ssl_f_key_alg] leaf_sig=%[ssl_f_sig_alg] status=%ST"
    http-request return status 200 content-type text/plain string pqc-transport-ok
EOF

    "$HA" -c -f "$TEST_DIR/haproxy.cfg"
    "$HA" -db -f "$TEST_DIR/haproxy.cfg" > "$TEST_DIR/haproxy.log" 2>&1 &
    TEST_PID=$!
    for attempt in {1..50}; do
        kill -0 "$TEST_PID"
        if test -n "$(ss -H -ltn '( sport = :18443 )')"; then
            break
        fi
        sleep 0.1
    done
    kill -0 "$TEST_PID"
    test -n "$(ss -H -ltn '( sport = :18443 )')"

    probe() {
        local probe_name="$1" verify_name="$2"
        shift 2
        printf 'GET / HTTP/1.1\r\nHost: %s\r\nConnection: close\r\n\r\n' "$NAME" |
            timeout 15 "$SSL" s_client -connect 127.0.0.1:18443 \
                -servername "$NAME" -verify_hostname "$verify_name" \
                -verifyCAfile "$REQ_DIR/root-ca.crt" \
                -no-CAfile -no-CApath -no-CAstore \
                -verify_return_error -x509_strict -brief -ign_eof -ignore_unexpected_eof \
                "$@" > "$TEST_DIR/$probe_name.log" 2>&1
    }
    probe positive "$NAME" -tls1_3 -groups X25519MLKEM768 \
        -sigalgs mldsa65 -ciphersuites TLS_AES_256_GCM_SHA384
    rg -q 'Protocol version: TLSv1\.3' "$TEST_DIR/positive.log"
    rg -q 'Ciphersuite: TLS_AES_256_GCM_SHA384' "$TEST_DIR/positive.log"
    rg -q 'Negotiated TLS1\.3 group: X25519MLKEM768' "$TEST_DIR/positive.log"
    rg -qi 'Signature type:[[:space:]]*(mldsa65|ML-DSA-65)' "$TEST_DIR/positive.log"
    rg -q 'Verification: OK' "$TEST_DIR/positive.log"
    rg -q 'HTTP/1\.1 200' "$TEST_DIR/positive.log"
    rg -q 'pqc-transport-ok' "$TEST_DIR/positive.log"

    expect_reject() {
        local probe_name="$1" verify_name="$2" reason="$3" status
        shift 3
        if probe "$probe_name" "$verify_name" "$@"; then
            printf 'FAIL: %s 연결이 허용되었습니다\n' "$probe_name" >&2
            exit 1
        else
            status=$?
        fi
        # timeout/호출 실패는 TLS 정책 거부의 증거가 아니다.
        test "$status" -ne 124
        test "$status" -ne 125
        test "$status" -ne 126
        test "$status" -ne 127
        rg -qi "$reason" "$TEST_DIR/$probe_name.log"
    }
    expect_reject classical-group "$NAME" 'alert handshake failure|no suitable key share' \
        -tls1_3 -groups X25519 -sigalgs mldsa65 \
        -ciphersuites TLS_AES_256_GCM_SHA384
    expect_reject classical-signature "$NAME" 'alert handshake failure|no suitable signature algorithm|no shared signature algorithms' \
        -tls1_3 -groups X25519MLKEM768 \
        -sigalgs rsa_pss_rsae_sha256:ecdsa_secp256r1_sha256 \
        -ciphersuites TLS_AES_256_GCM_SHA384
    expect_reject tls12 "$NAME" 'alert protocol version|unsupported protocol' \
        -tls1_2 -groups X25519 \
        -sigalgs rsa_pss_rsae_sha256:ecdsa_secp256r1_sha256
    expect_reject wrong-name mismatched.example.invalid 'hostname mismatch' \
        -tls1_3 -groups X25519MLKEM768 -sigalgs mldsa65 \
        -ciphersuites TLS_AES_256_GCM_SHA384
    printf '시험 로그 위치: %s\n' "$TEST_DIR"
)
~~~

각 호출은 새 `s_client` 프로세스이며 저장된 세션을 전달하지 않는다. 출력 형식이 실제 설치 버전에서 다르면 원문과 실제 TLS 결과를 확인해 **검사 표현만** 조정한다. `Signature type` 항목은 handshake 서명이고, 인증서의 `Signature Algorithm` 항목은 CA가 그 인증서를 서명한 알고리즘이다. 둘을 바꿔 기록하지 않는다. 정상 로그는 TLS 1.3, 지정 그룹, 지정 cipher, ML-DSA handshake 서명, 이름/체인 검증 성공을 함께 보여야 한다. [OpenSSL s_client](https://docs.openssl.org/3.5/man1/openssl-s_client/)

단독 `s_client` 시험은 HAProxy 측의 호환성·정책을 확인한다. **실제 xWAF 엔진에서 발생한 정상 요청 및 잘못된 원본 인증서 거부**는 다음 단계의 별도 합격 조건이다.

## 8. xWAF 클라이언트 설정·실제 엔진 시험

### 8.1 적용 전 발견할 항목

xWAF의 이름이나 관리 화면만 보고 NGINX라고 단정하지 않는다. 원본 TLS를 실제로 생성하는 프로세스·제품·버전, 링크된 TLS 라이브러리·provider, 설정 생성기/API, 사이트별 trust store, 활성 worker·노드, upstream 세션 및 연결 풀 구조를 먼저 기록한다. 사이드카나 별도 egress proxy가 TLS를 생성하면 그 구성요소가 적용 대상이다.

NGINX가 발견된 경우 실제 실행 파일의 `-V` 출력과 관리 서비스의 실행 경로를 확인한다. 전체 `nginx -T` 출력은 토큰·자격증명·다른 사이트 설정을 포함할 수 있으므로 그대로 채팅에 붙이지 않는다. 필요한 해당 사이트 upstream과 TLS 설정만 검토한다. NGINX가 아니라면 아래 구문을 사용하지 않고 동일한 요구사항을 실제 엔진의 API/설정에 매핑한 후 동등한 시험을 진행한다.

### 8.2 NGINX가 확인된 경우의 사이트별 참조 설정

아래는 전체 NGINX 설정 파일이 아니라 **해당 사이트의 원본 HTTPS location**에 적용하는 참조 조각이다. 기존 location·WAF 처리·전달 헤더를 덮어쓰지 않고 필요한 TLS 지시어를 병합한다. 최초 시험용 Connection close와 세션 재개 설정은 시험 route에 적용하고, 운영 연결 재사용 정책은 8.4절에 따라 확정한다. `192.0.2.10`, `origin-pqc.example.invalid`, `www.customer.example`, trust 경로를 승인된 실제 값으로 바꾼다. `192.0.2.10`은 문서용 주소다. 브라우저가 접근하는 공개 HTTPS listener의 설정과 분리하여 적용한다.

~~~nginx
location / {
    proxy_pass https://192.0.2.10:443;
    proxy_http_version 1.1;
    proxy_set_header Host www.customer.example;

    proxy_ssl_server_name on;
    proxy_ssl_name origin-pqc.example.invalid;
    proxy_ssl_verify on;
    proxy_ssl_verify_depth 2;
    proxy_ssl_trusted_certificate /etc/xwaf/origin-pki/TENANT/SITE/root-ca.crt;
    proxy_ssl_crl /etc/xwaf/origin-pki/TENANT/SITE/crls.pem;

    proxy_ssl_protocols TLSv1.3;
    proxy_ssl_conf_command Groups X25519MLKEM768;
    proxy_ssl_conf_command SignatureAlgorithms mldsa65;
    proxy_ssl_conf_command Ciphersuites TLS_AES_256_GCM_SHA384;

    # 최초 수용시험은 새 TLS handshake를 매번 관찰하도록 한다.
    proxy_ssl_session_reuse off;
    proxy_set_header Connection close;
}
~~~

`proxy_ssl_name`은 SNI와 인증서 검증 이름에 함께 사용되므로 이 참조에서는 두 값을 같은 승인 DNS 이름으로 관리한다. IP로 접속해도 인증서에는 이 DNS 이름이 SAN으로 있어야 한다. HTTP `Host`는 웹 애플리케이션의 별도 라우팅 값이다. `proxy_ssl_verify on`을 유지하고, 해당 tenant/site의 승인된 사설 루트만 trust file에 둔다. `server.key`를 xWAF에 설치하지 않는다. 이 구성은 서버 인증 TLS이며 xWAF 클라이언트 인증서가 없는 상태를 mTLS라고 부르지 않는다. [NGINX proxy TLS directives](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_ssl_name)

세 `proxy_ssl_conf_command`를 같은 설정 수준에서 함께 관리한다. 하위 설정 수준에 하나라도 해당 지시어가 있으면 상위 목록이 통째로 상속되지 않는 규칙을 고려해 실제 생성된 설정을 확인한다. TLS 1.3 cipher 제한은 `Ciphersuites`로 지정한다. `proxy_ssl_ciphers`만 바꾼 결과를 TLS 1.3 cipher 제한 증거로 삼지 않는다. [NGINX SSL configuration command](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_ssl_conf_command) · [OpenSSL SSL_CONF_cmd](https://docs.openssl.org/3.5/man3/SSL_CONF_cmd/)

기존에 승인된 SAN-only 정책이 있으면 그 정책을 유지하고 CN-only 거절 시험을 필수로 수행한다. 이 문서는 기존 이름 검증 정책을 완화하는 지시가 아니다. 이 조각만으로 SAN이 없는 CN 전용 인증서 거부까지 보장한다고 쓰지 않는다. NGINX의 호스트 검사 구현과 OpenSSL 기본 동작에는 CN fallback이 남을 수 있다. 관리 CA의 발급·배포 프로필은 SAN을 반드시 검사해야 하며, 매 연결에서 SAN 전용 검증까지 요구한다면 실제 엔진의 해당 기능/추가 검증 구현을 확인하고 CN 전용 시험 인증서가 거부되는지 수용시험에 넣는다. [NGINX 호스트 검사 구현](https://github.com/nginx/nginx/blob/master/src/event/ngx_event_openssl.c) · [OpenSSL X509_check_host](https://docs.openssl.org/3.5/man3/X509_check_host/)

### 8.3 실제 xWAF 요청에서 확보할 증거

loopback 리스너는 다른 장비의 xWAF가 접근할 수 없다. 관리망에서 xWAF만 접근할 수 있는 별도 시험 리스너/시험 route를 준비하거나, 승인된 노드별 전환 절차에서 대상 노드로 연결해 시험한다. 임시 리스너의 외부 공개를 임의로 추가하지 않는다. 기존 upstream 이름·포트를 바꾸지 않고 시험 route로 실제 엔진을 호출할 방법부터 확인한다.

해당 HAProxy 시험 frontend 또는 승인된 Gateway frontend에서 아래 log-format을 사용할 수 있다. 모든 기록은 공개 TLS 메타데이터이며 traffic secret logging은 필요 없다. 실제 서비스의 기존 logging 정책과 맞춰 설정하고 전체 후보 설정 검사를 거친다.

~~~haproxy
    http-request set-var(txn.pqc_probe) req.hdr(X-XWAF-PQC-Probe)
    log-format "probe=%[var(txn.pqc_probe)] source=%ci:%cp tls=%[ssl_fc_protocol] group=%[ssl_fc_curve] cipher=%[ssl_fc_cipher] resumed=%[ssl_fc_is_resumed] cert=%[ssl_fc_crtname] leaf_key=%[ssl_f_key_alg] leaf_sig=%[ssl_f_sig_alg] status=%ST"
~~~

시험 route의 요청에 실행마다 다른 무작위 식별자를 넣고 실제 xWAF 요청 로그와 HAProxy 로그의 시간·식별자·원본 연결을 대조한다. `ssl_fc_is_resumed=0`, `TLSv1.3`, `X25519MLKEM768`, `TLS_AES_256_GCM_SHA384` 및 해당 ML-DSA leaf 선택을 확인한다. `ssl_fc_curve`는 실제 합의한 그룹이고 `ssl_f_sig_alg`는 서버가 제시한 인증서의 서명이다. `ssl_f_sig_alg`를 CertificateVerify 측정치로 기록하지 않는다. **해당 활성 bind가 `sigalgs mldsa65`만 허용하고, 선택 leaf 키가 ML-DSA-65이며, 재개가 아닌 handshake가 성공했다는 증거를 함께 보관**하면 그 경로의 ML-DSA 인증 조건을 판단할 수 있다. 이 마지막 판단은 설정·인증서·실행 로그를 종합한 추론임을 기록한다. stock NGINX에 없는 `upstream_ssl_*` 변수를 만들어 사용하지 않는다. [HAProxy SSL sample fetches](https://docs.haproxy.org/3.4/configuration.html#7.3.4)

시험 결과는 단순 502 여부가 아니라 xWAF의 구체적인 인증서 검증 실패 사유와 Gateway에서 애플리케이션 요청이 처리되지 않은 증거를 함께 남긴다. 테스트용 PKI와 시험 인증서로 아래 조건을 만든다. **운영 중인 leaf·CA를 음성시험 때문에 폐기하지 않는다.** 시험 route의 trust·CRL은 운영 site와 분리한다.

| No. | 실제 xWAF 엔진 시험 | 합격 조건 |
|---|---|---|
| 1 | 승인된 사설 체인과 올바른 SAN의 ML-DSA 서버 | 새 handshake 성공, 요청 식별자가 일치하는 HAProxy TLS 로그 |
| 2 | 같은 알고리즘·SAN이지만 미신뢰 시험 CA의 서버 | CA 검증 실패로 원본 요청 차단 |
| 3 | 신뢰하는 시험 CA가 발급했지만 다른 DNS SAN의 서버 | 이름 불일치로 차단 |
| 4 | 신뢰하는 시험 CA의 폐기된 leaf와 최신 CRL | 폐기 사유로 차단; CRL 누락으로 오판하지 않음 |
| 5 | 시험 issuing CA 자체 폐기 | root가 서명한 CRL을 사용해 체인 차단 |
| 6 | 만료·미래 발행·잘못된 서명·누락 CRL | 각 실패 사유 확인; 정상 CRL을 복구하면 다시 성공 |
| 7 | leaf/중간 CA가 고전 서명을 필요로 하는 시험 체인 또는 고전 인증 서버 | ML-DSA 전용 정책에 의해 차단 |
| 8 | 고전 그룹만 또는 TLS 1.2만 제공하는 서버 | 협상 거부; 다른 느슨한 upstream으로 재시도하지 않음 |
| 9 | SAN 전용 검사 정책이 요구되는 경우 CN만 일치하는 leaf | 해당 엔진의 SAN 전용 검사 기능에 의해 차단 |

### 8.4 CRL과 기존 연결의 처리 경계

`crlDistributionPoints` 확장을 넣었다고 NGINX가 CRL을 자동으로 가져오지 않는다. `proxy_ssl_crl`은 지정한 로컬 PEM 파일을 읽는 설정이다. `crls.pem`에는 leaf 검증용 issuing CA CRL과 중간 CA 검증용 root CA CRL을 함께 넣는다. 다운로드·서명 검증·예상 issuer 확인·시간/CRL number 확인·원자적 배포·활성 worker 반영·노드별 ACK는 별도 관리 절차가 담당해야 한다. OpenSSL 진단 도구의 명시적인 `-crl_download` 옵션과 NGINX 동작을 혼동하지 않는다. [NGINX CRL 설정](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_ssl_crl) · [NGINX CRL 로딩 소스](https://github.com/nginx/nginx/blob/master/src/event/ngx_event_openssl.c)

`proxy_ssl_session_reuse off`는 새 연결에서 TLS 세션 재개를 끄는 설정이다. 이미 열린 HTTP keepalive/WebSocket/장기 TLS 연결을 종료하지 않는다. 최초 시험 route에서는 upstream keepalive pool을 사용하지 않고 HTTP 연결을 닫아 새 handshake를 확인한다. 운영에서 연결 재사용을 허용하면 별도 운영 정책을 정하고, 폐기·루트 제거 시 기존 풀/세션 및 과거 worker를 어떻게 무효화하는지 실제 엔진 단위로 시험한다.

NGINX와 HAProxy의 graceful reload 후에는 과거 worker가 기존 연결을 계속 처리할 수 있다. 따라서 파일 교체와 reload 성공만으로 “폐기 즉시 차단”을 선언하지 않는다. 새 handshake 차단 시점, 재개 시도 차단 시점, 기존 연결 종료 시점과 모든 활성 노드의 반영 시점을 별도로 기록한다. `no-tls-tickets`만으로 TLS 1.3 전체 세션 재개가 비활성화되었다고 가정하지 않는다. [NGINX reload 동작](https://nginx.org/en/docs/control.html) · [HAProxy worker 관리](https://docs.haproxy.org/3.4/management.html#9.4)

## 9. 운영 반영과 복구

### 9.1 적용 전 준비할 파일과 상태

같은 Gateway를 서비스하는 노드가 여러 대이면 **노드마다 키·인증서·일련번호·지문을 별도로 관리**한다. 공통 SNI/SAN을 사용할 수 있지만 개인키를 복제하지 않는다. xWAF 검증기는 승인된 노드별 지문을 구분하여 기록하며 VIP 한 번의 성공으로 모든 노드를 통과 처리하지 않는다.

운영 반영 전에 다음 자료를 만든다.

| No. | 준비 항목 | 내용 |
|---:|---|---|
| 1 | Gateway 후보 설정 | 현재 전체 설정에 선택한 원본 listener의 PEM·TLS 정책만 반영 |
| 2 | Gateway 버전별 PEM | 새 경로의 노드 전용 ML-DSA `site.pem`; 이전 PEM 별도 보존 |
| 3 | xWAF 후보 설정 | 해당 사이트/원본의 신뢰·CRL·SNI·검증·암호 정책 |
| 4 | 복구 묶음 | 양단의 이전 설정·공개 신뢰·CRL·PEM 위치·권한/레이블 |
| 5 | 적용 순서 | 노드 순서, 정상 연결 증빙, 기존 연결 처리 방식, 실패 시 복구 순서 |

CA 개인키가 포함된 백업은 CA의 별도 보호 영역에 보관한다. Gateway의 이전 PEM 백업에도 개인키가 들어 있으므로 Gateway의 접근 통제된 경로에만 둔다.

### 9.2 전환 방식

**선호 방식은 별도 시험 listener 또는 대기 노드에서 새 구성을 확인한 뒤 원본 연결을 전환하는 것이다.** 현재 이중화와 네트워크가 허용하는 방식을 고르고 기존 토폴로지를 보존한다.

1. 새 ML-DSA 루트와 CRL, strict 설정을 xWAF의 분리된 시험 route에 배포한다.
2. 같은 바이너리의 Gateway 시험 listener/대기 노드에 새 인증서와 원래 백엔드 연결을 적용한다. 7장의 정적 `200` 응답만으로 업무 응답 검증을 대신하지 않는다.
3. 8장의 실제 xWAF 시험을 통과한 뒤, 해당 사이트 원본의 연결 대상/설정을 노드별로 전환한다.
4. 각 단계에서 실제 요청, 인증서 지문, TLS 메타데이터와 활성 프로세스 revision을 기록한다.
5. 모든 노드가 새 PKI와 strict 정책을 사용하는 것을 확인한 뒤 이전 listener/신뢰를 운영 정책에 따라 정리한다.

같은 listener를 유지해야 한다면 **신규 루트 사전 배포 → Gateway별 인증서 교체 → xWAF strict 정책 및 PQ 루트만 남기기** 순서로 전환할 수 있다. 이때 교체 중 구형/신형 인증서가 모두 검증되는지 먼저 시험한다. 잠시 사용하는 전환용 신뢰/서명 허용 목록을 최종 정책으로 남기지 않는다. 전환 중 상태는 `PQC 전환 중`이며 최종 합격이 아니다. 한 포트를 공유하는 다른 사이트가 있으면 전역 TLS 정책 변경으로 영향을 주지 않도록 대상 listener 또는 별도 연결 경로를 사용한다.

### 9.3 Gateway PEM과 후보 설정 준비

다음 예시는 systemd unit을 사용하는 Gateway에서 수행한다. 컨테이너 배포이면 해당 이미지/설정 배포 도구로 같은 원자적 배포와 검증을 수행한다.

`REQ_DIR`, `KEY_HOME`, `HA`, `CFG`, `UNIT`은 앞에서 확인한 실제 값이다. `REVISION`은 실행마다 새 값을 만든다. 경로가 기존 release와 충돌하면 덮어쓰지 않는다.

~~~bash
REVISION=$(date -u +%Y%m%dT%H%M%SZ)
RELEASE_DIR="/etc/xwaf-pqc/releases/$REVISION"
BACKUP=$(mktemp -d "$KEY_HOME/deploy.XXXXXXXX")

(
    set -euo pipefail
    umask 077
    systemctl is-active --quiet "$UNIT"
    test -s "$CFG"
    test -n "$BACKUP"
    test -d "$BACKUP"
    test -n "$REVISION"
    cp -a -- "$CFG" "$BACKUP/haproxy.cfg"

    # 운영 중인 PEM/신뢰/CRL의 실제 경로도 작업 기록에 남기고 별도 백업한다.
    install -d -o root -g root -m 0700 /etc/xwaf-pqc/releases
    mkdir -m 0700 "$RELEASE_DIR"
    install -o root -g root -m 0600 "$REQ_DIR/site.pem" "$RELEASE_DIR/site.pem"
    restorecon -Rv "$RELEASE_DIR"
    cp -a -- "$CFG" "$BACKUP/haproxy.candidate.cfg"
    printf '후보 설정: %s\n새 PEM: %s\n복구 경로: %s\n' \
        "$BACKUP/haproxy.candidate.cfg" "$RELEASE_DIR/site.pem" "$BACKUP"
)
~~~

위 권한은 **마스터가 root로 시작하는 기존 unit**의 예시다. 비-root 또는 컨테이너 서비스이면 실제 서비스 계정의 최소 읽기 권한과 SELinux 정책을 사용한다.

후보 설정의 해당 bind를 아래 형식으로 수정한다. `192.0.2.10`과 `REVISION`은 실제 주소/위에서 만든 경로로 치환한다. 전체 설정을 아래 한 줄로 교체하지 않는다. 기존 backend, ACL, 전달 헤더, 로그, ALPN 요구를 유지하면서 원본 TLS 정책만 변경한다.

~~~haproxy
bind 192.0.2.10:443 ssl crt /etc/xwaf-pqc/releases/REVISION/site.pem ssl-min-ver TLSv1.3 ssl-max-ver TLSv1.3 curves X25519MLKEM768 sigalgs mldsa65 ciphersuites TLS_AES_256_GCM_SHA384 alpn http/1.1
~~~

본문은 HTTP/1.1 예시다. 기존 xWAF↔Gateway 연결이 h2나 TCP 모드를 요구하면 해당 애플리케이션/ALPN 구성을 유지하여 전체 경로를 별도 검증한다.

후보 파일을 검토하고 설정 검사를 실행한다.

~~~bash
"$HA" -c -f "$BACKUP/haproxy.candidate.cfg"
~~~

unit이 여러 `-f`, 디렉터리 include, 환경 변수 또는 별도 working directory를 사용한다면 같은 입력 집합으로 후보 검사한다. 단일 파일 검사만으로 전체 서비스 설정 검사가 끝났다고 판단하지 않는다.

### 9.4 후보 설정 원자적 설치와 reload

7–8장의 시험과 xWAF 신뢰 준비가 끝난 후 실행한다. 배포 중 같은 설정을 수정하는 작업은 하나로 직렬화한다. `CFG`가 심볼릭 링크이거나 설정 생성기가 관리하는 파일이면 아래 일반 파일 예시를 그대로 쓰지 말고 실제 관리 경로에서 변경한다.

~~~bash
(
    set -euo pipefail
    umask 077
    test -f "$CFG"
    test ! -L "$CFG"
    "$HA" -c -f "$BACKUP/haproxy.candidate.cfg"

    tmp_cfg=$(mktemp "$(dirname "$CFG")/.pqc-candidate.XXXXXXXX")
    trap 'rm -f -- "$tmp_cfg"' EXIT
    cp -a -- "$CFG" "$tmp_cfg"
    cat "$BACKUP/haproxy.candidate.cfg" > "$tmp_cfg"
    restorecon "$tmp_cfg"
    mv -fT -- "$tmp_cfg" "$CFG"
    restorecon "$CFG"

    # ExecReload가 실제 바이너리/설정을 사용함을 2장에서 확인한 뒤 실행한다.
    systemctl reload "$UNIT"
    systemctl is-active --quiet "$UNIT"
    journalctl -u "$UNIT" --since '-5 min' --no-pager
)
~~~

설정 검사·reload·업무 점검 중 하나라도 실패하면 다음 배포 노드로 진행하지 않고 9.6절로 복구한다. 위 셸이 실패해도 백업과 새 release 파일은 남는다. 자동으로 `restart`로 바꾸어 서비스 중단을 유발하지 않는다.

xWAF에도 해당 엔진의 **전체 후보 설정 검사 → 원자적 배포 → 관리 방식에 맞는 reload/rolling update → 활성 revision 확인**을 수행한다. NGINX이면 실제 바이너리와 설정을 지정한 `-t`를 통과시킨 뒤 기존 배포 도구로 적용한다. 임시 파일을 직접 고친 뒤 설정 생성기가 덮어쓰는 상태로 두지 않는다.

### 9.5 운영 TLS와 실제 업무 응답 확인

각 Gateway 노드의 실제 주소를 사용한다. `TARGET`이 IPv6이면 `[IPv6]:port` 형식을 사용한다. 동일 명령을 실제 xWAF의 접근 경로에서도 실행하되, **CLI probe와 실제 xWAF 엔진 시험을 각각 기록**한다.

아래 진단은 공개 신뢰 파일과 노드 인증서의 공개 사본만 필요하다. 검증 장비로 `server.key`나 `site.pem`을 옮기지 않는다. `HTTP_HOST`와 `HEALTH_PATH`는 2장에서 확인한 안전한 읽기 전용 점검 대상으로 바꾼다. 첫 호출은 HTTP 응답 본문을 버리고 TLS 메타데이터만 기록하며, 두 번째 호출은 공개 인증서 PEM만 저장한다. 이 CLI probe는 체인·이름·협상·지문을 확인하며, 실제 xWAF의 폐기 강제 검사는 8장의 별도 합격 조건이다.

~~~bash
TARGET=192.0.2.10:443
VERIFY_DIR=/replace/with/public-verification-files
HTTP_HOST=www.customer.example
HEALTH_PATH=/replace/with/approved-read-only-health-path

(
    set -euo pipefail
    umask 077
    test "$TARGET" != '192.0.2.10:443'
    test "$HTTP_HOST" != 'www.customer.example'
    test "$HEALTH_PATH" != '/replace/with/approved-read-only-health-path'
    [[ "$HTTP_HOST" =~ ^[A-Za-z0-9.-]+(:[0-9]+)?$ ]]
    [[ "$HEALTH_PATH" =~ ^/[^[:space:]]*$ ]]
    test -s "$VERIFY_DIR/root-ca.crt"
    test -s "$VERIFY_DIR/server.crt"
    op_log=$(mktemp -d "$VERIFY_DIR/operational-check.XXXXXXXX")
    conn=(-connect "$TARGET" -servername "$NAME" -verify_hostname "$NAME"
          -verifyCAfile "$VERIFY_DIR/root-ca.crt"
          -no-CAfile -no-CApath -no-CAstore -verify_return_error
          -x509_strict -tls1_3 -groups X25519MLKEM768
          -sigalgs mldsa65 -ciphersuites TLS_AES_256_GCM_SHA384
          -ign_eof -ignore_unexpected_eof)
    health_request() {
        printf 'GET %s HTTP/1.1\r\nHost: %s\r\nConnection: close\r\n\r\n' \
            "$HEALTH_PATH" "$HTTP_HOST"
    }

    health_request |
        timeout 15 "$SSL" s_client "${conn[@]}" -brief \
            > /dev/null 2> "$op_log/tls.log"
    rg -q 'Protocol version: TLSv1\.3' "$op_log/tls.log"
    rg -q 'Ciphersuite: TLS_AES_256_GCM_SHA384' "$op_log/tls.log"
    rg -q 'Negotiated TLS1\.3 group: X25519MLKEM768' "$op_log/tls.log"
    rg -qi 'Signature type:[[:space:]]*(mldsa65|ML-DSA-65)' "$op_log/tls.log"
    rg -q 'Verification: OK' "$op_log/tls.log"

    # 전체 -showcerts 출력에는 세션 정보가 포함될 수 있어 인증서 PEM만 저장한다.
    health_request |
        timeout 15 "$SSL" s_client "${conn[@]}" -showcerts \
            2> "$op_log/chain-errors.log" |
        awk '/-----BEGIN CERTIFICATE-----/ {in_cert=1}
             in_cert {print}
             /-----END CERTIFICATE-----/ {in_cert=0}' \
            > "$op_log/served-chain.pem"
    "$SSL" x509 -in "$op_log/served-chain.pem" -out "$op_log/served-leaf.crt"
    served_fp=$("$SSL" x509 -in "$op_log/served-leaf.crt" -noout -sha256 -fingerprint)
    issued_fp=$("$SSL" x509 -in "$VERIFY_DIR/server.crt" -noout -sha256 -fingerprint)
    test "$served_fp" = "$issued_fp"
    printf '운영 TLS 로그: %s\n인증서: %s\n' "$op_log" "$served_fp"
)
~~~

노드별 검증에 이어 VIP/LB 경로도 확인한다. VIP에서 여러 노드가 선택되면 해당 노드의 승인 지문 목록과 대조한다. 장애 전환 경로를 시험할 수 있는 운영 조건에서는 기존 절차에 따라 전환하고 다시 확인한다.

마지막으로 xWAF의 실제 사이트 요청으로 기존 서비스 Host와 안전한 health URL을 호출한다. 기대 HTTP 상태와 필요한 최소 응답 표식을 확인하고, HAProxy의 TLS 로그와 해당 요청을 연결한다. WAF 정책·애플리케이션 오류와 TLS 오류를 구분한다. 응답 본문 전체나 고객 데이터를 증빙에 수집하지 않는다.

### 9.6 복구

복구 대상은 **유효하고 키 유출·폐기 이력이 없는 직전 구성**이다. 루트가 탈취되었거나 기존 서버 키가 유출된 사고에서는 해당 신뢰/키로 돌아가지 않는다.

1. 새 연결 유입을 현재 배포 방식에 맞춰 안전한 기존 경로로 돌린다.
2. xWAF가 복구할 Gateway 인증서를 검증할 수 있도록 **이전 trust/CRL/서명 정책을 먼저 후보 검사하고 복구**한다. 실제 전환 방식에 따라 양단 복구 순서를 작업 기록에 고정한다.
3. Gateway의 이전 전체 설정을 복원한다. 버전별 새 PEM 방식을 사용했으므로 이전 설정이 참조하는 이전 PEM을 그대로 사용할 수 있다.
4. 설정 검사, reload, 실제 xWAF 요청, 이전 지문과 업무 응답을 확인한다.
5. 복구한 암호 수준과 미완료 사항을 기록한다.

일반 파일을 사용하는 Gateway의 설정 복구 예시는 다음과 같다.

~~~bash
(
    set -euo pipefail
    test -s "$BACKUP/haproxy.cfg"
    test ! -L "$CFG"
    "$HA" -c -f "$BACKUP/haproxy.cfg"
    rollback_tmp=$(mktemp "$(dirname "$CFG")/.pqc-rollback.XXXXXXXX")
    trap 'rm -f -- "$rollback_tmp"' EXIT
    cp -a -- "$BACKUP/haproxy.cfg" "$rollback_tmp"
    mv -fT -- "$rollback_tmp" "$CFG"
    restorecon "$CFG"
    "$HA" -c -f "$CFG"
    systemctl reload "$UNIT"
    systemctl is-active --quiet "$UNIT"
)
~~~

**RSA 구성을 복구했다면 결과는 “서비스 복구 / 원본 구간 PQC 전환 미완료”다.** 서비스 가용성과 PQC 적용 완료를 같은 상태로 표시하지 않는다. 새 release 파일은 연결과 복구 검증이 끝난 뒤 정리한다.

## 10. 갱신·폐기·CRL 운영

### 10.1 운영 주기

| No. | 대상 | 기본 정책 | 실행 |
|---:|---|---|---|
| 1 | Gateway 서버 인증서 | 90일, 만료 30일 전 갱신 시작 | Gateway에서 새 키/CSR → CA 발급 → 6–9장 검증·교체 |
| 2 | 갱신 미완료 알림 | 만료 14일·7일 전 추가 알림 | 대상 노드·원인·재시도·기한 기록 |
| 3 | 발급 CA CRL | 유효기간 14일, 만료 3일 전 갱신 | 발급 CA에서 재서명·게시·xWAF 반영 |
| 4 | 루트 CA CRL | 유효기간 180일, 만료 30일 전 갱신 | 오프라인 루트에서 재서명·게시·xWAF 반영 |
| 5 | 인증서 폐기 | 폐기 직후 새 CRL 발행 | 예약 갱신일까지 기다리지 않음 |
| 6 | CA 교체 | 하위 유효기간을 보장할 수 있을 때 새 세대 준비 | 새 신뢰 사전 배포 → 노드별 전환 → 이전 신뢰 종료 |

CRL의 유효기간은 **클라이언트 반영 지연의 허용 시간과 다르다**. 신규 폐기는 새 CRL이 모든 xWAF 노드에 반영되어야 집행된다. 운영 기본 목표는 CRL 배포/상태 확인을 5분 이내 주기로 수행하고, 폐기 사건은 즉시 배포하는 것으로 두며 실제 달성 시간·실패 알림·담당을 기록한다. 이것을 도구의 자동 기능이나 이미 달성한 SLA로 표시하지 않는다.

이 문서의 `openssl ca`는 수동 실행 예시다. 자동 갱신은 Gateway/CA/관리 시스템의 스케줄러 또는 발급 API에 같은 검증·잠금·감사 절차를 연결한 뒤 실제 재발급으로 확인한다. 암호화 CA 키의 암호를 평문 스크립트에 넣어 무인화하지 않는다. 자동 작업을 아직 연결하지 않았다면 담당자·다음 갱신일과 **자동화 미완료**를 명확히 인계한다.

### 10.2 CRL 배포 절차

1. 현재 신뢰하는 Root/Issuing의 새 CRL을 받는다. CA 세대가 겹치는 전환기에는 필요한 모든 CRL을 포함한다.
2. 예상 issuer/AKI와 CA 공개키로 서명을 검증한다. `Signature Algorithm`이 ML-DSA-65인지 확인한다.
3. `thisUpdate`/`nextUpdate`와 시스템 시각을 검사한다. 같은 issuer의 CRL 번호/발행 시각이 이전 상태보다 역행하는 파일을 거절한다.
4. 후보 `crls.pem`으로 정상 leaf와 폐기 fixture를 검증한다. CRL이 누락·만료되거나 잘못 서명되면 검증을 끄지 않는다.
5. xWAF 로컬 파일을 같은 파일시스템의 임시 파일로 준비하여 원자적으로 교체하고, 실제 엔진의 관리 방식으로 활성 worker에 반영한다.
6. 각 노드의 적용 CRL 번호·시각·결과를 확인한다. 배포 실패 시 기존 유효 CRL의 만료를 감시하며 즉시 알리고 재시도한다. 만료 후 검증 우회를 허용하지 않는다.
7. 테스트용 폐기 인증서가 실제 xWAF 경로에서 거절되는지 확인한다. 기존 연결과 세션 재개는 8.4절의 별도 무효화 절차로 검증한다.

운영 보고에는 **폐기 등록 시각 / CRL 발행 시각 / 노드별 반영 시각 / 새 연결 거절 시각 / 기존 연결 종료 시각**을 구분하여 남긴다. 새 연결이 거절되어도 이미 열린 WebSocket이나 keepalive 연결이 자동 종료됐다고 쓰지 않는다.

### 10.3 키 유출·CA 손상

서버 키 유출이면 해당 노드를 보호된 교체 경로로 전환하고 새 키·인증서를 발급한다. 기존 인증서는 발급 CA에서 폐기하고 10.3.1절 및 10.2절을 수행한다. 실제 폐기 인증서로 연결이 거절되는지 확인한다.

발급 CA가 손상되면 루트에서 해당 발급 CA를 폐기하고 새 발급 체계를 준비한다. 루트가 손상되면 **그 루트의 신뢰 제거와 독립된 새 루트 배포**가 필요하다. 루트의 CRL만으로 신뢰 앵커 손상을 해결했다고 보고하지 않는다.

#### 10.3.1 인증서 폐기 — 인증서를 발급한 CA

**최초 구축·정상 갱신 중에는 이 폐기 절차를 실행하지 않는다.** 폐기가 필요한 운영 사건 또는 운영과 분리된 시험 PKI에서만 수행한다.

서버 인증서는 **발급 CA**에서 해당 발급 기록의 `server.crt`를 지정해 폐기합니다. 아래 `REVOKE_CERT`를 실제 파일로 바꾼 뒤 실행합니다. `keyCompromise`는 키 유출 때의 예시이며, 실제 폐기 사유에 맞추어 선택합니다.

~~~bash
REVOKE_CERT=/replace/with/issued/server.crt
(
    set -euo pipefail
    test -f "$REVOKE_CERT"
    "$SSL" x509 -in "$REVOKE_CERT" -noout -subject -issuer -serial
    ca -revoke "$REVOKE_CERT" -crl_reason keyCompromise
)
~~~

바로 이어서 **발급 CA 설정으로 §6.1을 다시 실행하고 CRL을 게시**합니다. xWAF가 새 CRL을 로딩한 뒤 해당 인증서를 실제 연결에서 거부하는지 확인합니다. `ca -revoke`만 실행하면 CA 데이터베이스만 갱신되며 기존 CRL은 바뀌지 않습니다.

발급 CA 인증서를 폐기할 때는 **오프라인 루트 CA**의 `ca` 함수로 루트가 발급한 `issuing-ca.crt`를 지정하고, 루트 CRL을 다시 생성·게시합니다. 루트 CA 자체 신뢰를 종료할 때는 xWAF의 신뢰 저장소에서 해당 루트를 제거하는 별도 전환 절차가 필요합니다.

### 10.4 CA 백업

해당 CA의 동일 잠금을 잡고 설정, 공개 인증서, `index.txt`와 부속 상태, `serial`, `crlnumber`, `newcerts`, 암호화된 CA 개인키를 일관된 시점으로 백업한다. 암호와 키 백업은 조직의 보호 정책에 따라 분리한다. 복구 시험은 별도 보호 환경에서 수행하며, 복구 시험으로 생성한 인증서/CRL을 운영 발행본과 혼동하지 않는다.

## 11. 합격 기준과 Desktop 완료 보고

### 11.1 필수 합격 기준

| No. | 영역 | 합격 조건 |
|---:|---|---|
| 1 | 범위 | xWAF 원본 TLS Client와 실제 HAProxy TLS Server가 특정됨 |
| 2 | PKI 분리 | 기존 RSA와 분리된 ML-DSA 세대, Gateway별 로컬 키 |
| 3 | 전체 인증서 체인 | Root/Issuing/leaf 공개키와 서명 모두 ML-DSA-65 |
| 4 | CSR·인증서 프로필 | CSR 서명 검증, ML-DSA-65, 승인 DNS SAN, serverAuth, CA:FALSE, 키 일치 |
| 5 | 기간 | leaf 90일, 부모보다 늦게 만료하지 않음, 시각 정상 |
| 6 | CRL | 양쪽 CA의 ML-DSA 서명·issuer·기간 확인 및 실제 엔진의 폐기 거절 |
| 7 | HAProxy | 실제 바이너리에서 PEM 로드·전체 설정 검사·리스너 기동 성공 |
| 8 | 실제 TLS | 새 전체 handshake에서 TLS 1.3 / mldsa65 / X25519MLKEM768 / 지정 cipher |
| 9 | xWAF 검증 | 미신뢰 CA, 잘못된 이름, 만료·잘못된 용도·폐기된 인증서 거절 |
| 10 | 다운그레이드 | 고전 서명만·고전 그룹만·TLS 1.2 및 허용되지 않은 체인 거절 |
| 11 | 신뢰 범위 | 승인된 원본 전용 PQ 루트, CRL 검증 활성, 느슨한 다른 upstream으로 우회하지 않음 |
| 12 | 연결·세션 | 신규 handshake 증거, 폐기/루트 제거 시 기존 풀·재개·old worker 처리 검증 |
| 13 | 전체 노드 | xWAF 노드 × Gateway 노드 및 실제 VIP/LB 경로의 필요한 조합 확인 |
| 14 | 업무 동작 | 현재 Host/health URL의 기대 응답 확인, TLS 오류와 구분 |
| 15 | 배포·복구 | 실제 활성 revision, 복구 가능한 이전 구성과 보안 수준 기록 |
| 16 | 운영 인계 | 갱신/CRL 일정·담당·자동화 구현 여부, 미완료 항목 명시 |

CN-only 거절 등 추가 이름 검증 정책을 채택했다면 8.2–8.3절의 조건을 추가 합격 항목으로 기록한다. 기본 NGINX 예시만으로 구현했다고 보고하지 않는다.

일부 필수 노드·기능·운영 절차를 확인하지 못했다면 결과는 **부분 완료**다. 인증서 파일 발급 완료, OpenSSL 단독 시험 완료, 실제 xWAF 적용 완료를 별도 상태로 기록한다.

### 11.2 완료 보고 템플릿

~~~text
작업 결과: [원본 구간 PQC 적용 완료 / 부분 완료 / 미지원으로 보류 / 서비스 복구·PQC 미완료]
실행 일시·담당:
적용 범위: xWAF TLS Client ↔ Managed Origin Gateway TLS Server
인증 모드: [server-only / mutual(별도 범위)]
대상 테넌트/사이트/원본 ID:
검증한 xWAF 노드 / Gateway 노드 / VIP:

[실행 환경]
xWAF 실제 원본 TLS 엔진·버전·라이브러리·provider:
Gateway HAProxy·빌드/실행 TLS 라이브러리·provider:
적용 설정 revision와 활성 worker/노드:

[인증서와 신뢰]
Root / Issuing / Gateway SPKI 및 인증서 서명 알고리즘:
노드별 serial / DNS SAN / notBefore / notAfter / SHA-256 지문:
실제 xWAF trust 범위:
CRL issuer / 서명 / number / thisUpdate / nextUpdate / 노드별 적용 시각:

[TLS와 실제 요청]
TLS 버전 / CertificateVerify / 키 교환 그룹 / cipher suite:
새 전체 handshake 여부:
실제 xWAF 요청 식별자와 Gateway 로그:
직접 관측한 값과 활성 strict 설정으로 판단한 값의 구분:
HTTP health 결과:

[부정 시험]
고전 그룹·고전 서명·TLS1.2 / 미신뢰·잘못된 이름·용도·기간:
폐기 leaf·issuer / CRL 오류:
폐기 후 재개 세션·기존 연결 처리:

[운영 인계]
서버 갱신 시작일 / 갱신 자동화 구현 여부 / 담당:
CRL 다음 갱신일 / 배포 방식·주기 / 미반영 알림:
복구 실행 여부와 복구된 인증/키 교환 수준:
미실행·미지원 항목 및 남은 조치:
비밀을 제외한 증빙 파일 위치:
~~~

보고서에는 공개 인증서 메타데이터와 필요한 검증 로그를 담는다. CA 키, 서버 키, 개인키가 포함된 `site.pem`, 암호, API 토큰, TLS traffic secret은 포함하지 않는다.

## 12. 이 문서의 검증 범위와 참고 자료

### 12.1 작성 시 확인한 것

문서 작성 환경의 **OpenSSL 3.5.10**에서 아래를 실제 확인했다.

- 암호화한 ML-DSA-65 Root·Issuing 키, ML-DSA-65 서버 키·CSR·인증서 발급.
- CA별 잠금, 중복 초기화 중단, 승인한 SAN/CA 권한만 부여하는 발급 프로필.
- 변조 CSR의 자체 서명 거절과 EC/ECDSA CSR의 알고리즘 검사 거절.
- ML-DSA CRL 생성·서명 검증, DER/PEM 변환, 인증서/키 일치와 PEM 결합.
- 폐기 후 최신 CRL로 검증했을 때 `certificate revoked` 거절.
- 9.5절의 운영 probe 핵심 흐름을 별도 OpenSSL loopback 서버로 실행하여 두 신규 연결, 인증서 PEM 추출과 지문 일치를 확인했다. HTTP 본문·세션 비밀이 공개 증빙에 포함되지 않도록 출력 경로를 분리했다.
- 별도 OpenSSL `s_server/s_client` 격리 시험에서 다음 결과:

~~~text
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Signature type: mldsa65
Verification: OK
Verified peername: origin.test.invalid
Negotiated TLS1.3 group: X25519MLKEM768
HTTP/1.0 200 ok
~~~

고전 서명만 제안한 연결과 X25519만 제안한 연결이 거절되는 것도 같은 격리 환경에서 확인했다. CRL 시험은 별도 `openssl verify`로 수행했으며 TLS 데이터플레인의 CRL 집행을 대신하는 결과가 아니다.

**작성 환경에는 HAProxy 실행 바이너리가 없었으므로 HAProxy 리스너·NGINX 및 실제 xWAF·고객 운영 서버 시험은 수행하지 않았다.** 해당 명령과 설정은 7–9장에서 실제 대상이 수행할 절차다. 본문 Bash 블록은 문법 검사를 수행했으며, 운영 적용 완료는 11장의 실제 결과로 판정한다. 테스트 개인키와 일회용 암호 입력 래퍼는 배포 문서/ZIP에 포함하지 않는다.

### 12.2 공식 참고 자료

| No. | 자료 | 사용 목적 |
|---:|---|---|
| S1 | [NIST FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) | ML-DSA 전자서명 표준 |
| S2 | [RFC 9881](https://www.rfc-editor.org/rfc/rfc9881.html) | ML-DSA X.509 인증서·CRL 형식 |
| S3 | [OpenSSL 3.5 ML-DSA](https://docs.openssl.org/3.5/man7/EVP_SIGNATURE-ML-DSA/) | 서명 지원과 digest 처리 |
| S4 | [OpenSSL 3.5 TLS scheme 소스](https://github.com/openssl/openssl/blob/openssl-3.5.0/providers/common/capabilities.c) | mldsa65와 ML-DSA-65 매핑 |
| S5 | [RFC 9525](https://www.rfc-editor.org/rfc/rfc9525.html) | 서비스 이름과 DNS/IP SAN 검증 |
| S6 | [OpenSSL ca](https://docs.openssl.org/3.5/man1/openssl-ca/) | 발급 DB·잠금 필요성·CSR·CRL |
| S7 | [HAProxy 3.4 Configuration](https://docs.haproxy.org/3.4/configuration.html) | PEM, TLS bind 옵션과 실제 연결 로그 |
| S8 | [HAProxy 3.4 Management](https://docs.haproxy.org/3.4/management.html) | reload·프로세스·기존 연결 관리 |
| S9 | [NGINX proxy module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html) | 원본 TLS 검증·신뢰·CRL 설정 |
| S10 | [OpenSSL SSL_CONF_cmd](https://docs.openssl.org/3.5/man3/SSL_CONF_cmd/) | Groups·SignatureAlgorithms·Ciphersuites |
| S11 | [OpenSSL verify](https://docs.openssl.org/3.5/man1/openssl-verify/) | 체인·용도·이름·CRL 검증 |
| S12 | [OpenSSL s_client](https://docs.openssl.org/3.5/man1/openssl-s_client/) | TLS 진단과 실제 인증 서명 확인 |
| S13 | [NGINX control](https://nginx.org/en/docs/control.html) | graceful reload와 기존 worker |

### 12.3 mTLS 확장 시 추가할 항목

기본 server-only TLS의 완료에 mTLS는 필수가 아니다. HAProxy도 xWAF 기기를 인증해야 하는 요구가 추가되면, 별도 xWAF Client 키/CSR·`clientAuth` 인증서·클라이언트 폐기 목록·Gateway의 클라이언트 검증 정책을 구성한다. 이때도 양쪽의 ML-DSA CertificateVerify와 신뢰 범위·폐기·재개 동작을 검증한다. 이 확장을 기본 서버 인증 절차와 혼합해 불필요한 클라이언트 개인키를 배포하지 않는다.
