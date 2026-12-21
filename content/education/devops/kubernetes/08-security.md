---
title: "08. 보안"
date: 2026-04-23
weight: 8
---

클러스터의 API 오브젝트를 읽고 바꾸는 요청은 모두 API 서버로 들어온다. 이 장은 그 API 서버가 요청 하나를 받았을 때 "누가 보냈고, 그 사람이 이 일을 해도 되며, 그 내용이 클러스터의 정책에 맞는가"를 어떻게 가리는지, 그리고 통과한 파드가 노드와 네트워크에서 할 수 있는 일을 어떻게 줄이는지를 다룬다. 원리는 셋이다.

첫째, **API 서버로 들어오는 요청은 인증과 인가를 차례로 지나고, 오브젝트를 바꾸는 요청과 연결 요청은 어드미션까지 지나며, 어느 단계에서 거절되면 거기서 끝난다.** 인증은 요청을 보낸 주체가 누구인지, 인가는 그 주체가 그 동작을 해도 되는지, 어드미션은 요청의 내용이 정책에 맞는지를 본다.

둘째, **신원은 요청에 적힌 이름이 아니라 API 서버가 검증한 자격 증명에서 온다.** 인증서와 서명된 토큰에서는 신뢰하는 발급자의 서명이 그 근거다. 사람은 API 서버가 신뢰하는 CA가 서명한 인증서나 신뢰하는 발급자가 서명한 토큰으로, 파드 안의 프로그램은 API 서버가 서명한 ServiceAccount 토큰으로 식별된다. 이름은 누구나 읽을 수 있지만, 서명 키 없이는 이름을 바꾼 증명을 만들 수 없다.

셋째, **RBAC과 NetworkPolicy에서는 허용 규칙이 더해질 뿐 서로를 지우지 않는다.** RBAC에는 허용 규칙만 있고 거부 규칙이 없다. NetworkPolicy는 파드를 고르면 그 방향의 트래픽을 정책들이 허용한 것으로 좁힌다. 컨테이너의 특권도 같은 방식으로 적을 수 있어, securityContext는 capability를 모두 빼고 필요한 것만 더해 적고, Pod Security의 프로파일은 파드 필드에 허용하는 값을 정해 두고 파드가 그 안에 있는지 검사한다.

---

## 1. 쿠버네티스 보안 모델

### 1.1 세 개의 문

```text
 요청: kubectl, 파드, 컨트롤러
  │
  ▼
 인증       누가 보냈나
  │  사용자 이름과 그룹
  ▼
 인가       이 동작을 해도 되나
  │  허용된 요청만
  ▼
 어드미션   내용이 정책에 맞나
  │  바꾸는 요청과 연결 요청만
  ▼
 처리. 바뀐 오브젝트는 etcd에 저장
```

| 문 | 묻는 것 | 구현 | 왜 이 순서인가 |
|:---|:-------|:-----|:-------------|
| 인증 (Authentication) | 누가 보냈나 | X.509 클라이언트 인증서, ServiceAccount 토큰, 외부 발급자의 토큰(OIDC), 인증 웹훅 | 누구인지 모르면 권한을 물을 수 없다 |
| 인가 (Authorization) | 그 주체가 그 동작을 해도 되나 | Node, RBAC, ABAC, 인가 웹훅 | 주체와 동작(동사, 리소스, 네임스페이스, 이름)이 정해진 뒤에야 규칙을 찾을 수 있다 |
| 어드미션 (Admission) | 요청의 내용이 정책에 맞나 | 내장 플러그인(ServiceAccount, PodSecurity, ResourceQuota 등), 어드미션 웹훅, CEL로 적는 어드미션 정책 | 권한이 있어도 내용이 정책에 어긋날 수 있다. 고치는(mutating) 단계가 먼저, 검사하는(validating) 단계가 나중이라 고친 결과까지 검사한다 |

첫째 원리다. 인증은 요청에 붙은 증명(인증서, 토큰)을 사용자 정보로 바꾼다. "이 요청은 사용자 jane이고 그룹 developers에 속한다", "이 요청은 dev 네임스페이스의 ServiceAccount app이다" 같은 결과다. 인가는 그 사용자 정보와 요청의 속성으로 "dev 네임스페이스에서 pods를 list해도 되는가"를 묻는다. 어드미션은 만들기, 바꾸기, 지우기, 연결(exec 같은 것) 요청의 속성과 대상 오브젝트를 보고 요청을 고치거나 거절한다. 읽기 요청(get, list, watch)은 인증과 인가만 거치고 어드미션을 거치지 않는다. 인증에 실패하면 401 Unauthorized, 인가에서 거절되면 403 Forbidden이 돌아오고, 어드미션에서 거절된 요청도 403 같은 오류를 받는다. 어느 단계에서든 거절되면 etcd에는 아무것도 쓰이지 않는다.

어드미션 웹훅은 요청을 웹훅 서비스로 보내 판단을 받는다. 웹훅 호출에 오류가 나면 `failurePolicy`가 `Fail`일 때 요청을 거절하고, `Ignore`일 때 그 오류를 무시하고 다음 검사로 넘어간다. CEL로 적는 어드미션 정책(ValidatingAdmissionPolicy)은 API 서버 안에서 식을 평가하고, 바인딩이 정책을 걸 대상과 위반했을 때의 동작(거절 `Deny`, 경고 `Warn`, 감사 기록 `Audit`)을 정한다.

### 1.2 보안 계층

| 계층 | 막는 것 | 수단 | 왜 따로 있는가 |
|:-----|:-------|:-----|:-------------|
| 노드 | 노드 자체로의 접근 | 노드의 계정과 원격 접속 통제 | 노드에 들어오면 kubelet의 자격 증명과 그 노드의 컨테이너가 보인다 |
| 전송 | 도청과 위조 | 구성 요소 사이의 TLS | API 서버, etcd, kubelet이 네트워크로 말한다. 서버 인증서로 상대 서버가 진짜인지 확인하고, 클라이언트 인증서를 쓰는 연결에서는 서버도 클라이언트를 확인한다 |
| API 서버 | 허락받지 않은 요청 | 위의 세 문 | 클러스터의 API 오브젝트를 읽고 바꾸는 요청이 모두 이곳으로 들어온다 |
| 워크로드 | 파드가 노드와 네트워크에서 할 수 있는 일 | securityContext, Pod Security, NetworkPolicy | 통과한 파드도 컨테이너 안에서 무엇이든 해도 되는 것은 아니다 |
| 저장 | 저장된 비밀의 노출 | Secret 읽기 권한 제한, etcd 암호화 | API를 거치지 않고 etcd의 파일이나 백업을 읽는 길도 있다 |

---

## 2. 인증 (Authentication)

### 2.1 계정 유형

| 종류 | 누구 | 어디서 관리 | 왜 |
|:-----|:----|:----------|:---|
| 사용자 (User) | 사람, 클러스터 밖의 프로그램 | 클러스터 밖. 인증서를 발급한 쪽, 외부 신원 공급자(IdP) | 쿠버네티스에는 User 오브젝트가 없다. 인증 단계가 정한 이름이 곧 사용자다 |
| ServiceAccount | 파드 안의 프로그램, 컨트롤러 | 클러스터 안의 API 오브젝트(네임스페이스 범위) | 파드가 API 서버에 말을 걸려면 파드용 신원이 필요하다(5절) |

쿠버네티스는 사용자를 저장하지 않는다. 인증 단계가 자격 증명을 확인해 **사용자 이름과 그룹이라는 문자열**을 정하고(인증서의 CN, 토큰의 클레임, 인증 웹훅의 응답), 그 문자열이 RBAC 규칙의 주체가 된다. 그래서 어떤 인증 방식을 쓰는지가 곧 사용자를 관리하는 방식이다. 인증된 요청에는 이름 말고도 그룹이 붙고, 인증된 요청이면 모두 `system:authenticated` 그룹에 든다. API 서버가 나를 누구로 보는지는 SelfSubjectReview API로 물을 수 있고, `kubectl auth whoami`가 이것을 부른다.

### 2.2 인증 방식

| 방식 | 증명 | 쓰는 곳 | 왜 |
|:-----|:----|:-------|:---|
| X.509 클라이언트 인증서 | API 서버가 신뢰하는 CA가 서명한 인증서. CN이 이름, O가 그룹 | 관리자, kubelet, 컨트롤 플레인 구성 요소 | 인증서 체인과 개인키 소유를 확인해, 외부 인증 서버에 묻지 않고 신원을 정한다 |
| ServiceAccount 토큰 | API 서버가 서명한 JWT | 파드 | kubelet이 파드에 파일로 넣어 준다(5절) |
| 외부 발급자의 토큰(OIDC) | 외부 신원 공급자가 서명한 JWT | 사람이 많은 조직 | 로그인과 그룹 관리를 조직의 신원 공급자에 맡긴다. API 서버는 발급자의 공개키로 서명을 검증하고, 어느 클레임을 이름과 그룹으로 쓸지는 인증 설정에 적는다 |
| 인증 웹훅 | 외부 서비스가 토큰을 검증 | 자체 토큰 체계 | API 서버는 토큰을 TokenReview 형식으로 넘기고 그 답을 사용자 정보로 쓴다 |
| 정적 토큰 파일 | API 서버에 넘긴 파일의 토큰 목록 | 시험용 구성 | 바꾸려면 API 서버를 다시 시작해야 하고, 파일 자체가 비밀이다 |
| 익명 | 증명 없음. 사용자 `system:anonymous`, 그룹 `system:unauthenticated` | 헬스 체크 같은 공개 경로 | 켜 두면 증명이 없는 요청도 인가 단계까지 간다. 인증 설정에서 익명을 허용할 경로를 좁힐 수 있다 |

인증 방식은 여럿을 함께 켤 수 있다. 켜진 방식 가운데 하나가 신원을 확정하면 그 결과를 쓰고, 방식끼리 확인하는 순서는 정해져 있지 않다. 어느 방식도 신원을 정하지 못했는데 검증 오류가 있었으면(서명이 맞지 않는 토큰, 신뢰하지 않는 CA의 인증서) 401로 거절하고, 오류 없이 신원이 정해지지 않은 요청만 익명 인증의 대상이 된다. 익명 인증이 꺼져 있거나 그 경로에서 허용되지 않으면 그런 요청도 401이다.

두 종류의 자격 증명은 새어 나갔을 때가 다르다. 클라이언트 인증서는 TLS 연결에서 짝이 되는 개인키를 가졌음을 증명해야 쓸 수 있어, 인증서만 손에 넣어서는 쓸 수 없다. 토큰은 요청에 그대로 실어 보내는 Bearer 토큰이라 토큰을 가진 쪽이면 누구나 쓸 수 있다.

### 2.3 X.509 클라이언트 인증서

```text
 jane의 개인키
  │  공개키와 이름을 담아 서명
  ▼
 CSR  CN=jane, O=developers
  │  CA가 확인하고 CA 키로 서명
  ▼
 인증서  jane.crt
  │  TLS 연결을 맺을 때 제시
  ▼
 API 서버: 신뢰하는 CA인지 검증
```

| 인증서의 자리 | 쿠버네티스가 읽는 뜻 | 예 | 왜 |
|:------------|:----------------|:---|:---|
| subject의 CN | 사용자 이름 | `CN=jane` | RBAC의 `kind: User`에 그대로 쓰인다 |
| subject의 O | 그룹. 여럿일 수 있다 | `O=developers`, `O=qa` | RBAC의 `kind: Group`. 사람 대신 그룹에 권한을 주면 사람이 바뀌어도 규칙은 그대로다 |
| issuer와 서명 | 서명한 CA | `CN=kubernetes` | API 서버는 `--client-ca-file`의 CA까지 이어지는 인증서 체인을 검증한다 |
| notBefore, notAfter | 유효 기간 | 1년 | 기간도 서명된 내용의 일부라 바꿀 수 없다 |
| 확장 키 용도(extKeyUsage) | 쓰임새 | `clientAuth` | 확장 키 용도를 적었다면 `clientAuth`가 들어 있어야 클라이언트 인증서로 받아들여진다 |

다음은 클라이언트 인증서 인증이 켜져 있고, 다른 인증 방식으로는 신원이 정해지지 않는 경우다.

| 내민 것 | 결과 | 왜 |
|:-------|:----|:---|
| CN이 있고, 신뢰하는 CA까지 이어지며 기간과 용도가 맞는 인증서 | 인증 성공. subject가 사용자와 그룹이 된다 | 인증서 체인의 서명이 신뢰하는 CA까지 검증된다 |
| 신뢰하는 CA까지 체인이 이어지지 않는 같은 이름의 인증서 | 401로 거절 | 이름이 같아도 신뢰 목록의 CA까지 서명이 이어지지 않는다 |
| 기간이 지난 인증서 | 401로 거절 | 검증할 때 유효 기간을 함께 본다 |
| 이름 한 글자를 고친 인증서 | 401로 거절 | 서명은 인증서 내용 전체에 대해 만들어진다. 한 비트만 달라도 검증이 깨진다 |
| 인증서 없음 | 다른 인증 방식으로 넘어가고, 아무것도 맞지 않으면 익명 인증이 허용된 요청은 익명으로, 아니면 401 | API 서버는 TLS 연결에서 클라이언트 인증서를 요구하지 않고 요청만 한다. 검증은 연결이 맺어진 뒤 인증 단계가 한다 |

kubeadm이 만드는 `admin.conf`의 인증서는 subject가 `O=kubeadm:cluster-admins, CN=kubernetes-admin`이다. 사용자 kubernetes-admin이 그룹 kubeadm:cluster-admins에 속하고, 그 그룹이 ClusterRoleBinding으로 cluster-admin ClusterRole을 받는다. 함께 만들어지는 `super-admin.conf`는 그룹이 `system:masters`다. 이 그룹은 인가 단계에서 다른 규칙을 보지 않고 허용되므로, 바인딩을 지워도 권한을 거둘 수 없는 비상용 자격 증명이다.

둘째 원리다. 인증서에 적힌 `CN=jane`은 누구나 읽을 수 있는 평문이다. API 서버가 그 이름을 믿는 근거는 이름이 아니라 **CA의 서명**이다. 이름 한 글자를 고치면 서명 검증이 실패하고, 신뢰하는 CA까지 체인이 이어지지 않는 인증서는 이름이 같아도 실패한다. 그래서 클러스터 CA의 개인키로는 API 서버가 믿는 어떤 이름과 그룹의 인증서든 만들 수 있다. 클라이언트 인증서는 TLS 연결 안에서 제시되므로, API 서버 앞의 로드밸런서가 TLS를 끝내면 인증서가 API 서버에 닿지 않는다. 인증서 인증이 되려면 로드밸런서는 TLS 연결을 풀지 않고 그대로 넘겨야 한다.

{{< callout type="info" >}}
**인증서는 하나씩 취소할 수 없다.** API 서버는 개별 클라이언트 인증서의 폐기 여부를 CRL이나 OCSP로 확인하지 않으므로, 발급한 인증서는 유효 기간이 끝날 때까지 인증에 성공한다. 인증서와 개인키가 새어 나갔을 때 남는 길은 그 인증서의 이름과 그룹에 걸린 RBAC 권한을 거두거나, 그 인증서를 서명한 CA를 신뢰 목록에서 빼고 CA를 바꾸는 것이다. 권한을 거두면 그 그룹을 함께 쓰는 다른 사용자의 권한도 함께 사라지고, `system:masters` 그룹의 인증서에는 이 길이 통하지 않는다. 이 그룹은 RBAC을 보지 않고 허용되기 때문이다. 유효 기간이 짧으면 새어 나간 인증서를 쓸 수 있는 기간도 짧다. 외부 신원 공급자를 쓰면 그쪽에서 새 토큰의 발급을 멈출 수 있지만, API 서버가 서명을 직접 검증하는 토큰은 이미 발급된 것이 만료될 때까지 쓰인다.
{{< /callout >}}

### 2.4 Certificates API 기반 서명

CA 키를 클러스터 밖으로 꺼내지 않고 서명받는 길이다. 서명 요청(CSR)을 CertificateSigningRequest 오브젝트로 올리면 권한 있는 사람이나 컨트롤러가 승인하고, 서명자(signer)가 서명해 오브젝트의 `status.certificate`에 넣는다.

```yaml
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: jane
spec:
  request: <base64로 인코딩한 CSR>
  signerName:
    kubernetes.io/kube-apiserver-client
  expirationSeconds: 86400  # 하루
  usages:
  - client auth
```

승인은 `kubectl certificate approve jane`처럼 CSR의 approval 서브리소스를 고치는 요청이다. 승인되고 서명되면 인증서가 `status.certificate`에 base64로 들어 있고, jsonpath `{.status.certificate}`로 꺼낸다.

| 단계 | 누가 | 왜 |
|:-----|:----|:---|
| CSR 제출 | 사용자 | 개인키는 사용자 손을 떠나지 않는다. 공개키와 이름을 담아 서명한 CSR을 보낸다 |
| 승인 | `certificatesigningrequests/approval`을 update할 수 있고, 그 signer에 대한 `approve` 권한(리소스 `signers`)이 있는 주체 | 클라이언트 인증서 서명은 곧 사용자를 만드는 일이라, 승인할 수 있는 signer까지 권한으로 좁힌다 |
| 서명 | 내장 signer는 kube-controller-manager의 서명 컨트롤러 | 클러스터 CA의 인증서와 키를 읽도록 설정된 구성 요소다. 다른 signer는 그 signer를 구현한 컨트롤러가 서명한다 |
| 꺼내기 | 사용자 | 서명된 인증서가 `status.certificate`에 들어 있다 |

| 내장 signer | 용도 | 자동 승인 | 왜 |
|:----------|:----|:--------|:---|
| `kubernetes.io/kube-apiserver-client` | 사람과 프로그램의 클라이언트 인증서 | 내장 자동 승인 없음. 권한 있는 사용자나 따로 둔 승인 컨트롤러가 승인한다 | 요청자가 인증서에 담을 이름과 그룹을 정하므로 승인자가 그 내용을 확인한다. 승인된 요청에 서명되면 그 신원으로 인증하는 인증서가 생긴다. 기본으로 켜진 어드미션 플러그인(CertificateSubjectRestriction)은 `system:masters` 그룹을 요청하는 CSR을 거절한다 |
| `kubernetes.io/kube-apiserver-client-kubelet` | kubelet이 API 서버에 내는 클라이언트 인증서 | kube-controller-manager의 승인 컨트롤러가, 요청이 정해진 형식(`system:node:` 이름, `system:nodes` 그룹, 클라이언트 용도)에 맞고 요청한 주체에 그 요청을 할 권한이 있으면 승인한다 | 노드가 클러스터에 들어올 때 부트스트랩 토큰으로 이 인증서를 받는다 |
| `kubernetes.io/kubelet-serving` | kubelet의 서버 인증서 | 내장 승인 없음 | 인증서에 들어갈 노드 이름과 IP가 맞는지 확인할 주체가 따로 있어야 한다 |

`expirationSeconds`(최소 600초)로 짧은 인증서를 요청할 수 있고, 내장 signer는 kube-controller-manager에 설정된 최대 기간보다 길게 서명하지 않는다. 서명된 인증서도 2.3의 인증서와 같아서 취소할 수 없으므로, 짧은 기간이 새어 나갔을 때의 피해를 줄이는 장치가 된다.

### 2.5 KubeConfig 구조

```yaml
apiVersion: v1
kind: Config
current-context: jane@dev
clusters:
- name: dev
  cluster:
    server: https://192.0.2.10:6443
    certificate-authority: ca.crt
users:
- name: jane
  user:
    client-certificate: jane.crt
    client-key: jane.key
contexts:
- name: jane@dev
  context:
    cluster: dev
    user: jane
    namespace: dev
```

| 요소 | 담는 것 | 왜 나뉘어 있는가 |
|:-----|:-------|:--------------|
| cluster | API 서버 주소와 그 서버의 인증서를 검증할 CA | 클라이언트도 서버가 진짜인지 확인한다. 클라이언트 인증서를 쓰면 양쪽이 서로를 인증서로 확인한다 |
| user | 클라이언트 인증서와 키, 토큰, 또는 자격 증명을 받아 오는 실행 플러그인(`exec`) | 같은 자격 증명을 여러 클러스터에 쓸 수 있다. 실행 플러그인은 외부 신원 공급자의 토큰이나 클라이언트 인증서를 받아 올 수 있다 |
| context | cluster와 user와 기본 네임스페이스의 묶음 | 컨텍스트 하나를 고르면 세 가지가 함께 바뀐다 |

경로 대신 `certificate-authority-data`, `client-certificate-data`처럼 `-data`가 붙은 필드에 인증서 내용을 base64로 넣을 수도 있다. kubeadm의 `admin.conf`가 그 모양이라 파일 하나에 서버 주소와 자격 증명이 다 들어 있고, 그래서 그 파일 자체가 비밀이다.

---

## 3. 인가 (Authorization)

### 3.1 인가 모드

```text
 요청
  │
  ▼
 Node      ─▶ 허용이면 통과
  │  의견 없음
  ▼
 RBAC      ─▶ 허용이면 통과
  │  의견 없음
  ▼
 거부
```

| 모드 | 무엇을 보나 | 왜 |
|:-----|:----------|:---|
| Node | kubelet이 하는 일에 필요한 요청을 허용한다. Secret, ConfigMap, PVC 같은 읽기는 그 노드에 배정된 파드가 참조하는지를 보고 허용한다 | kubelet의 인증서(사용자 `system:node:<노드 이름>`, 그룹 `system:nodes`)로 오는 요청에서, Node 인가기는 자기 노드에 배정된 파드와 관련이 없는 Secret의 읽기를 허용하지 않는다. kubelet이 고칠 수 있는 Node와 파드를 자기 것으로 좁히는 어드미션의 NodeRestriction이 짝이다 |
| RBAC | Role, ClusterRole과 그 바인딩 | 권한 규칙이 클러스터 안의 오브젝트라 API로 만들고 고친다(4절) |
| ABAC | 정책 파일의 속성 규칙 | 규칙이 API 서버의 파일에 있어 바꾸려면 API 서버를 다시 시작해야 한다 |
| Webhook | 외부 서비스의 판단 | API 서버가 요청을 SubjectAccessReview 형식으로 넘겨 묻는다. 외부 정책 엔진을 붙일 때 쓴다 |
| AlwaysAllow, AlwaysDeny | 모든 요청을 허용, 어떤 요청도 허용하지 않음 | 시험용이다. AlwaysDeny는 의견 없음으로 답하므로 혼자 쓰면 모든 요청이 거부된다 |

인가 모드는 API 서버의 `--authorization-mode=Node,RBAC`처럼 적은 순서대로 묻는다. 각 모드는 "허용", "거부", "의견 없음" 가운데 하나를 답하고, 허용이나 거부가 나오면 거기서 끝나며, 의견 없음이면 다음 모드로 간다. 끝까지 의견이 없으면 거부다. RBAC은 거부를 말하지 않고 허용 아니면 의견 없음만 답한다. 그래서 RBAC만 쓰는 클러스터에서 권한은 아무것도 없는 상태에서 시작해 규칙으로 더해 간다. 셋째 원리의 첫 조각이다. 클러스터에는 API 발견과 자기 권한 확인처럼 인증된 모든 주체에 주는 기본 ClusterRole과 바인딩이 처음부터 있어, 자기 이름으로 만든 바인딩이 없는 사용자도 기본 그룹에 연결된 바인딩을 통해 그만큼은 할 수 있다. 여러 인가 모드와 웹훅의 순서와 조건은 인가 설정 파일로도 적을 수 있다. 그룹 `system:masters`에 속한 요청은 이 사슬 앞에서 바로 허용된다.

---

## 4. RBAC

### 4.1 핵심 구성 요소

```text
 주체: User, Group, ServiceAccount
  │  RoleBinding, ClusterRoleBinding
  ▼
 Role, ClusterRole
   apiGroups, resources, verbs
```

| 오브젝트 | 범위 | 짝 | 왜 둘로 나뉘는가 |
|:--------|:----|:---|:--------------|
| Role | 네임스페이스 하나 | RoleBinding | 한 네임스페이스 안에서만 효력이 있는 권한을 정의한다. 팀 하나의 권한을 그 팀의 네임스페이스에 가둔다 |
| ClusterRole | 클러스터 전체. nodes, namespaces, persistentvolumes처럼 네임스페이스가 없는 리소스와 `/healthz` 같은 리소스가 아닌 경로도 다룬다 | ClusterRoleBinding, 또는 RoleBinding | 노드를 읽는 권한은 어느 네임스페이스에도 속하지 않는다 |
| RoleBinding | 네임스페이스 하나 | Role 또는 ClusterRole | ClusterRole을 한 네임스페이스에서만 주는 데도 쓴다. 규칙은 한 번 정의하고, 바인딩은 네임스페이스마다 둔다 |
| ClusterRoleBinding | 클러스터 전체 | ClusterRole | 모든 네임스페이스와 클러스터 범위 리소스에 한꺼번에 준다 |

바인딩의 `roleRef`는 만든 뒤 바꿀 수 없다. 다른 Role을 주려면 바인딩을 지우고 새로 만든다. 이렇게 하면 바인딩의 주체 목록을 관리하는 권한과 어떤 Role을 줄지 정하는 권한을 나눌 수 있다. 바인딩을 고칠 수 있는 사람이 주체를 더할 수는 있어도 바인딩이 가리키는 Role을 바꿀 수는 없다.

### 4.2 Verbs

| 동사 | 뜻 | 왜 따로인가 |
|:-----|:--|:----------|
| get | 이름을 알고 하나 읽기 | 이름을 아는 오브젝트 하나만 |
| list | 목록 읽기 | 목록 응답에는 오브젝트 전체가 들어 있다. list 권한은 그 범위의 모든 오브젝트를 읽는 권한이다 |
| watch | 변경 스트림 받기 | 컨트롤러가 쓰는 동사다. 바뀐 오브젝트 전체를 받는다 |
| create, update, patch | 만들기, 통째로 바꾸기, 일부 바꾸기 | 쓰기 권한을 셋으로 나눈다 |
| delete, deletecollection | 하나 지우기, 조건으로 여럿 지우기 | 한 요청으로 여럿을 지우는 것은 뒤의 것이다 |
| 서브리소스 `pods/exec`, `pods/log`, `pods/portforward` | 컨테이너 안에서 명령 실행, 로그, 포트 전달 | pods의 get과 별개의 권한이다. exec로 실행한 프로세스는 그 컨테이너의 권한으로 파일과 마운트된 자격 증명에 닿는다 |
| `escalate`, `bind`, `impersonate` | 자기에게 없는 권한을 Role에 적기, 그 Role을 바인딩하기, 다른 주체로 행동하기 | 권한의 울타리를 넘는 동작이라 따로 셀 수 있게 동사로 뺐다 |

RBAC은 권한 상승을 API 단계에서 막는다. Role이나 ClusterRole을 만들거나 고치려면 그 안에 적는 권한을 자기가 이미 모두 갖고 있거나 `escalate`가 있어야 하고, 바인딩을 만들거나 고치려면 바인딩할 Role의 권한을 모두 갖고 있거나 그 Role에 대한 `bind`가 있어야 한다. `escalate`와 `bind` 같은 별도 권한이 없으면, 자기가 갖지 않은 권한을 Role에 담거나 남에게 줄 수 없다.

### 4.3 Role과 Binding 예시

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: dev
  name: pod-reader
rules:
- apiGroups: [""]        # core 그룹
  resources: ["pods", "pods/log"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list"]
```

```yaml
# 이름을 찍어 그 오브젝트만
rules:
- apiGroups: [""]
  resources: ["configmaps"]
  verbs: ["get", "update"]
  resourceNames: ["app-config"]
```

`resourceNames`는 요청에 대상의 이름이 있어야 맞춰 볼 수 있다. 최상위 리소스의 create는 만들 오브젝트의 이름이 인가 시점에 정해져 있지 않을 수 있고, deletecollection은 여럿을 대상으로 하므로 이름으로 좁힐 수 없다. `pods/exec`, `serviceaccounts/token`처럼 요청 경로에 대상의 이름이 있는 서브리소스의 create는 이름으로 좁힐 수 있다. list와 watch는 클라이언트가 `metadata.name` 필드 셀렉터로 그 이름을 지정한 요청일 때만 허용된다.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: dev
subjects:
- kind: User
  name: jane
  apiGroup: rbac.authorization.k8s.io
- kind: Group
  name: developers
  apiGroup: rbac.authorization.k8s.io
- kind: ServiceAccount
  name: app
  namespace: dev
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: node-reader
rules:
- apiGroups: [""]
  resources: ["nodes"]
  verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: read-nodes
subjects:
- kind: Group
  name: developers
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: node-reader
  apiGroup: rbac.authorization.k8s.io
```

2.3의 인증서가 여기서 만난다. `CN=jane`은 `kind: User`, `name: jane`에, `O=developers`는 `kind: Group`, `name: developers`에 붙는다. ServiceAccount는 사용자 이름 `system:serviceaccount:<네임스페이스>:<이름>`과 그룹 `system:serviceaccounts`, `system:serviceaccounts:<네임스페이스>`로 나타나므로, 한 네임스페이스의 모든 ServiceAccount에 권한을 주려면 뒤의 그룹을 주체로 쓴다. RoleBinding의 ServiceAccount 주체에 `namespace`를 적는 것은 다른 네임스페이스의 ServiceAccount에도 이 네임스페이스의 권한을 줄 수 있기 때문이다.

### 4.4 기본 ClusterRole

| ClusterRole | 주는 것 | 왜 |
|:-----------|:-------|:---|
| cluster-admin | 모든 리소스에 모든 동사 | 기본 ClusterRoleBinding이 `system:masters` 그룹에 이것을 준다. RoleBinding으로 주면 그 네임스페이스 안의 모든 권한이 된다 |
| admin | 네임스페이스 안의 워크로드와 설정 리소스 읽기와 쓰기, Role과 RoleBinding 포함. ResourceQuota와 네임스페이스 자체는 쓰지 못한다 | 네임스페이스의 관리자. 자기 권한 안에서 남에게 권한을 나눠 줄 수 있다 |
| edit | 네임스페이스 안의 워크로드와 설정 리소스 읽기와 쓰기. Role과 RoleBinding은 보지도 고치지도 못한다 | 권한을 나눠 주지는 못한다. 다만 Secret을 읽고 그 네임스페이스의 어떤 ServiceAccount로든 파드를 띄울 수 있어, 그 ServiceAccount들의 API 권한을 얻을 수 있다 |
| view | 네임스페이스 안의 워크로드와 설정 리소스 읽기. Secret, Role, RoleBinding은 제외 | Secret을 읽으면 ServiceAccount 자격 증명에 닿을 수 있어 읽기 전용에서도 뺀다 |

세 역할은 정해 둔 리소스 목록에 대한 권한이고, 모두 **집계(aggregated) ClusterRole**이다. 레이블 `rbac.authorization.k8s.io/aggregate-to-edit: "true"`처럼 집계 레이블이 붙은 ClusterRole의 규칙을 컨트롤러가 모아 넣는다. 집계는 view에서 edit로, edit에서 admin으로 이어져, `aggregate-to-view`를 단 규칙은 세 역할 모두에, `aggregate-to-edit`는 edit와 admin에, `aggregate-to-admin`은 admin에만 들어간다. CRD로 새 리소스를 더한 쪽은 이 레이블로 그 리소스의 권한을 기본 역할에 얹는다.

### 4.5 권한 확인

```bash
kubectl auth can-i list pods -n dev \
  --as=system:serviceaccount:dev:app
```

`kubectl auth can-i`는 "이 주체가 이 동작을 해도 되나"를 API 서버에 묻는다. 자기 권한은 SelfSubjectAccessReview로, `--as`로 다른 주체를 지정하면 그 주체로 행세(impersonation)해 묻는다. 행세하려면 `impersonate` 권한이 있어야 한다. 파드 안의 프로그램이 API 서버에서 403을 받을 때 같은 동작을 그 파드의 ServiceAccount로 물으면, 그 동작이 인가에서 허용되는지 알 수 있다. 인가가 허용되어도 실제 요청은 어드미션에서 거절될 수 있다. 가진 권한의 목록(`--list`)은 SelfSubjectRulesReview로 묻는데, 웹훅 같은 다른 인가 모드의 규칙은 그 목록에 다 나오지 않을 수 있다.

{{< callout type="warning" >}}
**다른 권한으로 이어지는 권한.** 리소스 자리의 와일드카드(`*`)는 그 API 그룹에 나중에 더해지는 리소스까지, 동사 자리의 와일드카드는 나중에 생기는 동사까지 허용한다. 그리고 그 자체로 다른 권한을 얻는 길이 되는 권한이 있다. 네임스페이스에서 파드를 만들 수 있으면 그 네임스페이스의 어떤 ServiceAccount든 파드에 붙일 수 있어 그 계정들의 권한을 모두 쓸 수 있고, Secret을 파드에 마운트해 읽을 수도 있다. Secret을 읽을 수 있으면 그 안의 자격 증명을 얻는다. ServiceAccount의 토큰을 발급받을 수 있으면(`serviceaccounts/token`의 create) 그 계정이 된다. `escalate`, `bind`, `impersonate`, CSR 승인과 signer 권한, 노드의 kubelet API로 가는 `nodes/proxy`도 같은 부류다. 이런 권한으로 얻는 것은 닿을 수 있는 주체와 리소스의 권한만큼이고, 그 안에 관리자의 자격 증명이 있으면 관리자 권한이 된다.
{{< /callout >}}

---

## 5. ServiceAccount

### 5.1 개념

```text
 파드의 컨테이너
  /var/run/secrets/kubernetes.io/
    serviceaccount/
     ├ token      서명된 JWT
     ├ ca.crt     API 서버 검증용
     └ namespace  파드의 네임스페이스
  │  Authorization: Bearer 토큰
  ▼
 API 서버: 서명 검증, 그다음 인가
```

파드 안의 프로그램이 API 서버에 말할 때 기본으로 받는 자격 증명은 ServiceAccount 토큰이다. 파드의 `serviceAccountName`이 가리키는 ServiceAccount가 그 신원이 되고(적지 않으면 그 네임스페이스의 `default`), kubelet이 그 계정의 토큰을 파일로 넣어 준다. 토큰은 내민 쪽을 그 계정으로 인증할 뿐 어느 파드가 보냈는지를 증명하지는 않아서, 토큰을 손에 넣은 다른 프로그램도 같은 계정이 된다. 파드 안의 프로그램은 그 토큰을 `Authorization: Bearer` 헤더에 실어 API 서버에 말한다. 토큰은 API 서버가 서명 키로 서명한 JWT이고, API 서버는 짝이 되는 공개키로 검증한다. kubeadm 구성에서는 그 키가 `sa.key`, `sa.pub`이다. 2.3의 인증서와 같은 구조로, 서명자가 클러스터 CA에서 API 서버로 바뀐 것이다.

| ServiceAccount 어드미션 플러그인이 파드를 만들 때 하는 일 | 왜 |
|:----------------------------------------------|:---|
| `serviceAccountName`이 없으면 `default`를 채운다 | 파드마다 어느 계정의 권한으로 API에 말할지가 정해진다 |
| 자동 마운트가 꺼져 있지 않으면 토큰, `ca.crt`, `namespace`를 담은 projected 볼륨(`kube-api-access-`로 시작하는 이름)을 붙인다 | 프로그램은 파일만 읽으면 된다. 토큰은 kubelet이 TokenRequest API로 받고, `ca.crt`는 네임스페이스마다 있는 ConfigMap `kube-root-ca.crt`에서, `namespace`는 downward API에서 온다 |
| 파드에 `imagePullSecrets`가 없으면 ServiceAccount의 `imagePullSecrets`를 복사한다 | 파드마다 레지스트리 자격 증명을 적지 않아도 된다(8.2) |
| 파드가 가리킨 ServiceAccount가 있는지 확인한다 | 없는 계정으로 파드를 만들 수 없다 |

### 5.2 토큰의 구조

토큰은 `헤더.페이로드.서명` 세 부분을 점으로 이은 JWT다. 페이로드는 base64url로 인코딩한 JSON이라 파드 안에서 그대로 읽을 수 있다.

| 클레임 | 값 (예) | 왜 |
|:------|:-------|:---|
| `iss` | `https://kubernetes.default.svc.cluster.local` | 발급자. API 서버의 `--service-account-issuer` 값이고, 외부 시스템은 이 주소의 발견 문서에서 공개키를 찾을 수 있다 |
| `sub` | `system:serviceaccount:dev:app` | RBAC이 보는 사용자 이름 |
| `aud` | `["https://kubernetes.default.svc.cluster.local"]` | 이 토큰을 받아 줄 대상. 받는 쪽은 자기가 허용하는 대상이 `aud`에 들어 있는지 확인한다 |
| `exp`, `iat`, `nbf` | 만료 시각, 발급 시각, 유효 시작 | 만료가 있어 새어 나가도 쓸 수 있는 기간이 정해진다 |
| `kubernetes.io` | 네임스페이스, ServiceAccount의 이름과 UID, 묶인 파드의 이름과 UID. 파드가 배정된 노드의 이름과 UID가 함께 담길 수 있다 | 파드에 묶인 토큰이다. API 서버는 검증할 때 그 파드가 남아 있는지 확인하고, 노드 정보는 확인하지 않는다 |

kubelet이 파드에 넣는 기본 토큰은 한 시간 남짓의 수명을 요청하고, kubelet은 TokenRequest 응답으로 받은 유효 기간의 80%가 지나거나 발급된 지 24시간이 지나면 새 토큰으로 바꿔 넣는다. API 서버의 `--service-account-extend-token-expiration`이 켜져 있으면(기본값) 어드미션이 넣은 이 토큰의 JWT 안 만료는 최대 1년으로 늘어나지만, kubelet이 바꿔 넣는 주기는 그대로다. 원래 만료를 넘겨 쓰인 토큰은 `kubernetes.io`의 `warnafter` 시각으로 가려 낼 수 있다. 토큰 파일이 바뀌어도 처음 읽은 토큰을 계속 쓰는 프로그램이 곧바로 끊기지 않게 하는 장치다.

페이로드는 읽히지만 고칠 수는 없다. 네임스페이스 한 글자를 바꾸면 서명 검증이 실패한다. 서명이 헤더와 페이로드 전체에 대해 만들어지기 때문이고, 2.3에서 인증서의 이름 한 글자를 고친 경우와 같은 이유다. 대신 토큰을 그대로 손에 넣은 사람은 만료되거나 묶인 파드가 지워질 때까지 그 계정으로 행동할 수 있다. 외부 시스템은 API 서버의 TokenReview에 검증을 맡기거나, 발급자의 공개키로 서명과 발급자, 대상, 유효 기간을 직접 확인할 수 있다. 직접 확인하면 묶인 파드나 ServiceAccount가 지워졌는지는 알 수 없다.

### 5.3 생성과 사용

`kubectl create token app --duration=1h`는 TokenRequest API로 ServiceAccount `app`의 토큰을 발급받는다. 토큰은 API 서버에 저장되지 않고 응답으로만 돌아오며, 만료가 있다. 파드에 붙일 ServiceAccount는 파드의 `serviceAccountName`으로 고른다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app
  namespace: dev
spec:
  serviceAccountName: app
  containers:
  - name: app
    image: example/web:1.0
```

### 5.4 자동 마운트 비활성화

```yaml
# API 서버에 말할 일이 없는 파드
spec:
  automountServiceAccountToken: false
  containers:
  - name: web
    image: example/web:1.0
```

같은 필드를 ServiceAccount 오브젝트에 두면 그 계정을 쓰는 파드 모두에 적용되고, 둘 다 있으면 파드의 값이 앞선다. 이 필드는 기본 토큰의 자동 마운트만 끈다. 파드에 직접 적은 projected 토큰 볼륨은 그대로 들어간다.

### 5.5 TokenRequest API와 Projected 토큰

| 토큰 | 만료 | 대상(aud) | 묶임 | 왜 |
|:-----|:----|:---------|:----|:---|
| Secret에 담긴 토큰(`kubernetes.io/service-account-token` 타입) | 없음 | 지정 없음 | ServiceAccount에만 | 새어 나가면 Secret이나 계정을 지울 때까지 유효하다. ServiceAccount를 만들 때 이 Secret이 자동으로 생기지는 않는다. 이 타입의 Secret에 `kubernetes.io/service-account.name` 어노테이션으로 같은 네임스페이스의 ServiceAccount를 지정하면 컨트롤 플레인이 그 계정의 토큰을 채운다. 컨트롤 플레인이 ServiceAccount에 맞춰 자동으로 만든 토큰 Secret이 남아 있으면, 파드에 마운트되지 않고 기본 설정에서 1년 동안 쓰이지 않은 것에 레이블 `kubernetes.io/legacy-token-invalid-since`를 붙여 무효로 만들고, 다시 같은 기간 쓰이지 않으면 지운다 |
| TokenRequest로 받은 토큰 | 있음. projected 볼륨의 토큰은 kubelet이 만료 전에 바꿔 넣는다 | 지정할 수 있다 | ServiceAccount에 속하고, 파드나 노드나 Secret에 더 묶을 수 있다. projected 볼륨의 토큰은 그 파드에 묶인다 | 묶인 오브젝트가 없어지면 API 서버가 받아들이지 않는다. 지워지는 중인 파드는 `deletionTimestamp`에서 60초가 지나면 받아들이지 않는다 |

기본 자동 마운트에서 파드는 토큰을 Secret에서 읽지 않고, kubelet이 TokenRequest API로 받아 projected 볼륨에 쓴다. 만료와 대상을 직접 정하려면 그 볼륨을 손으로 적는다.

```yaml
# 만료와 대상을 직접 정한 토큰
spec:
  serviceAccountName: app
  containers:
  - name: app
    image: example/web:1.0
    volumeMounts:
    - name: token
      mountPath: /var/run/secrets/tokens
  volumes:
  - name: token
    projected:
      sources:
      - serviceAccountToken:
          path: api-token
          expirationSeconds: 3600
          audience: api.example.com
```

이 토큰의 대상(`aud`)은 `api.example.com`이다. 대상은 주소가 아니라 토큰을 받는 쪽이 자기 것으로 받아들이도록 정해 둔 식별자다. API 서버가 받아들이는 대상 목록에 이 값이 없으면 쿠버네티스 API 인증에는 쓸 수 없고, 이 대상을 자기 것으로 확인하는 서비스가 받아 준다. 서비스마다 서로 다른 대상을 쓰고 받는 쪽이 이를 확인하면, 한 서비스에 보낸 토큰을 다른 서비스에 그대로 쓸 수 없다. 자동 마운트를 끄지 않았다면 API 서버용 기본 토큰도 따로 들어간다.

### 5.6 완전한 예제: 파드 리더

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app
  namespace: dev
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-viewer
  namespace: dev
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: app-reads-pods
  namespace: dev
subjects:
- kind: ServiceAccount
  name: app
  namespace: dev
roleRef:
  kind: Role
  name: pod-viewer
  apiGroup: rbac.authorization.k8s.io
```

이 바인딩으로 ServiceAccount `app`에는 dev 네임스페이스의 파드를 get, list, watch할 권한이 더해진다. 이 바인딩 자체는 그 밖의 권한을 주지 않는다. 세 오브젝트가 각각 신원, 권한 규칙, 그 둘의 연결을 맡는다.

{{< callout type="warning" >}}
**default ServiceAccount를 함께 쓰면 권한이 나뉘지 않는다.** 네임스페이스의 파드가 모두 `default`를 쓰면, 그 계정에 준 권한은 그 네임스페이스의 모든 파드가 갖는다. 워크로드마다 ServiceAccount를 나누면 서로 다른 API 권한을 줄 수 있고, API 서버에 말할 일이 없는 파드는 `automountServiceAccountToken: false`로 기본 토큰을 자동으로 넣지 않을 수 있다.
{{< /callout >}}

---

## 6. Network Policy

### 6.1 기본 동작

```text
 정책 없음: 서로 모두 통한다
  A ◀──▶ B ◀──▶ C

 B에 ingress 정책 (from: A, 5432)
  A ───▶ B      C
  A에서만 TCP 5432로 들어온다
```

쿠버네티스의 기본 네트워크에서는 따로 막지 않는 한 모든 파드가 모든 파드와 통한다. NetworkPolicy는 `podSelector`로 고른 파드에 적용되고, 어떤 정책이 한 방향(ingress나 egress)으로 그 파드를 고르면 그 파드는 그 방향에서 격리되어 **정책들에 적힌 트래픽만** 주고받는다. 셋째 원리의 둘째 조각이다.

| 규칙 | 뜻 | 왜 |
|:-----|:--|:---|
| 고르지 않은 방향은 격리되지 않는다 | 한 방향에서 어떤 정책에도 선택되지 않은 파드는 그 방향에서 제한을 받지 않는다. 연결 상대의 정책은 따로 적용된다 | 기본이 열려 있어서, 막으려면 그 파드를 그 방향으로 고르는 정책이 있어야 한다 |
| 정책은 합집합이다 | 한 파드를 고르는 정책이 여럿이면 허용 규칙을 모두 더한다. 순서는 없다 | 거부 규칙이 없으니 정책끼리 부딪히지 않는다 |
| 양쪽이 다 허용해야 통한다 | 보내는 파드가 egress에서 격리돼 있으면 egress 정책이, 받는 파드가 ingress에서 격리돼 있으면 ingress 정책이 그 연결을 허용해야 한다 | 한쪽만 막아도 연결이 맺어지지 않는다 |
| 응답은 따로 허용하지 않아도 된다 | 허용된 연결의 응답 패킷은 반대 방향 규칙과 상관없이 오간다 | 정책은 연결 단위로 적용된다 |
| 막을 수 없는 트래픽이 있다 | 파드가 자기 자신에게 가는 트래픽, 파드가 도는 노드와 오가는 트래픽은 정책과 상관없이 허용된다 | kubelet의 프로브가 노드에서 파드로 온다 |

### 6.2 기본 구조

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-policy
  namespace: prod
spec:
  podSelector:
    matchLabels:
      role: db
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          role: api
    ports:
    - protocol: TCP
      port: 5432
  egress:
  - to:
    - ipBlock:
        cidr: 192.0.2.0/24
    ports:
    - protocol: TCP
      port: 8000
      endPort: 8100
```

이 정책은 prod 네임스페이스의 `role: db` 파드를 두 방향 모두에서 격리한다. 같은 네임스페이스의 `role: api` 파드가 TCP 5432로 들어오는 연결과, 192.0.2.0/24의 TCP 8000에서 8100으로 나가는 연결만 허용된다.

| 필드 | 뜻 | 왜 |
|:-----|:--|:---|
| `podSelector` | 정책이 적용되는 파드. 레이블 셀렉터다 | `{}`면 그 네임스페이스의 모든 파드를 고른다 |
| `policyTypes` | Ingress, Egress 가운데 이 정책이 다루는 방향 | 적은 방향만 격리한다. 생략하면 Ingress가 들어가고, egress 규칙이 있으면 Egress도 들어간다 |
| `ingress.from`, `egress.to` | 허용할 상대 | podSelector, namespaceSelector, ipBlock으로 적는다. 비워 두면 모든 상대다 |
| `ports` | 포트와 프로토콜(TCP, UDP, SCTP). `endPort`로 범위 | 적지 않으면 모든 포트다 |

### 6.3 Selector 유형

| 셀렉터 | 고르는 것 | 왜 |
|:------|:--------|:---|
| `podSelector` | 정책과 같은 네임스페이스의 파드 | 네임스페이스를 적지 않으면 정책의 네임스페이스다 |
| `namespaceSelector` | 고른 네임스페이스의 모든 파드 | 네임스페이스의 레이블로 고른다. 레이블 `kubernetes.io/metadata.name`이 자동으로 붙어 있어 이름으로도 고를 수 있다 |
| 둘을 한 항목에 | 고른 네임스페이스에서 고른 파드 | 한 항목(`-` 하나) 안의 두 셀렉터는 AND, 항목 둘은 OR다. YAML의 `-` 하나가 뜻을 바꾼다 |
| `ipBlock` | CIDR. `except`로 일부를 뺀다 | 클러스터 밖의 상대를 위한 것이다. 파드 IP는 바뀔 수 있지만 셀렉터는 레이블로 파드를 고른다 |

### 6.4 AND vs OR

```yaml
# AND: 한 항목 안에 둘
ingress:
- from:
  - podSelector:
      matchLabels:
        app: api
    namespaceSelector:
      matchLabels:
        env: prod
---
# OR: 항목 둘
ingress:
- from:
  - podSelector:
      matchLabels:
        app: api
  - ipBlock:
      cidr: 192.0.2.10/32
```

위의 것은 "`env: prod` 레이블이 붙은 네임스페이스의 `app: api` 파드"만 허용한다. 아래의 것은 "정책과 같은 네임스페이스의 `app: api` 파드", 또는 "192.0.2.10에서 오는 트래픽"을 허용한다.

### 6.5 Default Deny

```yaml
# 두 방향 기본 차단
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: prod
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```

모든 파드를 고르고 `policyTypes`에 Ingress와 Egress를 모두 적은 뒤 허용 규칙을 하나도 적지 않으면 두 방향의 기본 차단(default deny) 정책이 된다. 6.1의 자기 자신과 노드 트래픽은 여기서도 막히지 않는다. 정책은 합집합이므로, 이 위에 6.2의 정책을 더하면 db 파드의 ingress와 egress에 그 정책이 적은 허용이 생긴다. api 파드도 이 정책 아래에서 egress가 막혀 있으므로, api에서 db로 가는 연결이 되려면 api 파드의 egress에 TCP 5432를 허용하는 정책도 있어야 한다. 양쪽이 다 허용해야 통한다는 6.1의 규칙이다. 클러스터 DNS 서버 파드로 질의하는 구성에서는 egress 기본 차단으로 DNS 질의도 막혀 이름이 풀리지 않는다. 이름을 풀려면 그쪽으로 가는 UDP와 TCP 53을 허용하는 egress 규칙이 있어야 한다.

### 6.6 정책을 집행하는 쪽

| 항목 | 내용 | 왜 |
|:-----|:----|:---|
| 집행 주체 | 정책을 지원하는 네트워크 플러그인, 또는 따로 둔 정책 구현 | NetworkPolicy 오브젝트는 API 서버에 저장될 뿐이다. 노드의 패킷 필터 규칙으로 바꾸는 쪽이 따로 있다 |
| 지원하지 않는 구현 | 정책 오브젝트는 만들어지지만 아무 트래픽도 막지 않는다 | API 서버는 집행하는 쪽이 있는지 확인하지 않는다 |
| 다루는 계층 | IP 주소, 포트, 프로토콜(L3, L4) | HTTP 경로 같은 L7 조건은 NetworkPolicy API 밖이다 |
| 반영 시점 | 새 정책이 적용되기까지 시간이 걸릴 수 있다 | 집행하는 쪽이 오브젝트를 읽어 규칙을 다시 써야 한다. 그 전에 시작한 파드는 잠깐 보호받지 못할 수 있다 |

{{< callout type="warning" >}}
**정책은 네트워크 플러그인이 집행한다.** 정책을 지원하지 않는 구현에서는 NetworkPolicy가 오브젝트로는 멀쩡히 있으면서 아무것도 막지 않는다. NetworkPolicy 오브젝트가 있다는 사실만으로는 트래픽이 막히는지 알 수 없다.
{{< /callout >}}

---

## 7. Pod Security Standards

### 7.1 SecurityContext

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-pod
spec:
  securityContext:     # 파드 수준
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: app
    image: example/web:1.0
    securityContext:   # 컨테이너 수준
      runAsNonRoot: true
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
```

| 필드 | 뜻 | 왜 |
|:-----|:--|:---|
| `runAsUser`, `runAsGroup` | 프로세스의 UID, GID | 사용자 네임스페이스를 쓰지 않으면 컨테이너 안의 UID 0은 호스트에서도 UID 0이다. 호스트의 파일이나 장치에 닿는 길이 열리면 이 차이가 커진다 |
| `runAsNonRoot` | true면 kubelet이 컨테이너가 UID 0으로 돌지 않는지 확인하고, 확인할 수 없어도(이미지가 사용자를 숫자가 아닌 이름으로만 적은 경우) 띄우지 않는다 | 이미지가 root로 돌게 만들어졌으면 막는다. `runAsUser`로 다른 UID를 주면 돈다 |
| `allowPrivilegeEscalation` | false면 setuid 실행 파일 등으로 부모보다 높은 권한을 얻지 못한다 | 프로세스에 `no_new_privs`를 건다. 적지 않으면 막히지 않고, `privileged` 컨테이너나 `CAP_SYS_ADMIN`이 있는 컨테이너에서는 이 제한이 성립하지 않는다 |
| `readOnlyRootFilesystem` | 컨테이너의 루트 파일 시스템을 읽기 전용으로 | 이미지에 든 실행 파일과 설정을 바꿔치지 못한다. 루트 파일 시스템이 읽기 전용이어도 `emptyDir`처럼 쓰기를 허용한 볼륨에는 파일을 쓸 수 있다 |
| `capabilities` | 리눅스 capability를 빼고 더하기 | 리눅스는 root의 특권을 capability라는 조각으로 나눈다. `drop: ["ALL"]`은 런타임이 기본으로 주는 capability를 모두 빼고, `add`는 적은 것을 더한다. 더한 capability가 비root 프로세스에서 효력을 갖는지는 런타임과 실행 파일의 설정에 달렸다 |
| `privileged` | 호스트의 장치에 접근하고 모든 capability를 갖는 컨테이너 | 모든 capability를 주고 호스트 장치 접근을 허용하며, seccomp와 AppArmor 같은 보안 제한을 풀어 버린다. 호스트 네임스페이스 공유는 따로 정하는 필드다. 노드를 직접 다루는 구성 요소를 위한 것이다 |
| `fsGroup` | 볼륨 파일의 그룹 소유와 프로세스의 보조 그룹 | 프로세스의 보조 그룹에 그 GID를 더하고, 소유권 변경을 지원하는 볼륨에서는 그 GID에 맞춰 그룹 소유와 접근 권한도 조정해, 비root 프로세스가 볼륨에 쓸 수 있게 한다. 파드 수준에만 있다 |
| `seccompProfile` | 시스템 콜을 거르는 프로파일 | 프로파일은 시스템 콜과 그 인자에 따라 허용, 오류 반환 같은 동작을 정한다. `RuntimeDefault`는 런타임의 기본 프로파일, `Localhost`는 노드에 둔 프로파일을 쓰고, `Unconfined`는 거르지 않는다 |
| `appArmorProfile`, `seLinuxOptions` | 리눅스 보안 모듈의 프로파일과 레이블 | 파일과 네트워크 접근 같은 것을 커널의 강제 접근 통제로 한 번 더 제한한다 |
| `hostUsers: false` | 파드를 사용자 네임스페이스에서 돌린다 | 컨테이너의 UID 0을 호스트의 권한 없는 UID로 매핑한다. 노드의 커널과 런타임이 지원해야 한다. 파드 spec의 필드다 |

두 수준에 모두 있는 필드(`runAsUser`, `runAsGroup`, `runAsNonRoot`, `seccompProfile`, `seLinuxOptions`, `appArmorProfile`)는 파드 수준의 값이 기본이 되고 컨테이너 수준의 값이 덮어쓴다. `fsGroup`처럼 파드 수준에만 있는 필드와 `capabilities`, `readOnlyRootFilesystem`, `allowPrivilegeEscalation`, `privileged`처럼 컨테이너 수준에만 있는 필드도 있다. 컨테이너는 격리된 프로세스이지 가상 머신이 아니다. 노드와 같은 커널을 쓰므로, 이 필드들이 정하는 커널 권한이 컨테이너가 할 수 있는 일의 범위가 된다. 셋째 원리의 셋째 조각이다. capability를 모두 빼고 필요한 것만 더하면, 컨테이너가 갖는 리눅스 특권도 허용 목록으로 적는 셈이 된다.

### 7.2 세 프로파일

아래는 사용자 네임스페이스를 쓰지 않는 리눅스 파드 기준이다.

| 프로파일 | 막는 것 | 왜 |
|:-------|:-------|:---|
| privileged | 제한 없음 | 노드를 직접 다뤄야 하는 시스템 구성 요소(네트워크 플러그인, 스토리지 드라이버, 노드 에이전트)를 위한 것이다 |
| baseline | 호스트 네임스페이스 공유(`hostNetwork`, `hostPID`, `hostIPC`), privileged 컨테이너, 허용 목록 밖의 capability 추가, hostPath 볼륨, hostPort, 프로브와 라이프사이클 훅의 `host` 필드, AppArmor를 `Unconfined`로 두기, 허용하지 않는 SELinux 값, 기본이 아닌 procMount, seccomp를 `Unconfined`로 명시하기, 안전 목록 밖의 sysctl | 알려진 권한 상승 경로만 막는다. 컨테이너가 노드의 자원에 직접 닿는 길을 끊는다 |
| restricted | baseline에 더해 `runAsNonRoot: true`와 UID 0 금지, `allowPrivilegeEscalation: false`, `capabilities.drop`에 `ALL`(더할 수 있는 것은 `NET_BIND_SERVICE`만), seccomp를 `RuntimeDefault`나 `Localhost`로 명시, 볼륨은 configMap, secret, emptyDir, projected, downwardAPI, persistentVolumeClaim, ephemeral, csi만 | 파드를 단단하게 만드는 쪽의 기준이다. 7.1의 파드가 이 기준을 통과한다 |

baseline은 seccomp를 `Unconfined`로 명시한 파드를 거절하지만 적지 않은 파드는 받아들이고, restricted는 `RuntimeDefault`나 `Localhost`를 명시하지 않은 파드를 거절한다. 적지 않았을 때 필터가 걸리는지는 kubelet 설정(`seccompDefault`)에 달렸고, 이 설정이 꺼져 있으면 필터 없이 돈다. 그래서 baseline은 seccomp를 명시적으로 푸는 것만 막을 뿐, 필터가 걸린다고 보장하지는 않는다.

### 7.3 Pod Security Admission

Pod Security Admission은 1.1의 세 번째 문에 있는 내장 어드미션 플러그인이고, 네임스페이스의 레이블로 7.2의 세 프로파일을 건다.

| 모드 | 위반한 파드에 | 왜 셋인가 |
|:-----|:-----------|:--------|
| enforce | 거절한다 | 실제로 막는 모드다. 파드 오브젝트에만 적용된다 |
| audit | 거절하지 않고 감사 이벤트에 위반을 주석으로 남긴다 | 무엇이 걸릴지를 기록으로 본다 |
| warn | 거절하지 않고 요청한 쪽에 경고를 돌려준다 | 요청한 사람이 바로 본다. audit과 warn은 Deployment 같은 워크로드 오브젝트의 파드 템플릿에도 적용된다 |

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: prod
  labels:
    pod-security.kubernetes.io/enforce:
      baseline
    pod-security.kubernetes.io/warn:
      restricted
```

| 레이블 | 값 | 왜 |
|:------|:--|:---|
| `pod-security.kubernetes.io/<모드>` | privileged, baseline, restricted | 모드마다 따로 기준을 정한다. 위 예는 baseline을 어기면 거절하고, baseline은 통과하지만 restricted를 어기면 경고한다 |
| `pod-security.kubernetes.io/<모드>-version` | `latest` 또는 특정 마이너 버전 | 프로파일의 정의는 쿠버네티스 버전에 따라 조금씩 바뀐다. 버전을 고정하면 클러스터를 올려도 그 정의대로 평가한다 |

enforce는 파드를 만들거나 바꾸는 요청에 적용되고, 이미 돌고 있는 파드를 멈추지 않는다. 네임스페이스의 enforce 레이블을 바꾸는 요청에는 API 서버가 그 네임스페이스에서 돌고 있는 파드를 새 기준으로 평가해 위반하는 파드를 경고로 알려 준다. 면제는 사용자 이름, RuntimeClass, 네임스페이스 단위로 어드미션 설정 파일에 적는다. 파드를 직접 만드는 컨트롤러의 ServiceAccount를 면제하면, 그 컨트롤러가 파드를 만들게 할 워크로드 오브젝트를 만들 수 있는 사용자도 그 파드의 검사를 피해 간다. 파드 생성 요청을 보내는 주체가 컨트롤러이기 때문이다.

---

## 8. 이미지 보안

### 8.1 이미지 이름과 태그

```text
레지스트리/경로/이름:태그
레지스트리/경로/이름@다이제스트

registry.example.com/team/web:1.0
registry.example.com/team/web
  @sha256:<64자리 16진수>
```

| 수단 | 하는 일 | 왜 |
|:-----|:------|:---|
| 레지스트리를 이름에 적기 | 이미지를 어디서 받는지 매니페스트에 드러난다 | 레지스트리를 적지 않으면 런타임에 설정된 기본 레지스트리가 붙는다. 매니페스트만 봐서는 출처를 알 수 없다 |
| 태그 대신 다이제스트(`@sha256:`) | 이미지 내용의 해시로 가리킨다 | 태그는 레지스트리에서 다른 이미지로 옮겨 붙일 수 있고, 다이제스트는 내용이 바뀌면 값이 바뀐다 |
| 받을 수 있는 레지스트리를 정책으로 제한 | 어드미션 정책이 이미지 이름의 레지스트리 부분을 검사한다 | 누구나 올릴 수 있는 저장소의 이미지가 그대로 도는 것을 막는다 |

태그도 다이제스트도 적지 않으면 `latest`가 붙는다. `imagePullPolicy`를 적지 않으면 오브젝트를 만들 때 기본값이 정해지는데, 태그가 `latest`이거나 태그와 다이제스트가 모두 없으면 `Always`, 그 밖에는 `IfNotPresent`다. 이 값은 그 뒤 이미지 이름을 바꿔도 다시 계산되지 않는다. 같은 태그가 다른 이미지로 옮겨 붙으면 `IfNotPresent`인 노드는 이미 받아 둔 이전 내용을 그대로 쓰므로, 노드마다 다른 이미지가 돌 수 있다. 다이제스트로 가리키면 그런 일이 없다.

### 8.2 프라이빗 레지스트리 (ImagePullSecrets)

```yaml
spec:
  imagePullSecrets:
  - name: regcred
  containers:
  - name: app
    image: registry.example.com/web:1.0
```

`regcred`는 레지스트리 자격 증명을 담은 `kubernetes.io/dockerconfigjson` 타입의 Secret이고, 파드와 같은 네임스페이스에 있어야 한다. kubelet은 이미지를 받을 때 이 자격 증명을 런타임에 넘긴다. 파드마다 적는 대신 ServiceAccount의 `imagePullSecrets`에 두면 5.1의 어드미션 플러그인이 그 계정을 쓰는 파드에 복사해 준다. 노드 단위로 자격 증명을 받아 오는 kubelet의 자격 증명 공급자 플러그인도 있다.

노드에 받은 이미지는 캐시에 남아 다른 파드가 다시 쓸 수 있다. 자격 증명이 있어야 받을 수 있는 이미지를 다른 파드가 자격 증명 없이 `IfNotPresent`로 그대로 쓰는 일을 막으려고, kubelet은 노드에 이미 있는 이미지라도 그 파드의 자격 증명으로 받을 수 있는지 확인할 수 있다(기능 게이트 `KubeletEnsureSecretPulledImages`).

### 8.3 서명과 스캔

| 수단 | 하는 일 | 왜 |
|:-----|:------|:---|
| 서명 | 이미지 다이제스트에 서명하고, 어드미션 단계에서 신뢰하는 키로 검증한다 | 신뢰하는 키로 서명을 검증한 다이제스트만 허용하면, 레지스트리의 태그가 바뀌어도 검증하지 않은 이미지가 돌지 않는다. 쿠버네티스에 내장된 기능이 아니라 어드미션 웹훅이나 정책 엔진이 검증한다 |
| 취약점 검사 | 이미지 안의 패키지 목록을 알려진 취약점 목록과 대조해 보고한다 | 검사 결과를 빌드나 어드미션의 허용 조건으로 쓸 수 있다. 취약점 목록은 늘어나므로, 검사를 통과해 돌고 있는 이미지도 새로 알려진 취약점에 해당할 수 있다 |
| 구성 목록(SBOM) | 이미지에 든 패키지와 버전을 목록으로 남긴다 | 새 취약점이 알려졌을 때 어느 이미지가 해당하는지 이미지를 다시 열어 보지 않고 찾는다 |
| 최소 이미지 | 프로그램 실행에 필요한 구성 요소만 남긴 이미지. 셸과 패키지 관리자를 빼는 것이 한 예다 | 취약점이 들어 있을 패키지도, 들어온 뒤 쓸 도구도 줄인다. `readOnlyRootFilesystem`과 짝이다 |

다이제스트는 이미지 내용을 식별하고, 서명은 신뢰하는 키의 주인이 그 다이제스트에 서명했음을 증명한다. 서명이 이미지가 안전하다는 것까지 증명하지는 않는다. 서명을 다이제스트에 대해 하는 이유는 태그가 다른 이미지로 옮겨 붙을 수 있어서다. 같은 이유로 어드미션에서 검증한 이미지와 노드가 실제로 받는 이미지가 같으려면 두 단계가 같은 다이제스트를 가리켜야 한다. 태그로 검증하고 태그로 받으면 그 사이에 태그가 옮겨 붙을 수 있다.

### 8.4 Secret과 etcd 암호화

Secret의 `data` 필드에 쓰는 base64는 바이너리를 YAML과 JSON에 담기 위한 인코딩이지 보호가 아니다. 디코딩 한 번으로 원문이 나온다. Secret을 get이나 list로 읽을 수 있는 주체는 값을 모두 본 것이고, Secret을 직접 읽는 권한이 없어도 그 Secret을 마운트하는 파드를 만들 수 있으면 값에 닿는다. 저장 암호화를 쓰지 않으면 etcd의 파일과 스냅샷에서도 값이 그대로 읽힌다. 그래서 Secret의 보호는 두 곳에서 온다. 하나는 API를 거치는 접근의 통제로, 4절의 RBAC로 secrets의 get, list, watch를 가진 주체와 그 Secret을 마운트하는 파드를 만들 수 있는 주체를 좁히는 것이다. 다른 하나는 etcd에 쓰일 때 암호화하는 것으로, etcd의 파일이나 스냅샷을 읽어도 복호화 키 없이는 Secret의 원문을 얻을 수 없게 한다.

| 제공자 | 방식 | 왜 |
|:------|:----|:---|
| `identity` | 암호화하지 않는다 | 아무것도 설정하지 않았을 때의 동작이다 |
| `aescbc` | API 서버의 설정 파일에 든 키로 AES-CBC 암호화 | 키가 API 서버 노드에 있다. CBC 모드는 패딩 오라클 공격에 약해 강도가 낮다 |
| `aesgcm` | 같은 위치의 키로 AES-GCM 암호화 | 이 제공자는 nonce를 난수로 만들므로, 같은 키로 20만 번 쓸 때마다 키를 바꾸는 기준이 있다. 키를 자동으로 바꾸는 체계를 전제로 한 제공자다 |
| `secretbox` | 같은 위치의 키로 XSalsa20과 Poly1305 암호화 | 강도는 높지만 키가 API 서버 노드에 있다는 점은 같다 |
| `kms` v2 | API 서버가 암호화할 때마다 데이터 키를 파생해 데이터를 암호화하고, 데이터 키를 파생하는 시드는 클러스터 밖의 키 관리 서비스의 키로 감싼다 | 감싸는 키가 클러스터 밖에 있어 API 서버 노드의 파일만으로는 풀 수 없고, 키를 바꾸기 쉽다 |

{{< callout type="info" >}}
**etcd 암호화.** API 서버에 `--encryption-provider-config`로 EncryptionConfiguration 파일을 주면, 그 파일에 적은 리소스(Secret, 필요하면 ConfigMap이나 다른 리소스)가 etcd에 쓰일 때 암호화된다. 목록의 첫 제공자가 쓰기에 쓰이고, 읽을 때는 목록의 제공자들로 차례로 풀어 본다. 그래서 `identity`가 첫째면 평문으로 쓰이고, 제공자를 바꿀 때는 이전 제공자를 목록에 남겨 둬야 이미 저장된 데이터를 읽을 수 있다. 설정을 켜기 전에 저장된 Secret은 다시 쓰여야 암호화된 채로 저장된다. etcd 스냅샷과 백업에도 저장된 그대로 들어가므로, 암호화를 켜지 않은 클러스터의 백업은 평문 비밀을 담고 있다.
{{< /callout >}}

---

## 9. 권한 확인과 감사

### 9.1 권한을 묻는 API

| API | 묻는 것 | 왜 |
|:----|:-------|:---|
| SelfSubjectReview | 나는 누구로 인증되나 | 인증 결과(이름, 그룹, 추가 정보)를 그대로 돌려준다. `kubectl auth whoami`가 부른다 |
| SelfSubjectAccessReview | 내가 이 동작을 해도 되나 | 인가 사슬을 그대로 돌려 답한다. `kubectl auth can-i`가 부른다 |
| SubjectAccessReview, LocalSubjectAccessReview | 이 주체가 이 동작을 해도 되나 | 다른 주체의 권한을 묻는다. 앞의 것은 클러스터 범위와 어느 네임스페이스의 동작이든 물을 수 있고, 뒤의 것은 요청한 네임스페이스 안의 동작만 묻는다. 인가 웹훅도 SubjectAccessReview 형식으로 질문을 받는다 |
| SelfSubjectRulesReview | 이 네임스페이스에서 내가 가진 규칙 목록 | 목록을 만들 수 있는 인가 모드의 규칙만 나온다 |
| TokenReview | 이 토큰은 누구의 것인가 | 토큰을 받은 쪽이 API 서버에 검증을 맡긴다. 인증 웹훅도 이 형식이다 |

이 API들은 오브젝트를 저장하지 않고 질문에 답만 돌려준다. 인가와 인증의 결과를 실제 요청을 보내지 않고 미리 볼 수 있는 길이다.

### 9.2 감사 로그

API 서버는 요청마다 감사(audit) 이벤트를 만들 수 있고, 무엇을 얼마나 남길지는 감사 정책 파일이 정한다. 정책은 규칙을 위에서부터 확인해 처음 맞는 규칙의 수준을 쓰고, 맞는 규칙이 없으면 남기지 않는다. RBAC이나 NetworkPolicy처럼 합집합이 아니라 첫 일치다.

| 수준 | 남기는 것 | 왜 |
|:-----|:--------|:---|
| `None` | 남기지 않는다 | 양이 많고 쓸모가 적은 요청을 뺀다 |
| `Metadata` | 누가, 언제, 어떤 동사로, 어떤 리소스에, 결과가 무엇이었나 | 본문 없이도 누가 무엇을 했는지 추적할 수 있다. Secret 요청에 이 수준을 쓰면 Secret 값이 담긴 요청과 응답 본문을 감사 로그에 남기지 않는다 |
| `Request` | Metadata에 요청 본문을 더한다 | 무엇을 바꾸려 했는지까지 본다 |
| `RequestResponse` | 응답 본문까지 더한다 | 가장 자세하지만 가장 크다 |

감사 이벤트에는 정책의 수준과 기록 단계에 따라 사용자 정보, 인가 결정, 응답 상태, 어드미션 플러그인이 붙인 주석이 남는다. Pod Security의 audit 모드가 남기는 위반 기록도 이 주석이다. 단계는 요청을 받았을 때와 처리를 마쳤을 때가 있고, watch처럼 오래 이어지는 요청에는 응답을 보내기 시작했을 때도 있다. 요청을 받은 단계의 이벤트에는 인가와 어드미션의 결과가 들어 있지 않다. 이벤트는 파일로 쓰거나 웹훅으로 외부에 보낸다.

---

## 핵심 정리

| 개념 | 핵심 | 왜 |
|:-----|:-----|:---|
| 세 개의 문 | 인증, 인가, 어드미션 순서. 어느 단계에서 거절되면 끝 | 누구인지, 해도 되는지, 내용이 맞는지는 다른 질문이다. 읽기 요청은 어드미션을 거치지 않는다 |
| 사용자 | 오브젝트가 아니라 인증이 정한 문자열 | 인증 방식이 곧 사용자 관리 방식이다 |
| X.509 | CN이 사용자, O가 그룹, CA의 서명이 근거 | 이름 한 글자만 바꿔도 서명 검증이 실패한다 |
| 인증서 인증 | 연결이 맺어진 뒤 인증 단계가 검증한다. 취소는 없다 | 앞단에서 TLS를 풀면 인증서가 닿지 않는다. 새어 나가면 권한을 거두거나 CA를 바꾼다 |
| CSR API | CA 키를 꺼내지 않고 서명받는다 | 승인은 approval과 signer 권한을 가진 주체가, 서명은 내장 signer면 kube-controller-manager가 한다 |
| kubeconfig | cluster, user, context | 서버도 검증하고 나도 증명한다 |
| 인가 사슬 | 허용, 거부, 의견 없음. 끝까지 의견이 없으면 거부 | RBAC은 허용 아니면 의견 없음으로 답한다 |
| RBAC | Role, ClusterRole을 Binding으로 주체에 준다. roleRef는 바꿀 수 없다 | 네임스페이스 안과 밖, 정의와 부여를 나눈다 |
| 다른 권한으로 이어지는 권한 | 파드 생성, Secret 읽기, 토큰 발급, escalate, bind, impersonate, CSR 승인 | 닿을 수 있는 주체와 리소스의 권한을 얻는다 |
| ServiceAccount | 파드 안의 프로그램이 쓰는 신원. API 서버가 서명한 JWT | 페이로드는 읽히고, 한 값을 바꾸면 서명이 깨진다. 토큰을 가진 쪽이 그 계정이 된다 |
| Projected 토큰 | 만료, 대상, 파드에 묶인다 | Secret에 담긴 토큰은 만료가 없다 |
| NetworkPolicy | 고른 방향을 허용 목록으로, 합집합, 양쪽이 다 허용해야 | 정책을 지원하는 쪽이 있어야 집행된다 |
| securityContext | 비root, 권한 상승 금지, 읽기 전용 루트, capability 빼기, seccomp | 컨테이너는 노드와 같은 커널을 쓴다 |
| Pod Security Admission | 네임스페이스 레이블로 privileged, baseline, restricted | warn과 audit으로 보고 enforce로 막는다 |
| 이미지 | 레지스트리 명시, 다이제스트, 서명, 취약점 검사 | 태그는 옮겨 붙을 수 있다 |
| Secret | base64는 인코딩 | RBAC로 읽기와 그 Secret을 마운트할 파드 생성을 좁히고, etcd를 암호화한다 |
| 권한 확인과 감사 | 권한을 묻는 API, 감사 로그 | 판단은 요청마다 하고, 누가 무엇을 했는지는 감사 로그에 남는다 |

{{< callout type="info" >}}
**용어 정리**
- **인증 (Authentication)**: 요청을 보낸 주체가 누구인지 정하는 단계. 인증서, 토큰
- **인가 (Authorization)**: 그 주체가 그 동작을 해도 되는지 정하는 단계. Node, RBAC, 웹훅
- **어드미션 (Admission)**: 인가를 통과한 만들기, 바꾸기, 지우기, 연결 요청을 고치거나 거절하는 단계
- **CA**: 인증서를 발급하고 서명하는 인증 기관. CA 인증서의 공개키로 서명을 검증하고, CA 개인키로 인증서에 서명한다
- **CN, O**: 인증서 subject의 이름과 조직. 쿠버네티스는 사용자와 그룹으로 읽는다
- **CSR**: 공개키와 이름을 담고 신청자의 개인키로 서명한, 인증서 발급을 요청하는 문서. 클러스터 안에서는 CertificateSigningRequest 오브젝트
- **kubeconfig**: cluster, user, context를 담은 클라이언트 설정 파일
- **RBAC**: Role-Based Access Control. Role과 바인딩으로 허용을 더하는 인가 방식
- **Role, ClusterRole**: 네임스페이스 안, 클러스터 전체의 권한 규칙
- **RoleBinding, ClusterRoleBinding**: 권한 규칙을 주체에 붙이는 오브젝트
- **escalate, bind, impersonate**: 권한의 울타리를 넘는 세 동사
- **ServiceAccount**: 파드 안의 프로그램이 API 서버에 쓰는 신원. 토큰이 파드에 파일로 들어간다
- **JWT**: 클레임을 담는 토큰 형식. 이 장의 서명된 JWT는 헤더, 페이로드, 서명을 점으로 잇고, 페이로드는 읽혀도 발급자의 키 없이는 유효한 서명을 만들 수 없다
- **Projected 토큰**: TokenRequest로 받아 projected 볼륨에 넣은, 만료와 대상이 있고 파드에 묶인 ServiceAccount 토큰
- **NetworkPolicy**: 파드 단위의 허용 목록. 정책을 지원하는 네트워크 플러그인이 집행한다
- **securityContext**: 컨테이너 프로세스의 UID, capability, 파일 시스템, 시스템 콜을 제한하는 필드
- **Pod Security Standards, Admission**: privileged, baseline, restricted 세 기준과, 그것을 네임스페이스 레이블로 거는 어드미션 플러그인
- **capability**: 리눅스 root 권한의 조각. `NET_BIND_SERVICE`는 1024 아래 포트를 여는 권한
- **seccomp, AppArmor, SELinux**: 시스템 콜 필터, 프로파일, 레이블로 프로세스를 제한하는 커널 장치
- **EncryptionConfiguration**: 지정한 리소스를 etcd에 암호화해 쓰게 하는 API 서버 설정
- **감사 로그**: 요청마다 누가 무엇을 했고 결과가 어땠는지를 남기는 API 서버의 기록
{{< /callout >}}
