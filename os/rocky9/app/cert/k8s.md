# Kubernetes Java 서비스에 사설 루트 CA 추가

폐쇄망 Kubernetes에서 **Java 서비스가 내부 HTTPS API를 호출할 때 사설 루트 CA를 신뢰하도록 설정**하는 절차입니다. 예시는 `system` Deployment에서 `repo.example.com`의 버전 API를 호출하는 상황입니다. 사이트 인증서 발급과 HAProxy 서버 PEM 구성은 [사설 TLS 발급 및 HAProxy 매뉴얼](tls-howto.md)을 참고하세요.

준비물은 **공개 `rootCA.crt` 한 파일**, 별도 채널로 확인한 **루트 CA SHA-256 지문**, 대상 클러스터의 `kubectl` 접속 권한입니다. 일반 흐름은 **호출 Pod와 인증서 확인 → 기존 Java 저장소에 CA 추가 → Deployment에 마운트 → 실제 기능 검증**입니다.

## 1. 호출 Pod와 HTTPS 경로 확인

아래 값은 예시입니다. 실제 네임스페이스, Deployment, HTTPS 호스트·IP·요청 경로로 바꾸고, 같은 Bash 터미널에서 이후 명령을 실행하세요. `CA_FILE`은 관리 호스트에 놓은 공개 루트 인증서 경로입니다.

```bash
NS=app
DEPLOY=system
REPO_HOST=repo.example.com
REPO_IP=192.0.2.20
REPO_PATH=/v6/module/waf/version
CA_FILE="$HOME/rootCA.crt"

kapp() { kubectl -n "$NS" "$@"; }

kubectl config current-context
kapp get deployment "$DEPLOY"
kapp get pods -o wide
```

`current-context is not set`과 `localhost:8080`이 나오면 먼저 기존 클러스터 kubeconfig를 사용하세요. kubeadm 클러스터에서 관리 권한이 있는 경우 `kubectl --kubeconfig=/etc/kubernetes/admin.conf`처럼 기존 파일을 직접 지정할 수 있습니다. `kapp` 함수에도 동일한 호출 방식을 반영하세요. [Kubernetes kubeconfig 문서](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/)

오류를 재현하기 직전에 `CHECK_FROM`을 기록한 뒤, 재현된 요청을 처리한 Pod의 로그를 조회합니다. 복제본이 여러 개라면 같은 시각을 기준으로 각각 확인하세요.

```bash
CHECK_FROM=$(date -Iseconds)
```

```bash
read -r -p '오류를 낸 Pod 이름: ' POD
kapp get pod "$POD" -o jsonpath='{.spec.containers[*].name}{"\n"}'
read -r -p 'HTTPS를 호출하는 앱 컨테이너 이름: ' APP_CONTAINER

kapp logs "$POD" -c "$APP_CONTAINER" --since-time="$CHECK_FROM" --timestamps |
  grep -Ei 'PKIX|SSLHandshakeException|UnknownHostException|GATEWAY_TIMEOUT|Response took longer'
```

**실제 실패 호스트와 경로는 예외 메시지에서 확인합니다.** 화면의 `504`는 게이트웨이 응답 시간 초과입니다. 브라우저에서 `HTTP 200`을 받더라도 응답 JSON에 앱 오류가 담길 수 있습니다. Java 로그에 `PKIX path building failed`가 있다면 해당 HTTPS 연결의 인증서 체인 검증을 확인할 단계입니다. [HTTP 504 정의](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.6.5) · [Kubernetes 로그 조회](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/)

### 실제 호스트와 루트 CA 대조

```bash
getent hosts "$REPO_HOST"
openssl x509 -in "$CA_FILE" -noout -subject -sha256 -fingerprint
```

공개 루트 인증서 지문을 인증된 별도 채널로 받은 값과 대조합니다. 아래는 **직접 접속이 의도된 환경**에서, 확인된 내부 IP에 접속하면서 URL 호스트 이름과 TLS SNI를 유지하는 검사입니다. 정상 API 응답과 함께 원격 IP도 확인하세요. [curl 옵션 문서](https://curl.se/docs/manpage.html#--resolve)

```bash
curl -sS --noproxy "$REPO_HOST" \
  --resolve "$REPO_HOST:443:$REPO_IP" \
  --cacert "$CA_FILE" --connect-timeout 5 --max-time 15 \
  -w '\nHTTP=%{http_code} IP=%{remote_ip}\n' \
  "https://$REPO_HOST$REPO_PATH"
```

`--resolve`로 성공했다면 IP와 인증서로 연결되는 경로를 확인한 것입니다. 일반 조회가 실패하면 [폐쇄망 DNS 확인](#7-폐쇄망-dns에서-막힐-때)을 먼저 진행하세요. 앱이 HTTPS 프록시를 쓰는 경우에는 Pod가 **실제로 받은 인증서**를 비교해야 합니다. `keytool` 출력은 발급자와 지문으로 제한합니다.

```bash
kapp exec "$POD" -c "$APP_CONTAINER" -- \
  keytool -J-Duser.language=en -printcert -sslserver "$REPO_HOST:443" 2>&1 |
  grep -E '^[[:space:]]*(Owner|Issuer|SHA256):'
```

서버 인증서 지문을 로드밸런서 운영자가 확인한 **서버 인증서 지문**과 대조합니다. 이 값은 설치할 **루트 CA 지문**과 다릅니다. 앱이 진단 명령과 다른 프록시를 쓰면 앱과 같은 경로에서 다시 확인하세요. 서버 이름이나 체인이 잘못됐다면 HTTPS 서버 설정부터 바로잡습니다. `keytool -printcert`는 서버 인증서를 보여 주는 검사이고, `curl`은 관리 호스트의 연결 검사입니다. 앱의 신뢰 여부는 배포 후 실제 기능으로 검증합니다. Pod 이미지에 `curl`이나 `keytool`이 없다면 승인된 진단 컨테이너로 네트워크를 확인할 수 있습니다. 진단 컨테이너의 CA 저장소는 앱의 것과 별개입니다. [Java keytool 문서](https://docs.oracle.com/en/java/javase/21/docs/specs/man/keytool.html) · [Kubernetes Pod 진단](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/#debugging-with-an-ephemeral-debug-container)

## 2. 앱이 쓰는 Java 신뢰 저장소 확인

`jcmd`가 없는 이미지에서도 컨테이너의 Java 경로를 확인할 수 있습니다. 아래 출력 필터는 Java 경로와 신뢰 저장소 경로만 표시합니다.

```bash
kapp exec "$POD" -c "$APP_CONTAINER" -- \
  java -XshowSettings:properties -version 2>&1 |
  grep -E '^[[:space:]]*(java\.home|javax\.net\.ssl\.trustStore)[[:space:]]*='
```

이 명령은 확인용 JVM을 실행합니다. **실행 중인 앱의 시작 인자와 HTTP 클라이언트의 TLS 설정**도 확인하세요. 아래 예시는 Java가 PID 1이고, 앞에서 확인한 `java.home`이 `/opt/java/openjdk`인 경우입니다. Java가 다른 PID라면 실제 JVM의 인자를 확인합니다.

```bash
JAVA_HOME_IN_POD=/opt/java/openjdk

kapp exec "$POD" -c "$APP_CONTAINER" -- sh -c '
  tr "\000" "\n" </proc/1/cmdline |
    grep -E "^-Djavax[.]net[.]ssl[.]trustStore=" || true
  for file in "$1/lib/security/jssecacerts" "$1/lib/security/cacerts"; do
    if [ -r "$file" ]; then printf "%s\n" "$file"; fi
  done
' sh "$JAVA_HOME_IN_POD"
```

| 앱의 TLS 설정 | 수정할 위치 |
| --- | --- |
| HTTP 클라이언트가 자체 TLS 설정 또는 `SSLContext` 사용 | 그 클라이언트가 사용하는 실제 CA 저장소 |
| `-Djavax.net.ssl.trustStore`가 지정됨 | 해당 경로의 저장소 |
| 기본 JSSE 사용 | `java.home/lib/security/jssecacerts`가 있으면 그 파일, 없으면 `java.home/lib/security/cacerts` |

별도 저장소를 쓰는 앱은 해당 저장소의 기존 CA를 보존한 채 루트 인증서를 추가하고 앱이 참조하는 위치에 반영합니다. **아래 `jssecacerts` 마운트 절차는 기본 JSSE를 쓰는 경우에 적용합니다.** [Java 신뢰 저장소 선택 순서](https://docs.oracle.com/en/java/javase/21/security/java-secure-socket-extension-jsse-reference-guide.html)

## 3. 기존 CA를 보존한 배포용 저장소 만들기

아래는 Pod에 `sh`, `keytool`과 쓰기 가능한 임시 공간이 있고, 기본 JDK 저장소 암호인 `changeit`을 사용하는 경우입니다. 암호가 변경됐거나 이미지에 도구가 없으면, 같은 Java 런타임을 사용하는 사내 빌드 환경에서 **확인한 활성 저장소의 복사본**에 `keytool -importcert`를 실행하세요. 저장소 암호는 승인된 방식으로 입력합니다. [Java keytool 명령과 옵션](https://docs.oracle.com/en/java/javase/21/docs/specs/man/keytool.html)

두 입력값에는 2단계에서 확인한 저장소의 **절대 경로**와 별도 채널로 확인한 **루트 CA 지문 전체**를 입력합니다. 새로 발급한 CA로 갱신할 때는 별칭과 ConfigMap 이름을 새 버전으로 정하세요.

```bash
read -r -p '현재 저장소 절대 경로: ' ACTIVE_STORE
read -r -p '확인한 루트 CA SHA-256 지문(대문자, 콜론 포함): ' CA_SHA256
CA_ALIAS=internal-private-root-v1
CA_CONFIGMAP=system-repo-ca-v1
WORK=$(mktemp -d "$HOME/k8s-ca.XXXXXX")

(
  set -euo pipefail
  umask 077

  test -s "$CA_FILE"
  expected_file="$JAVA_HOME_IN_POD/lib/security"
  case "$ACTIVE_STORE" in
    "$expected_file"/cacerts|"$expected_file"/jssecacerts) ;;
    *) echo '기본 Java 저장소 경로를 확인하세요.' >&2; exit 1 ;;
  esac

  actual_fp=$(openssl x509 -in "$CA_FILE" -noout -sha256 -fingerprint)
  if [ "${actual_fp#*=}" != "$CA_SHA256" ]; then
    echo '루트 CA 지문이 일치하지 않습니다.' >&2
    exit 1
  fi

  kapp exec -i "$POD" -c "$APP_CONTAINER" -- sh -c '
    set -eu
    unset JAVA_TOOL_OPTIONS JDK_JAVA_OPTIONS _JAVA_OPTIONS
    tmp=$(mktemp -d)
    cleanup() {
      rm -f "$tmp/rootCA.crt" "$tmp/jssecacerts" "$tmp/entries"
      rmdir "$tmp"
    }
    trap cleanup EXIT

    cat > "$tmp/rootCA.crt"
    cp "$1" "$tmp/jssecacerts"
    chmod u+w "$tmp/jssecacerts"

    keytool -importcert -noprompt -storepass changeit \
      -alias "$2" -file "$tmp/rootCA.crt" \
      -keystore "$tmp/jssecacerts" >&2

    keytool -J-Duser.language=en -list -v -storepass changeit \
      -keystore "$tmp/jssecacerts" > "$tmp/entries"
    grep -q "^Entry type: trustedCertEntry$" "$tmp/entries"
    if grep "^Entry type:" "$tmp/entries" |
       grep -qv "^Entry type: trustedCertEntry$"; then
      echo "공개 인증서 항목만 가진 저장소를 사용하세요." >&2
      exit 1
    fi

    cat "$tmp/jssecacerts"
  ' sh "$ACTIVE_STORE" "$CA_ALIAS" < "$CA_FILE" > "$WORK/jssecacerts"

  test -s "$WORK/jssecacerts"
  kapp create configmap "$CA_CONFIGMAP" \
    --from-file=jssecacerts="$WORK/jssecacerts" \
    --dry-run=client -o yaml > "$WORK/configmap.yaml"

  printf 'ConfigMap 매니페스트: %s\n' "$WORK/configmap.yaml"
)
```

결과로 **기존 저장소에 루트 CA를 추가한 복사본**과 로컬 `configmap.yaml`이 생깁니다. `kubectl exec -i`에는 TTY를 사용하지 않고, `keytool` 메시지는 stderr로 보내 stdout에 바이너리 저장소만 남깁니다. 오프라인 가져오기에서는 JVM 옵션을 지워 비밀값이 터미널에 출력되는 것을 막습니다. ConfigMap은 **공개 인증서만 담은 저장소**에 사용하며, 대상 Deployment와 같은 네임스페이스에 둡니다. 저장 데이터 한도는 1 MiB입니다. [Kubernetes ConfigMap 문서](https://kubernetes.io/docs/concepts/configuration/configmap/)

## 4. Deployment에 마운트하고 롤링 배포

기존 볼륨 이름과 마운트 경로를 확인하세요. 이미 같은 경로를 마운트하고 있다면 현재 구성을 확인하고 해당 항목을 갱신합니다.

```bash
kapp get deployment "$DEPLOY" -o jsonpath='{.spec.template.spec.volumes[*].name}{"\n"}{range .spec.template.spec.containers[*]}{.name}{"\t"}{.volumeMounts[*].mountPath}{"\n"}{end}'
kapp get deployment "$DEPLOY" -o jsonpath='{range .spec.template.spec.containers[*]}{.name}{"\n"}{end}' |
  grep -Fx -- "$APP_CONTAINER"
```

아래는 기존 컨테이너에 신뢰 저장소 파일 하나를 추가하는 패치입니다. `APP_CONTAINER`는 1단계에서 확인한 실제 앱 컨테이너 이름입니다. 기존 JVM 프록시 옵션을 보존하면서, 복사한 저장소를 `jssecacerts`로 읽기 전용 마운트합니다.

```bash
REV_BEFORE=$(kapp get deployment "$DEPLOY" \
  -o jsonpath='{.metadata.annotations.deployment\.kubernetes\.io/revision}')
printf '변경 전 리비전: %s\n' "$REV_BEFORE"

cat > "$WORK/deployment-patch.yaml" <<EOF
spec:
  template:
    spec:
      volumes:
        - name: repo-ca-truststore
          configMap:
            name: $CA_CONFIGMAP
      containers:
        - name: $APP_CONTAINER
          volumeMounts:
            - name: repo-ca-truststore
              mountPath: $JAVA_HOME_IN_POD/lib/security/jssecacerts
              subPath: jssecacerts
              readOnly: true
EOF
```

**GitOps 또는 Helm으로 관리한다면** ConfigMap과 위 볼륨 설정을 배포 원본에 추가하고 평소 배포 방식으로 적용합니다. **직접 관리하는 Deployment라면** 서버에서 변경 내용을 먼저 검사하고, 통과하면 실제로 적용합니다. [Kubernetes 패치 문서](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/update-api-object-kubectl-patch/) · [kubectl 패치 옵션](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_patch/)

```bash
kapp create --dry-run=server -f "$WORK/configmap.yaml" -o name &&
  kapp patch deployment "$DEPLOY" --type=strategic \
    --patch-file "$WORK/deployment-patch.yaml" --dry-run=server -o name
```

```bash
kapp create -f "$WORK/configmap.yaml" &&
  kapp patch deployment "$DEPLOY" --type=strategic \
    --patch-file "$WORK/deployment-patch.yaml" &&
  kapp rollout status deployment/"$DEPLOY" --timeout=5m
```

CA 갱신 시에는 새 이름의 ConfigMap을 만들고 Deployment가 그 이름을 참조하도록 변경해 롤링 배포합니다. `subPath`로 마운트한 파일은 실행 중인 Pod에서 자동 갱신되지 않습니다. 이전 ConfigMap은 롤백에 쓸 수 있도록 유지하세요. [Kubernetes ConfigMap 마운트 문서](https://kubernetes.io/docs/concepts/configuration/configmap/#mounted-configmaps-are-updated-automatically)

## 5. 새 Pod와 실제 기능 검증

`rollout status`가 성공하면 해당 Deployment의 새 Pod를 확인하세요. 다른 Deployment와 구분하려면 실제 레이블 선택자와 Pod 소유자를 확인합니다.

```bash
kapp get deployment "$DEPLOY" -o jsonpath='{.spec.selector}{"\n"}'
kapp get pods -o custom-columns='POD:.metadata.name,OWNER:.metadata.ownerReferences[0].name,NODE:.spec.nodeName'
read -r -p '새 Pod 이름을 모두 공백으로 구분해 입력: ' -a NEW_PODS

for pod in "${NEW_PODS[@]}"; do
  printf '\n--- %s ---\n' "$pod"
  kapp exec "$pod" -c "$APP_CONTAINER" -- sh -c '
    unset JAVA_TOOL_OPTIONS JDK_JAVA_OPTIONS _JAVA_OPTIONS
    exec keytool -J-Duser.language=en -list -alias "$2" \
      -keystore "$1/lib/security/jssecacerts" -storepass changeit
  ' sh "$JAVA_HOME_IN_POD" "$CA_ALIAS"
done
```

모든 새 Pod에서 등록 항목이 `trustedCertEntry`이고 **루트 SHA-256 지문이 일치**하는지 확인하세요. 그다음 검증 시작 시각을 기록하고 실제 화면이나 API에서 원래 실패하던 기능을 재현합니다. 버전 조회라면 화면 또는 API에서 기대한 버전 값이 나와야 합니다.

```bash
CHECK_FROM=$(date -Iseconds)
```

기능을 실행한 뒤 해당 시각 이후의 로그를 확인하세요.

```bash
for pod in "${NEW_PODS[@]}"; do
  printf '\n--- %s ---\n' "$pod"
  kapp logs "$pod" -c "$APP_CONTAINER" --since-time="$CHECK_FROM" --timestamps |
    grep -Ei 'PKIX|SSLHandshakeException|UnknownHostException|GATEWAY_TIMEOUT|Response took longer'
done
```

**복구 판정은 롤아웃 성공, 모든 새 Pod의 루트 지문 일치, 실제 기능의 정상 응답과 새 예외 없음**을 함께 확인한 결과로 기록합니다. `kubectl logs`에 매칭 줄이 없어도 기능 요청을 보내고 응답을 확인해야 합니다.

## 6. 배포를 되돌릴 때

GitOps를 사용한다면 배포 원본의 변경을 되돌리고 다시 동기화합니다. 직접 관리하는 Deployment라면 이전 리비전을 확인하고 다음 명령으로 복원합니다. 그 리비전이 참조하는 ConfigMap도 남아 있어야 합니다. [Kubernetes 롤백 문서](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/kubectl_rollout_undo/)

```bash
kapp rollout history deployment/"$DEPLOY"
kapp rollout undo deployment/"$DEPLOY" --to-revision="$REV_BEFORE"
kapp rollout status deployment/"$DEPLOY" --timeout=5m
```

이후 실제 화면이나 API로 이전 동작을 확인합니다.

## 7. 폐쇄망 DNS에서 막힐 때

관리 호스트의 `/etc/hosts`는 Pod에 자동으로 적용되지 않습니다. Pod가 쓰는 DNS와 애플리케이션의 프록시 경로를 기준으로 확인하세요. [Kubernetes Pod DNS 문서](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)

관리 호스트에서 실제 내부 DNS 주소로 바꿔 UDP와 TCP를 각각 확인합니다. `SERVFAIL`은 DNS 서버가 응답했지만 조회를 처리하지 못한 상태입니다.

```bash
DNS_SERVER=192.0.2.53
dig @"$DNS_SERVER" "$REPO_HOST". A +time=2 +tries=1
dig @"$DNS_SERVER" "$REPO_HOST". A +tcp +time=2 +tries=1
```

| 관측 결과 | 확인할 위치 |
| --- | --- |
| `dig` 시간 초과 또는 연결 거부 | 내부 DNS 서버의 서비스 상태, 바인딩 주소, UDP·TCP 53 경로 |
| BIND 로그에 상위 DNS 주소로 `network unreachable` | `forward only`와 `forwarders`를 확인하고, 해당 이름을 실제로 해석하는 승인된 사내 DNS를 사용 |
| 내부 존은 정상이고 대상 FQDN에 대한 사내 DNS 답이 없음 | 소유하고 관리하는 대상 이름만 내부 존에 등록해 검증한 HTTPS IP로 연결 |
| `--resolve`로도 TCP 연결 실패 | 인증서 설치보다 먼저 그 IP의 443 수신, VIP, 라우팅 또는 방화벽 확인 |

내부 DNS 서버가 BIND라면 그 서버에서 `systemctl status named.service`, `ss -luntp '( sport = :53 )'`, `journalctl -u named.service -n 60`으로 상태를 확인하세요.

BIND가 필요한 이름에 대해 직접 답하도록 구성하는 예시입니다. `repo.example.com`과 `192.0.2.20`을 실제 관리 대상 이름과 이미 HTTPS로 확인한 주소로 바꾸세요. `ns.internal.example.com`은 운영 중인 내부 DNS 서버의 FQDN으로 바꿉니다. 기존 설정을 백업하고, 다른 존과 같은 설정 범위에 추가합니다. [BIND 전달 동작](https://bind9.readthedocs.io/en/v9.16.45/reference.html#forwarding) · [Red Hat BIND 존 구성](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_networking_infrastructure_services/assembly_setting-up-and-configuring-a-bind-dns-server_networking-infrastructure-services)

```conf
zone "repo.example.com" IN {
    type master;
    file "/var/named/repo.example.com.zone";
};
```

`/var/named/repo.example.com.zone`의 예시입니다.

```dns
$TTL 300
@ IN SOA ns.internal.example.com. hostmaster.internal.example.com. (
    2026010101 3600 600 604800 300
)
@ IN NS ns.internal.example.com.
@ IN A 192.0.2.20
```

BIND 서버에서 파일을 `root:named` 소유와 `640` 권한으로 만들고, SELinux를 사용하는 경우 기본 파일 컨텍스트를 복원합니다. 일반 `named.service`를 쓰는 예시입니다.

```bash
sudo chown root:named /var/named/repo.example.com.zone
sudo chmod 640 /var/named/repo.example.com.zone
# SELinux를 사용하는 경우
sudo restorecon /var/named/repo.example.com.zone
sudo named-checkzone repo.example.com /var/named/repo.example.com.zone &&
  sudo named-checkconf -z &&
  sudo systemctl reload named.service
```

관리 호스트에서 **DNS를 통해** IP를 받은 뒤 `--resolve` 없이 HTTPS API를 검증합니다. 마지막으로 실제 호출 Pod가 같은 목적지로 연결되는지도 확인합니다.

```bash
getent hosts "$REPO_HOST"
curl -sS --noproxy "$REPO_HOST" --cacert "$CA_FILE" \
  --connect-timeout 5 --max-time 15 \
  -w '\nHTTP=%{http_code} IP=%{remote_ip}\n' \
  "https://$REPO_HOST$REPO_PATH"
```

## 공개 저장소에 올릴 파일

이 매뉴얼과 예시 설정을 GitHub에 올립니다. 실제 루트 인증서는 신뢰할 수 있는 내부 배포 경로로 전달하고, CA 개인키·서버 개인키·키가 포함된 PEM은 보호된 위치에 보관합니다. 진단 결과를 공유할 때는 JVM 옵션 전체와 인증 헤더를 제외하세요.

설정 암호가 이미 진단 출력에 포함됐다면 유출로 취급하세요. 암호화된 설정은 새 암호로 다시 암호화하고 두 변경을 함께 배포합니다.
