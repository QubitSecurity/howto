# xWAF Gateway PQC 매뉴얼 검증 기록

- 기준: v2.0 / 2026-12-13 KST
- 결과: 문서·격리 OpenSSL 시험 완료. 실제 xWAF/Gateway 운영 반영은 이 문서 작성 작업의 결과가 아님.
- 도구: OpenSSL 3.5.10 (Library 3.5.10).
- Bash 코드 블록: **27개 문법 검사 통과**.
- 최종 원본: `haproxy-private-pki-pqc.md`.

## 실제 확인한 항목

| No. | 시험 | 결과 |
|---:|---|---|
| 1 | 암호화된 ML-DSA-65 Root·Issuing 키 및 인증서 | 성공 |
| 2 | ML-DSA-65 서버 키·CSR·서버 인증서 | 성공 |
| 3 | CA별 잠금 및 중복 초기화 | 잠금 경유, 기존 DB 유지 |
| 4 | 승인 SAN·CA:FALSE 발급 | CSR이 다른 SAN/CA 권한을 요청해도 CA 프로필 유지 |
| 5 | 변조 CSR | 자체 서명 검증 실패로 거절 |
| 6 | EC/ECDSA CSR | ML-DSA-65 알고리즘 검사에서 거절 |
| 7 | Root/Issuing ML-DSA CRL | 생성·서명·체인 검증 성공 |
| 8 | CRL·루트 인증서 인코딩 | PEM/DER 변환 성공 |
| 9 | Gateway PEM | leaf→issuer→Gateway key, 키 일치 확인 |
| 10 | 폐기 후 새 CRL | error 23 certificate revoked |
| 11 | OpenSSL TLS 1.3 연결 | mldsa65 + X25519MLKEM768 + AES256GCM 성공 |
| 12 | 고전 서명만·X25519만 제안 | 연결 거절 |
| 13 | 운영 probe의 셸 흐름 | 두 신규 연결·공개 체인 추출·leaf 지문 일치 |

## 격리 TLS 실측

~~~text
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Signature type: mldsa65
Verification: OK
Verified peername: origin.test.invalid
Negotiated TLS1.3 group: X25519MLKEM768
HTTP/1.0 200 ok
~~~

최초 격리 TLS 시험과 CRL 검증은 구분하여 수행했다.
CRL 시험 성공은 실제 xWAF 데이터플레인의 폐기 집행 성공을 뜻하지 않는다.
9.5절 probe 검증에는 기존 테스트 키를 재사용하고 최소 health 응답을 반환하는 OpenSSL loopback 서버를 사용했다.
최종 명령은 HTTP 응답 본문을 버리고, 전체 TLS 세션 덤프 대신 공개 인증서 PEM만 저장한다.

## 실제 대상에서 수행해야 할 항목

| No. | 미실행 영역 | 매뉴얼 위치 |
|---:|---|---|
| 1 | 고객 HAProxy 바이너리의 ML-DSA PEM 로딩·리스너·reload | 7장, 9장 |
| 2 | 실제 xWAF TLS 엔진·provider와 사이트별 설정 | 2장, 8장 |
| 3 | 실제 xWAF의 이름·CA·기간·용도·폐기 거절 | 8장 |
| 4 | CRL 배포와 활성 worker·기존 연결·재개 세션 처리 | 8.4절, 10장 |
| 5 | 모든 운영 노드·VIP/LB의 업무 연결 | 9장, 11장 |
| 6 | 실제 갱신 자동화·운영 인계 | 10장 |

이번 작성 환경에는 HAProxy 실행 바이너리가 없었다. HAProxy/NGINX 설정은 공식 문서와 소스에 대조했으며,
실제 운영 성공은 대상 환경의 실행 결과로만 판정하도록 작성했다.

## 배포물

이 묶음에는 실행 매뉴얼, Desktop 시작 지시문, 본 검증 기록과 해시 목록만 포함한다.
테스트 개인키·CA DB·CA 암호·일회용 입력 래퍼·TLS 세션 비밀은 포함하지 않는다.

