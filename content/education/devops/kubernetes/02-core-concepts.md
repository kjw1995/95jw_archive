---
title: "02. 핵심 개념"
date: 2026-04-23
weight: 2
---

이 장은 클러스터를 이루는 구성 요소와, 그 위에서 다루는 오브젝트의 종류를 하나씩 본다. 원리는 셋이다. 첫째, **클러스터의 원하는 상태와 관찰된 상태는 API 오브젝트로 표현되어 etcd에 저장되고, 구성 요소들은 API 서버를 거쳐 그 오브젝트를 읽고 바꾼다.** 스케줄러, 컨트롤러, kubelet은 서로 직접 지시하지 않고 API 서버의 오브젝트 변경을 지켜보다 자기 몫을 하고, 그 결과를 다시 API 서버에 기록한다. 둘째, **"몇 개여야 하는가"는 컨트롤러가, "어느 노드에 놓는가"는 스케줄러가, "실제로 실행하는 것"은 kubelet이 맡는다.** Deployment, Job, DaemonSet 같은 워크로드 오브젝트는 파드를 몇 개, 언제, 어느 노드에, 어떤 순서로 둘지의 규칙을 적은 것이고, 종류마다 그 규칙을 지키는 컨트롤러가 따로 있다. 셋째, **파드는 교체되면 IP가 달라질 수 있으므로, 파드에 닿는 길은 Service의 이름과 안정된 주소로 둔다.** 클러스터 DNS가 이름을, Service가 가상 IP를 주고(가상 IP 없이 파드 주소를 직접 알려 주는 헤드리스 Service도 있다), 각 노드의 kube-proxy(또는 그 일을 대신하는 네트워크 구현)가 가상 IP로 온 트래픽을 파드로 보낸다.

---

## 1. 클러스터 아키텍처

```text
┌─────── 컨트롤 플레인 ───────┐
│ kube-apiserver   etcd       │
│ kube-scheduler              │
│ kube-controller-manager     │
└─────────────────────────────┘
               ▲
    ┌──────────┼──────────┐
    │          │          │
┌───┴───┐  ┌───┴───┐  ┌───┴───┐
│노드 1 │  │노드 2 │  │노드 3 │
│kubelet│  │kubelet│  │kubelet│
│ proxy │  │ proxy │  │ proxy │
│런타임 │  │런타임 │  │런타임 │
│ 파드  │  │ 파드  │  │ 파드  │
└───────┘  └───────┘  └───────┘
 proxy: kube-proxy
 ▲: kubelet이 API 서버에 연결해
    배정된 파드를 읽고 상태를 보고
```

| 부분 | 역할 | 왜 나누나 |
|:-----|:-----|:---------|
| 컨트롤 플레인 | 클러스터의 상태를 저장하고, 파드를 어디에 몇 개 둘지 결정한다. API 서버, etcd, 스케줄러, 컨트롤러 매니저 | 결정의 기준이 되는 상태를 한 곳에서 관리한다 |
| 워커 노드 | 결정된 파드를 실제로 실행한다. kubelet, kube-proxy, 컨테이너 런타임 | 실행은 여러 노드에 나눠야 늘리고 줄일 수 있다 |

첫째 원리의 지도다. 파드를 배치하고 실행하는 일에서 컨트롤 플레인은 노드에 명령을 내려보내지 않는다. 결정한 내용을 API 서버에 오브젝트로 적어 두고, 각 노드의 kubelet이 API 서버에 연결해 자기 노드에 배정된 파드를 읽어 간다. 로그 조회나 컨테이너 접속처럼 API 서버가 kubelet에 직접 연결하는 요청은 따로 있다. 그림은 역할을 나눈 것이다. 컨트롤 플레인 구성 요소를 파드로 띄우는 구성에서는 컨트롤 플레인 머신에도 kubelet이 돈다. 컨트롤 플레인을 여러 머신에 두어 장애에 대비하는 클러스터도 있고, 한 머신이 두 역할을 함께 하는 작은 클러스터도 있다.

---

## 2. 컨트롤 플레인 구성 요소

### 2.1 etcd

**분산 키-값 저장소**이고, 클러스터의 오브젝트가 여기에 저장된다. 노드, 파드, ConfigMap, Secret, Deployment 같은 오브젝트가 API 서버를 거쳐 키 하나에 하나씩 들어간다.

| 성질 | 뜻 | 왜 etcd인가 |
|:-----|:---|:-----------|
| 키-값 | API 서버가 `/registry/pods/default/web` 같은 키에 오브젝트 하나를 저장한다 | 오브젝트의 종류가 늘어도 같은 방식으로 담는다 |
| 분산 합의(Raft) | 리더가 변경 기록을 다른 구성원에 복제하고, 과반수가 받아들이면 쓰기가 확정된다 | 과반수가 살아 있는 동안은 일부 구성원이 멈춰도 확정된 상태를 잃지 않는다 |
| watch | 키가 바뀌면 지켜보는 쪽에 알린다 | API 서버가 변경을 받아 자기 클라이언트들에게 다시 나눠 준다 |
| 리비전 | 저장소가 바뀔 때마다 새 리비전 번호가 매겨진다 | 기본 저장소 구현에서 오브젝트의 `resourceVersion`이 이 값에서 나온다 |

과반수가 필요하므로 세 대면 한 대가, 다섯 대면 두 대가 멈춰도 쓰기를 이어 간다. 네 대로 늘려도 견딜 수 있는 대수는 세 대일 때와 같으므로, 같은 장애 허용 범위를 더 적은 구성원으로 얻으려고 etcd를 홀수 대로 꾸린다. API 서버는 오브젝트마다 `resourceVersion`을 붙여 돌려준다. 오브젝트가 바뀌면 이 값도 바뀐다. 클라이언트가 읽었던 값을 실어 수정을 요청하면, 그사이 오브젝트가 바뀐 경우 API 서버가 충돌로 거절한다(낙관적 동시성). 지켜보기를 어디서부터 이어 받을지도 이 값으로 정하고, 클라이언트는 API 서버에서 받은 값을 그대로 쓴다.

{{< callout type="info" >}}
원하는 상태는 etcd에 기록되어야 바뀐 것이다. Deployment를 적용하는 요청이 성공했다는 것은 파드가 떴다는 뜻이 아니라 **"떠 있어야 한다"는 원하는 상태가 API 오브젝트에 반영됐다**는 뜻이고, 그 뒤의 일은 4절의 순서대로 다른 구성 요소들이 비동기로 한다. 그래서 etcd의 데이터를 잃으면 클러스터의 원하는 상태와 기록을 함께 잃는다.
{{< /callout >}}

### 2.2 kube-apiserver

**클러스터 상태로 들어오는 문**이다. kubectl도, 스케줄러도, 컨트롤러도, kubelet도 이 문으로 들어오고, 기본 구성에서 etcd에 직접 읽고 쓰는 것은 API 서버뿐이다. 오브젝트를 만들거나 바꾸는 요청은 다음 순서로 처리된다. 읽기 요청은 인증과 인가를 거친 뒤 어드미션 없이 처리된다.

| 순서 | 하는 일 | 왜 한 곳에서 |
|:-----|:-------|:-----------|
| 1 | 인증: 요청을 보낸 주체가 누구인지 확인한다 | 문이 하나라야 지킬 곳도 하나다 |
| 2 | 인가: 그 주체가 이 동작을 해도 되는지 확인한다 | 권한 정책을 한 곳에서 적용한다 |
| 3 | 기본값과 변경 어드미션: API에 정의된 기본값을 채우고, 정책에 따라 오브젝트를 고친다 | 저장 전에 클러스터의 규칙을 덧입힌다 |
| 4 | 검증: 스키마와 검증 어드미션 정책에 맞는지 본다 | 잘못된 상태가 저장되지 않게 한다 |
| 5 | 저장: etcd에 쓴다 | 저장된 것만 다른 구성 요소가 본다 |
| 이후 | watch: 저장된 변경이 그 오브젝트를 지켜보는 클라이언트에게 전해진다 | 구성 요소들이 서로를 몰라도 된다 |

첫째 원리의 문이다. 이 문은 HTTP 위의 REST API이고, 파드 목록은 `/api/v1/namespaces/default/pods` 같은 경로로 읽는다. 구성 요소들이 이 API를 거쳐 상태를 주고받으므로, 각 구성 요소는 다른 구성 요소의 내부를 몰라도 된다. API 서버는 오브젝트의 영속 상태를 etcd에 두므로, 여러 개를 함께 띄워 같은 저장소를 쓰며 요청을 나눠 받을 수 있다.

### 2.3 kube-scheduler

**노드가 정해지지 않은 파드를 어느 노드에 놓을지** 정한다. 놓을 자리를 정하기만 하고, 실제로 실행하는 것은 그 노드의 kubelet이다.

```text
새 파드 (spec.nodeName 비어 있음)
           │
           ▼
1. 필터링: 놓을 수 없는 노드를 뺀다
  · 요청량만큼 자원이 남는가
  · 막는 taint를 견디는가
  · 필수 노드 조건(nodeSelector 등)
           │
           ▼
2. 점수: 남은 노드에 점수를 매긴다
  · 자원을 고르게 쓰는가
  · 선호 조건에 맞는가
           │
           ▼
3. 바인딩: 고른 노드에 파드를 묶는다
```

둘째 원리의 "어디에"다. 스케줄러가 남기는 결과는 파드를 노드에 묶는 바인딩이고, 그 결과 파드의 `spec.nodeName`이 채워진다. 자원을 따질 때 보는 것은 노드의 할당 가능한 자원과 파드들의 **요청량(`requests`)** 이고, 실제 사용량이 아니다. `PreferNoSchedule` taint나 선호 어피니티처럼 "되도록"인 조건은 거르지 않고 점수에 반영한다. 필터링을 통과한 노드가 없으면 파드는 노드가 정해지지 않은 채 `Pending`으로 남고, 이유가 파드의 이벤트로 기록된다. 스케줄러는 노드가 늘거나 다른 파드가 지워지는 것처럼 클러스터가 바뀌면 그 파드를 다시 시도한다.

### 2.4 kube-controller-manager

**쿠버네티스에 들어 있는 여러 컨트롤러를 한 프로세스에서 돌린다.** 컨트롤러는 저마다 자기가 맡은 오브젝트의 원하는 상태와 현재 상태를 견주어 차이를 줄인다.

| 컨트롤러 | 지키는 것 | 왜 따로인가 |
|:--------|:--------|:----------|
| Node | 노드의 생존 신호를 보고, 끊기면 노드의 `Ready` 조건을 `Unknown`으로 바꾸고 taint를 붙인다 | 노드의 상태는 파드와 다른 시간 단위로 바뀐다 |
| ReplicaSet | 파드의 개수 | 개수만 지키는 가장 단순한 규칙이다 |
| Deployment | 어느 ReplicaSet이 몇 개의 파드를 가질지 | 버전 교체의 순서를 맡는다 |
| Job, CronJob | 목표 성공 수와 실패 조건, 예정 시각마다 Job 생성 시도 | 완료와 예약은 개수와 다른 규칙이다 |
| DaemonSet | 조건에 맞는 노드마다 파드 하나 | 개수를 노드가 정한다 |
| EndpointSlice | Service 셀렉터에 맞는 파드들의 주소 목록 | 파드가 바뀌면 목록도 바뀌어야 한다 |
| ServiceAccount | 네임스페이스마다 `default` 서비스 계정 | 계정을 적지 않은 파드가 이것을 쓴다 |
| Namespace | 지워지는 네임스페이스 안의 오브젝트 정리 | 정리는 안의 것부터 해야 한다 |
| 가비지 컬렉터 | 소유자(`ownerReferences`)가 지워진 오브젝트 정리 | 기본 삭제 방식에서는 Deployment를 지우면 ReplicaSet과 파드도 정리된다 |

둘째 원리의 "몇 개"가 이 프로세스 안에 있다. 컨트롤러들은 각자 독립된 루프라, 어떤 오브젝트가 만들어진 직후에는 그것에 딸린 오브젝트가 아직 없을 수 있다. 예를 들어 새 네임스페이스의 `default` 서비스 계정은 ServiceAccount 컨트롤러가 만들어 주므로, 그 전에 그 네임스페이스에 파드를 만들면 서비스 계정이 없다는 이유로 거절될 수 있다. 클라우드 제공자의 API와 연동하는 컨트롤러(외부 로드밸런서를 만들거나 클라우드의 노드 정보를 반영하는 일)는 cloud-controller-manager라는 별도 구성 요소에서 돈다.

Node 컨트롤러는 노드의 생존 신호(kubelet의 노드 상태 보고와 9절의 Lease 갱신)가 정해진 유예 시간 동안 끊기면 노드의 `Ready` 조건을 `Unknown`으로 바꾸고 `node.kubernetes.io/unreachable` taint를, 노드가 준비되지 않았다고 보고되면(`Ready`가 `False`) `node.kubernetes.io/not-ready` taint를 `NoExecute` 효과로 붙인다. 파드를 만들 때 API 서버의 어드미션 단계가 이 두 taint를 300초 동안 견디는 toleration을 기본으로 붙이므로(파드에 직접 적은 것이 없을 때), 그 시간 동안 taint가 남아 있으면 taint 기반 축출 컨트롤러가 파드의 삭제를 요청한다. 노드가 응답하지 않으면 그 노드의 컨테이너가 실제로 멈췄는지 확인할 수 없어 파드 오브젝트가 종료 중으로 남을 수 있다. ReplicaSet처럼 개수를 지키는 컨트롤러는 종료 중인 파드를 세지 않으므로 대체 파드를 만들고, 스케줄러가 그 파드를 놓을 노드를 다시 찾는다.

---

## 3. 워커 노드 구성 요소

### 3.1 kubelet

**노드마다 하나 있는 에이전트**다. API 서버를 지켜보다 자기 노드에 배정된 파드가 생기면 컨테이너 런타임에 실행을 요청하고, 그 결과를 API 서버에 기록한다.

| 하는 일 | 왜 |
|:-------|:---|
| 노드를 클러스터에 등록하고, 노드의 자원과 상태를 보고한다 | 스케줄러가 놓을 자리를 알아야 한다 |
| 노드의 Lease를 주기적으로 갱신한다 | Node 컨트롤러가 노드의 생존을 판단한다 |
| 자기 노드에 배정된 파드를 런타임에 CRI로 요청해 실행하고 지운다 | 둘째 원리의 "실제로 실행하는 것"이다 |
| 볼륨을 준비해 컨테이너에 마운트한다 | 컨테이너가 시작되기 전에 있어야 한다 |
| 프로브를 실행하고 파드의 `status`를 기록한다 | 다른 구성 요소는 기록된 상태만 본다. liveness 프로브가 정해진 횟수만큼 연속으로 실패하면 컨테이너를 종료하고 재시작 정책에 따라 다시 시작하고, readiness 프로브가 자기에게 정한 연속 실패 기준에 이르면 파드를 준비되지 않은 것으로 표시한다(두 프로브의 기준은 따로 정한다) |

사용자나 워크로드 컨트롤러가 만든 파드 오브젝트는 kubelet이 만들지 않는다. 그 파드에 이 노드가 적히면 kubelet이 그것을 읽어 실행할 뿐이다. 예외로, 노드의 정해진 디렉터리에 둔 매니페스트를 kubelet이 API 서버 없이 직접 실행하는 **정적 파드**가 있다. kubelet은 정적 파드를 API 서버에서도 볼 수 있게 그것을 비추는 미러 파드를 만들어 둔다. 컨트롤 플레인 구성 요소를 정적 파드로 띄우는 구성이 이 방식을 쓴다.

{{< callout type="warning" >}}
kubelet은 **자기가 관리할 파드보다 먼저** 노드에서 돌고 있어야 한다. 파드를 실행하는 것이 kubelet이기 때문이다. 그래서 노드를 클러스터에 붙이기 전에 kubelet과 컨테이너 런타임이 노드에 먼저 있어야 한다.
{{< /callout >}}

### 3.2 kube-proxy

**Service의 가상 IP를 각 노드에서 실제로 동작하게 만드는 것**이다. 노드마다 돌면서 API 서버의 Service와 EndpointSlice를 지켜보고, "이 가상 IP와 포트로 오는 패킷은 이 파드들 가운데 하나로 보낸다"는 규칙을 노드의 커널에 적는다.

```text
        클라이언트 파드
              │ 가상 IP:포트로 보냄
              ▼
     노드의 커널 규칙
              │ 파드 하나를 고름
              ▼
┌────────┬────────┬────────┐
│ 파드 A │ 파드 B │ 파드 C │
└────────┴────────┴────────┘
```

| 모드 | 어떻게 | 왜 |
|:-----|:------|:---|
| iptables | netfilter의 iptables 규칙으로 목적지를 파드 주소로 바꾼다 | 규칙을 차례로 맞춰 보므로 Service가 많아지면 처리와 갱신 비용이 커진다 |
| IPVS | 커널의 L4 로드밸런서(IPVS)로 나눈다 | 해시 테이블로 찾고, 여러 분배 방식을 고를 수 있다 |
| nftables | nftables 규칙으로 같은 일을 한다 | 맵으로 찾으므로 Service가 많아도 처리 비용이 덜 늘어난다 |

셋째 원리의 손발이다. 클라이언트 파드가 Service의 가상 IP로 보낸 패킷은 그 파드가 있는 노드의 규칙에서 목적지가 파드의 IP로 바뀌어 전달된다. iptables 모드의 기본 동작에서는 새 연결마다 전달할 수 있는 파드 가운데 하나를 무작위로 고르고, 이미 정해진 연결은 커널의 연결 추적(conntrack)이 같은 파드로 이어 준다. iptables나 nftables 모드에서 가상 IP는 노드의 어느 네트워크 인터페이스에도 붙어 있지 않고 규칙 안에만 있는 주소다. kube-proxy를 두지 않고 네트워크 플러그인이 같은 일을 하는 클러스터도 있다.

### 3.3 컨테이너 런타임

kubelet의 요청을 받아 컨테이너를 실제로 만드는 것이다. kubelet은 **CRI(Container Runtime Interface)** 로 요청하므로, 노드에는 CRI를 구현한 런타임(containerd, CRI-O 등)이 있어야 한다. 리눅스에서 이런 런타임은 그 아래의 OCI 런타임(runc, crun 등)으로 네임스페이스와 cgroup을 설정해 컨테이너 프로세스를 시작한다.

| 층 | 하는 일 | 왜 |
|:---|:-------|:---|
| kubelet | 파드 명세를 읽고 CRI로 요청한다 | 런타임의 구현을 몰라도 된다 |
| CRI 런타임 | 이미지를 받고, 파드 샌드박스와 컨테이너를 만들고 지운다 | 파드라는 단위를 아는 층이다 |
| OCI 런타임 | 네임스페이스와 cgroup을 설정하고 컨테이너 프로세스를 시작한다 | 커널 기능을 직접 다루는 층이다 |

CRI는 컨테이너만이 아니라 **파드 샌드박스**를 다룬다. 런타임은 파드마다 샌드박스를 먼저 만들어 파드의 컨테이너들이 함께 쓸 네트워크 네임스페이스 같은 환경을 마련하고, 그 안에 컨테이너들을 넣는다. 리눅스에서는 이 공유 환경을 붙들어 두는 작은 인프라 컨테이너(pause 컨테이너)를 두는 구현이 있다. 앱 컨테이너가 다시 시작되어도 네트워크 환경은 샌드박스에 남아 있으므로 파드의 IP가 유지된다.

---

## 4. 파드가 실행되기까지

새 Deployment를 처음 만들 때 파드가 실행되기까지의 순서는 다음과 같다.

| 단계 | 누가 | 하는 일 | 왜 이 순서인가 |
|:-----|:-----|:-------|:-------------|
| 1 | kubectl | Deployment 매니페스트를 API 서버에 보낸다 | 원하는 상태를 저장하는 것까지가 요청의 몫이다 |
| 2 | API 서버 | 인증, 인가, 어드미션, 검증을 거쳐 etcd에 저장한다 | 저장되어야 다른 구성 요소가 본다 |
| 3 | Deployment 컨트롤러 | 템플릿에 맞는 ReplicaSet을 만든다 | Deployment는 템플릿마다 ReplicaSet을 둔다 |
| 4 | ReplicaSet 컨트롤러 | 모자란 수만큼 파드 오브젝트를 만든다. 아직 노드는 비어 있다 | 개수는 ReplicaSet이 지킨다 |
| 5 | 스케줄러 | 노드가 비어 있는 파드를 보고 노드를 골라 바인딩한다 | 노드를 정하는 것은 스케줄러다 |
| 6 | kubelet | 자기 노드에 배정된 파드를 보고 런타임에 CRI로 요청한다 | kubelet은 자기 노드의 파드만 맡는다 |
| 7 | 컨테이너 런타임 | 파드 샌드박스를 만들며 CNI 플러그인으로 네트워크를 붙이고, 필요하면 이미지를 받아 컨테이너를 만들고 시작한다 | 컨테이너를 실제로 만드는 것은 런타임이다 |
| 8 | kubelet | 컨테이너의 상태를 파드의 `status`로 API 서버에 기록한다 | 결과도 API 서버를 거쳐 공유된다 |

세 원리가 한 줄로 이어지는 곳이다. 파드를 배치하고 실행하는 동안 컨트롤 플레인 구성 요소와 kubelet은 서로 직접 지시하지 않고 API 서버의 오브젝트를 매개로 이어진다. kubectl은 원하는 상태를 저장하고, 컨트롤러는 오브젝트를 지켜보다 다음 오브젝트를 만들고, 스케줄러는 노드가 비어 있는 파드를 지켜보다 노드를 적고, kubelet은 자기 노드가 적힌 파드를 지켜보다 실행하고 결과를 적는다. 각 단계를 맡은 구성 요소는 스케줄 결과, 이미지 받기, 컨테이너 생성과 시작 같은 일을 이벤트로 남기므로, 파드가 실행되지 않을 때 이벤트는 이 순서의 어느 단계에서 멈췄는지를 찾는 단서가 된다.

---

## 5. 워크로드

### 5.1 Pod

**쿠버네티스에서 만들고 관리하는 가장 작은 배포 단위**다. 하나 이상의 컨테이너를 묶고, 묶인 컨테이너들은 네트워크와 저장소를 함께 쓸 수 있다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  labels:
    app: web
spec:
  containers:
  - name: web
    image: example/web:1.0
    ports:
    - containerPort: 8080
```

`containerPort`는 컨테이너가 쓰는 포트를 알려 두는 정보이고, 포트를 실제로 열어 요청을 받는 것은 컨테이너 안의 앱이다. 파드의 `status.phase`는 파드가 수명 주기의 어디에 있는지를 크게 나눈 값이다.

| 단계(phase) | 뜻 | 왜 |
|:-----------|:---|:---|
| Pending | 받아들여졌지만 컨테이너 가운데 하나 이상이 아직 실행 준비를 마치지 못했다 | 노드를 기다리거나 이미지를 받는 중일 수 있다 |
| Running | 노드에 묶였고 모든 컨테이너가 만들어졌으며, 하나 이상이 실행 중이거나 시작·재시작 중이다 | 실행 중이어도 요청을 받을 준비가 됐는지는 따로 본다 |
| Succeeded | 모든 컨테이너가 성공으로 끝났고 다시 시작하지 않는다 | 끝이 있는 일의 정상 종료다 |
| Failed | 모든 컨테이너가 끝났고 하나 이상이 실패로 끝났다 | 다시 시작하지 않는 실패다 |
| Unknown | 노드와의 통신 문제 등으로 파드의 상태를 알 수 없다 | 파드의 상태는 kubelet의 보고로 안다 |

요청을 받을 준비가 됐는지는 phase가 아니라 파드의 준비(`Ready`) 조건이 알려 준다.

컨테이너가 아니라 파드가 단위인 이유는 함께 있어야 하는 컨테이너들이 있기 때문이다. 다음 파드는 앱 컨테이너와, 앱이 남긴 로그 파일을 읽어 내보내는 컨테이너를 함께 둔다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-with-agent
spec:
  volumes:
  - name: logs
    emptyDir: {}
  containers:
  - name: web
    image: example/web:1.0
    volumeMounts:
    - name: logs
      mountPath: /var/log/web
  - name: log-agent
    image: example/log-agent:1.0
    volumeMounts:
    - name: logs
      mountPath: /logs
      readOnly: true
```

`web`이 `/var/log/web`에 쓴 파일을 `log-agent`는 `/logs`에서 읽는다. 둘이 같은 `emptyDir` 볼륨을 마운트했기 때문이다. 두 컨테이너는 네트워크 네임스페이스도 함께 쓰므로, `web`이 8080번에서 요청을 받는다면 `log-agent`에서 `localhost:8080`으로 `web`에 닿는다. 로그 수집기나 프록시처럼 앱 옆에 붙어 앱을 돕는 컨테이너를 같은 파드에 두는 방식을 사이드카 패턴이라고 한다. 앱보다 먼저 시작해 파드가 끝날 때까지 함께 도는 사이드카는 `initContainers`에 `restartPolicy: Always`를 주어 정의할 수도 있다.

{{< callout type="info" >}}
**여러 컨테이너를 담은 파드의 성질**
- 네트워크 네임스페이스를 함께 쓴다. 파드의 IP를 나눠 쓰고, `localhost`로 서로 닿으며, 같은 주소와 프로토콜의 같은 포트를 둘이 함께 열 수 없다
- 볼륨을 함께 마운트할 수 있다. 한쪽이 쓴 파일을 다른 쪽이 읽는다
- 함께 한 노드에 놓이고, 파드가 지워지면 함께 지워진다. 컨테이너는 저마다 따로 재시작될 수 있다
{{< /callout >}}

파드를 직접 만들면 그 파드를 다시 만들어 줄 컨트롤러가 없다. 파드가 지워지거나 노드와 함께 사라지면 그것으로 끝이다. 아래의 워크로드 오브젝트가 관리하는 파드가 사라지면, 컨트롤러가 그 워크로드의 규칙에 따라 필요한 경우 템플릿으로 새 파드를 만든다.

### 5.2 ReplicaSet

**지정한 수의 파드가 있도록 유지**하라는 오브젝트다. 둘째 원리의 "몇 개"를 지키는 가장 단순한 규칙이고, ReplicaSet 컨트롤러가 이 규칙을 지킨다.

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: web
        image: example/web:1.0
```

`selector`는 자기가 관리할 파드를 고르는 조건이고, `template`은 모자랄 때 새 파드를 찍어 내는 틀이다. ReplicaSet 컨트롤러는 자기가 소유한 파드 가운데 이미 끝났거나(`Succeeded`, `Failed`) 지워지는 중인 것을 뺀 활성 파드를 세어 셋보다 적으면 틀로 더 만들고, 많으면 줄인다. 셀렉터에 맞으면서 다른 컨트롤러가 소유하지 않은 파드가 있으면 ReplicaSet이 그 파드를 자기 것으로 삼기도 한다. 소유 관계는 파드의 `metadata.ownerReferences`에 기록된다. 5절의 매니페스트는 저마다 따로 보는 예라, 같은 네임스페이스에 함께 만들면 `app: web` 라벨이 겹쳐 이 ReplicaSet이 5.1절의 파드를 자기 것으로 삼을 수 있다.

{{< callout type="warning" >}}
ReplicaSet은 템플릿이 바뀌어도 **이미 있는 파드를 바꾸지 않는다.** 템플릿은 새로 만들 파드에만 쓰이고, 컨트롤러는 개수를 볼 뿐 파드의 내용이 템플릿과 같은지는 보지 않는다. 그래서 이미지를 바꾸는 것 같은 버전 교체는 ReplicaSet을 갈아 끼우는 Deployment가 맡는다.
{{< /callout >}}

### 5.3 Deployment

**파드 템플릿, 복제본 수, 교체 전략을 적는 오브젝트**다. Deployment 컨트롤러가 그에 맞게 ReplicaSet을 관리하며, 템플릿이 바뀔 때의 롤링 업데이트와 되돌리기를 맡는다. 상태를 따로 갖지 않는 애플리케이션을 배포하는 데 쓴다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  revisionHistoryLimit: 10
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: web
        image: example/web:1.0
        resources:
          requests:
            cpu: "250m"
            memory: "64Mi"
          limits:
            memory: "128Mi"
```

```text
Deployment  web
     │ 소유
     ▼
ReplicaSet  web-<템플릿 해시>
     │ 소유
     ▼
파드  web-<템플릿 해시>-<임의 문자열>
```

`requests`는 스케줄러가 노드를 고를 때 쓰는 요청량이고, `limits`는 실행 중에 kubelet과 런타임이 cgroup으로 적용하는 사용 한도다.

Deployment는 파드를 직접 세지 않는다. 파드 템플릿의 해시를 이름과 라벨(`pod-template-hash`)에 붙인 ReplicaSet을 만들고, 개수는 그 ReplicaSet에 맡긴다. 템플릿이 바뀌면 바뀐 템플릿의 ReplicaSet을 찾거나 새로 만들고, `strategy`에 정한 범위 안에서 새 ReplicaSet을 늘리고 이전 ReplicaSet을 줄인다. 위 설정은 업데이트 중에 원하는 개수보다 하나 많은 파드까지 만들 수 있고(`maxSurge: 1`), 사용 가능한 파드가 원하는 개수보다 하나까지 적어지는 것을 허용한다(`maxUnavailable: 1`). 종료 중인 파드는 이 계산과 별개로 잠시 남아 있을 수 있다. 전략을 `Recreate`로 두면 기존 파드를 모두 내린 뒤 새 파드를 만든다.

| 바꾼 것 | 일어나는 일 | 왜 |
|:-------|:----------|:---|
| `replicas` | 목표 파드 수가 바뀐다. 롤링 업데이트 중에 여러 ReplicaSet이 활성 상태라면 늘거나 준 몫을 각 ReplicaSet에 비례해 나눈다 | 템플릿이 그대로라 새 ReplicaSet이 필요 없다 |
| 파드 템플릿 | 새 템플릿의 ReplicaSet에서 파드를 만들고 이전 ReplicaSet의 파드를 줄인다(롤아웃) | 파드는 고치지 않고 새로 만든다 |
| 되돌리기 | 이전 리비전의 템플릿으로 바꿔 그 ReplicaSet을 다시 늘린다 | 이전 ReplicaSet이 `revisionHistoryLimit` 안에서 남아 있다 |
| 일시 정지 | 템플릿을 바꿔도 롤아웃을 시작하지 않는다 | 여러 변경을 모아 한 번에 내보낸다 |

Deployment, ReplicaSet, 파드 사이의 소유 관계 덕분에, 기본 삭제 방식에서는 Deployment를 지우면 가비지 컬렉터가 그것이 소유한 ReplicaSet과 파드를 함께 정리한다.

### 5.4 Job과 CronJob

**Job**은 끝나야 하는 일을 맡고, **CronJob**은 예정 시각마다 Job을 만든다.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: report
spec:
  completions: 1
  backoffLimit: 3
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: report
        image: example/report:1.0
```

Deployment와 다른 점은 **끝**이 있다는 것이다. Job 컨트롤러는 성공으로 끝난 파드가 `completions`에 이를 때까지 파드를 실행하고, 재시도 한도는 실패한 파드 수로 판단하고, `OnFailure`에서는 `Pending`이나 `Running` 상태인 파드의 컨테이너 재시작 횟수도 따로 센다. 어느 한쪽이 `backoffLimit`에 따른 실패 조건에 이르면 Job을 실패로 표시한다. `restartPolicy: Never`면 kubelet이 실패한 컨테이너를 다시 시작하지 않으므로 Job 컨트롤러가 새 파드를 만들고, `OnFailure`면 kubelet이 같은 파드 안에서 컨테이너를 다시 시작한다. 파드 자체가 실패하거나 사라지면 어느 쪽이든 Job 컨트롤러가 완료 조건과 재시도 한도를 확인해, 필요하면 새 파드를 만든다. 끝난 Job과 그 파드 오브젝트는 지워질 때까지 남아 완료 여부와 종료 상태를 확인할 수 있다. 파드 템플릿의 `restartPolicy`가 Deployment처럼 `Always`가 아니라 `Never`나 `OnFailure`여야 하는 이유도 끝이 있기 때문이다. 성공한 컨테이너를 다시 시작하면 안 된다.

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: nightly-report
spec:
  schedule: "0 2 * * *"
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      backoffLimit: 3
      template:
        spec:
          restartPolicy: OnFailure
          containers:
          - name: report
            image: example/report:1.0
```

```text
┌──────── 분 (0-59)
│ ┌────── 시 (0-23)
│ │ ┌──── 일자 (1-31)
│ │ │ ┌── 월 (1-12)
│ │ │ │ ┌ 요일 (0-6, 일요일=0)
│ │ │ │ │
* * * * *

*/5 * * * *     5분마다
0 */2 * * *     2시간마다 정각
0 9-18 * * 1-5  평일 9시-18시 정각
```

| `concurrencyPolicy` | 앞 Job이 아직 돌 때 | 왜 |
|:-------------------|:-----------------|:---|
| Allow | 새 Job을 함께 실행한다 | 겹쳐 돌아도 되는 일 |
| Forbid | 새 Job을 건너뛴다 | 같은 일이 겹치면 안 될 때 |
| Replace | 앞 Job을 지우고 새 Job으로 바꾼다 | 최신 실행만 의미가 있을 때 |

CronJob 컨트롤러는 예정 시각이 되면 `jobTemplate`으로 Job 생성을 시도한다. 시각은 `timeZone`을 적지 않으면 컨트롤러 매니저의 시간대를 따른다. 예정은 대략 한 번이라, 컨트롤러가 멈춰 있었거나 시계가 어긋난 경우에는 한 시각에 Job이 만들어지지 않거나 둘이 만들어질 수 있다. 그래서 실행 횟수에 따라 결과가 달라지는 작업이라면 중복 처리가 생길 수 있다.

### 5.5 DaemonSet

**조건에 맞는 노드마다 파드를 하나씩** 둔다. 로그 수집, 모니터링 에이전트, 네트워크 플러그인처럼 노드마다 있어야 하는 것의 자리다.

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: log-agent
spec:
  selector:
    matchLabels:
      app: log-agent
  template:
    metadata:
      labels:
        app: log-agent
    spec:
      tolerations:
      - operator: Exists
      containers:
      - name: log-agent
        image: example/log-agent:1.0
        volumeMounts:
        - name: varlog
          mountPath: /var/log
          readOnly: true
      volumes:
      - name: varlog
        hostPath:
          path: /var/log
```

`replicas`가 없다. 개수는 노드가 정하고, 노드가 클러스터에 들어오면 컨트롤러가 거기에도 파드를 하나 만들며, 노드가 빠지면 그 파드도 정리된다. 템플릿에 `nodeSelector`나 어피니티를 두면 조건에 맞는 노드에만 둔다. `operator: Exists`만 적은 toleration은 키와 효과를 가리지 않고 모든 taint를 견딘다. 그래서 이 예의 파드는 일반 워크로드를 막으려고 컨트롤 플레인 노드에 붙인 taint도 견디고, 다른 배치 조건을 만족하면 그 노드에도 놓인다(8절). 전용 노드나 유지보수를 위해 붙인 taint까지 모두 견디므로, 특정 taint만 견디게 하려면 `key`와 `effect`를 함께 적는다. 노드가 준비되지 않거나 응답하지 않을 때 붙는 `NoExecute` taint에 대한 시간 제한 없는 toleration은 이 설정과 별개로 DaemonSet 컨트롤러가 파드에 기본으로 더하므로, DaemonSet의 파드는 그 두 taint로는 내보내지지 않는다. `hostPath`는 노드의 디렉터리를 파드에 마운트하는 볼륨이라, 이 파드는 노드의 `/var/log`를 읽을 수 있다.

### 5.6 워크로드 비교

| 워크로드 | 지키는 것 | 왜 따로 있나 |
|:--------|:--------|:-----------|
| Pod | 컨테이너 묶음 하나 | 직접 만든 파드는 지워지거나 노드와 함께 사라지면 다시 만들어 주는 컨트롤러가 없다 |
| ReplicaSet | 파드 N개 | 개수만 지킨다 |
| Deployment | 현재 템플릿의 파드 N개 | 버전 교체와 되돌리기 |
| Job | 정한 수만큼 성공하거나 실패 조건에 이를 때까지 | 끝이 있는 일 |
| CronJob | 예정 시각마다 Job 생성 시도 | 예약된 일 |
| DaemonSet | 조건에 맞는 노드마다 하나 | 노드에 붙는 일 |
| StatefulSet | 이름과 순번이 고정된 N개(기본 정책은 순서대로 생성·종료), 파드마다 붙일 수 있는 저장소 | 데이터베이스처럼 "누가 몇 번인가"가 중요한 일 |

둘째 원리를 표로 편 것이다. Pod를 뺀 나머지는 모두 파드를 몇 개, 언제, 어느 노드에, 어떤 순서로 둘지의 규칙을 적은 워크로드 오브젝트이고, 종류마다 있는 컨트롤러가 그 규칙에 따라 파드를 직접 관리하거나(ReplicaSet, Job, DaemonSet, StatefulSet) 다른 워크로드 오브젝트를 만들어 관리한다(Deployment는 ReplicaSet을, CronJob은 Job을).

---

## 6. 서비스 (Service)

파드가 새로 만들어지면 IP가 달라질 수 있다. 셋째 원리대로 파드들 앞에 **안정된 이름과 가상 IP**를 두는 것이 Service이고, 라벨 셀렉터로 뒤에 둘 파드를 고른다.

```text
┌───────────────────────────┐
│ LoadBalancer              │
│  외부 로드밸런서 주소     │
│ ┌───────────────────────┐ │
│ │ NodePort              │ │
│ │  노드 IP:nodePort     │ │
│ │ ┌───────────────────┐ │ │
│ │ │ ClusterIP         │ │ │
│ │ │  가상 IP:port     │ │ │
│ │ └───────────────────┘ │ │
│ └───────────────────────┘ │
└───────────────────────────┘
```

| 유형 | 더하는 진입점 | 누가 부르나 | 왜 |
|:-----|:-----------|:----------|:---|
| ClusterIP | 클러스터 안의 가상 IP | 클러스터 안의 파드 | 기본 유형. 클러스터 안에서 쓰는 주소다 |
| NodePort | 각 노드의 같은 번호 포트 | 노드의 IP에 닿을 수 있는 클라이언트 | 외부 로드밸런서 없이 클러스터 밖에서 들어온다 |
| LoadBalancer | 외부 로드밸런서 | 클러스터 밖의 클라이언트 | 노드 하나가 아니라 로드밸런서 주소로 들어온다 |
| ExternalName | 외부 이름을 가리키는 DNS 별칭 | 클러스터 안의 파드 | 클러스터 밖의 서비스를 안의 이름으로 부른다 |

유형은 층이다. 기본 구성에서 NodePort는 ClusterIP에 노드 포트를 더하고, LoadBalancer는 거기에 외부 로드밸런서를 더한다. 그림은 이 포함 관계이고 패킷의 경로가 아니다. 각 진입점에서 파드까지 가는 경로는 구현과 트래픽 정책에 따라 다르며, 로드밸런서가 노드 포트를 거치지 않고 파드로 바로 보내는 구현도 있다. ExternalName은 가상 IP도 파드도 없이 DNS 별칭만 둔다.

### 6.1 ClusterIP

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 8080
```

`port`는 Service의 가상 IP에서 받는 포트이고, `targetPort`는 파드에서 요청을 받는 포트다. 클라이언트는 `web:80`으로 부르고, 트래픽은 같은 네임스페이스에서 `app: web` 라벨이 붙은 준비된 파드의 8080번으로 간다. `targetPort`에는 포트 번호 대신 컨테이너 포트의 이름을 적을 수도 있다.

이름은 클러스터 DNS가 준다. Service는 `<이름>.<네임스페이스>.svc.<클러스터 도메인>` 형식의 이름을 받는다. 클러스터 도메인이 `cluster.local`이라면 `dev`의 `web`은 `web.dev.svc.cluster.local`이다. 파드의 DNS 설정에는 `<네임스페이스>.svc.<클러스터 도메인>`과 `svc.<클러스터 도메인>` 등이 검색 도메인으로 들어 있어서, 같은 네임스페이스에서는 `web`, 다른 네임스페이스에서는 `web.dev` 같은 짧은 이름으로 부를 수 있다. `clusterIP: None`으로 둔 **헤드리스 Service**에는 가상 IP가 없고, 셀렉터가 있으면 DNS가 준비된 파드들의 IP를 직접 돌려준다.

Service 뒤에 누가 있는지는 **EndpointSlice**에 있다. EndpointSlice 컨트롤러가 셀렉터에 맞는 파드의 주소와 준비 상태를 여기에 적고, 각 노드의 kube-proxy가 이것을 읽어 규칙을 만든다. 준비되지 않은 파드의 주소는 준비되지 않았다는 표시와 함께 남고, 기본 설정의 Service는 그 주소로 새 트래픽을 보내지 않는다. Service는 셀렉터로 파드를 고를 뿐 파드를 소유하지 않는다. 셀렉터 없이 만든 ClusterIP Service는 EndpointSlice를 따로 적어 백엔드를 정할 수 있다.

### 6.2 NodePort

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-nodeport
spec:
  type: NodePort
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 8080
    nodePort: 30080
```

각 노드의 30080번 포트가 이 Service의 문이 된다(노드 포트를 열 노드 주소는 설정으로 좁힐 수 있다). 노드 포트는 기본으로 30000에서 32767 사이에서 고르며, 적지 않으면 그 범위에서 하나가 정해진다. 기본값인 `externalTrafficPolicy: Cluster`에서는 클라이언트가 어느 노드의 IP로 `:30080`을 부르든 그 노드의 규칙이 파드로 보내므로, 대상 파드가 없는 노드로 들어온 요청도 다른 노드의 파드로 전달된다. `externalTrafficPolicy: Local`로 두면 요청이 들어온 노드의 준비된 파드로만 보내고, 그 노드에 대상 파드가 없으면 다른 노드로 넘기지 않는다. 노드 사이로 넘기지 않으므로 출발지 주소를 바꿀 필요가 없어, 노드에 들어온 요청의 출발지 IP를 파드가 볼 수 있다.

### 6.3 LoadBalancer

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-lb
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 8080
```

{{< callout type="warning" >}}
LoadBalancer는 **외부 로드밸런서를 맡는 구현이 있어야** 완성된다. 그 구현의 컨트롤러가 로드밸런서를 구성하고 IP나 호스트 이름을 Service의 `status`에 적는다. 클라우드에서는 cloud-controller-manager의 Service 컨트롤러가 이 일을 맡을 수 있다. 그런 구현이 없는 클러스터에서는 Service를 만들어도 외부 주소가 정해지지 않은 채 남는다.
{{< /callout >}}

### 6.4 Ingress

HTTP와 HTTPS 요청을 호스트 이름과 경로에 따라 여러 Service로 나눠 보내는 규칙이다. Service의 유형이 아니라 별도의 오브젝트다.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop
spec:
  ingressClassName: example
  rules:
  - host: shop.example.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api
            port:
              number: 80
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web
            port:
              number: 80
```

`shop.example.com`에서 `/api`와 그 아래 경로(`/api/orders` 등)는 `api` Service로 가고, 그 밖의 경로는 `/` 규칙에 따라 `web` Service로 간다. 여러 경로가 맞으면 더 긴 경로가 이긴다. `Prefix`는 `/`로 나눈 경로 요소 단위로 비교하므로 `/api`는 `/api/orders`에는 맞지만 `/apis`에는 맞지 않고, 그래서 `/apis`는 `web`으로 간다.

Ingress는 규칙일 뿐이고, 그 규칙을 읽어 요청을 전달할 프록시나 로드밸런서를 구성하는 것은 **Ingress 컨트롤러**라는 별도의 구현이다. 클러스터에 Ingress 컨트롤러가 없으면 Ingress 오브젝트를 만들어도 아무 일도 일어나지 않는다. `ingressClassName`은 IngressClass 오브젝트의 이름이고, IngressClass에 이 규칙을 맡을 컨트롤러가 적혀 있다. Ingress를 쓰면 여러 Service가 하나의 HTTP 진입점을 함께 쓰고, 요청의 호스트와 경로에 따라 서로 다른 Service로 나뉜다.

---

## 7. 네트워크 통신

| 경우 | 경로 | 무엇이 하나 | 왜 |
|:-----|:-----|:----------|:---|
| 같은 파드의 컨테이너끼리 | `localhost`와 포트 | 공유하는 네트워크 네임스페이스 | 파드의 컨테이너들은 네트워크 네임스페이스를 함께 쓴다(5.1절) |
| 같은 노드의 파드끼리 | 파드 IP | CNI 플러그인이 꾸민 노드 안의 경로(가상 인터페이스와 브리지, 또는 라우팅) | 파드마다 자기 IP가 있다 |
| 다른 노드의 파드끼리 | 파드 IP | CNI 플러그인의 오버레이나 라우팅 | 노드를 건너도 파드 IP가 그대로 쓰인다 |
| 파드에서 Service로 | Service 이름과 가상 IP | 클러스터 DNS와 kube-proxy의 규칙 | 파드가 바뀌어도 같은 주소로 부른다(3.2절, 6절) |
| 클러스터 밖에서 안으로 | 노드 포트, 로드밸런서, Ingress | Service와 Ingress 컨트롤러 | 외부 클라이언트에게는 따로 진입점을 연다(6절) |

쿠버네티스의 기본 네트워크 모델은 이렇다. **파드마다 클러스터 안에서 쓰는 자기 IP가 있고, 모든 파드는 어느 노드에 있든 NAT 없이 그 IP로 서로 닿는다.** 노드의 에이전트도 그 노드의 파드에 닿는다. 이 모델을 어떻게 이루는지는 쿠버네티스가 정하지 않고 네트워크 구현에 맡기며, 파드에 네트워크를 붙이는 부분은 **CNI(Container Network Interface)** 규격을 따르는 플러그인이 맡는다. 파드끼리 닿을 수 있는 범위를 좁히는 것은 NetworkPolicy 같은 정책의 몫이다.

| 노드 사이 전달 방식 | 어떻게 | 왜 고르나 |
|:-----|:------|:---------|
| 오버레이 | 파드 사이의 패킷을 노드 사이의 패킷에 감싸 보낸다(VXLAN 등) | 노드 네트워크가 파드 대역을 몰라도 된다 |
| 라우팅 | 노드마다 맡은 파드 대역을 경로로 알린다(BGP 등) | 감싸는 부담 없이 파드 IP 그대로 보낸다 |

eBPF는 이 둘과 다른 축의 기술로, 커널 안에서 도는 프로그램으로 패킷 처리와 Service 전달, 관측을 구현한다. eBPF로 만든 네트워크 구현도 노드 사이 전달에는 오버레이나 라우팅을 쓰고, kube-proxy의 일을 대신하기도 한다.

CNI는 컨테이너 런타임이 네트워크 플러그인을 불러 파드 샌드박스에 네트워크를 붙이고 떼는 규격이다. CNI를 쓰는 런타임은 노드의 CNI 설정을 읽어 플러그인을 부르고, 플러그인은 파드의 네트워크 네임스페이스에 인터페이스를 만들고 IP와 경로를 정한다. 필요한 네트워크 설정이 없으면 런타임이 파드 네트워크를 준비하지 못하고, 노드는 준비되지 않은 상태로 보고될 수 있다.

---

## 8. Taint와 Toleration

특정 노드에 아무 파드나 놓이지 못하게 막는 표시가 **taint**(노드에 붙인다)이고, 그래도 놓여도 된다는 표시가 **toleration**(파드에 붙인다)이다.

```yaml
# 노드 오브젝트의 일부
spec:
  taints:
  - key: gpu
    value: "true"
    effect: NoSchedule
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: train
spec:
  tolerations:
  - key: gpu
    operator: Equal
    value: "true"
    effect: NoSchedule
  nodeSelector:
    gpu: "true"
  containers:
  - name: train
    image: example/train:1.0
```

| Effect | 뜻 | 왜 |
|:-------|:---|:---|
| NoSchedule | toleration이 없는 파드를 새로 놓지 않는다 | 이미 실행 중인 파드는 그대로 둔다 |
| PreferNoSchedule | 되도록 놓지 않는다 | 다른 노드가 없으면 놓을 수 있다 |
| NoExecute | 새로 놓지 않고, 맞는 toleration이 없는 실행 중인 파드도 내보낸다 | 맞는 toleration에 `tolerationSeconds`가 있으면 taint가 남아 있는 동안 그 시간만큼, 없으면 시간 제한 없이 머문다 |

둘째 원리의 "어디에"를 노드 쪽에서 쓴 것이다. 노드에 조건을 걸어 두면 스케줄러가 노드의 taint와 파드의 toleration을 견주어 거른다. 위 노드에는 `gpu=true:NoSchedule` taint가 있어서 toleration이 없는 파드는 놓이지 않고, 다른 노드에 자리가 없으면 `Pending`으로 남는다. taint를 떼면 그 파드들도 이 노드에 놓일 수 있다. `operator: Equal`은 키와 값을, `Exists`는 값과 관계없이 키를 견준다. `effect`를 적으면 효과도 같아야 하고, 적지 않으면 모든 효과에 맞는다.

toleration은 **허락이지 끌어당김이 아니다.** toleration이 있는 파드도 taint가 없는 다른 노드에 놓일 수 있다. 그래서 GPU 노드에만 놓으려면 위 예처럼 노드의 라벨(`gpu: "true"`라고 가정했다)을 고르는 `nodeSelector`나 어피니티를 함께 둔다. 파드가 GPU를 실제로 쓰려면 그 장치 자원을 따로 요청해야 한다. 컨트롤 플레인 노드에 `node-role.kubernetes.io/control-plane:NoSchedule` 같은 taint를 붙여 두면 그것을 견디지 못하는 일반 파드가 놓이지 않는다. 노드가 응답하지 않으면 2.4절의 Node 컨트롤러가 `NoExecute` taint를 붙이고, 허용 시간이 지나면 taint 기반 축출 컨트롤러가 파드를 내보낸다.

---

## 9. 네임스페이스

| 네임스페이스 | 용도 | 왜 처음부터 있나 |
|:-----------|:-----|:--------------|
| default | 다른 네임스페이스를 정하지 않았을 때 쓰는 공간 | 시작점이다 |
| kube-system | 쿠버네티스 시스템 구성 요소의 오브젝트 | 사용자 오브젝트와 섞지 않는다 |
| kube-public | 인증 여부와 관계없이 공개할 클러스터 정보를 두는 관례의 공간 | 실제로 누가 읽을 수 있는지는 권한 설정이 정한다 |
| kube-node-lease | 노드마다 하나씩 있는 Lease 오브젝트 | kubelet의 생존 신호를 가볍게 보낸다 |

새 클러스터에는 이 네 네임스페이스가 처음부터 있다. 넷째가 kubelet의 심장 박동이다. kubelet은 노드 오브젝트 전체를 짧은 간격으로 고치는 대신 작은 Lease 오브젝트를 주기적으로 갱신하고, 노드의 자세한 상태는 그보다 드물게 보고한다. 2.4절의 Node 컨트롤러는 이 Lease와 노드의 상태 보고를 보고 노드가 살아 있는지 판단한다. 노드가 많아도 생존 신호가 API 서버와 etcd에 주는 부담을 줄이려는 설계다.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute
  namespace: dev
spec:
  hard:
    pods: "2"
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.memory: 16Gi
```

네임스페이스는 오브젝트 이름의 범위를 나누는 구획이다. 이름은 같은 네임스페이스의 같은 종류 안에서만 겹치지 않으면 되고(같은 네임스페이스에 Service `web`과 Deployment `web`이 함께 있을 수 있다), 권한과 자원 할당량도 이 단위로 정한다. 노드, PersistentVolume, 네임스페이스 자신처럼 네임스페이스에 속하지 않는 오브젝트도 있다. kubectl은 kubeconfig의 컨텍스트에 정해 둔 네임스페이스를 기본으로 쓰고, 정해 두지 않으면 `default`를 쓴다.

**ResourceQuota**는 네임스페이스 안의 오브젝트 수와, 오브젝트에 적힌 요청량·한도의 합에 한도를 건다. 실제 사용량이 아니라 적힌 값의 합이고, `pods`는 끝나지 않은 파드의 수다. 한도는 오브젝트를 만들거나 바꾸는 요청을 API 서버가 받을 때 어드미션에서 검사하므로, 넘는 요청은 저장되지 않고 거절된다. 다른 파드가 없는 `dev`에 5.3절처럼 요청량과 메모리 한도를 적은 `replicas: 3` Deployment를 만들면 파드는 둘만 만들어지고, ReplicaSet 컨트롤러는 셋째를 만들려다 한도 초과로 거절당했다는 이벤트를 남긴다. 컨트롤러는 원하는 개수와의 차이가 남아 있는 동안 생성을 다시 시도하므로, 한도를 올리면 셋째가 만들어진다. 한도에 `requests.cpu` 같은 자원 항목이 들어 있으면, 기본값 처리를 거친 뒤에도 그 자원의 요청량이 정해지지 않은 파드는 거절된다. **LimitRange**는 네임스페이스의 컨테이너에 기본 요청량과 한도를 채우고, 허용 범위를 벗어난 값을 거절하는 오브젝트다.

---

## 10. 명령형과 선언형

### 10.1 명령형

무엇을 할지를 명령으로 지시한다. 오브젝트를 다루는 명령형 방식은 둘이다. 동작과 값을 명령의 인자로 주는 **명령형 명령**(`kubectl create deployment`, `kubectl scale`)과, 오브젝트 전체를 적은 파일로 만들거나 바꾸는 **명령형 오브젝트 설정**(`kubectl create -f`, `kubectl replace -f`)이다.

| 방식 | 무엇을 적나 | 왜 쓰나 | 한계 |
|:-----|:----------|:-----|:-----|
| 명령형 명령 | 명령의 인자 | 파일 없이 바로 바꾼다 | 무엇을 바꿨는지가 파일로 남지 않는다 |
| 명령형 오브젝트 설정 | 오브젝트 전체를 적은 파일 | 파일이 남는다 | `replace`는 오브젝트를 파일 내용으로 통째로 바꾸므로, 다른 주체가 덧붙였지만 파일에 없는 필드가 사라질 수 있다 |

### 10.2 선언형

원하는 상태를 파일에 적고 `kubectl apply`로 적용하면, kubectl이 서버의 오브젝트와의 차이를 계산해 그만큼만 바꾼다. 디렉터리를 통째로 적용할 수도 있어서 여러 오브젝트를 한 번에 맞출 수 있다. 파일이 곧 원하는 상태이므로 파일의 변경 이력으로 원하는 상태가 어떻게 바뀌어 왔는지 따라갈 수 있다. ConfigMap의 데이터 키처럼 항목별로 병합하는 필드에서는, 지난 적용과 이번 파일 어디에도 없는 항목을 다른 주체가 넣었더라도 건드리지 않는다. 원소가 단순 값인 목록처럼 통째로 바꾸는 필드도 있어, 병합 방식은 필드마다 다르다.

어느 방식으로 바꾸든 결과는 API 서버에 원하는 상태로 저장되고, 그 뒤 상태를 맞추는 것은 컨트롤러다. 두 방식의 차이는 사람이 오브젝트를 어떻게 바꾸느냐에 있다.

### 10.3 kubectl apply 동작 원리

`kubectl apply`의 기본 방식(클라이언트 측 적용)은 세 쪽을 견준다.

| 구성 요소 | 어디에 | 왜 |
|:---------|:------|:---|
| 이번 파일 | 이번에 적용하는 매니페스트 | 원하는 상태 |
| 서버 오브젝트 | API 서버에 저장된 오브젝트 | 다른 주체가 덧붙인 필드도 들어 있다 |
| 지난 적용 | 오브젝트의 `kubectl.kubernetes.io/last-applied-configuration` 어노테이션 | 이 오브젝트에 마지막으로 적용된 선언 |

```text
               a     b     c
지난 적용     "1"   "2"    -
이번 파일     "1"    -     -
서버 오브젝트 "1"   "2"   "3"
결과          "1"    -    "3"
```

ConfigMap의 `data`에 키 `a`, `b`를 적어 적용한 뒤, 다른 주체가 키 `c`를 덧붙였다고 하자. 이제 `a`만 적은 파일을 적용하면 `b`는 지워지고 `c`는 남는다. `b`는 지난 적용에는 있고 이번 파일에는 없으니 "이번 선언에서 뺐다"로 판단한 것이고, `c`는 지난 적용에도 없었으니 다른 주체의 필드로 보고 그대로 둔 것이다. 세 쪽을 견주는 이유가 이 **필드 삭제**를 알아채기 위해서다.

{{< callout type="warning" >}}
`create`나 `replace`는 기본으로 지난 적용 기록을 남기지 않는다(`--save-config`를 주면 남긴다). 기록이 없는 오브젝트에 처음 `apply`를 쓰면 무엇을 지웠는지 판단할 근거가 없으므로, 한 오브젝트를 명령형과 선언형으로 번갈아 다루면 필드 삭제가 의도대로 반영되지 않을 수 있다. **서버 측 적용**(`--server-side`)은 어노테이션 대신, API 서버가 오브젝트의 `metadata.managedFields`에 기록하는 "어느 필드를 어느 주체가 관리하는가"를 쓴다. API 서버는 다른 방식의 변경에서도 이 기록을 남긴다. 다른 주체가 관리하는 필드를 다른 값으로 바꾸려 하면 충돌로 알려 주므로, 여러 주체가 한 오브젝트의 필드를 나눠 관리할 수 있다.
{{< /callout >}}

---

## 11. 매니페스트의 기본 구조

```yaml
apiVersion: v1      # 그룹과 버전
kind: Pod           # 종류
metadata:           # 이름, 라벨 등
  name: web
  namespace: default
  labels:
    app: web
spec:               # 원하는 상태
  containers:
  - name: web
    image: example/web:1.0
```

| 종류 | apiVersion | 왜 이 그룹인가 |
|:-----|:-----------|:-------------|
| Pod, Service, ConfigMap, Secret, Namespace, Node, PersistentVolume, PersistentVolumeClaim | v1 | 이름이 없는 핵심(core) 그룹이다. 경로는 `/api/v1` |
| Deployment, ReplicaSet, DaemonSet, StatefulSet | apps/v1 | 애플리케이션 워크로드 그룹이다. 경로는 `/apis/apps/v1` |
| Job, CronJob | batch/v1 | 끝이 있는 작업의 그룹이다 |
| Ingress, NetworkPolicy | networking.k8s.io/v1 | 네트워크 그룹이다 |
| HorizontalPodAutoscaler | autoscaling/v2 | 자동 확장 그룹이다 |

파드나 Deployment처럼 `spec`에 원하는 상태를 적는 오브젝트에는, 이 네 칸에 시스템이 관찰한 상태를 채우는 `status`가 더해진다. `apiVersion`에 그룹이 붙는 것은 API를 그룹으로 나눠 그룹마다 따로 버전을 매기기 때문이다. 그룹마다 버전을 따로 올릴 수 있고, 같은 자원을 여러 버전으로 제공할 수도 있다. 버전 이름의 `alpha`, `beta`는 아직 바뀔 수 있는 단계이고, `v1`처럼 붙지 않은 것은 안정된 단계다. 모든 종류가 `spec`과 `status`를 갖지는 않는다. ConfigMap과 Secret은 그 대신 `data`에 값을 담는다.

| `metadata` 필드 | 뜻 | 왜 |
|:---------------|:---|:---|
| `name`, `namespace` | 오브젝트의 이름과 네임스페이스 | 같은 종류 안에서 오브젝트를 가리킨다 |
| `labels` | 셀렉터로 고를 수 있는 키-값 쌍 | Service와 컨트롤러가 대상을 고른다 |
| `annotations` | 고르는 데 쓰지 않는 부가 정보 | 도구가 남기는 기록(지난 적용 등)을 담는다 |
| `uid` | 시스템이 매기는 고유 ID | 같은 이름으로 다시 만든 오브젝트와 구분한다 |
| `resourceVersion` | 오브젝트가 바뀔 때마다 바뀌는 값 | 동시 수정을 알아채고 watch를 이어 받는다 |
| `ownerReferences` | 이 오브젝트의 소유자 | 소유자가 지워지면 가비지 컬렉터가 정리한다 |

---

## 12. API 탐색과 변경 미리 보기

kubectl은 클러스터에 어떤 자원이 있는지를 미리 알고 있지 않고 API 서버에 묻는다. 변경을 저장하지 않고 미리 보는 것도 API의 기능이다.

| 하고 싶은 일 | 명령 | API에서 일어나는 일 | 왜 |
|:-----------|:-----|:-----------------|:---|
| 어떤 자원이 있나 | `kubectl api-resources` | 디스커버리 경로(`/api`, `/apis`)에서 그룹, 버전, 자원 이름, 네임스페이스 소속 여부를 읽는다 | CRD(CustomResourceDefinition, 새 자원 종류를 정의하는 오브젝트)로 더한 자원도 같은 방식으로 드러난다 |
| 필드의 뜻 | `kubectl explain pods.spec` | API 서버가 제공하는 OpenAPI 스키마를 읽는다 | 그 클러스터가 실제로 제공하는 자원과 필드를 따른다 |
| 클라이언트에서 미리 보기 | `--dry-run=client` | 변경 요청을 보내지 않고 kubectl 안에서 결과 오브젝트를 만든다(필요한 조회 요청은 보낼 수 있다) | 서버의 검증과 어드미션을 거치지 않는다 |
| 서버에서 미리 보기 | `--dry-run=server` | `dryRun=All`로 요청한다. 인증, 인가, 어드미션, 검증을 거치되 저장하지 않는다 | 기본값과 정책이 적용된 결과를 본다 |
| 바뀔 내용 보기 | `kubectl diff` | 서버 측 미리 보기의 결과와 서버의 오브젝트를 비교한다 | 적용 전에 차이를 확인한다 |

클라이언트 측 미리 보기는 서버의 검증과 어드미션을 거치지 않는다. 서버 측 미리 보기는 요청 시점의 권한, 정책, 검증을 적용한 결과를 보여 주지만, 변경을 저장하지 않으므로 컨트롤러의 작업도 시작되지 않는다. 실제 요청 때 권한, 할당량, 오브젝트의 상태가 바뀌어 있으면 결과가 다를 수 있다.

---

## 핵심 정리

| 구성 요소 | 역할 | 왜 |
|:--------|:-----|:---|
| etcd | 클러스터 오브젝트의 저장소 | 과반수가 살아 있으면 확정된 상태를 잃지 않는다 |
| kube-apiserver | 상태로 들어오는 문. 기본 구성에서 etcd에 직접 접근하는 것은 API 서버뿐 | 인증, 인가, 어드미션, 검증을 한 곳에서 한다 |
| kube-scheduler | 어느 노드에 | 바인딩으로 `nodeName`을 채운다. 못 놓으면 `Pending` |
| kube-controller-manager | 몇 개 | 내장 컨트롤러들의 제어 루프를 돌려 원하는 상태와의 차이를 줄인다 |
| kubelet | 실제로 실행한다 | 자기 노드에 배정된 파드와 정적 파드를 맡는다 |
| kube-proxy | Service의 가상 IP로 온 트래픽을 파드로 보내도록 노드의 규칙을 관리한다 | 파드 목록이 바뀌면 전달 대상도 바뀐다 |
| 컨테이너 런타임 | CRI 요청을 받아 파드 샌드박스와 컨테이너를 만든다 | 노드에서 실행 환경을 실제로 만드는 층이다 |

| 워크로드 | 규칙 | 왜 |
|:--------|:-----|:---|
| ReplicaSet | 파드 N개 | 개수만 |
| Deployment | 현재 템플릿의 파드 N개 | 버전 교체와 되돌리기 |
| Job / CronJob | 목표 성공 수와 실패 조건 / 예정 시각마다 생성 시도 | 끝이 있는 일 |
| DaemonSet | 조건에 맞는 노드마다 하나 | 노드에 붙는 일 |
| StatefulSet | 고정된 이름과 순번, 파드마다 붙일 수 있는 저장소 | 정체성이 중요한 일 |

| 접근 방식 | 주소 | 왜 |
|:---------|:-----|:---|
| ClusterIP | 클러스터 안의 가상 IP와 DNS 이름 | 파드 IP는 달라질 수 있다 |
| NodePort | 각 노드의 같은 번호 포트 | 클러스터 밖에서 노드로 들어온다 |
| LoadBalancer | 외부 로드밸런서의 주소 | 로드밸런서를 맡는 구현이 있어야 한다 |
| ExternalName | 외부 DNS 이름의 별칭 | 클러스터 안의 이름으로 외부 서비스를 찾는다 |
| Ingress(별도 오브젝트) | 호스트와 경로 규칙 | 진입점 하나로 여러 Service에 나눠 보낸다 |

{{< callout type="info" >}}
**용어 정리**
- **컨트롤 플레인**: 클러스터의 상태를 저장하고 결정하는 구성 요소들
- **resourceVersion**: 오브젝트가 바뀔 때마다 바뀌는 값. 동시 수정 감지와 watch에 쓴다
- **어드미션**: 인증과 인가를 통과한 요청을 저장 전에 고치거나 거르는 단계
- **바인딩**: 스케줄러가 파드를 노드에 묶는 것. 파드의 `spec.nodeName`이 채워진다
- **정적 파드**: API 서버 없이 kubelet이 노드의 매니페스트 파일로 직접 실행하는 파드
- **파드 샌드박스**: 파드의 컨테이너들이 함께 쓸 실행 환경. 리눅스에서는 이를 붙들어 두는 작은 인프라 컨테이너(pause 컨테이너)를 두는 구현이 있다
- **EndpointSlice**: Service 뒤에 있는 백엔드의 주소, 포트, 준비 상태를 담는 오브젝트
- **CNI**: 파드 샌드박스에 네트워크를 붙이는 플러그인 규격
- **taint / toleration**: 노드에 거는 배치 제한 / 그 제한을 견딘다는 파드의 표시
- **노드 Lease**: kubelet이 노드의 생존을 알리려고 갱신하는 작은 오브젝트
- **ownerReferences**: 오브젝트의 소유자 기록. 가비지 컬렉션의 근거
- **지난 적용 / managedFields**: 클라이언트 측 적용이 남기는 마지막 선언 / API 서버가 기록하는 필드별 관리 주체(서버 측 적용이 충돌 판단에 쓴다)
{{< /callout >}}
