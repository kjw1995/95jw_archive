---
title: "06. 스토리지"
date: 2026-04-23
weight: 6
---

컨테이너는 고치지 않고 새로 만드는 단위이고, 새 파드는 조건이 맞는 어느 노드로든 갈 수 있다. 둘을 합치면 곤란한 결론이 나온다. 컨테이너 안에 쓴 데이터는 컨테이너가 바뀔 때 사라지고, 노드에 쓴 데이터는 파드가 다른 노드로 가면 닿지 않는다. 스토리지는 이 두 문제를 푸는 계층이다. 원리는 셋이다.

첫째, **컨테이너의 쓰기 계층은 컨테이너와 함께 사라지므로, 남겨야 할 데이터는 컨테이너 밖의 볼륨에 두고 마운트로 붙인다.** 볼륨을 가르는 첫 기준은 데이터가 무엇과 함께 사라지는가, 곧 파드와 함께인가, 노드와 함께인가, 그 둘보다 오래 남는가다.

둘째, **영구 스토리지는 "무엇이 있는가"(PV)와 "무엇이 필요한가"(PVC)를 따로 선언하고 컨트롤러가 짝을 맞춘다.** StorageClass는 스토리지의 종류와 바인딩 시점을 정하고 동적 프로비저닝에서는 요청이 올 때 PV를 만들어 내는 템플릿이 되며, CSI는 볼륨을 만들고 노드에 붙이고 마운트하는 일을 외부 드라이버에 맡기는 표준 인터페이스다.

셋째, **볼륨에 따라 쓸 수 있는 노드가 정해지므로 스토리지는 스케줄링과 얽힌다.** 어느 노드에서 마운트할 수 있는가가 파드의 배치를 제약하므로 접근 모드, PV의 노드 어피니티, 첫 소비자를 기다리는 바인딩 같은 규칙이 있다. StatefulSet은 파드와 볼륨의 짝을 이름으로 고정해 이 얽힘을 다룬다.

---

## 1. 스토리지가 필요한 이유

컨테이너는 **휘발성(ephemeral)** 이다. 컨테이너가 지워지면 그 위에 쌓인 쓰기 계층이 함께 사라지고, 파드가 다른 노드에 새로 만들어지면 그 안에서 쓴 로그, 업로드 파일, 데이터베이스 파일 같은 런타임 데이터도 따라오지 않는다. 쿠버네티스의 스토리지는 이 휘발성 위에서 **상태를 컨테이너 바깥에 보관**하기 위한 추상화다.

### 1.1 컨테이너의 쓰기 계층

```text
┌──────────────────────────┐
│ Container Layer (RW)     │ 소멸
│  - 실행 중에 쓴 파일     │
├──────────────────────────┤
│ Image Layers (RO)        │ 공유
│  - 앱 코드, 의존성       │
│  - 기반 OS 파일          │
└──────────────────────────┘
```

이미지는 읽기 전용 레이어를 쌓은 것이다. 컨테이너가 이미지에 있던 파일을 고치면 원본 레이어는 그대로 두고 바뀐 내용을 그 컨테이너의 쓰기 계층에 기록한다(Copy-on-Write). 파일을 쓰기 계층으로 복사한 뒤 고치는 방식이 그 구현의 한 예다. 이미지 레이어를 여러 컨테이너가 함께 쓸 수 있는 이유이고, 쓰기 계층이 컨테이너마다 따로 있고 컨테이너와 수명을 같이하는 이유다. 컨테이너가 죽어 kubelet이 다시 시작할 때도 새 컨테이너가 만들어지므로 쓰기 계층은 빈 상태에서 시작한다. 새 버전을 배포하는 것도 컨테이너를 고치는 것이 아니라 새로 만드는 것이라 마찬가지다.

{{< callout type="warning" >}}
쓰기 계층은 컨테이너와 함께 지워진다. 데이터베이스처럼 상태가 있는 애플리케이션의 데이터 디렉터리를 쓰기 계층에 두면 컨테이너가 다시 만들어질 때 데이터가 사라진다. 살아남아야 하는 경로는 **볼륨**에 두고, 볼륨의 수명은 컨테이너가 아니라 2절에서 고르는 범위에 묶인다.
{{< /callout >}}

### 1.2 상태가 있는 앱과 없는 앱

| 구분 | 상태가 있는 앱 | 상태가 없는 앱 | 왜 다르게 다루나 |
|:-----|:-------------|:-------------|:---------------|
| 데이터 | 복제본이 앞선 요청에서 만든 상태를 가지고 있다 | 어느 복제본이 요청을 받아도 된다. 남길 데이터는 바깥의 저장소에 둔다 | 상태가 복제본 안에 있으면 "어느 복제본인가"가 중요해진다 |
| 예 | 데이터베이스, 메시지 큐, 분산 키-값 저장소 | 웹 서버, API 서버 | 데이터를 가진 쪽과 처리만 하는 쪽이다 |
| 확장 | 복제본 사이의 데이터 복제나 동기화가 필요할 수 있다 | 복제본을 늘려도 옮길 상태가 없다 | 상태가 없는 복제본은 서로 구별할 필요가 없다 |
| 스토리지 | PV와 PVC, 복제본마다 별도 볼륨 | 없거나 emptyDir 정도 | 복제본마다 자기 데이터가 있어야 하는 경우를 6절의 StatefulSet이 다룬다 |

---

## 2. 볼륨 수명에 따른 분류

첫째 원리다. 볼륨은 파드의 `spec.volumes`에 선언하고 컨테이너의 `volumeMounts`로 경로에 붙인다. 같은 파드의 컨테이너들은 같은 볼륨을 각자 다른 경로에 붙일 수 있다. 종류를 고르는 기준은 "이 데이터가 무엇과 함께 사라져도 되는가"다.

| 수명 범위 | 대표 타입 | 데이터가 사라지는 때 | 용도 | 왜 이 범위인가 |
|:---------|:--------|:------------------|:-----|:-------------|
| 파드 | emptyDir, generic ephemeral | 파드가 지워질 때. generic ephemeral은 PVC가 지워지고, 스토리지의 데이터는 PV의 회수 정책을 따른다 | 캐시, 컨테이너 사이의 공유, 임시 작업 공간 | 파드와 함께 없어져도 되는 중간 산출물이다 |
| 노드 | hostPath, local | 노드나 그 디스크를 잃을 때. 파드가 다른 노드로 가면 닿지 않는다 | 노드의 파일 읽기, 노드 디스크를 쓰는 데이터베이스 | 노드에 물리적으로 묶인 자원이다 |
| 파드와 노드 밖 | 네트워크 스토리지를 가리키는 PV(CSI 드라이버, NFS) | PV의 회수 정책에 따라 정리할 때 | 데이터베이스 파일, 업로드 파일 | 파드와 노드보다 오래 살아야 한다 |
| API 오브젝트 | configMap, secret, downwardAPI, projected | 파드에 보여 준 파일은 파드와 함께 사라진다. 원본 값은 각 소스의 수명을 따른다 | 설정, 비밀 값, 파드 자신의 정보 | 저장소가 아니라 API 서버의 오브젝트를 파일로 보여 주는 것이다 |

```text
┌────────────────────────────┐
│         Worker Node        │
│  ┌──────────────────────┐  │
│  │ Pod                  │  │
│  │  └ emptyDir (파드)   │  │
│  └──────────────────────┘  │
│  hostPath, local (노드)    │
└─────────────┬──────────────┘
              │ attach, mount
              ▼
┌────────────────────────────┐
│  네트워크 스토리지         │
│  └ PV가 가리키는 공간      │
└────────────────────────────┘
```

PV는 이 범위를 나누는 이름이 아니라 3절의 API 오브젝트다. 노드 범위의 local도 PV로 등록하고, 네트워크 스토리지도 PV로 가리킨다.

### 2.1 emptyDir

파드가 노드에 배정될 때 **빈 디렉터리**로 만들어지고, 파드가 그 노드에서 지워질 때 함께 지워진다. 컨테이너가 죽고 다시 떠도 남는다. 수명이 컨테이너가 아니라 파드이기 때문이다. 같은 파드 안의 컨테이너들이 파일을 나눠 쓰는 가장 단순한 방법이고, 앱이 쓴 로그를 사이드카 컨테이너가 읽어 내보내는 구성이 이것이다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: shared-cache
spec:
  containers:
  - name: writer
    image: example/tools:1.0
    command: ["/bin/sh", "-c"]
    args:
    - |
      while true; do
        date >> /cache/log
        sleep 5
      done
    volumeMounts:
    - name: cache
      mountPath: /cache
  - name: reader
    image: example/tools:1.0
    command: ["tail", "-F"]
    args: ["/cache/log"]
    volumeMounts:
    - name: cache
      mountPath: /cache
  volumes:
  - name: cache
    emptyDir:
      sizeLimit: 500Mi
```

| 옵션 | 뜻 | 왜 |
|:-----|:---|:---|
| 기본 | 노드에서 kubelet의 작업 디렉터리가 있는 파일 시스템에 만든다 | 노드의 임시 스토리지(`ephemeral-storage`)를 쓴다 |
| `sizeLimit` | 디스크에 만든 emptyDir은 kubelet이 사용량을 재어 이 값을 넘은 것을 확인하면 파드를 **퇴거**한다. 쓰는 시점에 막는 상한은 아니다. `medium: Memory`이면 tmpfs의 크기 상한이 된다 | 임시 디렉터리가 노드 디스크를 채워 다른 파드까지 영향을 받는 것을 막는다 |
| `medium: Memory` | tmpfs, 곧 메모리에 만든다 | 메모리를 쓰는 빠른 임시 공간이다. 쓴 양이 **컨테이너의 메모리 사용량**으로 계산되고, 노드가 다시 시작되면 사라진다 |

`medium: Memory`의 tmpfs 크기는 `sizeLimit`, 파드의 메모리 limit(정해져 있으면), 노드의 할당 가능 메모리 가운데 가장 작은 값이다. 그 안에 쓴 파일은 쓴 컨테이너의 메모리 사용량에 들어가므로, 메모리 limit이 64Mi인 컨테이너가 tmpfs에 40Mi를 쓰면 프로세스를 비롯한 나머지 메모리 사용에 남는 몫은 24Mi 남짓이다. 중간 빌드 산출물, 업로드 버퍼, 사이드카와 앱 컨테이너가 주고받는 파일 같은 것이 emptyDir의 용도다.

### 2.2 hostPath

노드의 파일 시스템 경로를 파드에 그대로 붙인다. 파드가 지워져도 노드에는 남지만, 파드가 다른 노드로 가면 그 데이터는 거기 없다. 파드 수명보다 길지만 노드에 묶인 두 번째 범위다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: node-logger
spec:
  containers:
  - name: collector
    image: example/collector:1.0
    volumeMounts:
    - name: host-logs
      mountPath: /logs
      readOnly: true
  volumes:
  - name: host-logs
    hostPath:
      path: /var/log
      type: Directory
```

| type | 뜻 | 왜 검사하나 |
|:-----|:---|:-----------|
| `""` (기본) | 마운트 전에 경로가 있는지, 어떤 종류인지 검사하지 않는다 | 경로의 종류를 정하지 않고 노드 경로를 그대로 쓸 때의 값이다 |
| `DirectoryOrCreate` | 디렉터리가 없으면 권한 0755로 만든다 | 처음 쓰는 노드에서도 경로가 준비된다 |
| `Directory` | 디렉터리가 있어야 한다 | 경로를 잘못 적었을 때 빈 디렉터리를 마운트하는 대신 마운트가 실패한다 |
| `FileOrCreate`, `File` | 파일 버전이다. `FileOrCreate`는 상위 디렉터리를 만들지 않는다 | 파일 하나만 붙일 때 쓴다 |
| `Socket` | UNIX 소켓이 있어야 한다 | 노드에서 도는 데몬의 소켓에 붙을 때 쓴다 |
| `CharDevice`, `BlockDevice` | 문자 장치, 블록 장치 파일이 있어야 한다 | 노드의 장치에 직접 닿을 때 쓴다 |

{{< callout type="warning" >}}
**hostPath는 노드와 컨테이너 사이의 경계를 여는 볼륨이다.** `/`, `/etc`, kubelet의 데이터 디렉터리, 컨테이너 런타임의 소켓을 마운트한 파드는 노드 전체를 장악할 수 있다. 그래서 Pod Security Standards는 baseline 수준부터 hostPath 볼륨을 허용하지 않는다. 노드 자원에 닿는 것이 목적인 DaemonSet 같은 워크로드가 쓰고, `readOnly`로 마운트해도 노드의 민감한 파일을 읽을 수 있다는 점은 그대로다. kubelet은 hostPath 사용량을 파드의 임시 스토리지 사용량에 넣지 않고, 파드가 지워져도 그 경로의 데이터를 정리하지 않는다.
{{< /callout >}}

### 2.3 local

`local`은 노드의 디스크, 파티션, 디렉터리를 PV로 등록하는 볼륨이다. hostPath와 달리 **PV에 노드 어피니티를 반드시 적고**, 스케줄러는 그 PV를 쓰는 파드를 그 노드로만 보낸다. 파드가 다른 노드로 가서 빈 디렉터리를 보는 일이 구조적으로 막힌다. 노드에 직접 붙은 디스크의 성능이 필요한 데이터베이스에 쓰고, 그 노드를 잃으면 데이터에도 닿을 수 없다는 점은 그대로다. 동적 프로비저닝을 지원하지 않으므로 PV는 미리 만들어 둔다(4.3).

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: local-pv-1
spec:
  capacity:
    storage: 100Gi
  accessModes: [ReadWriteOnce]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-storage
  local:
    path: /mnt/disks/ssd1
  nodeAffinity:
    required:
      nodeSelectorTerms:
      - matchExpressions:
        - key: kubernetes.io/hostname
          operator: In
          values: ["node-1"]
```

PVC를 바로 묶으면 파드의 다른 조건을 모른 채 PV가, 곧 노드가 정해진다. local PV를 묶는 StorageClass를 `volumeBindingMode: WaitForFirstConsumer`로 두면 파드의 배치 조건까지 보고 묶을 PV를 고른다(4.1).

### 2.4 파드 수명의 PVC: generic ephemeral volume

emptyDir은 노드의 디스크나 메모리만 쓴다. PV로만 제공되는 스토리지를 파드 수명으로 쓰려면 generic ephemeral volume을 쓴다. 파드 안에 PVC 템플릿을 적으면 파드가 만들어질 때 `<파드 이름>-<볼륨 이름>`이라는 PVC가 파드를 소유자로 해서 만들어지고, 파드가 지워지면 가비지 컬렉션으로 함께 지워진다. 같은 이름의 PVC가 이미 있는데 그 파드의 것이 아니면 파드는 시작되지 않는다.

```yaml
volumes:
- name: scratch
  ephemeral:
    volumeClaimTemplate:
      spec:
        accessModes: [ReadWriteOnce]
        storageClassName: fast-ssd
        resources:
          requests:
            storage: 10Gi
```

3절 이후의 PVC와 같은 방식으로 프로비저닝되고 수명만 파드에 묶인다. 노드 디스크보다 큰 임시 공간이나 특정 성능의 임시 스토리지가 필요할 때 쓴다. 이와 별개로, CSI 드라이버가 파드 사양의 `csi` 볼륨을 받아 파드 수명의 볼륨을 직접 만들어 주는 CSI ephemeral volume도 있다. PVC 없이 드라이버가 볼륨의 내용을 정하는 방식이고, 드라이버가 이 방식을 지원해야 한다.

### 2.5 API 오브젝트를 파일로: projected, image

configMap, secret, downwardAPI 볼륨은 API 오브젝트의 값과 파드의 정보를 파일로 보여 준다. 원본 ConfigMap이나 Secret이 바뀌면 kubelet이 얼마 뒤 파일을 새 값으로 바꾼다(7.4의 subPath로 붙인 파일은 예외다). `projected`는 이런 소스와 ServiceAccount 토큰(`serviceAccountToken`)을 **한 디렉터리에 합쳐** 보여 준다. 설정 파일, 인증서, 토큰을 한 곳에서 읽게 하려는 것이다.

```yaml
volumes:
- name: all-in-one
  projected:
    sources:
    - configMap:
        name: app-config
    - secret:
        name: tls
        items:
        - key: tls.crt
          path: cert.pem
    - serviceAccountToken:
        audience: api
        expirationSeconds: 3600
        path: token
```

`serviceAccountToken` 소스는 kubelet이 API 서버에서 받아 오는 수명이 짧은 토큰이다. `audience`로 이 토큰을 받아 검증할 쪽을 정한다. 토큰은 그 파드에 묶여 있어서 API 서버는 파드가 지워진 뒤 그 토큰을 받아들이지 않는다. kubelet은 토큰 수명의 80%가 지나거나 발급 뒤 24시간이 지나면 새 토큰을 요청해 파일을 바꾼다. 파드가 API 서버에 접근할 때 쓰는 기본 토큰도 이 방식의 projected 볼륨으로 들어간다.

컨테이너 이미지(OCI 이미지나 아티팩트)를 읽기 전용 볼륨으로 붙이는 `image` 볼륨도 있다. 모델 파일이나 정적 자산을 앱 이미지와 따로 배포해 붙일 때 쓰고, 컨테이너 런타임이 이 기능을 지원해야 한다.

### 2.6 네트워크 볼륨

NFS, iSCSI, FC처럼 네트워크 스토리지의 일부는 파드 사양에 직접 적는 볼륨 타입(`nfs`, `iscsi`, `fc`)이 있다. NFS는 서버가 내보낸 디렉터리를 노드가 마운트하는 방식이라, 파드가 지워져도 서버의 데이터는 남고 그 서버에 닿는 다른 노드의 파드도 같은 데이터를 쓸 수 있다. 제공자마다 다른 클라우드 디스크 같은 스토리지는 파드에 직접 적지 않고, 그 스토리지의 CSI 드라이버가 만든 PV를 PVC로 받아 쓴다(4절, 5절). 파드 사양에 스토리지 제공자의 세부가 들어가지 않게 하는 것이 둘째 원리다.

```yaml
volumes:
- name: shared
  nfs:
    server: nfs.example.com
    path: /exports/shared
    readOnly: false
- name: data
  persistentVolumeClaim:
    claimName: data
```

---

## 3. PV와 PVC

둘째 원리다. 스토리지를 **공급하는 쪽**과 **쓰는 쪽**의 선언을 나누고 컨트롤러가 둘을 짝짓는다.

### 3.1 역할 분리

```text
┌──────────────┐  ┌──────────────┐
│ 관리자       │  │ 개발자       │
│ 스토리지 준비│  │ 용량 요청    │
└──────┬───────┘  └──────┬───────┘
       │                 │
       ▼                 ▼
   ┌───────┐  바인딩 ┌───────┐
   │  PV   │◀───────▶│  PVC  │
   └───────┘   1:1   └───┬───┘
                         │
                         ▼
                     ┌───────┐
                     │  Pod  │
                     └───────┘
```

| 오브젝트 | 범위 | 누가 만드나 | 무엇을 적나 | 왜 나눴나 |
|:--------|:-----|:----------|:-----------|:---------|
| **PV** (PersistentVolume) | 클러스터 | 관리자 또는 프로비저너 | 실제 백엔드(어느 디스크, 어느 NFS 경로), 용량, 접근 모드, 회수 정책 | 백엔드의 세부를 아는 쪽이 적는다 |
| **PVC** (PersistentVolumeClaim) | 네임스페이스 | 개발자 | 필요한 용량, 접근 모드, StorageClass | 백엔드를 몰라도 "10Gi, 읽기 쓰기"만 말하면 된다 |

파드는 PVC만 가리킨다. 파드 매니페스트에 디스크 ID가 들어가지 않으므로 같은 매니페스트를 스토리지가 다른 클러스터에서도 쓸 수 있다. 네임스페이스 범위의 PVC가 클러스터 범위의 PV를 가리키는 구조라서, 팀은 자기 네임스페이스의 클레임만 다루고 관리자는 클러스터의 볼륨 전체를 다룬다.

### 3.2 PV 정의

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: db-pv
spec:
  capacity:
    storage: 20Gi
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  volumeMode: Filesystem
  nfs:
    server: nfs.example.com
    path: /exports/db
```

`nfs` 자리가 실제 백엔드다. 이 자리에는 `csi`(드라이버 이름과 볼륨 핸들), `nfs`, `local` 같은 필드가 온다. `volumeMode`는 기본 `Filesystem`이다. 원시 블록 장치를 지원하는 스토리지라면 `Block`을 골라 파일 시스템 없이 장치 자체를 넘길 수 있고, 이때 컨테이너는 `volumeMounts`가 아니라 `volumeDevices`로 장치 경로를 받는다. 디스크를 직접 다루는 데이터베이스나 가상 머신 워크로드가 이것을 쓴다. 위의 NFS는 파일 시스템을 내주는 스토리지라 `Filesystem`으로만 쓴다. PV의 `capacity`는 바인딩에 쓰이는 공급량이어서, NFS PV에 20Gi를 적었다고 서버 디렉터리에 그 크기의 사용량 제한이 생기지는 않는다.

### 3.3 PVC 정의와 파드에서 쓰기

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: db-pvc
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: manual
  resources:
    requests:
      storage: 10Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: db
spec:
  containers:
  - name: db
    image: example/db:1.0
    volumeMounts:
    - name: data
      mountPath: /var/lib/db
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: db-pvc
```

### 3.4 바인딩 규칙

PVC에 맞는 기존 PV를 찾을 때는 다음 조건을 본다. 바로 묶는 경우에는 PV 컨트롤러가, 바인딩을 파드 배치까지 미루는 경우에는 스케줄러가 찾는다(4.1).

| 조건 | 규칙 | 왜 |
|:-----|:-----|:---|
| 용량 | PV의 용량이 PVC의 요청 이상 | 요청보다 작은 볼륨은 쓸 수 없다 |
| 접근 모드 | PVC가 요청한 모드를 PV가 모두 갖는다 | 3.5 |
| `storageClassName` | 같아야 한다. `""`인 PVC는 클래스가 없는 PV와만 묶인다 | 클래스가 다른 볼륨은 성격이 다르다 |
| `selector` | PVC에 있으면 PV의 라벨이 맞아야 한다. selector가 있는 PVC는 동적 프로비저닝을 하지 않는다 | 특정 볼륨 집합에서만 고르게 한다 |
| `volumeMode` | 같아야 한다 | Block과 Filesystem은 서로 바꿔 쓸 수 없다 |
| `volumeAttributesClassName` | 적었다면 같아야 한다 | 성능 속성이 다른 볼륨은 성격이 다르다(7.3) |
| 고르는 순서 | 조건을 채우는 PV 가운데 **가장 작은 것**. 바로 묶는 경우 PV 컨트롤러는 요청한 접근 모드에 가까운 모드 조합의 PV부터 찾고, 그 안에서 가장 작은 것을 고른다 | 남는 능력과 용량이 작은 요청에 쓰이는 낭비를 줄인다 |

바인딩은 **1:1**이고 배타적이다. PV의 `claimRef`가 PVC를, PVC의 `volumeName`이 PV를 가리키는 양방향 참조가 생기고, 한 PV를 두 클레임이 나눠 가질 수 없다. 다른 조건이 같다면 3Gi를 요청한 PVC는 5Gi와 20Gi PV 가운데 5Gi에 묶이고, 10Gi를 요청한 PVC가 20Gi PV에 묶이면 남는 10Gi는 다른 클레임이 쓸 수 없다. 이때 PVC의 `status.capacity`는 묶인 PV의 용량인 20Gi가 된다. 클레임은 요청한 만큼을 받되 그보다 큰 볼륨을 받을 수도 있다. 맞는 PV가 없고 동적 프로비저닝도 하지 않는 클레임은 맞는 PV가 생길 때까지 `Pending`으로 남는다.

**미리 짝을 정하기.** PVC의 `volumeName`은 그 PVC가 쓸 PV를 지정할 뿐, 다른 PVC가 그 PV를 먼저 가져가는 것을 막지 못한다. 특정 PV를 특정 PVC에 예약하려면 PV의 `claimRef`에 그 PVC의 이름과 네임스페이스를 적는다. 둘을 함께 적으면 서로만 짝지어진다. 3.6에서 Retain된 볼륨을 다시 쓰는 방법과 이어진다.

**PV의 노드 어피니티.** PV의 `nodeAffinity`는 그 PV를 쓸 수 있는 노드를 제한한다. 2.3의 local PV나 특정 영역에만 있는 디스크가 이것을 가진다. 바로 묶는 경우(4.1의 Immediate)에는 파드 배치와 상관없이 PV가 정해지고, 그 PV의 노드 어피니티에 맞는 노드 가운데 파드의 다른 조건도 맞는 노드가 없으면 그 파드는 노드를 얻지 못하고 Pending으로 남는다. 바인딩을 파드 배치까지 미루면(4.1의 WaitForFirstConsumer) 스케줄러가 후보 노드마다 그 노드에서 쓸 수 있는 PV를 찾으므로, 노드 어피니티가 묶을 PV를 고르는 조건으로도 쓰인다.

### 3.5 접근 모드

접근 모드는 볼륨을 몇 개의 **노드**나 **파드**에서 읽기 전용으로, 또는 읽고 쓰며 마운트할 수 있는가를 적는다. 셋째 원리가 처음 드러나는 곳이다.

| 모드 | 약어 | 뜻 | 왜 이렇게 나누나 |
|:-----|:-----|:---|:---------------|
| ReadWriteOnce | RWO | 노드 하나에서 읽기와 쓰기. 같은 노드의 여러 파드는 함께 마운트할 수 있다 | 한 노드에만 읽기 쓰기로 붙일(attach) 수 있는 스토리지가 있다. 블록 디스크가 그런 예다 |
| ReadOnlyMany | ROX | 여러 노드에서 읽기 전용 | 쓰는 쪽이 없으면 여러 곳에서 붙어도 데이터가 엉키지 않는다 |
| ReadWriteMany | RWX | 여러 노드에서 읽기와 쓰기 | 네트워크 파일 시스템처럼 스토리지 쪽이 동시 쓰기를 조정할 수 있어야 한다 |
| ReadWriteOncePod | RWOP | 클러스터 전체에서 **파드 하나**만 읽기와 쓰기 | 노드가 아니라 파드 단위의 배타성이 필요할 때다. CSI 볼륨에서만 쓸 수 있다 |

{{< callout type="warning" >}}
**RWO는 "파드 하나"가 아니라 노드 하나다.** 같은 노드에 놓인 파드 여럿이 하나의 RWO 볼륨을 동시에 마운트할 수 있고, 두 파드가 같은 파일을 쓰면 데이터가 깨질 수 있다. 파드 하나로 제한하려면 **ReadWriteOncePod**를 쓴다. 그러면 스케줄러는 그 볼륨을 쓰는 파드가 있는 동안 두 번째 파드를 어느 노드에도 놓지 않는다. 여러 노드에서 동시에 읽고 써야 하는 데이터에는 RWX를 지원하는 스토리지가 필요하다.
{{< /callout >}}

접근 모드는 PVC와 PV를 짝짓는 조건이다. 볼륨을 쓸 수 있는 곳을 실제로 막는 것은 일부다. RWOP는 스케줄러가 두 번째 파드를 막는다. 노드에 붙이는(attach) 단계가 있는 볼륨은 attach/detach 컨트롤러가 여러 노드에 붙여도 되는 볼륨인지 보고, 그렇지 않으면 이미 다른 노드에 붙은 볼륨을 또 붙이지 않는다. NFS처럼 붙이는 단계가 없는 볼륨은 RWO로 묶여도 다른 노드에서 마운트할 수 있다. 그 밖에는 마운트된 뒤의 쓰기를 막지 않아서, ROX로 묶었다고 읽기 전용이 보장되지는 않는다. 백엔드가 지원하지 않는 모드를 PV에 적어도 API 서버는 받아들이므로, 실제로 쓸 수 있는 모드는 스토리지와 드라이버가 정한다.

### 3.6 회수 정책과 상태

PVC를 지웠을 때 PV와 그 뒤의 데이터를 어떻게 할지가 회수 정책(`persistentVolumeReclaimPolicy`)이다.

| 정책 | 동작 | 왜 |
|:-----|:-----|:---|
| Retain | PVC를 지워도 PV는 `Released`로 남고 데이터도 남는다. 사람이 정리한다 | 클레임을 잘못 지워도 데이터가 살아 있어야 하는 경우다. 직접 만든 PV의 기본값이다 |
| Delete | PV와 백엔드의 스토리지까지 지운다 | 쓰고 버리는 볼륨의 정리를 자동으로 한다. StorageClass의 기본값이라 동적으로 만든 PV는 따로 정하지 않으면 이것이다 |
| Recycle | 내용을 지우고(`rm -rf`) 같은 PV를 다시 `Available`로 돌린다 | 폐기 예정(deprecated)인 정책이고 `nfs`와 `hostPath`에서만 동작한다. 동적 프로비저닝은 같은 PV를 비워 쓰는 대신 새 볼륨을 만든다 |

```text
 Available ──바인딩──▶  Bound
     ▲                   │
     │                   │ PVC 삭제
     │ claimRef 비움     ▼
     └─────────────── Released
                         │
                         │ 회수 실패 시
                         ▼
                       Failed
```

| 상태 | 뜻 | 왜 |
|:-----|:---|:---|
| Available | 어느 클레임에도 묶이지 않은 볼륨 | 새 클레임과 짝지을 수 있다 |
| Bound | 클레임에 묶임 | 그 클레임만 쓴다 |
| Released | 클레임은 지워졌지만 회수되지 않음. `claimRef`가 남아 있다 | 지워진 클레임의 데이터가 새 클레임에 넘어가지 않게 한다 |
| Failed | 자동 회수가 실패함 | 사람이 원인을 보고 정리해야 한다 |

새로 만든 PV의 초기 상태는 `Pending`이다. 컨트롤러가 처리하면 묶이지 않은 PV는 `Available`이 되고, 특정 PVC를 위해 만들어진 PV는 곧바로 `Bound`가 될 수 있다. `Released` 뒤에는 회수 정책을 따른다. Delete면 PV와 스토리지의 삭제가 진행되고, 자동 회수가 실패하면 PV가 `Failed`로 바뀌거나 `Released`에 머문 채 삭제가 다시 시도될 수 있다. Retain이면 사람이 정리하거나 `claimRef`를 비울 때까지 `Released`에 머문다.

Retain 정책의 PV는 클레임이 지워져도 그 클레임을 가리키는 `claimRef`를 그대로 가지고 있어서, 같은 이름의 PVC를 다시 만들어도 이 PV와 묶이지 않는다. 새 PVC는 이름이 같아도 UID가 다르기 때문이다. 데이터를 보호하려는 동작이다. 정리하는 길은 둘이다. PV 오브젝트를 지우고 데이터를 확인하거나 정리한 뒤 같은 스토리지를 가리키는 PV를 새로 만들거나, 데이터를 그대로 다시 쓰려면 PV의 `claimRef`를 비워 `Available`로 되돌린다.

`claimRef`를 통째로 비우면 조건이 맞는 어떤 클레임이든 이 PV와 묶일 수 있다. 특정 PVC에만 넘기려면 `claimRef`를 비우는 대신 그 PVC의 이름과 네임스페이스만 남기고 UID 같은 나머지 값을 지운다(3.4의 예약).

### 3.7 사용 중 보호

파드가 쓰고 있는 PVC를 지우면 어떻게 될까. PVC에는 `kubernetes.io/pvc-protection` 파이널라이저가 붙어 있어서, 삭제 요청을 받으면 PVC에 삭제 시각(`deletionTimestamp`)이 기록되지만, 그 PVC를 쓰는 파드가 있는 동안은 보호 파이널라이저가 남아 실제로 지워지지 않는다. 파드는 계속 돌고 데이터도 읽힌다. 마지막 파드가 사라지면 그때 PVC가 지워지고 PV에 회수 정책이 적용된다. PV에는 `kubernetes.io/pv-protection` 파이널라이저가 붙어서, 클레임에 묶여 있는 동안 PV를 지워도 실제로는 지워지지 않는다. 이 파이널라이저들은 PVC와 PV를 만들 때 admission 컨트롤러 StorageObjectInUseProtection이 붙이고, 컨트롤러가 더 쓰이지 않는 것을 확인하면 뗀다.

---

## 4. StorageClass와 동적 프로비저닝

정적 프로비저닝은 관리자가 PV를 미리 만들어 두는 방식이다. 클레임이 늘수록 관리자의 손이 든다. **StorageClass**는 스토리지의 종류와 바인딩 시점을 정하는 오브젝트이고, 동적 프로비저닝에서는 "이런 종류의 볼륨을 클레임이 생길 때 만들어라"라는 템플릿이 된다. 그 볼륨을 실제로 만드는 것이 프로비저너다.

```text
정적 프로비저닝 (Immediate)
1. 관리자: 스토리지 준비
2. 관리자: PV 작성
3. 사용자: PVC 생성
4. PV 컨트롤러: PVC와 PV 바인딩
5. 사용자: 파드에서 사용

동적 프로비저닝 (Immediate)
1. 관리자: StorageClass 정의
2. 사용자: PVC 생성
3. 프로비저너: 볼륨과 PV 생성
4. PV 컨트롤러: PVC와 PV 바인딩
5. 사용자: 파드에서 사용
```

### 4.1 StorageClass 정의

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: csi.example.com
parameters:
  type: ssd
  iops: "3000"
reclaimPolicy: Delete
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
mountOptions:
- noatime
```

| 필드 | 뜻 | 왜 |
|:-----|:---|:---|
| `provisioner` | 볼륨을 만들 드라이버의 이름 | 드라이버가 자기 이름이 적힌 클래스의 클레임을 처리한다(4.3) |
| `parameters` | 디스크 종류, 성능, 암호화 같은 볼륨 생성 옵션 | 프로비저너와 드라이버가 해석한다. 뜻은 드라이버마다 다르다 |
| `reclaimPolicy` | 만든 PV의 회수 정책. 기본 `Delete` | 3.6 |
| `allowVolumeExpansion` | PVC의 크기를 늘릴 수 있게 한다 | 7.2 |
| `volumeBindingMode` | 언제 볼륨을 만들고 묶는가 | 아래 표 |
| `mountOptions` | 만든 PV에 적힐 마운트 옵션 | 미리 검사하지 않으므로 잘못 적으면 마운트가 실패한다 |
| `allowedTopologies` | 볼륨을 만들 수 있는 토폴로지(영역이나 노드처럼 드라이버가 정한 범위)를 제한한다 | 특정 범위에만 볼륨을 두려 할 때 쓴다 |

StorageClass의 `provisioner`, `parameters`, `reclaimPolicy`, `volumeBindingMode`는 만든 뒤 바꿀 수 없다. 클래스는 볼륨을 만들 때 쓰이는 설계도라서, 바꾸려면 다른 클래스를 만든다.

**volumeBindingMode**가 셋째 원리의 핵심이다.

| 모드 | 동작 | 왜 |
|:-----|:-----|:---|
| Immediate(기본) | PVC가 생기면 바로 볼륨을 만들거나 묶는다 | 단순하다. 하지만 볼륨이 놓일 영역을 파드의 조건과 상관없이 정한다 |
| WaitForFirstConsumer | 그 PVC를 쓰는 **파드의 노드가 정해질 때** 볼륨을 만들거나 묶는다 | 영역에 묶인 디스크를 A 영역에 먼저 만들면 파드는 A 영역의 노드로만 갈 수 있고, 그곳에 자리가 없거나 파드의 다른 조건과 맞지 않으면 Pending이다. 노드를 먼저 정하고 그 영역에 볼륨을 만들면 이 충돌이 없다 |

WaitForFirstConsumer 모드의 PVC는 그것을 쓰는 파드가 스케줄링될 때까지 `Pending`이다. 쓰는 파드가 없으면 이유가 `WaitForFirstConsumer`인 이벤트가, 파드는 있지만 노드가 정해지지 않았으면 `WaitForPodScheduled`인 이벤트가 남는다. 오류가 아니라 기다리는 중이다. 스케줄러의 VolumeBinding 플러그인은 후보 노드마다 그 노드에서 쓸 수 있는 PV가 있는지 찾고, 새로 만들어야 하면 PVC에 고른 노드를 적어(`volume.kubernetes.io/selected-node` 어노테이션) 프로비저너가 그 노드에서 쓸 수 있는 곳에 볼륨을 만들게 한다. 볼륨 바인딩이 끝난 뒤에야 파드를 노드에 배정한다. 노드에 묶인 local PV도 이 모드라야 파드의 다른 조건까지 보고 PV를 고른다.

### 4.2 만들어진 PV의 모습

CSI external-provisioner의 기본 설정에서 만든 PV의 이름은 `pvc-<PVC의 UID>`이고, 어느 프로비저너가 만들었는지가 `pv.kubernetes.io/provisioned-by` 어노테이션에 적힌다. 특정 영역이나 노드에서만 쓸 수 있는 볼륨이면 그 범위가 PV의 `nodeAffinity`로 적힌다. 그러면 3.4에서 본 대로 그 PVC를 쓰는 파드는 그 범위의 노드로만 갈 수 있다. 볼륨이 파드의 배치를 제약하는 셋째 원리가 이렇게 드러난다.

### 4.3 프로비저너

`provisioner`에는 볼륨을 만들 드라이버의 이름을 적는다. CSI 드라이버라면 `csi.example.com`처럼 드라이버가 자기 이름으로 쓰는 값이고, 그 드라이버의 external-provisioner(5.2)가 이 이름이 적힌 클래스의 클레임을 처리한다. 특별한 값 `kubernetes.io/no-provisioner`는 동적으로 만들지 않는다는 뜻이다. 2.3의 local PV처럼 미리 만들어 둔 PV를 클래스로 묶고, WaitForFirstConsumer로 바인딩 시점만 늦추는 용도다.

| 스토리지의 성격 | 접근 모드 예 | 왜 |
|:--------------|:---------|:---|
| 영역에 묶인 블록 디스크 | RWO, 드라이버에 따라 RWOP | 한 번에 한 노드에만 붙일 수 있는 디스크가 그렇다. 여러 노드에 붙일 수 있는 블록 스토리지도 있다 |
| 네트워크 파일 스토리지 | RWO, ROX, RWX | 파일 시스템 서버가 여러 클라이언트의 접근을 조정한다 |
| 노드들의 디스크를 묶어 복제하는 분산 스토리지 | 블록은 RWO, 파일은 RWX | 복제를 스토리지 쪽이 맡아 노드 하나를 잃어도 데이터가 남는다 |
| 노드 디스크의 디렉터리를 나눠 주는 프로비저너 | RWO | WaitForFirstConsumer로 파드가 놓인 노드에 디렉터리를 만들고 PV에 그 노드의 어피니티를 적는다. 그 노드를 잃으면 데이터도 잃는 노드 범위 스토리지다 |
| 정적 local PV | RWO | 동적 생성이 없다. `kubernetes.io/no-provisioner` 클래스로 묶는다 |

### 4.4 기본 StorageClass

StorageClass에 `storageclass.kubernetes.io/is-default-class: "true"` 어노테이션을 달면 기본 클래스가 된다.

| PVC의 `storageClassName` | 뜻 | 왜 |
|:------------------------|:---|:---|
| 생략 | 기본 StorageClass가 채워진다 | admission 컨트롤러 DefaultStorageClass가 PVC를 만들 때 넣는다. 기본 클래스가 없으면 클래스가 지정되지 않은 채로 남아 클래스가 없는 PV와 묶일 수 있고, 맞는 PV도 없으면 Pending이다. 나중에 기본 클래스가 생기면 PV 컨트롤러가 묶이지 않은 그런 PVC에 기본 클래스를 채운다 |
| `""` (빈 문자열) | 동적 프로비저닝을 하지 않는다 | 클래스가 없는 정적 PV와만 묶인다. "기본 클래스를 쓰지 않는다"를 적는 방법이다 |
| 클래스 이름 | 같은 클래스 이름의 PV를 먼저 찾는다. 맞는 PV가 없으면 동적 프로비저닝을 하는 클래스는 프로비저너가 새 볼륨을 만들고, 그 이름의 StorageClass가 없거나 프로비저너가 `kubernetes.io/no-provisioner`이면 Pending으로 남는다 | 클래스를 고르는 것이 스토리지의 종류를 고르는 것이다. 3.2의 `manual`처럼 StorageClass 오브젝트 없이 이름만으로 PV와 PVC를 묶을 수도 있다 |

기본 클래스로 표시된 클래스가 둘 이상이면 DefaultStorageClass는 가장 최근에 만든 것을 쓴다.

---

## 5. CSI 아키텍처

둘째 원리의 뒷부분이다. 스토리지 드라이버가 쿠버네티스 소스 안에 있으면(in-tree) 새 스토리지를 지원하려면 쿠버네티스 릴리스에 코드를 넣어야 하고, 드라이버의 버그 수정이 쿠버네티스 업그레이드에 묶이며, 스토리지 업체의 코드가 kubelet과 같은 바이너리 안에서 돈다. **Container Storage Interface(CSI)** 는 이 결합을 gRPC 인터페이스로 끊는 표준이다. 드라이버는 별도의 컨테이너로 배포되고 쿠버네티스는 정해진 RPC만 부른다. 컨테이너 런타임의 CRI, 네트워크의 CNI와 같은 발상이다.

### 5.1 CSI의 세 서비스

| 서비스 | 책임 | 대표 RPC | 어디서 도나 | 왜 그 자리인가 |
|:------|:-----|:--------|:----------|:-------------|
| Identity | 드라이버 이름과 능력을 알린다 | GetPluginInfo, GetPluginCapabilities, Probe | 컨트롤러 쪽과 노드 쪽 모두 | 부르는 쪽이 어떤 드라이버인지, 무엇을 할 수 있는지 먼저 알아야 한다 |
| Controller | 볼륨 생성과 삭제, 노드에 붙이기와 떼기, 스냅샷, 확장 | CreateVolume, ControllerPublishVolume, CreateSnapshot, ControllerExpandVolume | 클러스터 단위의 컨트롤러 워크로드(Deployment나 StatefulSet) | 스토리지의 관리 API를 부르는 일이라 노드와 상관없다 |
| Node | 노드에서 장치를 준비하고 마운트한다 | NodeStageVolume, NodePublishVolume, NodeExpandVolume | 노드마다(DaemonSet) | 마운트는 그 노드 안에서만 할 수 있다 |

CSI 노드 플러그인을 DaemonSet으로 띄우는 이유가 이것이다. 노드마다 그 노드의 마운트를 맡을 프로세스가 하나씩 있어야 한다.

### 5.2 사이드카와 API 오브젝트

드라이버는 CSI의 gRPC만 구현하고 쿠버네티스 API는 몰라도 된다. 그 사이를 표준 **사이드카** 컨테이너들이 잇는다. 컨트롤러 쪽 사이드카는 API 오브젝트의 변화를 보고 드라이버의 RPC를 부르고, 노드 쪽에는 드라이버를 kubelet에 등록하고 상태를 검사하는 사이드카가 있다.

| 사이드카 | 지켜보는 것 | 부르는 RPC | 왜 따로 있나 |
|:--------|:----------|:----------|:-----------|
| external-provisioner | PVC, 그리고 회수 정책이 Delete인 PV | CreateVolume, DeleteVolume | 드라이버마다 PVC를 지켜보는 코드를 쓰지 않게 한다 |
| external-attacher | VolumeAttachment | ControllerPublishVolume, ControllerUnpublishVolume | 붙이기는 볼륨과 노드의 관계라 따로 오브젝트로 적는다 |
| external-resizer | PVC의 크기와 속성 변경 | ControllerExpandVolume, ControllerModifyVolume | 7.2, 7.3 |
| external-snapshotter | VolumeSnapshotContent | CreateSnapshot, DeleteSnapshot | 7.1 |
| node-driver-registrar | 노드의 드라이버 소켓 | GetPluginInfo로 이름을 알아내 kubelet에 드라이버를 등록한다 | kubelet이 그 노드의 드라이버를 찾는 길이다 |
| livenessprobe | 드라이버 소켓 | Probe | 드라이버 컨테이너의 상태를 HTTP 검사로 알린다 |

이 과정에서 쓰이는 API 오브젝트가 있다. `CSIDriver`는 드라이버의 성질(붙이는 단계가 필요한가, 마운트 때 파드 정보를 넘기는가)을, `CSINode`는 노드마다 등록된 드라이버를, `VolumeAttachment`는 "이 볼륨을 이 노드에 붙여라"라는 요청과 그 결과를, `CSIStorageCapacity`는 StorageClass와 토폴로지의 조합마다 남은 용량을 적는다. VolumeAttachment는 볼륨을 쓰는 파드가 노드에 놓이면 kube-controller-manager의 attach/detach 컨트롤러가 만들고, external-attacher가 그것을 보고 ControllerPublishVolume을 부른다. CSIDriver의 `storageCapacity`가 `true`이면 스케줄러는 WaitForFirstConsumer로 새 볼륨을 만들어야 할 때 CSIStorageCapacity를 보고 용량이 모자란 후보 노드를 뺀다.

### 5.3 볼륨이 파드에 닿는 흐름

노드에 붙이는 단계가 있는 파일 시스템 볼륨의 흐름이다.

```text
PVC 생성 (+ 파드 스케줄)
   │
   ▼
CreateVolume      Controller
   │  볼륨이 생기고 PV가 만들어진다
   ▼
ControllerPublishVolume
   │  노드에 attach (VolumeAttachment)
   ▼
NodeStageVolume   Node
   │  노드 전역 경로에 한 번 마운트
   ▼
NodePublishVolume
   │  파드 경로에 bind mount
   ▼
컨테이너에서 사용
```

Stage와 Publish가 나뉜 이유가 있다. Stage는 노드에서 볼륨을 한 번 준비하는 단계이고, Publish는 파드가 쓸 경로에 볼륨을 내주는 단계다. 파일 시스템 볼륨이라면 장치를 노드의 공통 경로에 한 번 마운트하고 파드마다의 경로에 bind mount로 붙이는 식으로 구현한다. 같은 노드의 파드 여럿이 한 볼륨을 쓸 때 장치 준비는 한 번만 하고 파드마다 경로만 늘리면 된다.

정리는 역순이다. 파드가 지워지면 NodeUnpublishVolume이 일어나고, 그 노드에서 볼륨을 쓰는 파드가 더는 없으면 드라이버가 지원하는 단계에 따라 NodeUnstageVolume과 ControllerUnpublishVolume(떼기)이 이어진다. PVC가 지워져 회수가 시작되면 회수 정책이 Delete일 때 DeleteVolume을 부른다.

### 5.4 드라이버마다 다른 단계

모든 드라이버가 위 단계를 다 갖지는 않는다. 쿠버네티스는 CSIDriver 오브젝트의 설정과 드라이버가 알리는 능력을 보고 부를 단계를 정한다.

| 단계 | 생략되는 경우 | 왜 |
|:-----|:------------|:---|
| CreateVolume | 미리 만든 볼륨을 PV로 등록했을 때 | 이미 있는 볼륨은 만들 필요가 없다 |
| ControllerPublishVolume | CSIDriver에 `attachRequired: false`를 적었을 때. VolumeAttachment도 만들지 않는다 | 네트워크 파일 시스템처럼 장치를 노드에 붙이는 개념이 없는 스토리지다 |
| NodeStageVolume | 노드 서비스가 STAGE_UNSTAGE_VOLUME 능력을 알리지 않을 때 | 노드 전역 마운트가 필요 없는 드라이버다 |
| NodeExpandVolume | 드라이버가 노드 쪽 확장 능력을 알리지 않거나, ControllerExpandVolume의 응답에서 노드 쪽 확장이 필요 없다고 알릴 때 | 확장이 스토리지 쪽에서 끝나는 경우다 |

---

## 6. StatefulSet과 volumeClaimTemplates

셋째 원리를 다루는 컨트롤러다. Deployment의 파드 템플릿에 PVC를 적으면 모든 복제본이 **같은 PVC**를 가리킨다. 한 노드에만 붙일 수 있는 RWO 볼륨이면 다른 노드에 놓인 복제본은 볼륨을 붙이지 못해 시작하지 못할 수 있고, 같은 노드에 놓인 복제본들은 한 볼륨을 함께 마운트해 같은 파일에 동시에 쓸 위험이 있다. 복제본마다 자기 데이터가 있어야 하는 데이터베이스에는 맞지 않는다. **StatefulSet**은 파드에 고정된 번호를 주고, `volumeClaimTemplates`로 번호마다 PVC를 만들어 그 짝을 유지하는 컨트롤러다. StatefulSet이 지키는 것은 복제본마다의 이름과 스토리지이고, PVC 사이의 데이터 복제나 리더 선출은 애플리케이션이 맡는다.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: db
spec:
  clusterIP: None
  selector:
    app: db
  ports:
  - port: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db
spec:
  serviceName: db
  replicas: 3
  selector:
    matchLabels:
      app: db
  template:
    metadata:
      labels:
        app: db
    spec:
      containers:
      - name: db
        image: example/db:1.0
        volumeMounts:
        - name: data
          mountPath: /var/lib/db
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: fast-ssd
      resources:
        requests:
          storage: 10Gi
```

### 6.1 세 가지 고정

| 고정되는 것 | 형태 | 왜 |
|:----------|:-----|:---|
| 이름 | `db-0`, `db-1`, `db-2`. 지워져도 같은 번호로 다시 만들어진다 | 복제본이 "나는 1번"임을 알아야 리더 선출과 복제 설정을 할 수 있다 |
| 스토리지 | PVC `data-db-0`, `data-db-1`, `data-db-2`(`<템플릿 이름>-<파드 이름>`) | 1번 파드가 다시 만들어져도 1번 데이터를 다시 받는다 |
| 네트워크 이름 | `db-0.db.<네임스페이스>.svc.cluster.local` | 파드 IP는 바뀌지만 이름은 남는다 |

네트워크 이름은 `serviceName`이 가리키는 **headless Service**(`clusterIP: None`)가 준다. 가상 IP 하나로 파드들을 감추는 Service와 달리, headless Service는 DNS 질의에 파드 IP들을 그대로 돌려주고 StatefulSet의 파드마다 `<파드>.<서비스>` 이름을 만든다. 기본으로는 Ready인 파드의 주소만 DNS에 올라가고, Service에 `publishNotReadyAddresses: true`를 적으면 준비 전의 파드도 올라간다. 복제본이 서로를 이름으로 찾아야 하는 데이터베이스 클러스터에 필요한 것이 이것이다. 이 Service는 StatefulSet이 만들어 주지 않으므로 따로 만든다. 위 이름은 클러스터 도메인이 `cluster.local`일 때의 것이다.

### 6.2 순서 보장

아래는 시작 번호가 0이고 업데이트의 병렬도를 따로 정하지 않은 기본 설정의 순서다.

| 동작 | 규칙 | 왜 |
|:-----|:-----|:---|
| 생성 | 0번부터 차례로. 앞 파드가 Running이고 Ready여야 다음을 만든다 | 앞 번호가 준비된 뒤에 다음 번호가 합류해야 하는 시스템을 위한 순서다 |
| 축소 | 큰 번호부터 역순으로. 한 파드를 내리기 전에 더 큰 번호의 파드가 모두 끝나야 한다 | 마지막에 들어온 복제본이 먼저 나간다 |
| 업데이트(RollingUpdate) | 큰 번호부터 하나씩. 바꾼 파드가 Running이고 Ready가 되어야 다음으로 간다 | 0번을 마지막에 바꾸므로 0번에 특별한 역할을 맡기는 시스템에서 그 역할이 가장 늦게 흔들린다 |

생성과 축소의 순서는 `podManagementPolicy: OrderedReady`(기본)의 규칙이고, 순서가 필요 없으면 `Parallel`로 한꺼번에 만들고 지운다. RollingUpdate에 `partition`을 주면 그 번호 이상인 파드만 새 템플릿으로 바뀌므로 일부 복제본에서만 새 버전을 시험할 수 있다. 복제본 3개에 `partition: 2`면 `db-2`만 바뀐다. 업데이트 전략 `OnDelete`는 템플릿이 바뀌어도 파드를 스스로 바꾸지 않고, 파드가 어떤 이유로든 지워져 다시 만들어질 때 새 템플릿을 쓴다. 어느 쪽이든 새 파드는 자기 번호의 PVC를 다시 마운트하므로 데이터는 그대로다. 역순 종료는 복제본 수를 줄이는 동작의 규칙이고, StatefulSet 오브젝트 자체를 지울 때는 파드가 내려가는 순서가 보장되지 않는다.

### 6.3 PVC 보존 정책

StatefulSet을 지우거나 줄여도 그것이 만든 PVC는 기본으로 **남는다.** 데이터를 지우는 것은 사람의 결정이라는 설계다. 기본 보존 정책에서는 PVC에 StatefulSet이나 파드를 소유자로 적지 않으므로 가비지 컬렉션이 PVC를 따라 지우지 않는다. 이 동작을 `persistentVolumeClaimRetentionPolicy`로 바꿀 수 있다.

```yaml
spec:
  persistentVolumeClaimRetentionPolicy:
    whenDeleted: Retain
    whenScaled: Delete
```

| 필드 | Retain(기본) | Delete | 왜 |
|:-----|:------------|:-------|:---|
| `whenScaled` | 복제본을 3개에서 1개로 줄여도 `data-db-1`, `data-db-2`가 남고, 다시 늘리면 그 데이터로 뜬다 | 줄어든 번호의 PVC를 지운다 | 다시 늘릴 때 그 데이터가 필요한지에 따라 정한다 |
| `whenDeleted` | StatefulSet을 지워도 PVC를 모두 남긴다 | StatefulSet과 함께 PVC를 지운다 | 다시 만들 수 있는 데이터인지에 따라 정한다 |

{{< callout type="info" >}}
파드 `db-1`을 지워도 같은 이름의 파드가 같은 `data-db-1`을 마운트해 돌아온다. 파드 삭제는 다시 시작에 가깝고 데이터는 건드리지 않는다. StatefulSet을 줄이거나 지울 때 PVC를 자동으로 지울지는 위 보존 정책이 정하고, PVC가 지워진 뒤 스토리지의 데이터를 남길지는 PV의 회수 정책(3.6)이 정한다. 번호는 0부터 시작하고, `.spec.ordinals.start`로 시작 번호를 바꿀 수 있다.
{{< /callout >}}

---

## 7. 볼륨을 다루는 기능

### 7.1 VolumeSnapshot

스냅샷을 지원하는 CSI 볼륨의 한 시점 사본을 만들고, 그 사본에서 새 PVC를 만든다. PV, PVC, StorageClass와 같은 삼각 구조다.

| 스냅샷 오브젝트 | 대응 | 뜻 | 왜 |
|:--------------|:-----|:---|:---|
| VolumeSnapshotContent | PV | 스토리지에 있는 스냅샷과 그 정보 | 스토리지 쪽의 실체를 클러스터 범위로 적는다 |
| VolumeSnapshot | PVC | 사용자의 스냅샷 요청 | 네임스페이스 안에서 요청한다 |
| VolumeSnapshotClass | StorageClass | 어느 드라이버로 어떻게 찍나, `deletionPolicy` | 스냅샷의 종류와 삭제 정책을 미리 정해 둔다 |

아래는 6절의 StatefulSet이 `fast-ssd`로 만든 10Gi PVC `data-db-0`을 찍고 복원하는 예다. `snapclass`는 같은 CSI 드라이버를 쓰는 VolumeSnapshotClass라고 가정한다. `fast-ssd`는 WaitForFirstConsumer이므로, `db-restore`의 볼륨은 그 PVC를 쓰는 파드가 스케줄링될 때 스냅샷에서 만들어진다.

```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: db-snapshot
spec:
  volumeSnapshotClassName: snapclass
  source:
    persistentVolumeClaimName: data-db-0
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: db-restore
spec:
  storageClassName: fast-ssd
  dataSource:
    name: db-snapshot
    kind: VolumeSnapshot
    apiGroup: snapshot.storage.k8s.io
  accessModes: ["ReadWriteOnce"]
  resources:
    requests:
      storage: 10Gi
```

세 오브젝트는 코어 API가 아니라 CRD다. 스냅샷 CRD와 스냅샷 컨트롤러(VolumeSnapshot을 보고 VolumeSnapshotContent를 만든다)가 클러스터에 따로 설치되어 있어야 하고, 드라이버 쪽에는 external-snapshotter 사이드카가 있어야 한다. 복원은 사용 준비가 끝난(`readyToUse`) 스냅샷에서 하고, 스냅샷의 `status.restoreSize`가 있으면 새 PVC는 그 크기 이상을 요청해야 한다. VolumeSnapshotClass의 `deletionPolicy`는 VolumeSnapshot을 지울 때의 동작을 정한다. `Delete`면 VolumeSnapshotContent와 실제 스냅샷을 함께 지우고, `Retain`이면 둘을 남긴다.

볼륨 스냅샷은 애플리케이션의 트랜잭션 상태까지 맞춰 주지 않는다. 실행 중에 찍은 스냅샷은 전원이 갑자기 꺼진 디스크처럼 복구 과정이 필요한 상태(**크래시 일관성**)일 수 있다. 애플리케이션 수준의 일관성을 얻으려면 그 애플리케이션의 쓰기와 버퍼 상태를 스냅샷 시점에 맞춰야 한다.

`dataSource`에 스냅샷 대신 같은 네임스페이스의 다른 PVC를 적으면, 복제를 지원하는 CSI 드라이버가 그 볼륨을 복제(clone)한 새 볼륨을 만든다. 원본과 같은 `volumeMode`를 쓰고 원본 이상의 용량을 요청해야 하며, 같은 드라이버라면 다른 StorageClass로도 복제할 수 있다.

### 7.2 볼륨 확장

PVC의 `resources.requests.storage`를 늘려 저장하면 확장이 시작된다. 조건과 순서가 있다.

| 조건과 단계 | 내용 | 왜 |
|:----------|:-----|:---|
| 조건 | PVC의 StorageClass에 `allowVolumeExpansion: true`가 있어야 한다 | 아니면 admission 컨트롤러 PersistentVolumeClaimResize가 크기 변경을 거절한다 |
| 조건 | 드라이버와 스토리지가 확장을 지원해야 한다 | API 서버는 이것을 검사하지 않으므로, 지원하지 않으면 요청은 저장되고 확장 단계에서 실패한다 |
| 조건 | 늘리기만 된다 | 파일 시스템과 장치를 데이터 손실 없이 줄이는 방법이 정해져 있지 않다 |
| 1단계 | external-resizer가 ControllerExpandVolume을 불러 스토리지 쪽 볼륨을 키운다 | 스토리지 관리 API의 일이다 |
| 2단계 | 노드 쪽 확장이 필요하면 볼륨을 쓰는 노드의 kubelet이 NodeExpandVolume을 불러 파일 시스템을 키운다. 이 단계를 기다리는 PVC에는 `FileSystemResizePending` 조건이 붙는다 | 파일 시스템은 그 볼륨이 붙은 노드에서만 키울 수 있다 |

드라이버가 온라인 확장을 지원하면 파드가 볼륨을 쓰는 동안 확장할 수 있다. 오프라인 확장만 지원하면 볼륨을 쓰는 파드를 내려 볼륨을 뗀 뒤에 1단계가 진행되고, 노드 쪽 확장도 필요하면 새 파드가 볼륨을 다시 마운트할 때 이루어진다. 확장이 실패하면 요청 크기를 실패한 값보다 작고 PVC의 `status.capacity`보다 큰 값으로 고쳐 다시 시도할 수 있다. 요청을 고치는 것이지 이미 늘어난 볼륨을 줄이는 동작은 아니다.

### 7.3 VolumeAttributesClass

용량이 아니라 **성능 같은 속성**을 바꾸는 장치다. StorageClass의 `parameters`는 볼륨을 만들 때 한 번 쓰이고 만든 뒤 바꿀 수 없다. VolumeAttributesClass는 IOPS나 처리량처럼 드라이버가 볼륨을 만든 뒤에도 바꿀 수 있는 속성을 묶은 클래스다. 클래스의 `parameters`도 만든 뒤 바꿀 수 없지만, PVC의 `volumeAttributesClassName`을 다른 클래스로 바꾸면 external-resizer가 드라이버의 ControllerModifyVolume을 불러 볼륨에 새 속성을 적용한다. 볼륨을 새로 만들거나 데이터를 옮기지 않고 성능 등급만 바꾸는 길이다. 드라이버가 ControllerModifyVolume을 지원해야 하고, 사용 중에 중단 없이 바뀌는지는 드라이버에 달렸다.

```yaml
apiVersion: storage.k8s.io/v1
kind: VolumeAttributesClass
metadata:
  name: silver
driverName: csi.example.com
parameters:
  iops: "3000"
  throughput: "125"
```

### 7.4 마운트 세부: fsGroup, subPath, mountPropagation

| 설정 | 하는 일 | 왜 필요한가 |
|:-----|:-------|:-----------|
| 파드의 `spec.securityContext.fsGroup` | 파드의 프로세스에 이 GID를 보조 그룹으로 더하고, 지원하는 볼륨의 파일 그룹을 이 GID로 바꾸며 디렉터리에 setgid를 건다 | root가 아닌 컨테이너가 볼륨에 쓸 수 있게 한다. 컨테이너 수준이 아니라 파드 수준의 필드다 |
| `fsGroupChangePolicy` | kubelet이 소유권을 직접 바꾸는 볼륨에서 `Always`(기본)는 마운트할 때마다 모든 파일을 바꾸고, `OnRootMismatch`는 볼륨 루트의 소유권과 권한이 다를 때만 바꾼다. CSI 드라이버가 그룹 설정을 맡는 볼륨이나 emptyDir, configMap, secret 같은 임시 볼륨에는 적용되지 않는다 | 파일이 많은 볼륨은 소유권 변경이 오래 걸려 파드 시작이 늦어진다 |
| `volumeMounts.subPath` | 볼륨의 하위 경로만 붙인다 | 볼륨 하나를 여러 컨테이너가 다른 디렉터리로 나눠 쓴다. subPath로 붙인 ConfigMap, Secret의 파일은 원본이 바뀌어도 갱신되지 않는다 |
| `subPathExpr` | 컨테이너의 환경 변수로 하위 경로를 만든다 | downward API로 파드 이름을 `POD_NAME` 환경 변수에 넣으면 `$(POD_NAME)`으로 파드마다 다른 디렉터리를 쓸 수 있다 |
| `mountPropagation` | `None`(기본), `HostToContainer`, `Bidirectional` | 마운트를 호스트와 컨테이너 사이에 전달할지 정한다. 컨테이너 안에서 볼륨을 마운트해 주는 CSI 노드 플러그인이 `Bidirectional`을 쓰고, 이것은 특권 컨테이너에서만 허용된다 |
| `readOnly` | 읽기 전용으로 마운트한다 | 쓸 필요가 없는 볼륨에 잘못 쓰는 것을 막는다. configMap, secret, downwardAPI, projected 볼륨은 이 설정과 상관없이 읽기 전용으로 마운트된다 |

### 7.5 여러 볼륨을 붙인 파드

```yaml
volumes:
- name: config
  configMap:
    name: web-config
- name: cache
  emptyDir:
    medium: Memory
    sizeLimit: 256Mi
- name: data
  persistentVolumeClaim:
    claimName: web-content
```

설정은 ConfigMap으로, 캐시는 tmpfs로, 데이터는 PVC로 붙인 파드다. 세 볼륨은 수명이 다르다. 설정 파일은 ConfigMap에서 오고, 캐시는 파드와 함께 사라지며, 영구 데이터는 PVC가 지워진 뒤 PV의 회수 정책에 따라 처리된다. 각 볼륨이 무엇과 함께 사라지는지가 첫째 원리의 질문이다.

---

## 8. 단계마다 결과가 남는 곳

볼륨 하나가 파드에 닿기까지의 단계는 저마다 다른 컨트롤러가 맡고, 결과는 맡은 쪽의 오브젝트와 이벤트에 남는다. 바인딩은 PVC와 PV의 관계이고, 배치는 파드와 노드의 관계이며, 붙이기는 볼륨과 노드의 관계라서 각 단계의 상태가 서로 다른 오브젝트에 남는다.

| 단계 | 맡는 쪽 | 결과가 남는 곳 | 왜 |
|:-----|:-------|:-------------|:---|
| 바인딩과 프로비저닝 | PV 컨트롤러, external-provisioner | PVC의 `status.phase`(Pending, Bound, Lost)와 PVC의 이벤트(`WaitForFirstConsumer`, `ExternalProvisioning`, `ProvisioningFailed`, `FailedBinding` 같은 이유) | 볼륨을 얻었는가는 클레임의 일이다 |
| 노드 고르기 | 스케줄러의 VolumeBinding, VolumeRestrictions 같은 플러그인 | 파드의 `PodScheduled` 조건과 `FailedScheduling` 이벤트 | PV의 노드 어피니티, RWOP, 영역의 남은 용량은 배치의 조건이다 |
| 붙이기 | attach/detach 컨트롤러, external-attacher | VolumeAttachment의 상태와 파드의 `FailedAttachVolume` 이벤트 | 붙이기는 볼륨과 노드의 관계다 |
| 마운트 | kubelet과 CSI 노드 플러그인 | 파드의 `FailedMount` 이벤트. 파드는 컨테이너를 만들지 못하고 기다린다 | 마운트는 그 노드 안의 일이다 |
| 드라이버 내부 | CSI 드라이버의 컨트롤러 파드와 노드 파드 | 드라이버 컨테이너의 로그. 오류의 요지는 사이드카를 거쳐 PVC 이벤트나 VolumeAttachment의 상태에도 전해진다 | 드라이버는 스토리지에 보낸 요청과 그 응답의 세부를 기록한다 |

단계의 순서는 바인딩 모드에 따라 다르다. Immediate에서는 PVC가 먼저 볼륨을 얻고 그 뒤에 파드가 노드를 고른다. WaitForFirstConsumer에서는 스케줄러의 노드 고르기와 볼륨 바인딩이 맞물려 일어나므로, PVC가 Pending인 동안에도 파드에 `FailedScheduling` 이벤트가 남을 수 있다. 어느 쪽이든 PVC가 Bound가 되었다고 끝이 아니어서, 파드의 배치, 볼륨 붙이기, 마운트는 각자의 조건을 따로 채워야 한다.

---

## 9. 데이터의 성격과 볼륨의 대응

세 원리를 합치면, 볼륨을 고르는 일은 데이터가 얼마나 오래 살아야 하는가(첫째), 누가 공급하고 누가 요청하는가(둘째), 어느 노드에서 써야 하는가(셋째)를 정하는 일이다.

| 데이터의 성격 | 맞는 볼륨 | 왜 |
|:------------|:---------|:---|
| 같은 파드의 컨테이너끼리 주고받는 임시 파일 | emptyDir | 파드와 함께 없어져도 된다 |
| 빠른 임시 캐시 | emptyDir + `medium: Memory` | 파일이 메모리 사용량으로 계산되고, `sizeLimit`으로 크기를 제한할 수 있다 |
| 노드의 파일과 장치 | hostPath(DaemonSet, `readOnly`) | 노드 자원 자체가 목적이다 |
| 노드 디스크의 성능이 필요한 데이터 | local PV + WaitForFirstConsumer | 노드 어피니티로 파드를 그 노드에 묶는다 |
| 파드 하나가 쓰는 영구 데이터 | StorageClass + PVC, 필요하면 RWOP | PVC로 파드와 따로 사는 저장 공간을 요청하고, RWOP를 쓰면 한 파드만 그 볼륨을 쓸 수 있다 |
| 복제본마다 다른 영구 데이터 | StatefulSet + volumeClaimTemplates | 번호마다 자기 PVC와 이름을 갖는다 |
| 여러 노드에서 동시에 읽고 쓰는 파일 | RWX를 지원하는 파일 스토리지 | 한 노드에만 붙일 수 있는 스토리지로는 여러 노드가 함께 쓸 수 없다 |
| 파드 수명의 큰 임시 공간 | generic ephemeral volume | 노드 디스크보다 크거나 다른 성능의 스토리지를 파드가 사는 동안만 쓴다 |
| 시점 사본 | VolumeSnapshot | 볼륨의 한 시점을 보존한다. 애플리케이션 수준의 일관성은 따로 맞춰야 한다 |

---

## 핵심 정리

| 개념 | 설명 | 왜 |
|:-----|:-----|:---|
| 볼륨 | 파드의 컨테이너들이 경로에 붙이는 스토리지 | 쓰기 계층은 컨테이너와 함께 사라진다 |
| emptyDir, hostPath, local | 파드 수명, 노드의 경로, 노드 어피니티가 있는 노드 디스크 PV | 데이터가 무엇과 함께 사라져도 되는가 |
| PV, PVC | 공급의 선언과 요구의 선언. 용량, 접근 모드, 클래스 같은 조건을 맞춰 1:1로 묶는다 | 관리자와 개발자의 관심사를 나눈다 |
| 접근 모드 | RWO는 노드 하나, RWX는 여러 노드, RWOP는 파드 하나 | 붙이기와 마운트는 노드에서 일어난다 |
| 회수 정책 | Retain은 PV와 데이터를 Released로 남겨 다시 쓰려면 따로 처리해야 하고, Delete는 백엔드 스토리지까지 지운다 | 클레임을 지워도 데이터를 지킬지 정한다 |
| StorageClass | 스토리지의 종류와 바인딩 시점을 정하고, 동적 프로비저닝에서는 클레임이 생길 때 PV를 만드는 템플릿이다. WaitForFirstConsumer면 파드의 노드를 고르면서 묶는다 | 영역에 묶인 볼륨과 스케줄링의 충돌을 피한다 |
| CSI | Controller(생성, 붙이기)와 Node(마운트) 서비스, 사이드카가 API와 드라이버를 잇는다 | 드라이버를 쿠버네티스 밖으로 뺀다 |
| StatefulSet | 번호 고정, 번호별 PVC, headless Service의 DNS 이름, 순서 보장 | 복제본마다 자기 데이터와 정체성을 갖는다 |
| 스냅샷, 확장, VolumeAttributesClass | 시점 복사, 늘리기만, 성능 속성 변경 | 복원할 시점을 만들거나 이미 있는 볼륨의 용량과 속성을 바꾸는 길이다 |

{{< callout type="info" >}}
**용어 정리**
- **Copy-on-Write 쓰기 계층**: 컨테이너가 고친 파일이 쌓이는 맨 위 레이어. 컨테이너와 함께 사라진다
- **emptyDir**: 파드 수명의 빈 디렉터리. `medium: Memory`면 tmpfs
- **hostPath, local**: 노드 경로 마운트, 노드 어피니티가 있는 노드 디스크 PV
- **PV (PersistentVolume)**: 클러스터 범위의 실제 스토리지 선언
- **PVC (PersistentVolumeClaim)**: 네임스페이스 범위의 스토리지 요청
- **claimRef, volumeName**: PV와 PVC의 양방향 참조. PV의 `claimRef`로 특정 PVC에 예약하고, PVC의 `volumeName`으로 쓸 PV를 지정한다
- **접근 모드**: RWO, ROX, RWX, RWOP
- **회수 정책**: Retain, Delete, Recycle(폐기 예정)
- **Released**: 클레임은 사라졌지만 `claimRef`가 남은 PV 상태
- **StorageClass, 프로비저너**: 스토리지 종류와 바인딩 시점을 정하는 클래스(동적 프로비저닝의 템플릿)와 볼륨을 만드는 드라이버
- **volumeBindingMode**: Immediate, WaitForFirstConsumer
- **CSI**: Identity, Controller, Node 서비스로 이루어진 스토리지 드라이버 표준
- **VolumeAttachment, CSIDriver, CSINode**: 붙이기 요청, 드라이버의 성질, 노드별 등록 정보
- **volumeClaimTemplates**: StatefulSet이 파드 번호마다 PVC를 만드는 템플릿
- **headless Service**: `clusterIP: None`. StatefulSet의 파드마다 DNS 이름을 만든다
- **persistentVolumeClaimRetentionPolicy**: StatefulSet을 지우거나 줄일 때 PVC를 어떻게 할지
- **VolumeSnapshot, VolumeAttributesClass**: 시점 복사, PVC가 바꿔 가리킬 수 있는 성능 속성의 클래스
- **generic ephemeral volume**: 파드가 소유하는 PVC. 파드와 함께 만들어지고 지워진다
{{< /callout >}}
