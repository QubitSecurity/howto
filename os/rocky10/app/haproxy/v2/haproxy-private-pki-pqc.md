# xWAF ↔ HAProxy Gateway 사설 PKI·PQC 운영 매뉴얼

**Origin Gateway 제품 구현 기준과 수동 시험·사고 대응 절차**

- 개정: **v2.1 · 2026-12-14 KST**. v2 계열의 후속 개정이며, 첨부 v2.0(2026-12-13)을 대체한다.
- 대상: 사이트 옵션 **「Origin Gateway(사설 인증서) 사용」이 ON인 사이트의 xwafd(Go) TLS Client ↔ HAProxy Gateway TLS Server**.
- 변경 기준: Eliot 결정 P1~P10(2026-12-14 13:39 KST)과 같은 날 인프라 준비 계획. 기존 v2.0의 CA 절차·시험·주기·합격 기준은 이 결정에 맞춰 유지한다.
- 관련 문서: `handover/xwaf-origin-gateway-pki-decisions.md`, `handover/xwaf-origin-gateway-infra-plan.md`, `handover/xwaf-origin-gateway-kickoff-instruction.md`.
- 목표: ML-DSA-65 사설 PKI, TLS 1.3, `mldsa65` 인증 서명, `X25519MLKEM768` 하이브리드 키 교환, `TLS_AES_256_GCM_SHA384`.
- 기간: **Root 1,825일(약 5년), Issuing 730일(약 2년), 서버 90일**. 서버는 만료 30일 전부터 갱신한다.
- 관리: Gateway 개인키는 **각 노드의 Agent가 생성·보관**한다. 발급 CA는 Control Plane이 운영하고, 루트 CA는 오프라인에서 사람이 운영한다.
- Gateway 바이너리: **OS 기본 HAProxy·OpenSSL을 먼저 시험**한다. 기능이 부족할 때만 `/opt`의 분리 빌드를 사용한다.

**제품에서는 Gateway Agent·Control Plane·edge-lite·xwafd가 아래 절차를 자동으로 수행한다. 이 문서의 명령은 구현 기준, 수동 시험, 사고 대응용이다.** 시험 VM에는 SSH로 접속하지 않는다. cloud-init으로 Agent를 시작하고 Agent 보고와 직렬 콘솔 기록으로 확인한다. 파일 전체를 하나의 셸 스크립트로 실행하지 않는다.

PQC 강제 조건은 옵션 ON에 적용한다. **옵션 OFF 또는 기존 계약에 옵션이 없는 사이트는 현재 원본 연결 동작(`InsecureSkipVerify: true`)을 유지한다.** ON의 검증 실패를 OFF 전환이나 다른 원본 경로로 우회하지 않는다. 문서 개정 자체는 제품 배포·운영 시험 완료를 뜻하지 않는다.

## 0. 제품 구현과 단계별 실행 지시

### 0.1 역할과 실행 지시

| No. | 역할 | 책임 |
|---:|---|---|
| 1 | 오프라인 루트 운영자 | 루트 키 보관, 발급 CA CSR 수동 서명, 루트 CRL 수동 재서명 |
| 2 | Control Plane | 등록·인증된 Gateway와 사이트의 연결 확인, 검증 이름 결정, 발급 CA 봉투 암호화, 인증서·발급 CA CRL 자동 발급, 배포·감사 상태 관리 |
| 3 | Gateway Agent | 노드별 키·CSR 생성, 인증서 갱신, HAProxy 배포 전 검사, 원자 교체·롤백, heartbeat와 결과 보고 |
| 4 | 콘솔·edge-lite | `originTrust` 계약 전달·검사, ON 사이트 Pod의 `origin-trust` ConfigMap 작성·갱신·삭제, 적용 상태 수집 |
| 5 | xwafd(Go) | 사이트 옵션에 따른 원본 TLS, ON의 체인·이름·CRL·알고리즘 검증, 연결 풀 교체, 실제 TLS 상태 보고 |

다음 내용을 Gateway·기능·콘솔·엣지 세션의 실행 지시로 사용한다. 읽기 전용으로 확인할 수 있는 값은 직접 조사하고, 접근 권한이나 필수 업무 값이 없는 항목만 구체적으로 남긴다.

~~~text
본 매뉴얼 v2.1과 PKI 결정 P1~P10에 따라 Origin Gateway를 구현·시험해 주세요.
제품 실행 주체는 Gateway Agent와 Control Plane이며, 시험 VM은 SSH 없이
cloud-init으로 Agent를 올리고 heartbeat 및 직렬 콘솔 기록으로 확인합니다.

사이트 옵션 OFF는 기존 원본 TLS 동작을 유지합니다.
ON은 공유 ML-DSA-65 루트, Control Plane이 정한 Gateway·사이트별 DNS SAN,
TLS 1.3 / mldsa65 / X25519MLKEM768 / TLS_AES_256_GCM_SHA384를 필수로 합니다.
ON에서 신뢰 파일 누락·이름 불일치·폐기·알고리즘 오류가 생기면 요청을 거절하고,
검증 없는 연결로 재시도하거나 OFF로 자동 전환하지 마세요.

OS 기본 HAProxy·OpenSSL 확인 → CA·노드별 인증서·CRL 준비 → 격리 리스너 시험
→ 실제 xwafd 시험 → Agent 배포·롤백 → 노드별 검증 순서로 진행하세요.
루트와 발급 CA의 키는 Gateway·엣지·xwafd에 배포하지 않습니다.
Gateway 서버 키는 해당 노드 밖으로 보내지 않습니다.

공개 HTTPS/Let's Encrypt 및 Gateway 뒤 원본 서버 구간은 이 변경의 범위 밖입니다.
기본은 서버 인증 TLS이며 mTLS는 별도 선택 범위입니다.
실제 revision, 노드, 공개 지문, TLS 결과, CRL 반영, 갱신·복구와 미완료를 보고하세요.
개인키·암호·등록 토큰·개인키가 든 PEM은 채팅이나 결과 ZIP에 넣지 마세요.
~~~

### 0.2 실행 순서와 합격 단계

| No. | 단계 | 다음 단계로 진행할 조건 |
|---:|---|---|
| 1 | 1–2장: 범위·입력·실행 환경 확인(G0·G1) | 실제 양단, 관리 경로, 사이트 옵션, 등록·인증 방식과 TLS 기능 확인 |
| 2 | 3–6장: ML-DSA PKI·노드별 인증서·CRL 준비(G2) | 체인·알고리즘·SAN·기간·용도·키 쌍·CRL 검증 성공 |
| 3 | 7장: 같은 HAProxy 바이너리의 격리 리스너 시험(G2·G3) | PEM 로드와 PQC 전체 핸드셰이크, 음성 시험 성공 |
| 4 | 8장: 실제 xwafd 원본 TLS 엔진 시험(G4) | ON의 잘못된 대상·폐기 인증서 거절, OFF 회귀와 ON↔OFF 전환 시험 통과 |
| 5 | 9장: Agent 배포·롤백 및 edge-lite 반영(G3·G4) | 모든 대상 노드의 활성 revision, 실제 업무 응답과 복구 확인 |
| 6 | 10–11장: 운영·완료 보고(G2·G4 공통) | 갱신·CRL 담당/일정·증빙·미완료 상태 기록 |

G5 이미지 한 바퀴와 G6 시범 원본 전환의 인프라 조건은 13장을 따른다. 기존 3–6장, 7장, 8.3절, 10장, 11장은 G2·G4 합격 판단의 기준으로 계속 사용한다.

### 0.3 12월 14일 결정 요약

| No. | 결정 | 이번 개정의 운영 기준 |
|---:|---|---|
| 1 | P1 발급 CA 키 | Control Plane의 소프트웨어 ML-DSA-65 키를 AES-256 봉투 암호화. KEK는 OCI Vault의 AES 키로 관리하며 무인 서명 |
| 2 | P2 사이트 옵션 | OFF는 기존 원본 인증서 미검증, ON은 본 매뉴얼의 검증 필수 |
| 3 | P3 루트 파일 | 공개 배포 이름 `xwaf-gw-root-ca.crt`, PEM. `rootCA.cer`·`plura-rootca.crt`는 사용하지 않음 |
| 4 | P4 Pod 신뢰 | ON 사이트의 `site-<id>` namespace, ConfigMap `origin-trust`, 읽기 전용 디렉터리 마운트. `subPath` 금지 |
| 5 | P5 배포 책임 | 콘솔 → 엣지 계약 → edge-lite가 ConfigMap 작성·갱신. 명시적 OFF 전환 완료 후 삭제 |
| 6 | P6 테넌트 분리 | 공유 루트 하나와 Control Plane 지정 `<gatewayId>.<siteId>.gw.xwaf.internal` 검증 이름. CA가 SAN 작성 |
| 7 | P7 CRL | 공개 CDP 없음. Control Plane → 엣지 → Pod 직접 배포. 폐기 즉시 배포, 반영 확인 5분 이내 목표 |
| 8 | P8 루트 CA | 5년 루트는 오프라인 수동 운영. 2년 발급 CA의 CSR 서명도 루트 운영자가 수동 수행 |
| 9 | P9 Gateway 빌드 | OS 기본 HAProxy·OpenSSL 우선, 실제 ML-DSA PEM·TLS 시험 실패 시에만 분리 빌드 |
| 10 | P10 기존 기준 | CA 수동 참조 절차, 암호·기간·시험·완료 기준을 제품 자동화에도 동일하게 적용 |

## 1. 적용 범위, 인증서 이름과 암호 프로필

### 1.1 통신·인증 역할

**xwafd가 TLS 접속을 시작하는 클라이언트이고 고객 HAProxy Gateway가 TLS 서버다.** 기본은 xwafd가 Gateway 서버의 신원을 검증하는 server-only TLS이며 요청과 응답은 같은 연결로 보호한다.

변경 대상은 옵션 ON 사이트의 원본 연결, 새 CA 발급 환경, 신뢰·CRL 배포다. 방문자 ↔ xWAF 공개 HTTPS, Gateway ↔ 고객 웹 서버, Keepalived/VIP 토폴로지 재설계는 범위에 포함하지 않는다. 기존 이중화 노드와 VIP를 통한 정상 연결 확인은 포함한다.

```mermaid
flowchart TD
    V["방문자"] -->|"공개 TLS: LE 또는 수동 인증서"| F["xWAF 앞단"]
    F --> X["xwafd: site-id Pod"]
    C["Control Plane"] -->|"originTrust 계약"| E["edge-lite"]
    E -->|"ON 사이트 ConfigMap"| X
    X -->|"TLS 1.3 · PQC · 사설 PKI 검증"| G["고객 HAProxy Gateway"]
    G --> O["고객 원본 웹 서버: 범위 밖"]
```

HAProxy가 `bind ... ssl`에서 TLS를 종료해야 한다. 순수 TCP 패스스루이면 실제 TLS 종료 위치부터 확인한다. `mode tcp`도 `bind ... ssl`로 TLS를 종료할 수 있으므로 “L4”라는 이름만으로 종료 여부를 판단하지 않는다.

**PQC PKI는 테넌트별 루트를 만들지 않고 하나의 루트를 공유한다. 신뢰 배포는 옵션 ON 사이트에만 수행한다.** Control Plane은 사이트에 등록·인증된 Gateway의 검증 이름을 `<gatewayId>.<siteId>.gw.xwaf.internal`로 결정한다. CA는 Gateway와 사이트의 귀속을 확인하고 그 이름만 SAN으로 작성한다. CSR의 SAN을 복사하거나 다른 사이트의 이름·와일드카드를 요청자가 선택하게 하지 않는다. xwafd는 해당 사이트의 정확한 이름을 검증하므로 다른 테넌트 Gateway의 인증서를 같은 루트가 서명했더라도 연결을 거절한다.

기존 PLURA RSA 루트와는 별도 PQC PKI 세대를 사용한다. 루트 세대 교체는 별도 후보 경로에서 새 루트·체인·CRL을 검증한 뒤 9.2절에 따라 사이트의 원본 경로·전용 신뢰를 함께 전환한다. 현재의 단일 루트 계약과 테넌트별 루트를 만들지 않는 원칙을 유지한다.

### 1.2 파일 이름과 배포 위치

| No. | 정확한 역할·이름 | 파일 | 보관·배포 |
|---:|---|---|---|
| 1 | xWAF PQC Root CA 인증서 | **`xwaf-gw-root-ca.crt`(PEM)** | 공개 배포 표준 이름. ON 사이트의 전용 신뢰 기준; 콘솔에 인증서 SHA-256 지문 기록 |
| 2 | xWAF PQC Root CA 개인키 | 루트 CA의 `private/ca.key` | 암호화하여 오프라인 루트 영역에만 보관 |
| 3 | xWAF PQC Issuing CA 인증서 | `issuing-ca.crt` | Gateway가 서버 체인에 포함; CA·검증 장비에 공개 사본 보관 |
| 4 | xWAF PQC Issuing CA 개인키 | Control Plane의 봉투 암호화 키 객체 | 소프트웨어 ML-DSA-65 키 암호문과 포장된 DEK만 저장; KEK는 OCI Vault. 수동 시험의 `private/ca.key`와 구분 |
| 5 | Gateway Server 인증서 | `server.crt` | 해당 Gateway; 콘솔에는 발급 기록·공개 지문 보관 |
| 6 | Gateway Server 개인키 | `server.key` | Agent가 생성한 Gateway에만 보관. 노드 간 복제 금지 |
| 7 | Gateway 발급 요청 | `server.csr` | 인증된 Agent → Control Plane |
| 8 | HAProxy 서버 PEM | `site.pem` | 서버 인증서 + 발급 CA 인증서 + 서버 개인키. Gateway 전용 비밀 파일 |
| 9 | 폐기 검사용 묶음 | `crls.pem` | 루트 CRL + 발급 CA CRL. Control Plane → edge-lite → ON 사이트 Pod |
| 10 | xWAF Client 인증서·개인키 | 기본 구성에서는 발급하지 않음 | mTLS 확장 시 별도 `clientAuth` 프로필 |
| 11 | Pod 내부 신뢰 파일 | `/etc/xwaf/origin-trust/root-ca.pem` | ConfigMap 키 `xwaf-gw-root-ca.crt`를 이 경로로 매핑한 동일한 PEM |
| 12 | Pod 검증 이름 | `/etc/xwaf/origin-trust/verify-name` | Control Plane이 지정한 해당 Gateway·사이트의 DNS 이름 |

**`rootCA.cer`·`plura-rootca.crt`는 이 PKI의 배포 파일명으로 사용하지 않는다.** 기존 RSA 루트 파일을 이름만 바꾸어 PQC 루트로 쓰지 않는다. CA 내부 `ca.crt`, 공개 배포 `xwaf-gw-root-ca.crt`, Pod 내부 `root-ca.pem`의 역할을 구분하고 동일 루트의 지문으로 대조한다. Go의 PEM 읽기에 DER 변환은 필요 없다.

인증서·CRL·검증 이름은 공개 정보이므로 ConfigMap에 넣는다. 시스템·노드·이미지의 공용 신뢰 저장소에는 설치하지 않는다. 여기의 `rootSha256`은 **인증서 DER 바이트의 SHA-256 지문**이며 PEM 텍스트 파일의 `sha256sum`과 다르다. 계약에서는 구분자 없는 소문자 64자리 hex로 정규화하고 엣지가 재계산한다.

### 1.3 이번에 고정할 암호 프로필

| No. | 항목 | 목표 |
|---:|---|---|
| 1 | Root / Issuing / Gateway 키 | `ML-DSA-65` |
| 2 | 인증서·CSR·CRL 서명 | `ML-DSA-65` |
| 3 | TLS CertificateVerify | `mldsa65` |
| 4 | TLS 버전 | TLS 1.3 |
| 5 | 키 교환 그룹 | `X25519MLKEM768` |
| 6 | TLS 1.3 암호 제품군 | `TLS_AES_256_GCM_SHA384` |
| 7 | 운영 최종 정책 | ON에서 위 조건 필수. 고전 서명·고전 키 교환으로 자동 대체하지 않음 |
| 8 | Root / Issuing / Server 기간 | 1,825일 / 730일 / 90일 |
| 9 | 서버 인증서 용도 | `CA:FALSE`, `digitalSignature`, `serverAuth`, Control Plane 승인 DNS SAN |
| 10 | 기본 인증 모드 | `server-only` |
| 11 | 사이트 옵션 | **OFF: 원본 인증서 검증 없음(기존 동작). ON: 이 표의 모든 조건 필수** |

ML-DSA 키 생성은 `-algorithm ML-DSA-65`, TLS 서명 제한은 `-sigalgs mldsa65`다. 다른 파라미터 세트는 체인·TLS 정책을 함께 재검증해야 한다. ML-DSA는 서명, X25519MLKEM768은 키 합의, AES-256-GCM은 데이터 암호화 역할이다. SHA-256 지문·파일 해시와 ML-DSA 서명은 서로 다른 목적이다. [S1–S4]

## 2. 실행 환경과 사전 확인

### 2.1 작업 입력표

문서의 `192.0.2.0/24` 주소와 예시 식별자는 그대로 운영에 적용하지 않는다. 다음 값은 해당 revision의 작업 기록에 남긴다.

| No. | 입력 | 확인 내용 |
|---:|---|---|
| 1 | 테넌트·사이트·원본·Gateway·노드 ID | 등록·인증된 연결 관계, PKI 세대, ON/OFF 상태와 revision |
| 2 | xWAF 원본 TLS 엔진 | **xwafd(Go)**. 실제 컨테이너 digest, 빌드 Go 버전, `crypto/tls`·`crypto/x509` ML-DSA 지원 |
| 3 | HAProxy 실행 환경 | OS 패키지·실제 바이너리·연결 OpenSSL·설정·실행 계정·unit |
| 4 | xWAF와 Gateway 노드 | 노드 주소·포트, VIP/LB 주소와 실제 연결 매트릭스 |
| 5 | 관리·데이터 경로 | **Agent 관리(SSH 아님)**, cloud-init 설치, heartbeat, Pod egress와 Gateway 수신 주소 |
| 6 | SNI·인증서 검증 이름 | **Control Plane이 정한 `<gatewayId>.<siteId>.gw.xwaf.internal`**. IP 접속이어도 이 DNS 이름 사용 |
| 7 | HTTP Host·점검 URL | 고객 서비스 도메인, 안전한 읽기 전용 URL, 기대 응답 코드 |
| 8 | Root·Issuing 역할 | 오프라인 루트와 Control Plane 발급 서비스, 봉투 암호화·KEK·백업 |
| 9 | CRL 배포 | CDP 없음. Control Plane → edge-lite → `site-<id>/origin-trust` → xwafd, 주기·ACK·알림 |
| 10 | 배포·복구 | Agent release/설정/PEM, edge-site revision, 이전 유효 구성과 원자 전환 순서 |
| 11 | 인증 모드 | 기본 server-only. mTLS는 별도 선택·범위 기록 |
| 12 | 증빙 위치 | 비밀을 제외한 결과·로그·노드별 적용 및 핸드셰이크 기록 |

연결 주소, TLS SNI/검증 이름, HTTP Host는 분리한다. **접속 주소는 Gateway IP일 수 있지만 SNI·검증 이름은 위 내부 DNS 이름, HTTP Host는 고객 서비스 도메인**이다. 이 이름의 인증서 검증을 위해 공개 DNS를 만들 필요는 없다. 이 개정에서는 IP SAN 검증으로 대체하지 않는다. [S5]

### 2.2 Gateway 읽기 전용 점검 — OS 기본 우선

인프라 IL-147의 시험 이미지 기록은 Rocky Linux 10.3·OpenSSL 3.5.9다. **OS HAProxy 패키지 버전과 ML-DSA PEM 로드·`mldsa65` 핸드셰이크는 G1에서 확인할 항목**이다. OpenSSL 목록만으로 HAProxy의 지원을 확정하지 않는다.

아래는 Agent 진단 작업과 승인된 수동 시험에서 사용할 명령이다. 시험 VM에는 이 명령을 실행하기 위한 SSH 입구를 만들지 않는다. 최초 부팅 시 `dnf info haproxy`와 패키지 상태를 수집하고 실제 설치된 unit·경로로 점검한다.

~~~bash
dnf info haproxy
rpm -q haproxy openssl openssl-libs
HA=$(command -v haproxy)
SSL=$(command -v openssl)
CFG=/etc/haproxy/haproxy.cfg
UNIT=haproxy.service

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

`ML-DSA-65`, `mldsa65`, `X25519MLKEM768` 지원은 7장의 실제 연결 시험으로 최종 확인한다.

OS 기본 HAProxy가 필수 PEM·TLS 시험을 통과하면 그대로 사용한다. 미지원일 때만 `/opt/xwaf-pqc/...`의 분리 빌드나 별도 이미지를 준비하고 같은 시험을 반복한다. 기존 v2.0의 `/opt/xwaf-pqc/haproxy/3.4.9-openssl-3.5.10`는 이전 예시이며 이 개정의 필수 경로·버전이 아니다. OS OpenSSL·공유 라이브러리를 덮어쓰지 않는다.

`haproxy -vv`의 빌드/실행 OpenSSL 버전과 실제 서비스의 실행 환경을 함께 기록한다. 다른 OpenSSL CLI의 성공은 HAProxy의 지원 증거가 아니다. 설정 조사는 대상 서비스에 한정하고 개인키·전체 환경변수·토큰을 로그에 출력하지 않는다. SELinux·방화벽을 끄지 말고 필요한 파일 레이블과 허용된 경로를 맞춘다.

진단에는 Bash, OpenSSL, `flock`, `timeout`, `ss`, `awk`, `sha256sum`, `rg`가 필요하다. `rg`가 없으면 동등한 `grep -E`/`grep -F`로 검사한다. 도구 미설치와 암호 정책 실패를 구분한다.

### 2.3 xwafd와 CA 사전 조건

- xwafd: 실제 데이터플레인 이미지와 빌드 Go 버전을 확인한다. 제공된 현황은 Go 1.26이며, **표준 Go의 ML-DSA 인증서·TLS 지원은 1.27에 추가**되었다. 표준 라이브러리를 사용하는 G4 구현은 Go 1.27 이상을 기준으로 빌드·의존성·회귀를 확인한다. 업그레이드·배포 완료는 실제 빌드와 8장 결과가 있어야 인정한다. [S9]
- 양단: ML-DSA 체인·TLS 인증, 지정 하이브리드 그룹·cipher, CRL 검증을 각각 확인한다. Gateway의 OpenSSL 기능이 Go 엔진에 자동으로 전달되는 것은 아니다.
- 루트: 오프라인 수동 키 생성·CSR 서명·CRL 갱신. 암호는 대화형으로 입력하고 명령 인수·스크립트·채팅에 저장하지 않는다.
- 발급 CA: Control Plane의 소프트웨어 ML-DSA-65 키와 OCI Vault AES KEK를 사용하는 봉투 암호화. OCI Vault가 ML-DSA 서명을 직접 제공한다고 가정하지 않는다. G2에서 KEK·접근 정책·복호화·무인 서명·복구를 확인한다.
- CA 상태: 수동 `openssl ca`의 index·serial·CRL number·잠금 규칙을 제품에서는 DB 트랜잭션과 발행 상태 관리로 구현한다. 최초 발급 CA 인증서는 오프라인 루트가 수동 서명한다.
- 시간: CA·Gateway·xwafd의 시각을 맞춘다. 시간 오류를 인증서 검증 해제로 해결하지 않는다.
- PKI: 기존 RSA CA의 키·상태를 재사용하지 않는다. 이미 승인된 공유 ML-DSA 루트 세대가 있으면 출처·알고리즘·기간·CRL·사이트 이름 할당을 검증하고 재사용한다.

이하 명령은 **오프라인 Root / 발급 CA 수동 참조 환경 / Gateway** 역할을 구분한다. 실행 환경이나 세션이 바뀌면 해당 역할의 `SSL`, `CA_DIR`, `NAME` 등을 다시 설정한다. 제품 실행에서는 Control Plane·Agent가 같은 입력과 검증을 관리한다.

## 3. ML-DSA-65 사설 CA 초기화

이 절의 대상은 **xwafd가 TLS 클라이언트이고 고객 Gateway의 HAProxy가 TLS 서버인 구간**입니다. 루트 CA, Control Plane의 발급 CA 서비스, Gateway는 구분된 실행 환경입니다. 루트 CA 키는 오프라인에 두고, 발급 CA 키는 암호화하여 Control Plane에만 보관합니다. CA 개인키를 엣지·사이트 Pod·Gateway로 전달하지 않습니다. 기존 RSA CA에서 발급한 인증서는 이 절의 새 ML-DSA-65 체인을 대신할 수 없습니다.

| No. | 실행 환경 | 개인키·인증서와 운영 주체 | 기본 유효기간 |
|---:|---|---|---|
| 1 | 오프라인 루트 CA | AES-256-CBC로 암호화한 ML-DSA-65 루트 개인키와 자체 서명 인증서. 사람이 수동으로 루트 작업·발급 CA CSR 서명·루트 CRL 서명 수행 | 1,825일, 약 5년 |
| 2 | Control Plane 발급 CA 서비스 | 소프트웨어 ML-DSA-65 발급 CA 개인키를 AES-256 봉투 암호화로 보관. OCI Vault의 AES KEK로 암호화 키를 보호하고, 인증서·발급 CA CRL을 무인 서명 | 730일, 약 2년 |
| 3 | 고객 Gateway Agent | 해당 Gateway에서 새 ML-DSA-65 서버 키와 CSR을 생성. 서버 키는 생성한 Gateway 밖으로 나가지 않음 | 90일 |
| 4 | 옵션 ON 사이트의 xwafd Pod | 공유 루트의 공개 인증서와 두 CA의 CRL을 사이트 전용 `origin-trust` ConfigMap에서 읽음 | CA 교체·CRL 갱신 정책에 따름 |

**제품 운영과 수동 참조 시험을 구분합니다.** 루트 작업은 아래 수동 절차를 운영에 그대로 사용합니다. 발급 CA의 `openssl ca`·암호 프롬프트·파일 기반 상태는 구현 기준과 격리 수동 시험용이며, 제품의 발급·갱신·폐기·CRL 서명은 Control Plane 서비스가 §3.3의 동등한 규칙으로 자동 수행합니다. 제품 발급 CA 키를 수동 시험용 디렉터리로 내보내지 않습니다. `openssl ca` 참조 시험에서는 자체 동시 실행 제어가 없으므로 **모든 발급·폐기·CRL 생성은 `ca` 함수를 통해 실행**하고 CA별 파일 잠금을 사용합니다. [OpenSSL ca](https://docs.openssl.org/3.5/man1/openssl-ca/)

### 3.1 루트 운영 환경과 발급 CA 참조 시험 환경 선택

**오프라인 루트 CA 장비**에서 새 Bash 세션을 열 때 다음을 실행합니다. `SSL`은 이 장비에 설치한 검증된 OpenSSL 3.5 이상 바이너리로 지정합니다. Gateway의 바이너리 경로를 CA 장비에 그대로 적용하지 않습니다.

~~~bash
CA_DIR="$HOME/xwaf-pqc-root-ca-v2"
SSL=openssl
"$SSL" version
"$SSL" list -signature-algorithms
~~~

**발급 CA의 격리 수동 시험 환경**에서는 위 블록 대신 다음을 실행합니다. 제품의 발급 CA 서비스는 이 파일 경로를 운영 저장소로 사용하지 않고 §3.3의 암호화 저장소와 DB를 사용합니다.

~~~bash
CA_DIR="$HOME/xwaf-pqc-issuing-ca-v2"
SSL=openssl
"$SSL" version
"$SSL" list -signature-algorithms
~~~

두 환경 모두 `ML-DSA-65`를 지원해야 합니다. **이 PKI 세대는 루트 하나를 공유하며 테넌트별 루트를 만들지 않습니다.** 테넌트 분리는 Control Plane이 등록·인증된 Gateway와 사이트의 관계를 확인하고 `<gatewayId>.<siteId>.gw.xwaf.internal` 검증 이름을 직접 부여하는 방식으로 구현합니다. 발급 이력·권한·배포 대상은 테넌트·사이트·Gateway별로 관리합니다. 새 CA 디렉터리의 `pqc`·`v2` 표기는 기존 RSA CA의 상태와 키를 분리하기 위한 이름이며, 기존 CA 디렉터리를 재사용하지 않습니다. 선택한 수동 환경에서 다음 함수를 정의합니다. **새 세션에서는 위 역할별 변수 설정과 아래 함수 정의를 다시 실행**합니다. 이후의 초기화 블록은 다시 실행하지 않습니다.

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

오프라인 루트 운영 환경과 발급 CA 참조 시험 환경에서 각각 최초 한 번만 실행합니다. `mkdir`가 기존 디렉터리를 감지하면 중단하므로 기존 CA 데이터베이스·일련번호를 초기화하지 않습니다. 실패한 초기화를 재시도할 때도 기존 디렉터리를 지우지 말고 생성된 파일과 실패 원인을 먼저 확인합니다. Control Plane 제품 구현은 아래 `index.txt`·`serial`·`crlnumber`와 잠금의 의미를 §3.3의 DB·트랜잭션으로 유지합니다.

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

### 3.3 Control Plane 발급 CA의 키 보호와 상태 일관성

P1에 따라 발급 CA 키는 **소프트웨어 ML-DSA-65 키**로 생성하며, OCI Vault가 ML-DSA 서명을 지원한다고 가정하지 않습니다. OCI Vault에는 `compartment xwaf`의 AES KEK를 두고, 발급 CA 서비스만 필요한 암복호화 작업을 할 수 있도록 권한을 제한합니다. KEK 준비는 G2 인프라 작업입니다.

권고 봉투 암호화 구현은 다음과 같습니다. 무작위 AES-256 데이터 암호화 키(DEK)로 ML-DSA-65 개인키를 인증된 암호화 방식으로 암호화하고, DEK를 OCI Vault AES KEK로 감쌉니다. Control Plane에는 개인키 암호문, 감싼 DEK, KEK 버전, nonce·인증 태그, CA 세대·키 식별자만 영속 저장합니다. AES-256-GCM을 선택하면 같은 DEK에서 nonce를 재사용하지 않으며, CA 세대·키 식별자를 인증할 부가 데이터에 연결합니다. 구체적인 Vault API와 키 형식은 G2에서 검증합니다. KEK/DEK 구분과 봉투 암호화 개념은 OCI 공식 자료를 참고합니다. [S17]

서명 시 서비스 신원으로 감싼 DEK를 풀고, 개인키는 **서명 작업에 필요한 동안만 메모리에서** 복호화합니다. 평문 개인키·DEK를 파일·로그·메트릭·코어 덤프에 남기지 않고 사용 후 참조를 해제하며, 사용 언어와 런타임에서 가능한 메모리 삭제·덤프 방지 조치를 적용합니다. 사람의 암호 입력 없이 인증서와 발급 CA CRL을 서명합니다. 루트 키는 이 경로에 넣지 않습니다.

| No. | 수동 참조 상태·규칙 | Control Plane 제품 구현 |
|---:|---|---|
| 1 | `index.txt`, `newcerts` | CA 세대·인증서 serial·상태·유효기간·폐기 시각/사유와 발급한 공개 인증서를 DB에 보관 |
| 2 | `serial` | CA별 일련번호 유일성 보장. 트랜잭션으로 예약하고 실패·재시도·복구 시 이미 사용한 번호를 재사용하지 않음 |
| 3 | `crlnumber` | CA별 CRL 번호를 단조 증가시키고, 번호와 서명된 CRL의 해시·발행 시각을 함께 기록 |
| 4 | `flock` | CA별 발급·폐기·CRL 스냅샷의 일관성을 DB 잠금·트랜잭션으로 보장. 여러 서비스 인스턴스가 동시에 같은 상태를 갱신하지 않음 |
| 5 | CSR 검증·`copy_extensions = none` | 등록·인증된 요청자의 Gateway·사이트 관계 확인, CSR 서명/키 알고리즘 검사, Control Plane의 승인 이름으로 SAN 직접 작성 |
| 6 | 파일 생성·배포 | 서명 완료와 발급 상태를 일관되게 확정한 뒤 배포 이벤트 발행. 재시도는 요청 ID로 중복 발급·중복 폐기를 방지 |
| 7 | CA 백업·복원 | 암호화 키 자료, KEK 버전 참조, CA 상태·인증서·CRL 기록을 함께 보호. 복원으로 serial·CRL 번호가 역행하지 않도록 검증 |

KEK 교체는 CA 인증서 교체와 다른 작업입니다. KEK 교체 전후에 기존 발급 CA 키와 백업을 복호화할 수 있는지 확인하고, 암호화 메타데이터와 Vault 키 버전의 연결을 유지합니다. OCI Vault 작업이 불가능하면 발급·재서명을 실패 처리하고 경보를 남깁니다.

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
    cp -- "$CA_DIR/ca.crt" "$CA_DIR/export/xwaf-gw-root-ca.crt"
)
~~~

출력의 `Public Key Algorithm`과 두 `Signature Algorithm`이 모두 `ML-DSA-65`여야 합니다. 공개 루트의 배포 이름은 **`xwaf-gw-root-ca.crt`(PEM)**입니다. 인증서 DER 바이트에 대한 SHA-256 지문을 콘솔과 별도 신뢰 경로에 기록합니다. PEM 파일의 `sha256sum`과 인증서 지문은 서로 다른 값이므로 계약의 `rootSha256`은 인증서 지문으로 일관되게 비교합니다.

### 4.2 발급 CA 키와 CSR 생성 — Control Plane

제품에서는 Control Plane이 ML-DSA-65 키와 발급 CA CSR을 생성하고, §3.3의 봉투 암호화로 키를 저장합니다. 개인키는 Control Plane 밖으로 내보내지 않으며 **`issuing.csr`만** 오프라인 루트로 전달합니다. CSR의 공개키가 보관한 개인키와 대응하는지 확인하고 CSR SHA-256을 기록합니다.

아래 명령은 §3.1의 **발급 CA 참조 시험 환경**에서 동일한 키·CSR 형식과 검증을 확인하는 예시입니다. 이때 표시되는 암호 프롬프트는 참조 시험에만 해당하며, 제품 무인 서명 절차가 아닙니다. 시험용 암호화 개인키도 해당 환경에 남깁니다.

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

루트 장비에서 §3.1의 루트 환경을 다시 확인합니다. 전달받은 CSR을 `$CA_DIR/issuing.csr`에 놓고 SHA-256을 Control Plane의 승인 기록과 별도 신뢰 경로로 대조합니다. **발급 CA CSR 승인은 사람이 수행하고 오프라인 루트로 730일 인증서를 서명합니다.** P7에 따라 인증서에 공개 CRL URL/CDP를 넣지 않습니다.

CSR의 자체 서명은 요청자가 해당 개인키를 보유함을 검사합니다. 발급 권한·조직 소유권의 승인을 대신하지 않습니다. 다음 블록의 `awk`는 **CSR 공개키 알고리즘과 CSR 자체 서명 알고리즘이 각각 정확히 ML-DSA-65인지** 검사합니다. `copy_extensions = none`이므로 발급 CA 권한과 경로 길이는 CA가 작성한 프로필에서만 부여됩니다.

~~~bash
(
    set -euo pipefail
    umask 077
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
EOF
    ca -notext -days 730 -subj '/CN=xWAF Private ML-DSA-65 Issuing CA 01' \
        -extfile "$CA_DIR/issuing-ext.cnf" -extensions issuing_ca \
        -in "$CA_DIR/issuing.csr" -out "$CA_DIR/export/issuing-ca.crt"
    "$SSL" verify -x509_strict -check_ss_sig \
        -trusted "$CA_DIR/ca.crt" "$CA_DIR/export/issuing-ca.crt"
    cp -- "$CA_DIR/ca.crt" "$CA_DIR/export/xwaf-gw-root-ca.crt"
)
~~~

`ca`가 표시하는 subject·인증서 내용을 확인한 뒤 승인합니다. 루트 인증서의 남은 수명이 731일보다 짧으면 730일 발급을 중단합니다. 루트를 교체하거나 승인된 짧은 기간으로 다시 설계해야 합니다. OpenSSL이 하위 인증서의 만료일을 자동으로 상위 CA 만료일에 맞추어 줄 것으로 가정하지 않습니다.

### 4.4 발급 CA 인증서 등록 — Control Plane

Control Plane은 루트가 반환한 `xwaf-gw-root-ca.crt`와 `issuing-ca.crt`의 공개키·서명·체인·유효기간·CA 권한을 확인하고, 발급 CA 인증서의 공개키가 보관한 개인키와 일치하는지 검사한 뒤 발급 CA 세대에 연결합니다. 루트 SHA-256 지문은 §4.1의 승인 기록과 대조합니다.

아래 명령은 **발급 CA 참조 시험 환경**에서 같은 검증을 수행하는 예시입니다. 공개 파일 두 개를 `$CA_DIR/export/xwaf-gw-root-ca.crt`, `$CA_DIR/export/issuing-ca.crt`에 놓습니다. 프롬프트에는 시험용 발급 CA 개인키의 암호를 입력합니다. 제품의 키 일치 검사는 Control Plane의 보호된 메모리에서 수행합니다.

~~~bash
(
    set -euo pipefail
    umask 077
    exec 9>"$CA_DIR/.lock"
    flock -x 9
    test ! -e "$CA_DIR/ca.crt"
    "$SSL" x509 -in "$CA_DIR/export/xwaf-gw-root-ca.crt" -noout -sha256 -fingerprint
    cert_pub=$("$SSL" x509 -in "$CA_DIR/export/issuing-ca.crt" -noout -pubkey)
    key_pub=$("$SSL" pkey -in "$CA_DIR/private/ca.key" -pubout)
    test "$cert_pub" = "$key_pub"
    "$SSL" verify -x509_strict -check_ss_sig \
        -trusted "$CA_DIR/export/xwaf-gw-root-ca.crt" "$CA_DIR/export/issuing-ca.crt"
    cp -- "$CA_DIR/export/xwaf-gw-root-ca.crt" "$CA_DIR/xwaf-gw-root-ca.crt"
    cp -- "$CA_DIR/export/issuing-ca.crt" "$CA_DIR/ca.crt"
    "$SSL" x509 -in "$CA_DIR/ca.crt" -noout -text |
        awk '/Public Key Algorithm:|Signature Algorithm:/ { print }'
)
~~~

공개키·서명 알고리즘은 모두 `ML-DSA-65`여야 합니다. 발급 CA 개인키, 루트 CA 개인키, `index.txt`, `serial`, `crlnumber`, `newcerts` 및 이에 대응하는 Control Plane의 내부 CA 상태를 Gateway·엣지·xwafd Pod에 배포하지 않습니다.

## 5. ML-DSA-65 Gateway 서버 인증서 발급

### 5.1 키와 CSR 생성 — 고객 Gateway Agent

제품에서는 **Agent가 각 Gateway에서 해당 노드의 서버 개인키와 CSR을 자동 생성**합니다. `NAME`은 Control Plane이 등록·인증된 Gateway와 사이트의 연결 관계를 확인하여 정한 `<gatewayId>.<siteId>.gw.xwaf.internal`입니다. Agent나 사용자가 CSR의 SAN으로 검증 이름을 임의 선택하지 않습니다. 식별자는 Control Plane이 DNS 레이블 형식·길이와 충돌 여부를 검증한 값이어야 합니다.

연결 대상 주소가 Gateway IP여도 인증서는 위 DNS 이름으로 검증합니다. 단일 DNS SAN을 사용하며 IP SAN·와일드카드·다른 사이트의 이름을 이 프로필에 추가하지 않습니다. 서버 키는 Gateway의 제한된 권한 영역에만 저장하며, 노드 간에도 공유하지 않습니다. 무인 기동용 `site.pem`에는 서버 키가 포함되므로 디렉터리와 파일 권한, 서비스 실행 계정의 접근을 제한합니다.

아래는 **Agent 구현 기준 및 수동 시험 명령**입니다. 시험 VM에는 SSH가 없으며 cloud-init과 Agent로 실행·보고합니다. OS 기본 OpenSSL을 먼저 사용하고, 사전 시험에서 미지원이 확인된 경우에만 승인된 `/opt` 별도 빌드 경로를 사용합니다. `NAME` 자리표시자는 Control Plane이 제공한 실제 이름으로 바꾸며 그대로 실행하면 중단됩니다. `REQ_DIR` 생성은 **신규 발급 또는 키 교체당 한 번** 수행하고, 이후 단계에서는 기존 경로를 이어 사용합니다.

~~~bash
SSL=openssl
NAME='__CONTROL_PLANE_VERIFY_NAME__'
KEY_HOME=/root/xwaf-pki-work
install -d -m 0700 "$KEY_HOME"
REQ_DIR=$(mktemp -d "$KEY_HOME/request.XXXXXXXX")
printf 'Gateway 작업 경로: %s\n' "$REQ_DIR"
(
    set -euo pipefail
    umask 077
    test "$NAME" != '__CONTROL_PLANE_VERIFY_NAME__'
    [[ "$NAME" =~ ^[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\.[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\.gw\.xwaf\.internal$ ]]
    test -n "$REQ_DIR"
    test -d "$REQ_DIR"
    test ! -e "$REQ_DIR/server.key"
    "$SSL" genpkey -algorithm ML-DSA-65 -out "$REQ_DIR/server.key"
    "$SSL" req -new -subj '/CN=xWAF Origin Gateway' -addext "subjectAltName=DNS:$NAME" \
        -key "$REQ_DIR/server.key" -out "$REQ_DIR/server.csr"
    "$SSL" req -in "$REQ_DIR/server.csr" -noout -verify -subject
    sha256sum "$REQ_DIR/server.csr"
)
~~~

Agent가 인증된 관리 경로로 Control Plane에 전달하는 키 관련 파일은 **`server.csr`만**입니다. 요청에는 사이트·Gateway 식별자, Control Plane이 부여한 이름, CSR SHA-256과 요청 ID를 연결합니다. `server.key`와 `site.pem`을 Control Plane이나 xWAF에 보내지 않습니다.

### 5.2 요청 준비 — Control Plane 발급 CA

제품에서는 Control Plane이 Agent의 등록·인증 상태, 테넌트·사이트·Gateway 연결 관계와 요청 ID를 확인합니다. `NAME`은 **Control Plane의 등록 정보에서 직접 산출**하고, CSR에 적힌 CN/SAN이나 요청 본문에 임의로 넣은 이름을 그대로 신뢰하지 않습니다. 다른 사이트의 이름을 요구하는 CSR은 거절하거나 승인된 이름으로만 재작성하며, 다른 사이트 이름의 인증서를 발급하지 않습니다.

수동 참조 시험에서는 §3.1의 발급 CA 시험 환경에 `CA_DIR`, `SSL`, `ca` 함수를 설정합니다. 아래 `NAME`을 Control Plane의 승인 기록과 대조한 실제 값으로 바꾼 뒤 준비 블록을 실행하고, 전달받은 `server.csr`을 출력된 `$ISSUE_DIR`에 놓습니다.

~~~bash
NAME='__CONTROL_PLANE_VERIFY_NAME__'
ISSUE_DIR=$(mktemp -d "$CA_DIR/request.XXXXXXXX")
printf 'CA 요청 경로: %s\n' "$ISSUE_DIR"
~~~

새 세션에서 요청 처리를 이어 갈 때는 `ISSUE_DIR`을 기존 경로로 지정합니다. `mktemp`를 다시 실행하면 다른 빈 디렉터리가 생깁니다.

### 5.3 Control Plane이 정한 SAN으로 서명 — 발급 CA

**CA가 SAN을 직접 작성하고 CSR 확장을 복사하지 않는 규칙은 필수입니다.** 제품에서는 발급 CA 서비스가 소유자, 등록·인증된 Gateway, 사이트, Control Plane의 검증 이름, CSR SHA-256을 확인한 뒤 무인 서명합니다. `copy_extensions = none`과 동일한 규칙을 적용하여 CSR의 SAN·CA 권한을 복사하지 않습니다. CA가 subject와 SAN을 작성합니다. CN은 표시용 `xWAF Origin Gateway`로 두고, 실제 이름 검증에는 승인한 `NAME`을 정확하게 넣은 DNS SAN만 사용합니다. 서버 인증 프로필은 `CA:FALSE`, `digitalSignature`, `serverAuth`입니다. [RFC 8446 서버 인증서](https://www.rfc-editor.org/rfc/rfc8446.html#section-4.4.2.2)

아래는 같은 승인·서명·검증을 확인하는 **수동 참조 시험**입니다. 제품은 아래 파일 상태 대신 §3.3의 DB 트랜잭션과 봉투 암호화 키를 사용하며, 프롬프트 없이 서명합니다.

~~~bash
(
    set -euo pipefail
    umask 077
    test "$NAME" != '__CONTROL_PLANE_VERIFY_NAME__'
    [[ "$NAME" =~ ^[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\.[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\.gw\.xwaf\.internal$ ]]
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
    for cert in "$CA_DIR/ca.crt" "$CA_DIR/xwaf-gw-root-ca.crt"; do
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
EOF
    ca -notext -days 90 -subj '/CN=xWAF Origin Gateway' \
        -extfile "$ISSUE_DIR/server-ext.cnf" -extensions server_leaf \
        -in "$ISSUE_DIR/server.csr" -out "$ISSUE_DIR/server.crt"
    "$SSL" verify -x509_strict -check_ss_sig -purpose sslserver \
        -verify_hostname "$NAME" -trusted "$CA_DIR/xwaf-gw-root-ca.crt" \
        -untrusted "$CA_DIR/ca.crt" "$ISSUE_DIR/server.crt"
    cp -- "$CA_DIR/ca.crt" "$ISSUE_DIR/issuing-ca.crt"
    cp -- "$CA_DIR/xwaf-gw-root-ca.crt" "$ISSUE_DIR/xwaf-gw-root-ca.crt"
    "$SSL" x509 -in "$ISSUE_DIR/server.crt" -noout -serial -dates \
        -ext subjectAltName,extendedKeyUsage -sha256 -fingerprint
)
~~~

루트 또는 발급 CA의 남은 수명이 91일보다 짧으면 90일 서버 인증서 발급을 중단합니다. CA 교체가 필요한지 판단한 뒤 유효기간 정책을 다시 승인합니다.

Control Plane은 Agent의 기존 요청과 연결하여 공개 파일 `server.crt`, `issuing-ca.crt`, `xwaf-gw-root-ca.crt`를 반환합니다. 수동 시험에서는 기존 `$REQ_DIR`에 놓습니다. 발급 이력에는 테넌트·사이트·Gateway 식별자, 검증 이름, CSR SHA-256, 인증서 일련번호·지문·만료 시각, 인증된 서비스 신원 또는 수동 승인자, 정책·요청 ID, 배포 대상을 기록합니다. **Agent는 만료 30일 전 갱신을 시작하고 해당 Gateway에서 새 키·CSR을 생성**합니다. 반환된 인증서의 검증·교체·롤백은 G3와 §9의 Agent 배포 절차를 따릅니다.

## 6. ML-DSA-65 CRL, 신뢰 배포와 Gateway PEM 생성

### 6.1 CRL 생성·갱신·폐기 전파 — 루트와 Control Plane

**공개 CRL URL/CDP를 두지 않습니다.** 인증서에 `crlDistributionPoints`를 넣지 않으며 CRL 전용 공개 서버·DNS·인터넷 입구를 만들지 않습니다. 검증 주체인 xwafd에 **Control Plane → 엣지 → 옵션 ON 사이트 Pod** 경로로 서명된 CRL을 직접 배포합니다.

서비스를 처음 사용하기 전에 **빈 CRL이라도 루트와 발급 CA 각각에서 생성**합니다. 루트 CRL은 발급 CA의 폐기 상태를, 발급 CA CRL은 Gateway 서버 인증서의 폐기 상태를 확인합니다. 두 CRL 모두 해당 CA의 ML-DSA-65 키로 서명합니다. [OpenSSL CRL 옵션](https://docs.openssl.org/3.5/man1/openssl-ca/#crl-options)

| No. | CRL | 유효기간 | 갱신 시작 | 서명·배포 주체 |
|---:|---|---|---|---|
| 1 | 루트 CA CRL | 180일 | 만료 30일 전 | 오프라인 루트에서 사람이 수동 서명. Control Plane은 만료 감시·작업 알림·서명본 수령 후 배포 |
| 2 | 발급 CA CRL | 14일 | 만료 3일 전 | Control Plane 스케줄이 봉투 암호화 키로 무인 재서명하고 즉시 배포 |

인증서 폐기 시 정기 일정을 기다리지 않고 즉시 새 CRL을 생성·배포합니다. **서명된 CRL 발행 후 모든 대상 xwafd의 적용 확인 목표는 5분 이내**이며 Control Plane, 엣지, 각 대상 Pod의 적용 번호·시각을 대조합니다. 루트 CA가 서명해야 하는 발급 CA 폐기는 오프라인 수동 작업이므로, 폐기 결정·루트 서명·Control Plane 등록·대상 Pod 적용 시각을 각각 기록하고 지연을 숨기지 않습니다. 필요한 수동 루트 서명을 Control Plane이 대신 수행한다고 표시하지 않습니다.

아래 명령은 **루트 운영과 발급 CA 수동 참조 시험**용입니다. 루트 CA 환경에서는 다음 변수를 사용합니다.

~~~bash
CRL_NAME=xwaf-root-ca
CRL_DAYS=180
~~~

발급 CA 참조 시험 환경에서는 다음 변수를 사용합니다. 제품에서는 같은 기간·서명·번호 규칙을 Control Plane 스케줄이 구현합니다.

~~~bash
CRL_NAME=xwaf-issuing-ca
CRL_DAYS=14
~~~

선택한 수동 환경에서 다음 공통 블록을 실행합니다. CA 개인키 암호는 해당 환경의 프롬프트에만 입력합니다. `CRL_DAYS`보다 CA 인증서의 남은 수명이 짧으면 중단합니다.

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
    "$SSL" crl -in "$out/$CRL_NAME.crl.pem" -noout \
        -issuer -lastupdate -nextupdate -crlnumber
    printf '직접 배포할 PEM CRL: %s\n' "$out/$CRL_NAME.crl.pem"
)
~~~

DER 변환·CDP 게시·URL 다운로드는 이 제품 경로에 필요하지 않습니다. 루트의 서명된 PEM CRL을 Control Plane에 등록하고, 발급 CA의 서명된 PEM CRL과 함께 `crls.pem`으로 묶어 배포합니다. 두 CRL의 발급자·서명·`thisUpdate`/`nextUpdate`·CRL 번호와 각 인증서의 기간을 확인합니다. 번호는 **CA 식별자·PKI 세대별로** 관리하고 역행을 거절합니다. 같은 번호를 재수신하면 같은 서명본의 재전달인지 확인하고, 같은 번호인데 내용이 다르면 거절합니다.

각 CRL에 대해 서명자와 대상 인증서 발급자를 정확히 연결해야 합니다. 루트 CRL과 발급 CA CRL의 번호를 하나의 공통 카운터처럼 비교하지 않습니다. 새 PKI 세대를 시작할 때도 승인된 세대 전환으로만 번호 기준을 바꿉니다. 인증서·CRL의 형식이나 출처가 잘못되었거나, CRL이 없거나 만료되면 옵션 ON 연결을 허용하지 않습니다. 파일을 한 번 받았다는 사실만으로 검증 완료로 처리하지 않습니다. **xwafd 데이터 경로에서 CRL 로딩·갱신·기간 재확인·폐기 시 연결 거부를 구현하고 §8.3에서 검증**합니다.

### 6.2 Gateway에서 받은 파일·체인·키 확인과 PEM 결합

제품에서는 Agent가 배포 전 검사(G3)로 수행하며, 아래 명령은 같은 검사의 수동 기준입니다. Gateway의 원래 발급 작업 경로 `REQ_DIR`에서 실행합니다. 새 세션에서는 §5.1의 `SSL`, Control Plane이 지정한 `NAME`과 **이미 생성한 `REQ_DIR` 경로**를 다시 지정합니다. `server.key`는 해당 Gateway에서 원래 생성한 키입니다. Control Plane에서 받은 공개 파일과 두 CRL의 PEM을 다음 이름으로 놓습니다.

| No. | 파일 | 용도 |
|---:|---|---|
| 1 | `server.crt` | ML-DSA-65 Gateway 서버 인증서 |
| 2 | `issuing-ca.crt` | ML-DSA-65 발급 CA 인증서; HAProxy가 전송할 중간 체인 |
| 3 | `xwaf-gw-root-ca.crt` | ML-DSA-65 루트 CA 인증서; 신뢰 앵커 |
| 4 | `server.key` | Gateway에서만 생성·보관한 ML-DSA-65 서버 개인키 |
| 5 | `xwaf-root-ca.crl.pem` | 루트가 서명한 CRL; 발급 CA의 폐기 상태 확인 |
| 6 | `xwaf-issuing-ca.crl.pem` | 발급 CA가 서명한 CRL; 서버 인증서의 폐기 상태 확인 |

모든 공개 인증서·CRL은 PEM으로 전달합니다. Agent는 인증된 관리 경로로 받은 메타데이터와 파일의 출처·지문·요청 식별자를 대조합니다.

루트 지문을 별도 신뢰 경로의 기록과 대조한 다음, 체인·호스트 이름·폐기 상태·키 일치·세 인증서의 알고리즘을 확인합니다. SHA-256 지문 확인은 단순히 수신 파일에서 지문을 출력하는 것과 다릅니다. 미리 신뢰한 값과 실제로 대조해야 합니다.

~~~bash
(
    set -euo pipefail
    umask 077
    cd "$REQ_DIR"
    "$SSL" x509 -in xwaf-gw-root-ca.crt -noout -sha256 -fingerprint
    cat xwaf-root-ca.crl.pem xwaf-issuing-ca.crl.pem > crls.pem
    "$SSL" verify -x509_strict -check_ss_sig -purpose sslserver \
        -verify_hostname "$NAME" -trusted xwaf-gw-root-ca.crt \
        -untrusted issuing-ca.crt -CRLfile crls.pem -crl_check_all server.crt
    for cert in xwaf-gw-root-ca.crt issuing-ca.crt server.crt; do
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

### 6.3 옵션 ON 사이트 Pod에 공개 신뢰 자료 배포

루트의 공개 배포 이름은 **`xwaf-gw-root-ca.crt`(PEM)**입니다. `rootCA.cer`·`plura-rootca.crt`를 새 PKI의 배포 이름으로 사용하지 않고, DER로 변환하지 않습니다. 기존 PLURA RSA 루트와 혼동하지 않도록 콘솔에 루트 인증서의 SHA-256 지문을 기록합니다.

콘솔이 사이트의 `originTrust` 계약을 엣지에 전달하면 **edge-lite가 namespace `site-<id>`의 ConfigMap `origin-trust`를 생성·갱신**합니다. 공개 정보이므로 Secret으로 저장하지 않습니다. 노드·이미지·다른 사이트의 공용 신뢰 저장소에는 설치하지 않으며 옵션 ON 사이트의 xwafd Pod에만 `/etc/xwaf/origin-trust/`를 **읽기 전용 디렉터리**로 마운트합니다. `subPath`는 사용하지 않습니다. 디렉터리 갱신은 Kubernetes의 투영 갱신과 xwafd 재읽기를 포함하여 적용 시각으로 확인합니다.

| No. | 계약·원본 | ConfigMap key | Pod에서 읽을 경로·의미 |
|---:|---|---|---|
| 1 | `originTrust.rootPem`, 공개 배포 파일 `xwaf-gw-root-ca.crt` | `xwaf-gw-root-ca.crt` | `root-ca.pem`. volume `items.path`로 이름만 매핑하며 같은 PEM 바이트 사용. 전용 `RootCAs`에 이 루트만 등록 |
| 2 | `originTrust.crlPem` | `crls.pem` | `crls.pem`. 루트 CRL + 발급 CA CRL의 서명된 PEM 묶음 |
| 3 | `originTrust.verifyName` | `verify-name` | `verify-name`. Control Plane이 정한 `<gatewayId>.<siteId>.gw.xwaf.internal` |

edge-lite는 수신한 `rootPem`을 인증서로 파싱하여 **인증서 DER 바이트의 SHA-256 지문**을 다시 계산하고 `rootSha256`과 일치하지 않으면 거절합니다. `crlNumbers`도 서명된 CRL에서 읽은 번호와 일치해야 하며, 승인된 CA 세대별로 직전 적용 번호보다 낮은 값을 거절합니다. 계약의 출처 인증 없이 PEM과 지문을 함께 바꾸는 것만으로 새 루트를 신뢰하게 해서는 안 됩니다.

배포 이름과 Pod 내부 이름은 역할을 구분한 명시적 매핑입니다. `xwaf-gw-root-ca.crt`를 파일 확장자만 보고 변환하거나, `root-ca.pem`과 다른 루트를 이중 등록하지 않습니다. xwafd는 시스템 신뢰 저장소를 합치지 않고 이 파일에서 만든 전용 `RootCAs`로 Gateway가 보내는 `server.crt → issuing-ca.crt` 체인을 검증합니다. 승인된 검증 이름·유효기간·용도·ML-DSA-65 공개키/서명·두 CA의 CRL을 모두 확인합니다.

파일 감시는 30초마다 디렉터리의 현재 투영본을 다시 확인하는 방식으로 구현합니다. 같은 ConfigMap revision의 세 파일을 일관되게 읽고 모두 검증한 뒤 새 TLS 설정으로 원자 교체합니다. 새 설정을 적용하면 유휴 연결을 닫고 이후 핸드셰이크에 새 신뢰·CRL을 사용합니다. 실제 적용한 루트 지문·CRL 번호·시각을 엣지와 콘솔에 보고하여 5분 이내 배포 확인에 사용합니다.

**옵션 상태와 파일 유효성은 구분합니다.** `originTrust.enabled`가 false이거나 기존 전체 계약에 없으면 OFF 동작입니다. edge-lite는 명시적 OFF revision의 xwafd 적용·ACK와 마운트 참조 정리를 조정한 뒤 ConfigMap을 삭제합니다. 그러나 **ON으로 승인된 사이트에서 파일이 누락·부분 갱신·파싱 실패·만료되었다고 OFF로 해석해서는 안 됩니다.** ON 상태는 신뢰 자료와 별도로 유지하고 검증 불가 시 요청을 차단합니다. OFF 전환은 콘솔의 명시적 설정 변경으로만 수행하며, xwafd가 해당 전환을 적용하도록 구성과 ConfigMap 변경을 조정합니다. 구체적인 ON↔OFF 전환·연결 풀 처리·502 및 사유 기록은 §8의 기준을 따릅니다.

기본 인증 모드에서는 xWAF Client 인증서·개인키를 배포하지 않습니다. 이 ConfigMap에는 공개 루트·CRL·검증 이름만 들어가며 Gateway의 `site.pem`·서버 개인키나 CA 개인키는 포함하지 않습니다. 프런트엔드 브라우저 사용자에게 이 사설 루트를 설치하는 절차는 이 문서의 범위에 포함하지 않습니다.

## 7. HAProxy 검증용 리스너와 PQC 협상

### 7.1 실제 실행 파일과 검증 범위

이 장은 기존 수동 시험 기준을 유지하며 **G2의 격리 시험과 G3 Agent의 배포 전 검사**에 사용한다. OS 기본 바이너리를 먼저 시험하고, 실패가 확인된 경우에만 분리 빌드로 같은 시험을 다시 수행한다. 아래 명령을 실행하기 위해 시험 VM에 SSH 입구를 추가하지 않는다.

이 단계의 통과 조건은 **운영에 사용할 HAProxy가 ML-DSA PEM을 읽고 실제 TLS 연결을 완료하는 것**이다. OpenSSL의 알고리즘 목록, 설정 파일 검사, 실제 리스너 시험은 서로 다른 확인 단계다. 설치 경로에 쓰인 버전 번호만으로 통과시키지 않는다. HAProxy는 OpenSSL을 사용하는 빌드여야 하며, 관리 서비스의 실행 파일·환경·provider·공유 라이브러리와 시험 환경을 일치시킨다. 이 장의 bind·로그 문법은 v2.0의 HAProxy 3.4 참조를 보존한 것이다. 실제 OS HAProxy에서 각 옵션·sample fetch를 확인하고, 로그 이름 차이는 동등한 관측 수단으로 조정하되 필수 암호 조건을 완화하지 않는다.

앞 단계에서 정한 `HA`, `SSL`, `NAME`, `REQ_DIR`를 같은 Bash 세션에서 사용한다. `REQ_DIR`에는 `xwaf-gw-root-ca.crt`, `issuing-ca.crt`, `server.crt`, `server.key`, `site.pem`, `crls.pem`이 있어야 한다. `site.pem`은 leaf → issuing CA → Gateway 개인키 순서이며 루트 인증서는 보내지 않는다. 개인키 원문과 TLS traffic secret은 채팅·로그에 출력하지 않는다.

~~~bash
: "${HA:?실제 HAProxy 실행 파일을 지정하세요}"
: "${SSL:?검증할 OpenSSL 실행 파일을 지정하세요}"
: "${NAME:?승인된 Gateway DNS SAN을 지정하세요}"
: "${REQ_DIR:?Gateway 번들 작업 디렉터리를 지정하세요}"
test "$NAME" != '__CONTROL_PLANE_VERIFY_NAME__'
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
    -trusted "$REQ_DIR/xwaf-gw-root-ca.crt" \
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
    for f in xwaf-gw-root-ca.crt issuing-ca.crt server.crt server.key site.pem crls.pem; do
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
                -verifyCAfile "$REQ_DIR/xwaf-gw-root-ca.crt" \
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

## 8. xwafd(Go) 클라이언트 설정·실제 엔진 시험

### 8.1 적용 대상과 사이트 옵션

원본 TLS 엔진은 **xwafd(Go)**다. 실제 실행 이미지·빌드 Go 버전·설정 생성기·활성 Pod·HTTP Transport·연결 풀·세션 캐시를 확인한다. 이 장의 요구는 브라우저용 공개 HTTPS 설정과 분리해 해당 사이트의 원본 TLS에 적용한다. NGINX의 `proxy_ssl_*` 설정으로 xwafd 구현을 대신하지 않는다.

`originTrust.enabled`와 적용 revision이 보안 모드의 기준이다. `/etc/xwaf/origin-trust/`의 세 파일은 ON 모드의 필수 입력이다. **파일 존재 여부만으로 ON/OFF를 결정하지 않는다.** enabled와 revision을 xwafd의 사이트 설정에 전달하는 연결부는 콘솔·엣지·기능 세션이 함께 구현한다. 파일만 전달한 상태는 계약 구현 완료가 아니다.

| No. | 계약·자료 상태 | xwafd 동작 |
|---:|---|---|
| 1 | `enabled: false`, 또는 구형 사이트 계약에 `originTrust`가 없음 | 기존 원본 TLS 동작 유지. `InsecureSkipVerify: true`; ON 전용 암호·CRL 제약을 적용하지 않음 |
| 2 | `enabled: true`, 루트·CRL·검증 이름이 완전하고 유효함 | 아래 ON 전용 설정과 검증을 모두 적용 |
| 3 | `enabled: true`, 파일 누락·파싱 실패·잘못된 지문·이름·CRL | 검증할 수 없는 요청은 502. OFF로 바꾸거나 검증 없는 원본으로 재시도하지 않음 |
| 4 | ON에서 새 신뢰 revision 수신 | 전체 후보를 검사해 새 정책으로 원자 전환. 오류 시 적용 실패를 보고하고, 이전 정책은 여전히 유효한 범위에서만 유지 |
| 5 | ON↔OFF의 명시적 설정 변경 | 새 revision과 새 Transport를 준비·검증한 뒤 전환. 자동 fallback과 구분하고 전체 Pod ACK 후 콘솔에 적용 완료 표시 |

이전의 유효한 revision을 유지하더라도 새 revision의 적용 완료 ACK를 보내지 않는다. CRL 발행 후 5분 안에 모든 대상 Pod의 적용을 확인하지 못하면 배포 목표 미달로 보고한다.

ON 상태의 Pod 재시작에서도 enabled를 복원해야 한다. ConfigMap이 늦게 붙거나 삭제됐다는 이유로 기존 OFF 기본값으로 시작하면 안 된다. revision 역행이나 오래된 이벤트로 ON 상태를 덮어쓰지 않는다. 신규 revision에 포함된 옵션 누락의 의미도 기존 edge-site의 전체 설정/부분 수정 계약에 맞춰 해석한다. 부분 업데이트에서 필드가 생략됐다고 적용 중인 ON을 해제하지 않는다.

### 8.2 ON 전용 TLS 구현과 콘솔·엣지 계약

#### 8.2.1 tls.Config와 검증 순서

표준 Go 1.27 이상에서 ML-DSA 인증서·TLS를 구현할 수 있다. 기능 세션은 실제 xwafd의 빌드·의존성과 동일 이미지의 상호운용을 확인한다. 버전 번호만으로 G4를 통과시키지 않는다. [S9]

| No. | 설정/검사 | ON 요구사항 |
|---:|---|---|
| 1 | `InsecureSkipVerify` | **false**. 기본 체인·서버 이름 검증을 유지한 뒤 추가 정책 검사 |
| 2 | `RootCAs` | 새 `x509.CertPool`에 `root-ca.pem`의 승인 루트만 추가. 시스템 루트와 병합하지 않음 |
| 3 | `ServerName` | `verify-name`의 `<gatewayId>.<siteId>.gw.xwaf.internal`. 원본 IP와 구분 |
| 4 | `MinVersion`, `MaxVersion` | 모두 `tls.VersionTLS13` |
| 5 | `CurvePreferences` | `[]tls.CurveID{tls.X25519MLKEM768}`만 |
| 6 | `VerifyConnection` | 검증된 체인·ML-DSA-65·CRL·실제 cipher/group을 아래 순서로 확인 |
| 7 | TLS 1.3 cipher | `cs.CipherSuite == tls.TLS_AES_256_GCM_SHA384`를 콜백에서 확인. `CipherSuites` 필드로 TLS 1.3을 제한했다고 처리하지 않음 |
| 8 | 시험 시 세션 | `ClientSessionCache: nil`로 신규 전체 핸드셰이크 확보. 운영 재개 정책은 8.4절에 따라 별도 검증 |

위 표는 xwafd에 구현할 설정 기준이다. 원본 `http.Transport`는 사이트·원본·정책 revision별로 구분하고, 다른 사이트의 `ServerName`, 신뢰, OFF 연결 풀을 공유하지 않는다. TLS 1.3 cipher 제한과 콜백 동작은 Go `crypto/tls` 문서를 따른다. [S10]

**추가 검증 순서**

1. 기본 체인·기간·이름·`serverAuth` 검증 성공을 확인한다. 승인 루트와 연결되는 leaf → Issuing → Root 경로를 사용한다. `VerifiedChains`가 없거나 예상하지 않은 CA 경로이면 실패한다.
2. leaf·Issuing·Root의 공개키 파라미터와 인증서 서명이 모두 **ML-DSA-65**인지 확인한다. 단순 `MLDSA`라는 계열 이름만으로 44/65/87을 구별했다고 처리하지 않는다. 루트 자체 서명은 신뢰 자료 수입 단계에서도 별도로 검증한다. SAN에는 Control Plane이 지정한 정확한 DNS 이름이 있어야 하며 CN-only는 거절한다. [S14]
3. **Go의 기본 X.509 검증은 CRL 폐기를 자동 검사하지 않으므로 별도 검사를 구현한다.** `crls.pem`의 두 CRL을 실제 발급자 인증서에 연결하여 issuer·AKI·ML-DSA-65 서명·`thisUpdate`·`nextUpdate`·CRL number를 확인한다. 발급 CA CRL로 leaf serial, 루트 CRL로 Issuing serial을 검사한다. 둘 중 하나가 없거나 만료·미래 발행·잘못된 서명이면 거절한다. CA 세대/발급자 키별로 CRL 번호의 역행을 거절한다. [S15]
4. 실제 `Version`, `CurveID`, `CipherSuite`가 지정 값인지 확인한다. cipher는 **핸드셰이크 검증 중 `VerifyConnection`에서 확인해 업무 HTTP를 보내기 전에 거절**한다. 허용된 cipher를 받기 위해 HTTP 요청을 검증 없는 연결로 다시 보내지 않는다.
5. 실패하면 해당 요청은 **502**로 처리하고 신뢰·이름·폐기·CRL 상태·알고리즘·설정 중 구체적 원인을 운영 로그에 기록한다. 상세 내부 경로나 키 정보를 사용자 응답에 노출하지 않는다.

Go 1.27 표준 `crypto/tls` 공개 API의 `tls.Config`에는 클라이언트가 서버의 TLS 서명 허용 목록을 직접 지정하는 필드가 없다. `Certificate.SupportedSignatureAlgorithms`는 자신의 개인키가 사용할 서명 방식에 대한 값이다. **체인의 ML-DSA-65 공개키·서명 제한 + Gateway의 `sigalgs mldsa65` + 신규 전체 핸드셰이크와 고전 서명 거절 시험**으로 조건을 확인한다. 인증서의 서명 알고리즘을 TLS `CertificateVerify`의 실제 관측값이라고 기록하지 않는다. [S10]

상태에는 실제 연결의 TLS 버전·`CurveID` 그룹·cipher·leaf 인증서 DER의 SHA-256 지문, 적용 revision·시각과 성공/실패를 기록한다. Go 공개 `ConnectionState`로 직접 읽을 수 없는 CertificateVerify 방식은 서버 strict 설정과 전체 핸드셰이크 증거를 종합한 판단으로 구분한다. 직접 관측하는 서명 증거는 7장의 OpenSSL 시험도 유지한다.

#### 8.2.2 edge-site 다음 판의 originTrust 계약

| No. | 계약 칸 | 의미와 처리 |
|---:|---|---|
| 1 | `originTrust.enabled` | 사이트 옵션. false 또는 기존 전체 계약에 없는 경우 OFF. ON의 자료 오류를 false로 바꾸지 않음 |
| 2 | `originTrust.rootPem` | 공개 `xwaf-gw-root-ca.crt`의 PEM. ON에서 승인 루트만 전용 pool에 등록 |
| 3 | `originTrust.rootSha256` | 인증서 DER 바이트의 SHA-256 지문, 소문자 64자리 hex. 엣지가 재계산해 다르면 거절 |
| 4 | `originTrust.verifyName` | Control Plane이 정한 `<gatewayId>.<siteId>.gw.xwaf.internal`. 사이트·Gateway 귀속 검증 후 사용 |
| 5 | `originTrust.crlPem` | 루트 CRL과 발급 CA CRL을 함께 담은 PEM 묶음 |
| 6 | `originTrust.crlNumbers` | 각 CRL의 발급자 키/PKI 세대 식별과 번호. 실제 PEM에서 읽은 번호와 대조하고 역행 거절 |
| 7 | 상태 응답 | 적용 revision, 루트 지문, 두 CRL 번호·적용 시각·결과, 마지막 실제 핸드셰이크의 버전·그룹·cipher·leaf 지문 |

CRL 번호는 손실 없는 정수 문자열 등 계약의 합의된 형식으로 전달한다. 동일 발급자/세대의 **같은 번호·같은 내용 재전송은 허용**하고, 낮은 번호 또는 같은 번호의 다른 내용은 거절한다. CA 세대가 바뀌면 별도의 승인된 세대 전환으로 처리한다. 기존 edge-site revision을 사용하여 재전송·적용 순서를 일치시키며 구체적인 직렬화 형식은 콘솔·엣지 세션이 확정한다.

발급자 키·PKI 세대별 마지막 승인 CRL 번호와 내용 지문은 엣지·Pod 재시작 후에도 복구할 수 있게 관리한다. 비교 상태를 잃었다는 이유로 이전 CRL을 새 자료로 승인하지 않는다. 저장·전달 위치는 기존 사이트 revision 관리와 함께 구현한다.

edge-lite는 계약을 검사하고 `site-<id>` namespace의 **`origin-trust` ConfigMap을 작성·교체**한다. 6.3절의 key→파일 매핑으로 `/etc/xwaf/origin-trust/`에 읽기 전용 디렉터리 마운트한다. `subPath`를 사용하지 않으며 Secret·노드 공용 trust·이미지 공용 trust로 배포하지 않는다. 루트와 CRL 묶음·이름을 하나의 정책 revision으로 취급한다. [S13]

**원본 접속 테스트도 ON이면 실제 xwafd와 같은 SNI·체인·CRL·암호 검증을 적용한다.** 지금의 “SNI 없이·검증 없이” 성공 결과를 ON 사이트의 정상 상태로 표시하지 않는다. 사설 IP 차단(`forbidden_address`)의 시험 예외는 13.3절에 따른다.

OFF 전환은 새 사이트 설정을 실제 xwafd에 적용하고 상태 ACK를 받은 뒤 ConfigMap과 마운트 참조를 정리한다. **ConfigMap 삭제만으로 보안 모드가 바뀌거나 기존 Pod의 파일이 즉시 없어졌다고 가정하지 않는다.** OFF에서도 이전 ON Transport가 새 요청에 재사용되지 않도록 교체한다.

### 8.3 실제 xWAF 요청에서 확보할 증거

loopback 리스너는 다른 장비의 xwafd가 접근할 수 없다. G4에서는 엣지 Pod가 같은 VCN의 시험 Gateway 사설 IP:443에 접근하는 경로를 사용한다. 승인된 별도 시험 route 또는 노드별 전환 절차로 호출하며 임시 리스너를 인터넷에 공개하지 않는다.

HAProxy 시험 frontend 또는 승인된 Gateway frontend에서 아래 log-format을 사용할 수 있다. 실제 설치된 OS HAProxy 버전에서 지원 여부를 확인하고, 기존 logging 정책과 맞춰 전체 후보 설정 검사를 거친다. 이 기록은 공개 TLS 메타데이터이며 traffic secret logging은 필요 없다.

~~~haproxy
    http-request set-var(txn.pqc_probe) req.hdr(X-XWAF-PQC-Probe)
    log-format "probe=%[var(txn.pqc_probe)] source=%ci:%cp tls=%[ssl_fc_protocol] group=%[ssl_fc_curve] cipher=%[ssl_fc_cipher] resumed=%[ssl_fc_is_resumed] cert=%[ssl_fc_crtname] leaf_key=%[ssl_f_key_alg] leaf_sig=%[ssl_f_sig_alg] status=%ST"
~~~

시험 요청마다 무작위 식별자를 넣고 xwafd와 HAProxy 로그의 시간·식별자·원본 연결을 대조한다. `resumed=0`, TLS 1.3, X25519MLKEM768, 지정 cipher와 ML-DSA leaf를 확인한다. `ssl_fc_curve`는 실제 그룹, `ssl_f_sig_alg`는 인증서 서명이며 CertificateVerify 관측치가 아니다. 활성 bind의 `sigalgs mldsa65`, ML-DSA-65 leaf 키, 전체 핸드셰이크 성공을 종합한 인증 서명 판단은 **추론으로 표시**한다. xwafd 로그에 존재하지 않는 필드를 임의로 만들지 않는다. [S7]

단순 502 여부뿐 아니라 구체적인 검증 실패 사유와 Gateway가 업무 요청을 처리하지 않은 증거를 남긴다. 아래 음성시험은 분리된 PKI·시험 route에서 수행한다. **운영 중인 leaf·CA를 시험 목적으로 폐기하지 않는다.** 1~9번은 ON 사이트에 적용하고 10번은 OFF 회귀·상태 전환을 검사한다.

| No. | 실제 xWAF 엔진 시험 | 합격 조건 |
|---:|---|---|
| 1 | 승인된 사설 체인과 올바른 SAN의 ML-DSA 서버 | 새 handshake 성공, 요청 식별자가 일치하는 HAProxy TLS 로그 |
| 2 | 같은 알고리즘·SAN이지만 미신뢰 시험 CA의 서버 | CA 검증 실패로 원본 요청 차단 |
| 3 | 신뢰하는 시험 CA가 발급했지만 다른 DNS SAN의 서버 | 이름 불일치로 차단. 같은 공유 루트 아래 다른 사이트 Gateway 인증서도 포함 |
| 4 | 신뢰하는 시험 CA의 폐기된 leaf와 최신 CRL | 폐기 사유로 차단; CRL 누락으로 오판하지 않음 |
| 5 | 시험 issuing CA 자체 폐기 | root가 서명한 CRL을 사용해 체인 차단 |
| 6 | 만료·미래 발행·잘못된 서명·누락 CRL | 각 실패 사유 확인; 정상 CRL을 복구하면 다시 성공. CRL 번호 역행·같은 번호의 다른 내용도 거절 |
| 7 | leaf/중간 CA가 고전 서명을 필요로 하는 시험 체인 또는 고전 인증 서버 | ML-DSA 전용 정책에 의해 차단 |
| 8 | 고전 그룹만 또는 TLS 1.2만 제공하는 서버 | 협상 거부; 다른 느슨한 upstream으로 재시도하지 않음 |
| 9 | SAN 전용 검사 정책이 요구되는 경우 CN만 일치하는 leaf | 해당 엔진의 SAN 전용 검사 기능에 의해 차단. 이번 Go 구현에서는 SAN 검증이 필수이므로 실행 |
| 10 | **옵션 OFF 회귀 및 ON↔OFF 전환** | OFF가 기존처럼 검증 없이 동작. 전환 중 정상 요청의 연속성·원자 전환을 확인하고, ON에서 파일 누락·갱신 오류·재시작을 이유로 검증을 우회하지 않음 |

위 표의 검증 범위에는 잘못된 용도·기간의 인증서와 지정 cipher 이외의 협상 거절도 포함한다. ON의 파일 누락, ConfigMap 지연·삭제, 서로 다른 revision의 파일 혼합, 다른 사이트 연결 풀 재사용을 각각 확인한다. OFF의 검증 생략은 정책상 의도된 상태이며, **ON의 실패 뒤 OFF 경로로 재시도하는 것은 불합격**이다. ON↔OFF에서 기존 장기 연결을 처리한 방식과 종료 시점은 다음 절과 함께 기록한다.

### 8.4 CRL·루트 갱신, 연결 풀과 기존 연결

CRL은 공개 URL/CDP로 조회하지 않는다. Control Plane → edge-lite → Pod의 `crls.pem`으로만 전달한다. **xwafd는 30초 주기로 디렉터리의 최신 자료를 확인**하고 루트·CRL·검증 이름을 일관된 revision의 후보로 읽는다. ConfigMap 투영 중 서로 다른 세대의 파일을 섞지 않도록 동일 투영 세대를 읽거나 읽기 전후 revision을 대조한다. 후보 전체가 검증되기 전에는 활성 정책을 바꾸지 않는다.

ConfigMap API 쓰기 완료 시각과 Pod 파일 갱신 시각은 다르다. 따라서 30초 확인 주기를 “30초 내 전체 반영 보장”이라고 쓰지 않는다. 5분 목표는 **Control Plane 발행·엣지 배포·Pod 투영·xwafd 재검증·ACK까지** 측정한다. [S13]

루트·CRL·검증 이름·옵션이 바뀌면 새 정책의 Transport를 준비해 새 요청 경로를 원자적으로 교체하고, 이전 Transport에는 **`CloseIdleConnections()`**를 호출한다. 사용 중인 `tls.Config`를 직접 수정하지 않는다. 새 핸드셰이크는 새 루트·CRL을 적용하며 이전 OFF 연결 풀을 ON에서 재사용하지 않는다.

`CloseIdleConnections()`는 **유휴 연결만 닫고 사용 중 연결을 종료하지 않는다**. HTTP/2의 활성 연결, keepalive의 진행 중 요청, WebSocket·장기 TLS 연결은 별도 drain·종료 정책이 필요하다. 루트 제거·폐기 사건에는 새 연결 차단 시각, 재개 차단 시각, 기존 연결 종료 시각과 모든 Pod의 반영 시각을 각각 기록한다. 파일 교체나 유휴 연결 정리만으로 모든 장기 연결까지 즉시 차단됐다고 보고하지 않는다. [S16]

최초 합격 시험은 세션 캐시 없이 새 전체 핸드셰이크를 확인한다. 운영에서 재개를 허용한다면 신뢰 revision 변경 시 이전 세션 캐시를 재사용하지 않으며, 재개 연결도 현재 루트·기간·CRL로 재검증한다. `VerifyConnection`이 재개에도 호출된다는 사실만으로 과거의 `VerifiedChains`를 현재 신뢰 결과로 취급하지 않는다. [S10]

Gateway의 graceful reload 뒤에도 과거 HAProxy worker가 진행 중 연결을 유지할 수 있다. 기존 worker와 연결이 종료되는 시점까지 별도로 확인한다. `no-tls-tickets`만으로 TLS 1.3의 모든 재개가 비활성화됐다고 가정하지 않는다. [S8]

## 9. Agent 운영 반영과 복구

제품에서는 **Gateway Agent가 배포 전 검사·원자 교체·롤백을 실행**하고 결과를 Control Plane에 보고한다. xWAF 측은 edge-lite가 사이트 ConfigMap과 옵션 revision을 배포하고 xwafd가 검증·Transport 교체·ACK를 수행한다. 아래 `systemctl` 명령은 Agent 구현 기준과 승인된 수동 시험·사고 대응 예시이며, 제품 관리 흐름을 사람의 SSH 작업으로 바꾸는 지시가 아니다.

### 9.1 적용 전 준비할 파일과 상태

같은 Gateway를 서비스하는 노드가 여러 대이면 **노드마다 키·인증서·일련번호·지문을 별도로 관리**한다. Control Plane이 같은 논리 Gateway·사이트에 귀속시킨 HA 노드는 승인된 공통 SNI/SAN을 사용할 수 있지만, 노드별 발급 기록과 키는 분리하고 개인키를 복제하지 않는다. xWAF 검증기는 승인된 노드별 지문을 구분하여 기록하며 VIP 한 번의 성공으로 모든 노드를 통과 처리하지 않는다.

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

1. edge-lite가 새 ML-DSA 루트와 CRL, 검증 이름·ON 설정을 분리된 시험 사이트/route의 ConfigMap과 사이트 revision으로 배포한다.
2. Agent가 같은 바이너리의 Gateway 시험 listener/대기 노드에 새 인증서와 원래 백엔드 연결을 적용한다. 7장의 정적 `200` 응답만으로 업무 응답 검증을 대신하지 않는다.
3. 8장의 실제 xWAF 시험을 통과한 뒤, 해당 사이트 원본의 연결 대상/설정을 노드별로 전환한다.
4. 각 단계에서 실제 요청, 인증서 지문, TLS 메타데이터와 활성 프로세스 revision을 기록한다.
5. 모든 노드가 새 PKI와 strict 정책을 사용하는 것을 확인한 뒤 이전 listener/신뢰를 운영 정책에 따라 정리한다.

루트가 유지되는 leaf/Issuing 갱신에서 같은 listener를 사용하는 ON 사이트는 **승인된 신뢰·CRL 사전 배포 → Gateway별 인증서 교체 → 실제 xwafd 검증·전체 ACK → 이전 신뢰 정리** 순서로 수행한다. 중첩하는 구형·신형 인증서도 모두 ON의 ML-DSA-65·TLS·CRL 조건을 충족해야 한다. RSA나 검증 생략을 임시 허용하는 방식으로 ON을 유지하지 않는다.

루트 자체를 교체할 때는 별도 listener 또는 대기 경로에서 새 루트·체인·CRL을 먼저 검증하고, 사이트의 원본 접속 경로와 해당 경로의 전용 신뢰·Transport를 같은 revision으로 전환한다. 기존 체인을 쓰는 listener에 단일 루트 파일만 먼저 바꾸지 않는다.

최초 OFF→ON은 Gateway 준비·strict 사전 접속 시험과 새 Transport 준비를 마친 뒤 사이트 revision을 원자 전환한다. 준비 실패 시 ON 적용 완료로 표시하지 않는다. ON→OFF는 명시적인 사이트 설정 변경이며 검증 실패 처리의 일부가 아니다. 전환 중 새 요청이 잘못된 연결 풀로 가거나 옵션이 잠시 사라지는 일이 없어야 한다. 한 포트를 공유하는 다른 사이트는 대상 listener·연결 경로를 분리하여 영향을 피하고 8.3의 10번을 검증한다.

### 9.3 Gateway PEM과 후보 설정 준비

다음 예시는 systemd unit을 사용하는 Gateway에서 Agent가 수행하는 배포의 수동 기준이다. 컨테이너 배포이면 해당 이미지/설정 배포 도구로 같은 원자적 배포와 검증을 수행한다.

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

설정 검사·reload·업무 점검 중 하나라도 실패하면 Agent는 다음 배포 노드로 진행하지 않고 9.6절의 유효한 이전 release로 롤백하고 실패·복구 결과를 보고한다. 위 셸이 실패해도 백업과 새 release 파일은 남는다. 자동으로 `restart`로 바꾸어 서비스 중단을 유발하지 않는다.

xWAF 측은 **edge-lite 계약 검사 → ConfigMap 작성·교체 → xwafd의 일관된 후보 읽기·검증 → 새 Transport로 전환 → 이전 유휴 연결 정리 → Pod별 활성 revision·CRL ACK** 순서다. ConfigMap API 성공만으로 적용 완료를 표시하지 않는다. 옵션 OFF 전환은 xwafd 상태 반영과 마운트 정리를 확인한 뒤 ConfigMap을 삭제한다. 제품 관리 경로 밖에서 투영 파일을 직접 고치지 않는다.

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
    test -s "$VERIFY_DIR/xwaf-gw-root-ca.crt"
    test -s "$VERIFY_DIR/server.crt"
    op_log=$(mktemp -d "$VERIFY_DIR/operational-check.XXXXXXXX")
    conn=(-connect "$TARGET" -servername "$NAME" -verify_hostname "$NAME"
          -verifyCAfile "$VERIFY_DIR/xwaf-gw-root-ca.crt"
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

Agent의 자동 롤백 대상은 **유효하고 키 유출·폐기 이력이 없으며 ON의 같은 암호 정책을 충족하는 직전 구성**이다. 루트가 탈취되었거나 기존 서버 키가 유출된 사고에서는 해당 신뢰/키로 돌아가지 않는다.

1. 새 연결 유입을 같은 ON 검증을 통과하는 기존 정상 노드/경로로 돌린다. 그런 경로가 없으면 검증 실패를 반환한다.
2. xwafd가 이전 Gateway 인증서를 **현재 승인 루트와 최신 CRL·같은 strict 정책**으로 검증할 수 있는지 확인한다. 설정 롤백을 이유로 CRL 번호를 되돌리거나 제거된 루트를 무단 복원하지 않는다. 필요한 신뢰 변경도 승인된 새 revision으로 배포한다. 양단 복구 순서는 작업 기록에 고정한다.
3. Gateway의 이전 전체 설정을 복원한다. 버전별 새 PEM 방식을 사용했으므로 이전 설정이 참조하는 이전 PEM을 그대로 사용할 수 있다.
4. 설정 검사, reload, 실제 xWAF 요청, 이전 지문과 업무 응답을 확인한다.
5. 복구한 암호 수준과 미완료 사항을 기록한다.

일반 파일을 사용하는 Gateway에서 Agent가 수행할 설정 복구의 수동 참조 예시는 다음과 같다. 먼저 위 인증서·신뢰·CRL 조건을 확인한다.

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

**ON의 실패를 RSA/ECDSA·일반 그룹·`InsecureSkipVerify: true`로 자동 복구하지 않는다.** 사업 판단으로 옵션을 OFF로 변경하는 경우는 콘솔의 명시적 새 revision으로 수행하고 결과를 “옵션 OFF / 원본 구간 PQC 미적용”으로 표시한다. 서비스 복구와 PQC 적용 완료를 같은 상태로 보고하지 않는다. 새 release 파일은 연결·복구 검증 뒤 정책에 따라 정리한다.

## 10. 갱신·폐기·CRL 운영

### 10.1 운영 주기

| No. | 대상 | 기본 정책 | 실행 |
|---:|---|---|---|
| 1 | Gateway 서버 인증서 | 90일, 만료 30일 전 갱신 시작 | Agent가 해당 노드에서 새 키/CSR → Control Plane 발급 → 6–9장 검사·원자 교체·롤백 |
| 2 | 갱신 미완료 알림 | 만료 14일·7일 전 추가 알림 | 대상 노드·원인·재시도·기한 기록 |
| 3 | 발급 CA CRL | 유효기간 14일, 만료 3일 전 갱신 | Control Plane 스케줄로 무인 재서명 → edge-lite → ON 사이트 Pod·xwafd ACK |
| 4 | 루트 CA CRL | 유효기간 180일, 만료 30일 전 갱신 | 오프라인 루트 수동 재서명. Control Plane은 일정·알림·서명본 수령·배포·ACK 관리 |
| 5 | 인증서 폐기 | 폐기 직후 새 CRL 발행 | 예약 갱신일까지 기다리지 않음 |
| 6 | CA 교체 | 하위 유효기간을 보장할 수 있을 때 새 세대 준비 | 새 신뢰 사전 배포 → 노드별 전환 → 이전 신뢰 종료 |

CRL의 유효기간은 **클라이언트 반영 지연의 허용 시간과 다르다**. 신규 폐기는 새 CRL이 모든 xWAF 노드에 반영되어야 집행된다. 운영 목표는 **폐기 직후 CRL 발행·즉시 배포, 서명된 CRL 발행 후 모든 대상 xwafd의 적용 확인 5분 이내**다. 배포·상태 감시는 5분 이내 주기로 수행하고 xwafd 파일 확인은 30초 주기로 수행한다. 루트가 수동 서명해야 하는 발급 CA 폐기는 폐기 결정부터의 시간도 별도로 기록해 수동 지연을 숨기지 않는다. 실제 달성 시간·실패 알림·담당을 남긴다. 이것을 도구의 자동 기능이나 이미 달성한 SLA로 표시하지 않는다.

서버 인증서 자동 갱신은 Agent, 서버 인증서·발급 CA CRL의 무인 서명은 Control Plane, 신뢰·CRL 배포는 edge-lite, 적용·검증은 xwafd의 책임이다. `openssl ca` 명령은 같은 정책의 참조 기준이며 제품의 index·serial·crlnumber·잠금은 3.3절의 DB·트랜잭션으로 구현한다. **루트 CRL과 발급 CA CSR의 루트 서명은 계속 오프라인 수동**이다. 자동화는 실제 갱신·폐기·실패 재시도·복구 시험으로 확인하고, 연결되지 않은 부분은 담당·다음 기한과 미완료 상태로 인계한다.

### 10.2 CRL 배포 절차

1. Control Plane이 현재 신뢰하는 Root의 수동 서명 CRL을 등록받고 Issuing CRL을 자동 서명한다. CA 세대가 겹치는 전환기에는 필요한 모든 CRL을 포함한다.
2. 예상 issuer/AKI와 CA 공개키로 서명을 검증한다. `Signature Algorithm`이 ML-DSA-65인지 확인한다.
3. `thisUpdate`/`nextUpdate`와 시스템 시각을 검사한다. 같은 발급자 키/PKI 세대의 CRL 번호·발행 시각이 역행하거나 같은 번호의 내용이 달라지면 거절한다. 마지막 승인 번호·내용 지문을 재시작 뒤에도 복원한다.
4. 후보 `crls.pem`으로 정상 leaf와 폐기 fixture를 검증한다. CRL이 누락·만료되거나 잘못 서명되면 검증을 끄지 않는다.
5. Control Plane → edge-lite 계약으로 전달하고 ON 사이트의 `origin-trust` ConfigMap을 갱신한다. xwafd가 같은 투영 세대의 전체 묶음을 검사한 뒤 새 정책·Transport를 적용하고 이전 유휴 연결을 닫는다.
6. 각 Pod의 적용 CRL 번호·시각·결과를 콘솔에서 확인한다. 배포 실패 시 기존 유효 CRL의 만료를 감시하며 즉시 알리고 재시도한다. 새 revision 미반영은 성공 ACK로 보고하지 않는다. 5분 목표 미달을 알리고, 만료 후 검증 우회를 허용하지 않는다.
7. 테스트용 폐기 인증서가 실제 xWAF 경로에서 거절되는지 확인한다. 기존 연결과 세션 재개는 8.4절의 별도 무효화 절차로 검증한다.

운영 보고에는 **폐기 등록 시각 / CRL 발행 시각 / 노드별 반영 시각 / 새 연결 거절 시각 / 기존 연결 종료 시각**을 구분하여 남긴다. 새 연결이 거절되어도 이미 열린 WebSocket이나 keepalive 연결이 자동 종료됐다고 쓰지 않는다.

### 10.3 키 유출·CA 손상

서버 키 유출이면 해당 노드를 보호된 교체 경로로 전환하고 새 키·인증서를 발급한다. 기존 인증서는 발급 CA에서 폐기하고 10.3.1절 및 10.2절을 수행한다. 실제 폐기 인증서로 연결이 거절되는지 확인한다.

발급 CA가 손상되면 루트에서 해당 발급 CA를 폐기하고 새 발급 체계를 준비한다. 루트가 손상되면 **그 루트의 신뢰 제거와 독립된 새 루트 배포**가 필요하다. 루트의 CRL만으로 신뢰 앵커 손상을 해결했다고 보고하지 않는다.

#### 10.3.1 인증서 폐기 — 인증서를 발급한 CA

**최초 구축·정상 갱신 중에는 이 폐기 절차를 실행하지 않는다.** 폐기가 필요한 운영 사건 또는 운영과 분리된 시험 PKI에서만 수행한다.

제품의 서버 인증서 폐기는 인증된 Control Plane 작업으로 등록하고 발급 CA CRL 재서명·배포 이벤트를 즉시 실행합니다. 아래 CLI는 **수동 참조 CA용**이며 제품의 사고 대응도 Control Plane의 인증된 관리 API와 DB 상태 관리 절차로 수행합니다. 제품 발급 CA 키를 참조 시험 디렉터리로 내보내거나 파일 DB에서 별도로 폐기하지 않습니다. 서버 인증서는 **발급 CA**에서 해당 발급 기록의 `server.crt`를 지정해 폐기합니다. 아래 `REVOKE_CERT`를 실제 파일로 바꾼 뒤 실행합니다. `keyCompromise`는 키 유출 때의 예시이며, 실제 폐기 사유에 맞추어 선택합니다.

~~~bash
REVOKE_CERT=/replace/with/issued/server.crt
(
    set -euo pipefail
    test -f "$REVOKE_CERT"
    "$SSL" x509 -in "$REVOKE_CERT" -noout -subject -issuer -serial
    ca -revoke "$REVOKE_CERT" -crl_reason keyCompromise
)
~~~

바로 이어서 **발급 CA 설정으로 §6.1을 다시 실행하고 CRL을 Control Plane 경로로 직접 배포**합니다. xWAF가 새 CRL을 로딩한 뒤 해당 인증서를 실제 연결에서 거부하는지 확인합니다. `ca -revoke`만 실행하면 CA 데이터베이스만 갱신되며 기존 CRL은 바뀌지 않습니다.

발급 CA 인증서를 폐기할 때는 **오프라인 루트 CA**의 `ca` 함수로 루트가 발급한 `issuing-ca.crt`를 지정하고, 루트 CRL을 다시 수동 생성하여 Control Plane에 등록·배포합니다. 루트 CA 자체 신뢰를 종료할 때는 옵션 ON 사이트의 전용 신뢰 정책에서 해당 루트를 제거하는 별도 전환 절차가 필요합니다.

### 10.4 CA 백업

루트 및 수동 참조 CA에서는 해당 CA의 동일 잠금을 잡고 설정, 공개 인증서, `index.txt`와 부속 상태, `serial`, `crlnumber`, `newcerts`, 암호화된 CA 개인키를 일관된 시점으로 백업한다. 암호와 키 백업은 조직의 보호 정책에 따라 분리한다. 복구 시험은 별도 보호 환경에서 수행하며, 복구 시험으로 생성한 인증서/CRL을 운영 발행본과 혼동하지 않는다.

제품 발급 CA는 DB의 인증서·폐기·CRL 상태, 일련번호 예약·발행 기록, 봉투 암호화 개인키, 감싼 DEK, KEK 버전 참조와 정책을 일관된 시점으로 백업한다. 키 자료는 Control Plane의 보호 영역에만 두고 Gateway·엣지로 내보내지 않는다. 복구 뒤 serial·CRL 번호가 과거로 돌아가지 않도록 발행 이력을 대조하고, KEK 복호화와 무인 재서명을 격리 환경에서 확인한다. 루트 키 백업은 별도 오프라인 보호를 유지한다.

## 11. G2·G4 합격 기준과 단계별 완료 보고

### 11.1 필수 합격 기준

기존 16개 기준은 의미를 유지한다. 사설 PKI·PQC 강제 조건은 옵션 ON에 적용하고 17번에서 OFF 회귀·전환을 별도로 검증한다.

| No. | 영역 | 합격 조건 |
|---:|---|---|
| 1 | 범위 | xwafd(Go) 원본 TLS Client와 실제 HAProxy TLS Server, ON 사이트가 특정됨 |
| 2 | PKI 분리 | 기존 RSA와 분리된 ML-DSA 세대, Gateway별 로컬 키 |
| 3 | 전체 인증서 체인 | Root/Issuing/leaf 공개키와 서명 모두 ML-DSA-65 |
| 4 | CSR·인증서 프로필 | CSR 서명 검증, ML-DSA-65, 승인 DNS SAN, serverAuth, CA:FALSE, 키 일치 |
| 5 | 기간 | leaf 90일, 부모보다 늦게 만료하지 않음, 시각 정상 |
| 6 | CRL | 양쪽 CA의 ML-DSA 서명·issuer·기간 확인 및 실제 엔진의 폐기 거절 |
| 7 | HAProxy | 실제 바이너리에서 PEM 로드·전체 설정 검사·리스너 기동 성공 |
| 8 | 실제 TLS | 새 전체 handshake에서 TLS 1.3 / mldsa65 / X25519MLKEM768 / 지정 cipher |
| 9 | xWAF 검증 | 미신뢰 CA, 잘못된 이름, 만료·잘못된 용도·폐기된 인증서 거절 |
| 10 | 다운그레이드 | 고전 서명만·고전 그룹만·TLS 1.2 및 허용되지 않은 체인 거절 |
| 11 | 신뢰 범위 | ON 사이트 전용 공유 PQ 루트와 정확한 Gateway·사이트 이름, 두 CRL 검증 활성. 다른 사이트 인증서·느슨한 upstream으로 우회하지 않음 |
| 12 | 연결·세션 | 신규 handshake 증거, 폐기/루트 제거 시 기존 풀·재개·old worker 처리 검증 |
| 13 | 전체 노드 | xWAF 노드 × Gateway 노드 및 실제 VIP/LB 경로의 필요한 조합 확인 |
| 14 | 업무 동작 | 현재 Host/health URL의 기대 응답 확인, TLS 오류와 구분 |
| 15 | 배포·복구 | 실제 활성 revision, 복구 가능한 이전 구성과 보안 수준 기록 |
| 16 | 운영 인계 | 갱신/CRL 일정·담당·자동화 구현 여부, Control Plane의 KEK·키 보호·DB 상태·복구, Agent·엣지 ACK와 미완료 항목 명시 |
| 17 | **옵션 OFF 회귀** | 8.3의 10번 통과. OFF 기존 동작 유지, ON↔OFF 전환의 정상 요청 연속성과 검증 우회 없음, ON 자료 누락·Pod 재시작도 검증 해제로 이어지지 않음 |

이번 xwafd 구현은 SAN 전용 검증을 사용하므로 CN-only 거절을 실행한다. G2는 3–6장의 CA 권한·봉투 암호화·DB 일관성·발급/갱신/폐기·CRL을, G4는 8.3의 1~10번과 실제 연결 증빙을 함께 확인한다. 해당 단계의 필수 확인을 건너뛰고 합격 처리하지 않는다.

일부 필수 노드·기능·운영 절차를 확인하지 못했다면 결과는 **부분 완료**다. 인증서 파일 발급 완료, OpenSSL 단독 시험 완료, 실제 xWAF 적용 완료를 별도 상태로 기록한다.

### 11.2 완료 보고 템플릿

~~~text
작업 결과: [원본 구간 PQC 적용 완료 / 부분 완료 / 미지원으로 보류 / 서비스 복구·PQC 미완료]
실행 일시·담당:
단계: [G0 / G1 / G2 / G3 / G4 / G5 / G6]
적용 범위: 옵션 ON 사이트의 xwafd TLS Client ↔ Managed Origin Gateway TLS Server
사이트 옵션과 revision: [요청 상태 / 실제 적용 상태 / Pod별 ACK]
인증 모드: [server-only / mutual(별도 범위)]
대상 테넌트/사이트/원본 ID:
검증한 xWAF 노드 / Gateway 노드 / VIP:

[실행 환경]
xwafd 컨테이너 digest / 빌드 Go 버전 / TLS·X.509 구현:
Gateway Agent revision / cloud-init·등록·heartbeat 결과:
Gateway HAProxy·빌드/실행 TLS 라이브러리·provider:
적용 설정 revision와 활성 worker/노드:

[인증서와 신뢰]
Root / Issuing / Gateway SPKI 및 인증서 서명 알고리즘:
노드별 serial / DNS SAN / notBefore / notAfter / SHA-256 지문:
Control Plane 지정 검증 이름 / Gateway·사이트 귀속:
공개 루트 SHA-256 / ConfigMap namespace·이름 / 적용 revision:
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
OFF 회귀 / ON↔OFF 전환 / ON 파일 누락·부분갱신·재시작:
다른 사이트 Gateway 인증서와 연결 풀 격리:

[운영 인계]
서버 갱신 시작일 / 갱신 자동화 구현 여부 / 담당:
발급 CA 키 봉투 암호화 / OCI KEK 참조·버전 / 무인 서명·DB 복구:
루트 수동 서명 담당 / Root·Issuing CRL 다음 갱신일:
폐기 결정 / CRL 발행 / 엣지 배포 / Pod·xwafd 적용 / 5분 목표 결과:
CRL 배포 방식·주기 / 미반영 알림:
복구 실행 여부와 복구된 인증/키 교환 수준:
미실행·미지원 항목 및 남은 조치:
비밀을 제외한 증빙 파일 위치:
~~~

보고서에는 공개 인증서 메타데이터와 필요한 검증 로그를 담는다. CA 키, 서버 키, 개인키가 포함된 `site.pem`, 암호, API 토큰, TLS traffic secret은 포함하지 않는다.

## 12. 검증 기록과 참고 자료

### 12.1 시험 사실의 출처와 이번 개정 범위

**아래 기록은 과거 문서 시험, 인프라가 제공한 현장 기록, 이번 문서 편집을 구분한다. 이번 개정에서 Gateway·xwafd·OCI에 접속해 발급·배포·핸드셰이크를 수행한 것은 아니다.**

#### 12.1.1 v2.0에 기록된 작성 환경 시험 — OpenSSL 3.5.10

첨부 v2.0은 당시 작성 환경의 OpenSSL 3.5.10에서 다음을 확인했다고 기록한다. 이는 이전 기록을 보존한 것이며 v2.1 개정 중 재수행한 결과가 아니다.

- 암호화 ML-DSA-65 Root·Issuing 키와 서버 키·CSR·인증서 발급.
- CA별 잠금, 중복 초기화 중단, 승인한 SAN·CA 권한만 부여하는 프로필.
- 변조 CSR의 자체 서명 거절, EC/ECDSA CSR의 알고리즘 검사 거절.
- ML-DSA CRL 생성·서명 검증, 당시 DER/PEM 변환 시험, 키 일치와 PEM 결합. v2.1 제품 배포는 PEM만 사용한다.
- 폐기 후 최신 CRL에서 `certificate revoked` 거절.
- 9.5절 probe 핵심 흐름의 OpenSSL loopback 시험, 두 신규 연결, 공개 인증서 PEM 추출·지문 일치. HTTP 본문과 세션 비밀을 공개 증빙에서 분리.
- 별도 `s_server/s_client` 격리 시험의 기록:

~~~text
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Signature type: mldsa65
Verification: OK
Verified peername: origin.test.invalid
Negotiated TLS1.3 group: X25519MLKEM768
HTTP/1.0 200 ok
~~~

v2.0은 같은 환경에서 고전 서명만·X25519만 제안한 연결이 거절됐다고 기록한다. CRL 시험은 별도 `openssl verify` 결과이며 실제 xwafd의 CRL 집행을 증명하지 않는다. 당시 HAProxy 바이너리와 실제 xWAF·고객 운영 서버 시험은 수행하지 않았다고 명시되어 있다.

#### 12.1.2 제공된 인프라 기록 — IL-143~148, 2026-12-14

| No. | 기록 | 제공된 확인 사실과 남은 범위 |
|---:|---|---|
| 1 | IL-144 `gwimage` | Rocky 공식 `Rocky-10-OCP-Base-10.3-20261112.0.x86_64.qcow2`, 약 715MB, SHA-256 일치. OCI 사용자 이미지 AVAILABLE |
| 2 | IL-145~147 `gwboot` | E5.Flex 1 OCPU/8GB 사설 VM 부팅·cloud-init 확인. 시험 후 VM 정리 |
| 3 | IL-147 OS | Rocky 10.3, 커널 `6.12.0-264.16.1.el10_3`, OpenSSL **3.5.9** |
| 4 | IL-147 PQC 목록 | ML-KEM KEM 알고리즘 7개 확인. **HAProxy의 ML-DSA PEM 로드·TLS 서명 성공을 뜻하지 않음** |
| 5 | IL-147 cloud-init | **24.4-7(rocky), 데이터 소스 `oracle`**. OCI `user_data`의 bootcmd·runcmd 실행 확인 |
| 6 | IL-147 관리 경로 | Oracle Cloud Agent 없음, Run Command 불가. 직렬 출력은 `/dev/kmsg` 또는 `/dev/ttyS0` |
| 7 | IL-148 | P1~P10 확정. OS HAProxy와 실제 xwafd 전체 연결 시험은 후속 G1·G4 항목 |

위 사실은 이 요청에 제공된 인프라 준비 계획에 근거한다. 원장 파일·OCI 리소스·원본 해시 증빙을 이번 문서 편집에서 독립적으로 재조회하지 않았다.

#### 12.1.3 v2.1에서 확인·정리한 범위

이번 개정에서는 P1~P10의 절별 반영, 파일명·주체·옵션 정책의 일관성, 기존 시험·주기 보존을 검토했다. Bash 블록 25개의 구문 검사(`bash -n`), Markdown 코드 블록·표 구조, 8.3의 10개 시험과 11.1의 17개 합격 기준을 확인했다. 7장의 Bash 시험 3개는 루트 배포명·NAME 자리표시자 변경 외에 원문을 유지했다. Go 1.27의 ML-DSA 도입과 Go TLS API, ConfigMap 갱신 관련 공식 문서는 참고 자료에 반영했다. **현재 xwafd 이미지의 업그레이드, OS HAProxy의 ML-DSA 상호운용, KEK 생성, 자동 발급·배포 완료는 미확인**이며 실제 결과는 11장의 기준으로 판정한다.

### 12.2 공식 참고 자료

| No. | 자료 | 사용 목적 |
|---:|---|---|
| S1 | [NIST FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) | ML-DSA 전자서명 표준 |
| S2 | [RFC 9881](https://www.rfc-editor.org/rfc/rfc9881.html) | ML-DSA X.509 인증서·CRL 형식 |
| S3 | [OpenSSL 3.5 ML-DSA](https://docs.openssl.org/3.5/man7/EVP_SIGNATURE-ML-DSA/) | 서명 지원과 digest 처리 |
| S4 | [OpenSSL 3.5 TLS scheme 소스](https://github.com/openssl/openssl/blob/openssl-3.5.0/providers/common/capabilities.c) | `mldsa65`와 ML-DSA-65 매핑 |
| S5 | [RFC 9525](https://www.rfc-editor.org/rfc/rfc9525.html) | 서비스 이름과 DNS/IP SAN 검증 |
| S6 | [OpenSSL ca](https://docs.openssl.org/3.5/man1/openssl-ca/) | 발급 DB·잠금·CSR·CRL |
| S7 | [HAProxy 3.4 Configuration](https://docs.haproxy.org/3.4/configuration.html) | v2.0 참조 bind·로그 문법. 실제 OS HAProxy 버전의 지원은 G1에서 확인 |
| S8 | [HAProxy 3.4 Management](https://docs.haproxy.org/3.4/management.html) | reload·프로세스·기존 연결 관리 |
| S9 | [Go 1.27 Release Notes: crypto/mldsa](https://go.dev/doc/go1.27#crypto_mldsa) | `crypto/mldsa`·X.509·TLS ML-DSA 지원 도입 |
| S10 | [Go crypto/tls](https://pkg.go.dev/crypto/tls) | TLS 설정, VerifyConnection, ConnectionState, 세션 재개 |
| S11 | [OpenSSL verify](https://docs.openssl.org/3.5/man1/openssl-verify/) | 체인·용도·이름·CRL 검증 |
| S12 | [OpenSSL s_client](https://docs.openssl.org/3.5/man1/openssl-s_client/) | TLS 진단과 인증 서명 확인 |
| S13 | [Kubernetes ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/) | 디렉터리 투영·갱신 지연·subPath 제약 |
| S14 | [Go crypto/mldsa](https://pkg.go.dev/crypto/mldsa#PublicKey.Parameters) | ML-DSA 공개키 파라미터 세트 구분 |
| S15 | [Go crypto/x509](https://pkg.go.dev/crypto/x509#Certificate.Verify) | 인증서·CRL 처리와 별도 폐기 검사 필요성 |
| S16 | [Go net/http Transport](https://pkg.go.dev/net/http#Transport.CloseIdleConnections) | 유휴 연결 정리와 사용 중 연결의 경계 |
| S17 | [OCI Vault and Key Management](https://docs.oracle.com/en-us/iaas/Content/KeyManagement/Concepts/keyoverview.htm) | AES 키·KEK/DEK 봉투 암호화 개념 |

Go·Kubernetes·OCI 자료는 v2.1의 제품 구현 설명에 사용한다. 외부 기능 문서는 내부 배포 증빙을 대신하지 않는다. HAProxy 참조 버전과 실제 OS 패키지 버전이 다르면 문법·기능을 해당 실행 바이너리에서 확인한다.

### 12.3 mTLS 확장 시 추가할 항목

기본 server-only TLS의 완료에 mTLS는 필수가 아니다. HAProxy도 xWAF 기기를 인증해야 한다는 요구가 추가되면 별도 xWAF Client 키/CSR, `clientAuth` 인증서, 클라이언트 CRL, Gateway의 클라이언트 검증 정책을 구성한다. 양쪽 ML-DSA CertificateVerify와 신뢰 범위·폐기·재개 동작을 확인하며 기본 서버 인증 절차와 혼합하지 않는다.

### 12.4 내부 결정 자료의 우선순위

| No. | 자료 | 이 개정에서 사용한 범위 |
|---:|---|---|
| 1 | 첨부 `haproxy-private-pki-pqc.md` v2.0 | CA 명령, 7장 시험, 8.3 시험표, 10장 주기, 11장 합격 기준의 원문 |
| 2 | 「Origin Gateway 사설 PKI · PQC — 결정과 매뉴얼 고칠 곳」 | 이 요청에 제공된 P1~P10, 절별 변경, 엣지 계약과 xwafd 카드. 충돌 시 앞선 결정 |
| 3 | 「Origin Gateway — 인프라 준비 계획」 | 이 요청에 제공된 이미지·부팅 기록, G0~G6 지원·제약·잔여 작업 |
| 4 | `handover/xwaf-origin-gateway-kickoff-instruction.md` | 관련 선행 지시서의 경로만 제공됨. 본문을 별도로 읽었다고 간주하지 않음 |

기존 “10년 사설 인증서” 랜딩 문구보다 이번 결정의 **서버 90일 / 발급 CA 2년 / 루트 5년**을 운영 기준으로 사용한다. 랜딩 문구 수정은 13.5절에 남긴다.

## 13. Origin Gateway 인프라 연계와 남은 작업

이 장은 제공된 2026-12-14 인프라 준비 계획을 구현 세션이 함께 읽도록 통합한 내용이다. **계획서와 Rocky 이미지 준비가 먼저이며, 시험 VM은 Gateway 세션이 G1에서 요청할 때 생성한다.** 현재 계속 실행 중인 VM이 있다고 해석하지 않는다. PKI 관련 내용은 P1~P10을 우선한다.

### 13.1 단계별 인프라 지원

| No. | 단계 | Gateway·기능 세션 작업 | 인프라 지원·조건 |
|---:|---|---|---|
| 1 | G0 | 저장소·Control Plane 위치·Agent 인증 결정 | 신규 VM 없음. PKI는 P1·P6·P7·P8을 사용 |
| 2 | G1 | Agent 뼈대·등록·heartbeat | 기준 Rocky 이미지의 사설 시험 VM 1대. cloud-init으로 Agent 설치·시작, 콘솔로 outbound 443 |
| 3 | G2 | 사설 인증서 발급·갱신 | `compartment xwaf` 안 OCI Vault AES KEK·접근 정책. 공개 CRL 서버 없음 |
| 4 | G3 | HAProxy 원본 설정 검사·배포·롤백 | 같은 시험 VM에서 Agent 원자 교체·복구 확인 |
| 5 | G4 | ON 사이트 xwafd의 사설 PKI 검증 | 같은 VCN의 엣지 Pod → Gateway 사설 IP:443 허용 경로 |
| 6 | G5 | QCOW2 빌드·서명·OCI 가져오기·기동 | 기존 `-Step gwimage`, `-Step gwboot` 경로로 세션 빌드 이미지 시험 |
| 7 | G6 | xtrace.io 원본 앞 시범 운영 | Gateway를 `xwaf-web(146.56.141.136)` 앞에 배치. 원본 전환·방화벽은 **Eliot 확인 후** |

### 13.2 준비된 기준 이미지

| No. | 항목 | 인프라가 제공한 상태 |
|---:|---|---|
| 1 | 원본 이미지 | `Rocky-10-OCP-Base-10.3-20261112.0.x86_64.qcow2`, 약 715MB, SHA-256 일치 |
| 2 | OCI 사용자 이미지 | `xwaf-gw-rocky-10.3-20261112.0`, `xwaf-test`, PARAVIRTUALIZED, BIOS, 가져오기 약 5분. 호환 shape 65개 및 E5.Flex 기록 |
| 3 | 이미지 ID | 인프라 PC의 `ops/out/izt/gw-image.txt`에서 확인. 이 문서에 OCID를 추정해 적지 않음 |
| 4 | 부팅 확인 | E5.Flex 1 OCPU/8GB, 공인 IP 없는 `xwaf-test-t-private`, RUNNING 약 30~47초, 커널 `6.12.0-264.16.1.el10_3` |
| 5 | cloud-init | 24.4-7(rocky), `oracle` 데이터 소스. bootcmd 약 14초, runcmd 약 16초 실행 기록 |
| 6 | OpenSSL | 3.5.9, ML-KEM KEM 7개 목록 확인. 이 결과만으로 별도 OpenSSL 빌드 필요 없음 |
| 7 | 미확인 | OS HAProxy 패키지 버전·ML-DSA PEM 로드·TLS `mldsa65`. G1 첫 시험에서 확인 |
| 8 | 관리 Agent | Oracle Cloud Agent 없음. Oracle Run Command 사용 불가 |

기존 가져오기 경로는 노드가 Rocky 공식 `dl.rockylinux.org/pub/rocky/10/images/x86_64/`에서 이미지를 받아 SHA-256을 확인한 뒤 전달 버킷으로 넘기고, 인프라 Loop가 사용자 이미지로 가져온 후 버킷 사본을 지우는 방식이다. G5에서 만든 고객 공통 이미지도 같은 경로를 사용한다. 현재 날짜 이후의 “최신” 여부를 고정 사실로 간주하지 않고 실제 G5 빌드에서 출처·버전·해시를 다시 기록한다.

### 13.3 시험 VM과 사설 접속 경로

- 위치: IZ-T VCN의 사설 서브넷, 엣지 노드와 같은 VCN. **공인 IP와 관리용 inbound 포트 없음**.
- 사양: E5.Flex 1 OCPU·8GB, 부팅 볼륨 50GB, `stage=gateway`, 이름 `xwaf-gw-test-1`.
- outbound: NAT를 통한 80·443, Agent의 `console.xwaf.io` 관리 연결은 443.
- G4: 엣지 xwafd Pod → Gateway 사설 IP:443. G1에서 보안 목록의 VCN 내부 443을 확인하고 필요한 경우 계획된 내부 규칙 한 줄을 추가한다. 인터넷 입구를 여는 작업이 아니다.
- edge-lite의 원본 접속 테스트·노출 점검은 현재 사설 주소를 `forbidden_address`로 거절한다. **G4에서 시험 사이트·Gateway 주소·포트에 한정한 예외를 콘솔·엣지 세션과 결정**한다. 일반 사이트의 사설 주소 차단을 해제하는 지시가 아니다.

### 13.4 cloud-init으로 Agent 기동·보고

시험 VM은 PC에서 SSH 22 접근이 차단되어 있고 Oracle Cloud Agent도 없다. VM 생성 시 `user_data`의 cloud-config로 Agent 바이너리를 받고 systemd로 시작한다. 결과는 Agent heartbeat·상태 보고와 직렬 콘솔로 확인한다. 디버그 기록은 **`/dev/kmsg` 또는 `/dev/ttyS0`**에 쓰며 `/dev/console`의 출력이 직렬 기록에 남는다고 가정하지 않는다.

바이너리 수령 위치(콘솔·OCIR·전달 버킷 PAR 중 선택)와 최초 등록 방법은 G1에서 확정한다. **등록 토큰을 user_data·공통 이미지·로그에 넣지 않는다.** Eliot이 콘솔에서 받은 등록 정보를 Agent와 연결하는 구체적인 인증 흐름은 미완료 항목이며 임의의 토큰 삽입 스크립트로 대체하지 않는다. 서명·해시 확인과 다운로드 결과도 Agent 초기 보고에 남긴다.

Agent 바이너리를 바꾸는 시험은 VM 재생성을 기본으로 한다. 고객 QCOW2 역시 같은 cloud-init 초기화 흐름을 사용하므로 이미지에는 고객별 키·토큰·설정을 포함하지 않는다. 설치 후 인증서 갱신과 HAProxy 설정 배포는 각 노드의 Agent가 수행한다.

### 13.5 남은 확인과 정리 기준

| No. | 항목 | 담당·완료 조건 |
|---:|---|---|
| 1 | xwafd Go 1.27 이상 | 기능 세션. 현재 빌드 조사, 필요한 업그레이드·의존성 확인, 동일 이미지의 ML-DSA 핸드셰이크와 8.3 전체 시험 |
| 2 | Go의 서버 서명 제한·증빙 | 기능 세션. 8.2의 공개 API 한계와 서버 strict 설정을 반영하고 실제 시험으로 보증 |
| 3 | OS HAProxy | Gateway·인프라 G1. `dnf info haproxy`, PEM 로드·설정·실제 TLS 확인. 실패 시에만 `/opt` 분리 빌드 |
| 4 | OCI Vault AES KEK | 인프라 G2. `compartment xwaf`, 서비스 권한·암복호화·KEK 버전·백업 복구 확인 |
| 5 | Agent 최초 등록·바이너리 수령 | Gateway·인프라 G1. user_data의 등록 토큰 없이 인증·배포 경로 확정 |
| 6 | edge-site 계약 | 콘솔·엣지·기능. enabled/revision 전달, ConfigMap 적용·삭제, 동일 검증의 접속 테스트, 상태 ACK |
| 7 | 사설 IP 시험 예외 | 콘솔·엣지 G4. 시험 대상에 한정한 예외와 종료 후 정리 |
| 8 | 랜딩의 “10년 사설 인증서” | Eliot. 서버 90일 자동 갱신, 발급 CA 2년, 루트 5년과 일치하도록 화면 문구 수정 |
| 9 | G6 원본 전환·방화벽 | Eliot 확인 후 수행. 공개 인터넷 입구·DNS 추가도 같은 확인 범위 |

VM·이미지 작업은 `compartment xwaf-test`, KEK용 Vault는 `xwaf` 안에서 수행한다. 사용하지 않는 시험 VM은 부팅 볼륨과 함께 정리하고 이미지는 최신 두 개만 유지한다. 이미지·VM에 고객별 키·토큰·설정을 미리 포함하지 않는다.

제공된 상태는 **이미지 준비 완료(IL-144), 세 차례 부팅·cloud-init·OpenSSL 확인 및 시험 VM 정리(IL-145~147), P1~P10 결정 완료(IL-148)**다. Gateway 세션 시작 이후의 G0~G6 구현·배포·시험 결과는 이 문서와 별도 실행 기록으로 이어간다.
