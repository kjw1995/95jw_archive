---
title: "Chapter 11. 컬렉션 프레임웍 (Collections Framework)"
date: 2026-01-06
weight: 11
---

컬렉션을 쓰다 보면 세 질문을 만난다. `for-each`로 돌면서 요소를 지우면 왜 `ConcurrentModificationException`이 나는가. 길이를 바꿀 수 없는 배열을 `ArrayList`는 어떻게 "늘어나는 배열"로 보이게 하는가. `equals()`를 재정의하면 `hashCode()`도 재정의해야 한다는 규칙은 `HashMap` 안에서 정확히 무엇 때문인가. 세 질문의 답은 모두 컬렉션 클래스의 **안쪽 구조**에 있다. 그래서 이 장은 API 목록보다 구조를 먼저 본다. 원리는 셋이다. 첫째, **자료구조는 "어떤 연산을 자주 하는가"에 대한 답이다.** 자바의 컬렉션은 배열, 연결 리스트, 해시 테이블, 트리라는 대표적인 물리 구조 위에 서 있고, 클래스 선택은 자주 하는 연산의 비용을 보는 일이다. 둘째, **약속은 인터페이스로 하고 구현은 바꿀 수 있게 둔다.** 인터페이스로 약속하고 구현을 숨기는 원리를 가장 크게 적용한 사례가 이 프레임웍이다. 셋째, **같음과 순서는 누가 정하는가.** `equals()`와 `hashCode()`가 해시 구조를 움직이고, `Comparable`과 `Comparator`가 정렬 구조를 움직인다. 이 셋을 잡으면 "중복 제거는 `HashSet`, 정렬은 `TreeSet`" 같은 선택 규칙이 암기가 아니라 결과가 된다.

---

## 1. 컬렉션 프레임웍: 약속과 구현의 분리

### 1.1 왜 프레임웍인가

JDK 1.0에도 데이터를 담는 클래스는 있었다. `Vector`, `Stack`, `Hashtable`이 그것인데, 이들을 한데 묶는 공통 타입이 없었다. 메서드 이름이 제각각이었고(순회만 `Enumeration`으로 공유했다), 담는 자료구조를 바꾸면 그것을 쓰는 코드를 전부 고쳐야 했다. JDK 1.2(1998년)가 이것을 정리했다. **"데이터 그룹을 다루는 방법"을 인터페이스로 표준화**하고, 기존 클래스들을 그 인터페이스에 맞춰 고치고, 새 구현 클래스를 그 아래에 채웠다. 그것이 컬렉션 프레임웍이다.

```text
 Collection ─┬─ List   순서 O, 중복 O
             ├─ Set    중복 X
             └─ Queue  꺼내는 순서
 Map ────────── 키-값 쌍, 키 중복 X
```

프레임웍이 인터페이스 계층으로 시작하는 이유가 둘째 원리다. 코드는 `List`라는 약속에만 의존하고, 그 약속을 배열로 지킬지 연결 리스트로 지킬지는 구현이 정한다. 그래서 변수는 인터페이스 타입으로 선언한다.

```java
List<String> names = new ArrayList<>();
// 약속은 List, 구현은 ArrayList
names = new LinkedList<>();
// 구현을 바꿔도 쓰는 코드는 그대로
```

`ArrayList<String> names = new ArrayList<>()`로 선언하면 나중에 구현을 바꿀 때 선언부와 매개변수 타입까지 전부 따라 바뀐다. 인터페이스로 선언하는 습관은 취향이 아니라 프레임웍이 만들어진 목적을 따르는 것이다.

### 1.2 핵심 인터페이스

| 인터페이스 | 약속 | 대표 구현 | 왜 따로 있나 |
|:-----------|:-----|:----------|:-------------|
| `List` | 위치(인덱스)가 있는 순서를 지키고, 중복을 허용한다 | `ArrayList`, `LinkedList` | 순서와 위치가 의미를 갖는 데이터가 있다. 목록, 로그 |
| `Set` | 같은 요소를 두 번 담지 않는다. 순서는 약속하지 않는다 | `HashSet`, `LinkedHashSet`, `TreeSet` | 같은 것을 두 번 세지 않는 것이 핵심인 문제가 있다. 태그, 방문 여부 |
| `Queue` | 한쪽으로 넣고 정해진 순서로 꺼낸다 | `ArrayDeque`, `LinkedList`, `PriorityQueue` | 들어온 순서나 급한 순서로 처리하는 대기열이 있다 |
| `Deque` | 양쪽 끝에서 넣고 뺀다. 스택과 큐를 겸한다 | `ArrayDeque`, `LinkedList` | 스택과 큐는 양 끝 연산의 특수한 경우라 하나로 묶인다 |
| `Map` | 키로 값을 찾는다. 키는 중복될 수 없다 | `HashMap`, `LinkedHashMap`, `TreeMap` | 다루는 것이 요소가 아니라 쌍이라 `Collection`의 약속이 맞지 않는다 |

`Map`이 `Collection`의 자손이 아닌 것은 실수가 아니다. `Collection`의 약속은 `add(요소)`, `contains(요소)`처럼 요소 하나를 다루는데, `Map`이 다루는 것은 키와 값의 쌍이라 그 약속이 맞지 않는다. 대신 `Map`은 `keySet()`, `values()`, `entrySet()`으로 자신을 `Collection`의 모습으로 **보여 준다.** 키는 중복이 없으니 `Set`이고, 값은 중복될 수 있으니 `Collection`이며, 키와 값의 쌍은 `Map`의 중첩 인터페이스인 `Map.Entry`로 나타낸다. 이 셋은 복사본이 아니라 `Map`을 들여다보는 뷰라서, 변경할 수 있는 `Map`이라면 뷰에서 요소를 지울 때 `Map`의 해당 항목도 지워진다. 뷰에 요소를 추가하는 것은 안 된다.

전체 계층을 대표 타입만 간추리면 이렇다. `LinkedList`가 `List`와 `Deque` 양쪽에 나오는 것은 둘을 다 구현해서이고, 1.0의 `Vector`, `Stack`, `Hashtable`도 프레임웍 안에 들어와 있다.

```text
Iterable
  └── Collection
        ├── List
        │     ├── ArrayList
        │     ├── LinkedList
        │     └── Vector
        │           └── Stack
        ├── Set
        │     ├── HashSet
        │     │     └── LinkedHashSet
        │     └── TreeSet
        └── Queue
              ├── PriorityQueue
              └── Deque
                    ├── ArrayDeque
                    └── LinkedList

Map
  ├── HashMap
  │     └── LinkedHashMap
  ├── TreeMap
  └── Hashtable
        └── Properties
```

그림에서 뺀 층도 있다. `TreeSet`과 `TreeMap` 위에는 정렬 순서와 범위 검색을 약속하는 `SortedSet`·`NavigableSet`, `SortedMap`·`NavigableMap`이 있고, Java 21은 순회 순서가 정해진 컬렉션을 묶는 `SequencedCollection`, `SequencedSet`, `SequencedMap`을 더했다.

`Collection`이 약속하는 메서드는 이름만 봐도 뜻이 통한다.

| 메서드 | 약속 | 왜 |
|:-------|:-----|:---|
| `add(e)`, `addAll(c)` | 요소를 넣는다. 넣었으면 `true` | `Set`은 중복이면 넣지 않으니 결과를 알려야 한다 |
| `remove(o)`, `removeAll(c)`, `retainAll(c)` | 지운다. `retainAll`은 `c`에 있는 것만 남긴다 | 차집합과 교집합이 이 둘로 된다(8.3절) |
| `contains(o)`, `containsAll(c)` | 들어 있는가. `containsAll`은 전부 들어 있는가 | 같음의 기준과 비용은 구조가 정한다. `contains(o)` 한 번에 `ArrayList`는 `equals()`로 앞에서부터 O(n), `HashSet`은 평균 O(1), `TreeSet`은 비교로 O(log n) |
| `size()`, `isEmpty()`, `clear()` | 개수, 비었는가, 전부 지운다 | `isEmpty()`는 `size() == 0`보다 뜻이 분명하다 |
| `iterator()` | 순회할 `Iterator`를 준다(5절) | 구조마다 다른 순회 방법을 하나로 숨긴다 |
| `toArray()`, `stream()` | 배열로, 스트림으로 | 배열 API와 스트림으로 넘기는 다리 |

넣고 빼는 메서드는 선택 연산이라, 바꿀 수 없는 컬렉션은 `UnsupportedOperationException`을 던진다(6.1절). `Map`은 `put(k, v)`, `get(k)`, `remove(k)`, `containsKey(k)`, `containsValue(v)`에 Java 8이 더한 `getOrDefault`, `putIfAbsent`, `computeIfAbsent`, `merge`가 핵심이다(8.4절).

### 1.3 네 가지 물리 구조

인터페이스가 약속이라면 구현은 물리 구조다. 자바 컬렉션의 구현은 대표적인 물리 구조 넷 위에 서 있고(`LinkedHashMap`처럼 둘을 겹친 것도 있다), 어느 것인지를 알면 그 클래스의 장단점은 외울 필요가 없다. 첫째 원리다.

| 구조 | 위치로 접근 | 검색 | 넣고 빼기 | 순서 | 왜 |
|:-----|:-----------|:-----|:---------|:-----|:---|
| 배열 | O(1) | O(n). 앞에서부터 비교 | 끝은 상각 O(1), 중간은 O(n) | 넣은 위치 순서 | 연속된 칸이라 주소 계산으로 바로 가지만, 빈자리를 만들려면 밀어야 한다 |
| 연결 리스트 | O(n) | O(n) | 자리를 알면 O(1), 자리를 찾는 데 O(n) | 넣은 위치 순서 | 노드가 흩어져 있어 참조를 따라가야 하지만, 참조만 바꾸면 끼워진다 |
| 해시 테이블 | 없음 | 키로 평균 O(1) | 평균 O(1) | 없음 | 해시코드로 칸 번호를 계산한다. 그 계산이 순서를 없앤다 |
| 트리 | 없음 | 키로 O(log n) | O(log n) | 정렬 순서 | 한쪽 서브트리를 버리며 내려가고, 순서가 구조에 남는다 |

배열의 "상각 O(1)"은 가끔 드는 배열 교체 비용을 전체 횟수로 나눠 보면 한 번에 상수라는 뜻이다(2.1절). 해시의 O(1)은 해시코드가 고르게 흩어질 때의 평균이다(8.2절).

| 물리 구조 | 클래스 | 왜 그 구조인가 |
|:----------|:-------|:---------------|
| 배열 | `ArrayList`, `ArrayDeque`, `Vector`, `Stack`, `PriorityQueue`(배열에 담은 힙) | 인덱스 접근과 연속 메모리의 캐시 효율 |
| 연결 리스트 | `LinkedList` | 양 끝 삽입·삭제와 순회 중 끼워 넣기 |
| 해시 테이블 | `HashMap`, `HashSet`, `Hashtable`, `Properties`. 연결 리스트를 겹친 `LinkedHashMap`, `LinkedHashSet` | 키로 찾는 검색을 평균 O(1)로 |
| 트리 | `TreeMap`, `TreeSet` | 정렬 순서와 범위 검색 |

"조회가 많으면 `ArrayList`, 중복을 없애려면 `HashSet`, 정렬된 채로 두려면 `TreeSet`" 같은 규칙은 전부 이 두 표에서 나온다. 이제 구조를 하나씩 안에서 본다.

---

## 2. ArrayList: 교체되는 배열

### 2.1 안에는 배열 하나와 개수 하나

배열은 힙의 연속된 블록이라 한번 만들면 길이를 바꿀 수 없다. `ArrayList`는 그 배열을 안에 감추고, 실제로 채운 개수를 따로 센다.

```text
ArrayList (size=3, capacity=5)
elementData
┌───┬───┬───┬────┬────┐
│ A │ B │ C │null│null│
└───┴───┴───┴────┴────┘
  0   1   2   3    4
```

`size()`가 돌려주는 것은 배열의 길이가 아니라 채운 개수다. 배열 길이(용량)가 개수보다 크게 잡혀 있어서 끝에 하나 더 넣는 일은 그냥 칸 하나를 채우는 것이고, 용량이 꽉 찼을 때만 **더 큰 배열을 새로 만들어 복사**한다. 길이가 늘어나는 것이 아니라 배열이 교체되는 것이다. 얼마나 키울지는 명세가 정하지 않았고, 하나씩 넣을 때 OpenJDK는 1.5배씩 키운다. 기본 생성자로 만든 빈 `ArrayList`는 길이 0인 배열을 공유하다가 첫 `add()`에서 10칸을 잡고, 하나씩 계속 넣으면 15, 22, 33으로 늘어난다. 첫 요소가 들어올 때까지 배열을 만들지 않으면 끝내 비어 있는 리스트는 배열 메모리를 쓰지 않는다. 1.0의 `Vector`는 증가분을 따로 주지 않으면 두 배씩 늘린다.

```java
List<String> list = new ArrayList<>();
// 첫 add()에서 용량 10
List<String> big =
    new ArrayList<>(10_000);
// 처음부터 10,000

list.add("Java");
list.add("Python");
list.add(1, "Kotlin");    // 끼워 넣기
list.get(0);              // "Java"
list.set(0, "Java 21");
list.indexOf("Python");   // 2. equals()
list.contains("C++");     // false
list.remove(0);           // 인덱스로
list.remove("C++");       // 객체로
```

`get(i)`는 배열 인덱스 접근 그대로이고, `indexOf()`와 `contains()`는 앞에서부터 `equals()`로 하나씩 비교한다. `remove(Object)`도 `equals()`가 참인 첫 요소를 지운다. 개수를 미리 알면 초기 용량을 주는 것이 좋다. 백만 개를 하나씩 넣으면 OpenJDK에서는 첫 10칸을 잡은 뒤로도 배열을 스물아홉 번 바꾸며 그때마다 지금까지의 요소를 복사하는데, 처음부터 백만으로 잡으면 한 번도 교체하지 않는다. `trimToSize()`는 반대로 남는 칸을 잘라 낸다.

### 2.2 중간에 넣으면 뒤가 밀린다

```text
add(2, X)  size=4
[A][B][C][D][ ]
       └──┴──▶ 한 칸씩 뒤로 복사
[A][B][ ][C][D]
[A][B][X][C][D]
```

배열은 연속된 칸이므로 중간에 넣으려면 그 뒤를 전부 한 칸씩 밀어야 한다. `System.arraycopy()`가 그 일을 하고, 중간에서 지울 때는 반대로 당긴다. 비용이 뒤에 남은 개수에 비례하므로, 앞쪽에 넣고 빼는 일이 잦은 리스트에는 배열이 맞지 않는다. 다만 이 복사가 연결 리스트의 노드 걷기보다 대개 싸다는 것을 3절에서 다시 본다.

`List<Integer>`에서는 `remove()`가 두 개라는 점도 알아 둘 만하다. `remove(int index)`와 `remove(Object o)`가 있어서, `list.remove(1)`은 인덱스 1을 지우고 값 1을 지우려면 `list.remove(Integer.valueOf(1))`로 써야 한다. 컴파일러는 오버로딩 후보를 고를 때 박싱 없이 맞는 메서드부터 찾기 때문이다. `1`은 `int`라 `remove(int)`가 먼저 맞고, `Integer` 인자는 그대로 `Object` 자리에 들어가므로 `remove(Object)`가 맞는다.

---

## 3. LinkedList: 참조로 이어진 노드

### 3.1 노드는 흩어져 있고 참조로 이어진다

```text
 null ◀─ [A] ◀─▶ [B] ◀─▶ [C] ─▶ null
          ▲               ▲
        first           last

노드 하나 = 값 + prev 참조 + next 참조
```

```java
class Node<E> {
    // LinkedList 안의 실제 구조
    E item;
    Node<E> next;
    Node<E> prev;
}
```

배열이 연속된 칸이라면 연결 리스트는 흩어진 노드다. 각 노드가 다음 노드와 이전 노드의 주소를 들고 있어서, 자바의 `LinkedList`는 양쪽으로 오갈 수 있는 **더블 링크드 리스트**다. 연속될 필요가 없으니 크기 제한도 배열 교체도 없고, 중간에 넣고 빼는 것은 이웃 노드의 참조 몇 개를 바꾸는 일이다.

```text
삭제 (B)
 [A] ◀─▶ [B] ◀─▶ [C]
 [A] ◀───────────▶ [C]
 A.next = C, C.prev = A

삽입 (X)
 [A] ◀─▶ [C]
 [A] ◀─▶ [X] ◀─▶ [C]
 A.next, C.prev가 X를 가리킨다
```

### 3.2 그런데 그 위치까지 가는 비용

참조를 바꾸는 것은 O(1)이지만, **바꿀 위치까지 가는 것**은 그렇지 않다. 배열은 `[i]`로 바로 가지만 노드에는 번호가 없어서 끝에서부터 하나씩 따라가야 한다. `LinkedList`의 문서대로 `get(i)`는 `i`에 가까운 쪽 끝에서 걷기 시작한다. 절반으로 줄여도 평균 n/4번의 참조 추적이고, 그 노드들은 메모리 여기저기에 흩어져 있어 CPU 캐시의 도움도 받기 어렵다. 흔히 보는 비교표는 "중간 추가·삭제는 `LinkedList`가 빠르다"고 하지만, 그 표는 위치를 이미 알 때의 비용, 곧 참조를 바꾸는 비용만 센 것이다. 인덱스로 시키면 실제로 일어나는 일은 이렇다.

| 작업 | `ArrayList` | `LinkedList` | 왜 |
|:-----|:------------|:-------------|:---|
| 끝에 `add(x)` | 칸 하나 채우기. 가끔 배열 교체 | 노드 하나 만들어 `last` 뒤에 잇기 | 둘 다 O(1)이다(`ArrayList`는 상각). `LinkedList`는 요소마다 노드 객체를 하나 더 만든다 |
| 임의 위치 `get(i)` | `[i]` 한 번 | 가까운 끝에서 평균 n/4개 노드를 걷는다 | 배열은 주소를 계산하고, 노드에는 번호가 없다 |
| 중간에 `add(i, x)` | 뒤쪽을 `arraycopy`로 한 칸 민다 | 중간까지 걸어간 뒤 참조를 바꾼다 | 둘 다 O(n)이다. 연속 메모리 복사가 흩어진 노드 걷기보다 대개 빠르다 |
| 맨 앞 `add(0, x)`, `remove(0)` | 전체를 한 칸 밀거나 당긴다 | 걷지 않고 `first` 쪽 참조만 바꾼다 | 양 끝은 걷지 않아도 되는 자리다. 여기서는 `LinkedList`가 O(1)이다 |

중간 삽입은 둘 다 O(n)인데도 대개 `ArrayList`가 빠르다. `arraycopy`는 연속된 메모리를 한 덩어리로 옮기므로 캐시와 하드웨어의 블록 복사를 그대로 쓰지만, `LinkedList`는 흩어진 노드를 하나씩 따라가며 지금 노드에서 다음 주소를 읽어야 다음 걸음을 뗄 수 있기 때문이다. `LinkedList`가 이기는 것은 **양 끝**이다. `first`와 `last`를 들고 있으니 앞뒤에 넣고 빼는 것은 걷지 않아도 된다. 그런데 그 용도라면 4절의 `ArrayDeque`가 맞다. JDK 문서도 큐로 쓸 때 `LinkedList`보다 빠를 것이라고 적어 두었고, 노드 객체를 만들지 않아 메모리도 적게 쓴다. 메모리 차이는 노드에서 나온다. `ArrayList`는 요소마다 참조 하나에 여유 칸이 조금 붙지만, `LinkedList`는 요소마다 객체 헤더와 참조 셋(값, 앞, 뒤)을 가진 노드 객체를 만든다. 64비트 HotSpot에서 압축 참조를 쓰는 흔한 설정이라면 참조는 4바이트, 노드 하나는 24바이트다.

그래서 현실의 선택 규칙은 그 비교표보다 단순하다. **리스트는 `ArrayList`로 시작하고**, `LinkedList`는 `ListIterator`로 순회하면서 그 자리에 넣고 빼는 특수한 경우(5.3절)에만 고려한다.

---

## 4. Stack, Queue, Deque

### 4.1 Stack은 왜 쓰지 말라고 하나

스택은 마지막에 넣은 것을 먼저 꺼내는(LIFO) 구조다. 메서드 호출 스택, 괄호 짝 검사, 실행 취소가 전부 이것이다.

```text
push(1) → push(2) → push(3)
  ┌───┐
  │ 3 │ ← top. pop()하면 3
  ├───┤
  │ 2 │
  ├───┤
  │ 1 │
  └───┘
```

`java.util.Stack` 클래스가 있지만 JDK 문서 자체가 "더 완전하고 일관된 LIFO 연산은 `Deque`가 제공한다"며 `Deque`를 먼저 쓰라고 적어 두었다. 구조를 보면 까닭이 보인다. `Stack`은 JDK 1.0의 `Vector`를 **상속**했다. `Vector`는 대부분의 메서드가 `synchronized`라 한 스레드만 써도 잠금 비용이 들고(`StringBuffer`와 같은 사정), 상속했으니 `stack.get(0)`처럼 바닥을 직접 들여다보는 메서드가 다 열려 있어 LIFO라는 약속을 깰 수 있다. 상속은 "A는 B다"가 성립할 때만 쓰고 나머지는 포함으로 푸는 것이 원칙인데, 스택은 벡터가 아니다. 1.0 시절의 설계가 호환성 때문에 그대로 남아 있는 것이다.

```java
Deque<String> stack =
    new ArrayDeque<>();
stack.push("A");
stack.push("B");
stack.push("C");
stack.peek();   // "C". 보기만
stack.pop();    // "C". 꺼내기
stack.pop();    // "B"
```

### 4.2 Queue: 두 벌의 메서드

큐는 넣은 것을 정해진 순서로 꺼내는 구조이고, 대부분은 먼저 넣은 것을 먼저 꺼낸다(FIFO). 인쇄 대기열, 요청 처리 순서, 너비 우선 탐색이 이것이다. 급한 것부터 꺼내는 큐는 4.4절에서 본다.

```text
offer(1) → offer(2) → offer(3)
 입구 → [1][2][3] → 출구
        poll()하면 1
```

| 하는 일 | 실패하면 예외 | 실패하면 특별한 값 | 왜 둘 다 있나 |
|:--------|:-------------|:------------------|:--------------|
| 넣기 | `add(e)` | `offer(e)` → `false` | 용량이 정해진 큐에서 꽉 찬 것은 흔한 상태다 |
| 꺼내기 | `remove()` | `poll()` → `null` | 빈 큐는 오류가 아니라 흔한 상태다 |
| 보기 | `element()` | `peek()` → `null` | 꺼내지 않고 다음 차례만 확인할 때가 있다 |

같은 일을 하는 메서드가 두 벌인 이유는 큐의 쓰임 때문이다. 큐가 비는 것은 오류가 아니라 흔한 상태라서, 매번 `try-catch`를 쓰는 대신 `null`을 돌려받는 쪽이 자연스럽다. 반대로 비어 있으면 안 되는 상황에서는 예외가 맞다. 실패를 반환값으로 알릴지 예외로 알릴지를 큐는 호출자가 고르게 두었다. `offer()`의 `false`는 용량 때문에 못 넣었다는 뜻이고, 넣을 수 없는 요소(`null` 등)에는 `offer()`도 예외를 던진다.

```java
Queue<String> queue =
    new ArrayDeque<>();
queue.offer("A");
queue.offer("B");
queue.peek();    // "A"
queue.poll();    // "A"
queue.poll();    // "B"
queue.poll();    // null. 비었다
queue.remove();
// NoSuchElementException
```

### 4.3 Deque와 ArrayDeque

`Deque`는 양쪽 끝에서 넣고 빼는 큐다. 앞에서만 빼면 큐, 넣은 쪽에서 빼면 스택이므로 둘을 겸한다.

| 연산 | `Deque` 메서드 | 큐로 쓸 때 | 스택으로 쓸 때 | 왜 |
|:-----|:---------------|:-----------|:---------------|:---|
| 뒤에 넣기 | `offerLast(e)` / `addLast(e)` | `offer(e)` / `add(e)` | | 큐의 입구는 뒤다 |
| 앞에 넣기 | `offerFirst(e)` / `addFirst(e)` | | `push(e)` = `addFirst(e)` | 스택은 넣은 쪽에서 빼므로 앞이 top이다 |
| 앞에서 빼기 | `pollFirst()` / `removeFirst()` | `poll()` / `remove()` | `pop()` = `removeFirst()` | 큐의 출구이자 스택의 top. 비었을 때 `pop()`은 예외다 |
| 앞 보기 | `peekFirst()` | `peek()` | `peek()` | 둘 다 앞이 다음 차례다 |
| 뒤에서 빼기, 보기 | `pollLast()`, `peekLast()` | | | 양쪽 끝이 다 열려 있다는 것이 `Deque`의 정의다 |

`ArrayDeque`는 배열을 **원형으로** 쓴다. 머리와 꼬리 인덱스를 따로 두고 배열 끝에 닿으면 처음으로 감아서, 앞에서 빼도 나머지를 당길 필요가 없다. 그래서 양 끝 작업이 `LinkedList`처럼 O(1)(배열이 찰 때의 교체를 나눠 센 상각 비용)이면서 노드 객체를 만들지 않는다. 요소마다 노드 객체를 만드는 `LinkedList`와 달리 참조 하나에 여유 칸이 조금 붙을 뿐이라 메모리도 훨씬 적게 쓴다. `null`을 넣을 수 없다는 제약이 있는데, `Deque` 문서가 밝힌 이유는 `poll()`과 `peek()`가 "비었다"는 뜻으로 `null`을 쓰기 때문이다. `null`을 요소로 허용하면 그 신호가 모호해진다.

### 4.4 PriorityQueue: 넣은 순서가 아니라 우선순위

```java
PriorityQueue<Integer> pq =
    new PriorityQueue<>();
pq.offer(3);
pq.offer(1);
pq.offer(2);
System.out.println(pq);
// [1, 3, 2]. 정렬된 것이 아니다
pq.poll();   // 1
pq.poll();   // 2
pq.poll();   // 3
```

```text
PriorityQueue 내부 (힙)
       1
     /   \
    3     2
배열: [1, 3, 2]
```

`PriorityQueue`는 배열로 표현한 **힙**이다. 부모가 자식보다 크지 않다는 규칙만 지키므로 배열 전체가 정렬되어 있지는 않고, 가장 작은 것이 항상 맨 앞에 있다는 것만 보장한다. 그래서 `toString()`과 반복자의 순서는 약속이 없지만(위 출력은 OpenJDK에서 이 입력이 만드는 배열 그대로다) `poll()`은 항상 가장 작은 것을 준다. 맨 앞을 꺼내는 `poll()`과 넣는 `offer()`가 O(log n)이라(넣을 때 가끔 배열 확장이 붙는다), 전체를 정렬하지 않고 "다음으로 급한 것"만 계속 꺼내는 작업(작업 스케줄링, 다익스트라 알고리즘)에 맞는다. 순서는 요소의 `Comparable` 또는 생성자에 넘긴 `Comparator`가 정하고(7절), 비교할 수 없는 `null`은 넣을 수 없다. 여기서 힙은 자료구조의 이름이고, 객체가 사는 JVM의 힙 메모리와는 이름만 같다.

---

## 5. Iterator: 순회를 표준화하고 변경을 감지한다

### 5.1 왜 Iterator인가

배열은 인덱스로 돌고, 연결 리스트는 `next`를 따라가고, 해시 테이블은 칸을 차례로 훑는다. 구조마다 순회 방법이 다른데 그것을 쓰는 코드가 구조를 알아야 한다면 1절의 약속이 깨진다. `Iterator`는 "다음 것이 있는가, 다음 것을 달라"는 두 질문으로 순회를 표준화한 인터페이스이고, 각 컬렉션이 자기 구조에 맞는 구현을 `iterator()`로 돌려준다.

```java
List<String> list = new ArrayList<>(
    List.of("A", "B", "C"));

Iterator<String> it = list.iterator();
while (it.hasNext()) {
    String s = it.next();
    System.out.println(s);
}

for (String s : list) {
    // 컴파일러가 위 코드로 바꾼다
    System.out.println(s);
}
```

`for-each`는 이 코드의 줄임이다. `Iterable`을 구현한 모든 것이 `for-each`에 들어갈 수 있고, `Collection`이 `Iterable`의 자손이라 모든 컬렉션이 그렇다. 프레임웍 이전의 1.0에는 `Vector.elements()`, `Hashtable.keys()`가 돌려주는 `Enumeration`이 같은 일을 했다. `hasMoreElements()`와 `nextElement()`로 돌지만 순회 중에 지우는 메서드가 없어서, 지금은 그 시절 API를 다룰 때만 만난다. `Map`은 `Iterable`이 아니므로 직접은 안 되고, 1.2절의 뷰를 통해 돈다.

```java
Map<String, Integer> map =
    new HashMap<>();
map.put("Java", 1);
map.put("Python", 2);

for (String key : map.keySet()) {
    Integer v = map.get(key);
    // 키마다 해시 검색 한 번 더
    System.out.println(key + "=" + v);
}
for (Map.Entry<String, Integer> e
        : map.entrySet()) {
    String k = e.getKey();
    Integer v = e.getValue();
    // 키와 값을 한 번에
    System.out.println(k + "=" + v);
}
map.forEach((k, v) ->
    System.out.println(k + "=" + v));
// Java 8
```

키와 값이 둘 다 필요하면 `entrySet()`이다. `keySet()`으로 돌면서 `get()`을 부르면 키마다 해시 검색을 한 번씩 더 하게 된다.

### 5.2 fail-fast: 순회 중 변경을 감지한다

```text
순회 중 list.remove(x)
iterator()     mod 5, expected 5
list.remove()  mod 6, expected 5
it.next()      5 != 6 → CME

Iterator로 지우기
iterator()     mod 5, expected 5
it.next()      5 == 5 → 통과
it.remove()    mod 6, expected 6
```

`ArrayList`, `HashMap`, `TreeMap` 같은 `java.util`의 일반 컬렉션은 구조가 바뀔 때마다(넣기, 빼기) `modCount`라는 정수를 하나 올린다. 기존 요소를 `set()`으로 바꾸는 것은 구조 변경이 아니라서 세지 않는다. `Iterator`는 만들어질 때 그 값을 `expected`로 기억해 두고, `next()`를 부를 때마다 지금 값과 비교한다. 다르면 누군가 순회 도중에 컬렉션을 바꿨다는 뜻이므로 `ConcurrentModificationException`을 던진다. `for-each` 안에서 `list.remove()`를 부르면 이 예외가 나는 이유다. `Iterator`가 위치를 기억하는 기준이 흔들렸는데 계속 돌면 요소를 건너뛰거나 두 번 읽을 수 있으니, 잘못된 결과를 내느니 빨리 실패(fail-fast)하는 쪽을 택했다.

세 경우를 각각 `[a, b, c]`에서 시작해 보면 이렇다.

```java
List<String> list = new ArrayList<>(
    List.of("a", "b", "c"));
for (String s : list) {
    if (s.equals("a")) list.remove(s);
}
// ConcurrentModificationException
```

```java
List<String> list = new ArrayList<>(
    List.of("a", "b", "c"));
for (String s : list) {
    if (s.equals("b")) list.remove(s);
}
// 예외가 없다. 결과 [a, c]
// "c"는 검사를 받지 못했다
```

```java
List<String> list = new ArrayList<>(
    List.of("a", "b", "c"));
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    if (it.next().equals("b")) {
        it.remove();   // 올바른 방법
    }
}
list.removeIf(s -> s.equals("c"));
// Java 8. 더 짧다. 결과 [a]
```

두 번째 반복문이 예외 없이 끝나는 것이 오히려 위험하다. `ArrayList`에서 뒤에서 두 번째 요소를 지우면 개수가 하나 줄어 `hasNext()`가 곧바로 `false`가 되고, 마지막 요소는 검사도 받지 않은 채 반복이 끝난다. 예외가 나는지 안 나는지가 지우는 위치에 따라 달라지므로, 규칙은 "반복 중 변경은 `Iterator.remove()`나 `removeIf()`로"다. `it.remove()`는 컬렉션을 바꾼 뒤 자기가 기억한 값도 같이 맞추므로 안전하다. 이 검사는 버그를 일찍 드러내려는 최선의 노력일 뿐, 예외가 반드시 난다는 보장이 아니다. 여러 스레드가 동시에 바꾸는 경우는 이 검사로 막을 수 없고, 동기화나 `java.util.concurrent`의 컬렉션이 필요하다.

### 5.3 ListIterator

`List`에서만 얻을 수 있는 `ListIterator`는 양방향으로 움직이고, 지금 위치에서 바꾸거나 끼워 넣을 수 있다.

```java
List<String> list = new LinkedList<>(
    List.of("A", "B", "C"));
ListIterator<String> li =
    list.listIterator();
while (li.hasNext()) {
    String s = li.next();
    if (s.equals("B")) {
        li.set("b");    // 읽은 것 교체
        li.add("B2");   // 뒤에 끼우기
    }
}
// [A, b, B2, C]
while (li.hasPrevious()) {
    System.out.print(li.previous());
    // C, B2, b, A 순서로 거꾸로
}
```

3.2절에서 미뤄 둔 `LinkedList`의 강점이 여기 있다. 순회하면서 그 자리에 넣고 빼면 위치를 다시 찾을 필요가 없어 진짜 O(1)이고, 리스트가 아무리 길어도 끼워 넣기 한 번의 비용은 늘지 않는다. 같은 코드를 `ArrayList`로 돌리면 끼울 때마다 뒤쪽을 민다.

---

## 6. Arrays와 Collections: 도구 상자

### 6.1 배열과 컬렉션 사이

`Arrays`는 배열의 정렬, 검색, 비교, 채우기, 복사를 맡는 `static` 메서드 모음이다. 여기서 볼 것은 배열과 컬렉션을 오가는 방법인데, 비슷해 보이는 넷이 서로 다르다.

```java
Integer[] arr = {1, 2, 3};

List<Integer> view = Arrays.asList(arr);
// 배열을 감싼 뷰
view.set(0, 10);   // arr[0]도 10이 된다
view.add(4);
// UnsupportedOperationException
//   크기가 고정된 뷰다

List<Integer> imm = List.of(1, 2, 3);
// Java 9. 바꿀 수 없다
imm.set(0, 10);
// UnsupportedOperationException
imm.contains(null);
// NullPointerException
//   null 자체를 거부한다

List<Integer> copy =
    new ArrayList<>(Arrays.asList(arr));
// 독립된 복사본
List<Integer> copy2 = List.copyOf(view);
// Java 10. 불변 복사본
```

| 만드는 방법 | 원본과의 관계 | 크기 변경 | 요소 변경 | `null` | 왜 |
|:------------|:-------------|:---------|:---------|:-------|:---|
| `Arrays.asList(arr)` | 배열의 뷰 | 불가 | 가능. 배열에 반영 | 허용 | 복사 없이 배열을 `List` 자리에 넘기려고 |
| `List.of(...)` | 원본 없음 | 불가 | 불가 | 거부 | 고정된 목록을 짧게 만들고 바뀌지 않게 하려고 |
| `List.copyOf(c)` | 복사본. 이미 불변이면 그대로 돌려줄 수 있다 | 불가 | 불가 | 거부 | 원본이 나중에 바뀌어도 영향받지 않는다 |
| `new ArrayList<>(c)` | 복사본 | 가능 | 가능 | 허용 | 마음껏 고칠 독립된 리스트 |
| `Collections.unmodifiableList(l)` | `l`의 읽기 전용 뷰 | 불가 | 불가. `l`이 바뀌면 같이 보인다 | `l`을 따른다 | 복사 비용 없이 읽기 전용으로 내주려고 |

`Arrays.asList()`가 뷰인 이유는 복사 비용 없이 배열을 `List`가 필요한 자리에 넘기려는 것이다. 가변 인자 `T...`의 `T`는 기본형이 될 수 없어서, `int[]`를 넘기면 그 배열 자체가 요소 하나인 `List<int[]>`가 되는 함정이 있다. `List.of()` 계열이 `null`을 거부하는 것은 설계 결정이다. 이 팩터리를 들인 JEP 269는 `null`을 막으면 특수한 경우가 줄고 내부 표현을 더 조밀하게 만들 수 있다는 점을 이유로 들었다. OpenJDK에서 `List.of()`와 `List.copyOf()`가 만든 리스트는 `contains(null)`에도 `NullPointerException`을 던진다. `Collections.unmodifiableList()`는 복사가 아니라 뷰라서, 원본을 들고 있는 쪽이 바꾸면 읽기 전용이라던 리스트의 내용이 바뀐다. 원본과 끊긴 불변 리스트가 필요하면 `List.copyOf()`다. 어느 방법이든 복사되는 것은 참조뿐이고, 요소 객체 자체는 공유된다.

### 6.2 Collections 유틸리티

`Collections`는 `Arrays`의 컬렉션판이다. `Math`처럼 전부 `static`이고 인스턴스를 만들 수 없다. 이름이 비슷한 `Collection`은 인터페이스이고, 끝에 s가 붙은 `Collections`가 이 도구 클래스다.

```java
List<Integer> list = new ArrayList<>(
    List.of(3, 1, 4, 1, 5));

Collections.sort(list);
// [1, 1, 3, 4, 5]
Collections.binarySearch(list, 4);
// 3. 정렬된 상태에서만 쓴다
Collections.max(list);          // 5
Collections.min(list);          // 1
Collections.frequency(list, 1); // 2
Collections.sort(list,
    Collections.reverseOrder());
// [5, 4, 3, 1, 1]
Collections.shuffle(list);
Collections.reverse(list);
```

`Collections.sort(list)`는 안에서 `list.sort(null)`을 부르고, OpenJDK의 `ArrayList`는 자기 배열을 `Arrays.sort()`에 넘긴다. 리스트 정렬과 객체 배열 정렬은 **안정 정렬**을 약속한다(OpenJDK의 구현은 팀 정렬이다). 그 의미는 7절에서 본다. `binarySearch()`는 정렬된 리스트를 전제로 매번 절반을 버리므로, 정렬되지 않은 리스트에 쓰면 결과가 정의되지 않는다.

동기화 래퍼와 타입 검사 래퍼도 여기 있다.

```java
List<String> sync = Collections
    .synchronizedList(
        new ArrayList<>());
Map<String, Integer> syncMap =
    Collections.synchronizedMap(
        new HashMap<>());

List<String> checked = Collections
    .checkedList(new ArrayList<>(),
                 String.class);
```

`synchronizedList()`는 메서드를 부를 때마다 잠금을 거는 뷰를 돌려준다. `Vector`와 같은 방식이라 같은 한계가 있다. 메서드 하나하나는 안전하지만 "있는지 확인하고 넣기"처럼 두 메서드를 잇는 순간 틈이 생기고, 순회할 때는 문서에 적힌 대로 `synchronized (sync)` 블록 안에서 반복자를 얻어 끝까지 돌아야 한다. 여러 스레드가 함께 쓰는 컬렉션이 필요하면 `ConcurrentHashMap`, `CopyOnWriteArrayList` 같은 `java.util.concurrent`의 병렬 컬렉션을 쓴다. `checkedList()`는 지네릭 타입 정보가 실행 시점에 지워진다는 사실 때문에 있다. 원시 타입(raw type)으로 받은 `List`에 `Integer`를 넣으면 경고만 남고 컴파일도 실행도 통과하며, 나중에 `String`으로 꺼내는 자리에서야 `ClassCastException`이 난다. `checkedList()`는 래퍼를 거쳐 넣는 순간 타입을 검사해서 문제를 발생한 자리에서 잡는다.

---

## 7. Comparable과 Comparator: 순서는 누가 정하는가

### 7.1 두 인터페이스

정렬하려면 두 요소 중 무엇이 앞인지 정할 수 있어야 한다. 그 기준을 두는 자리가 둘이다. 셋째 원리의 앞쪽 절반이다.

| | `Comparable<T>` | `Comparator<T>` | 왜 |
|:--|:----------------|:----------------|:---|
| 패키지 | `java.lang` | `java.util` | 전자는 타입의 성질이고 후자는 컬렉션의 도구다 |
| 메서드 | `int compareTo(T other)` | `int compare(T a, T b)` | 자신과 상대를 비교한다 / 제3자가 둘을 비교한다 |
| 누가 정하나 | 타입 자신. **기본 순서** | 바깥. **그때그때의 순서** | 순서가 하나뿐이면 타입에, 여럿이면 호출자에 둔다 |
| 예 | `String`, `Integer`, `LocalDate`의 사전순, 크기순, 시간순 | 이름순, 점수 역순 | 문자열의 자연스러운 순서는 하나지만 학생의 순서는 상황마다 다르다 |

`String`, 래퍼 클래스, `LocalDate`는 전부 `Comparable`이라 `Collections.sort()`와 `TreeSet`에 그냥 넣을 수 있다. 직접 만든 클래스는 순서를 어디에 둘지 정해야 한다. 그 클래스에 자연스러운 순서가 하나 있으면 `Comparable`을 구현하고, 다른 순서가 필요하거나 클래스를 고칠 수 없으면 `Comparator`를 밖에서 만든다. 둘은 함께 쓸 수 있다. 기본 순서는 `Comparable`로 두고, 다른 순서가 필요할 때만 `Comparator`를 넘기면 된다.

```java
public class Student
        implements Comparable<Student> {
    String name;
    int score;

    public Student(String name,
                   int score) {
        this.name = name;
        this.score = score;
    }

    @Override
    public int compareTo(Student o) {
        // 점수 오름차순
        return Integer
            .compare(score, o.score);
    }
}

List<Student> students =
    new ArrayList<>(List.of(
        new Student("Kim", 85),
        new Student("Lee", 92),
        new Student("Park", 78)));
Collections.sort(students);
// 78, 85, 92
```

반환값의 약속은 음수면 `this`가 앞, 0이면 같은 순위, 양수면 뒤다. 그래서 `this.score - other.score`로 쓰는 코드를 자주 보는데, 함정이 있다. 두 값의 차이가 `int` 범위를 넘으면 부호가 뒤집힌다. 오버플로우 때문인데, `Integer.MIN_VALUE - 1`은 양수다. 점수처럼 범위가 좁으면 문제없지만 습관이 되면 언젠가 틀리므로 `Integer.compare()`를 쓴다.

### 7.2 Comparator 만들기

앞 예제의 `students`에 다른 순서를 준다.

```java
Comparator<Student> byName =
    (a, b) -> a.name.compareTo(b.name);
Comparator<Student> desc = (a, b) ->
    Integer.compare(b.score, a.score);

students.sort(byName);
students.sort(desc);

students.sort(
    Comparator.comparingInt(
            (Student s) -> s.score)
        .reversed()
        .thenComparing(s -> s.name));
// 점수 역순, 같으면 이름순
```

`Comparator`는 추상 메서드가 `compare()` 하나인 함수형 인터페이스라 람다로 만든다. Java 8이 더한 `comparing()`, `thenComparing()`, `reversed()`를 이으면 "무엇으로, 같으면 무엇으로"를 읽히는 대로 쓸 수 있다.

6.2절에서 미뤄 둔 안정 정렬의 의미는 이렇다. 안정 정렬은 비교 결과가 0인 요소들의 원래 순서를 유지한다. 그래서 점수로 먼저 정렬한 뒤 이름으로 다시 정렬하면, 이름이 같은 사람들 사이에는 앞서 정렬한 점수 순서가 남는다. 불안정 정렬은 이 순서를 보장하지 않는다. 기준을 `thenComparing()`으로 한 번에 주는 것이 보통이지만, 화면에서 열을 차례로 눌러 정렬하는 것처럼 정렬이 단계적으로 쌓이는 경우에는 안정성이 그대로 의미를 갖는다. 기본형 배열은 같은 값끼리 구별할 방법이 없어 안정성이 의미가 없으므로, 안정성을 약속하지 않는 듀얼 피벗 퀵 정렬을 쓴다.

### 7.3 문자열의 순서

```java
String[] arr =
    {"cat", "Dog", "lion", "tiger"};

Arrays.sort(arr);
// [Dog, cat, lion, tiger]
Arrays.sort(arr,
    String.CASE_INSENSITIVE_ORDER);
// [cat, Dog, lion, tiger]
Arrays.sort(arr,
    Collections.reverseOrder());
// [tiger, lion, cat, Dog]
```

`Dog`가 `cat`보다 앞에 오는 것은 `String.compareTo()`가 문자열을 `char` 값, 곧 UTF-16 코드 단위의 크기로 비교하기 때문이다. 대문자(`D`는 68)가 소문자(`c`는 99)보다 작다. 대소문자만 무시하려면 `CASE_INSENSITIVE_ORDER`를 쓰고(로캘은 따지지 않는다), 언어별 사전 규칙까지 따르려면 `Collator`를 쓴다.

### 7.4 같음과 순서가 어긋날 때

`Comparable`의 문서는 `compareTo()`가 0인 경우와 `equals()`가 참인 경우가 일치하기를 강하게 권한다. 어기면 어떻게 되는지 `BigDecimal`이 보여 준다.

```java
BigDecimal a = new BigDecimal("1.0");
BigDecimal b = new BigDecimal("1.00");
a.equals(b);      // false. 자릿수 비교
a.compareTo(b);   // 0. 수치는 같다

new HashSet<>(List.of(a, b)).size();
// 2. equals 기준
new TreeSet<>(List.of(a, b)).size();
// 1. compareTo 기준
```

`HashSet`은 `equals()`와 `hashCode()`로 같음을 판단하고, `TreeSet`은 `compareTo()`가 0이면 같다고 본다. 둘이 어긋나면 어느 `Set`에 넣느냐에 따라 개수가 달라진다. `TreeSet`에 대소문자를 무시하는 `Comparator`를 주면 `"Java"`와 `"JAVA"`가 하나로 합쳐지는 것도 같은 이유다. `TreeSet`의 문서도 이럴 때는 `equals()`로 정의된 `Set`의 일반 약속이 깨진다고 적어 두었다. 이 장의 셋째 원리다. **같음은 `equals`와 `hashCode`가, 순서는 `compareTo`와 `compare`가 정하며, 자료구조는 둘 중 하나만 믿는다.**

---

## 8. HashSet과 HashMap: 같음을 칸 번호로 바꾸다

### 8.1 해싱의 원리

`ArrayList.contains()`는 앞에서부터 `equals()`로 하나씩 비교한다. 요소가 10만 개면 최악의 경우 10만 번이다. 해시 테이블은 이 검색을 **계산**으로 바꾼다. 객체의 `hashCode()`로 정수를 얻고, 그 정수로 배열의 칸 번호를 정해 거기에 넣는다. 찾을 때도 같은 계산으로 칸을 정하니 그 칸만 보면 된다.

```text
Integer 17.hashCode() = 17
17 & (16 - 1) = 1        ← 칸 번호

table (n = 16)
[0]  null
[1]  [1] → [17]   같은 칸 (충돌)
[2]  null
[3]  [3]
[4]  null
[5]  [5]
[6]~[8]   null
[9]  [9]
[10]~[15] null
```

JDK의 `HashMap`은 길이가 2의 거듭제곱인 배열을 쓰고, 칸 번호는 해시코드에 `길이 - 1`을 비트 AND해서 얻는다. 나눗셈보다 빠르고, 길이가 16이면 아래 4비트만 남는다. 그런데 아래 4비트만 쓰면 해시코드의 윗부분이 아무리 좋아도 버려지므로, OpenJDK는 그 전에 `h ^ (h >>> 16)`으로 윗비트를 아래로 섞어 넣는다. 서로 다른 키가 같은 칸에 오는 것이 **충돌**이다. 해시코드가 달라도 수십억 가지 값을 몇십 칸으로 줄이는 순간 겹치므로 피할 수 없다. 충돌한 항목은 그 칸에 연결 리스트로 매달리고, 찾을 때는 그 리스트를 따라가며 저장해 둔 해시값과 `equals()`로 확인한다. 이것이 "`equals()`를 재정의하면 `hashCode()`도 재정의하라"는 규칙의 정체다. `equals()`가 참인데 `hashCode()`가 다르면 대개 다른 칸에 들어가고, 같은 칸에 들어가도 해시값 비교에서 걸러져 서로를 못 찾는다.

```java
class Person {
    final String name;
    final int age;

    Person(String name, int age) {
        this.name = name;
        this.age = age;
    }
    @Override
    public boolean equals(Object o) {
        return o instanceof Person p
            && name.equals(p.name)
            && age == p.age;
    }
    @Override
    public int hashCode() {
        // equals와 같은 필드로
        return Objects.hash(name, age);
    }
}

Set<Person> set = new HashSet<>();
set.add(new Person("Kim", 25));
set.add(new Person("Kim", 25));
// false. 같은 칸에서 equals()가 참
set.size();   // 1
```

`hashCode()`의 약속은 셋이다. 같은 실행 안에서 `equals()`에 쓰는 정보가 그대로라면 몇 번을 불러도 같은 값을 낸다. `equals()`가 참인 두 객체는 같은 값을 낸다. `equals()`가 거짓인 두 객체가 같은 값을 내는 것은 허용되지만, 서로 다를수록 해시 테이블이 빨라진다. `Person`처럼 `equals()`에 쓴 필드로 `Objects.hash()`를 만들면 앞의 둘은 저절로 지켜진다.

`hashCode()`만 재정의하지 않으면 어떻게 될까. `Object`의 기본 해시코드는 객체마다 따로 정해지므로 두 `Person`은 대개 다른 해시값을 받고, 그러면 `size()`가 2가 된다. 반대로 키로 쓴 객체의 `equals()`와 `hashCode()`에 쓰이는 상태를 **넣은 뒤에 바꾸면**, 해시코드가 달라진 키는 다른 칸을 보거나 같은 칸에서도 해시값 비교에서 걸러져 찾을 수 없게 된다. `Map`의 키와 `Set`의 요소는 불변으로 두라는 규칙의 이유이고, 예제의 필드를 `final`로 둔 것도 그래서다.

### 8.2 용량, 적재율, 트리화

칸이 16개인데 항목이 1만 개면 칸마다 평균 600개 넘게 매달려 검색이 다시 O(n)이 된다. 그래서 `HashMap`은 항목 수가 `용량 × 적재율`(기본 0.75)을 넘으면 배열을 두 배로 늘리고 전부 다시 배치한다. 기본 용량 16에서는 문턱이 12라 13번째 항목을 넣을 때 32가 된다. 0.75라는 적재율은 공간과 충돌 확률의 절충점이다. 주의할 것은 생성자의 인자가 "넣을 개수"가 아니라 "배열 크기"라는 점이다. `new HashMap<>(100)`은 100 이상의 2의 거듭제곱인 128칸을 잡지만 문턱이 96이라, 100개를 넣는 도중에 256칸으로 한 번 더 늘어난다. 넣을 개수를 알면 Java 19부터 있는 `HashMap.newHashMap(100)`을 쓰고, 그 전이라면 `new HashMap<>((int) Math.ceil(100 / 0.75))`처럼 적재율로 나눈 값을 준다.

Java 8은 방어선을 하나 더 두었다. 한 칸의 리스트가 8개를 넘으면 그 칸을 레드-블랙 트리로 바꾼다(배열이 64칸보다 작으면 트리 대신 배열을 늘린다). 트리 칸은 해시값으로 방향을 정하고, 해시값까지 같으면 키의 `compareTo()`를 쓴다. 그래서 해시값이나 키의 비교 결과로 방향을 가릴 수 있으면 충돌이 한 칸에 몰려도 검색이 O(log n)에 머문다. 해시값이 같고 비교로도 가려지지 않는 키끼리는 양쪽을 다 뒤져야 한다. OpenJDK 소스의 설명은 잘 퍼지지 않는 해시 함수 같은 우연한 경우와, 같은 해시코드를 내는 키를 일부러 대량으로 보내는 악의적인 경우를 함께 든다. 칸이 다시 작아지면 리스트로 돌아간다(배열을 늘리며 칸을 나눌 때의 기준은 6개 이하).

### 8.3 HashSet은 HashMap이다

OpenJDK의 `HashSet`에서 핵심만 간추리면 이렇다(내부 맵을 만드는 생성자는 생략했다).

```java
public class HashSet<E> {
    private HashMap<E, Object> map;
    private static final Object
        PRESENT = new Object();

    public boolean add(E e) {
        // 새 키였으면 true
        Object o = map.put(e, PRESENT);
        return o == null;
    }
}
```

요소를 키로 넣고 값에는 의미 없는 상수를 채운다. 그래서 `HashSet`의 중복 판단과 순회 순서는 `HashMap`의 것을 그대로 따른다. 중복을 거르는 기준은 `equals()`와 `hashCode()`이고, 순서는 칸 번호 순이라 넣은 순서와 무관하다.

```java
Set<Integer> nums = new HashSet<>(
    List.of(5, 3, 9, 1, 17));
System.out.println(nums);
// [1, 17, 3, 5, 9]

Set<String> langs = new HashSet<>(
    List.of("Java", "Python", "C++"));
System.out.println(langs);
// [Java, C++, Python]
// 순서는 약속되지 않는다
```

정수를 담은 `HashSet`이 정렬된 것처럼 보이는 것은 착시다. `Integer.hashCode()`가 값 자체라 작은 수는 칸 번호가 곧 값이고, 17은 `17 & 15 = 1`이라 1의 칸에 뒤이어 매달린다. 배열이 커지면 순서가 또 바뀐다. 두 출력은 OpenJDK가 이 입력에서 만드는 순서일 뿐 API가 약속하는 것이 아니다. 넣은 순서가 필요하면 `LinkedHashSet`(안쪽이 `LinkedHashMap`이다), 정렬이 필요하면 `TreeSet`이다. 집합 연산은 `Collection`의 메서드 셋으로 한다.

```java
Set<Integer> a =
    new HashSet<>(List.of(1, 2, 3, 4));
Set<Integer> b =
    new HashSet<>(List.of(3, 4, 5, 6));

Set<Integer> union = new HashSet<>(a);
union.addAll(b);   // [1, 2, 3, 4, 5, 6]
Set<Integer> inter = new HashSet<>(a);
inter.retainAll(b);   // [3, 4]
Set<Integer> diff = new HashSet<>(a);
diff.removeAll(b);    // [1, 2]
```

### 8.4 HashMap 사용

```java
Map<String, Integer> map =
    new HashMap<>();
map.put("Java", 1);
// null. 이전 값이 없었다
map.put("Java", 10);
// 1. 덮어쓰고 이전 값을 돌려준다
map.get("Java");              // 10
map.get("C++");               // null
map.getOrDefault("C++", 0);   // 0
map.containsKey("Java");      // true
map.remove("Java");

Map<String, Integer> count =
    new HashMap<>();
String text = "a b a c b a";
for (String w : text.split(" ")) {
    count.merge(w, 1, Integer::sum);
}
// {a=3, b=2, c=1}
Map<String, List<Integer>> groups =
    new HashMap<>();
groups.computeIfAbsent("even",
    k -> new ArrayList<>()).add(2);
```

`merge()`는 키가 없으면 주어진 값을 넣고, 있으면 결합 함수(`Integer::sum`)로 기존 값과 합친다. `computeIfAbsent()`는 키가 없을 때만 값을 만들어 넣고, 있든 없든 그 키의 값을 돌려준다. 그래서 바로 `.add(2)`를 이어 붙일 수 있다. 둘 다 `get()`으로 확인하고 `put()`으로 넣는 두 단계를 손으로 쓰지 않아도 되고, OpenJDK의 `HashMap`은 이를 전용 구현으로 처리해 해시 계산도 한 번이면 된다. 다만 `HashMap`은 여러 스레드가 함께 쓰면 안전하지 않다. 이 메서드들이 원자적으로 실행된다는 보장이 필요하면 `ConcurrentHashMap`을 쓴다.

`null`에 대한 태도가 클래스마다 다르다. `HashMap`은 `null` 키 하나와 `null` 값을 허용하고, 1.0의 `Hashtable`은 둘 다 `NullPointerException`이며, Java 9의 `Map.of()`도 거부한다. `Hashtable`과 `HashMap`의 관계는 `Vector`와 `ArrayList`의 관계와 같다. 메서드마다 동기화하는 1.0 클래스와 동기화하지 않는 1.2 클래스다. `get()`이 `null`을 돌려줄 때 "키가 없다"인지 "값이 `null`이다"인지 구분할 수 없다는 것이 `null` 값의 대가이고, 그래서 `containsKey()`가 따로 있다.

### 8.5 LinkedHashMap: 순서를 기억하는 해시

`LinkedHashMap`은 `HashMap`의 각 항목을 연결 리스트로 한 번 더 꿰어 넣은 순서를 기억한다. 검색은 여전히 평균 O(1)이고 순회만 넣은 순서다. 생성자에 `accessOrder`를 `true`로 주면 최근에 접근한 순서로 바뀌는데, 여기에 `removeEldestEntry()`를 재정의하면 몇 줄로 LRU 캐시가 된다. 이 모드에서는 `get()`도 항목을 맨 뒤로 옮기는 구조 변경이라, 순회 도중에 `get()`으로 순서가 바뀌면 반복자가 `ConcurrentModificationException`을 던질 수 있다.

```java
class LruCache<K, V>
        extends LinkedHashMap<K, V> {
    LruCache() {
        // 셋째 인자가 accessOrder
        super(16, 0.75f, true);
    }
    @Override
    protected boolean removeEldestEntry(
            Map.Entry<K, V> e) {
        return size() > 3;
    }
}

Map<String, Integer> lru =
    new LruCache<>();
lru.put("a", 1);
lru.put("b", 2);
lru.put("c", 3);
lru.get("a");    // a를 최근으로
lru.put("d", 4);
// 가장 오래된 b가 밀려난다
lru.keySet();    // [c, a, d]
```

---

## 9. TreeSet과 TreeMap: 순서를 유지하는 트리

### 9.1 이진 검색 트리

```text
        7
      /   \
    3       9
   / \     / \
  1   5   8   11

왼쪽 서브트리 < 노드 < 오른쪽
중위 순회: 1 3 5 7 8 9 11
```

해시 테이블은 빠르지만 순서가 없다. "30 이상인 것", "가장 작은 것", "정렬된 순서로 전부"를 물으면 전체를 뒤져야 한다. 트리는 이 질문에 답하려고 순서를 구조에 넣은 것이다. 각 노드의 왼쪽 서브트리는 전부 작고 오른쪽 서브트리는 전부 크다는 규칙만 지키면, 검색은 루트에서 시작해 매번 한쪽 서브트리를 버리며 내려가고, 왼쪽부터 순회하면 정렬된 순서가 나온다.

한쪽으로만 자라면 연결 리스트가 되어 버리므로 `TreeMap`은 **레드-블랙 트리**로 균형을 유지한다. 넣고 뺄 때마다 노드의 색을 바꾸고 회전해서 높이를 O(log n)으로 묶어 두는 자기 균형 트리이고, 그래서 검색, 삽입, 삭제가 전부 O(log n)이다. `TreeSet`이 `TreeMap`을 쓰는 관계는 `HashSet`과 `HashMap`의 관계와 같다.

### 9.2 순서가 있어야 들어간다

```java
TreeSet<Integer> set = new TreeSet<>(
    List.of(10, 30, 50, 20, 40));
System.out.println(set);
// [10, 20, 30, 40, 50]

set.first();          // 10
set.last();           // 50
set.headSet(30);      // [10, 20]
set.tailSet(30);      // [30, 40, 50]
set.subSet(20, 40);   // [20, 30]
set.ceiling(25);      // 30
set.floor(25);        // 20

new TreeSet<>().add(new Object());
// ClassCastException
//   Comparable이 아니다
new TreeSet<String>().add(null);
// NullPointerException. 비교할 수 없다
```

트리는 넣는 순간 비교해야 하므로 요소가 `Comparable`이거나 생성자에 `Comparator`를 줘야 한다. 자연 순서로는 `null`을 비교할 수 없어 거부하고, `Comparator.nullsFirst()` 같은 비교자를 주면 받을 수 있다. 같음의 기준이 `compareTo()`라는 점은 7.4절에서 봤다. `headSet(30)`은 30 미만, `tailSet(30)`은 30 이상, `subSet(20, 40)`은 20 이상 40 미만이다. 범위 검색 메서드의 경계는 시작은 포함, 끝은 제외가 기본이고, `headSet(30, true)`처럼 포함 여부를 지정하는 오버로딩이 있다. 돌려받는 집합은 복사본이 아니라 원본의 해당 구간을 보여 주는 뷰다. `ceiling(25)`는 25 이상 중 가장 가까운 것, `floor(25)`는 25 이하 중 가장 가까운 것이다.

`TreeMap`도 같은 메서드를 키에 대해 제공한다. `firstKey()`, `headMap()`, `ceilingKey()`, `floorEntry()`처럼 이름이 조금 다를 뿐이다. 비교의 제약은 키에만 걸리고, 값에는 `null`을 넣을 수 있다.

### 9.3 해시와 트리 고르기

| | `HashMap` / `HashSet` | `TreeMap` / `TreeSet` | 왜 |
|:--|:----------------------|:----------------------|:---|
| 검색, 삽입, 삭제 | 평균 O(1) | O(log n) | 계산 한 번 대 비교 log n번 |
| 순서 | 없음 | 정렬 순서 | 칸 번호는 해시코드가 정하고, 트리의 자리는 비교가 정한다 |
| 범위 검색, 최소·최대 | 전체를 훑어야 한다 | `headSet`, `first` 등 | 순서가 구조에 있어야 경계를 찾아 그 구간만 걸을 수 있다 |
| 같음의 기준 | `equals` + `hashCode` | `compareTo` / `compare` | 구조가 부르는 연산이 다르다 |
| 요구 사항 | `equals`와 `hashCode`가 약속을 지킬 것 | `Comparable` 또는 `Comparator` | 구조가 그 연산 없이는 자리를 못 정한다 |

검색 한 번이 해시는 계산 한 번과 `equals()` 몇 번이지만, 트리는 백만 개면 스무 번 남짓의 비교와 그만큼의 참조 추적이다. 그래서 순서가 필요 없으면 해시이고, 정렬이나 범위 검색이 필요할 때만 트리다. 정렬된 결과가 마지막에 한 번만 필요하다면 트리를 유지할 필요 없이 `HashMap`에 모은 뒤 한 번 정렬해도 된다.

---

## 10. Properties

`Properties`는 문자열 키와 문자열 값을 다루는 설정용 맵으로, 설정 파일을 읽고 쓰는 용도다. 1.0의 `Hashtable<Object, Object>`를 상속했지만 `getProperty()`와 `setProperty()`만 쓰는 것이 관례다. `Map`이니 `put()`도 쓸 수 있어서 `String`이 아닌 것도 넣을 수 있는데, 문서도 이 사용을 강하게 말린다.

```java
Properties prop = new Properties();
String f = "config.properties";
try (var in = new FileInputStream(f)) {
    prop.load(in);
}
String host =
    prop.getProperty("db.host");
String port =
    prop.getProperty("db.port", "3306");
// 없으면 기본값

prop.setProperty("db.port", "3307");
// 이전 값을 돌려준다. 없었으면 null
try (var out =
        new FileOutputStream(f)) {
    prop.store(out, "DB 설정");
}
prop.list(System.out);   // 내용 확인

System.getProperty("java.version");
// 예: "25.0.2"
System.getProperty("os.name");
// 예: "Windows 11"
```

`load(InputStream)`과 `store(OutputStream, ...)`은 파일을 ISO 8859-1로 다룬다. 그래서 한글을 직접 적은 파일을 읽으면 깨지고, 쓸 때는 한글이 유니코드 이스케이프로 바뀐다. UTF-8 파일을 그대로 다루려면 `load(Reader)`와 `store(Writer, ...)`에 인코딩을 지정한 `Reader`와 `Writer`를 넘긴다. 시스템 속성 `System.getProperties()`도 같은 클래스이며, JVM 버전과 운영체제, `-D` 옵션으로 넘긴 값이 여기 들어 있다.

---

## 핵심 정리

| 항목 | 핵심 | 왜 |
|:-----|:-----|:---|
| 프레임웍 | 인터페이스로 약속, 구현은 교체 가능 | 1.0의 클래스들은 공통 타입이 없어 구조를 바꾸면 코드를 다 고쳤다 |
| 네 가지 구조 | 배열, 연결 리스트, 해시, 트리 | 클래스의 장단점은 물리 구조에서 나온다 |
| `ArrayList` | 꽉 차면 더 큰 배열로 교체. OpenJDK는 1.5배 | 배열 길이는 못 바꾸니 새로 만들어 복사한다 |
| 중간 삽입 | 뒤를 밀어야 한다 | 연속된 칸이라 빈자리를 만들어야 한다 |
| `LinkedList` | 참조로 이은 노드 | 위치까지 걷는 비용이 커서 양 끝 말고는 `ArrayList`가 대개 빠르다 |
| `Stack` | `ArrayDeque`로 대체 | `Vector`를 상속해 동기화 비용과 열린 인덱스 접근을 물려받았다 |
| `Queue` 메서드 두 벌 | 예외 / 특별한 값 | 큐가 비는 것은 흔한 상태라 호출자가 고르게 했다 |
| `ArrayDeque` | 원형 배열, `null` 금지 | `poll()`의 `null`이 "비었다"는 신호다 |
| `PriorityQueue` | 힙. 전체 정렬이 아니다 | 가장 급한 것만 O(log n)에 꺼내면 된다 |
| `Iterator` | 순회의 표준화 | 구조마다 다른 순회 방법을 쓰는 코드에서 숨긴다 |
| fail-fast | `modCount` 비교 | 순회 기준이 흔들리면 건너뛰거나 두 번 읽으니 빨리 실패한다. 보장은 아니다 |
| `Arrays.asList` | 배열의 뷰 | 복사 없이 넘기려는 것. 크기 변경 불가 |
| `List.of` | 불변, `null` 거부 | `null`을 막아 특수한 경우를 없앴다 |
| `Comparable` / `Comparator` | 기본 순서 / 그때의 순서 | 순서의 주인이 타입인지 호출자인지 |
| 뺄셈 비교 | `Integer.compare` | 차이가 `int`를 넘으면 부호가 뒤집힌다 |
| 안정 정렬 | 리스트와 객체 배열 정렬의 약속 | 같은 키의 원래 순서가 의미를 가진다 |
| 해싱 | `hashCode` → 칸 → `equals` | 검색을 계산으로 바꾼다. 둘을 같이 재정의하는 이유 |
| 적재율 0.75 | 넘으면 두 배로 재배치 | 칸당 항목이 늘면 다시 O(n)이 된다. 개수를 알면 `newHashMap()` |
| 트리화 | 한 칸 8개 초과 시 트리. 배열은 64칸 이상 | 충돌이 몰린 칸도 해시값이나 비교로 가려지면 O(log n)에 찾는다 |
| `HashSet` | 값이 상수인 `HashMap` | 중복 판단과 순서가 `HashMap`의 것이다 |
| 키는 불변 | 넣은 뒤 바꾸면 못 찾을 수 있다 | 바뀐 해시코드로는 다른 칸을 보거나 해시값 비교에서 걸러진다 |
| `TreeSet` / `TreeMap` | 레드-블랙 트리, O(log n) | 순서와 범위 검색을 구조에 넣었다 |
| 같음의 기준 | 해시는 `equals`, 트리는 `compareTo` | 어긋나면 `Set`에 따라 개수가 달라진다 |
| `Properties` | 문자열 설정용 `Hashtable` | 설정 파일. `load(InputStream)`은 ISO 8859-1 |

선택 규칙을 첫째 원리의 결과로 정리하면 이렇다.

| 필요한 것 | 선택 | 왜 |
|:----------|:-----|:---|
| 순서 있는 목록. 인덱스 접근 | `ArrayList` | 배열이라 `[i]`가 O(1)이고 끝에 넣기도 상각 O(1)이다 |
| 양 끝에서 넣고 빼기. 스택, 큐 | `ArrayDeque` | 원형 배열이라 양 끝이 상각 O(1)이고 노드 객체가 없다 |
| 우선순위대로 꺼내기 | `PriorityQueue` | 힙이라 가장 급한 것만 O(log n)에 꺼낸다 |
| 중복 제거 | `HashSet`. 넣은 순서면 `LinkedHashSet`, 정렬이면 `TreeSet` | 같음을 칸 번호로 바꿔 평균 O(1)에 거른다. 순서는 덤으로 붙이는 구조가 따로 있다 |
| 키로 값 찾기 | `HashMap`. 넣은 순서면 `LinkedHashMap`, 정렬·범위면 `TreeMap` | 위와 같다. `Set`은 `Map`의 키 부분이다 |
| 순회하며 그 자리에 넣고 빼기 | `LinkedList` + `ListIterator` | 위치를 다시 찾지 않으니 참조 변경 O(1)이 그대로 산다 |
| 여러 스레드가 함께 쓰기 | `ConcurrentHashMap` 등 `java.util.concurrent` | 동기화 래퍼는 메서드 사이의 틈을 못 막는다 |

{{< callout type="info" >}}
**용어 정리**
- **컬렉션 프레임웍**: 데이터 그룹을 다루는 인터페이스와 구현 클래스의 표준 모음 (JDK 1.2)
- **뷰(view)**: 복사본이 아니라 원본을 들여다보는 객체. `keySet()`, `Arrays.asList()`, `unmodifiableList()`
- **용량 / 크기**: 내부 배열의 길이 / 실제로 채운 개수. `ArrayList`와 `HashMap`에 다 있다
- **상각 O(1)**: 가끔 드는 큰 비용을 전체 횟수로 나눠 보면 한 번에 상수라는 뜻. 배열 교체가 있는 `ArrayList.add()`
- **더블 링크드 리스트**: 노드가 앞뒤 참조를 모두 가진 연결 리스트. `LinkedList`
- **LIFO / FIFO**: 마지막에 넣은 것을 먼저 / 먼저 넣은 것을 먼저. 스택 / 큐
- **원형 배열**: 머리와 꼬리 인덱스가 배열 끝에서 처음으로 감기는 배열. `ArrayDeque`
- **힙**: 부모가 자식보다 크지 않다는 규칙만 지키는 배열 기반 트리. `PriorityQueue`. JVM의 힙 메모리와는 이름만 같다
- **fail-fast**: 순회 중 구조 변경을 `modCount`로 감지해 `ConcurrentModificationException`을 던지는 것. 최선의 노력이며 보장은 아니다
- **불변 컬렉션**: `List.of()`, `List.copyOf()`처럼 만든 뒤 바꿀 수 없는 컬렉션 (Java 9, 10)
- **동기화 래퍼**: 메서드마다 잠금을 거는 뷰. `Collections.synchronizedList()`
- **기본 순서 / 지정 순서**: `Comparable.compareTo()`가 정한 순서 / `Comparator.compare()`가 정한 순서
- **안정 정렬**: 같은 키의 원래 순서를 유지하는 정렬. 리스트와 객체 배열의 정렬이 약속한다
- **해싱**: `hashCode()`로 칸 번호를 계산해 검색을 평균 상수 시간으로 만드는 기법
- **충돌**: 다른 키가 같은 칸에 오는 것. 연결 리스트로 매달고 해시값과 `equals()`로 가려낸다
- **적재율(load factor)**: 용량 대비 항목 수의 한계. 기본 0.75. 넘으면 두 배로 재배치
- **트리화**: 한 칸의 리스트가 길어지면 레드-블랙 트리로 바꾸는 것 (Java 8)
- **레드-블랙 트리**: 재색칠과 회전으로 높이를 O(log n)에 묶는 자기 균형 이진 검색 트리. `TreeMap`
- **중위 순회**: 왼쪽, 자신, 오른쪽 순서로 트리를 도는 것. 정렬된 순서가 나온다
{{< /callout >}}
