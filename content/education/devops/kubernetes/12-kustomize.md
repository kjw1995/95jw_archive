---
title: "12. Kustomize"
date: 2026-04-23
weight: 12
---

같은 애플리케이션을 개발, 스테이징, 운영에 올리면 매니페스트는 몇 군데만 다르다. 네임스페이스, 이미지 태그, 레플리카 수, 자원 요청 같은 것이다. Kustomize는 이 차이를 다루는 도구로, 원본 매니페스트에 차이를 얹어 새 매니페스트를 만든다. 원리는 셋이다.

첫째, **원본은 그대로 두고, 바꿀 것을 따로 적는다.** base의 매니페스트는 템플릿 문법이 없는 평범한 YAML이라 Kustomize 없이도 그대로 읽히고, base 디렉터리만 빌드해도 적용할 수 있는 공통 구성이 나온다. overlay는 base를 가리키고 그 환경이 base와 다른 점만 적는다. 그래서 overlay를 읽으면 그 환경의 차이가 보인다.

둘째, **빌드는 정해진 순서로 도는 파이프라인이다.** 한 kustomization 안에서는 리소스를 모으고, 제너레이터로 오브젝트를 만들고, 컴포넌트를 얹고, 트랜스포머로 고친다. 필드를 파일에 적은 순서와는 상관이 없다. 제너레이터가 만든 이름 뒤의 해시와 이름을 가리키는 참조는 맨 바깥 빌드의 끝에서 맞춘다. 결과는 평범한 YAML 한 덩어리라, 적용하기 전에 그대로 읽고 클러스터와 견줄 수 있다.

셋째, **Kustomize는 YAML을 만들 뿐, 적용하고 기록하고 정리하는 일은 하지 않는다.** 릴리스나 리비전 같은 기록이 없고, 빌드 결과에서 빠진 오브젝트를 클러스터에서 지우지도 않는다. 원본의 이력은 버전 관리가, 적용과 정리는 결과를 받아 적용하는 쪽이 맡는다.

---

## 1. Kustomize가 하는 일

```text
 base/            overlays/prod/
 (원본 YAML)      (차이만)
     │                │
     └───────┬────────┘
             ▼ 빌드
     평범한 YAML 한 덩어리
             │
             ▼ 적용하는 쪽
          클러스터
```

빌드는 base와 overlay의 매니페스트와 kustomization을 고쳐 쓰지 않고, 결과를 표준 출력으로 낸다. 그 결과를 클러스터에 보내는 것은 빌드와 다른 일이다.

| 방식 | 공통 부분을 고치면 | 환경의 차이는 | 왜 |
|:----|:--------------|:-----------|:---|
| 디렉터리 복제 | 환경 수만큼 고친다. 하나를 빠뜨리면 환경이 어긋난다 | 파일 전체를 견줘야 보인다 | 같은 내용이 환경 수만큼 있다 |
| 템플릿과 값 | 틀 하나를 고친다 | 값 파일에 있다 | 템플릿 문법이 든 틀은 값을 넣어 렌더링해야 매니페스트가 되고, 틀이 값으로 열어 둔 곳만 값으로 바꿀 수 있다 |
| 원본과 패치 (Kustomize) | base 하나를 고친다 | overlay에 있다 | base의 매니페스트는 템플릿 문법이 없는 YAML이고, 패치는 완성된 YAML에서 바꿀 필드를 직접 지정한다 |

첫째 원리다. Kustomize가 고치는 것은 YAML의 구조이므로 그 구조를 알아야 하는 변환이 있다. 어느 필드가 다른 오브젝트의 이름을 가리키는지, 목록의 원소를 무엇으로 구별하는지 같은 것이다. Kustomize는 내장 리소스의 구조를 알고 있어 이런 변환을 해 주지만, 커스텀 리소스는 모르는 구조라 이름 참조나 목록 병합 같은 일부 변환은 따로 알려 주어야 한다. `configurations` 필드에는 이름 참조나 이미지처럼 변환할 필드의 경로를, `openapi` 필드에는 목록을 합칠 때 쓸 스키마를 준다. 범위도 모르므로, 클러스터 범위의 커스텀 리소스라도 `namespace` 변환이 네임스페이스를 넣는다.

---

## 2. kustomization.yaml

```yaml
apiVersion:
  kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
- deployment.yaml
- service.yaml

configMapGenerator:
- name: web-config
  literals:
  - LOG_LEVEL=info

namespace: shop
namePrefix: dev-
images:
- name: web
  newTag: "1.4.2"
```

kustomization 파일은 디렉터리마다 하나이고, 이름은 `kustomization.yaml`, `kustomization.yml`, `Kustomization` 가운데 하나다. 디렉터리가 빌드의 단위이지만, 같은 디렉터리에 YAML 파일이 있다고 리소스로 모이지는 않는다. 리소스는 `resources`에 적은 파일과 디렉터리에서 모이고, 패치나 제너레이터가 읽는 파일은 그 필드에서 따로 읽는다.

```bash
kustomize build overlays/prod
```

`kustomize build`와 `kubectl kustomize`는 디렉터리를 빌드해 결과를 출력하고, `kubectl apply -k`는 빌드한 결과를 바로 적용한다.

| 묶음 | 필드 | 하는 일 | 왜 |
|:----|:----|:------|:---|
| 모으기 | `resources` | 파일, 디렉터리, 원격 저장소의 매니페스트를 읽는다 | 고칠 대상이 먼저 있어야 한다 |
| 만들기 | `configMapGenerator`, `secretGenerator`, `helmCharts` | 값과 파일, 차트에서 오브젝트를 만든다 | 만든 것도 뒤의 단계에서 고칠 수 있게 |
| 얹기 | `components` | 다른 디렉터리의 리소스, 제너레이터, 패치를 이 빌드 안에서 돌린다 | 여러 환경이 기능 묶음을 골라 쓴다 |
| 고치기 | `patches`, `namespace`, `namePrefix`, `nameSuffix`, `labels`, `commonAnnotations`, `replicas`, `images`, `replacements` | 모인 리소스를 바꾼다 | 원본은 그대로 두고 결과만 바꾼다 |
| 정렬 | `sortOptions` | 결과에 오브젝트가 나오는 순서를 정한다 | 다른 오브젝트가 기대기 쉬운 종류를 앞에 둔다. 오브젝트 하나하나의 의존을 계산하지는 않는다 |

---

## 3. 빌드 파이프라인

```text
resources     모으기
   │          (하위 디렉터리는
   │           따로 빌드한 결과)
   ▼
generators    ConfigMap, Secret
   │
   ▼
components    적은 순서대로 얹기
   │
   ▼
transformers  패치, 네임스페이스,
   │          이름, 레이블, 이미지
   ▼
맨 바깥 빌드의 끝에서만
해시, 이름 참조, 정렬
```

둘째 원리다. 한 kustomization은 위 순서로 돈다. 파일에 `namespace`를 `patches`보다 먼저 적어도 패치가 먼저 돌고, `patches` 안의 패치들과 `components` 안의 컴포넌트들은 목록에 적은 순서대로 돈다. 트랜스포머 단계 안의 순서도 정해져 있다.

| 순서 | 필드 | 하는 일 | 왜 이 자리인가 |
|:----|:----|:------|:-----------|
| 1 | `patches` | 고른 리소스의 필드를 바꾼다 | 이름과 네임스페이스가 바뀌기 전이라 원본의 이름으로 대상을 고를 수 있다 |
| 2 | `namespace` | 네임스페이스가 있는 리소스의 네임스페이스를 이 값으로 바꾼다. 원본에 적힌 값도 덮는다. 빌드에 Namespace 오브젝트가 있으면 그 이름도 이 값이 된다 | 앞에서 모으고 만들고 고친 리소스의 네임스페이스를 한 값으로 맞춘다 |
| 3 | `namePrefix`, `nameSuffix` | 이름 앞뒤에 붙인다. CustomResourceDefinition, APIService, Namespace는 빼고 | 같은 클러스터에서 환경끼리 이름이 겹치지 않게 |
| 4 | `labels`, `commonAnnotations` | 레이블과 어노테이션을 붙인다 | 모인 리소스 전부에 같은 표시를 |
| 5 | `replicas` | 이름으로 고른 워크로드의 개수 | 패치 없이 한 줄로 |
| 6 | `images` | 이미지의 이름, 태그, 다이제스트 | 패치 없이 한 줄로 |
| 7 | `replacements` | 한 필드의 값을 다른 필드로 옮긴다 | 앞의 변환이 끝난 값을 옮긴다. 접두사가 붙은 이름을 옮길 수 있다 |

맨 바깥 빌드의 끝에서는 세 가지를 한 번만 한다. 제너레이터가 만든 ConfigMap과 Secret의 이름 뒤에 이름과 데이터로 계산한 해시를 붙이고, 이름이 바뀐 오브젝트를 가리키는 필드 가운데 Kustomize가 이름 참조로 아는 필드를 새 이름으로 고치고, 결과를 정렬한다. 해시와 참조를 끝에서 맞추므로 그런 필드는 빌드 안의 어디에 있든 최종 이름을 갖게 된다. 환경 변수의 값처럼 일반 문자열에 적은 이름은 그대로 남는다. 빌드 밖에 있는 것, 예를 들어 다른 디렉터리의 빌드나 클러스터에 손으로 만든 오브젝트의 참조는 바뀌지 않는다.

정렬은 따로 정하지 않으면 종류의 순서를 따른다. Namespace와 CustomResourceDefinition처럼 다른 오브젝트가 기대기 쉬운 종류가 앞에, 웹훅 설정이 뒤에 오도록 종류마다 정해 둔 순서다. 웹훅 설정을 뒤에 두는 것은, 웹훅이 먼저 등록되면 그 웹훅을 처리할 서비스가 뜨기 전에 다른 오브젝트의 요청을 막을 수 있어서다. 오브젝트 하나하나의 의존을 계산하는 것도, 앞의 것이 준비될 때까지 기다리는 것도 아니다. `sortOptions`에서 `fifo`를 고르면 모인 순서 그대로 나온다. 정렬은 맨 바깥 빌드의 끝에서 하므로 맨 바깥 kustomization의 `sortOptions`만 쓰인다.

---

## 4. resources

```yaml
resources:
- deployment.yaml
- ../../base
- "https://git.example.com/org/\
  infra.git//web?ref=v1.4.0"
```

세 번째 항목은 한 줄에 다 들어가지 않아 큰따옴표 안에서 줄 끝의 `\`로 이었다. YAML의 큰따옴표 문자열에서 줄 끝의 `\`는 줄바꿈과 다음 줄의 앞쪽 공백을 없애므로, 두 줄은 주소 하나로 읽힌다. `\`는 원격 주소의 문법이 아니다.

| 적는 것 | 예 | 어떻게 읽나 | 왜 |
|:------|:--|:--------|:---|
| 파일 | `deployment.yaml` | 그 파일의 오브젝트들 | 가장 작은 단위다. 기본 설정에서는 이 kustomization의 디렉터리 안에 있어야 한다 |
| 디렉터리 | `../../base` | 그 디렉터리의 kustomization을 따로 빌드한 결과 | 디렉터리가 곧 모듈이다. base와 overlay도 이렇게 잇는다 |
| 원격 저장소 | 주소 뒤에 `//경로?ref=태그` | 저장소를 받아 그 경로를 빌드한 결과 | 여러 저장소가 공통 base를 나눠 쓴다 |
| 원격 파일 | 파일의 URL | 받은 파일의 오브젝트들 | 남이 배포한 매니페스트 하나를 그대로 |

디렉터리는 먼저 따로 빌드된다. 그 디렉터리의 `namespace`, `namePrefix`, 패치는 그 디렉터리의 리소스에만 적용되고, 결과가 부모에 합쳐진 뒤 부모의 변환이 전부에 다시 적용된다. 그래서 base의 `namePrefix: app-`와 overlay의 `namePrefix: prod-`가 겹치면 `prod-app-web`이 된다.

`resources`로 모을 때 API 그룹과 버전, 종류, 이름, 네임스페이스가 모두 같은 오브젝트가 두 곳에서 모이면 빌드가 실패한다. Kustomize는 겹친 것을 어느 한쪽으로 합치지 않는다. 같은 오브젝트를 바꾸려면 overlay에 같은 오브젝트를 다시 적는 것이 아니라 패치를 적는다.

원격 저장소의 `ref`에는 브랜치, 태그, 커밋을 적을 수 있다. `ref`가 없으면 기본 브랜치를 받는다. 기본 브랜치나 다른 브랜치처럼 가리키는 커밋이 바뀌는 참조를 쓰면, 받을 때마다 내용이 달라질 수 있어 원본의 같은 커밋을 다시 빌드해도 결과가 달라질 수 있다. 저장소를 받을 때는 git을 쓴다.

---

## 5. 이미지와 레플리카

### 5.1 images

```yaml
images:
- name: web
  newName: reg.example.com/shop/web
  newTag: "1.4.2"
```

| 필드 | 뜻 | 왜 |
|:----|:--|:---|
| `name` | 바꿀 이미지의 이름. 태그와 다이제스트를 뺀 부분 | 컨테이너의 `name`이 아니다. `image: web:1.0`이면 `web`이다 |
| `newName` | 이름(레지스트리와 경로)을 바꾼다 | base는 짧은 이름으로 두고 환경마다 레지스트리를 정한다 |
| `newTag` | 태그를 바꾼다 | 배포마다 바뀌는 값을 overlay 한 줄로 |
| `digest` | 다이제스트로 고정한다 | 태그는 다른 이미지를 가리키도록 옮겨질 수 있지만, 다이제스트는 내용 하나를 가리킨다 |

`name`은 태그와 다이제스트를 뺀 이미지의 이름과 견준다. `name: web`은 `web:1.0`과 `web@sha256:...`를 바꾸지만 `web-worker:1.0`은 바꾸지 않는다. Kustomize는 리소스의 종류와 상관없이 `containers`와 `initContainers`라는 이름의 목록에서 `image` 필드를 찾으므로, Deployment와 CronJob의 파드 템플릿, 같은 모양의 목록을 쓰는 커스텀 리소스가 함께 바뀐다. Kustomize가 이미지 필드로 모르는 자리에 이미지를 적은 커스텀 리소스는 그 자리를 따로 알려 주어야 한다.

### 5.2 태그를 커밋으로 바꾸기

```bash
kustomize edit set image \
  web=reg.example.com/shop/web:1.4.3
```

`kustomize edit set image`는 현재 디렉터리의 kustomization 파일에서 `name: web` 항목의 `newName`과 `newTag`를 고쳐 쓰고, 그 항목이 없으면 새로 더한다. 이미지를 빌드한 뒤 이 명령으로 overlay를 고쳐 버전 관리에 올리면, 배포할 이미지의 변경이 커밋 하나로 남는다. 셋째 원리의 모양이다. Kustomize에는 기록이 없으므로 무엇을 언제 바꿨는지는 버전 관리의 이력이 말하고, 되돌리는 일은 그 커밋을 되돌린 원본을 다시 빌드해 적용하는 것이 된다.

### 5.3 replicas

```yaml
replicas:
- name: web
  count: 5
```

`replicas`는 이름으로 고른 Deployment, ReplicaSet, StatefulSet, ReplicationController의 `spec.replicas`를 그 수로 쓴다. 이 네 종류 가운데 그 이름의 리소스가 없으면 빌드가 실패한다. HPA는 부하에 따라 워크로드의 `spec.replicas`를 바꾼다. 빌드 결과에도 이 필드가 있으면 결과를 적용할 때 HPA가 정한 개수가 매니페스트의 값으로 돌아갈 수 있다. 이 변환이 넣은 수든 base에 적힌 `replicas: 1`이든 같다. 처음부터 결과에 `spec.replicas`가 없으면 적용할 때 개수를 정하지 않는다. 지난번에 적용한 결과에 있던 이 필드를 빼면, 적용하는 쪽이 그 필드를 지우면서 개수가 기본값 1로 돌아갈 수 있다.

---

## 6. 패치

### 6.1 두 형식

| 구분 | 전략적 병합 패치 | JSON 6902 패치 | 왜 |
|:----|:-------------|:------------|:---|
| 모양 | 고칠 부분만 남긴 매니페스트 | `op`, `path`, `value`의 목록 | 앞의 것은 결과의 모양을 닮아 무엇이 바뀌는지 읽힌다 |
| 목록의 원소 | 병합 키로 찾는다. 컨테이너는 `name` | 위치(0부터 센 번호)로 찾는다 | 병합 키로 찾으면 원소의 순서가 바뀌어도 같은 원소를 고친다 |
| 병합 키가 없는 목록 | 통째로 바뀐다. `args`, `tolerations` 같은 것 | 위치로 고친다 | 병합 키는 리소스의 스키마가 정한다 |
| 지우기 | 값을 `null`로, 목록 원소는 `$patch: delete` | `op: remove` | 두 형식 모두 지우는 일을 명시해야 한다 |
| 대상 | 패치 안의 `apiVersion`, `kind`, 이름, 네임스페이스, 또는 `target` | `target`이 있어야 한다 | JSON 6902 문서에는 대상을 말할 자리가 없다 |
| 커스텀 리소스 | 스키마를 모르면 목록이 통째로 바뀐다 | 내장 리소스와 같다 | 목록의 병합 방식과 병합 키를 정의한 스키마를 `openapi` 필드로 주면 그 규칙으로 합친다 |

두 형식은 `patches` 필드 하나에 함께 적고, 어느 형식인지는 Kustomize가 패치의 내용을 보고 가린다. 패치는 파일(`path`)로 두거나 kustomization 안에 바로(`patch`) 적는다.

### 6.2 전략적 병합 패치

```yaml
# debug-off.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  template:
    spec:
      containers:
      - name: app
        resources:
          limits:
            memory: 256Mi
      - name: debug
        $patch: delete
```

이 예의 원본 Deployment `web`에는 `app`과 `debug` 두 컨테이너가 있다고 하자. `target`이 없으므로 패치에 적힌 `apiVersion`, `kind`, 이름, 네임스페이스가 대상을 정한다. `containers`는 `name`이 병합 키라 `app`을 이름으로 찾아 그 안의 `resources.limits`만 합치고, 패치에 적지 않은 필드는 그대로 둔다. `debug` 원소는 지운다. base에 컨테이너가 하나 더 끼어들어 순서가 바뀌어도 이 패치는 같은 컨테이너를 고친다.

### 6.3 JSON 6902 패치

```yaml
patches:
- target:
    kind: Deployment
    name: web
  patch: |-
    - op: test
      path: /spec/replicas
      value: 1
    - op: replace
      path: /spec/replicas
      value: 3
```

경로는 JSON 포인터다. 맵의 키를 `/`로 잇고, 목록의 원소는 0부터 센 위치로 적는다. 키 안에 `/`가 들어 있으면 JSON 포인터의 이스케이프 규칙으로 적는다.

| `op` | 하는 일 | 왜 |
|:----|:------|:---|
| `add` | 맵의 키면 만들거나 바꾸고, 목록의 위치면 그 자리에 끼워 넣는다. 위치에 `-`를 쓰면 끝에 붙인다 | 목록의 정해진 자리에 넣는 일은 이 형식만 할 수 있다 |
| `replace` | 값을 바꾼다. RFC 6902는 대상이 없으면 실패로 정하지만, Kustomize에서는 맵에 없는 키는 새로 만들고, 부모 경로가 없거나 목록의 위치가 범위를 벗어나면 실패한다 | 오타 난 키가 새 필드가 될 수 있으므로, 대상이 있는지는 `test`로 확인한다 |
| `remove` | 지운다. 경로가 없으면 실패한다 | 지울 것이 없다는 것은 원본이 기대와 다르다는 뜻이다 |
| `test` | 값이 같은지 본다. 다르면 그 패치 전체가 실패한다 | 위치로 찾는 패치가 엉뚱한 원소를 고치기 전에 멈춘다 |
| `move`, `copy` | 값을 다른 경로로 옮기거나 복사한다 | 같은 값을 두 번 적지 않게 |

위 예의 `test`는 원본의 `replicas`가 1일 때만 3으로 바꾼다. base가 바뀌어 다른 값이 되면 빌드가 실패하므로, 원본이 패치를 쓸 때의 가정과 달라졌다는 것이 빌드에서 드러난다. 다만 `test`는 `target`으로 고른 리소스에서만 돈다. 맞는 리소스가 없어 패치가 건너뛰어지면 `test`도 돌지 않는다(6.4절).

### 6.4 대상 고르기

```yaml
patches:
- path: probe.yaml
  target:
    kind: Deployment
    labelSelector: tier=front
```

| `target`의 필드 | 고르는 것 | 왜 |
|:-------------|:-------|:---|
| `group`, `version`, `kind` | API 종류 | `kind`만 적으면 그 종류 전부 |
| `name`, `namespace` | 이름과 네임스페이스. 정규식이고 전체가 맞아야 한다 | `web-.*`처럼 여럿을 한 번에 |
| `labelSelector`, `annotationSelector` | 레이블, 어노테이션 | 조건에 맞는 전부에 같은 패치를 |

`target`의 조건은 모두 맞아야 하고, 맞는 리소스 전부에 같은 패치가 적용된다. 맞는 리소스가 하나도 없으면 아무것도 고치지 않고 빌드는 그대로 성공한다. 이름과 네임스페이스 조건은 원본의 값과 패치가 도는 때의 값 가운데 어느 쪽에 맞아도 된다. 같은 kustomization의 접두사는 패치보다 뒤에 붙으므로 그때는 붙어 있지 않다. 그래서 overlay의 패치는 base의 이름 `web`으로 대상을 고를 수 있다.

`target` 없이 패치 안의 `apiVersion`, `kind`, 이름, 네임스페이스로 대상을 정한 전략적 병합 패치는 다르다. 리소스의 현재 식별자나 이전 식별자 가운데 하나가 맞는 리소스가 정확히 하나여야 하고, 없거나 여럿이면 빌드가 실패한다. 그래서 base의 원본 매니페스트에서 `metadata.name` 자체를 바꾸면, 이전 이름을 패치 안에 적은 overlay의 패치는 빌드가 실패해 드러나지만, 이전 이름을 `target`으로 고르던 패치는 맞는 대상이 없어 조용히 빠진다.

---

## 7. Base와 Overlay

### 7.1 구조

```text
k8s/
├── base/
│   ├── kustomization.yaml
│   ├── deployment.yaml
│   └── service.yaml
├── components/
│   └── cache/
│       ├── kustomization.yaml
│       └── cache.yaml
└── overlays/
    ├── dev/
    │   └── kustomization.yaml
    └── prod/
        ├── kustomization.yaml
        ├── pdb.yaml
        └── resources.yaml
```

그림은 7절에서 9절까지 이어지는 예에 쓰는 파일이다. base와 overlay는 Kustomize의 문법이 아니라 쓰는 방식의 이름이다. 둘 다 종류는 `Kustomization`이고, 다른 디렉터리를 `resources`로 읽는 쪽이 overlay, 읽히는 쪽이 base다. overlay가 다시 다른 overlay의 base가 될 수 있지만, 층마다 변환이 쌓이므로 결과의 어느 부분을 어느 층이 바꿨는지 찾기 어려워진다.

### 7.2 무엇을 어디에 두나

| 놓는 곳 | 담는 것 | 왜 |
|:------|:------|:---|
| base | 모든 환경에 있는 오브젝트와 공통 필드 | base에 특정 환경의 값이 들어가면 다른 환경이 그 값을 다시 바꿔야 한다. base가 붙인 이름 접두사는 overlay의 `namePrefix`로 걷어낼 수 없고, 그 위에 덧붙을 뿐이다 |
| overlay의 변환 필드 | 네임스페이스, 이름 접두사, 이미지, 개수 | 환경마다 값만 다른 것 |
| overlay의 패치 | 자원, 노드 선택, 환경 변수 | 값 하나가 아니라 필드의 모양이 다른 것 |
| overlay의 `resources` | 그 환경에만 있는 오브젝트 | 운영에만 있는 PodDisruptionBudget처럼 |
| component | 여러 환경이 골라 쓰는 기능 묶음 | 8절 |

### 7.3 Base

```yaml
# base/kustomization.yaml
apiVersion:
  kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- deployment.yaml
- service.yaml
configMapGenerator:
- name: web-config
  literals:
  - LOG_LEVEL=info
```

```yaml
# base/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: app
        image: web
        envFrom:
        - configMapRef:
            name: web-config
        resources:
          requests:
            cpu: 100m
            memory: 64Mi
```

`service.yaml`은 셀렉터가 `app: web`인 Service `web`이다. base에는 네임스페이스도 환경 이름도 없고, 이미지는 레지스트리와 태그가 없는 짧은 이름이다. 이 디렉터리만 빌드해도 그대로 적용할 수 있는 매니페스트가 나온다.

### 7.4 Production Overlay

```yaml
# overlays/prod/kustomization.yaml
apiVersion:
  kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- ../../base
- pdb.yaml
namespace: shop-prod
namePrefix: prod-
labels:
- pairs:
    env: prod
  includeTemplates: true
images:
- name: web
  newName: reg.example.com/shop/web
  newTag: "1.4.2"
replicas:
- name: web
  count: 5
configMapGenerator:
- name: web-config
  behavior: merge
  literals:
  - LOG_LEVEL=warn
patches:
- path: resources.yaml
```

```yaml
# overlays/prod/resources.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  template:
    spec:
      containers:
      - name: app
        resources:
          requests:
            cpu: 500m
            memory: 512Mi
          limits:
            memory: 512Mi
```

`pdb.yaml`은 셀렉터가 `app: web`인 PodDisruptionBudget `web`이다. 패치에 적은 이름 `web`은 base의 이름이다. 결과의 이름은 `prod-web`이지만, 패치는 접두사보다 먼저 돌고, `target` 없는 패치는 리소스의 현재 식별자나 이전 식별자 가운데 하나에 맞으면 되기 때문이다. `labels`는 `includeTemplates: true`라 레이블이 오브젝트와 파드 템플릿에 붙고, 셀렉터는 그대로 둔다. 이 단계에서 운영 환경이 base와 다른 점은 이 두 파일과 `pdb.yaml`에 담겨 있다.

### 7.5 labels와 셀렉터

| `labels`의 옵션 | 기본값 | 붙는 곳 | 왜 |
|:-------------|:-----|:------|:---|
| `pairs` | | 오브젝트의 `metadata.labels` | 붙일 레이블 |
| `includeTemplates` | `false` | 거기에 더해 파드 템플릿의 레이블 | 파드에도 붙어야 파드를 그 레이블로 고를 수 있다. 셀렉터는 건드리지 않는다 |
| `includeSelectors` | `false` | 오브젝트와 파드 템플릿의 레이블, 워크로드와 Service의 `spec.selector`. `includeTemplates`를 따로 켜지 않아도 템플릿에 붙는다 | 셀렉터에 넣으면 그 레이블이 오브젝트가 파드를 고르는 조건이 된다 |

`commonLabels` 필드는 `includeSelectors: true`처럼 셀렉터와 파드 템플릿에도 레이블을 넣는다.

{{< callout type="warning" >}}
**이미 있는 Deployment의 셀렉터에 레이블을 넣으면 적용이 거절되고, Service의 셀렉터에 넣으면 기존 파드가 대상에서 빠질 수 있다.** Deployment의 `spec.selector`는 만든 뒤 바꿀 수 없어 API 서버가 변경을 거절한다. Service의 `spec.selector`는 바뀌지만, 바뀌면 그때부터 새 레이블이 없는 파드를 고르지 않으므로, 새 조건에 맞는 파드가 하나도 없으면 트래픽을 보낼 곳이 없어진다. 셀렉터는 오브젝트가 파드를 고르는 조건이라, 레이블을 더하는 일과 고르는 조건을 바꾸는 일은 다르다.
{{< /callout >}}

---

## 8. Components

### 8.1 개념

```text
k8s/
├── base/
├── components/
│   ├── cache/
│   └── metrics/
└── overlays/
    ├── dev/      metrics
    ├── stage/    cache, metrics
    └── prod/     cache
```

| 문제 | overlay만으로 | component로 | 왜 |
|:----|:-----------|:----------|:---|
| 기능 둘을 환경 셋이 다르게 조합 | 기능의 리소스는 공통 디렉터리로 나눠 쓰지만, 부모의 리소스를 고치는 패치는 overlay마다 적는다 | 기능마다 component 하나, overlay는 고르기만 | `resources`로 여러 디렉터리를 합칠 수는 있지만, 그 디렉터리의 패치는 자기 안의 리소스만 고친다. component는 부모가 모은 리소스를 고치는 패치까지 기능 묶음에 담는다 |
| 기능을 하나 더할 때 | 쓰는 overlay마다 그 기능의 패치를 적는다 | component 하나를 더하고 필요한 overlay가 고른다 | 기능의 정의가 한 곳에 있다 |

Kustomize에는 조건문이 없다. 그 자리를 component가 맡는다. "캐시를 켠다"가 캐시 Deployment와 Service를 더하고 웹 컨테이너에 캐시 주소를 넣는 일의 묶음이라면, 그 묶음을 component 하나에 담고 overlay가 `components`에 적으면 켜지고 적지 않으면 꺼진다.

### 8.2 Component 정의

```yaml
# components/cache/kustomization.yaml
apiVersion:
  kustomize.config.k8s.io/v1alpha1
kind: Component
resources:
- cache.yaml
patches:
- patch: |-
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: web
    spec:
      template:
        spec:
          containers:
          - name: app
            env:
            - name: CACHE_HOST
              value: cache
```

`cache.yaml`에는 Deployment `cache`(컨테이너의 이미지는 `cache`)와 Service `cache`가 있다. 패치가 고치는 `web`은 이 component 안에 없다. component는 자기를 쓰는 kustomization이 모아 둔 리소스 위에서 돌기 때문이다. 웹 컨테이너에 넣는 주소는 글자 `cache`라서, 부모가 이름에 접두사를 붙이면 Service의 이름과 어긋난다. 그 값을 맞추는 일은 9.3절에서 다룬다.

### 8.3 Overlay에서 쓰기

```yaml
# overlays/prod/kustomization.yaml
components:
- ../../components/cache
```

| 다른 점 | 디렉터리를 `resources`로 | 디렉터리를 `components`로 | 왜 |
|:------|:-------------------|:--------------------|:---|
| 종류 | `Kustomization` | `Component` | 쓰는 자리가 다르므로 종류로 구별한다 |
| 빌드 | 따로 빌드된 결과가 합쳐진다 | 부모가 모은 리소스 위에서 돈다 | component의 패치는 자기가 만들지 않은 `web`을 고칠 수 있다. `resources`로 읽힌 디렉터리의 패치는 자기 안의 것만 고친다 |
| 순서 | 부모의 리소스 단계 | 부모의 리소스와 제너레이터 뒤, 부모의 트랜스포머 앞. 적은 순서대로 | component의 제너레이터는 부모가 만든 ConfigMap에 키를 더할 수 있고, 부모의 접두사와 레이블은 component가 더한 리소스에도 붙는다 |

---

## 9. Generators

### 9.1 ConfigMap과 Secret 만들기

```yaml
configMapGenerator:
- name: web-config
  literals:
  - LOG_LEVEL=info
- name: web-files
  files:
  - app.properties
  - web.conf=conf/prod.conf
- name: web-env
  envs:
  - web.env
secretGenerator:
- name: db-auth
  envs:
  - db.env
```

| 출처 | 만들어지는 키 | 왜 |
|:----|:----------|:---|
| `literals` | `키=값` 하나마다 키 하나 | 몇 개 안 되는 설정을 kustomization에 바로 |
| `files` | 파일 이름이 키, 내용이 값. `키=경로`로 키를 바꾼다 | 설정 파일을 통째로 |
| `envs` | 파일 안의 `키=값` 줄마다 키 하나 | 환경 변수 파일을 그대로 |
| `behavior: merge` | 이미 모인 같은 종류, 이름, 네임스페이스의 ConfigMap이나 Secret 하나에 키를 더하거나 덮는다. `replace`면 데이터를 통째로 바꾼다. 바꿀 대상이 없으면 빌드가 실패한다. `behavior`를 적지 않으면(`create`) 같은 것이 이미 있을 때 실패한다 | overlay가 base의 ConfigMap에서 값 하나만 바꿀 때 |

{{< callout type="warning" >}}
**Kustomize는 Secret을 만들 뿐 암호화하지 않는다.** `secretGenerator`가 만든 Secret의 `data`는 값을 base64로 인코딩한 것일 뿐이다. `literals`에 비밀을 적은 kustomization이나 `envs`, `files`가 읽는 파일을 저장소에 넣으면, 저장소를 읽을 수 있는 사람은 그 비밀도 읽는다.
{{< /callout >}}

### 9.2 해시 접미사

```yaml
# 빌드 결과의 일부
kind: ConfigMap
metadata:
  name: web-config-5k8h2mfd9c
---
kind: Deployment
spec:
  template:
    spec:
      containers:
      - envFrom:
        - configMapRef:
            name: web-config-5k8h2mfd9c
```

제너레이터가 만든 ConfigMap과 Secret의 이름 뒤에는 이름과 내용(`data` 같은 필드)으로 계산한 해시가 붙고, 그 이름을 가리키는 워크로드의 참조도 같은 이름으로 바뀐다. 값이 바뀌면 해시와 이름이 바뀌고, 파드 템플릿 안의 참조 이름도 달라지므로, 결과를 적용하면 새 ConfigMap이 만들어지고 Deployment의 롤아웃이 일어난다. 레이블과 어노테이션은 해시에 들어가지 않는다. 환경 변수로 읽은 ConfigMap은 파드를 다시 만들어야 새 값이 들어가는데, 그 다시 만들기를 이름의 변화로 일으키는 것이다.

| 옵션 | 뜻 | 왜 |
|:----|:--|:---|
| 해시 (기본) | 내용이 바뀌면 이름이 바뀐다 | 설정이 바뀌면 그 이름을 참조하는 파드 템플릿도 바뀌어 적용할 때 롤아웃이 일어나고, Deployment가 보관하는 이전 ReplicaSet은 이전 이름의 ConfigMap을 가리킨다 |
| `disableNameSuffixHash: true` | 이름을 고정한다 | 빌드 밖에서 그 이름으로 찾는 것이 있을 때. 내용이 바뀌어도 파드 템플릿이 그대로라 롤아웃이 일어나지 않는다 |
| `immutable: true` | 만든 뒤 데이터를 바꿀 수 없는 ConfigMap과 Secret으로 | 해시를 쓰면 내용이 바뀔 때마다 새 이름으로 새로 만들므로, 한 이름의 내용은 바뀔 일이 없다 |
| `generatorOptions` | 이 kustomization의 `configMapGenerator`와 `secretGenerator`에 공통으로 | 레이블, 어노테이션, 해시 끄기를 한 번에 |

셋째 원리가 여기서 드러난다. 내용이 바뀔 때마다 새 이름의 ConfigMap이 생기지만, 빌드 결과에는 이번 이름만 있고 이전 이름이 빠졌다는 표시는 없다. 그래서 결과를 그대로 적용하는 것만으로는 이전 ConfigMap이 지워지지 않는다. Deployment가 보관하는 이전 ReplicaSet은 이전 ConfigMap을 가리키고 있어 Deployment를 되돌릴 때 설정도 함께 돌아가게 해 준다. 보관 개수를 넘은 ReplicaSet은 정리되지만 그것이 가리키던 ConfigMap은 남으므로, 지우지 않는 한 계속 쌓인다.

### 9.3 replacements

```yaml
# overlays/prod/kustomization.yaml
replacements:
- source:
    kind: Service
    name: cache
  targets:
  - select:
      kind: Deployment
      name: web
    fieldPaths:
    - "spec.template.spec.\
      containers.[name=app].\
      env.[name=CACHE_HOST].value"
```

8.2절의 component는 캐시 주소를 글자 `cache`로 넣었다. 이 값은 이름을 가리키는 필드가 아니라 환경 변수의 값이라, `namePrefix: prod-`가 Service의 이름을 `prod-cache`로 바꿔도 따라가지 않는다. `replacements`는 Service `cache`의 `metadata.name`(`source.fieldPath`를 적지 않으면 이 필드)을 읽어 그 자리에 넣는다. 같은 kustomization에서 `replacements`는 접두사보다 뒤에 돌므로 들어가는 값은 `prod-cache`다. 해시는 맨 바깥 빌드의 끝에서 붙으므로, 제너레이터가 만든 ConfigMap의 이름을 이렇게 옮기면 해시가 없는 이름이 들어간다. 이 예에서 캐시 component를 빼면 값을 읽을 Service `cache`도 없어져, 이 `replacements` 항목이 값을 읽지 못하고 빌드가 실패한다. 캐시를 켜고 끄는 단위가 component 하나에서 component와 이 항목 둘로 늘어난 것이다.

| 필드 | 뜻 | 왜 |
|:----|:--|:---|
| `source` | 값을 가져올 리소스와 필드. 필드를 적지 않으면 `metadata.name` | 값을 읽을 리소스는 하나로 정해져야 하고, 읽는 값은 `replacements`가 도는 때의 값이다 |
| `targets[].select`, `reject` | 값을 넣을 리소스와 뺄 리소스 | 여러 리소스에 한 번에 |
| `fieldPaths` | 넣을 자리. 목록의 원소는 `[name=app]`처럼 키로 고른다 | 위치에 묶이지 않게 |
| `options.delimiter`, `index` | 값을 구분자로 잘라 그 조각만 바꾼다 | `host:port`에서 호스트만 |
| `options.create` | 자리가 없으면 만든다 | 원본에 없는 필드에도 넣을 수 있게 |

`replacements`는 원본에 치환을 위한 특별한 표시를 요구하지 않는다. 원본에 표시를 적어 두고 빌드가 그것을 채우는 방식은 원본을 Kustomize 없이는 완성되지 않는 YAML로 만들어 첫째 원리에 어긋난다. `replacements`는 원본을 평범한 YAML로 두고, 값을 읽을 필드와 그 값을 넣을 필드를 kustomization에 따로 적는다.

위 `fieldPaths`도 4절의 원격 주소처럼 큰따옴표 안에서 줄 끝의 `\`로 이었으므로, 세 줄은 점으로 이어진 경로 하나로 읽힌다.

---

## 10. 빌드하는 쪽과 적용하는 쪽

```text
 저장소 (base, overlay)
          │
          ▼ 빌드
   평범한 YAML 한 덩어리
          │
          ▼ 적용
       클러스터
```

| 일 | 맡는 쪽 | 왜 |
|:--|:------|:---|
| 원본과 그 이력 | 버전 관리 | Kustomize에는 릴리스나 리비전 같은 기록이 없다 |
| 빌드 | `kustomize`, `kubectl kustomize`와 `kubectl apply -k`, 저장소를 빌드하는 배포 도구 | 빌드하는 쪽마다 쓰는 Kustomize의 버전이 다를 수 있다 |
| 적용 | `kubectl apply -k`, 배포 도구 | 빌드 결과를 API 서버에 보낸다 |
| 정리 | 적용한 오브젝트의 목록이나 클러스터에 남긴 표시로 후보를 찾는 쪽 | 빌드 결과에는 빠진 것이 나오지 않는다 |

**빌드하는 쪽마다 묶인 Kustomize의 버전이 다를 수 있다.** kubectl과 저장소를 빌드하는 배포 도구는 각자 자기 안에 Kustomize를 묶어 두고 그것으로 빌드하며, 독립 실행 파일은 설치된 그 버전으로 빌드한다. 그래서 같은 디렉터리가 한쪽에서는 빌드되고 다른 쪽에서는 모르는 필드라며 실패하거나, 결과가 달라질 수 있다. 디렉터리의 뜻이 빌드하는 쪽의 Kustomize에 달려 있는 것이다.

**이번 빌드 결과만으로는 지울 대상을 알 수 없다.** 기본 `kubectl apply -k`는 이번 빌드 결과를 보낼 뿐이라, 지난번 결과에는 있고 이번 결과에는 없는 오브젝트(이전 이름의 ConfigMap, overlay에서 뺀 리소스)는 클러스터에 남는다. `kubectl delete -k`도 이번 빌드 결과에 든 오브젝트를 삭제 대상으로 삼으므로, 이전 빌드에서만 나온 ConfigMap은 지우지 않는다. 빠진 오브젝트를 지우는 정리(prune)는 적용한 오브젝트의 목록이나 클러스터에 남긴 표시와 정리 범위로 후보를 찾아 이번 결과와 견주는 일이다. 저장소의 빌드 결과와 클러스터를 견주는 배포 도구는 자기가 관리하는 오브젝트에 표시를 남겨 두고, 정리 기능이 켜져 있으면 결과에서 빠진 것을 지운다.

정리에는 대가가 있다. 이전 이름의 ConfigMap을 지우면 그것을 가리키던 이전 ReplicaSet으로 Deployment를 되돌렸을 때 파드가 설정을 찾지 못한다. 원본의 커밋을 되돌려 다시 빌드하고 적용하는 쪽은 사정이 다르다. 해시는 이름과 데이터로 정해지므로, 다시 빌드한 ConfigMap의 이름과 데이터가 이전과 같으면 같은 해시가 붙고, 결과를 적용하면 지워졌던 ConfigMap이 같은 이름으로 다시 만들어진다. 원격 base나 빌드하는 쪽의 Kustomize가 그사이 달라졌다면 같은 결과가 나온다는 보장은 없다.

{{< callout type="info" >}}
**Helm 차트와 함께 쓸 때.** `helmCharts` 필드는 빌드할 때 Helm으로 차트를 렌더링해 그 결과를 리소스로 들이고, 그 위에 패치와 변환을 얹는다. 이 필드는 빌드에서 Helm을 켜는 옵션과 helm 실행 파일이 있어야 동작한다. 차트에는 네임스페이스를 렌더링할 때 넘기고, 렌더링한 리소스는 `namespace` 변환이 건너뛴다. 렌더링만 하므로 Helm의 릴리스 기록은 생기지 않고, 차트의 훅도 정해진 시점에 도는 것이 아니라 평범한 리소스로 결과에 들어간다. 차트가 값으로 열어 두지 않은 곳도 패치로 고칠 수 있다.
{{< /callout >}}

---

## 11. 원리가 깨지는 구성

| 모양 | 생기는 일 | 왜 |
|:----|:--------|:---|
| overlay에 base의 파일을 통째로 복사 | 빌드가 겹친 오브젝트로 실패하거나, base를 고쳐도 그 환경에 가지 않는다 | 첫째 원리. overlay는 차이만 담는다 |
| base에 네임스페이스와 환경 이름 | 다른 환경이 그 값을 다시 바꿔야 하고, base가 붙인 접두사는 overlay의 `namePrefix`로 걷어낼 수 없다 | base는 환경을 몰라야 모든 환경이 같은 방향으로만 덧붙인다 |
| 이미 있는 Deployment와 Service의 셀렉터에 레이블 | Deployment는 적용이 거절되고, Service는 새 레이블이 없는 파드를 대상에서 뺀다 | 7.5절. 셀렉터는 파드를 고르는 조건이다 |
| 위치로 찾는 JSON 6902 패치만 씀 | base의 목록 순서가 바뀌면 다른 원소를 고친다 | 병합 키는 원소의 순서에 기대지 않고, `test`는 원본의 값이 달라졌을 때 패치를 멈춘다 |
| 제너레이터의 해시를 끔 | 설정을 바꿔도 롤아웃이 일어나지 않는다 | 9.2절. 파드 템플릿이 그대로다 |
| `ref` 없는 원격 base | 원격의 기본 브랜치가 움직이면 원본의 같은 커밋이 다르게 빌드될 수 있다 | 4절. 기본 브랜치는 가리키는 커밋이 바뀌는 참조다 |
| overlay 위에 overlay를 여러 층 | 결과의 어느 부분을 어느 층이 바꿨는지 찾기 어렵다 | 층마다 변환이 쌓인다. component는 여러 환경이 함께 쓰는 기능을 한곳에 묶는다 |
| 다른 오브젝트의 이름을 환경 변수나 인자에 글자로 적음 | 접두사와 해시가 붙어도 그 값은 따라가지 않는다 | Kustomize가 아는 이름 참조 필드만 바뀐다. `replacements`로 옮겨도 그 뒤에 붙는 해시는 따라가지 않는다(9.3절) |
| HPA가 맡은 워크로드에 개수를 적음 | 적용할 때 HPA가 정한 개수가 매니페스트의 값으로 돌아갈 수 있다 | 5.3절. 한 필드에 관리자가 둘이다 |

---

## 12. 한 번의 빌드를 따라가기

7절의 운영 overlay에 8.3절의 component와 9.3절의 `replacements`를 더한 것을 빌드하면 다음 순서로 결과가 만들어진다.

| 단계 | 결과 | 왜 |
|:----|:----|:---|
| base를 따로 빌드 | Deployment `web`, Service `web`, ConfigMap `web-config`(`LOG_LEVEL=info`) | base도 하나의 kustomization이다. 해시는 이 단계에서 붙지 않는다 |
| overlay의 `resources` | 위 셋에 PodDisruptionBudget `web` | 종류가 다르면 이름이 같아도 다른 오브젝트다 |
| overlay의 제너레이터 | `web-config`의 `LOG_LEVEL`이 `warn` | `behavior: merge`가 이미 모인 같은 이름의 ConfigMap을 고친다 |
| component `cache` | Deployment `cache`, Service `cache`가 더해지고 `web`에 `CACHE_HOST=cache` | 부모가 모은 리소스 위에서 돈다 |
| 패치 | `web`의 자원 요청과 상한 | 원본의 이름으로 고른다 |
| `namespace` | 모두 `shop-prod` | 이 예의 오브젝트는 모두 네임스페이스가 있는 종류다 |
| `namePrefix` | `prod-web`, `prod-cache`, `prod-web-config` | component가 더한 것에도 붙는다 |
| `labels` | `env: prod`가 오브젝트와 파드 템플릿에 | `includeTemplates`는 셀렉터를 바꾸지 않아, 웹 리소스의 셀렉터는 `app: web`으로 남는다 |
| `replicas`, `images` | Deployment `prod-web`의 `spec.replicas`가 5, `app` 컨테이너의 이미지가 `reg.example.com/shop/web:1.4.2` | `cache` 이미지는 이름이 달라 그대로다 |
| `replacements` | `CACHE_HOST`가 `prod-cache` | 접두사가 붙은 뒤의 이름을 옮긴다 |
| 해시와 이름 참조 | `prod-web-config-<해시>`, `envFrom`도 같은 이름 | 맨 바깥 빌드의 끝에서 한 번 맞춘다 |
| 정렬 | ConfigMap, Service, Deployment, PodDisruptionBudget 순 | 종류마다 정해 둔 순서 |

이 빌드에서 원본의 파일은 하나도 바뀌지 않았다. 결과를 적용한 뒤 운영 overlay의 `LOG_LEVEL=warn`을 다른 값으로 바꿔 다시 빌드하면 해시가 달라진 새 ConfigMap과 그것을 가리키는 새 파드 템플릿이 나오고, 이전 ConfigMap은 적용하는 쪽이 지우기 전까지 클러스터에 남는다. 세 원리가 이 표 한 장에 다 있다.

## 핵심 정리

| 개념 | 핵심 | 왜 |
|:-----|:-----|:---|
| Kustomize | 원본 YAML에 차이를 얹어 새 YAML을 만든다 | base의 매니페스트는 템플릿 문법이 없는 평범한 YAML이다 |
| 빌드 순서 | 모으기, 만들기, 컴포넌트, 트랜스포머. 해시와 이름 참조와 정렬은 맨 바깥 빌드의 끝에서 | 필드를 적은 순서와 상관없다 |
| base / overlay | 공통 / 환경의 차이 | 문법이 아니라 쓰는 방식이다 |
| `resources`의 디렉터리 | 따로 빌드한 결과를 합친다 | 그 디렉터리의 변환은 자기 리소스에만 |
| 패치 | 목록의 원소를 전략적 병합은 스키마의 병합 키로, JSON 6902는 위치로 찾는다 | 병합 키가 없는 목록은 통째로 바뀐다 |
| 패치 대상 | 원본의 이름이나 패치가 도는 때의 이름 | 같은 kustomization의 접두사는 패치보다 뒤에 붙는다 |
| `labels` | 셀렉터에 넣을지를 고른다 | 셀렉터는 파드를 고르는 조건이다 |
| component | 부모가 모은 리소스 위에서 도는 기능 묶음 | 조건문의 자리 |
| 제너레이터 | ConfigMap과 Secret을 만들고 이름 뒤에 이름과 데이터로 계산한 해시 | 설정이 바뀌면 참조하는 파드 템플릿이 바뀌어, 적용할 때 롤아웃이 일어난다 |
| `replacements` | 한 필드의 값을 다른 필드로 | 원본에 자리 표시를 남기지 않는다 |
| 빌드하는 쪽 | 저마다 묶은 Kustomize | 같은 디렉터리가 다르게 빌드될 수 있다 |
| 기록과 정리 | 버전 관리와 적용하는 쪽 | Kustomize에는 릴리스가 없고, 빌드 결과에는 빠진 것이 나오지 않는다 |

{{< callout type="info" >}}
**용어 정리**
- **kustomization**: 디렉터리마다 하나 있는 빌드 선언. `kustomization.yaml`
- **base**: 다른 kustomization이 `resources`로 읽는 공통 디렉터리
- **overlay**: base를 읽고 환경의 차이를 얹는 디렉터리
- **트랜스포머**: 모인 리소스를 고치는 단계. `patches`, `namespace`, `labels`, `images`
- **제너레이터**: 값과 파일, 차트에서 리소스를 만드는 단계
- **component**: `kind: Component`. 부모가 모은 리소스 위에서 도는 리소스, 제너레이터, 패치의 묶음
- **전략적 병합 패치**: 고칠 부분만 남긴 매니페스트. 목록은 병합 키로 합친다
- **JSON 6902 패치**: `op`, `path`, `value`로 적는 패치. 목록은 위치로 찾는다
- **이름 참조**: 다른 오브젝트의 이름을 가리키는 필드 가운데 Kustomize가 아는 것. 이름이 바뀌면 함께 고친다
- **해시 접미사**: 제너레이터가 만든 ConfigMap과 Secret의 이름 뒤에 붙는, 이름과 데이터로 계산한 해시
- **replacements**: 한 필드의 값을 다른 필드에 넣는 변환
- **정리 (prune)**: 지난번에 적용했지만 이번 결과에서 빠진 오브젝트를 지우는 일
{{< /callout >}}
