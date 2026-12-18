---
title: "04. 워크로드 관리"
date: 2026-04-23
weight: 4
---

이 장은 클러스터 위에서 애플리케이션을 배포하고, 바꾸고, 설정을 넣는 방법을 본다. 원리는 셋이다. 첫째, **매니페스트는 명령이 아니라 원하는 상태의 선언이고, 컨트롤러가 관찰된 상태를 거기에 맞춘다.** Deployment는 ReplicaSet을 관리하고 ReplicaSet은 자기 파드의 개수를 지키며, 어느 오브젝트가 누구의 것인지는 셀렉터와 소유자 참조가 정한다. 그래서 셀렉터가 템플릿의 라벨과 맞지 않는 Deployment는 API 서버가 받아 주지 않는다. 둘째, **Deployment는 파드 템플릿이 바뀌면 실행 중인 파드를 고치지 않고 새 파드로 바꾼다.** 파드 템플릿이 바뀌면 그 템플릿의 ReplicaSet이 새로 만들어지거나 남아 있던 것이 다시 쓰이고, 파드 개수가 이전 ReplicaSet에서 그쪽으로 옮겨 간다. 롤아웃, 롤백, 리비전이 모두 이 ReplicaSet 교체를 가리키고, `maxSurge`와 `maxUnavailable`은 옮기는 동안 허용하는 여분과 결손이다. 셋째, **설정과 비밀은 이미지 밖에 두고 컨테이너에 주입한다.** 환경 변수는 컨테이너가 시작할 때 정해지고, ConfigMap과 Secret을 디렉터리로 마운트한 파일은 kubelet이 원본의 변경을 따라 갱신하며, Secret의 값은 API에서 base64로 표현된다.

---

## 1. kubectl 기본 흐름

kubectl은 API 서버를 통해 클러스터의 오브젝트를 조회하고 바꾼다. 오브젝트를 관리하는 방식에는 무엇을 할지를 인자로 지시하는 명령형과, 원하는 상태를 파일에 적어 적용하는 선언형이 있다. 어느 쪽으로 바꾸든 바뀌는 것은 API 서버에 저장된 원하는 상태이고, 그 상태를 맞추는 것은 컨트롤러다.

| 명령 | 방식 | 하는 일 | 왜 |
|:-----|:-----|:-------|:---|
| `kubectl create` | 명령형 | 새 오브젝트를 만든다 | 같은 이름의 오브젝트가 있으면 실패하므로, 만들기와 바꾸기가 구분된다 |
| `kubectl apply -f` | 선언형 | 파일의 상태로 만들거나 바꾼다 | 파일과 서버의 오브젝트를 견줘 차이만 반영하므로, 같은 파일을 다시 적용하면 이미 일치하는 필드는 바뀌지 않는다 |
| `kubectl get` | 조회 | 오브젝트의 목록, 명세, 상태 | 컨트롤러와 kubelet이 기록한 `status`도 함께 읽는다 |
| `kubectl describe` | 조회 | 상세 정보와 관련 이벤트 | 스케줄러, kubelet, 컨트롤러가 남긴 이벤트에 진행이 멈춘 이유가 적힌다 |
| `kubectl edit` | 명령형 | 서버의 오브젝트를 편집기로 바꾼다 | 서버의 오브젝트를 직접 바꾸므로, 따로 관리하는 매니페스트 파일에는 반영되지 않는다 |
| `kubectl delete` | 명령형 | 오브젝트를 지운다 | 기본 삭제 방식에서는 가비지 컬렉터가 소유자 참조를 따라 딸린 ReplicaSet과 파드도 정리한다 |
| `kubectl exec` | 명령형 | 컨테이너 안에서 명령을 실행한다 | 요청이 API 서버를 거쳐 그 노드의 kubelet으로 전달된다 |

클라이언트 측 `apply`는 이번에 적용한 내용을 오브젝트의 `kubectl.kubernetes.io/last-applied-configuration` 어노테이션에 남긴다. 다음 적용 때 그 기록과 파일, 서버의 오브젝트를 셋으로 견준다. 이전 기록에 있었지만 이번 파일에서 빠진 필드는 지우고, 파일에 적힌 필드는 서버의 값과 비교해 반영하며, 이전 기록에도 파일에도 없는 필드는 그대로 둔다. 서버 측 apply(`--server-side`)의 병합 기준은 이 어노테이션이 아니라 필드별 소유권이다. API 서버가 필드마다 누가 값을 정했는지를 `metadata.managedFields`에 기록해 병합하고, 다른 주체가 정한 필드를 바꾸려 하면 충돌로 알린다. kubectl의 기본 필드 매니저로 적용하면 클라이언트 측 apply로 돌아갈 수 있도록 이 어노테이션도 함께 갱신될 수 있다.

`kubectl get deployment`의 READY는 준비된 파드 수(`status.readyReplicas`)와 원하는 파드 수(`spec.replicas`)를 나란히 보여 주고, 나머지 두 열은 `status`의 값이다.

| 열 | 뜻 | 왜 |
|:---|:---|:---|
| READY | 준비된 파드 수 / 원하는 파드 수 | 파드의 Ready 조건이 참인 것만 센다. 준비 검사가 없는 컨테이너는 시작되면 준비된 것으로 친다 |
| UP-TO-DATE | 현재 템플릿으로 만든 파드 수(`status.updatedReplicas`) | 롤아웃이 얼마나 진행됐는지 보여 준다 |
| AVAILABLE | 사용 가능한 파드 수(`status.availableReplicas`) | 준비된 상태로 `minReadySeconds` 이상 지난 파드만 센다. 기본값 0이면 준비되는 즉시 사용 가능하다 |

파드 목록의 READY는 뜻이 다르다. 준비된 컨테이너 수와 파드의 컨테이너 수를 보여 주는데, 실행을 마치고 끝나는 일반 init 컨테이너는 세지 않고 계속 실행되는 네이티브 사이드카(11절)는 센다. RESTARTS는 컨테이너가 다시 시작된 횟수다. 같은 이름의 열이라도 자원마다 세는 대상이 다르다.

---

## 2. YAML 매니페스트

**매니페스트**는 원하는 상태를 적은 파일이다. kubectl이 API 서버에 제출하면 검증을 거쳐 etcd에 저장되고, 컨트롤러가 관찰된 상태를 거기에 맞춘다. 첫째 원리 그대로다.

### 작성 규칙

| 규칙 | 설명 | 왜 |
|:-----|:-----|:---|
| `-` | 리스트 항목 | `containers`, `env`, `volumes`는 여러 개를 담는 리스트다 |
| `:` 뒤의 공백 | 키와 값의 구분 | 공백 없는 `key:value`는 문자열 하나로 읽힌다 |
| `---` | 문서 구분자 | 파일 하나에 여러 오브젝트를 담는다 |
| `#` | 주석 | 해석에서 빠진다 |
| 들여쓰기 | 스페이스만 쓴다 | YAML은 탭을 들여쓰기로 인정하지 않는다 |

### 공통 요소

워크로드 오브젝트의 매니페스트는 `apiVersion`, `kind`, `metadata`, `spec`을 갖는다. ConfigMap과 Secret처럼 `spec` 대신 `data`에 값을 담는 오브젝트도 있다.

```yaml
apiVersion: apps/v1  # 그룹/버전
kind: Deployment     # 종류
metadata:
  name: web          # 이름
  labels:
    app: web
spec:
  replicas: 3        # 원하는 파드 수
  selector:
    matchLabels:
      app: web  # 템플릿 라벨과 일치
  template:          # 파드 템플릿
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: web
        image: example/web:1.0
        ports:
        - containerPort: 8080
```

`selector`는 컨트롤러가 관리할 대상을 고르는 조건이고, 템플릿은 그 라벨을 달고 파드를 만든다. 셀렉터가 템플릿의 라벨과 맞지 않으면 자기가 만든 파드를 자기 것으로 고를 수 없으니 성립하지 않는 선언이고, API 서버의 검증이 그런 Deployment를 거절한다. Deployment는 이 셀렉터로 자기 ReplicaSet을 관리하고, 각 ReplicaSet이 파드를 센다. 같은 Deployment의 이전 ReplicaSet과 새 ReplicaSet이 서로의 파드를 세지 않는 것은, Deployment가 파드 템플릿에서 계산한 `pod-template-hash` 라벨을 ReplicaSet의 셀렉터와 템플릿에 더하기 때문이다. 누가 누구를 관리하는지는 딸린 오브젝트의 `metadata.ownerReferences`에 기록된다. `apps/v1`의 Deployment, ReplicaSet, DaemonSet, StatefulSet에서 `spec.selector`는 만든 뒤 바꿀 수 없으므로, 셀렉터를 바꾸려면 새 오브젝트를 만든다.

{{< callout type="warning" >}}
실행 중인 파드의 라벨을 바꿔 셀렉터에서 벗어나게 하면, ReplicaSet은 그 파드를 놓아주고(소유자 참조를 지운다) 모자란 개수를 채우려고 새 파드를 만든다. 놓아준 파드는 지워지지 않고 계속 실행되며, 다른 ReplicaSet의 셀렉터에 맞으면 그 ReplicaSet이 입양할 수 있다.
{{< /callout >}}

---

## 3. 주요 워크로드 오브젝트

| 오브젝트 | 지키는 규칙 | 특징 | 왜 |
|:--------|:----------|:-----|:---|
| Pod | 컨테이너 묶음 하나 | 최소 배포 단위 | 지워지거나 노드와 함께 사라지면 다시 만들어 주는 컨트롤러가 없다 |
| ReplicaSet | 파드 N개 | Deployment가 만들고 관리하는 하위 오브젝트로 쓰인다 | 개수만 지키고 파드의 내용은 보지 않는다 |
| Deployment | 현재 템플릿의 파드 N개 | 롤아웃, 롤백, 일시 정지 | ReplicaSet을 갈아 끼워 버전을 바꾼다 |
| StatefulSet | 이름과 순번이 고정된 N개 | 고정된 이름, 기본 정책에서 순서대로 생성과 종료, `volumeClaimTemplates`로 파드마다 붙이는 저장소 | 데이터베이스처럼 "내가 누구인지"가 중요한 앱 |
| DaemonSet | 조건에 맞는 노드마다 하나 | 노드가 늘면 파드도 늘어난다 | 로그 수집기, 모니터링 에이전트처럼 노드에 붙는 일 |
| Job | 정한 수만큼 성공할 때까지 | 실패하면 한도 안에서 다시 시도한다 | 끝이 있는 일 |
| CronJob | 예정 시각마다 Job 생성 | cron 형식의 스케줄 | 주기적으로 되풀이하는 일 |

### Pod와 사이드카

파드는 네트워크 네임스페이스와 볼륨을 나눠 쓰는 컨테이너 묶음이다. 같은 파드의 컨테이너는 `localhost`로 서로 닿고, 같은 볼륨을 마운트하면 파일을 주고받는다. 앱 옆에서 로그를 읽거나 요청을 대리하는 보조 컨테이너를 사이드카라고 한다(11절).

```text
┌──────────── Pod ────────────┐
│ ┌────────┐    ┌──────────┐  │
│ │  Main  │    │ Sidecar  │  │
│ │  (앱)  │    │ (로그)   │  │
│ └───┬────┘    └────┬─────┘  │
│     └─── 공유 ─────┘        │
│      (네트워크/볼륨)        │
└─────────────────────────────┘
```

### ReplicaSet

지정한 수의 파드를 유지한다. ReplicaSet을 직접 만들 수도 있지만, 버전을 바꿔 가며 운영하는 앱에서는 Deployment가 ReplicaSet을 만들고 관리한다. 다음은 Deployment와 별개로 ReplicaSet만 선언한 예다.

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: standalone
spec:
  replicas: 3
  selector:
    matchLabels:
      app: standalone
  template:
    metadata:
      labels:
        app: standalone
    spec:
      containers:
      - name: web
        image: example/web:1.0
```

ReplicaSet 컨트롤러는 자기가 소유한 활성 파드를 세어 모자라면 템플릿으로 만들고 넘치면 줄인다. 셀렉터에 맞으면서 다른 컨트롤러가 소유하지 않은 파드가 있으면 그 파드를 입양해 자기 것으로 센다. 소유자만 지우고 딸린 오브젝트는 남기는 삭제(`--cascade=orphan`)로 ReplicaSet을 지우면 파드는 소유자 참조가 빠진 채 계속 실행되고, 같은 셀렉터의 ReplicaSet을 다시 만들면 남은 파드를 입양하고, 원하는 개수에 모자라는 만큼만 새로 만든다. 소유는 이름이 아니라 셀렉터와 소유자 참조가 정한다. 템플릿은 새로 만들 파드에만 쓰이므로, 입양한 파드의 내용이 템플릿과 달라도 ReplicaSet은 그대로 둔다.

### DaemonSet

조건에 맞는 노드마다 파드를 하나씩 둔다. `replicas`가 없고 개수는 노드가 정한다. 노드가 클러스터에 들어오면 그 노드에도 파드를 만들고, 노드가 빠지면 그 파드도 정리된다. 어느 노드에 둘지는 파드 템플릿의 `nodeSelector`, 어피니티, toleration이 정한다.

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-agent
spec:
  selector:
    matchLabels:
      app: node-agent
  template:
    metadata:
      labels:
        app: node-agent
    spec:
      containers:
      - name: agent
        image: example/node-agent:1.0
        ports:
        - containerPort: 9100
```

DaemonSet 컨트롤러는 노드가 준비되지 않거나 응답하지 않을 때 붙는 `NoExecute` taint, 그리고 메모리나 디스크 압박 같은 일부 `NoSchedule` taint를 견디는 toleration을 파드에 기본으로 더한다. 노드마다 있어야 하는 파드라 다른 노드로 내보내도 대신할 자리가 없기 때문이다. 컨트롤 플레인 노드처럼 일반 파드를 막으려고 붙인 taint는 여기에 들지 않으므로, 그런 노드에도 두려면 템플릿에 해당 toleration을 적는다.

### Job과 CronJob

Job은 끝이 있는 일을 맡는다. `completions`는 성공해야 하는 파드 수, `parallelism`은 Job 컨트롤러가 동시에 실행하려는 파드 수, `backoffLimit`은 Job을 실패로 판정하기 전까지 허용하는 재시도 횟수(기본 6)다. 파드의 `restartPolicy`는 `Never`나 `OnFailure`만 허용된다. 성공해 끝난 컨테이너를 다시 시작하면 일이 끝나지 않기 때문이다.

| 설정 | 동작 | 왜 |
|:-----|:-----|:---|
| `completions: 3`, `parallelism: 2` | 파드 둘이 함께 돌고, 하나가 성공하면 셋째가 시작해 성공이 3에 이르면 완료된다 | 동시 실행 수와 목표 성공 수를 따로 정한다 |
| `parallelism: 1`, `restartPolicy: Never`, `backoffLimit: 2` | 파드가 차례로 실패하면 첫 시도와 재시도 둘, 실패한 파드 셋에서 Job이 `BackoffLimitExceeded`로 실패한다 | 실패한 파드 수가 한도를 넘으면 실패로 판정한다 |

`Never`에서는 실패한 파드마다 Job 컨트롤러가 새 파드를 만든다. `OnFailure`에서는 kubelet이 같은 파드 안에서 컨테이너를 다시 시작하고, `Pending`이나 `Running`인 파드의 컨테이너 재시작 횟수 합이 한도에 이르러도 Job이 실패로 판정된다. 새 파드를 만드는 재시도 사이에는 10초에서 시작해 실패할 때마다 두 배로 늘고 상한이 있는 지수 백오프가 들어간다. 끝난 Job과 그 파드는 지워질 때까지 남아 결과를 확인할 수 있고, `ttlSecondsAfterFinished`를 주면 끝난 뒤 그 시간이 지나 Job과 파드가 함께 지워진다.

CronJob은 예정 시각이 되면 `jobTemplate`으로 Job을 만든다.

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: nightly-backup
spec:
  schedule: "0 2 * * *"   # 매일 02:00
  timeZone: "Asia/Seoul"
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: backup
            image: example/backup:1.0
          restartPolicy: OnFailure
```

```text
┌──────── 분 (0-59)
│ ┌────── 시 (0-23)
│ │ ┌──── 일 (1-31)
│ │ │ ┌── 월 (1-12)
│ │ │ │ ┌ 요일 (0-6, 0=일요일)
│ │ │ │ │
* * * * *
```

`schedule`의 시각은 `timeZone`을 적지 않으면 컨트롤러 매니저의 시간대로 해석한다. 그래서 같은 `0 2 * * *`도 컨트롤러 매니저의 시간대에 따라 현지 시각이 달라지고, `timeZone`에 시간대 이름을 적으면 그 시간대의 02:00이 Job을 만들 예정 시각이 된다. 예정 시각은 Job을 만들려는 시각이라, 컨트롤러가 그때 Job을 만들지 못하면 그 실행은 늦어지거나 빠질 수 있다. 이전 Job이 실행 중인데 다음 예정 시각이 오면 `concurrencyPolicy`가 정한다. `Allow`(기본)는 여러 Job이 함께 도는 것을 허용하고, `Forbid`는 이전 Job이 실행 중이면 새 Job을 함께 시작하지 않으며, `Replace`는 실행 중인 Job을 지우고 새 Job으로 바꾼다.

---

## 4. Deployment 배포 전략

둘째 원리다. Deployment는 파드를 고치지 않는다. 파드 템플릿이 바뀌면 그 템플릿의 ReplicaSet으로 개수를 옮긴다. `strategy`는 그 옮기는 방식이다.

| 전략 | 교체 방식 | 교체 중 파드 수 | 왜 |
|:-----|:--------|:-------------|:---|
| Recreate | 이전 파드를 모두 내린 뒤 새 파드를 만든다 | 이전 파드를 0개로 줄인 뒤 새 파드를 늘린다 | 업데이트 동안 두 버전이 동시에 돌지 않는다 |
| RollingUpdate(기본) | 새 파드를 조금씩 늘리며 이전 파드를 줄인다 | 종료 중인 파드를 빼고 원하는 수에 `maxSurge`를 더한 만큼까지 | `maxUnavailable`로 교체 중 허용할 결손을 정한다 |

### Recreate

업데이트할 때 이전 파드가 모두 종료된 뒤에 새 파드를 만든다. 스키마를 바꾸는 마이그레이션처럼 서로 호환되지 않는 두 버전이 함께 돌면 안 될 때 쓴다. 업데이트의 교체 순서를 정할 뿐이므로, 그 밖의 상황에서 인스턴스가 하나뿐이라는 보장은 아니다.

```yaml
spec:
  strategy:
    type: Recreate
```

```text
v1  v1  v1     준비 3
v1  v1  v1     종료 중, 준비 0
v2  v2  v2     시작 중, 준비 0
v2  v2  v2     준비 3
```

이전 파드가 요청 대상에서 빠진 뒤 새 파드가 준비될 때까지 요청을 받을 파드가 없다. 그 공백은 이전 파드의 종료, 새 파드의 배치와 이미지 준비, 컨테이너 시작과 준비 검사에 걸리는 시간만큼 이어진다.

### RollingUpdate (기본)

이전 ReplicaSet의 파드를 조금씩 새 ReplicaSet의 파드로 바꾼다. **maxSurge**는 원하는 수보다 더 둘 수 있는 파드 수, **maxUnavailable**은 원하는 수보다 모자라도 되는 사용 가능 파드 수다.

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1        # 여분
      maxUnavailable: 0  # 결손
```

`maxSurge: 1`, `maxUnavailable: 0`, 파드 셋이면 다음 순서로 바뀐다.

```text
v1  v1  v1           시작
v1  v1  v1  (v2)     v2 하나 추가
v1  v1  v2  (v2)     v2가 준비되면
                     v1 하나를 내리고
                     v2 하나 추가
v1  v2  v2  (v2)     같은 과정 반복
v2  v2  v2           끝
(괄호: 준비 중)
```

Deployment는 이 교체 동안 사용 가능한 파드가 셋 아래로 내려가는 방식으로 이전 파드를 줄이지 않는다. 새 파드가 사용 가능해져야 이전 파드를 줄일 수 있기 때문이다. 롤아웃이 지키는 조건일 뿐, 파드가 스스로 죽는 장애까지 막는 것은 아니다. Deployment가 개수를 셀 때 종료 중인 파드는 세지 않으므로, 파드 목록에는 원하는 수에 `maxSurge`를 더한 것보다 많은 파드가 잠시 보일 수 있다. 종료가 시작된 파드는 Service의 EndpointSlice에서 `terminating: true`, `ready: false`로 표시되어 기본적으로 새 연결의 대상에서 빠지고, 종료 중에도 응답할 수 있는지는 `serving`이 따로 나타낸다.

| maxSurge | maxUnavailable | 성격 | 왜 |
|:---------|:--------------|:-----|:---|
| 25% | 25% | 기본값 | 절대 수로 바꿀 때 surge는 올림, unavailable은 내림이라 파드 셋이면 surge 1, unavailable 0이 된다 |
| 1 | 0 | 가용성 우선 | 새 파드가 사용 가능해져야 이전 파드가 줄어, 롤아웃이 사용 가능한 파드를 원하는 수 아래로 줄이지 않는다 |
| 0 | 1 | 여분 없이 교체 | 이전 파드를 먼저 하나 줄이고 새 파드를 늘려, 교체 동안 하나가 모자란다 |
| 50% | 0 | 교체 병렬성 확대 | 원하는 수의 50%를 올림한 만큼 새 파드를 더 허용하므로, 그만큼 자원이 더 들 수 있다 |

반올림 방향 때문에 기본값 25%는 파드가 하나일 때도 surge 1, unavailable 0이 되어, 새 파드가 준비된 뒤 이전 파드가 내려간다.

{{< callout type="warning" >}}
`maxSurge`와 `maxUnavailable`을 **둘 다 0으로 두면** 더 띄울 수도 내릴 수도 없어 교체가 진행되지 않으므로, API 서버의 검증이 거절한다. `maxUnavailable: 0`은 쿠버네티스가 사용 가능하다고 판단한 파드 수를 기준으로 작동한다. 준비 검사가 없으면 컨테이너가 시작되기만 하면 준비된 것으로 치므로, 앱이 요청을 처리할 수 있기 전에 새 파드로 트래픽이 가고 이전 파드가 내려갈 수 있다.
{{< /callout >}}

### Blue/Green과 Canary

둘 다 `strategy`의 값이 아니라 Deployment 둘과 Service 하나로 만드는 구성이다. 트래픽을 어느 파드로 보낼지는 Service의 셀렉터가 정한다.

- **Blue/Green**: v1(blue)과 v2(green)를 모두 띄워 두고 Service의 셀렉터를 바꿔 트래픽을 한 번에 옮긴다. 셀렉터를 바꾸면 EndpointSlice가 green 파드로 갱신되고 그 뒤의 새 연결이 green으로 간다. 이미 맺힌 연결은 끊길 때까지 blue에 남을 수 있다. 되돌리기도 셀렉터를 다시 바꾸는 것이고, 대가는 두 버전을 함께 띄우는 자원이다.
- **Canary**: 일부 트래픽만 v2로 보낸다. 두 Deployment는 `version` 라벨로 각자의 파드를 관리하고, Service는 두 버전에 공통인 `app: web` 라벨만 고른다. 새 연결이 준비된 파드들에 고르게 나뉜다고 하면 stable 셋과 canary 하나에서 연결의 4분의 1쯤이 canary로 간다. 비율이 파드 수로 정해지므로 1%를 보내려면 파드가 100개 필요하다. 연결을 오래 재사용하는 클라이언트가 있으면 요청의 비율은 이와 달라진다. 파드 수와 무관한 비율은 Gateway API의 `HTTPRoute` 가중치처럼 요청 단위로 나누는 기능이 맡는다.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web
    version: blue  # green으로 바꾼다
  ports:
  - port: 80
    targetPort: 8080
```

---

## 5. Rollout과 Rollback

Deployment가 바뀐 파드 템플릿으로 **롤아웃**을 시작하면 **리비전** 번호가 하나 오른다. 리비전의 실체는 ReplicaSet이고, 번호는 ReplicaSet의 `deployment.kubernetes.io/revision` 어노테이션에 적힌다. 이전 ReplicaSet은 0개로 줄여 남겨 두었다가, 롤백하면 그것을 다시 키운다. 복제 수만 바꾸는 스케일링은 템플릿을 바꾸지 않으므로 롤아웃도 리비전도 만들지 않는다. 템플릿을 파일로 적용하든, 이미지만 바꾸는 명령을 쓰든, 편집기로 고치든 결과는 같은 롤아웃이다.

```text
rev1 (1.0)
   │ 이미지 변경
   ▼
rev2 (1.1)
   │ 잘못된 태그
   ▼
rev3 (9.9)
   │ undo
   ▼
rev4 (1.1, rev2의 템플릿)
   │ undo --to-revision=1
   ▼
rev5 (1.0, rev1의 템플릿)
```

### 상태와 이력 조회

`kubectl rollout status`는 롤아웃이 끝나거나 진행 시한을 넘길 때까지 Deployment의 상태를 지켜보고, `kubectl rollout history`는 남아 있는 ReplicaSet들의 리비전을 보여 준다. 이력의 CHANGE-CAUSE 열은 각 ReplicaSet의 `kubernetes.io/change-cause` 어노테이션이다. Deployment 컨트롤러는 Deployment의 어노테이션을 그 시점의 현재 ReplicaSet에 복사하므로(`last-applied-configuration`과 리비전 관리용 어노테이션은 빼고), 어노테이션을 먼저 바꾸고 컨트롤러가 그 변경을 반영한 뒤 템플릿을 바꾸면 이전 리비전에도 새 설명이 붙는다. 템플릿과 어노테이션을 한 번의 변경에 함께 담으면 새 리비전에 그 설명이 붙는다.

### 잘못된 이미지를 배포하면

존재하지 않는 태그로 이미지를 바꾸면, 사용 가능한 파드 셋에 `maxSurge: 1`, `maxUnavailable: 0`(파드 셋에서는 기본값 25%도 같다)인 Deployment는 다음과 같이 진행된다.

| 단계 | 상태 | 왜 |
|:-----|:-----|:---|
| 교체 시작 | 새 파드 하나가 이미지를 받지 못해(`ErrImagePull`, `ImagePullBackOff`) 준비되지 않고, 이전 파드 셋은 사용 가능한 채로 남는다 | 새 파드가 사용 가능해지지 않으면 이전 파드를 줄일 수 없다 |
| 교체 중 | Service로 보낸 요청은 이전 파드가 처리한다 | 준비되지 않은 파드는 Service가 요청을 보낼 대상에서 빠진다 |
| 진행 시한 경과 | `Progressing` 조건이 `False`, 이유 `ProgressDeadlineExceeded`가 되고 `Available`은 `True`로 남는다 | `progressDeadlineSeconds`(기본 600초) 동안 진전이 없으면 실패로 보고한다 |

Deployment 컨트롤러는 진행 시한을 넘긴 롤아웃을 실패로 보고할 뿐 스스로 되돌리지 않고, kubelet은 새 파드의 이미지 받기를 계속 다시 시도한다. 되돌리려면 롤백하거나 템플릿을 고친다.

### 롤백과 일시 정지

`kubectl rollout undo`는 바로 이전 리비전, 또는 `--to-revision`으로 고른 리비전의 템플릿을 Deployment에 다시 적는다. 되돌린 템플릿과 일치하는 이전 ReplicaSet이 남아 있으면 Deployment는 그것을 다시 쓰고 새 리비전 번호를 준다. 위 그림에서 rev3에서 되돌리면 rev2의 ReplicaSet이 rev4가 되어 rev2라는 번호는 이력에서 사라지고, 다시 rev1로 되돌리면 같은 이유로 rev1이 사라지고 rev5가 생긴다. 남겨 두는 이전 ReplicaSet의 수는 `revisionHistoryLimit`(기본 10)이 정한다. 롤아웃이 끝난 뒤 그보다 오래된 ReplicaSet부터 정리되고, 지워진 ReplicaSet의 리비전으로는 되돌릴 수 없다.

```yaml
spec:
  revisionHistoryLimit: 5
```

`undo`는 서버의 Deployment만 바꾸고, 매니페스트 파일과 `kubectl.kubernetes.io/last-applied-configuration` 어노테이션은 바꾸지 않는다. 클라이언트 측 `apply`는 파일에 적힌 이미지를 서버의 현재 이미지와도 견주므로, 파일에 잘못된 이미지가 그대로 있으면 다음 `apply`가 그 이미지로 다시 롤아웃한다. `undo`로 서버의 템플릿을 되돌려도 파일에 선언한 상태와 서버의 상태는 서로 다를 수 있다.

`kubectl rollout pause` 뒤에는 템플릿을 바꿔도 새 롤아웃이 시작되지 않는다. 진행 시한을 넘기지 않은 Deployment라면 `Progressing` 조건이 `Unknown`, 이유가 `DeploymentPaused`가 된다. 복제 수의 변경은 일시 정지 중에도 기존 ReplicaSet에 반영된다. `resume`하면 그동안 모인 템플릿 변경이 한 번의 롤아웃으로 시작되므로, 여러 필드를 고치면서 롤아웃을 한 번만 일으킬 수 있다.

---

## 6. Command와 Args

컨테이너가 실행할 명령은 이미지 설정의 `ENTRYPOINT`와 `CMD`에서 오고, 파드 명세의 `command`와 `args`가 그것을 덮는다.

| 이미지 설정 | 파드 명세 | 역할 | 왜 |
|:----------|:--------|:-----|:---|
| ENTRYPOINT | `command` | 실행할 프로그램 | 컨테이너가 무엇을 실행하는지 정한다 |
| CMD | `args` | 프로그램에 넘길 인자 | 같은 프로그램을 다른 인자로 실행한다 |

| command | args | 실행되는 것 | 왜 |
|:--------|:-----|:----------|:---|
| 없음 | 없음 | 이미지의 ENTRYPOINT와 CMD | 이미지가 정한 그대로다 |
| 없음 | 있음 | 이미지의 ENTRYPOINT와 내 args | CMD만 덮인다 |
| 있음 | 없음 | 내 command만 | 이미지의 ENTRYPOINT와 CMD가 모두 무시된다 |
| 있음 | 있음 | 내 command와 내 args | 둘 다 덮인다 |

ENTRYPOINT가 없는 이미지에 `args`만 주면 args의 첫 항목이 실행할 프로그램이 된다. ENTRYPOINT가 있는 이미지에 프로그램 이름까지 `args`로 주면 그 이름은 ENTRYPOINT의 인자로 넘어간다. 그래서 `args`가 어떻게 실행되는지는 이미지의 ENTRYPOINT에 달려 있다. 지정한 프로그램이 이미지에 없으면 컨테이너는 시작하지 못한다. `command`와 `args`는 파드를 만든 뒤 바꿀 수 없으므로, 바꾸려면 새 파드를 만든다. Deployment라면 템플릿을 바꿔 롤아웃한다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sleeper
spec:
  containers:
  - name: sleeper
    image: example/tools:1.0
    command: ["sleep"]  # ENTRYPOINT
    args: ["100"]       # CMD
```

여러 명령이나 파이프는 셸에 맡긴다. 셸을 `command`로, 셸이 해석할 스크립트를 `args`로 준다.

```yaml
containers:
- name: app
  image: example/tools:1.0
  command: ["/bin/sh", "-c"]
  args:
  - |
    echo "Starting..."
    sleep 100
    echo "Done"
```

---

## 7. 환경변수 주입

셋째 원리의 첫 방식이다. 환경 변수는 컨테이너 프로세스가 시작할 때 정해지고, 실행 중에는 바깥에서 바꿀 수 없다.

### 직접 정의

```yaml
env:
- name: APP_ENV
  value: "production"
- name: PORT
  value: "8080"
```

값은 문자열이어야 하므로 숫자도 따옴표로 감싼다.

### Downward API (파드 자신의 정보)

파드는 자기 IP나 배치된 노드를 미리 알 수 없다. 스케줄러가 노드를 정하고 네트워크 구현이 IP를 준 뒤에야 정해지기 때문이다. Downward API는 이런 파드 자신의 정보를 kubelet이 컨테이너에 넣어 주는 통로다.

```yaml
env:
- name: POD_NAME
  valueFrom:
    fieldRef:
      fieldPath: metadata.name
- name: POD_IP
  valueFrom:
    fieldRef:
      fieldPath: status.podIP
- name: NODE_NAME
  valueFrom:
    fieldRef:
      fieldPath: spec.nodeName
- name: MEM_LIMIT
  valueFrom:
    resourceFieldRef:
      resource: limits.memory
```

`resourceFieldRef`는 자원 값을 `divisor`(기본 1)로 나눠 올림한 정수를 넣는다. 메모리 한도가 `64Mi`면 `MEM_LIMIT`은 67108864바이트이고, `divisor: 1Mi`를 주면 64가 된다. CPU는 `divisor: 1`이면 코어 단위로 올림되므로 한도 `500m`이 1로 들어오고, `divisor: 1m`을 주면 500이 된다. 한도를 적지 않은 컨테이너에서는 노드의 할당 가능 자원 값이 들어온다. 로그에 파드 이름을 남기거나, 런타임의 메모리 설정을 한도에 맞출 때 쓴다.

`downwardAPI` 볼륨으로는 파드 이름, 라벨과 어노테이션 전체, 자원 한도를 파일로 넣을 수 있고, 파드 IP와 노드 이름은 환경 변수로만 받는다. 볼륨으로 넣은 라벨과 어노테이션은 파드의 값이 바뀌면 파일도 갱신된다.

---

## 8. ConfigMap

설정값을 이미지에서 떼어 내 환경마다 바꿀 수 있게 하는 오브젝트다. 같은 이미지가 개발과 운영에서 다른 설정을 읽는 방법이다. 값은 키마다 리터럴로 적거나 파일 내용을 그대로 담을 수 있고(파일에서 만들면 파일 이름이 키가 된다), 담을 수 있는 데이터는 최대 1MiB다.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  DB_HOST: "db"
  LOG_LEVEL: "info"
  application.properties: |
    server.port=8080
    profile=prod
```

### 사용: 환경변수

```yaml
spec:
  containers:
  - name: app
    image: example/web:1.0
    env:
    - name: DATABASE_HOST
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: DB_HOST
    envFrom:
    - configMapRef:
        name: app-config   # 모든 키
```

`env`는 키 하나를 원하는 변수 이름으로 넣고, `envFrom`은 모든 키를 키 이름 그대로 변수로 넣는다. 위 ConfigMap을 `envFrom`으로 넣으면 `application.properties`처럼 점이 든 키도 같은 이름의 변수로 들어가지만, 셸의 `$이름` 문법으로는 그 이름을 참조할 수 없다. 여러 줄짜리 값은 볼륨으로 넣으면 파일 하나로 읽힌다. 참조한 ConfigMap이나 키가 없으면 컨테이너가 시작하지 못한다. 참조에 `optional: true`를 주면 그 참조는 없어도 건너뛰지만, 다른 필수 참조까지 충족되지 않으면 컨테이너가 시작하지 못한다.

### 사용: 볼륨 마운트

```yaml
spec:
  containers:
  - name: app
    image: example/web:1.0
    volumeMounts:
    - name: conf
      mountPath: /etc/app
      readOnly: true
  volumes:
  - name: conf
    configMap:
      name: app-config
      items:
      - key: application.properties
        path: app.properties
```

| 주입 방식 | ConfigMap을 바꾸면 | 왜 |
|:---------|:-----------------|:---|
| `env`, `envFrom` | 바뀌지 않는다. 파드를 다시 띄워야 한다 | 환경 변수는 프로세스가 시작할 때 만들어져, 실행 중인 프로세스의 환경을 바깥에서 바꿀 길이 없다 |
| 볼륨 | kubelet이 파일을 갱신한다 | kubelet이 주기적으로 원본을 확인하고, 새 내용을 새 디렉터리에 쓴 뒤 심볼릭 링크를 바꿔 한 번에 교체한다 |
| 볼륨과 `subPath` | 바뀌지 않는다 | 마운트할 때 고른 파일이나 디렉터리를 계속 참조하므로, kubelet이 링크를 바꿔도 새 내용을 보지 못한다 |
| `immutable: true` | 데이터를 바꿀 수 없고, 바꿀 수 있는 상태로 되돌릴 수도 없다. 새 데이터는 새 ConfigMap에 담고 파드도 다시 만든다 | kubelet이 변경을 지켜보지 않아도 되므로 API 서버의 부담이 줄고, 실수로 바뀌는 일이 없다 |

위 예에서 마운트한 디렉터리의 `app.properties`는 `..data/app.properties`를 가리키는 심볼릭 링크이고, `..data`는 그 시점의 내용을 담은 디렉터리를 가리키는 링크다. 갱신은 새 디렉터리를 만들고 `..data` 링크를 옮기는 것이라, 앱이 읽는 도중에 반쯤 바뀐 파일을 보는 일이 없다. 변경이 파일에 닿기까지는 kubelet의 동기화 주기와 캐시 전파 지연만큼 늦어질 수 있다. 파일이 바뀌어도 앱이 변경을 감지해 다시 읽지 않으면 실행 중인 설정은 그대로다.

---

## 9. Secret

패스워드, API 키, 인증서 같은 민감 정보를 담는 오브젝트다. `data`의 값은 **base64로 인코딩**되어 표현된다.

{{< callout type="warning" >}}
**base64는 암호화가 아니다.** `S3cr3t!`는 `UzNjcjN0IQ==`로 표현되고, `base64 -d` 한 줄로 원문이 그대로 나온다. Secret은 기본 설정에서 etcd에 **암호화 없이** 저장된다. 저장 시 암호화는 API 서버의 설정이 맡아 etcd에 쓰이는 값을 보호하고, RBAC는 API로 Secret을 읽을 수 있는 주체를 제한한다. 같은 네임스페이스에 파드를 만들 수 있는 주체는 그 파드에 Secret을 마운트해 값을 읽을 수도 있다. base64를 쓰는 이유는 보안이 아니라 인증서 같은 바이너리 데이터를 JSON과 YAML에 담기 위해서다.
{{< /callout >}}

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
stringData:      # 평문으로 쓰는 필드
  username: admin
  password: S3cr3t!
```

`stringData`는 값을 문자열로 적는 쓰기 전용 필드다. API 서버는 그 값을 `data`에 합치고(같은 키가 둘 다에 있으면 `stringData`의 값이 이긴다), 다시 읽으면 `data`만 base64로 보인다. `kubectl apply`로 적용하면 매니페스트가 `last-applied-configuration` 어노테이션에 기록되므로, `stringData`에 적은 평문이 그 안에 남을 수 있다.

### Secret 타입

| 타입 | 용도 | 왜 |
|:-----|:-----|:---|
| `Opaque` | 기본, 임의의 키-값 | 타입이 요구하는 필수 키가 없다 |
| `kubernetes.io/tls` | TLS 인증서와 키 | `tls.crt`, `tls.key` 키가 있는지 API 서버가 검사하고, Ingress가 이 형식을 읽는다 |
| `kubernetes.io/dockerconfigjson` | 이미지 레지스트리 자격 증명 | `.dockerconfigjson` 키에 자격 증명을 JSON으로 담고, 파드의 `imagePullSecrets`가 이 Secret을 가리키면 kubelet이 이미지를 받을 때 쓴다 |
| `kubernetes.io/basic-auth` | 아이디와 비밀번호 | `username`이나 `password` 키를 검사한다 |
| `kubernetes.io/ssh-auth` | SSH 키 | `ssh-privatekey` 키를 검사한다 |
| `kubernetes.io/service-account-token` | 서비스 계정의 장기 토큰 | `kubernetes.io/service-account.name` 어노테이션으로 서비스 계정을 지정하면 컨트롤러가 토큰을 채운다. 파드에 자동으로 들어가는 수명이 짧은 토큰과는 다른 방식이다 |
| `bootstrap.kubernetes.io/token` | 노드 조인용 부트스트랩 토큰 | `kube-system`에 이 타입으로 저장되고, 새 노드의 첫 인증에 쓰인다 |

### 사용

```yaml
spec:
  containers:
  - name: app
    image: example/web:1.0
    env:
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: password
    volumeMounts:
    - name: tls
      mountPath: /etc/tls
      readOnly: true
  volumes:
  - name: tls
    secret:
      secretName: web-tls
      defaultMode: 0400
```

컨테이너 안에서 환경 변수와 마운트된 파일은 디코딩된 원문이다. 파일 권한은 `defaultMode`를 따르고, Linux 노드에서 Secret 볼륨은 메모리 파일 시스템(tmpfs)에 놓여 노드 디스크에 파일로 쓰이지 않으며 파드가 노드에서 지워지면 함께 정리된다. 갱신 규칙은 ConfigMap과 같다. 환경 변수는 파드를 다시 띄울 때까지 이전 값이고, 볼륨은 kubelet이 갱신하며, `subPath`로 넣은 파일은 갱신되지 않고, 데이터는 1MiB까지다.

---

## 10. Init Container

앱 컨테이너보다 **먼저** 순서대로 실행되고 끝나는 컨테이너다. 하나가 성공해야 다음이 시작하고, 모두 성공해야 앱 컨테이너가 시작한다. init 컨테이너가 실패하면 파드의 `restartPolicy`가 `Never`가 아닌 한 kubelet이 그 init 컨테이너를 다시 실행하고, `Never`면 파드가 실패한다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app
spec:
  initContainers:
  - name: wait-for-db
    image: example/tools:1.0
    command: ["sh", "-c"]
    args:
    - |
      until nc -z db 5432; do
        sleep 1
      done
  - name: db-migrate
    image: example/web-migrate:1.0
    env:
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: password
  containers:
  - name: app
    image: example/web:1.0
```

init 컨테이너의 실행 단위는 파드다. 같은 템플릿으로 파드를 여럿 만들면 init 컨테이너도 파드마다 실행되고, 실패하면 다시 실행될 수 있다. 그래서 init에서 하는 마이그레이션은 파드 수만큼, 재시도만큼 실행될 수 있다.

앱의 시작 스크립트에 넣지 않고 init으로 나누는 이유는 둘이다. init은 앱과 다른 이미지를 쓸 수 있어 앱 이미지에 대기 도구나 마이그레이션 도구를 넣지 않아도 되고, init이 끝나지 않으면 앱 컨테이너가 시작하지 않으므로 실패가 준비 단계에서 난 것인지 앱에서 난 것인지 갈린다.

| 특성 | 일반 init 컨테이너 | 네이티브 사이드카(11절) | 왜 |
|:-----|:-----------------|:--------------------|:---|
| 시작 | 앱 컨테이너보다 먼저, 하나씩 순서대로 실행된다 | 앱 컨테이너보다 먼저 시작하고, 시작이 확인되면 다음 컨테이너로 넘어간다 | 둘 다 `initContainers`의 순서 규칙을 따른다 |
| 지속성 | 성공해 끝나야 다음으로 넘어간다 | 파드가 도는 동안 계속 실행된다 | init은 준비, 사이드카는 동반이다 |
| 용도 | 의존성 대기, 마이그레이션, 파일 준비 | 로그 수집, 프록시, 모니터링 | 한 번 하는 일과 계속하는 일이 갈린다 |
| 실패 | 파드의 `restartPolicy`가 `Never`가 아니면 다시 실행되고, `Never`면 파드가 실패한다 | 컨테이너의 `restartPolicy: Always`에 따라 다시 시작된다 | init이 끝나지 않으면 앱 컨테이너가 시작하지 않는다 |

---

## 11. 멀티 컨테이너 패턴

한 파드에 컨테이너를 여럿 두면, 같은 노드에서 네트워크와 볼륨을 나눠 쓰면서 이미지와 역할은 따로 가질 수 있다.

| 패턴 | 역할 | 예 | 왜 같은 파드인가 |
|:-----|:-----|:---|:---------------|
| Sidecar | 보조 기능 추가 | 로그 수집 에이전트, 프록시 | 같은 파드의 `localhost`를 쓰고, 공유 볼륨을 마운트해 앱이 쓴 파일을 읽는다 |
| Adapter | 출력 표준화 | 앱의 로그 형식을 JSON으로 바꾼다 | 앱을 고치지 않고 출력만 바꾼다 |
| Ambassador | 외부 연결 대리 | DB 연결 풀, 서비스 찾기 | 앱은 localhost만 알면 된다 |

### 사이드카를 쓰는 두 가지 방법

하나는 `containers`에 컨테이너를 하나 더 두는 것이다. 다른 하나는 **네이티브 사이드카**로, `initContainers`에 두고 컨테이너의 `restartPolicy: Always`를 준다. init의 순서 규칙을 따라 먼저 시작하지만, 끝나지 않고 파드가 도는 동안 계속 실행된다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-logging
spec:
  initContainers:
  - name: log-shipper
    image: example/log-agent:1.0
    restartPolicy: Always    # 사이드카
    command: ["sh", "-c"]
    args: ["tail -F /logs/app.log"]
    volumeMounts:
    - {name: logs, mountPath: /logs}
  containers:
  - name: app
    image: example/tools:1.0
    command: ["sh", "-c"]
    args:
    - |
      while true; do
        date >> /logs/app.log
        sleep 2
      done
    volumeMounts:
    - {name: logs, mountPath: /logs}
  volumes:
  - name: logs
    emptyDir: {}
```

앱이 `emptyDir` 볼륨에 쓴 로그를 사이드카가 같은 볼륨에서 읽는다.

| 방식 | 시작 순서 | 종료 순서 | Job에서 | 왜 |
|:-----|:---------|:---------|:-------|:---|
| `containers`에 추가 | 앱과 함께 시작하고 순서가 보장되지 않는다 | 순서가 보장되지 않고, 앱 컨테이너가 끝나도 사이드카는 계속 돌 수 있다 | 사이드카가 끝나지 않으면 파드가 끝나지 않아 Job도 완료되지 않는다 | 파드의 앱 컨테이너들은 대등하다 |
| `initContainers`와 `restartPolicy: Always` | 앱보다 먼저 시작하고, 시작이 확인되면(startupProbe가 있으면 통과하면) 다음 컨테이너가 시작한다 | 앱 컨테이너가 끝난 뒤 | 앱 컨테이너가 작업을 마치면 사이드카가 내려가므로, 사이드카 때문에 Job의 완료가 막히지 않는다 | init 순서 규칙을 빌려 "먼저 뜨고 나중에 내려가는" 컨테이너를 만든 것이다 |

앱보다 늦게 뜬 프록시 사이드카 때문에 앱의 첫 요청이 실패하는 문제는, 프록시가 요청을 받을 준비까지 확인하는 `startupProbe`를 사이드카에 두면 막힌다. 그 검사를 통과해야 앱 컨테이너가 시작하기 때문이다. 같은 파드 안에서는 `localhost`로 서로 부른다.

---

## 12. 오토스케일링 개요

| 대상 | 수평 | 수직 | 왜 |
|:-----|:-----|:-----|:---|
| 워크로드 | HPA가 파드 수를 바꾼다 | VPA가 컨테이너의 requests(설정에 따라 limits도)를 권고하거나 바꾼다 | 부하를 파드 수로 나눌지, 파드 하나의 크기로 감당할지가 갈린다 |
| 클러스터 | 노드 오토스케일러가 노드 수를 바꾼다 | 노드를 더 큰 머신으로 바꾼다 | 파드를 놓을 자리가 모자라면 노드를 늘린다 |

HPA(HorizontalPodAutoscaler)는 목표 메트릭과 파드 수의 범위를 선언하는 오브젝트이고, 컨트롤러 매니저의 HPA 컨트롤러가 그것을 읽어 대상의 `replicas`를 바꾼다. 첫째 원리 그대로다. VPA와 노드 오토스케일러는 따로 설치하는 구성 요소다. `kubectl scale`은 `replicas`를 직접 바꾸는 명령형 명령이고, `kubectl autoscale`은 대상, CPU 목표 사용률, 최소와 최대 파드 수를 인자로 받아 HPA 오브젝트를 만드는 명령형 단축이다.

```bash
kubectl autoscale deployment web \
  --cpu=50% --min=2 --max=10
```

CPU 같은 리소스 메트릭을 기준으로 삼는 HPA는 리소스 메트릭 API에서 파드의 사용량을 읽고, 그 API를 제공하는 구성 요소가 없으면 사용량을 읽지 못해 파드 수를 조정하지 않는다. HPA는 사용자 정의 메트릭이나 외부 메트릭을 기준으로 삼을 수도 있다. 사용률의 분모는 컨테이너의 `requests`이므로, 그 자원의 requests가 없는 컨테이너가 있으면 파드의 사용률을 정의할 수 없어 HPA가 그 메트릭으로 파드 수를 계산하지 못한다.

CPU 사용률을 기준으로 삼으면 계산 대상 파드의 CPU 사용량 합을 CPU requests 합으로 나눈 비율을 쓰고, 기본 권고 파드 수는 `ceil(현재 파드 수 × 현재 사용률 / 목표 사용률)`이다. 목표와의 차이가 허용 오차(기본 10%) 안이면 조정하지 않고, 계산한 권고에는 안정화 규칙과 최소·최대 파드 수가 적용된다. 파드 셋의 CPU 사용률이 2%이고 목표가 50%면 `ceil(3 × 2 / 50) = 1`이지만 최소 파드 수 2 아래로는 줄이지 않는다. 줄일 때는 안정화 창(기본 5분)에 기록된 권고 가운데 가장 큰 값을 고르므로, 최근에 더 많은 파드가 필요하다는 권고가 있었다면 잠깐의 사용량 감소로 파드 수가 크게 줄지 않는다.

HPA도 Deployment의 `spec.replicas`를 바꾸는 주체다. 매니페스트에 `replicas`가 남아 있으면 그 파일을 다시 적용할 때 HPA가 정한 값을 파일의 값으로 되돌릴 수 있다. HPA가 파드 수를 늘려도 기존 노드에 requests를 채울 자리가 없으면 새 파드는 배치되지 못하고, 노드 오토스케일러는 이렇게 배치되지 못한 파드의 requests와 배치 조건을 보고 노드를 늘린다. 같은 자원을 기준으로 HPA와 VPA를 한 워크로드에 함께 걸면, 한쪽이 파드 수를 바꾸고 다른 쪽이 파드 크기를 바꾸면서 서로의 입력을 흔든다.

---

## 핵심 정리

| 개념 | 설명 | 왜 |
|:-----|:-----|:---|
| 매니페스트 | 원하는 상태의 선언. 선언형은 `apply`로 적용한다 | 컨트롤러가 관찰된 상태를 맞추므로, 같은 선언을 다시 적용하면 이미 일치하는 필드는 바뀌지 않는다 |
| 셀렉터 | 컨트롤러가 관리할 대상을 고르는 조건. 템플릿 라벨과 맞아야 하고, 워크로드 컨트롤러에서는 만든 뒤 바꿀 수 없다 | 맞지 않으면 API 서버가 거절하고, 소유 관계는 소유자 참조에 기록된다 |
| Deployment | ReplicaSet을 갈아 끼우며 롤아웃과 롤백을 한다 | 파드는 고치지 않고 바꾸며, `pod-template-hash`가 버전별 파드를 가른다 |
| RollingUpdate | `maxSurge`와 `maxUnavailable`로 교체의 여분과 결손을 정한다 | `maxUnavailable: 0`이면 롤아웃이 사용 가능한 파드를 원하는 수 아래로 줄이지 않는다 |
| Recreate | 모두 내린 뒤 새로 만든다 | 업데이트 동안 두 버전이 공존하지 않는 대신 빈 시간이 생긴다 |
| 롤백 | 이전 템플릿을 다시 적고, 일치하는 ReplicaSet이 새 리비전 번호를 받는다 | 리비전의 실체는 ReplicaSet이다 |
| 잘못된 이미지 | `maxUnavailable: 0`인 RollingUpdate에서는 사용 가능한 이전 파드를 유지한 채 교체가 멈춘다 | `progressDeadlineSeconds`가 지나면 실패로 보고하고, 되돌리지는 않는다 |
| ConfigMap | 설정을 이미지 밖에 둔다 | 환경 변수는 파드를 다시 띄우기 전까지 고정, 볼륨은 kubelet이 갱신, `subPath`는 갱신 없음 |
| Secret | base64 표현. 암호화가 아니다 | 저장 시 암호화와 RBAC는 따로 설정한다 |
| 일반 init, 네이티브 사이드카 | 앱보다 먼저 순서대로 실행되어 끝나는 컨테이너, 앱보다 먼저 떠서 앱이 끝난 뒤 내려가는 컨테이너 | 둘 다 `initContainers`에 두고, `restartPolicy: Always`가 둘을 가른다 |
| Blue/Green, Canary | Service 셀렉터 전환, 파드 수에 따른 연결 비율 | `strategy`가 아니라 Deployment 둘과 Service로 만든다 |
| HPA | 메트릭으로 파드 수를 바꾼다 | 리소스 메트릭의 사용률은 requests가 분모다 |

{{< callout type="info" >}}
**용어 정리**
- **매니페스트**: 원하는 상태를 선언한 YAML 파일
- **셀렉터, 라벨**: 컨트롤러가 관리할 대상을 고르는 조건과 오브젝트에 붙은 키-값 표시
- **소유자 참조**: 오브젝트의 `metadata.ownerReferences`. 소유 관계를 기록하고, 관리하는 컨트롤러는 `controller: true`로 표시한다
- **pod-template-hash**: Deployment가 파드 템플릿에서 계산해 ReplicaSet과 파드에 붙이는 라벨
- **롤아웃, 리비전**: 템플릿 변경으로 일어나는 ReplicaSet 교체와 그 기록. 리비전의 실체는 ReplicaSet
- **maxSurge, maxUnavailable**: 원하는 수보다 더 둘 수 있는 수와 모자라도 되는 수. 백분율은 각각 올림과 내림
- **minReadySeconds**: 준비된 파드가 사용 가능으로 세어지기까지 기다리는 시간(기본 0)
- **progressDeadlineSeconds**: 롤아웃이 이 시간 동안 진전이 없으면 실패로 보고한다(기본 600초)
- **ConfigMap**: 일반 설정값을 담는 오브젝트. 1MiB까지
- **Secret**: 민감 정보를 담는 오브젝트. 값은 base64로 표현되고 기본 설정에서는 암호화되지 않는다
- **Downward API**: 파드 자신의 메타데이터와 자원 한도를 컨테이너에 넣는 방법
- **일반 init 컨테이너**: 앱 컨테이너보다 먼저 순서대로 실행되고 끝나는 컨테이너
- **네이티브 사이드카**: `restartPolicy: Always`인 init 컨테이너. 앱보다 먼저 뜨고 앱이 끝난 뒤 내려간다
- **Sidecar, Adapter, Ambassador**: 한 파드에 컨테이너를 여럿 두는 설계 패턴
- **HPA**: 메트릭에 따라 파드 수를 바꾸는 오브젝트와 그 컨트롤러. 리소스 메트릭을 쓰려면 리소스 메트릭 API가 있어야 한다
{{< /callout >}}
