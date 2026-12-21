---
title: "07. 네트워킹"
date: 2026-04-23
weight: 7
---

파드는 언제든 지워지고 다른 노드에서 새 IP로 다시 뜬다. 그런데 파드끼리는 서로를 찾아 통해야 하고, 클러스터 밖의 클라이언트는 그 파드들에 닿아야 한다. 네트워킹은 바뀌는 주소 위에 바뀌지 않는 길을 놓는 계층이다. 원리는 셋이다.

첫째, **파드 네트워크를 쓰는 파드는 저마다 클러스터 전체에서 고유한 IP를 받고 따로 막지 않는 한 NAT 없이 서로 통하며, 그 약속을 지키는 방법은 CNI 플러그인에 맡긴다.** 쿠버네티스가 정하는 것은 규칙이고, 브리지와 오버레이와 라우팅은 플러그인의 구현이다.

둘째, **파드 IP는 바뀔 수 있으므로 그 앞에 바뀌지 않는 가상 IP와 이름을 둔다. 가상 IP에서 요청을 받아 중계하는 프로세스는 두지 않고, 노드마다 적힌 전달 규칙이 목적지를 엔드포인트로 바꾼다.** Service는 선언이고 EndpointSlice는 그 뒤에 있는 엔드포인트의 목록이며, 기본 구현인 kube-proxy가 둘을 노드 커널의 전달 규칙으로 옮겨 적는다. 이름은 클러스터 DNS가 가상 IP나 파드 IP로 풀어 준다.

셋째, **클러스터 밖에서 들어오는 트래픽은 IP와 포트로 나누는 L4 진입점(노드 포트, 로드밸런서)과 HTTP의 호스트와 경로까지 읽는 L7 라우팅(Ingress, Gateway API)으로 나뉘고, 규칙은 API 오브젝트지만 실제 일은 그것을 읽어 프록시나 로드밸런서를 설정하는 컨트롤러가 한다.** Ingress나 Gateway 오브젝트를 만들어도 그것을 맡는 컨트롤러가 없으면 아무 일도 일어나지 않는다. Gateway API는 Ingress의 자리를 이어받는 규격이고, HTTP와 gRPC뿐 아니라 TCP와 UDP의 전달, TLS를 풀지 않고 SNI를 읽어 나누는 라우팅도 다룬다.

---

## 1. 쿠버네티스 네트워크 모델

### 1.1 네트워킹 요구사항

쿠버네티스는 **평평한(flat) 네트워크 모델**을 전제로 한다. 어떤 CNI 플러그인을 쓰든 다음을 지켜야 한다. 첫째 원리의 "약속"이 이것이다.

| 요구사항 | 뜻 | 왜 |
|:--------|:---|:---|
| 파드마다 고유 IP | 노드의 네트워크를 함께 쓰지 않는 파드는 클러스터 전체에서 유일한 IP를 받는다(듀얼 스택이면 주소 계열마다 하나). 파드 안의 컨테이너는 네트워크 네임스페이스를 나눠 써서 서로 localhost로 통한다 | 파드를 하나의 호스트처럼 다루면 컨테이너마다 노드 포트를 나눠 주고 주소를 바꿔 줄 필요가 없다 |
| 파드와 파드 | 같은 노드든 다른 노드든 프록시나 주소 변환(NAT) 없이 IP로 통한다 | NAT가 끼면 내가 아는 내 주소와 상대가 보는 내 주소가 달라져, 자기 주소를 상대에게 알려 주는 프로그램이 깨진다 |
| 노드와 파드 | 노드의 에이전트(kubelet, 시스템 데몬)는 그 노드의 모든 파드와 통한다 | 프로브가 파드 IP로 간다 |

따로 나누지 않는 한 모든 파드는 모든 파드와 통한다. 통신을 막고 싶으면 NetworkPolicy처럼 그것을 따로 선언하고, 그 선언은 정책을 지원하는 CNI 플러그인이 집행한다(2.4). 노드의 네트워크 네임스페이스를 그대로 쓰는 `hostNetwork: true` 파드는 자기 IP를 받지 않고 노드의 IP를 함께 쓴다. 노드에서 도는 에이전트를 파드로 배포할 때 쓰는 방식이다.

쿠버네티스 네트워킹이 푸는 문제는 넷이다. 한 파드 안의 컨테이너끼리는 나눠 쓰는 네트워크 네임스페이스의 localhost로 끝난다. 파드와 파드는 1절과 2절, 파드와 Service는 3절, 4절, 10절, 클러스터 밖과 Service는 5절에서 9절이 다룬다.

```text
 파드 대역 10.244.0.0/16
┌──────────────────────────────┐
│ node-1 (10.244.1.0/24)       │
│  ├ Pod 10.244.1.2            │
│  └ Pod 10.244.1.3            │
│                              │
│ node-2 (10.244.2.0/24)       │
│  └ Pod 10.244.2.2            │
└──────────────────────────────┘
```

### 1.2 IP 대역 설계

클러스터에는 세 종류의 주소가 있다. 노드의 주소는 조직의 네트워크가 주고, 파드와 Service에는 각각 주소 대역을 정한다. 아래 표는 사설 주소를 쓴 예다.

| 대상 | 예 | 누가 나눠 주나 | 왜 따로인가 |
|:-----|:---|:-------------|:-----------|
| Service | 10.96.0.0/12 | kube-apiserver의 `--service-cluster-ip-range` | 가상 IP를 나눠 주는 공간이다. 이 주소로 온 패킷은 노드의 전달 규칙이 해석한다 |
| 파드 | 10.244.0.0/16 | kube-controller-manager의 `--cluster-cidr`에서 노드마다 조각을 자르거나, CNI 플러그인이 자기 방식으로 나눈다 | 실제 패킷이 흐르는 대역이다 |
| 노드 | 조직의 네트워크 | 쿠버네티스 밖(데이터센터, 클라우드의 가상 네트워크) | 클러스터가 기대는 바깥 세계다 |

```text
# kube-apiserver
--service-cluster-ip-range=10.96.0.0/12
# kube-controller-manager
--cluster-cidr=10.244.0.0/16
--allocate-node-cidrs=true
--node-cidr-mask-size=24
```

노드마다 /24 같은 조각을 잘라 주는 것은 컨트롤러 매니저의 노드 IPAM 컨트롤러이고, 그 값은 노드 오브젝트의 `spec.podCIDR`에 적힌다. CNI 플러그인은 그 조각 안에서 파드에 IP를 주고, "이 조각은 저 노드에 있다"는 경로를 노드 사이에 퍼뜨린다. 노드의 조각을 쓰지 않고 자기 방식으로 주소를 나누는 플러그인도 있다(2.5). 세 대역이 서로 겹치거나 조직 네트워크에서 다른 목적지에 쓰이는 대역과 겹치면, 서로 다른 목적지가 같은 주소를 갖게 되어 패킷이 의도하지 않은 경로로 가거나 Service 규칙에 잡힌다. 대역은 모든 노드와 파드에 퍼져 있어서 클러스터를 세운 뒤에는 바꾸기 어렵다.

Service 대역은 `ServiceCIDR` 오브젝트로도 관리된다. 할당된 가상 IP마다 `IPAddress` 오브젝트가 생겨 어느 Service가 그 주소를 쥐었는지 기록하고, 대역이 모자라면 ServiceCIDR을 더해 넓힐 수 있다. 자동 할당은 대역의 위쪽 구간에서 먼저 고르고, 그 구간이 다 차면 아래쪽도 쓴다. 아래쪽을 뒤로 미루는 것은 사람이 `clusterIP`로 직접 고른 주소와 자동 할당이 부딪힐 가능성을 줄이려는 것이다. IPv4와 IPv6를 함께 쓰는 듀얼 스택에서는 대역을 둘 두고, Service의 `ipFamilyPolicy`와 `ipFamilies`로 어느 주소를 받을지 고른다.

### 1.3 네트워킹에 쓰이는 포트

이 장과 직접 관계된 포트만 적는다. 쓰이는 포트는 구성 요소와 네트워크 구현에 따라 다르고, VXLAN과 BGP의 포트는 그 방식을 쓰는 플러그인에서만 쓰인다.

| 포트 | 듣는 쪽 | 누가 오나 | 왜 |
|:-----|:-------|:---------|:---|
| TCP 6443 | kube-apiserver | kubelet, kube-proxy, CoreDNS, 컨트롤러 | 각자 맡은 일에 필요한 오브젝트를 지켜보고 상태를 적는다. kube-proxy와 CoreDNS는 Service와 EndpointSlice를 지켜본다 |
| TCP 10250 | kubelet | API 서버(로그, exec, 포트 포워딩) | 파드 IP가 아니라 노드 IP로 온다 |
| TCP 10256 | kube-proxy의 헬스 체크 | 로드밸런서 | 그 노드의 kube-proxy가 규칙을 제때 쓰고 있는지 묻는다 |
| TCP, UDP 30000-32767 | NodePort(기본 범위) | 클러스터 밖의 클라이언트, 로드밸런서 | 5절 |
| UDP 4789 또는 8472 | VXLAN 오버레이 | 다른 노드 | IANA가 정한 포트는 4789이고, 리눅스 커널의 VXLAN 기본값은 8472다(2.4) |
| TCP 179 | BGP | 라우터, 다른 노드 | 파드 대역의 경로를 알리는 방식(2.4) |

---

## 2. CNI 아키텍처

### 2.1 CNI란

**CNI(Container Network Interface)**는 컨테이너 런타임과 네트워크 플러그인 사이의 규격이다. 플러그인은 노드에 놓인 실행 파일이고, 런타임은 파드의 네트워크 네임스페이스를 만든 뒤 환경 변수와 표준 입력의 JSON 설정으로 플러그인을 실행한다. 플러그인은 만든 인터페이스와 IP와 라우트를 표준 출력의 JSON으로 돌려준다.

```text
쿠버네티스가 기대는 플러그인 규격
 ├ CRI: kubelet과 컨테이너 런타임
 ├ CNI: 런타임과 네트워크 플러그인
 └ CSI: 쿠버네티스와 스토리지 드라이버
```

CRI와 CSI는 쿠버네티스의 구성 요소가 직접 부르는 규격이지만, CNI 플러그인을 부르는 것은 kubelet이 아니라 컨테이너 런타임이다.

| 동작 | 뜻 | 왜 |
|:-----|:---|:---|
| ADD | 컨테이너를 네트워크에 붙인다 | 파드가 생길 때 인터페이스, IP, 라우트를 만든다 |
| DEL | 뗀다 | 파드가 지워질 때 IP를 돌려준다. 같은 요청이 여러 번 와도 안전해야 한다 |
| CHECK | 붙인 상태가 기대와 같은지 확인한다 | 붙인 뒤 상태가 어긋났는지 런타임이 물을 수 있다 |
| GC | 런타임이 알려 준 연결 목록에 없는 자원을 치운다 | DEL이 빠져서 남은 IP와 인터페이스를 정리한다 |
| STATUS | 플러그인이 ADD를 받을 준비가 됐는지 알린다 | 런타임이 물을 수 있는 정보다. 그 결과를 노드의 네트워크 준비 상태에 어떻게 반영할지는 런타임이 정한다 |
| VERSION | 지원하는 규격 버전을 알린다 | 런타임과 플러그인이 서로 맞는 버전을 고른다 |

플러그인이 받는 환경 변수는 `CNI_COMMAND`(동작), `CNI_CONTAINERID`, `CNI_NETNS`(네트워크 네임스페이스 경로), `CNI_IFNAME`(런타임이 정한 인터페이스 이름, 예를 들어 `eth0`), `CNI_ARGS`(파드 이름 같은 추가 인자), `CNI_PATH`(플러그인 실행 파일을 찾을 경로)다. 규격이 실행 파일과 JSON이라는 낮은 수준에 머무는 이유가 있다. 어떤 언어로든 플러그인을 쓸 수 있고, 여러 플러그인을 사슬로 이어 한 가지 일씩 나눠 맡길 수 있다.

### 2.2 책임 분담

CNI는 인터페이스의 종류나 연결 방식, 데몬의 유무를 정하지 않는다. 아래는 veth 쌍과 브리지를 쓰고 노드마다 데몬을 두는 구성을 예로 든 것이다.

| 주체 | 책임 | 왜 |
|:-----|:-----|:---|
| kubelet | CRI로 런타임에 파드의 샌드박스를 만들게 한다 | 파드를 띄우는 주인이지만 네트워크를 직접 만지지 않는다 |
| 컨테이너 런타임 | 네트워크 네임스페이스를 만들고 CNI의 ADD와 DEL을 부르며, 결과를 보관한다. 네트워크가 준비됐는지 CRI의 상태 응답(`NetworkReady`)으로 kubelet에 알린다 | 네임스페이스를 만드는 쪽이 붙이는 일도 맡는다 |
| CNI 플러그인(실행 파일) | veth 쌍을 만들고, IPAM에서 IP를 받고, 라우트와 브리지를 설정해 결과를 돌려준다 | 한 노드 안의 연결이다 |
| CNI 플러그인의 데몬 | 노드 사이의 경로를 주고받고(오버레이, BGP), 네트워크 정책을 집행한다. DaemonSet 파드로 돌며 실행 파일과 설정을 노드에 써 넣기도 한다 | 노드 사이의 일은 노드 하나의 실행 파일로 끝나지 않는다 |

### 2.3 설정 파일 위치

```text
/opt/cni/bin/     플러그인 실행 파일
 ├ bridge
 ├ host-local
 ├ portmap
 └ loopback
/etc/cni/net.d/   네트워크 설정
 └ 10-podnet.conflist
```

```json
{
  "cniVersion": "1.0.0",
  "name": "podnet",
  "plugins": [
    {
      "type": "bridge",
      "bridge": "cni0",
      "isDefaultGateway": true,
      "hairpinMode": true,
      "ipam": {
        "type": "host-local",
        "ranges": [[{
          "subnet": "10.244.1.0/24"
        }]]
      }
    },
    {
      "type": "portmap",
      "capabilities": {
        "portMappings": true
      }
    }
  ]
}
```

`.conflist`의 `plugins`는 **사슬**이다. ADD는 배열 순서대로 실행되고 앞의 결과가 `prevResult`로 다음 플러그인에 전해지며, DEL은 거꾸로 실행된다. 위 설정에서 `bridge` 플러그인은 노드에 `cni0` 브리지를 만들고 파드마다 veth 쌍의 한쪽을 파드 안의 `eth0`로, 다른 쪽을 브리지에 꽂는다. 주소는 `bridge`가 `host-local` IPAM에 위임해 설정의 범위(여기서는 그 노드의 조각) 안에서 받는다. `isDefaultGateway`는 브리지에 게이트웨이 주소를 주고 파드 안에 그리로 가는 기본 라우트를 만들어, 파드가 자기 대역 밖의 패킷을 노드로 보내게 한다. `hairpinMode`는 브리지가 어느 포트로 들어온 패킷을 같은 포트로 되돌려 보낼 수 있게 한다(3.3의 헤어핀). `portmap`은 런타임이 넘겨준 포트 매핑(파드의 `hostPort`)을 노드의 포트 변환 규칙으로 만든다. 설정 파일을 찾고 고르는 규칙은 런타임이 정하고, 디렉터리의 파일을 이름순으로 보고 첫 파일을 쓰는 런타임이 있다.

브리지는 한 노드 안의 파드만 잇는다. 다른 노드의 조각으로 가는 길은 플러그인의 데몬이 노드의 라우팅 테이블에 넣는다. 자기 조각은 브리지로, 다른 노드의 조각은 오버레이 인터페이스나 그 노드로 향하는 라우트로 보내는 규칙이 그 결과다. 설정 파일이 없어 런타임이 네트워크를 초기화하지 못하면, 런타임은 CRI의 `NetworkReady`를 false로 알리고 kubelet은 노드의 `Ready` 조건을 False로 둔다. 네트워크가 없으면 파드를 띄워도 통할 수 없기 때문이다.

### 2.4 노드 사이를 잇는 방식

첫째 원리에서 쿠버네티스는 "다른 노드의 파드와도 NAT 없이 통하라"고만 정했다. 그 방법은 플러그인마다 다르다. 패킷을 어떻게 나르는지, 경로를 어떻게 알리는지, 파드 주소를 어디서 받는지에 따라 다음처럼 나눠 볼 수 있고, 셋은 함께 쓰일 수 있다. BGP로 경로를 알리면서 패킷은 캡슐화하는 구성도 있다.

| 방식 | 어떻게 | 대가 | 왜 고르나 |
|:-----|:------|:-----|:---------|
| 오버레이(VXLAN, Geneve, IPIP) | 파드의 패킷을 노드 사이의 패킷 안에 싸서 보낸다. VXLAN은 UDP로 싸며, IANA가 정한 포트는 4789이고 리눅스 커널의 기본값은 8472다 | 덧붙인 헤더만큼 한 번에 보낼 수 있는 크기(MTU)가 줄고, 싸고 푸는 비용이 든다 | 물리 네트워크가 파드 대역을 몰라도 된다 |
| 직접 라우팅(BGP, 클라우드의 라우트 테이블) | "이 조각은 이 노드에 있다"는 경로를 라우터나 다른 노드에 알린다 | 네트워크 장비와 경로를 맞춰야 한다 | 파드 대역을 직접 라우팅하면 캡슐화 헤더 없이 패킷이 간다 |
| 바깥 네트워크의 주소를 직접 받기 | 파드가 클라우드 가상 네트워크의 주소를 받는다 | 바깥 주소 공간을 파드 수만큼 쓴다 | 클러스터 밖의 장비도 파드 IP로 바로 보낼 수 있다 |

어느 방식을 쓰든 파드 대역이 다른 목적지에 이미 쓰이는 대역과 겹치면 패킷이 의도하지 않은 경로로 갈 수 있다(1.2). 오버레이로 싸서 보내도 안쪽 패킷의 목적지는 파드 대역의 주소이므로, 주소가 중복되는 문제는 오버레이로 풀리지 않는다.

노드 안에서 패킷을 처리하는 방식도 플러그인마다 다르다. eBPF를 쓰는 플러그인은 커널 안에 올린 프로그램이 맵에서 Service와 엔드포인트, 정책 정보를 찾아 패킷 전달, 주소 변환, 정책 검사를 처리한다. kube-proxy가 하던 Service 처리(3.3)까지 대신하는 구현도 있다.

**NetworkPolicy를 집행하는 것도 CNI 플러그인이다.** NetworkPolicy 오브젝트는 API 서버에 저장될 뿐이고, 그것을 노드의 패킷 필터 규칙으로 바꾸는 것은 정책을 지원하는 플러그인이나 따로 둔 정책 구현이다. 집행하는 쪽이 없으면 정책 오브젝트가 있어도 아무 트래픽도 막히지 않는다. 정책은 수신과 송신을 따로 다루고, 같은 방향에 붙은 정책들의 허용 규칙은 합쳐진다.

{{< callout type="info" >}}
**오버레이와 MTU.** VXLAN은 파드의 이더넷 프레임 전체(안쪽 이더넷 헤더 14바이트 포함)를 VXLAN(8바이트), UDP(8바이트), 바깥 IP(IPv4면 20바이트) 헤더로 감싸므로 50바이트가 더 든다. 이 구성에서 파드 인터페이스의 MTU를 바깥 경로의 MTU보다 50바이트 작게 잡으면 캡슐화한 패킷이 그 경로의 MTU 안에 들어간다. 다른 캡슐화 방식이나 바깥 IP가 IPv6인 경우에는 더 드는 바이트 수가 다르다. 캡슐화한 패킷이 실제 경로의 MTU를 넘으면 큰 패킷만 조각나거나 버려져서, 작은 요청은 되는데 큰 응답만 멈추는 증상이 나온다.
{{< /callout >}}

### 2.5 IPAM

IPAM(IP Address Management)은 주소를 할당하고 회수하는 기능이다. CNI에서는 이 일을 위임 플러그인으로 떼어 낼 수 있다.

| 방식 | 뜻 | 왜 |
|:-----|:---|:---|
| host-local | 설정으로 받은 범위(노드의 조각 `podCIDR`를 넣는 구성) 안에서 쓴 주소를 노드의 파일에 적어 관리한다 | 노드 사이에 조정할 일이 없다. 노드마다 조각을 배정하고 회수하는 일은 노드 IPAM 컨트롤러가 맡는다 |
| dhcp | 바깥의 DHCP 서버에 묻는다 | 파드가 물리 네트워크의 주소를 받아야 할 때 |
| static | 설정에 적은 고정 주소를 쓴다 | 특수한 목적의 인터페이스 |
| 플러그인의 자체 IPAM | 클러스터 대역을 작은 블록으로 나눠 노드가 필요한 만큼 가져간다 | 노드마다 고정된 크기의 조각보다 주소를 덜 낭비한다 |

IPAM을 따로 떼어 위임하는 이유는 "어디서 IP를 받나"와 "어떻게 붙이나"가 다른 문제이기 때문이다. `bridge` 플러그인은 주소를 고르는 일을 IPAM에 맡기고, 받은 주소와 경로를 인터페이스에 설정하며 veth를 브리지에 연결한다.

---

## 3. Service 기본

### 3.1 왜 필요한가

파드를 다시 만들면 같은 IP를 받는다는 보장이 없다. 롤아웃은 파드를 통째로 갈아 끼우는 일이다. 그 앞에 **바뀌지 않는 가상 IP와 이름**을 두고, 라벨 셀렉터로 뒤의 파드를 고르는 것이 Service다. 둘째 원리다.

```text
     Client
       │
       ▼
┌──────────────┐
│   Service    │  ClusterIP 10.96.0.100
│ 셀렉터 매칭  │
└──────┬───────┘
       │
  ┌────┼────┐
  ▼    ▼    ▼
 Pod  Pod  Pod  (app: web)
```

### 3.2 EndpointSlice

Service는 선언이고, 그 뒤에 어떤 파드가 있는지는 **EndpointSlice**가 적는다. 컨트롤러 매니저의 EndpointSlice 컨트롤러가 셀렉터에 맞는 파드의 IP와 상태를 슬라이스에 쓰고, kube-proxy는 Service와 EndpointSlice를 지켜보다 노드의 규칙을 고친다. 슬라이스는 `kubernetes.io/service-name` 라벨로 자기 Service를 가리킨다.

| 항목 | 뜻 | 왜 |
|:-----|:---|:---|
| 슬라이스당 엔드포인트 수 | 기본 상한 100개(컨트롤러 매니저의 `--max-endpoints-per-slice`, 최대 1000). 주소 계열이나 포트 구성이 다르면 상한보다 적어도 슬라이스가 나뉜다 | 파드 하나가 바뀌면 전체 목록을 다시 보내지 않고 바뀐 슬라이스만 노드들에 전한다 |
| `conditions.ready` | 파드가 준비됐고 종료 중이 아니다 | 새 연결은 ready인 엔드포인트로 간다. readiness 검사에 실패한 파드는 여기서 빠진다 |
| `conditions.serving` | 종료 중인지와 상관없이 파드가 준비 상태다 | 종료 중에도 응답할 수 있는 엔드포인트를 가려낸다 |
| `conditions.terminating` | 파드가 종료 중이다 | 종료 중인 파드는 ready가 false가 되어 새 연결 대상에서 빠지지만 목록에는 남는다. 선택 범위에 준비된 엔드포인트가 없으면 kube-proxy는 종료 중이어도 serving인 엔드포인트로 새 연결을 보낼 수 있다 |
| `nodeName`, `zone`, `hints` | 엔드포인트의 위치와 토폴로지 힌트 | 가까운 엔드포인트로 보내는 규칙의 재료(4.5) |
| `addressType` | 슬라이스가 담는 주소 종류. kube-proxy가 쓰는 것은 IPv4와 IPv6다 | 슬라이스 하나는 한 주소 계열만 담으므로 듀얼 스택은 계열마다 슬라이스가 생긴다 |

EndpointSlice 컨트롤러는 Service의 `targetPort`가 이름이면 파드마다 그 이름의 실제 포트 번호를 찾아 적는다. 한 슬라이스의 엔드포인트는 포트 구성을 함께 쓰므로, 같은 이름이 파드마다 다른 번호로 풀리면 슬라이스가 나뉜다.

`Endpoints` API는 폐기 예정(deprecated)이다. Endpoints는 Service 하나의 주소 목록 전체를 오브젝트 하나에 담으므로, 주소 하나가 바뀌어도 큰 오브젝트 전체가 모든 노드로 다시 전해지고 담을 수 있는 주소 수에도 한계가 있다. Endpoints는 듀얼 스택을 지원하지 않고, EndpointSlice에는 영역(`zone`)과 토폴로지 라우팅 힌트(`hints`)를 담을 수 있다.

### 3.3 kube-proxy와 동작 원리

기본 구현은 가상 IP에서 요청을 받아 중계하는 프로세스를 두지 않는다. 노드마다 도는 kube-proxy가 Service와 EndpointSlice를 커널의 전달 규칙으로 옮겨 적고, 커널이 그 규칙으로 패킷의 목적지를 바꾼다. 이 일을 다른 방식으로 대신하는 구현도 있다(2.4).

| 모드 | 어떻게 | 왜 |
|:-----|:------|:---|
| iptables | Service마다 체인을, 엔드포인트마다 DNAT 규칙을 넣는다 | 리눅스의 기본 모드다. 규칙을 차례로 훑으므로 Service가 아주 많으면 규칙의 갱신과 조회가 느려진다 |
| nftables | 같은 일을 nftables의 맵으로 한다 | 가상 IP와 포트에 맞는 Service를 맵에서 찾으므로 Service별 규칙을 차례로 훑지 않고, 바뀐 부분만 갱신한다 |
| ipvs | 커널의 L4 로드밸런서(IPVS)에 가상 서버를 등록한다 | rr, lc, sh 같은 분산 알고리즘을 고를 수 있다. 폐기 예정(deprecated)인 모드다 |
| kernelspace | Windows 커널의 네트워크 기능으로 처리한다 | Windows 노드용이다 |

iptables 모드에서 ClusterIP 10.96.0.100:80으로 가는 패킷이 지나는 규칙은 다음과 같다. 엔드포인트가 셋인 경우다.

```text
KUBE-SERVICES
  -d 10.96.0.100/32 -p tcp --dport 80
  -j KUBE-SVC-WEB
KUBE-SVC-WEB
  -m statistic --mode random
     --probability 0.3333 -j KUBE-SEP-A
  -m statistic --mode random
     --probability 0.5    -j KUBE-SEP-B
  -j KUBE-SEP-C
KUBE-SEP-A
  -s 10.244.1.8/32 -j KUBE-MARK-MASQ
  -p tcp -j DNAT
     --to-destination 10.244.1.8:8080
```

| 단계 | 하는 일 | 왜 이렇게 |
|:-----|:-------|:---------|
| KUBE-SERVICES | 목적지 가상 IP와 포트로 Service의 체인을 고른다 | 새 연결의 첫 패킷은 노드로 들어오면 PREROUTING에서, 노드가 직접 만들면 OUTPUT에서 이 체인으로 넘어온다. 같은 연결의 나머지 패킷은 conntrack이 기억한 변환을 쓴다 |
| KUBE-SVC | 엔드포인트 하나를 확률로 고른다 | 첫 규칙이 1/3, 둘째 규칙이 남은 것의 1/2, 마지막이 나머지를 받아 합치면 고르게 나뉜다 |
| KUBE-SEP | 목적지를 파드 IP와 포트로 바꾼다(DNAT) | 가상 IP는 여기서 사라진다. 응답은 커널의 연결 추적(conntrack)이 기억한 변환으로 되돌린다 |
| KUBE-MARK-MASQ | 파드가 자기가 속한 Service를 불러 자기에게 돌아올 때 출발지 변환이 필요하다는 표시를 남긴다. 실제 변환은 POSTROUTING에서 한다 | 헤어핀. 출발지와 목적지가 같은 파드가 되면 응답이 변환을 되돌리는 길을 거치지 않아, 가상 IP로 보낸 요청의 응답으로 인식되지 않는다. 브리지를 쓰는 구성에서는 들어온 포트로 패킷을 되돌려 보내는 브리지의 헤어핀 설정(2.3)도 함께 필요하다 |

iptables와 nftables 모드에서 kube-proxy는 가상 IP를 어느 인터페이스에도 올리지 않는다. 그래서 Service의 전달 규칙만으로는 그 주소로 오는 ping 같은 ICMP 요청에 응답하지 않는다. ipvs 모드는 IPVS가 그 주소의 패킷을 받을 수 있게 가상 IP를 노드의 더미 인터페이스에 올려 두지만, 그 주소에서 요청을 받아 중계하는 프로세스가 없는 것은 같다. 노드마다 같은 Service의 가상 IP를 처리하므로 어느 노드의 파드든 같은 주소를 쓴다. 실제로 고르는 엔드포인트는 트래픽 정책과 노드의 위치에 따라 노드마다 다를 수 있다(4.5). kube-proxy가 멈춰도 커널에 적힌 규칙은 남는다. 규칙이 가리키는 엔드포인트가 살아 있는 동안은 전달이 이어지지만, 그 뒤의 변화는 반영되지 않는다.

**분산은 요청이 아니라 연결 단위다.** 목적지를 고르는 일은 연결의 첫 패킷에서 한 번 일어나고, 같은 연결의 나머지 패킷은 conntrack이 기억한 파드로 간다. 연결 하나로 요청을 계속 보내는 프로토콜(HTTP/2, gRPC)은 그 연결이 끊길 때까지 한 파드에만 요청을 보낸다.

### 3.4 Service 유형 개요

| 유형 | 용도 | 접근 방향 | 왜 층인가 |
|:-----|:-----|:---------|:---------|
| ClusterIP | 클러스터 안의 통신 | 안에서 안으로 | 기본 유형. 가상 IP를 받는다 |
| NodePort | 노드의 포트로 밖에 내놓는다 | 밖에서 안으로 | ClusterIP에 노드 포트를 더한다 |
| LoadBalancer | 바깥 IP를 받는다 | 밖에서 안으로 | 기본 설정에서는 NodePort에 바깥의 로드밸런서를 더한다 |
| ExternalName | 바깥 이름으로 보낸다 | 안에서 밖으로 | 전달 규칙이 아니라 DNS의 CNAME이다 |

```text
         외부 클라이언트
                │
        ┌───────┴────────┐
        ▼                ▼
  ┌────────────┐   ┌────────────┐
  │ 노드 포트  │◀──│ 로드밸런서 │
  └─────┬──────┘   └────────────┘
        ▼
  ┌────────────┐
  │  Service   │ 노드의 전달 규칙
  └─────┬──────┘
        │
   ┌────┼────┐
   ▼    ▼    ▼
  Pod  Pod  Pod
```

NodePort와 LoadBalancer는 ClusterIP를 **포함**한다. LoadBalancer Service를 만들면 가상 IP가 생기고 기본 설정에서는 노드 포트도 배정되며, 그림처럼 바깥의 로드밸런서가 노드들의 그 포트로 트래픽을 넣는다. 로드밸런서가 파드 IP로 바로 보내는 구현도 있다(6.2). Ingress와 Gateway는 Service 유형이 아니라 그 앞의 라우팅 규칙이다. 그 규칙을 처리하는 프록시는 클러스터 안의 파드로 띄워 앞에 둔 Service로 트래픽을 받기도 하고, 컨트롤러가 설정하는 클러스터 밖의 L7 로드밸런서이기도 하다(8.2).

---

## 4. ClusterIP

### 4.1 기본 예제

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: ClusterIP   # 기본값
  selector:
    app: web
  ports:
  - name: http      # 여러 포트면 필수
    protocol: TCP
    port: 80        # Service 포트
    targetPort: http  # 파드 포트 이름
    appProtocol: http
```

```yaml
apiVersion: apps/v1
kind: Deployment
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
        ports:
        - name: http
          containerPort: 8080
```

`targetPort`에 숫자 대신 파드의 포트 **이름**을 적으면, 컨테이너의 포트 번호가 바뀌어도 Service는 그대로다. 파드마다 같은 이름에 다른 번호를 쓸 수도 있다(3.2). 포트가 둘 이상이면 각각 `name`이 있어야 하고, 그 이름은 DNS의 SRV 레코드에도 쓰인다(10.1). `appProtocol`은 kube-proxy에게는 뜻이 없고, L7을 다루는 구현이 프로토콜을 알아채는 힌트다. `clusterIP`를 비워 두면 Service 대역에서 자동으로 고르고, 대역 안의 주소를 직접 적을 수도 있다.

### 4.2 명령형 생성

```bash
kubectl expose deployment web \
  --port=80 --target-port=http
```

`kubectl expose`는 Deployment의 셀렉터를 읽어 같은 셀렉터의 Service를 만든다. Service와 Deployment가 이어지는 고리가 이름이 아니라 라벨이라는 것이 여기서 드러난다.

### 4.3 셀렉터가 없는 Service

셀렉터를 비우면 EndpointSlice 컨트롤러가 슬라이스를 만들지 않으므로 직접 쓴다. 클러스터 밖의 데이터베이스나 다른 클러스터의 IP를 Service 이름으로 부를 때 쓰는 방법이고, 7절의 ExternalName이 하지 못하는 "IP 주소로 보내기"를 이렇게 한다.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: ext-db
spec:
  ports:
  - port: 5432
---
apiVersion: discovery.k8s.io/v1
kind: EndpointSlice
metadata:
  name: ext-db-1
  labels:
    kubernetes.io/service-name: ext-db
    ? "endpointslice.kubernetes.io/\
      managed-by"
    : manual
addressType: IPv4
ports:
- name: ""
  protocol: TCP
  port: 5432
endpoints:
- addresses: ["192.0.2.10"]
  conditions:
    ready: true
```

{{< callout type="info" >}}
라벨 키 `endpointslice.kubernetes.io/managed-by`는 한 줄에 다 들어가지 않아 YAML의 명시적 키(`? `)와 큰따옴표 문자열의 줄 잇기(줄 끝의 `\`)로 두 줄에 나눠 썼다. 이어지는 줄의 앞 공백은 버려지므로 키는 한 문자열이고, 값은 `: ` 다음의 `manual`이다.
{{< /callout >}}

슬라이스의 포트 이름은 Service의 포트 이름과 맞아야 한다. Service의 포트에 이름이 없으므로 `""`다. `endpointslice.kubernetes.io/managed-by` 라벨은 슬라이스의 관리 주체를 나타내고, 직접 쓴 슬라이스에는 기본 EndpointSlice 컨트롤러와 구별되는 값을 적는다. 기본 컨트롤러는 자기가 관리한다고 적힌 슬라이스만 고친다.

### 4.4 Headless Service

`clusterIP: None`이면 가상 IP가 없고, DNS가 **파드 IP들을 그대로** 돌려준다.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: db
spec:
  clusterIP: None   # headless
  selector:
    app: db
  ports:
  - port: 5432
```

| Service | 이름을 물으면 | 왜 |
|:--------|:------------|:---|
| ClusterIP가 있는 Service | 가상 IP(듀얼 스택이면 주소 계열마다 하나) | 분산은 노드의 전달 규칙이 한다 |
| headless Service | 준비된 파드의 IP 여럿 | 가상 IP도 kube-proxy 규칙도 없으니 고르는 일을 클라이언트에 넘긴다 |

kube-proxy 규칙이 없으므로 분산은 클라이언트의 몫이다. StatefulSet이 `serviceName`으로 headless Service를 가리키면 파드마다 `db-0.db` 같은 이름이 생긴다(10.2).

{{< callout type="info" >}}
**Headless Service의 쓰임**
- **StatefulSet**: 파드마다 `db-0.db`, `db-1.db` 같은 고유한 이름을 준다. 복제본이 서로를 이름으로 찾는다
- **클라이언트 쪽 분산**: 연결을 오래 유지하는 프로토콜(gRPC)은 가상 IP를 쓰면 연결 하나가 한 파드에 붙는다(3.3). 클라이언트가 IP 목록을 받아 직접 나눈다
- **피어 발견**: 분산 캐시나 합의 알고리즘을 쓰는 클러스터가 구성원을 찾는다
{{< /callout >}}

### 4.5 세션 유지와 토폴로지

| 필드 | 값 | 왜 |
|:-----|:---|:---|
| `sessionAffinity: ClientIP` | 같은 클라이언트 IP의 연결을 같은 파드로 보낸다. 기억하는 시간은 `sessionAffinityConfig.clientIP.timeoutSeconds`로 정하고 기본 10800초(3시간)다 | 세션을 파드 메모리에 두는 앱. kube-proxy가 노드마다 자기가 본 출발지 IP와 고른 엔드포인트를 기억하므로, 클라이언트가 다른 노드로 들어오거나 앞단에서 출발지가 바뀌면 같은 파드로 간다는 보장이 없다 |
| `internalTrafficPolicy: Local` | 클러스터 안에서 온 트래픽을 같은 노드의 엔드포인트로만 보낸다 | 노드 사이의 홉을 없앤다. 그 노드에 엔드포인트가 없으면 트래픽은 버려진다 |
| `trafficDistribution: PreferSameZone` | 클라이언트와 같은 영역의 엔드포인트를 먼저 쓴다 | 영역 사이의 지연과 비용을 줄이고, 같은 영역에 없으면 다른 영역으로 간다 |
| `trafficDistribution: PreferSameNode` | 같은 노드, 같은 영역, 클러스터 전체 순으로 엔드포인트를 찾는다 | `internalTrafficPolicy: Local`과 달리 같은 노드에 없으면 더 넓은 범위로 간다 |
| `trafficDistribution: PreferClose` | `PreferSameZone`과 같은 동작 | 뜻이 덜 분명한 폐기 예정(deprecated) 별칭이다 |
| `publishNotReadyAddresses: true` | 준비 여부와 상관없이 엔드포인트를 준비된 것으로 게시하고 DNS에도 올린다 | 준비되기 전에 서로를 찾아야 하는 클러스터형 앱 |

두 트래픽 정책은 적용되는 길이 다르다. `internalTrafficPolicy`는 클러스터 안에서 가상 IP로 온 트래픽을, `externalTrafficPolicy`(5.3)는 노드 포트나 로드밸런서 주소처럼 밖에서 들어온 트래픽을 다룬다. 어느 쪽이든 `Local`이면 그 길에서는 `trafficDistribution`보다 `Local`이 앞선다.

`trafficDistribution`은 EndpointSlice 컨트롤러가 엔드포인트마다 힌트(`hints`)를 적고, kube-proxy가 그 힌트로 자기 노드나 영역에 맞는 엔드포인트를 먼저 고르는 방식으로 동작한다. headless Service에서는 `sessionAffinity`가 쓰이지 않는다. 규칙을 만들 kube-proxy가 끼지 않기 때문이다.

---

## 5. NodePort

### 5.1 개념

노드마다 같은 포트 번호(기본 범위 30000-32767)로 들어온 패킷을 Service로 보내는 전달 규칙을 만들어 밖에서 들어오게 한다. 기본 정책에서는 그 노드에 파드가 있든 없든 kube-proxy의 규칙이 파드가 있는 곳으로 보낸다(5.3).

```text
 외부
  │  http://<node-ip>:30080
  ▼
┌────────────────────────────┐
│ node-1:30080  node-2:30080 │
│       └──────┬──────┘      │
│              ▼             │
│         ┌─────────┐        │
│         │ Service │        │
│         └────┬────┘        │
│       ┌──────┼──────┐      │
│       ▼      ▼      ▼      │
│      Pod    Pod    Pod     │
└────────────────────────────┘
```

이 포트를 듣고(listen) 요청을 중계하는 프로세스는 없다. iptables 모드에서는 노드에 들어온 패킷의 목적지 포트가 30080이면 `KUBE-NODEPORTS` 체인이 그것을 Service의 체인으로 보내고, 3.3의 DNAT가 일어난다. 둘째 원리가 노드 포트에도 그대로 적용된다. 노드의 어느 주소로 들어온 패킷을 받을지는 kube-proxy의 `--nodeport-addresses` 설정이 정한다.

### 5.2 예제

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
  - protocol: TCP
    port: 80
    targetPort: http
    nodePort: 30080  # 없으면 자동 배정
```

`nodePort`를 적지 않으면 범위에서 자동으로 고른다. 자동 할당은 범위의 위쪽 구간에서 먼저 고르고 그 구간이 다 차면 아래쪽(기본 범위에서는 30000에서 30085)도 쓴다. 직접 고른 포트와 자동으로 고른 포트가 부딪히는 일을 줄이려는 것이다.

### 5.3 externalTrafficPolicy

밖에서 노드로 들어온 패킷은 다른 노드의 파드로 갈 수 있다. 그 응답이 들어온 노드를 거쳐 클라이언트로 돌아가야 하므로, 기본 정책에서 kube-proxy는 출발지를 그 노드의 주소로 바꾼다(SNAT). 대가는 파드가 노드에 도착한 패킷의 출발지 주소를 보지 못하는 것이다.

| 값 | 동작 | 출발지 주소 | 왜 |
|:---|:-----|:------------|:---|
| `Cluster`(기본) | 다른 노드의 엔드포인트도 고른다. 따로 정한 분산 선호(4.5)가 없으면 클러스터 전체의 준비된 엔드포인트가 대상이다 | 노드 주소로 바뀐다 | 홉이 하나 늘 수 있지만 어느 노드로 들어와도 응답한다 |
| `Local` | 들어온 노드의 엔드포인트로만 보낸다 | 노드에 도착한 출발지 주소가 그대로 남는다 | 다른 노드로 넘기지 않으니 출발지를 바꿀 필요가 없다. 엔드포인트가 없는 노드로 온 패킷은 버려진다. 앞단의 로드밸런서나 프록시가 이미 출발지를 바꿨다면 원래 클라이언트 IP는 남지 않는다 |

`Local`은 로드밸런서와 짝을 이룬다. LoadBalancer Service에 `Local`을 주면 `healthCheckNodePort`가 배정되고, kube-proxy가 그 포트로 "이 노드에 준비된 엔드포인트가 있는가"에 답한다. 노드 포트로 보내는 로드밸런서는 그 답을 보고 엔드포인트가 있는 노드에만 트래픽을 보낸다. 대신 노드마다 파드 수가 다르면 부하가 고르지 않다. 로드밸런서는 노드 단위로 나누고, 각 노드는 자기 파드 사이로만 나누기 때문이다.

### 5.4 제약사항

| 제약 | 설명 | 왜 |
|:-----|:-----|:---|
| 포트 범위 | 기본 30000-32767. kube-apiserver의 `--service-node-port-range`로 바꾼다 | 노드에서 도는 다른 서비스의 포트와 겹치지 않게 한다 |
| 포트 하나에 Service 하나 | 같은 노드 포트를 두 Service가 쓸 수 없다 | 노드 포트 번호는 클러스터 단위로 배정되어 모든 노드에서 같은 번호를 쓴다 |
| 노드 IP 의존 | 클라이언트가 노드의 주소를 알아야 한다 | 노드는 바뀌고 사라질 수 있다. 바뀌지 않는 바깥 주소는 6절의 로드밸런서가 준다 |
| 노드별 노출 범위 | 각 노드의 대상 주소에 전달 규칙이 생긴다 | 밖에서 실제로 닿는 범위는 대상 주소(`--nodeport-addresses`)와 노드 앞의 방화벽이 정한다 |

---

## 6. LoadBalancer

### 6.1 개념

바깥의 로드밸런서를 만들어 바깥 IP를 받는다. 셋째 원리의 L4 쪽 사례다. 쿠버네티스 자신은 로드밸런서를 만들지 못하고, 클라우드 연동 컨트롤러(cloud-controller-manager의 Service 컨트롤러)가 LoadBalancer 유형의 Service를 지켜보다 클라우드의 API를 불러 로드밸런서를 만들고, 받은 주소를 Service의 `status.loadBalancer.ingress`에 적는다. 안쪽에서는 가상 IP가 생기고 기본 설정에서는 노드 포트도 배정되며, 아래 그림의 구성에서 로드밸런서는 노드들의 그 포트로 트래픽을 넣는다.

```text
┌──────────────────────────┐
│ 바깥 로드밸런서          │
│ 바깥 IP 203.0.113.10     │
└────────────┬─────────────┘
             ▼
┌──────────────────────────┐
│ 노드마다 같은 노드 포트  │
│ (Service의 전달 규칙)    │
└────────────┬─────────────┘
             │
       ┌─────┼─────┐
       ▼     ▼     ▼
      Pod   Pod   Pod
```

### 6.2 예제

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
  - protocol: TCP
    port: 80
    targetPort: http
  externalTrafficPolicy: Local
  loadBalancerSourceRanges:
  - 203.0.113.0/24
```

| 필드 | 뜻 | 왜 |
|:-----|:---|:---|
| `status.loadBalancer.ingress` | 컨트롤러가 적어 주는 바깥 IP나 호스트 이름 | 비어 있으면 주소가 게시되지 않은 상태다. 맡은 컨트롤러가 없거나, 만드는 중이거나, 만들지 못한 경우다 |
| `loadBalancerClass` | 어느 구현이 맡을지 | 한 클러스터에 로드밸런서 구현이 둘 이상일 때 고른다 |
| `allocateLoadBalancerNodePorts: false` | 노드 포트의 자동 배정을 끈다 | 로드밸런서가 파드 IP로 바로 보내는 구현에서 쓰지 않는 포트를 아낀다 |
| `loadBalancerSourceRanges` | 허용할 출발지 대역 | 지원하는 구현이 로드밸런서나 방화벽의 규칙으로 옮긴다 |
| `externalTrafficPolicy: Local` | 노드에 도착한 출발지 주소를 보존한다(5.3) | 노드 포트로 보내는 로드밸런서는 `healthCheckNodePort`로 노드를 고른다 |

### 6.3 L4 vs L7

| 구분 | L4 (LoadBalancer) | L7 (Ingress, HTTPRoute, GRPCRoute) | 왜 |
|:-----|:-----------------|:---------------------|:---|
| 계층 | 전송(TCP, UDP) | 애플리케이션(HTTP, gRPC) | L4는 요청의 내용을 보지 않는다 |
| 나누는 기준 | IP, 포트 | 호스트, 경로, 헤더, gRPC의 서비스와 메서드 | L7은 요청을 읽고 고른다 |
| TLS | 그대로 통과시키거나 로드밸런서에서 끝낸다 | 프록시에서 끝낸다 | 요청을 읽으려면 TLS를 풀어야 한다. TLS를 풀지 않고 SNI만 읽어 나누는 라우팅(TLSRoute)도 있다 |
| 쓰임 | 데이터베이스, 그 밖의 TCP와 UDP | 웹과 gRPC의 라우팅, 여러 서비스를 도메인 하나로 | 장치가 무엇을 읽고 나누는지가 갈림길이다. HTTP도 L4로 그대로 넘길 수 있다 |
| 바깥 주소 | Service마다 로드밸런서를 두는 구성에서는 진입점이 Service 수만큼 는다 | 진입점 하나 뒤에 여러 서비스 | 8절이 필요한 이유다 |

### 6.4 클라우드 밖의 로드밸런서

클라우드 연동이나 별도의 로드밸런서 구현이 없으면 `status.loadBalancer.ingress`가 비어 있다. 클라우드 밖에서 그 자리는 주소 풀에서 IP를 골라 Service에 적고, 그 IP로 오는 패킷을 노드로 끌어오는 컨트롤러가 채운다. 끌어오는 방법은 다음과 같다.

| 방식 | 어떻게 | 왜 |
|:-----|:------|:---|
| L2 | 노드 하나가 그 IP의 ARP(IPv4)나 NDP(IPv6) 요청에 답해 그 IP의 패킷을 받는다 | 라우터 설정 없이 같은 L2 망에서 쓸 수 있다. 대신 한 IP의 트래픽은 노드 하나로 들어오고, 그 노드가 죽으면 다른 노드가 이어받는다 |
| BGP | 노드들이 라우터에 "이 IP는 나를 거쳐 간다"고 알린다 | 라우터가 여러 노드로 나눠 보낼 수 있다. 라우터와 BGP를 맞춰야 한다 |
| 노드 IP를 바깥 주소로 | 노드마다 프록시 파드를 띄우고 노드의 IP를 Service의 바깥 주소로 적는다 | 별도의 주소 풀 없이 노드의 주소를 쓴다 |

`externalIPs`는 사람이 바깥 IP를 직접 적는 폐기 예정(deprecated) 필드다. 그 IP로 노드에 들어온 패킷을 kube-proxy가 받아 Service로 보내지만, 주소를 배정하거나 라우터에 알리는 일은 하지 않는다. 아무 IP나 적어 그 주소로 가는 클러스터 안의 트래픽을 가로챌 수 있어서, admission 컨트롤러 `DenyServiceExternalIPs`가 이 필드를 새로 쓰거나 주소를 더하는 요청을 거절할 수 있다. 이미 적힌 주소는 그대로 두거나 지울 수 있다.

```yaml
spec:
  type: ClusterIP
  externalIPs:
  - 192.0.2.100
```

---

## 7. ExternalName

바깥 도메인을 가리키는 **DNS CNAME**을 만든다. 프록시가 아니라 이름 해석 수준의 연결이다.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-db
spec:
  type: ExternalName
  externalName: db.provider.example
```

파드 안에서 `external-db.default.svc.cluster.local`을 물으면 CNAME `db.provider.example`이 돌아오고, 클라이언트는 그 이름을 다시 풀어 접속한다. 가상 IP도 kube-proxy 규칙도 없다.

| 주의 | 왜 |
|:-----|:---|
| IP 주소를 가리킬 수 없다 | `externalName`에 IPv4 주소를 적으면 숫자로 된 DNS 이름으로 다룰 뿐이라 풀리지 않는다. IP로 보내려면 4.3의 셀렉터 없는 Service를 쓴다 |
| HTTP의 `Host` 헤더는 바뀌지 않는다 | 클라이언트는 `external-db`라는 이름으로 요청하므로, 상대 서버가 그 이름을 모르면 거절할 수 있다 |
| TLS 인증서의 이름이 다르다 | 인증서는 `db.provider.example`의 것인데 클라이언트가 검증하는 이름은 `external-db`다 |
| 이름을 풀어 접속만 하는 클라이언트는 문제가 없다 | 접속한 뒤에 호스트 이름을 쓰지 않고, TLS의 호스트 이름 검증도 하지 않는 클라이언트는 이름이 달라도 상관없다 |

쓰임은 바깥의 데이터베이스나 API를 클러스터 안의 이름으로 감추는 것이다. 바깥의 데이터베이스를 클러스터 안으로 옮길 때 클라이언트가 쓰는 Service 이름은 그대로 두고 Service의 유형과 백엔드 설정(셀렉터와 포트)만 바꿀 수 있고, 환경마다 다른 바깥 주소를 같은 이름 뒤에 둘 수 있다.

---

## 8. Ingress

### 8.1 왜 필요한가

NodePort로 내놓으면 서비스 수만큼 노드 포트가 늘고, LoadBalancer로 내놓으면서 Service마다 로드밸런서를 두면 서비스 수만큼 진입점과 바깥 주소가 는다. URL 라우팅과 TLS 종료도 서비스마다 흩어진다. **Ingress**는 진입점 하나에서 호스트와 경로로 요청을 나누는 L7 규칙이다. 셋째 원리의 L7 쪽 첫 사례다.

```text
         L7 프록시
             │
   ┌─────────┼─────────┐
   │         │         │
 /api      /web      /admin
   ▼         ▼         ▼
api-svc   web-svc  admin-svc
   │         │         │
 Pods      Pods      Pods
```

### 8.2 구성 요소

| 구성 | 역할 | 왜 |
|:-----|:-----|:---|
| Ingress 오브젝트 | 라우팅 규칙의 선언 | 규칙일 뿐 스스로는 아무것도 하지 않는다 |
| Ingress 컨트롤러 | 규칙을 읽어 L7 프록시나 클러스터 밖의 L7 로드밸런서를 설정한다 | 규칙을 실제 동작으로 바꾸는 쪽이다. 컨트롤러와 프록시를 한 파드에 담는 구현도 있다 |
| IngressClass | 어느 컨트롤러가 그 Ingress를 맡는지 | 한 클러스터에 컨트롤러가 여럿일 수 있다 |
| 프록시 앞의 Service | 클러스터 안에 띄운 프록시 파드 앞의 LoadBalancer나 NodePort Service | 프록시가 클러스터 안에 있으면 바깥의 트래픽은 5절과 6절의 길로 들어온다 |

Ingress 오브젝트만 만들면 아무 일도 일어나지 않는다. 컨트롤러가 자기 클래스의 Ingress를 지켜보다 프록시나 로드밸런서의 설정을 다시 쓰고, Ingress의 `status.loadBalancer.ingress`에 진입점의 주소를 게시한다. 프록시가 요청을 넘길 파드는 구현에 따라 Service의 가상 IP를 거쳐 고르기도 하고, EndpointSlice를 직접 읽어 파드 IP로 바로 보내기도 한다. Ingress의 백엔드 Service와 TLS Secret은 Ingress와 같은 네임스페이스에 있어야 한다.

{{< callout type="warning" >}}
**Ingress API는 동결됐다.** Ingress는 안정된(GA) API이고 제거 계획도 없지만, Ingress API 자체는 개발되지 않고 새 라우팅 기능은 Gateway API(9절)에 들어간다. API의 동결과 개별 컨트롤러의 개발은 별개다. 컨트롤러는 쿠버네티스가 아니라 각 프로젝트가 만들고 유지한다.
{{< /callout >}}

### 8.3 컨트롤러의 배포

Ingress 컨트롤러는 쿠버네티스에 들어 있지 않아서 따로 배포한다. 프록시를 클러스터 안에 두는 구현이라면 배포되는 것은 L7 프록시와 그것을 설정하는 컨트롤러를 담은 Deployment나 DaemonSet, 그 앞의 Service, 그리고 그 컨트롤러를 가리키는 IngressClass다. 프록시 앞에 NodePort Service를 두면 노드 IP와 포트로 들어오고, LoadBalancer Service를 두면 클라우드 연동이나 6.4의 구현이 진입점 주소를 게시한다.

```yaml
apiVersion: networking.k8s.io/v1
kind: IngressClass
metadata:
  name: example
spec:
  controller: example.com/ingress
```

IngressClass의 `spec.controller`는 그 클래스를 맡을 컨트롤러의 이름이고, Ingress는 `spec.ingressClassName`으로 클래스를 고른다. IngressClass에 `ingressclass.kubernetes.io/is-default-class: "true"` 어노테이션을 달면 클래스를 적지 않은 Ingress가 그 클래스를 쓴다.

### 8.4 호스트 기반 라우팅

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: multi-host
spec:
  ingressClassName: example
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api
            port:
              number: 80
  - host: web.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web
            port:
              number: 80
```

호스트 라우팅은 HTTP 요청의 호스트(`Host` 헤더, HTTP/2에서는 `:authority`)로 나눈다. HTTPS라면 TLS를 맺을 때 클라이언트가 보낸 이름(SNI)으로 인증서를 고르고, TLS를 푼 뒤의 HTTP 요청의 호스트와 경로로 백엔드를 고른다. 바깥 주소 하나로 도메인 여럿을 받는 것이 이것이다. 어느 규칙에도 맞지 않는 요청은 `spec.defaultBackend`가 있으면 그리로 가고, 없으면 컨트롤러가 정한 대로 처리한다. `*.example.com` 같은 와일드카드 호스트는 이름표 하나만 대신한다. `api.example.com`과는 맞지만 `example.com`이나 `a.b.example.com`과는 맞지 않는다.

### 8.5 경로 기반 라우팅

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: path-based
spec:
  ingressClassName: example
  rules:
  - host: app.example.com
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
            name: frontend
            port:
              number: 80
```

| pathType | 뜻 | 왜 |
|:---------|:---|:---|
| `Prefix` | `/`로 나뉜 조각 단위로 앞부분이 맞는다. `/api`는 `/api`, `/api/v1`과 맞고 `/apix`와는 맞지 않는다 | 서비스 하나가 경로 아래 전체를 맡는 라우팅 |
| `Exact` | 대소문자까지 문자 그대로 맞는다. 끝의 `/` 유무도 다르다 | 경로 하나만 따로 보낼 때 |
| `ImplementationSpecific` | 맞추는 방법을 컨트롤러가 정한다 | 정규식 같은 기능을 쓰지만 컨트롤러를 바꾸면 뜻이 달라진다 |

요청 하나에 여러 경로가 맞으면 **가장 긴 경로**가 이기고, 길이가 같으면 `Exact`가 `Prefix`보다 앞선다. 위 예에서 `/api/users`는 `/`와 `/api`에 모두 맞지만 더 긴 `/api`로 간다.

경로는 **그대로 전달**된다. `/api/users`가 `api` Service로 갈 때 백엔드도 `/api/users`를 받는다. 백엔드가 `/users`만 안다면 경로를 고쳐 써야 하는데, Ingress 규격에는 그 기능이 없어서 컨트롤러마다 다른 어노테이션을 쓴다. Gateway API는 이것을 표준 필터로 만들었다(9.3).

### 8.6 TLS 설정

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: tls-example
spec:
  ingressClassName: example
  tls:
  - hosts:
    - secure.example.com
    secretName: tls-secret
  rules:
  - host: secure.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: secure
            port:
              number: 80
```

```bash
kubectl create secret tls tls-secret \
  --cert=tls.crt --key=tls.key
```

TLS는 **Ingress 컨트롤러의 프록시에서 끝난다.** 프록시가 `kubernetes.io/tls` 유형의 Secret(`tls.crt`와 `tls.key` 키)에 든 인증서로 클라이언트와 TLS를 맺고, 백엔드로는 구현이 따로 설정하지 않는 한 평문 HTTP를 보낸다. `hosts`의 이름이 인증서에 적힌 이름(SAN)과 맞아야 클라이언트의 검증을 통과한다. 여러 호스트가 주소 하나를 나눠 쓸 수 있는 것은 클라이언트가 TLS를 맺을 때 이름(SNI)을 먼저 보내, 프록시가 그 이름에 맞는 인증서를 고를 수 있기 때문이다. 인증서를 자동으로 발급하고 갱신하는 컨트롤러가 Secret을 새 인증서로 바꾸면, Ingress 컨트롤러가 그 Secret을 다시 읽는다.

---

## 9. Gateway API

### 9.1 Ingress의 한계

| 문제 | 설명 | 왜 |
|:-----|:-----|:---|
| 공유와 위임 | 호스트와 경로는 Ingress에 적지만, 여러 팀이 함께 쓰는 리스너(포트, 프로토콜, 인증서)를 따로 떼어 둘 표준 오브젝트가 없다 | 리스너를 운영하는 쪽과 라우팅을 적는 쪽에 권한을 나눠 주기 어렵다 |
| 프로토콜 | HTTP와 HTTPS만 다룬다 | TCP, UDP, gRPC의 라우팅과 TLS를 풀지 않고 넘기는 라우팅은 규격 밖이다 |
| 어노테이션 의존 | 경로 재작성, 가중치, 타임아웃이 컨트롤러마다 다른 어노테이션이다 | 컨트롤러를 바꾸면 규칙을 다시 쓴다 |
| 어노테이션의 검증 | `spec`은 API 서버가 검증하지만 어노테이션의 값은 문자열일 뿐이다 | 공통 스키마가 없어 오타나 지원하지 않는 값이 배포한 뒤에 드러난다 |

### 9.2 3계층 구조

```text
 GatewayClass   인프라 제공자
      │  어느 구현, 어느 컨트롤러
      ▼
 Gateway        클러스터 운영자
      │  리스너: 포트, 프로토콜, TLS
      ▼
 Route          앱 개발자
  ├ HTTPRoute
  ├ GRPCRoute
  ├ TLSRoute
  ├ TCPRoute
  └ UDPRoute
```

셋째 원리의 역할 분리다. 인프라 제공자가 GatewayClass로 "이 구현을 쓴다"를 정하고, 운영자가 Gateway로 리스너와 인증서를 열고, 개발자는 자기 네임스페이스의 Route를 그 Gateway에 붙인다. 허가는 두 곳에서 따로 한다. Route가 다른 네임스페이스의 Gateway에 붙을 수 있는지는 Gateway 리스너의 `allowedRoutes`가 정한다(기본은 같은 네임스페이스). Route가 다른 네임스페이스의 Service를 백엔드로 가리키거나 Gateway가 다른 네임스페이스의 인증서 Secret을 가리키려면, 가리켜지는 쪽 네임스페이스에 `ReferenceGrant`가 있어야 한다. 남의 네임스페이스에 있는 것을 쓰려면 그쪽이 허락해야 한다는 규칙이다.

Route는 프로토콜마다 나뉜다. HTTPRoute와 GRPCRoute는 요청을 읽어 나누고, TLSRoute는 연결 시작 메시지(ClientHello)의 SNI로 백엔드를 고른다. TLS 리스너의 `Passthrough` 모드에서는 TLS를 종료하지 않고 연결을 넘긴다. TCPRoute와 UDPRoute는 리스너로 들어온 연결과 패킷을 넘긴다.

Gateway API의 리소스는 코어 API가 아니라 CRD라서 따로 설치한다. CRD는 안정된 리소스와 필드만 담은 표준 채널과, 바뀔 수 있는 것까지 담은 실험 채널로 나뉘어 배포된다. 채널이 API의 안정성을 나타낸다면, 기능의 지원 수준은 구현 사이에 기대할 수 있는 호환 범위를 나타낸다. 어떤 리소스를 지원하는 구현은 그 리소스의 Core 기능을 지원해야 하고, Extended 기능은 구현마다 지원 여부가 다르다.

### 9.3 리소스 예제

```yaml
apiVersion:
  gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: example-class
spec:
  controllerName:
    example.com/gateway-controller
---
apiVersion:
  gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: example-gateway
spec:
  gatewayClassName: example-class
  listeners:
  - name: http
    protocol: HTTP
    port: 80
  - name: https
    protocol: HTTPS
    port: 443
    tls:
      certificateRefs:
      - name: tls-secret
    allowedRoutes:
      namespaces:
        from: All
---
apiVersion:
  gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: example-route
spec:
  parentRefs:
  - name: example-gateway
  hostnames:
  - "www.example.com"
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /api
    filters:
    - type: URLRewrite
      urlRewrite:
        path:
          type: ReplacePrefixMatch
          replacePrefixMatch: /
    backendRefs:
    - name: api
      port: 80
```

| 요소 | 뜻 | 왜 |
|:-----|:---|:---|
| `listeners` | Gateway가 여는 포트, 프로토콜, TLS | Ingress에서는 컨트롤러의 설정에 숨어 있던 인프라의 몫을 오브젝트로 드러낸다 |
| `parentRefs` | Route가 붙을 Gateway | Route와 Gateway를 나눠 서로 다른 사람이 관리한다 |
| `matches` | 경로, 헤더, 메서드, 쿼리 파라미터로 고른다 | Ingress는 호스트와 경로만 본다 |
| `filters` | 헤더 수정, 리다이렉트, URL 재작성, 요청 미러링 | 컨트롤러마다 다른 어노테이션 대신 스키마로 검증되는 필드다. 예제의 `URLRewrite`는 Extended 기능이다 |
| `backendRefs` | 백엔드 여럿과 가중치 | 9.4 |

이 예에서 HTTP 리스너는 `allowedRoutes`를 적지 않아 같은 네임스페이스의 Route만 받고, HTTPS 리스너는 모든 네임스페이스의 Route를 받는다. HTTPRoute의 `parentRefs`는 리스너 이름(`sectionName`)을 적지 않았으므로 조건이 맞는 리스너 모두에 붙고, 네임스페이스를 적지 않았으므로 Route와 같은 네임스페이스의 Gateway를 가리킨다.

컨트롤러는 처리 결과를 오브젝트의 상태에 적는다. Gateway의 `Accepted`는 컨트롤러가 설정을 받아들였는지, `Programmed`는 데이터 경로(프록시나 로드밸런서)에 설정을 전달했는지를 나타낸다. Route는 `status.parents`에 붙으려는 Gateway마다 조건을 적는다. `Accepted`는 그 Gateway에 붙었는지(리스너의 `allowedRoutes`와 호스트 이름이 맞는지), `ResolvedRefs`는 가리킨 백엔드가 있고 그 참조가 허용되며 지원하는 종류인지를 나타내고, 조건의 `reason`이 받아들이지 못한 이유를 구분한다.

### 9.4 트래픽 분할 (Canary)

```yaml
apiVersion:
  gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: canary-route
spec:
  parentRefs:
  - name: example-gateway
  rules:
  - backendRefs:
    - name: app-v1
      port: 80
      weight: 80
    - name: app-v2
      port: 80
      weight: 20
```

복제본 수로 나누는 카나리는 비율이 파드 수에 묶인다. 파드에 같은 확률로 연결을 나누면 복제본 수의 비율이 연결 분배의 기대값이 되므로, 파드가 10개면 10% 단위로만 나눌 수 있다. `weight`는 같은 규칙에 있는 가중치의 합에 대한 상대값이라 80과 20은 요청을 4대 1로 나누라는 선언이고, 비율이 파드 수에 묶이지 않는다. 헤더 매칭과 합치면 "특정 헤더를 단 요청만 v2로"도 된다. 비율을 단계적으로 바꾸는 일은 이 `weight`를 고치는 일이 된다.

### 9.5 Ingress vs Gateway API

| 기능 | Ingress | Gateway API | 왜 |
|:-----|:--------|:------------|:---|
| 프로토콜 | HTTP, HTTPS | HTTP, gRPC, TLS, TCP, UDP | Route의 종류가 프로토콜마다 나뉘어 있다 |
| 트래픽 분할 | 컨트롤러별 어노테이션 | `weight` 필드 | 규격에 들어 있다 |
| 역할 분리 | IngressClass와 Ingress | GatewayClass, Gateway, Route | 리스너와 라우팅을 다른 오브젝트로 나눠 팀마다 다른 권한을 준다 |
| 확장 기능 | 구현별 어노테이션 | spec의 필드와 필터 | 공통 스키마로 검증된다 |
| 상태 | 동결 | 표준 채널과 실험 채널로 발전한다 | 새 라우팅 기능은 Gateway API에 들어간다 |
| 메시 | 없다 | HTTPRoute를 Service에 붙여 클러스터 안의 트래픽에도 쓴다 | 11절의 GAMMA |

---

## 10. DNS와 CoreDNS

Service의 이름을 IP로 바꿔 주는 것은 클러스터 안의 DNS 서버 CoreDNS다. 둘째 원리의 "이름" 쪽이다. 파드는 kubelet이 써 준 `/etc/resolv.conf`로 그 서버를 찾는다.

### 10.1 Service DNS FQDN

```text
<service>.<namespace>.svc.cluster.local

같은 네임스페이스: web
다른 네임스페이스: web.apps
전체 이름: web.apps.svc.cluster.local
```

`cluster.local`은 이 예의 클러스터 도메인이다. kubelet의 `clusterDomain`이 파드의 검색 목록에 넣는 도메인과 CoreDNS가 맡는 영역이 같아야 한다. 짧은 이름이 통하는 것은 10.5의 검색 목록 덕이다.

| 레코드 | 대상 | 값 | 왜 |
|:------|:-----|:---|:---|
| A, AAAA | ClusterIP가 있는 Service | 가상 IP | 이름이 Service의 가상 IP로 풀린다 |
| A, AAAA | headless Service | 준비된 파드의 IP 전부 | 4.4 |
| SRV | 이름 있는 포트(`_http._tcp.web.default.svc.cluster.local`) | 포트 번호와 호스트 이름 | 포트까지 이름으로 찾을 때 |
| CNAME | ExternalName Service | 바깥 이름 | 7절 |

### 10.2 Pod DNS

```text
<ip-dashed>.<ns>.pod.cluster.local

파드 IP 10.244.2.5의 이름:
10-244-2-5.default.pod.cluster.local
```

파드 IP를 이름에 넣은 레코드는 DNS 설정에 따라 제공된다. 10.4의 `pods insecure` 설정에서는 그런 파드가 있는지 확인하지 않고 이름에 적힌 IP를 그대로 돌려주므로, 이 이름은 파드를 찾는 데 쓸모가 적다. 파드에 뜻 있는 이름을 주는 것은 파드의 `hostname`과 `subdomain` 필드다. `subdomain`과 같은 이름의 headless Service가 같은 네임스페이스에 있고 그 파드가 Service의 준비된 엔드포인트로 게시되면 `<hostname>.<subdomain>.<ns>.svc.cluster.local`이 그 파드의 IP로 풀린다. `publishNotReadyAddresses: true`이면 준비되기 전에도 이름이 게시된다(4.5). StatefulSet은 파드의 이름을 `hostname`에, `serviceName`을 `subdomain`에 넣으므로 `db-0.db.default.svc.cluster.local` 같은 이름이 이 규칙으로 생긴다.

### 10.3 DNS 계층

```text
cluster.local
 ├ svc
 │  ├ default
 │  │  ├ web
 │  │  └ db
 │  └ apps
 │     └ api
 └ pod
    └ default
       └ 10-244-1-5
```

### 10.4 CoreDNS 구성

```text
kube-system 네임스페이스
 ├ Deployment coredns (파드 2개)
 ├ Service kube-dns (10.96.0.10)
 └ ConfigMap coredns (Corefile)
```

Corefile은 ConfigMap에 담긴 CoreDNS의 설정이다. 아래는 역방향 조회(`in-addr.arpa`, `ip6.arpa`) 영역의 설정을 뺀 예다.

```text
.:53 {
    errors
    health
    ready
    kubernetes cluster.local {
      pods insecure
      ttl 30
    }
    prometheus :9153
    forward . /etc/resolv.conf
    cache 30
    loop
    reload
    loadbalance
}
```

| 플러그인 | 하는 일 | 왜 |
|:--------|:-------|:---|
| `kubernetes` | Service와 파드의 레코드를 만든다. API 서버를 지켜보며 받은 오브젝트 목록을 메모리에 두고, 질의가 오면 그 목록으로 답을 만든다 | 질의마다 API 서버에 묻지 않는다. 오브젝트가 바뀌면 이 목록이 갱신된다 |
| `forward . /etc/resolv.conf` | 앞의 플러그인이 답하지 않은 질의를 CoreDNS 파드의 `/etc/resolv.conf`에 적힌 상위 서버로 넘긴다 | 파드가 인터넷의 이름을 풀 수 있는 이유다. kubeadm이 배포하는 CoreDNS는 `dnsPolicy: Default`라서 이 파일이 노드의 설정을 물려받는다 |
| `cache 30` | 만든 응답을 TTL 안에서 최대 30초 다시 쓴다 | 상위 DNS로 가는 같은 질의를 줄인다. `kubernetes`의 목록이 답의 재료라면 캐시는 이미 만든 답이다 |
| `loop`, `reload`, `loadbalance` | 시작할 때 시험 질의로 단순한 전달 순환을 찾고, Corefile 변경을 반영하고, 응답의 레코드 순서를 섞는다 | 여러 IP를 돌려줄 때 클라이언트가 첫 주소에만 몰리지 않게 한다 |
| `health`, `ready`, `prometheus` | 살아 있는지, 플러그인이 준비됐는지, 메트릭 | 프로브와 모니터링이 묻는 곳이다 |

Service의 이름은 `kube-dns`인데 파드는 CoreDNS다. 파드가 실제로 묻는 곳은 Service 이름이 아니라 kubelet 설정의 `clusterDNS`에 적힌 주소다. kubelet은 그 값을 파드의 `nameserver`로 넣고, kubeadm은 Service 대역의 열 번째 주소를 `kube-dns`의 가상 IP로 고정해 그 값을 `clusterDNS`에 쓴다. Service의 이름과 가상 IP가 그대로이므로 DNS 서버의 구현이 바뀌어도 파드의 설정은 바뀌지 않는다.

### 10.5 파드의 resolv.conf

```text
# kubelet이 넣는 /etc/resolv.conf
# search는 실제로 한 줄이다
nameserver 10.96.0.10
search default.svc.cluster.local
       svc.cluster.local cluster.local
options ndots:5
```

`nameserver`는 kubelet 설정의 `clusterDNS` 값이다. 짧은 이름이 풀리는 것은 `search`의 검색 목록 덕이고, `ndots`는 검색 목록과 원래 이름 가운데 무엇을 먼저 물을지 정한다. kubelet은 클러스터 DNS를 쓰는 파드에 `ndots:5`를 넣으므로, 끝에 점이 없고 점이 다섯 개보다 적은 이름은 검색 목록을 먼저 붙여 묻는다. `web`은 `web.default.svc.cluster.local`로 한 번에 풀리지만, `api.example.com`(점 둘)도 `api.example.com.default.svc.cluster.local`부터 검색 목록을 차례로 물어 모두 실패한 뒤에야 원래 이름을 묻는다. IPv4와 IPv6 주소를 함께 물으면 헛된 질의는 더 늘어난다. 이름 끝에 점을 찍어 `api.example.com.`처럼 완전한 이름으로 쓰면 검색 목록을 건너뛰고, 파드의 `dnsConfig`로 `ndots` 값을 줄일 수도 있다.

노드마다 DNS 캐시를 두는 NodeLocal DNSCache는 파드의 질의를 같은 노드의 캐시가 먼저 받게 한다. 캐시는 노드마다 지정한 로컬 주소에서 질의를 받고, 이 주소에는 링크 로컬 주소를 쓸 수 있다. iptables 모드에서는 `kube-dns`의 가상 IP로 온 질의도 같은 노드에서 직접 받는다. IPVS 모드에서는 kubelet의 `clusterDNS`에 캐시의 로컬 주소를 지정해 파드가 그 주소로 묻게 한다. 이 구간의 질의는 Service의 DNAT를 거치지 않고, 캐시가 따로 둔 규칙(`NOTRACK`)으로 연결 추적도 건너뛴다. 그래서 UDP 질의가 conntrack 표를 채우거나 경합해 버려지는 일이 줄고, 캐시가 답하는 만큼 CoreDNS로 가는 질의도 준다.

| `dnsPolicy` | 뜻 | 왜 |
|:-----------|:---|:---|
| `ClusterFirst`(기본) | 클러스터 도메인의 이름은 CoreDNS가, 나머지는 상위 DNS가 푼다 | 클러스터 안의 파드에 맞는 기본값이다 |
| `ClusterFirstWithHostNet` | hostNetwork 파드도 클러스터 DNS를 쓴다 | hostNetwork 파드에 `ClusterFirst`를 주면 `Default`처럼 동작하기 때문이다 |
| `Default` | 노드의 resolv.conf를 그대로 물려받는다 | 클러스터의 이름이 필요 없는 노드 에이전트. 이름과 달리 기본값이 아니다 |
| `None` | `dnsConfig`에 적은 것만 쓴다 | 이름 서버와 검색 목록을 모두 직접 정한다 |

### 10.6 이름이 풀리는 길

```text
 파드
  │ resolv.conf의 nameserver
  ▼
 kube-dns Service (가상 IP)
  │ kube-proxy 규칙(DNAT)
  ▼
 CoreDNS 파드
  ├ 클러스터 이름: 메모리의 목록
  └ 그 밖의 이름: 상위 DNS로
```

위 그림은 NodeLocal DNSCache가 없는 경우다. 그때는 DNS 질의도 Service를 거치는 패킷이라 3.3의 규칙을 그대로 탄다. 파드의 질의는 `kube-dns`의 가상 IP로 가고, 노드의 전달 규칙이 그것을 CoreDNS 파드 하나로 바꾼다. CoreDNS의 EndpointSlice가 비어 있으면 가상 IP는 있어도 받을 파드가 없고, CoreDNS가 상위 DNS에 닿지 못하면 클러스터 이름은 풀리는데 바깥 이름만 풀리지 않는다.

---

## 11. Service Mesh 개요

Service Mesh는 서비스 사이의 트래픽을 애플리케이션 코드 밖에서 가로채 **암호화, 정책, 관측**을 붙이는 계층이다. 셋째 원리처럼 규칙은 설정으로 선언하고, 일은 트래픽 길목의 프록시가 한다. 가로채는 방법이 둘이다.

| 방식 | 어떻게 | 왜 |
|:-----|:------|:---|
| 사이드카 | 파드마다 프록시 컨테이너를 넣고, 패킷 필터 규칙으로 파드의 트래픽을 그 프록시로 돌린다 | 파드 단위로 세밀하게 다룬다. 대신 파드마다 프록시의 메모리와 지연이 더해진다 |
| 노드 단위 프록시 | 노드마다 둔 프록시나 eBPF 프로그램이 L4의 암호화와 정책을 맡고, L7 처리가 필요한 곳에만 따로 L7 프록시를 둔다 | 앱 파드를 건드리지 않고, 파드마다 프록시를 두는 고정 비용을 줄일 수 있다 |

사이드카 프록시는 앱 컨테이너보다 먼저 떠서 늦게 내려가야 한다. 그래서 `restartPolicy: Always`를 둔 init 컨테이너, 곧 네이티브 사이드카로 넣을 수 있다. 네이티브 사이드카는 앱 컨테이너보다 먼저 시작하고, 앱 컨테이너가 끝난 뒤에 종료된다. 다음 컨테이너로 넘어가는 기준은 사이드카가 시작됐는지이므로, 프록시가 실제로 받을 준비가 될 때까지 기다리게 하려면 사이드카에 `startupProbe`를 둔다.

| 기능 | 제공 내용 | 왜 메시가 하나 |
|:-----|:---------|:-------------|
| 상호 TLS(mTLS) | 서비스 사이의 자동 암호화와 서로의 신원 확인 | 앱마다 인증서를 다루지 않아도 된다 |
| 트래픽 정책 | 카나리, 재시도, 타임아웃, 서킷 브레이커 | 코드가 아니라 설정으로 바꾼다 |
| 관측성 | 분산 추적, 요청 메트릭, 접근 로그 | 프록시를 지나는 호출의 메트릭과 로그가 남는다. 분산 추적은 앱이 추적 헤더를 넘겨야 호출이 이어진다 |
| 인가 | 어느 서비스가 어느 서비스를 어떤 경로로 부를 수 있나 | NetworkPolicy(L3, L4)보다 세밀한 L7 단위의 인가 |

Gateway API의 GAMMA는 메시를 지원하는 구현에서 HTTPRoute의 `parentRefs`에 Gateway 대신 Service(`group: ""`, `kind: Service`와 Service 이름)를 적어 클러스터 안 트래픽의 라우팅을 적는 방식이다. 그 규칙을 적용하는 것은 메시의 데이터 경로이고 kube-proxy가 아니다. 바깥에서 들어오는 트래픽(Gateway)과 클러스터 안의 트래픽(메시)을 한 규격으로 다룬다. 메시는 프록시를 지나는 처리 비용과 관리할 구성 요소를 늘린다.

---

## 12. 계층마다 상태가 남는 곳

네트워크의 길은 계층마다 다른 구성 요소가 맡고, 각자의 결과가 서로 다른 곳에 남는다. 파드 IP로 직접 되는지, Service로 되는지, 이름으로 되는지, 밖에서 되는지를 차례로 나누면 어느 계층에서 끊겼는지가 드러난다. 같은 출발지에서 대상 파드의 IP와 포트로 직접 통하면 그 경로의 기본 연결은 확인된 것이고, 범위를 Service 주소, 이름, 바깥 진입점으로 넓혀 가면 그때마다 더 관여하는 계층이 드러난다.

### 12.1 파드 네트워크

파드의 네트워크 네임스페이스에는 CNI가 구성한 네트워크 인터페이스와 그 IP, 라우팅 테이블이 있고, 컨테이너의 `/etc/resolv.conf`에는 kubelet이 정한 DNS 설정이 담긴다. 셸이나 네트워크 도구가 없는 이미지라면 임시 컨테이너(ephemeral container)를 파드에 더해 같은 네트워크 네임스페이스에서 다른 이미지의 도구를 쓴다.

```bash
kubectl debug -it web-abc12 \
  --image=example/nettools:1.0
```

임시 컨테이너는 파드의 네트워크 네임스페이스를 나눠 쓰므로 그 안에서 보이는 인터페이스, 라우트, 열린 포트가 앱 컨테이너가 보는 것과 같다. 파일시스템은 임시 컨테이너 이미지의 것이다. 파드가 다른 노드의 파드와만 통하지 않으면 노드 사이의 길(2.4)과 MTU가, 같은 노드 안에서도 통하지 않으면 노드 안의 연결(2.3)이 관여한다. 어느 경우든 NetworkPolicy가 막고 있을 수도 있다.

### 12.2 Service와 EndpointSlice

| 증상 | 관련 상태 | 왜 |
|:-----|:---------|:---|
| EndpointSlice가 비어 있다 | Service의 `selector`와 파드의 라벨 | 라벨이 맞는 파드가 없으면 Service 뒤에 아무도 없다 |
| 엔드포인트가 `ready: false` | 파드의 준비 상태와 종료 여부 | readiness 검사에 실패한 파드는 기본 설정에서 새 연결 대상에서 빠진다. 종료 중인 파드는 3.2의 대체 선택을 따른다 |
| 연결이 거절된다 | `targetPort`와 컨테이너가 실제로 듣는 포트, 준비된 엔드포인트의 유무 | 포트가 어긋났거나, 고를 엔드포인트가 없어 전달 규칙이 거절하는 경우다. 이름으로 적었으면 파드의 포트 이름과 맞는지도 관련된다 |
| 파드가 자기 Service로만 접속하지 못한다 | 브리지를 쓰는 구성이라면 브리지의 `hairpinMode`와 kube-proxy의 출발지 변환 | 3.3의 헤어핀. 2.3의 브리지와 3.3의 iptables 구성을 함께 쓰면 같은 브리지 포트로 되돌려 보내는 기능과 출발지 변환이 모두 있어야 자기에게 돌아온 연결이 이어진다 |
| 특정 노드에서만 안 된다 | 그 노드의 kube-proxy와 CNI 플러그인 | 규칙은 노드마다 따로 있다 |
| 밖에서 특정 노드로만 안 된다 | `externalTrafficPolicy: Local` | 엔드포인트가 없는 노드는 패킷을 버린다(5.3) |
| 파드 사이가 막힌다 | NetworkPolicy | 어떤 방향에 정책이 붙어 격리된 파드는 그 방향에서 허용된 트래픽만 받거나 보낸다 |

### 12.3 DNS

| 단계 | 상태가 남는 곳 | 왜 |
|:-----|:-------------|:---|
| 파드가 어느 서버에 묻나 | 파드의 `/etc/resolv.conf`(`nameserver`, `search`, `ndots`) | `dnsPolicy`와 kubelet의 `clusterDNS`가 정한다 |
| 서버의 가상 IP 뒤에 파드가 있나 | `kube-dns` Service의 EndpointSlice | 가상 IP는 있어도 받을 CoreDNS 파드가 없을 수 있다 |
| CoreDNS가 답하나 | CoreDNS 파드의 준비 상태와 `errors` 플러그인이 남긴 로그 | 준비 상태는 플러그인이 준비됐는지를 나타낼 뿐 상위 DNS가 답하는지와는 별개다. API 서버와 연결이 끊기면 오브젝트 목록의 갱신이 멈출 수 있고, 상위 DNS에 닿지 못하면 캐시에 없는 바깥 이름의 조회가 실패할 수 있다 |
| 느린가 | `ndots`와 검색 목록 | 점의 수가 `ndots`보다 적고 끝에 점이 없는 바깥 이름은 검색 목록 때문에 헛된 질의가 먼저 간다(10.5) |

### 12.4 CNI와 kube-proxy

| 구성 요소 | 상태가 남는 곳 | 왜 |
|:---------|:-------------|:---|
| CNI 설정 | 노드의 `/etc/cni/net.d`와 `/opt/cni/bin` | 설정이 없어 런타임이 네트워크를 초기화하지 못하면 노드가 Ready가 되지 않는다(2.3) |
| CNI 플러그인의 데몬 | 그 DaemonSet 파드의 상태와 로그 | 데몬을 두는 플러그인에서는 노드 사이의 경로와 정책을 이 데몬이 쓴다 |
| kube-proxy | 노드 커널의 규칙(iptables의 nat 표, nftables의 `kube-proxy` 표, IPVS의 가상 서버)과 kube-proxy 파드의 로그 | kube-proxy가 구현하는 가상 IP의 전달 경로는 노드마다 이 규칙으로 존재한다 |

### 12.5 Ingress와 Gateway

클러스터 안에서 Service로는 되는데 밖에서 안 되면, 그 사이의 로드밸런서와 Ingress, Gateway 계층이 관여한다. Ingress의 `status.loadBalancer.ingress`는 컨트롤러가 게시한 진입점의 주소이고, 비어 있으면 주소가 게시되지 않은 것이다. 그것만으로 규칙이 처리됐는지는 알 수 없다. Gateway의 `Programmed` 조건이 False면 데이터 경로에 설정이 전달되지 않은 것이다. HTTPRoute의 `Accepted`가 False면 Gateway에 붙지 못한 것(리스너의 `allowedRoutes`나 호스트 이름이 맞지 않는 경우 등)이다. `ResolvedRefs`가 False면 참조 대상의 존재, 지원하는 종류, 다른 네임스페이스 참조의 허용 가운데 무엇인가가 맞지 않은 것이고, 조건의 `reason`이 구체적인 이유를 나타낸다. 프록시에 실제로 적용된 설정을 확인하는 방법은 구현마다 다르다.

---

## 핵심 정리

| 계층 | 구성 요소 | 역할 | 왜 |
|:-----|:---------|:-----|:---|
| L2, L3 | CNI 플러그인 | 파드 IP 할당, 노드 사이의 통신, 정책 집행 | 규칙은 쿠버네티스가, 구현은 플러그인이 맡는다 |
| L4 | Service, EndpointSlice, kube-proxy | 가상 IP를 엔드포인트로 | 가상 IP는 노드마다 적힌 전달 규칙이 해석한다 |
| L7 (Gateway API는 L4도) | Ingress, Gateway API | HTTP 라우팅과 TLS 종료. Gateway API는 gRPC 라우팅, TCP와 UDP 전달, SNI로 나누는 TLS 라우팅도 | 규칙은 오브젝트, 일은 컨트롤러가 설정한 프록시나 로드밸런서가 한다 |
| L4, L7 | Service Mesh | mTLS, 트래픽 제어, 관측 | 코드 밖의 프록시가 맡는다 |
| 이름 | CoreDNS | 이름을 IP로 | 짧은 이름은 검색 목록으로 풀리고, `ndots`가 검색 목록을 먼저 쓸지 정한다 |

| 통신 방식 | 관련 구성 | 왜 |
|:---------|:---------|:---|
| 클러스터 안의 통신 | ClusterIP Service | 가상 IP와 이름을 준다 |
| 파드마다의 이름, 클라이언트 쪽 분산 | headless Service(`clusterIP: None`) | 이름이 파드 IP로 풀린다 |
| 노드 주소로 들어오는 바깥 접근 | NodePort Service | 노드 IP와 포트로 들어온다 |
| 바깥 IP를 받는 L4 접근 | LoadBalancer Service, `externalTrafficPolicy: Local` | 바깥 IP를 받는다. `Local`이면 노드에 도착한 출발지 주소가 남는다 |
| HTTP와 gRPC 라우팅 | Gateway API, Ingress(HTTP) | 호스트와 경로로 나누고 TLS를 한곳에서 끝낸다. gRPC의 서비스와 메서드에 따른 라우팅(GRPCRoute)과 새 라우팅 기능은 Gateway API가 다룬다 |
| 바깥 서비스 참조 | ExternalName(이름), 셀렉터 없는 Service(IP) | CNAME과 직접 쓴 EndpointSlice의 차이다 |

{{< callout type="info" >}}
**용어 정리**
- **CNI**: 런타임이 파드에 네트워크를 붙일 때 실행하는 플러그인의 규격. ADD, DEL, CHECK, GC, STATUS, VERSION
- **podCIDR**: 노드마다 잘라 준 파드 대역의 조각. 컨트롤러 매니저가 배정한다
- **오버레이, BGP**: 노드 사이를 패킷 캡슐화로 잇는 방식, 라우터에 파드 대역의 경로를 알리는 방식
- **Service, ClusterIP**: 엔드포인트 앞의 고정 가상 IP. 요청을 받아 중계하는 프로세스 없이 노드의 전달 규칙이 해석한다
- **EndpointSlice**: Service 뒤의 엔드포인트 목록. 슬라이스당 기본 상한 100개, ready, serving, terminating 조건
- **kube-proxy**: Service를 노드의 iptables, nftables, IPVS 규칙으로 옮겨 적는 기본 구현의 노드 에이전트
- **DNAT, conntrack**: 목적지를 파드 IP로 바꾸는 변환, 그 변환을 기억해 응답을 되돌리는 커널의 연결 추적
- **NodePort, LoadBalancer, ExternalName**: 노드 포트, 바깥 IP, DNS CNAME
- **externalTrafficPolicy**: `Cluster`는 출발지를 바꿔 다른 노드의 엔드포인트로도, `Local`은 들어온 노드의 엔드포인트로만 보내 노드에 도착한 출발지 주소를 보존한다
- **Ingress, IngressClass**: HTTP 라우팅 규칙, 그 규칙을 맡을 컨트롤러 구현을 지정하는 클래스. Ingress API는 기능 추가가 동결됐다
- **Gateway API**: GatewayClass, Gateway, Route의 3계층 규격. 표준 채널과 실험 채널
- **CoreDNS, kube-dns**: 클러스터 DNS 서버, 그 Service의 이름
- **ndots**: 이 수보다 점이 적은 이름은 검색 목록을 먼저 붙여 묻는다. kubelet이 클러스터 DNS를 쓰는 파드에 넣는 값은 5
- **Service Mesh, GAMMA**: 서비스 사이 트래픽을 맡는 프록시 계층, Gateway API의 Route로 메시의 라우팅을 적는 방식
{{< /callout >}}
