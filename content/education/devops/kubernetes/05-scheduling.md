---
title: "05. 스케줄링"
date: 2026-04-23
weight: 5
---

이 장은 새 파드가 어느 노드에서 실행될지가 어떻게 정해지고, 사람이 그 결정을 어떻게 조종하는지를 본다. 원리는 셋이다. 첫째, **스케줄링은 못 갈 노드를 거르고 남은 노드에 점수를 매기는 결정이고, 결과는 파드의 `nodeName` 한 줄이다.** 노드의 kubelet은 자기 노드 이름이 적힌 파드를 받아 띄운다. 그 이름을 스케줄러가 적든, 사람이 처음부터 적든, 다른 프로그램이 Binding API로 적든 노드에서 일어나는 일은 같다. 둘째, **배치 제약에는 방향이 있다.** 파드가 노드를 고르는 것(nodeSelector, node affinity), 노드가 파드를 거르는 것(taint), 파드끼리 모이거나 흩어지는 것(pod affinity, topology spread), 파드 사이의 서열(priority)이 서로 다른 장치이고, 노드 하나를 특정 파드 전용으로 만들려면 두 방향을 합쳐야 한다. 셋째, **자원은 requests로 자리를 잡고 limits로 상한을 둔다.** 스케줄러는 노드에 자원이 충분한지 판단할 때 실제 사용량이 아니라 requests를 보고, 노드 위에서 limits를 지키는 것은 커널의 cgroup이며, 값이 빠진 요청을 채우거나 한도를 넘는 요청을 막는 것은 API 서버의 admission 단계다.

---

## 1. 스케줄링 기본 원리

**스케줄링**은 `nodeName`이 비어 있는 파드에 실행할 노드를 골라 적는 일이다. kube-scheduler는 API 서버를 지켜보다가 노드가 정해지지 않았고 `schedulerName`이 자기가 맡은 이름인 파드를 대기열에 넣고, 한 번에 하나씩 꺼내 아래 순서로 처리한다.

### 1.1 스케줄러 결정 흐름

```text
   Pending 파드 (nodeName 없음)
       │
       ▼
┌──────────────┐
│  Filtering   │ 못 갈 노드 제외
└──────┬───────┘
       │ 후보(feasible) 노드
       ▼
┌──────────────┐
│   Scoring    │ 점수 계산
└──────┬───────┘
       │ 최고점 (동점은 무작위)
       ▼
┌──────────────┐
│   Binding    │ nodeName 기록
└──────┬───────┘
       ▼
   그 노드의 kubelet이 띄운다
```

| 단계 | 하는 일 | 왜 나누나 |
|:-----|:-------|:---------|
| Filtering | 파드의 requests가 노드에 남은 자리에 들어가는가, 노드 라벨 조건에 맞는가, 견디지 못하는 `NoSchedule`, `NoExecute` taint(untolerated taint)가 있는가, 호스트 포트가 겹치는가를 보고 못 가는 노드를 지운다 | 조건 위반은 점수로 메울 수 없다. 낮은 점수가 아니라 후보에서 빠져야 한다 |
| Scoring | 남은 노드마다 플러그인들이 점수를 매기고, 플러그인별 가중치를 곱해 더한다 | 갈 수 있는 곳 가운데 더 나은 곳을 고르는 것은 선호의 문제다 |
| Binding | 고른 노드를 파드에 기록한다. 기본 구현(`DefaultBinder`)은 파드의 `binding` 하위 리소스에 Binding 오브젝트를 보낸다 | 기록하는 길이 API로 정해져 있어, 권한이 있으면 다른 스케줄러나 사람도 같은 길로 노드를 정할 수 있다 |

스케줄러가 계산에 쓰는 것은 노드의 실제 사용량이 아니라 노드의 할당 가능량(allocatable)과 그 노드에 이미 놓인 파드들의 requests 합이다(7.1). 후보가 하나도 없으면 파드는 노드 없이 Pending으로 남는다. 파드의 `PodScheduled` 조건이 `False`가 되고(이유 `Unschedulable`), `FailedScheduling` 이벤트에 노드들이 어떤 이유로 몇 개씩 걸러졌는지가 적힌다. CPU requests를 받아 줄 노드가 없으면 그 이유는 `Insufficient cpu`다. 다만 Pending은 노드가 정해진 뒤 이미지를 내려받는 중인 파드도 포함하는 넓은 상태라서, Pending이 곧 스케줄링 실패는 아니다. 스케줄러는 후보 노드를 찾지 못한 파드를 대기열 한쪽에 두었다가, 노드가 추가되거나 다른 파드가 지워지는 것처럼 결과를 바꿀 수 있는 변화가 생기면 다시 시도한다. 후보가 없을 때는 우선순위가 낮은 파드를 내보내 자리를 만들 수 있는지도 따진다(10절).

파드의 `spec.schedulingGates`에 항목이 남아 있으면 스케줄러는 그 파드의 스케줄링을 시도하지 않고 게이트가 모두 지워지기를 기다린다. 이런 파드는 스케줄링에 실패한 것이 아니므로 `PodScheduled` 조건의 이유가 `Unschedulable`이 아니라 `SchedulingGated`다. 게이트는 파드를 만들 때만 넣을 수 있고 만든 뒤에는 지우기만 할 수 있어서, 파드를 만든 쪽이 준비를 마치고 게이트를 모두 지워야 스케줄링이 시작된다.

### 1.2 수동 스케줄링

스케줄러를 거치지 않으려면 `nodeName`을 직접 적는다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: manual
spec:
  nodeName: node-2
  containers:
  - name: web
    image: example/web:1.0
```

스케줄러는 `nodeName`이 이미 채워진 파드를 대기열에 넣지 않는다. 그래서 이 파드에는 `nodeSelector`나 affinity가 노드를 골라 주는 일이 일어나지 않고, 스케줄러가 남기는 `Scheduled` 이벤트도 없다. 첫째 원리다. node-2의 kubelet은 자기 이름이 적힌 파드를 받아 띄운다. 다만 kubelet도 파드를 받아들일 때 기본 검사를 다시 한다. 노드에 남은 할당 가능량이 파드의 requests보다 작거나, 호스트 포트가 겹치거나, 파드의 노드 라벨 조건이 이 노드와 맞지 않거나, 견디지 못하는 NoExecute taint가 있으면 파드를 실행하지 않고 `Failed`로 만든다(이유는 `OutOfcpu`, `NodeAffinity` 같은 값). 스케줄러가 미리 걸렀을 노드가 `nodeName`을 직접 적으면 노드에 도착한 뒤에야 걸러지는 셈이다.

존재하지 않는 노드 이름을 적으면 그 파드를 가져갈 kubelet이 없다. 컨트롤 플레인의 파드 가비지 컬렉터는 없는 노드에 묶인 파드를 찾아 지운다. 노드 이름은 노드를 새로 만들면 달라질 수 있으므로, `nodeName`은 스케줄러를 거치지 않아야 하는 경우를 위한 필드다. 특정 노드로 보내는 것만이 목적이라면 4절의 `nodeSelector`나 5절의 node affinity가 스케줄러의 검사를 거치며 같은 일을 한다.

{{< callout type="warning" >}}
`nodeName`은 비어 있을 때 한 번 채울 수 있고, 채운 뒤에는 바꿀 수 없다. 실행 중인 파드를 다른 노드로 옮기는 API는 없어서, 옮기려면 파드를 지우고 새로 만들어야 한다. 비어 있는 `nodeName`을 나중에 채우는 길이 아래의 Binding API이고, 기본 스케줄러도 이 길로 노드를 기록한다.
{{< /callout >}}

**Binding API**

`schedulerName`에 어느 스케줄러도 맡지 않은 이름(예: `nobody`)을 적은 파드는 Pending으로 남는다. 이런 파드에 Binding 오브젝트를 보내면 노드가 정해진다.

```json
{
  "apiVersion": "v1",
  "kind": "Binding",
  "metadata": {"name": "bindme"},
  "target": {
    "apiVersion": "v1",
    "kind": "Node",
    "name": "node-1"
  }
}
```

이 오브젝트를 파드의 `binding` 하위 리소스(`/api/v1/namespaces/default/pods/bindme/binding`)에 POST하면 API 서버가 파드의 `nodeName`을 `node-1`로 채우고, node-1의 kubelet이 파드를 띄운다. 기본 스케줄러의 `DefaultBinder`가 Binding 단계에서 보내는 것도 이 오브젝트다. 이미 `nodeName`이 있는 파드에 보내면 충돌로 거절된다.

---

## 2. Labels와 Selectors

**라벨**은 오브젝트에 붙는 키-값이고 **셀렉터**는 라벨로 오브젝트를 고르는 조건이다. 워크로드 컨트롤러가 자기 파드를 세는 기준, Service가 트래픽을 보낼 파드를 고르는 기준, NetworkPolicy가 정책을 붙일 파드를 고르는 기준이 모두 라벨 셀렉터이고, 이 장에서는 파드가 노드를 고르는 기준이다. 고르는 쪽은 대상의 이름을 몰라도 된다. 조건에 맞는 라벨을 단 오브젝트가 생기면 대상에 들어오고, 라벨이 바뀌어 조건에서 벗어나면 빠진다. 그래서 오브젝트들을 고정된 참조 없이 느슨하게 묶을 수 있다.

### 2.1 Label 부여

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-app
  labels:
    app: shop
    tier: frontend
    env: prod
    version: v2.1
spec:
  containers:
  - name: web
    image: example/web:1.0
```

라벨 키는 선택적인 접두사와 이름으로 이뤄진다(`example.com/tier`처럼). 접두사는 253자 이하의 DNS 하위 도메인이고, 이름은 1자에서 63자다. 이름과 비어 있지 않은 값은 영숫자로 시작하고 끝나며, 그 사이에는 영숫자와 `-`, `_`, `.`을 쓸 수 있다. 값은 63자 이하이고 비워 둘 수도 있다. `kubernetes.io/`와 `k8s.io/` 접두사는 쿠버네티스 핵심 구성 요소용으로 예약되어 있다. 노드에는 kubelet이 `kubernetes.io/hostname`, `kubernetes.io/os`, `kubernetes.io/arch` 같은 라벨을 붙이고, 사람이 붙인 라벨과 같은 방식으로 고를 수 있다.

### 2.2 Selector 문법

```text
env=prod              env가 prod
env!=dev              env가 dev가 아님
app=web,env=prod      둘 다 (AND)
env in (prod,stage)   둘 중 하나
env notin (dev)       dev가 아님
tier                  tier 키가 있음
!tier                 tier 키가 없음
```

쉼표로 이은 조건은 AND다. `in`은 나열한 값 중 하나와 같으면 되고, `notin`은 어느 값과도 같지 않아야 한다. `!=`와 `notin`은 그 키가 아예 없는 오브젝트도 고른다. 이 문자열 문법은 `kubectl get pods -l 'env in (prod,stage)'`처럼 kubectl의 `-l` 옵션에 쓰고, `kubectl get nodes -l`로 노드를 고를 때도 같다. ReplicaSet처럼 API의 `LabelSelector`를 쓰는 매니페스트에서는 같은 조건을 2.3과 2.4의 `matchLabels`, `matchExpressions`로 적는다. Service의 `selector`와 4절의 `nodeSelector`는 키-값 일치만 적는 맵이다.

### 2.3 ReplicaSet Selector

워크로드 컨트롤러의 `selector`는 자기 파드를 세는 조건이다. 파드 템플릿의 라벨이 셀렉터를 만족하지 않으면 API 서버가 오브젝트를 거절한다. 템플릿에는 셀렉터에 없는 라벨이 더 있어도 된다.

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: frontend-rs
spec:
  replicas: 3
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
        tier: web
    spec:
      containers:
      - name: web
        image: example/web:1.0
```

### 2.4 matchExpressions

`matchLabels`는 키와 값이 같은 조건만 적는다. 집합 조건은 `matchExpressions`로 적고, 둘을 함께 쓰면 모든 조건이 AND로 합쳐진다.

```yaml
selector:
  matchExpressions:
  - key: app
    operator: In
    values: ["frontend", "backend"]
  - key: tier
    operator: NotIn
    values: ["cache"]
  - key: env
    operator: Exists
```

| 연산자 | 뜻 | 왜 필요한가 |
|:------|:---|:-----------|
| In | 값 목록 중 하나 | "frontend 또는 backend"처럼 OR가 필요할 때 |
| NotIn | 값 목록에 없음. 키가 없어도 해당한다 | 특정 값만 빼고 고를 때 |
| Exists | 키가 있음(값은 따지지 않음) | 값보다 그 표시가 있다는 것이 중요할 때 |
| DoesNotExist | 키가 없음 | 표시가 없는 것만 고를 때 |
| Gt, Lt | 값을 정수로 읽어 크다/작다 | API의 라벨 셀렉터(`matchExpressions`)에는 없고 node affinity(5절)에서 쓴다. `cores Gt 8` 같은 조건 |

### 2.5 Annotations

어노테이션도 키-값이지만 셀렉터로 고르는 데 쓰이지 않는다. 빌드 번호, 담당 팀, 도구가 남기는 상태처럼 사람이나 도구가 읽을 정보를 적는다. `kubectl apply`가 남기는 `kubectl.kubernetes.io/last-applied-configuration`, 롤아웃 사유를 적는 `kubernetes.io/change-cause`가 어노테이션이다. 라벨은 셀렉터가 비교하는 값이라 값이 63자로 제한되고, 어노테이션은 비교에 쓰이지 않으므로 긴 문자열이나 JSON도 담는다. 다만 한 오브젝트의 어노테이션을 모두 합쳐 256KiB를 넘을 수 없다.

```yaml
metadata:
  annotations:
    example.com/build: "1042"
    example.com/owner: "payments"
    example.com/note: "주문 API 파드"
```

---

## 3. Taints와 Tolerations

둘째 원리의 "노드가 파드를 거르는" 방향이다. **taint**는 노드에 붙어 "이것을 견디지 못하는 파드는 받지 않는다"고 표시하고, **toleration**은 파드에 붙어 "이 taint를 견딘다"고 선언한다.

### 3.1 개념

```text
노드 node-1의 taint
  team=blue:NoSchedule

파드 A: toleration 없음
  node-1 제외, 다른 노드는 후보
파드 B: team=blue를 견딤
  node-1도 다른 노드도 후보
```

{{< callout type="warning" >}}
**toleration은 허락이지 배정이 아니다.** 파드 B는 node-1에 갈 수 있게 됐을 뿐 그곳으로 가야 할 이유가 생긴 것은 아니어서, 점수에 따라 다른 노드로 갈 수 있다. 특정 노드로 **보내려면** 4절의 `nodeSelector`나 5절의 node affinity를 함께 쓴다(6.1).
{{< /callout >}}

### 3.2 Taint 관리

taint는 `key=value:Effect` 꼴로 적고, 값은 비워 둘 수 있다(`key:Effect`).

```bash
kubectl taint nodes node-1 \
  team=blue:NoSchedule
```

같은 명령의 끝에 `-`를 붙이면(`team=blue:NoSchedule-`) 그 taint가 지워진다. 노드에 걸린 taint는 Node 오브젝트의 `spec.taints`에 들어 있다.

### 3.3 Effect 종류

| Effect | 새 파드 | 이미 실행 중인 파드 | 왜 |
|:-------|:-------|:-----------------|:---|
| NoSchedule | 견디지 못하면 후보에서 제외 | 영향 없음 | 앞으로 올 파드만 막는다. 이미 도는 파드를 내보내면 서비스가 흔들린다 |
| PreferNoSchedule | 되도록 피한다 | 영향 없음 | Filtering이 아니라 Scoring에서 점수를 깎는다. 다른 후보가 없으면 이 노드에도 놓인다 |
| NoExecute | 견디지 못하면 후보에서 제외 | 견디지 못하면 **퇴거** | 노드를 비우는 장치다. 노드 상태에 따라 컨트롤 플레인도 이 effect의 taint를 건다(3.5) |

NoExecute taint가 걸리면 그 노드에서 실행 중인 파드 중 이 taint를 견디지 못하는 파드는 곧바로 퇴거 대상이 된다. 견디는 toleration에 `tolerationSeconds`를 적은 파드는 그 시간 동안 남아 있다가 퇴거되고, 그 전에 taint가 사라지면 퇴거되지 않는다. `tolerationSeconds`가 없는 toleration은 taint가 있는 동안 계속 견딘다. 퇴거는 파드 삭제이고 삭제는 종료 유예 기간(`terminationGracePeriodSeconds`, 기본 30초)을 지키므로, 파드는 퇴거가 시작된 뒤에도 유예 기간까지 더 남아 있을 수 있다. 퇴거된 파드가 ReplicaSet이 관리하는 파드라면 ReplicaSet이 대체 파드를 만들고, 스케줄러는 그때의 조건을 만족하는 노드를 다시 고른다. 같은 toleration을 가진 대체 파드는 같은 노드로 돌아갈 수도 있다.

### 3.4 Toleration 설정

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: blue-pod
spec:
  tolerations:
  - key: "team"
    operator: "Equal"
    value: "blue"
    effect: "NoSchedule"
  containers:
  - name: web
    image: example/web:1.0
```

**Operator 비교**

```yaml
# Equal: 키와 값이 같아야 한다
- key: "team"
  operator: "Equal"
  value: "blue"
  effect: "NoSchedule"

# Exists: 키만 같으면 된다 (value 없음)
- key: "team"
  operator: "Exists"
  effect: "NoSchedule"

# NoExecute를 60초만 견딘다
- key: "maint"
  operator: "Exists"
  effect: "NoExecute"
  tolerationSeconds: 60
```

| 규칙 | 뜻 | 왜 |
|:-----|:---|:---|
| `operator` 생략 | `Equal`로 본다 | 값까지 맞추는 쪽이 기본이다 |
| `effect` 생략 | 키와 연산자 조건에 맞는 taint를 effect와 상관없이 견딘다 | effect마다 따로 적지 않아도 된다 |
| `key` 생략 + `Exists` | 적은 effect의 taint라면 키와 값이 무엇이든 견딘다. `effect`까지 생략하면 모든 taint를 견딘다 | 노드 상태와 상관없이 어느 노드에든 있어야 하는 에이전트 파드를 위한 형태다 |

노드에 taint가 여럿이면 필터처럼 동작한다. 노드의 taint 가운데 파드가 견디는 것을 지우고, 남은 taint, 곧 파드가 견디지 못하는 taint(untolerated taint)의 effect가 파드에 적용된다. 남은 것 중에 NoSchedule이 있으면 새로 놓이지 않고, NoExecute가 있으면 실행 중이던 파드도 퇴거되며, PreferNoSchedule만 남으면 되도록 피한다.

### 3.5 자동으로 붙는 Taint와 Toleration

taint는 사람만 거는 것이 아니다. 컨트롤 플레인은 노드 상태를 taint로 바꿔 건다. 이름은 모두 `node.kubernetes.io/`로 시작한다.

| taint | 언제 | effect | 왜 |
|:------|:-----|:-------|:---|
| `not-ready` | 노드의 Ready 조건이 False | NoSchedule, NoExecute | 일을 못 하는 노드에 새 파드를 보내지 않고, 있던 파드를 옮긴다 |
| `unreachable` | 노드의 상태 보고가 끊겨 Ready가 Unknown | NoSchedule, NoExecute | 노드가 살아 있는지 알 수 없다 |
| `memory-pressure`, `disk-pressure`, `pid-pressure` | kubelet이 자원 압박을 보고 | NoSchedule | 이미 모자란 노드에 더 얹지 않는다 |
| `network-unavailable` | 노드의 네트워크가 준비되지 않음 | NoSchedule | 파드 네트워크가 없으면 파드가 통신할 수 없다 |
| `unschedulable` | 노드의 `spec.unschedulable`이 true(cordon) | NoSchedule | 새 파드를 받지 않게 막아 둔 노드다 |

`memory-pressure`에 대해서는 BestEffort가 아닌 파드(메모리 requests가 없는 Burstable 파드 포함)에 이 taint를 견디는 toleration을 넣어 주는 장치가 있다. 메모리 압박에도 Guaranteed와 Burstable 파드는 받고 새 BestEffort 파드만 막으려는 것이다(QoS 클래스는 7.4). 이 일을 하는 것은 PodTolerationRestriction admission 컨트롤러이고 기본으로 꺼져 있어서, 켜지 않은 클러스터에서는 이 toleration이 없는 파드가 QoS 클래스와 상관없이 이 taint로 걸러진다.

그리고 API 서버의 admission 단계에서 DefaultTolerationSeconds가, `not-ready`와 `unreachable`의 NoExecute에 대한 toleration을 따로 적지 않은 파드에 두 taint를 **300초** 견디는 toleration을 넣는다. 그래서 사용자가 적지 않아도 admission을 거친 파드 사양에는 이 두 toleration이 들어간다.

```yaml
tolerations:
- key: node.kubernetes.io/not-ready
  operator: Exists
  effect: NoExecute
  tolerationSeconds: 300
- key: node.kubernetes.io/unreachable
  operator: Exists
  effect: NoExecute
  tolerationSeconds: 300
```

노드가 죽은 뒤 그 위의 파드가 다른 노드로 옮겨지기까지 몇 분이 걸리는 이유가 이 항목들이다. 노드의 상태 보고가 끊긴 것으로 판정되면 컨트롤 플레인이 `unreachable:NoExecute`를 걸고(Ready가 False면 `not-ready`), 파드는 그 taint가 붙은 뒤 300초를 견딘다. 그 뒤 컨트롤 플레인이 파드 삭제를 요청하면, Deployment의 파드처럼 ReplicaSet이 관리하는 파드는 대체 파드가 만들어지고 스케줄러가 다시 놓는다. 300초는 장애 판정부터 대체 파드 실행까지 걸리는 시간 전체가 아니라 그 가운데 taint를 견디는 시간이다. 연락이 끊긴 노드의 파드는 그 노드의 kubelet이 종료를 확인해 주지 못하므로 API에 종료 중으로 남을 수 있고, 그 노드에서 컨테이너가 계속 실행되고 있을 수도 있다. `tolerationSeconds`를 줄이면 파드를 더 빨리 옮기고, 늘리면 잠깐의 연결 끊김에 파드를 내보내지 않는다.

컨트롤 플레인 노드의 taint도 같은 장치다. kubeadm은 컨트롤 플레인 노드에 `node-role.kubernetes.io/control-plane:NoSchedule`을 걸어 일반 파드가 그 노드에 놓이지 않게 한다. 이 taint를 견디는 toleration을 단 파드는 컨트롤 플레인 노드에도 놓일 수 있다.

---

## 4. Node Selector

둘째 원리의 "파드가 노드를 고르는" 방향 중 가장 단순한 것이다.

### 4.1 사용법

```bash
kubectl label nodes node-2 size=large
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: data-processing
spec:
  nodeSelector:
    size: large
  containers:
  - name: processor
    image: example/batch:1.0
```

`nodeSelector`의 키-값을 모두 라벨로 가진 노드만 후보가 된다. 맞는 노드가 하나도 없으면 파드는 Pending으로 남고, `FailedScheduling` 이벤트에는 노드 몇 개가 노드 라벨 조건 때문에 걸러졌는지가 적힌다. 이런 파드에는 10절의 선점도 도움이 되지 않는다. 라벨은 자원이 아니라서 다른 파드를 내보내도 생기지 않는다.

### 4.2 한계

| 원하는 조건 | nodeSelector로 | 왜 |
|:-----------|:-------------|:---|
| "large 또는 medium인 노드" | 적을 수 없다 | 키 하나에 값 하나만 적는다 |
| "small이 아닌 노드" | 적을 수 없다 | 부정 조건이 없다 |
| "되면 ssd 노드로" | 적을 수 없다 | 필수 조건만 있고 선호가 없다 |

`nodeSelector`는 등호 조건의 AND만 적는다. 나머지는 node affinity로 적는다. `nodeSelector`와 5절의 required node affinity를 함께 적으면 노드는 둘을 모두 만족해야 후보가 되고, preferred node affinity는 후보의 점수에만 영향을 준다.

---

## 5. Node Affinity

`nodeSelector`의 표현력 있는 형태다. 반드시 지켜야 하는 조건(required)과 되면 좋은 조건(preferred)을 나눠 쓰고, 2.4의 연산자에 `Gt`, `Lt`를 더해 쓴다.

{{< callout type="info" >}}
**표기 약속.** 필드 이름 `requiredDuringSchedulingIgnoredDuringExecution`과 `preferredDuringSchedulingIgnoredDuringExecution`은 이 블로그의 코드 폭 40자 안에 들어가지 않는다. 이 장의 YAML에서는 `required…Execution`, `preferred…Execution`으로 줄여 쓴다. 실제 파일에는 전체 이름을 적는다.
{{< /callout >}}

### 5.1 기본 구문

```yaml
spec:
  affinity:
    nodeAffinity:
      required…Execution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: size
            operator: In
            values:
            - large
            - medium
```

### 5.2 타입

| 타입 | 스케줄링 때 | 이미 실행 중인 파드 | 왜 |
|:-----|:----------|:-----------------|:---|
| `requiredDuringSchedulingIgnoredDuringExecution` | 만족하는 노드만 후보 | 무시 | 노드 라벨이 나중에 바뀌어도 실행 중인 파드를 내보내지 않는다. 내보내는 것은 NoExecute taint의 일이다 |
| `preferredDuringSchedulingIgnoredDuringExecution` | 만족하면 점수를 더한다 | 무시 | Scoring에만 관여한다 |

이름 뒷부분의 `IgnoredDuringExecution`이 "이미 실행 중인 파드에는 적용하지 않는다"는 뜻이다.

### 5.3 연산자

```yaml
# In / NotIn / Exists / DoesNotExist
# Gt / Lt (값을 정수로 비교)
- key: size
  operator: In
  values: ["large", "medium"]

- key: cores
  operator: Gt
  values: ["8"]

- key: temporary
  operator: DoesNotExist
```

`Gt`와 `Lt`는 `values`에 정수 하나를 문자열로 적고, 노드 라벨의 값을 정수로 읽어 비교한다. `cores Gt 8`은 `cores=16`인 노드를 고르고 `cores=4`인 노드는 고르지 않는다. 라벨 값을 정수로 읽을 수 없으면 조건을 만족하지 않는다.

### 5.4 OR 조건 (nodeSelectorTerms 배열)

`nodeSelectorTerms`의 항목 사이는 OR, 한 항목 안의 `matchExpressions`는 AND다.

```yaml
spec:
  affinity:
    nodeAffinity:
      required…Execution:
        nodeSelectorTerms:
        - matchExpressions:  # 이거나
          - key: hardware
            operator: In
            values: ["gpu"]
        - matchExpressions:  # 저것
          - key: cpu
            operator: In
            values: ["high-perf"]
```

위 파드는 `hardware=gpu`인 노드나 `cpu=high-perf`인 노드로 간다.

### 5.5 Preferred (가중치)

```yaml
spec:
  affinity:
    nodeAffinity:
      preferred…Execution:
      - weight: 100
        preference:
          matchExpressions:
          - key: disk
            operator: In
            values: ["ssd"]
      - weight: 50
        preference:
          matchExpressions:
          - key: size
            operator: In
            values: ["large"]
```

가중치는 1에서 100 사이의 정수다. 노드마다 만족하는 항목의 가중치를 더한 값이 이 플러그인 점수의 바탕이 되고, 그 점수는 자원 여유, 분산, 이미지 유무 같은 다른 플러그인의 점수와 합쳐진다. 그래서 "선호"는 말 그대로 선호다. 다른 점수가 비슷하면 `disk=ssd` 노드가 이기지만, ssd 노드의 다른 점수가 크게 낮으면 다른 노드가 이길 수 있다. ssd 노드에 자리가 없으면 그 노드는 Filtering에서 이미 빠진다.

### 5.6 Pod Affinity와 Anti-Affinity

둘째 원리의 세 번째 방향, 파드끼리다. "이 라벨의 파드가 있는 곳으로 가라(affinity)" 또는 "그런 곳은 피하라(anti-affinity)"를 말하고, "곳"의 범위는 `topologyKey`가 정한다. 그 노드 라벨의 값이 같은 노드들이 한 범위다. `kubernetes.io/hostname`이면 범위가 노드 하나, `topology.kubernetes.io/zone`이면 가용 영역 하나다. 네임스페이스 조건을 적지 않으면 셀렉터는 파드 자신의 네임스페이스에 있는 파드를 고르고, `namespaces`나 `namespaceSelector`를 적으면 둘이 고른 네임스페이스의 합집합에서 찾는다.

```yaml
spec:
  affinity:
    podAntiAffinity:
      required…Execution:
      - labelSelector:
          matchLabels:
            app: web
        topologyKey:
          kubernetes.io/hostname
```

`app: web` 파드를 만드는 Deployment의 템플릿에 위 규칙을 걸면 그 파드들이 서로를 피하므로 한 노드에 둘이 놓이지 않는다. 노드가 둘인데 복제본을 3개로 두면 두 노드에 하나씩 가고 **세 번째는 Pending**으로 남는다. 파드들이 자기와 같은 라벨의 파드를 필수 안티 어피니티로 피하면 한 범위에 하나씩만 놓이므로, 복제본 수가 범위 수를 넘으면 남는 파드는 놓일 곳이 없다. 같은 조건을 `preferred…Execution`으로 옮기면(가중치와 `podAffinityTerm`으로 감싼 형태) 셋 다 뜨고 될 수 있는 한 나뉜다. 범위 사이의 개수 차이를 정하고 싶다면 5.7의 topology spread가 그 일을 직접 한다.

파드 간 어피니티는 후보 노드마다 그 범위에 있는 파드들을 살펴야 하므로 계산량이 크고, 노드와 파드가 많을수록 스케줄링에 드는 계산이 늘어난다.

### 5.7 Topology Spread Constraints

"이 셀렉터에 맞는 파드를 범위 사이에 고르게 놓으라"는 규칙이고, `maxSkew`는 허용하는 개수 차이다.

```yaml
spec:
  topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: DoNotSchedule
    labelSelector:
      matchLabels:
        app: web
```

노드가 둘이면 `app: web` 파드 4개는 2와 2로, 5개면 3과 2로 나뉜다. `whenUnsatisfiable: DoNotSchedule`이면 새 파드를 어떤 범위에 놓았을 때 그 범위의 파드 수가 대상 범위 가운데 가장 적은 범위보다 `maxSkew` 넘게 많아지는 경우 그 범위의 노드를 후보에서 뺀다. 지킬 수 있는 노드가 없으면 Pending이다. `ScheduleAnyway`이면 차이를 줄이는 노드에 점수를 더 주되 어디든 놓으므로 `maxSkew`가 상한이 되지 않는다. 어느 쪽이든 새 파드를 놓을 때만 따지고, 파드가 지워져 분포가 기울어도 이미 놓인 파드를 옮기지는 않는다.

파드가 이 필드를 적지 않아도 스케줄러에는 클러스터 수준의 기본 제약이 있다. 기본값은 노드 사이 `maxSkew: 3`, 영역 사이 `maxSkew: 5`의 `ScheduleAnyway`이고, 셀렉터는 그 파드가 속한 Service, ReplicaSet, StatefulSet 같은 것에서 잡는다. 그래서 같은 Deployment의 파드들은 따로 적지 않아도 노드 사이에 퍼지는 쪽으로 점수를 받는다. 파드가 제약을 직접 적으면 기본 제약은 쓰이지 않는다. 가용 영역 사이에 나누는 예는 14절에 있다.

---

## 6. 배치 메커니즘 비교

| 메커니즘 | 방향 | 표현력 | 지킬 수 없을 때 | 왜 이것을 쓰나 |
|:--------|:-----|:------|:-------------|:-------------|
| nodeSelector | 파드가 노드를 고른다 | 등호 조건의 AND | Pending | 조건이 단순하면 가장 읽기 쉽다 |
| Node Affinity | 파드가 노드를 고른다 | In, NotIn, Exists, DoesNotExist, Gt, Lt, 항목 사이 OR, 가중치 | Pending(required), 점수만 낮음(preferred) | 복합 조건과 선호를 적는다 |
| Taint, Toleration | 노드가 파드를 거른다 | 키, 값, effect | 제외(PreferNoSchedule이면 점수만 낮음), NoExecute면 퇴거 | 파드 쪽 설정을 고치지 않고 노드에서 막는다 |
| Pod (Anti-)Affinity | 파드와 파드 | 셀렉터와 topologyKey | Pending(required), 점수만 낮음(preferred) | 함께 두거나 떼어 놓는다 |
| Topology Spread | 파드와 파드 | maxSkew와 topologyKey | Pending(DoNotSchedule), 점수만 낮음(ScheduleAnyway) | 범위 사이 개수 차이를 직접 정한다 |
| Priority | 파드 사이 서열 | 정수 | 낮은 파드를 선점. 선점으로도 자리를 만들 수 없으면 Pending | 자리가 없을 때 누가 비키는지 정한다(10절) |

### 6.1 Taint와 Node Affinity로 노드 전용화

taint만 걸면 다른 파드는 못 오지만 내 파드가 다른 노드로 갈 수 있고(3.1), affinity만 걸면 내 파드는 그 노드로 가지만 다른 파드도 그 노드에 올 수 있다. 둘을 **함께** 써야 "그 노드에는 그 파드만, 그 파드는 그 노드에만"에 가까워진다. node-3에 `color=blue:NoSchedule` taint와 `color=blue` 라벨을 함께 붙이고, 파드에는 그 taint를 견디는 toleration과 그 라벨을 요구하는 node affinity를 함께 적는다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: blue-pod
spec:
  tolerations:
  - key: color
    value: blue
    effect: NoSchedule
  affinity:
    nodeAffinity:
      required…Execution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: color
            operator: In
            values: ["blue"]
  containers:
  - name: web
    image: example/web:1.0
```

| 파드 | node-3 | 다른 노드 | 왜 |
|:-----|:-------|:---------|:---|
| blue-pod | 후보 | 제외 | toleration으로 taint를 견디고, affinity가 `color=blue` 노드만 남긴다 |
| toleration 없는 파드 | 제외 | 후보 | taint를 견디지 못한다 |

이 조합에도 빈틈이 있다. 같은 taint를 견디는 다른 파드와 모든 taint를 견디는 파드(3.4)는 node-3에도 놓일 수 있고, `nodeName`을 직접 적은 파드는 스케줄러의 검사를 거치지 않는다. NoSchedule taint는 이미 실행 중인 파드를 내보내지 않으므로, taint를 걸기 전에 놓인 파드도 남는다. 특수한 장치가 달린 노드를 그 장치를 쓰는 파드에 내주는 것도 같은 조합이고, 장치 자체는 7.7의 확장 자원으로 요청한다. 운영과 개발 워크로드를 노드 단위로 나누는 것도 같은 조합이다. 네임스페이스는 API 오브젝트의 이름과 권한을 나눌 뿐, 파드가 놓일 노드를 나누지 않는다.

---

## 7. Resource Requests와 Limits

셋째 원리다. `requests`는 스케줄러가 노드에서 빼 두는 양이고, `limits`는 노드 위에서 cgroup으로 걸리는 상한이다.

### 7.1 기본 설정

```yaml
spec:
  containers:
  - name: web
    image: example/web:1.0
    resources:
      requests:        # 스케줄링 기준
        cpu: "500m"
        memory: "512Mi"
      limits:          # 런타임 상한
        cpu: "1"
        memory: "1Gi"
```

```text
노드 용량 (capacity)
  - kube-reserved
  - system-reserved
  - 하드 퇴거 임계값 (메모리 등)
  = 할당 가능량 (allocatable)
```

할당 가능량은 노드 전체 용량에서 쿠버네티스 구성 요소와 운영체제 데몬을 위해 남겨 두는 몫을 빼고, 메모리와 로컬 스토리지에서는 하드 퇴거 임계값만큼을 더 뺀 것이다. 파드에 내줄 수 있는 양이다. 스케줄러가 보는 값은 이 할당 가능량에서 그 노드에 이미 놓인 파드들의 requests 합을 뺀 값이다. 실제 사용량은 보지 않는다. 비교는 자원마다 따로 한다. 노드가 한가해 보여도 기존 CPU requests 합이 CPU 할당 가능량에 닿았으면 CPU를 더 요청하는 파드는 `Insufficient cpu`라는 이유로 걸러지고, 반대로 노드의 실제 사용량이 많아도 새 파드의 requests가 자원마다 남은 양 안에 들어가면 자원 검사를 통과한다. 앱 컨테이너와 일반 init 컨테이너만 있는 파드의 요청량은 자원마다 앱 컨테이너 requests의 합과 init 컨테이너 requests의 최댓값 가운데 큰 값이다. 일반 init 컨테이너는 하나씩 차례로 실행되고 끝나기 때문이다. 계속 실행되는 사이드카 컨테이너는 함께 실행되는 컨테이너의 몫에 더한다.

| 값 | 누가 보나 | 무엇에 쓰나 | 왜 둘로 나눴나 |
|:---|:---------|:-----------|:-------------|
| requests | 스케줄러, ResourceQuota, kubelet | 노드 선택, CPU를 다툴 때의 몫(cgroup의 CPU 가중치), QoS 클래스, 퇴거 순서 | 배치는 약속한 양으로 해야 결과를 예측할 수 있다 |
| limits | kubelet과 컨테이너 런타임이 커널(cgroup)에 설정하고, LimitRanger와 ResourceQuota도 검사한다 | CPU 사용 상한(스로틀링), 메모리 상한(OOM Kill), 네임스페이스의 상한과 총량 | 한 컨테이너가 노드를 독차지하지 못하게 한다 |

CPU requests는 cgroup v2의 `cpu.weight`에 반영되어 CPU를 다툴 때의 상대적인 몫을 정한다. 다투는 상대가 없으면 requests보다 더 쓸 수 있고, 상한은 limits가 정한다. 어떤 자원의 limits만 적고 requests를 비우면 그 limit이 requests로도 쓰인다. 이 기본값은 API 서버가 요청을 읽을 때 admission보다 먼저 채우므로, 7.5의 LimitRange에 기본 requests가 있어도 이 경우에는 limit 값이 requests가 된다.

### 7.2 단위

```text
CPU
  1    = CPU 1개
  500m = 0.5 CPU
  1m   = 0.001 CPU (최소 단위)

메모리
  Ki, Mi, Gi  1,024의 거듭제곱
  k, M, G     1,000의 거듭제곱
  64Mi = 67,108,864 바이트
  64M  = 64,000,000 바이트
```

CPU 1은 노드가 인식하는 CPU 하나만큼의 처리 시간이다. 물리 머신에서는 논리 CPU 하나, 가상 머신에서는 가상 CPU 하나에 해당하고, 특정 코어를 독차지한다는 뜻은 아니다. 값은 절대량이라 코어가 많은 노드에서도 500m은 500m이다. 메모리에 소문자 `m`을 붙이면 밀리바이트라는 뜻이 되어, `400m`은 0.4바이트다. 십진 킬로는 소문자 `k`로 적는다.

### 7.3 Limits 초과 시 동작

| 리소스 | 넘으려 하면 | 왜 다른가 |
|:------|:----------|:---------|
| CPU | **스로틀링**. 느려지지만 죽지 않는다 | CPU는 시간을 나눠 쓰는 자원이라 기다리게 하면 된다(압축 가능한 자원) |
| 메모리 | 회수할 수 있는 메모리를 먼저 회수하고, 모자라면 **OOM Kill** | 쓰고 있는 메모리는 기다리게 해서 줄일 수 없다(압축할 수 없는 자원) |

CPU limit은 cgroup의 주기와 할당량으로 걸린다. CPU 할당 주기가 100ms라면 cgroup v2에서 limit 100m은 `cpu.max`가 `10000 100000`, 곧 한 주기에 컨테이너의 프로세스들이 합쳐 10ms까지 쓸 수 있다는 뜻이고, 다 쓰면 다음 주기까지 멈춘다. 코어 하나를 다 쓰려는 프로그램도 평균 0.1 CPU만 얻는다. 메모리는 limit에 닿으면 커널이 회수할 수 있는 메모리(파일 캐시 같은 것)부터 회수하고, 그래도 필요한 공간을 얻지 못하면 OOM 킬러가 프로세스를 죽인다. 그 때문에 컨테이너가 끝나면 종료 이유가 `OOMKilled`로 기록되고, 종료 코드 137은 SIGKILL(128 + 9)로 끝났다는 뜻이다. 컨테이너를 다시 시작하는지는 파드의 `restartPolicy`가 정한다.

파드 사양은 만든 뒤 고치지 않는 것이 원칙이지만 자원 필드는 예외다. 파드의 `resize` 하위 리소스로 실행 중인 컨테이너의 CPU와 메모리 requests, limits를 바꿀 수 있고, kubelet이 cgroup 값을 고친다. 컨테이너를 다시 시작해야 하는지는 자원별 `resizePolicy`(`NotRequired` 또는 `RestartContainer`)가 정한다. 다른 파드가 자리를 쓰고 있어 늘릴 수 없으면 변경은 보류되고(`Deferred`), 노드의 할당 가능량을 넘는 것처럼 그 노드에서 이룰 수 없는 변경은 `Infeasible`로 표시된다. QoS 클래스가 바뀌는 변경은 받아들여지지 않는다.

### 7.4 QoS 클래스

CPU와 메모리의 requests, limits 조합이 파드의 QoS 클래스를 정한다. 클래스는 파드의 `.status.qosClass`에 적힌다. 아래 표는 파드 수준의 자원 설정 없이 컨테이너마다 값을 적는 경우이고, init 컨테이너도 판정에 들어간다.

| 클래스 | 조건 | 메모리 압박 때 | 왜 |
|:------|:-----|:-----------|:---|
| Guaranteed | 모든 컨테이너가 CPU와 메모리 둘 다 limits를 갖고, requests가 limits와 같다 | 메모리 사용이 requests를 넘기 어렵다 | 약속한 만큼만 쓰므로 예측할 수 있다 |
| Burstable | Guaranteed가 아니고, 어느 컨테이너든 CPU나 메모리의 requests 또는 limits가 있다 | requests를 넘었는지에 따라 달라진다 | 약속보다 더 쓸 수 있다 |
| BestEffort | 어느 컨테이너에도 CPU와 메모리의 requests, limits가 없다 | 메모리를 조금만 써도 requests를 넘는다 | 아무 약속이 없다 |

kubelet은 노드의 가용 메모리나 디스크 여유가 퇴거 임계값 아래로 내려가면 파드를 골라 내보낸다. 디스크 압박에서는 그 전에 쓰지 않는 이미지와 끝난 컨테이너를 정리해 공간을 되찾을 수 있는지 먼저 보고, 그래도 압박이 풀리지 않을 때 파드를 내보낸다. 순서는 QoS 클래스에 고정되어 있지 않다. 메모리 압박에서는 메모리 사용량이 requests를 넘었는가, 파드의 우선순위(10절), 사용량이 requests를 넘은 양을 차례로 비교한다. 그래서 requests가 없는 BestEffort 파드는 첫 기준에서 앞에 서고, requests와 limits가 같은 Guaranteed 파드는 뒤에 남는다. 하지만 requests를 넘은 Burstable 파드가 우선순위가 높은 BestEffort 파드보다 먼저 골라질 수도 있다. 디스크 여유 공간이 모자랄 때는 QoS 클래스와 상관없이 `ephemeral-storage`의 requests와 사용량, 파드 우선순위로 비교한다. 커널 OOM 킬러가 죽일 프로세스를 고를 때 쓰는 점수 조정값(`oom_score_adj`)도 kubelet이 클래스에 따라 정한다.

### 7.5 LimitRange

네임스페이스 안에서 컨테이너 자원의 기본값과 상하한을 정한다. admission 단계(13절)에서 파드 생성 요청을 **고쳐** 넣고 **막는다.**

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: resource-limits
  namespace: default
spec:
  limits:
  - type: Container
    default:           # limits 기본값
      cpu: "500m"
      memory: "256Mi"
    defaultRequest:    # requests 기본값
      cpu: "100m"
      memory: "128Mi"
    max:
      cpu: "2"
      memory: "1Gi"
    min:
      cpu: "50m"
      memory: "64Mi"
```

이 LimitRange가 있는 네임스페이스에서 자원을 적지 않은 컨테이너는 requests로 CPU 100m과 메모리 128Mi, limits로 CPU 500m과 메모리 256Mi를 받는다. CPU limit을 3으로 적은 컨테이너는 `max`를 넘으므로 파드 생성이 거절된다. 채우는 일은 Mutating 단계에서, 막는 일은 Validating 단계에서 한다.

{{< callout type="info" >}}
LimitRange를 새로 만들거나 바꿔도 이미 실행 중인 파드의 자원 값은 바뀌지 않는다. 기본값과 상하한은 **새로 만드는 파드**에 적용되고, 실행 중인 파드의 자원을 바꾸는 요청(7.3의 resize)도 상하한 검사를 받을 수 있다. 채워 넣은 기본값이 사용자가 적은 값과 어긋날 수도 있다. 컨테이너가 CPU requests 700m만 적었는데 기본 limit 500m이 채워지면 requests가 limits보다 커져 파드가 거절된다.
{{< /callout >}}

### 7.6 ResourceQuota

네임스페이스 전체의 총량을 막는다.

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute-quota
  namespace: backend-team
spec:
  hard:
    requests.cpu: "20"
    requests.memory: "40Gi"
    limits.cpu: "50"
    limits.memory: "100Gi"
    pods: "50"
```

`requests.cpu: "1"`, `pods: "5"`인 quota만 있는 네임스페이스에 파드를 차례로 만들면 이렇게 된다.

| 순서 | 파드의 자원 | 결과 | 왜 |
|:-----|:----------|:-----|:---|
| 1 | CPU requests 600m | 만들어진다 | 사용량 600m이 한도 1 안이다 |
| 2 | CPU requests 600m | 거절 | 더하면 1,200m으로 한도를 넘는다 |
| 3 | 자원을 적지 않음 | 거절 | `requests.cpu`를 세는 네임스페이스에서는 값이 없는 파드를 셀 수 없다 |

셋째 줄이 LimitRange와 ResourceQuota를 함께 쓰는 이유다. LimitRange의 `defaultRequest`가 값을 채워 주면 사용자가 자원을 적지 않아도 파드가 만들어지고, quota는 채워진 값으로 센다. 요청을 받아들일지는 API 서버의 admission이 검사하고, 네임스페이스의 사용량 집계는 컨트롤 플레인의 quota 컨트롤러가 다시 맞춘다. quota는 CPU와 메모리 말고도 오브젝트 개수(`pods`, `count/deployments.apps` 같은 것)를 세고, 범위(scope)를 걸면 특정 우선순위 클래스 파드의 자원 총량만 따로 제한하거나, BestEffort 파드의 개수만 따로 제한할 수도 있다.

### 7.7 확장 자원

CPU와 메모리 말고도 노드는 `example.com/gpu`처럼 도메인으로 시작하는 이름의 **확장 자원**을 알릴 수 있다. 장치 플러그인이 kubelet에 장치 수를 등록하는 것이 확장 자원을 알리는 한 방법이고, 그러면 그 자원이 노드의 용량과 할당 가능량에 나타나고, 스케줄러는 CPU처럼 requests 합으로 센다.

```yaml
resources:
  limits:
    example.com/gpu: 1
```

확장 자원은 정수로만 요청하고 노드의 양보다 더 내줄 수 없다. 그래서 requests와 limits를 둘 다 적는다면 같아야 하고, 위처럼 limits만 적으면 requests도 같은 값이 된다. 장치를 개수가 아니라 속성으로 골라야 한다면 동적 자원 할당(DRA)의 ResourceClaim으로 요청하는 방법도 있다.

---

## 8. DaemonSet

### 8.1 개념

모든 노드, 또는 조건을 만족하는 노드마다 파드를 **하나씩** 둔다. 조건에 맞는 노드가 클러스터에 들어오면 그 노드의 파드가 생기고, 노드가 빠지면 그 파드는 지워진다.

### 8.2 용도

| 용도 | 예 | 왜 DaemonSet인가 |
|:-----|:---|:---------------|
| 노드 지표 수집 | 노드의 CPU, 메모리, 디스크 상태를 읽는 에이전트 | 노드의 로컬 상태를 직접 읽는 에이전트를 노드마다 하나씩 둔다 |
| 로그 수집 | 노드의 컨테이너 로그 파일을 읽어 보내는 에이전트 | 로그 파일이 노드 디스크에 있다 |
| 네트워킹 | kube-proxy, 네트워크 플러그인의 노드 에이전트 | 노드의 패킷 처리 규칙을 고친다 |
| 스토리지 | CSI 노드 플러그인 | 볼륨을 그 노드에 마운트한다 |

### 8.3 정의 예

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: monitoring-daemon
spec:
  selector:
    matchLabels:
      app: monitoring-agent
  template:
    metadata:
      labels:
        app: monitoring-agent
    spec:
      containers:
      - name: agent
        image: example/agent:1.0
        resources:
          requests:
            cpu: "100m"
            memory: "128Mi"
```

### 8.4 노드마다 하나가 되는 방법

DaemonSet 컨트롤러는 스케줄러를 우회하지 않는다. 대상 노드마다 파드를 하나 만들면서 그 파드에 **그 노드만 허용하는 node affinity**를 넣고, 배치는 기본 스케줄러가 한다. node-2를 맡은 파드에는 이런 조건이 들어간다.

```yaml
affinity:
  nodeAffinity:
    required…Execution:
      nodeSelectorTerms:
      - matchFields:
        - key: metadata.name
          operator: In
          values: ["node-2"]
```

`matchFields`는 라벨이 아니라 노드 오브젝트의 필드(`metadata.name`)를 보는 조건이다. 템플릿에 적은 node affinity는 컨트롤러가 대상 노드를 고를 때 쓰이고, 만들어진 파드에서는 이 노드 이름 조건으로 바뀐다. `nodeSelector: {size: large}`를 준 DaemonSet은 그 라벨이 있는 노드에만 파드를 둔다.

컨트롤러는 3.5의 노드 상태 taint를 견디는 toleration도 함께 넣는다.

| toleration | effect | 왜 |
|:-----------|:-------|:---|
| `not-ready`, `unreachable` | NoExecute, 시간 제한 없음 | 노드가 아파도 그 노드의 에이전트는 남아 있어야 한다 |
| `disk-pressure`, `memory-pressure`, `pid-pressure` | NoSchedule | 압박을 받는 노드에서도 에이전트가 떠야 한다 |
| `unschedulable` | NoSchedule | cordon한 노드에도 에이전트는 필요하다 |
| `network-unavailable` | NoSchedule. 호스트 네트워크를 쓰는 파드에만 | 파드 네트워크를 만드는 에이전트 자신은 그 네트워크가 없을 때 떠야 한다 |

{{< callout type="warning" >}}
DaemonSet과 Deployment는 **배치 모델이 다르다.** DaemonSet에는 `replicas`가 없고 대상 노드 수가 곧 파드 수다. 자동으로 들어가는 toleration은 노드 **상태** taint들뿐이어서, 사람이 건 `NoSchedule`이나 `NoExecute` taint(kubeadm이 컨트롤 플레인 노드에 거는 taint 포함)가 있는 노드에 DaemonSet 파드를 두려면 그 taint를 견디는 toleration을 템플릿에 직접 적어야 한다.
{{< /callout >}}

| 항목 | DaemonSet | ReplicaSet | StatefulSet | 왜 다른가 |
|:-----|:----------|:-----------|:------------|:---------|
| 파드 수 | 대상 노드 수 | `replicas` | `replicas` | DaemonSet은 노드에 딸린 일을 한다 |
| 노드 선택 | 노드마다 하나, 노드 이름 조건으로 고정 | 스케줄러 | 스케줄러 | DaemonSet 파드는 놓일 노드가 정해져 있다 |
| 노드가 추가되면 | 파드가 생긴다 | 변화 없음 | 변화 없음 | 개수가 노드에 묶여 있는지의 차이 |
| 파드 이름 | 임의 | 임의 | 순서 번호가 붙은 고정 이름 | StatefulSet은 파드마다 정체성을 지킨다 |

---

## 9. Static Pods

### 9.1 개념

kubelet이 **API 서버 없이** 노드의 디렉터리에 있는 매니페스트 파일을 읽어 직접 띄우는 파드다. 첫째 원리에서 노드를 정하는 쪽이 kubelet 자신인 경우다. 스케줄러도, `nodeName`을 적는 사람도 없이, 파일이 놓인 노드의 kubelet이 매니페스트를 읽어 자기 노드 이름을 `nodeName`에 넣고 그 노드에 띄운다. 그래서 컨트롤 플레인 자신을 띄우는 데 쓴다. API 서버를 파드로 띄우려면 API 서버 없이 뜨는 파드가 필요하다. 정적 파드는 API 서버 바깥에서 만들어지므로 ConfigMap, Secret, ServiceAccount 같은 다른 API 오브젝트를 참조할 수 없다.

### 9.2 설정

kubelet 설정의 `staticPodPath`가 그 디렉터리다.

```yaml
# kubelet 설정 파일
staticPodPath: /etc/kubernetes/manifests
```

kubeadm의 기본인 로컬 etcd 구성으로 만든 클러스터에서는 컨트롤 플레인 노드의 이 디렉터리에 etcd, kube-apiserver, kube-controller-manager, kube-scheduler 네 매니페스트가 있다.

### 9.3 동작

```text
kubelet이 디렉터리를 지켜본다
  파일이 생기면   ▶ 파드를 만든다
  파일이 바뀌면   ▶ 파드를 다시 만든다
  파일이 없어지면 ▶ 파드를 지운다
```

kubelet은 디렉터리의 변경을 감시하고 주기적으로도 다시 읽는다. 그래서 컨트롤 플레인 구성 요소의 매니페스트를 고치면 kubelet이 그 구성 요소를 새 설정으로 다시 띄우고, 매니페스트를 디렉터리 밖으로 옮기면 그 파드가 내려가며, 되돌려 놓으면 다시 뜬다.

### 9.4 Mirror Pod

kubelet은 자기가 띄운 정적 파드를 API 서버에 **미러 파드**로 올려 `kubectl get`에 보이게 한다. 미러 파드의 이름은 `<파드 이름>-<노드 이름>`이라 node-1의 `static-web`은 `static-web-node-1`이 되고, `ownerReferences`는 그 Node를 가리키며, 어노테이션 `kubernetes.io/config.mirror`가 미러임을 표시한다.

| 항목 | 설명 | 왜 |
|:-----|:-----|:---|
| 미러 파드 | API 서버에 보이는 정적 파드의 사본 | 정적 파드도 `kubectl get`, `kubectl logs`로 보고 싶다 |
| 이름 | `<파드 이름>-<노드 이름>` | 같은 파일을 여러 노드에 두면 이름이 겹친다 |
| `kubectl delete` | 미러만 지워지고 kubelet이 다시 만든다. 컨테이너는 그대로 돈다 | 진짜 정의는 노드의 파일이다 |
| 고치기, 지우기 | 노드의 파일을 고치고 지운다 | 파일이 없어지면 파드와 미러가 함께 사라진다 |

### 9.5 Static Pod vs DaemonSet

| 구분 | Static Pod | DaemonSet | 왜 다른가 |
|:-----|:----------|:----------|:---------|
| 만드는 주체 | 노드의 kubelet | DaemonSet 컨트롤러가 만들고 스케줄러가 배치 | 정적 파드는 컨트롤 플레인 없이도 떠야 한다 |
| API 서버 | 없어도 뜬다. 미러는 API 서버가 있어야 보인다 | 있어야 한다 | 정의가 어디에 있는가의 차이다 |
| 관리 단위 | 노드마다 놓은 파일 | 클러스터의 오브젝트 하나 | 정적 파드는 노드마다 따로 관리한다 |
| API 서버의 admission | 정적 파드의 실행에는 관여하지 않는다. 미러 파드를 만드는 요청은 검사를 받는다 | 파드 생성 때 거친다 | 정적 파드의 실행은 API 서버가 정하지 않는다 |
| 용도 | 컨트롤 플레인 구성 요소 | 노드마다 도는 에이전트 | 위의 차이가 그대로 쓰임새가 된다 |

---

## 10. Priority Classes

둘째 원리의 마지막 방향, 파드 사이의 서열이다. 자리가 없을 때 누가 비키는가.

### 10.1 개념

우선순위가 높은 파드가 갈 곳이 없으면 스케줄러는 우선순위가 낮은 파드를 내보내면 놓일 수 있는 노드가 있는지 찾고, 그런 노드가 있으면 낮은 파드를 **선점(preempt)** 해 자리를 만든다. 낮은 파드를 내보내도 라벨, taint, 볼륨 조건을 맞출 수 없다면 선점하지 않는다(4.1). 선점은 낮은 파드를 지우는 것이고, 삭제는 종료 유예 기간을 지킨다. 우선순위는 대기열 순서에도 쓰여 높은 파드가 먼저 스케줄링되고, 7.4의 노드 압박 퇴거에서도 기준이 된다.

### 10.2 값 범위

| 이름 | 값 | 왜 |
|:-----|:---|:---|
| 사용자 정의 클래스 | 10억(1,000,000,000) 이하의 32비트 정수 | 그보다 큰 값은 시스템 클래스용으로 남겨 둔다 |
| `system-cluster-critical` | 2,000,000,000 | 클러스터 DNS처럼 클러스터 전체에 꼭 필요한 파드 |
| `system-node-critical` | 2,000,001,000 | 노드마다 꼭 필요한 파드. 노드가 돌아야 그 위의 것도 도니 더 높다 |
| 클래스를 적지 않은 파드 | `globalDefault: true`인 클래스가 있으면 그 값, 없으면 0 | 기본값을 클러스터 단위로 정할 수 있게 한다 |

두 시스템 클래스는 클러스터에 미리 만들어져 있다.

### 10.3 PriorityClass 정의

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 1000
globalDefault: false
preemptionPolicy: PreemptLowerPriority
description: "critical apps"
```

### 10.4 Pod 적용

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: critical-app
spec:
  priorityClassName: high-priority
  containers:
  - name: app
    image: example/app:1.0
```

파드를 만들 때 admission이 클래스 이름을 정수 값으로 바꿔 파드의 `spec.priority`에 넣는다. 스케줄러와 kubelet은 이 값으로 비교한다. PriorityClass의 값은 만든 뒤 바꿀 수 없고, 클래스를 지워도 이미 만들어진 파드의 값은 그대로다. 지운 클래스의 이름으로는 새 파드를 만들 수 없다.

### 10.5 선점이 일어나는 순서

```text
높은 파드: 후보 노드 없음
   │
   ▼
선점 계산 (PostFilter)
  노드마다 낮은 파드를 빼 보고
  들어갈 노드와 희생자를 고른다
   │
   ▼
희생자 삭제 요청, 후보 노드 지명
(높은 파드의 nominatedNodeName)
   │
   ▼
자리가 비면 높은 파드를 다시 스케줄링
```

PodDisruptionBudget(PDB)은 노드 비우기 같은 자발적인 중단 때 유지할 파드 수나 허용할 중단 수를 정하는 규칙이다. 스케줄러는 PDB를 어기지 않는 희생자를 먼저 찾고, 희생자의 우선순위가 낮고 수가 적은 노드를 고른다. 어기지 않는 방법이 없으면 PDB를 어기고도 선점한다. 희생자에게는 종료 유예 기간이 주어지고, 높은 파드는 희생자가 끝나 자리가 빌 때까지 기다린다. `nominatedNodeName`은 선점으로 비우려는 후보 노드를 나타낼 뿐 최종 배치를 보장하지 않아서, 그 사이 다른 노드에 자리가 나면 높은 파드는 그쪽에 놓일 수도 있다. 희생된 파드가 Deployment의 것이면 대체 파드가 만들어지지만 갈 곳이 없으면 Pending에 남는다. 선점은 클러스터의 자원 총량을 늘리지 않는다. 낮은 파드가 차지하던 자리를 높은 파드에 **내줄** 뿐이다.

### 10.6 Preemption Policy

| 정책 | 동작 | 왜 |
|:-----|:-----|:---|
| `PreemptLowerPriority`(기본) | 낮은 파드를 내보내고 들어간다 | 중요한 것이 먼저 돌아야 한다 |
| `Never` | 다른 파드를 내보내지 않고 자리가 나기를 기다린다. 대기열에서는 우선순위대로 앞에 선다 | 중요하지만 남을 내보낼 만큼은 아닌 배치 작업 |

`preemptionPolicy: Never`인 파드도 더 높은 우선순위 파드에게는 선점될 수 있다. 정책은 이 파드가 남을 내보내는지만 정한다.

---

## 11. Multiple Schedulers

`spec.schedulerName`은 "이 파드를 어느 스케줄러 프로파일이 배치하나"다. 적지 않으면 `default-scheduler`가 채워진다. kube-scheduler는 자기가 맡은 프로파일 이름과 같은 파드만 처리하므로, 어느 스케줄러도 맡지 않은 이름을 적은 1.2절의 `schedulerName: nobody` 파드는 Pending에 남는다. 그 이름을 맡은 스케줄러가 뜨면 그때 배치된다.

### 11.1 두 번째 스케줄러 배포

kube-scheduler를 하나 더 띄우되 설정 파일로 다른 이름을 맡긴다.

```yaml
apiVersion:
  kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
- schedulerName: my-scheduler
leaderElection:
  leaderElect: false
```

이 설정으로 kube-scheduler를 클러스터 안의 Deployment로 띄운다면, 그 파드의 ServiceAccount에 파드와 노드를 읽고 Binding을 만들 권한을 RBAC으로 주어야 한다. 기본 스케줄러용 ClusterRole인 `system:kube-scheduler`와 `system:volume-scheduler`를 묶어 주는 방법이 있다. 인스턴스가 하나면 리더를 뽑을 상대가 없어 리더 선출을 끈다. 같은 스케줄러의 복제본을 여러 개 띄우면 리더 선출을 켜서 하나만 일하게 하고, 이때 리더 선출에 쓰는 Lease는 기본 스케줄러의 것과 이름이 달라야 서로 경쟁하지 않고, 그 ServiceAccount에는 자기 Lease를 읽고 갱신할 권한이 있어야 한다.

### 11.2 파드에서 지정

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
spec:
  schedulerName: my-scheduler
  containers:
  - name: web
    image: example/web:1.0
```

### 11.3 스케줄러가 여럿일 때

파드의 `Scheduled` 이벤트에는 그 파드를 배치한 스케줄러의 이름이 기록 주체로 남는다. 스케줄러들은 각자 노드의 남은 자리를 따로 계산하므로, 둘이 같은 노드의 같은 여유를 동시에 쓰려 할 수 있다. 그렇게 넘친 파드는 노드의 kubelet이 받아들일 때 검사해 실패로 돌린다(1.2). 규칙만 다르면 되는 경우라면 스케줄러를 둘 띄우지 않고 다음 절의 프로파일로 한 스케줄러 안에서 나눌 수 있다.

---

## 12. Scheduler Framework와 Profiles

1절의 세 단계는 실제로는 플러그인이 끼어드는 확장점의 사슬이다.

### 12.1 확장점

```text
[대기열]
PreEnqueue, QueueSort
   │
   ▼
[스케줄링 사이클: 파드 하나씩]
PreFilter, Filter
   │ 후보가 없으면 PostFilter
   ▼
PreScore, Score, NormalizeScore
   │
   ▼
Reserve, Permit
   │
[바인딩 사이클: 파드마다 따로]
   ▼
PreBind, Bind, PostBind
```

| 확장점 | 하는 일 | 왜 이 자리인가 |
|:------|:-------|:-------------|
| PreEnqueue | 파드가 스케줄링을 시도할 수 있는 상태인지 본다 | 1.1의 `schedulingGates`가 남은 파드는 시도하지 않고 기다리게 한다 |
| QueueSort | 대기열 정렬. 기본은 우선순위 순 | 10절의 "높은 파드가 먼저"가 여기서 정해진다 |
| PreFilter, Filter | 못 갈 노드를 지운다 | 1절의 Filtering |
| PostFilter | 후보가 없을 때만 돈다. 기본 구현이 선점 | 자리를 만드는 마지막 수단 |
| PreScore, Score, NormalizeScore | Score에서 노드별 점수를 계산하고, 필요하면 NormalizeScore에서 0에서 100 사이로 조정한다. 그 점수에 플러그인 가중치를 곱해 더한다 | 척도가 다른 점수를 더하려면 범위가 같아야 한다 |
| Reserve, Permit | 플러그인이 관리하는 상태(볼륨 같은 것)를 이 파드 몫으로 미리 갱신하고, 바인딩을 허락하거나 미루거나 거절한다 | 바인딩이 끝나기 전에 다음 결정이 같은 자원을 쓰지 않게 하고, 여러 파드를 함께 띄워야 할 때 기다리게 한다 |
| PreBind, Bind, PostBind | 볼륨 준비 같은 사전 작업, 1.2의 Binding API 호출, 뒷정리 | 결정을 기록한다 |

스케줄링 사이클은 한 번에 한 파드씩 돌고, 바인딩 사이클은 파드마다 따로 돌아 여러 개가 동시에 진행될 수 있다. 스케줄러는 고른 노드에 이 파드가 놓였다고 캐시에 먼저 반영하고 다음 파드로 넘어간다. 결정은 앞 결정이 반영된 상태를 알아야 하므로 순서가 필요하고, 기록은 API 서버의 응답을 기다리는 일이라 다음 파드의 결정을 막을 이유가 없다. 바인딩이 실패하면 잡아 둔 자원을 풀고 파드를 대기열로 돌린다.

### 12.2 기본 플러그인

| 플러그인 | 하는 일 | 왜 필요한가 |
|:--------|:-------|:-----------|
| NodeResourcesFit | requests가 노드의 남은 자리에 들어가는지 거르고, 점수 전략(기본 `LeastAllocated`)으로 점수를 매긴다 | 7절의 requests가 배치를 정하는 자리다 |
| NodeName, NodeUnschedulable | `nodeName`이 맞지 않는 노드와 cordon된 노드를 거른다. `unschedulable` taint를 견디는 파드는 cordon된 노드도 통과한다 | 1.2와 3.5의 `unschedulable` |
| NodeAffinity | `nodeSelector`와 node affinity로 거르고 선호 점수를 매긴다 | 4절, 5절 |
| TaintToleration | 견디지 못하는 NoSchedule, NoExecute taint가 있는 노드를 거르고, PreferNoSchedule은 점수로 다룬다 | 3절 |
| InterPodAffinity | 파드 어피니티와 안티 어피니티 | 5.6 |
| PodTopologySpread | 범위 사이 개수 차이. 기본 제약도 여기서 적용된다 | 5.7 |
| NodeResourcesBalancedAllocation | 파드를 놓은 뒤 CPU와 메모리의 할당 가능량 대비 requests 비율이 고르게 되는 노드에 점수를 더 준다 | 한 자원만 남고 다른 자원은 바닥난 노드를 줄인다 |
| ImageLocality | 이미지가 이미 있는 노드에 점수를 더 준다 | 이미지를 내려받는 시간을 줄인다 |
| VolumeBinding, VolumeZone 등 | 파드가 요청한 볼륨을 후보 노드에서 쓸 수 있는지 본다. 볼륨 바인딩을 파드 배치까지 미루는 경우 VolumeBinding이 고른 노드에 맞춰 볼륨을 바인딩하거나 만들게 한다 | 볼륨은 노드나 영역에 묶일 수 있다 |
| DefaultPreemption | 후보가 없을 때 선점한다 | 10절 |
| PrioritySort, DefaultBinder | 대기열 정렬, Binding 호출 | 10절과 1.2 |
| SchedulingGates | 게이트가 남은 파드의 스케줄링을 미룬다 | 1.1 |

이 장에서 본 배치 필드는 각각 이 표의 플러그인이 읽는다. 노드가 많으면 스케줄러는 모든 노드를 다 거르지 않을 수 있다. `percentageOfNodesToScore`와 최소 후보 수로 찾을 후보 수를 정하고, 그만큼 후보를 찾으면 거르기를 멈추고 그 후보들만 점수를 매긴다. 기본 비율은 클러스터가 클수록 작아지고, 노드가 적은 클러스터나 후보가 모자란 경우에는 모든 노드를 검사한다. 그래서 고른 노드가 클러스터 전체에서 점수가 가장 높은 노드라는 보장은 없고, 대신 큰 클러스터에서도 결정이 빠르다.

### 12.3 다중 프로파일

바이너리 하나에 이름이 다른 프로파일을 여러 개 두고, 파드는 `schedulerName`으로 프로파일을 고른다. 모든 프로파일은 대기열 하나를 함께 쓰므로 같은 QueueSort 플러그인과 같은 설정을 써야 한다.

```yaml
apiVersion:
  kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
- schedulerName: default-scheduler
- schedulerName: no-scoring-scheduler
  plugins:
    preScore:
      disabled:
      - name: "*"
    score:
      disabled:
      - name: "*"
- schedulerName: bin-packing
  pluginConfig:
  - name: NodeResourcesFit
    args:
      scoringStrategy:
        type: MostAllocated
        resources:
        - name: cpu
          weight: 1
        - name: memory
          weight: 1
```

두 번째 프로파일은 점수 단계를 모두 끄므로 거르기를 통과한 노드 가운데 아무 곳에나 놓는다. 세 번째 프로파일은 NodeResourcesFit의 점수 전략을 `MostAllocated`로 바꾼다. 기본 `LeastAllocated`는 많이 비어 있는 노드를 선호해 파드를 흩고, `MostAllocated`는 이미 많이 찬 노드를 선호해 모은다(14절의 빈 패킹).

---

## 13. Admission Controllers

셋째 원리의 마지막 조각이다. 7.5와 7.6에서 파드 요청을 고치고 막은 것, 3.5에서 toleration을 넣어 준 것, 10.4에서 우선순위 값을 채운 것이 모두 이 단계다.

### 13.1 요청 처리 흐름

오브젝트를 만드는 요청의 주요 처리 순서다.

```text
요청 (kubectl, 컨트롤러, kubelet)
   │
   ▼
인증 (Authentication)  누구인가
   │
   ▼
인가 (Authorization)   해도 되는가
   │
   ▼
Mutating admission     고친다
   │
   ▼
오브젝트 검증
   │
   ▼
Validating admission   검사한다
   │
   ▼
etcd에 저장
```

admission은 오브젝트를 만들거나 바꾸거나 지우는 요청과 `exec` 같은 연결 요청에 끼어든다. 읽기 요청(get, list, watch)은 거치지 않는다. 어느 단계에서든 하나가 거절하면 요청 전체가 거절되고, 그 요청의 변경은 etcd에 저장되지 않는다.

### 13.2 유형과 순서

| 유형 | 하는 일 | 예 | 왜 이 순서인가 |
|:-----|:-------|:---|:-------------|
| Mutating | 요청을 고친다 | 기본값 채우기, toleration이나 볼륨 넣기 | 검사보다 먼저 해야 검사가 최종 모습을 본다 |
| Validating | 고치지 않고 허용하거나 거절한다 | 한도 초과, 정책 위반 거절 | 모든 수정이 끝난 뒤에 봐야 수정으로 검사를 피할 수 없다 |

LimitRanger가 requests를 채운 뒤에 ResourceQuota가 그 값을 센다. 고치는 것이 먼저인 이유다.

### 13.3 주요 내장 컨트롤러

| 컨트롤러 | 유형 | 하는 일 | 왜 필요한가 |
|:--------|:-----|:-------|:-----------|
| LimitRanger | Mutating, Validating | 컨테이너 자원 기본값을 채우고 상하한을 검사한다(7.5) | 값이 없는 파드와 너무 큰 파드를 네임스페이스 규칙으로 다룬다 |
| ResourceQuota | Validating | 네임스페이스 총량을 넘는 요청을 거절한다(7.6) | 한 네임스페이스가 클러스터를 다 쓰지 못하게 한다 |
| DefaultTolerationSeconds | Mutating | `not-ready`, `unreachable`을 300초 견디는 toleration을 넣는다(3.5) | 노드 장애 taint를 파드가 견디는 기본 시간을 정한다 |
| TaintNodesByCondition | Mutating | 새로 만들어지는 Node에 `not-ready:NoSchedule` taint를 붙인다 | 준비를 마치기 전의 노드에 파드가 놓이지 않게 한다 |
| Priority | Mutating, Validating | `priorityClassName`을 정수 값으로 바꿔 넣고, 없는 클래스를 거절한다(10.4) | 스케줄러와 kubelet은 이름이 아니라 값으로 비교한다 |
| NodeRestriction | Validating | kubelet이 자기 Node 오브젝트와 자기 노드에 놓인 파드만 고치게 한다 | 노드 하나가 뚫려도 다른 노드의 오브젝트를 건드리지 못하게 한다 |
| PodSecurity | Validating | 네임스페이스 라벨에 적힌 파드 보안 기준(Pod Security Standards)으로 파드를 검사한다 | 위험한 파드 설정을 네임스페이스 단위로 막는다 |
| ServiceAccount | Mutating, Validating | 생략한 ServiceAccount를 채우고 지정한 계정이 있는지 확인하며, 자동 마운트가 허용되면 API 접근용 토큰 볼륨을 넣는다 | 파드가 자기 신원으로 API 서버에 접근하게 한다 |
| DefaultStorageClass | Mutating | StorageClass를 적지 않은 PVC에 기본 클래스를 넣는다 | 사용자가 스토리지 종류를 몰라도 볼륨을 요청하게 한다 |
| NamespaceLifecycle | Validating | 없거나 지워지는 중인 네임스페이스에 오브젝트를 만들지 못하게 하고, 시스템 네임스페이스의 삭제를 막는다 | 지워지는 네임스페이스에 새 오브젝트가 남지 않게 한다 |
| MutatingAdmissionWebhook, ValidatingAdmissionWebhook | Mutating / Validating | 등록된 외부 웹훅을 부른다(13.5) | 내장 컨트롤러 밖의 규칙을 붙인다 |
| ValidatingAdmissionPolicy | Validating | CEL 규칙을 API 서버 안에서 평가한다(13.6) | 웹훅 서버 없이 정책을 적는다 |

위 표의 컨트롤러는 NodeRestriction을 빼면 API 서버에서 기본으로 켜진다.

### 13.4 활성화/비활성화

kube-apiserver의 `--enable-admission-plugins`에 적은 컨트롤러가 기본 묶음에 더해지고, `--disable-admission-plugins`에 적은 것이 빠진다. 실행 순서는 플래그에 적은 순서가 아니라 API 서버가 정한 순서를 따른다. kubeadm 클러스터에서는 API 서버가 정적 파드이므로(9절) 그 매니페스트의 플래그를 고치면 kubelet이 API 서버를 다시 띄운다. kubeadm은 API 서버를 띄울 때 `NodeRestriction`을 켠다.

### 13.5 Webhook

내장 컨트롤러로 적을 수 없는 규칙은 외부 서버에 묻는다. API 서버가 요청을 담은 AdmissionReview를 HTTPS로 보내고, 허용이나 거절, Mutating 웹훅이라면 고칠 내용(JSON 패치)을 받는다.

```yaml
apiVersion:
  admissionregistration.k8s.io/v1
kind: ValidatingWebhookConfiguration
metadata:
  name: pod-policy
webhooks:
- name: pod-policy.example.com
  clientConfig:
    service:
      namespace: default
      name: webhook-service
      path: /validate
    caBundle: <base64 CA>
  rules:
  - apiGroups: [""]
    apiVersions: ["v1"]
    operations: ["CREATE"]
    resources: ["pods"]
  admissionReviewVersions: ["v1"]
  sideEffects: None
```

웹훅을 쓰면 웹훅 서버가 응답하지 않을 때의 동작도 정해야 한다. 웹훅 호출에 실패하면 `failurePolicy: Fail`(기본)은 웹훅의 `rules`에 해당하는 요청을 내용과 상관없이 거절하고, `Ignore`는 그 호출 실패를 무시한 채 나머지 검사를 계속한다. 웹훅이 응답으로 거절한 경우에는 두 설정 모두 거절을 따른다. 그래서 서버 없이 규칙만 적는 방법도 있다.

### 13.6 ValidatingAdmissionPolicy (CEL)

규칙을 CEL 표현식으로 적어 API 서버 안에서 평가하고, 바인딩으로 적용 범위와 위반 시 동작을 정한다. "파드에 `team` 라벨이 있어야 한다"를 `policy: team-label` 라벨이 붙은 네임스페이스에 거는 예다.

```yaml
apiVersion:
  admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: require-team-label
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
    - apiGroups: [""]
      apiVersions: ["v1"]
      operations: ["CREATE"]
      resources: ["pods"]
  validations:
  - expression: >-
      has(object.metadata.labels) &&
      'team' in object.metadata.labels
    message: "team label required"
---
apiVersion:
  admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: require-team-label
spec:
  policyName: require-team-label
  validationActions: [Deny]
  matchResources:
    namespaceSelector:
      matchLabels:
        policy: team-label
```

바인딩된 네임스페이스에서 `team` 라벨이 없는 파드를 만들면 `message`의 문구와 함께 거절되고, 라벨이 있는 파드는 만들어진다. 정책의 `failurePolicy`는 규칙을 평가하다 오류가 났을 때의 동작이고, 규칙을 어겼을 때의 동작은 바인딩의 `validationActions`(`Deny`, `Warn`, `Audit`)가 정한다. 고치는 쪽의 짝은 MutatingAdmissionPolicy다.

---

## 14. 비용과 배치의 균형

파드를 적은 수의 노드에 모으면 비울 수 있는 노드가 생겨 비용을 줄일 여지가 생기고, 여러 노드와 가용 영역에 나누면 한 곳의 장애로 함께 잃는 복제본이 줄어든다. 둘은 서로 부딪치고, 이 장의 장치들은 그 사이 어디에 설지를 적는 도구다.

### 14.1 고려 축

| 축 | 얻는 것 | 치르는 것 | 왜 부딪치나 |
|:---|:-------|:---------|:-----------|
| 빈 패킹 | 이미 찬 노드에 모아 비울 수 있는 노드를 만든다(`MostAllocated`, 12.3). 노드를 실제로 줄이는 것은 14.2의 오토스케일러다 | 노드 하나가 죽을 때의 영향 | 모아 두면 노드를 줄이기 쉽지만 한 노드에 많은 파드가 걸린다 |
| 회수될 수 있는 할인 노드 | 낮은 요금 | 짧은 예고 뒤 노드가 사라진다 | 노드가 사라지면 그 파드들은 다른 노드에 다시 놓여야 한다 |
| 가용 영역 분산 | 영역 하나의 장애로 함께 잃는 복제본이 줄어든다 | 영역마다 남겨 두는 자리, 영역을 넘는 트래픽 | 영역마다 파드를 두어야 하고, 요청이 다른 영역의 파드로 갈 수 있다 |
| 노드 풀 분리 | 워크로드에 맞는 노드 종류 | 풀마다 남는 자리 | 풀이 많을수록 쓰지 못하는 빈 조각이 늘어난다 |

### 14.2 노드 수를 바꾸는 컨트롤러

**노드 오토스케일러**는 `Insufficient cpu` 같은 이유로 스케줄링되지 못한 파드를 노드 추가의 신호로 삼는다. 더할 수 있는 노드가 그 파드의 requests와 배치 제약을 만족하는지 따져 노드를 더하고, 파드들을 다른 노드로 옮겨도 되는 노드는 비워 뺀다. 이때 자원의 기준은 실제 사용량이 아니라 requests다. requests를 부풀린 파드는 노드를 낭비하며 늘리고, 작게 적은 파드는 노드를 빽빽하게 채워 서로 자원을 다툰다. 오토스케일러에 따라 미리 정한 노드 그룹 안에서 개수만 바꾸기도 하고, Pending 파드의 requests와 제약에 맞는 노드 종류를 골라 바로 만들기도 한다.

스케줄러는 새 파드를 놓을 때 이미 놓인 파드의 requests, 라벨, 위치를 참고하지만, 이미 놓인 파드를 균형이나 라벨 변경을 이유로 다른 노드로 옮기지는 않는다(5.2의 `IgnoredDuringExecution`). 시간이 지나 노드 사이 균형이 깨지거나, 라벨이 바뀌어 제약을 어기는 파드가 생겨도 그대로 둔다. 그런 파드를 찾아 퇴거시키는 별도의 재배치 컨트롤러를 두면 워크로드 컨트롤러가 대체 파드를 만들고 스케줄러가 그때의 조건으로 다시 놓는다.

```yaml
# 가용 영역별 균형 배치
spec:
  topologySpreadConstraints:
  - maxSkew: 1
    topologyKey:
      topology.kubernetes.io/zone
    whenUnsatisfiable: DoNotSchedule
    labelSelector:
      matchLabels:
        app: web
```

가용 영역 사이에 파드를 나누려면 5.7의 topology spread를 영역 라벨로 건다. 위 제약은 새 `app: web` 파드를 놓았을 때 그 영역의 개수가 대상 영역 가운데 가장 적은 기존 개수보다 1개 넘게 많아지면 그 영역을 후보에서 뺀다.

{{< callout type="info" >}}
회수될 수 있는 할인 노드에 `interruptible=true:NoSchedule` 같은 taint를 걸고 중단을 견디는 워크로드에만 toleration을 주면, 중단을 견디지 못하는 파드는 그 노드에 놓이지 않는다. 3절의 "toleration은 허락"이 여기서 정확히 원하는 동작이다. 견디는 파드는 할인 노드에도 다른 노드에도 갈 수 있다. 할인 노드로 모으고 싶다면 preferred node affinity로 그쪽에 점수를 더 준다.
{{< /callout >}}

---

## 핵심 정리

| 장치 | 하는 일 | 방향 | 왜 |
|:-----|:-------|:-----|:---|
| Filtering, Scoring, Binding | 스케줄러의 결정 | 스케줄러가 노드를 고른다 | 조건은 거르고 선호는 점수로. 결과는 `nodeName` 한 줄 |
| nodeName 직접 지정, Binding API | 스케줄러를 거치지 않는 배치 | 사람이나 다른 프로그램이 노드를 적는다 | Binding은 기본 스케줄러도 쓰는 기록 경로다. kubelet은 자기 노드 이름이 적힌 파드를 띄우고, 기본 검사는 노드에서 다시 한다 |
| nodeSelector | 단순한 노드 선택 | 파드가 노드를 고른다 | 등호 조건의 AND만 |
| Node Affinity | 복합 조건과 선호 | 파드가 노드를 고른다 | OR, Gt/Lt, 가중치 1에서 100 |
| Taint, Toleration | 노드 보호, 비우기 | 노드가 파드를 거른다 | toleration은 허락이지 배정이 아니다. NoExecute는 퇴거 |
| Pod Affinity, Anti-Affinity, Topology Spread | 모으기, 흩기 | 파드와 파드 | 같은 라벨끼리 필수 안티 어피니티로 피하면 범위마다 하나, topology spread는 새 파드를 놓을 때의 개수 차이 |
| Priority | 자리 양보 | 파드 사이 서열 | 선점은 삭제라 희생자의 종료 유예를 기다린다 |
| Admission | 요청을 고치고 검사 | API 서버 | LimitRange, ResourceQuota, toleration 주입, CEL 정책 |

| 파드의 출처 | 노드를 정하는 쪽 | 왜 |
|:-----------|:---------------|:---|
| Deployment, ReplicaSet, StatefulSet | 스케줄러 | 개수가 정해져 있고 조건에 맞는 노드면 어디든 된다 |
| DaemonSet | 스케줄러. 컨트롤러가 노드 이름 조건을 넣는다 | 노드마다 하나여야 한다 |
| 정적 파드 | 파일이 놓인 노드의 kubelet | API 서버 없이도 떠야 한다 |
| `nodeName`을 적은 파드 | 그 값을 적은 쪽 | 스케줄러를 거치지 않는다 |

| 범위 | 장치 | 왜 |
|:-----|:-----|:---|
| 컨테이너 | requests, limits | 배치 기준과 런타임 상한 |
| 네임스페이스의 기본값과 상하한 | LimitRange | 값이 없는 컨테이너를 채우고 너무 큰 컨테이너를 막는다 |
| 네임스페이스 총량 | ResourceQuota | 네임스페이스 단위 예산. LimitRange와 함께 쓰면 값을 적지 않은 파드도 셀 수 있다 |

{{< callout type="info" >}}
**용어 정리**
- **Filtering, Scoring**: 못 갈 노드를 지우는 단계와 남은 노드에 점수를 매기는 단계
- **Binding**: 파드의 `nodeName`을 채우는 API 오브젝트. 기본 스케줄러의 `DefaultBinder`도 이것을 보낸다
- **할당 가능량(allocatable)**: 노드 용량에서 시스템 몫과 (메모리, 로컬 스토리지의) 하드 퇴거 임계값을 뺀, 파드에 내줄 수 있는 양
- **nodeSelector, Node Affinity**: 파드가 노드 라벨로 노드를 고르는 조건. 후자가 표현력이 크다
- **Taint, Toleration**: 노드가 파드를 거르는 표시와 파드가 그것을 견딘다는 선언. effect는 `NoSchedule`, `PreferNoSchedule`, `NoExecute`
- **tolerationSeconds**: NoExecute taint를 견디는 시간. admission이 넣는 기본 toleration은 300초
- **Pod Affinity, Anti-Affinity**: 다른 파드가 있는 범위(`topologyKey`)로 가거나 피하는 조건
- **Topology Spread**: 새 파드를 놓을 때 범위 사이의 파드 수 차이를 `maxSkew`로 다루는 조건
- **requests, limits**: 배치 기준과 런타임 상한. CPU는 상한에서 스로틀링되고, 메모리는 회수해도 모자라면 OOM Kill이 일어날 수 있다
- **QoS 클래스**: Guaranteed, Burstable, BestEffort. CPU와 메모리의 requests, limits 조합으로 정해진다
- **LimitRange, ResourceQuota**: 네임스페이스의 기본값과 상하한, 네임스페이스의 총량
- **확장 자원**: CPU, 메모리 밖에 도메인 접두사가 붙은 이름으로 알리고 정수로만 요청하는 자원. 장치 플러그인이 장치를 이렇게 알린다
- **Static Pod, Mirror Pod**: kubelet이 파일로 띄우는 파드와 그것을 API 서버에 보이는 사본
- **PriorityClass, Preemption**: 파드의 서열과 낮은 파드를 내보내 자리를 만드는 것
- **Scheduling Framework**: PreEnqueue부터 PostBind까지 플러그인이 끼어드는 확장점의 사슬
- **Admission Controller**: 인증과 인가 뒤, 저장 전에 요청을 고치고 검사하는 단계
- **ValidatingAdmissionPolicy**: 웹훅 서버 없이 CEL로 적는 admission 규칙
{{< /callout >}}
