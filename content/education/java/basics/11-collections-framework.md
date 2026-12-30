---
title: "Chapter 11. 컬렉션 프레임웍 (Collections Framework)"
description: "컬렉션을 다루는 방법은 인터페이스가 정하고 요소를 놓아두는 방법은 구현 클래스가 정한다는 것, 무엇이 같은 요소이고 무엇이 앞서는지는 요소의 메서드나 비교자가 답한다는 것, 컬렉션이 담는 것은 객체가 아니라 참조라는 것을 바탕으로 List와 ArrayList와 LinkedList, Iterator, HashSet, Comparable과 Comparator, TreeSet, Map, Deque와 PriorityQueue, 뷰와 복사본을 살펴본다"
summary: "동아리의 명부, 컬렉션과 인터페이스, List, Iterator, HashSet, Comparable과 Comparator, TreeSet, Map, Deque와 PriorityQueue, 뷰와 복사본"
date: 2026-01-06
weight: 11
---

컬렉션을 쓰는 코드에서는 이상해 보이는 일을 몇 가지 만난다. 정수를 담은 리스트에서 `list.remove(1)`을 부르면 1이라는 값이 아니라 1번 자리의 요소가 빠진다. 향상된 `for`로 리스트를 도는 중에 그 리스트에서 요소를 빼면 `ConcurrentModificationException`이 날 수 있다. `HashSet`에 넣어 둔 객체의 필드를 바꾸면, 그 객체가 들어 있는데도 들어 있느냐는 물음에 거짓이 나올 수 있다. `"Java"`와 `"JAVA"`를 `HashSet`에 넣으면 요소가 둘인데, 대소문자를 가리지 않는 순서를 쓰는 `TreeSet`에 넣으면 하나다. 문자열 배열 `arr`을 넘겨 `Arrays.asList(arr)`로 얻은 리스트의 요소를 바꾸면 배열 `arr`의 요소도 바뀌고, 그 리스트에 요소를 더 넣으려 하면 예외가 난다. `map.get(key)`가 `null`을 돌려주는데 `map.containsKey(key)`는 참일 수 있다. 이 장은 이 일들을 세 원리로 설명한다.

첫째, **컬렉션을 다루는 방법은 인터페이스가 정하고, 요소를 놓아두는 방법은 구현 클래스가 정한다.** `List`, `Set`, `Map` 같은 인터페이스는 컬렉션에 든 것을 넣고, 찾고, 빼는 메서드와 그 메서드가 내야 하는 결과를 정한다. `ArrayList`, `HashSet`, `TreeSet` 같은 구현 클래스는 그 약속을 지키면서 요소를 배열에 차례로 둘지, 해시코드로 고른 칸에 둘지, 견주어 정한 자리에 둘지를 정한다. 요소를 찾으려고 안에서 하는 일은 놓아둔 방법을 따른다. 요소를 하나씩 차례로 돌 때의 차례는 인터페이스가 정해 둔 것도 있고 구현 클래스가 정하는 것도 있다. 인터페이스에 있는 메서드를 구현 클래스가 받아들이지 않고 예외를 던지는 경우도 있다.

둘째, **무엇이 같은 요소이고 무엇이 앞서는지는 요소의 메서드나 비교자가 답한다.** 컬렉션은 찾는 요소가 들어 있는지, 이미 넣은 요소인지, 두 요소 가운데 어느 것이 앞인지를 스스로 정하지 않는다. 같은 요소인지는 요소의 `equals`를 기준으로 가리고, 누가 앞인지는 요소의 `compareTo`나 받아 둔 비교자의 `compare`로 가린다. `HashSet`은 `hashCode`가 돌려준 수로 찾을 곳을 먼저 좁히고, `TreeSet`은 순서로 같은 요소까지 가린다. 그래서 `equals`와 `hashCode`가 어긋나거나 순서와 `equals`가 어긋나면, 들어 있는 요소를 찾지 못하거나 같은 객체들을 넣은 두 집합의 요소 수가 달라질 수 있다.

셋째, **컬렉션이 담는 것은 객체가 아니라 참조다.** 객체를 컬렉션에 넣어도 객체는 하나이고, 컬렉션에는 그 객체를 가리키는 참조가 든다. 같은 객체를 가리키는 변수로 객체의 내용을 바꾸면 컬렉션에서 얻은 참조로도 바뀐 내용이 보인다. 기본형 값은 참조가 아니어서, 그 값을 담은 래퍼 객체의 참조가 들어간다. 이 장에서 다루는 방법으로 컬렉션의 복사본을 만들어도, 원본과 복사본의 요소는 같은 객체를 가리킨다.

---

## 1. 동아리의 명부

동아리 사무실의 카드함에는 회원마다 회원 카드가 한 장씩 있다. 카드에는 회원 번호와 이름이 적혀 있다. 이름이 같은 회원이 있을 수 있어서, 이 동아리는 회원 번호가 같으면 같은 회원으로 친다.

```text
┌───── 회원 카드 ──────┐
│ 회원 번호  12        │
│ 이름       김하늘    │
└──────────────────────┘
```

총무는 종이 세 가지로 회원을 관리한다.

```text
┌──────────── 총무의 종이 ─────────────┐
│ 출석부                               │
│   온 차례대로 한 줄에 하나씩 적는다  │
│   같은 회원이 두 번 오면 두 줄이다   │
├──────────────────────────────────────┤
│ 참가자 명단                          │
│   한 번이라도 온 회원을 적는다       │
│   같은 회원은 한 번만 적는다         │
├──────────────────────────────────────┤
│ 연락처 수첩                          │
│   회원 번호로 연락처를 찾는다        │
│   한 번호에 연락처는 하나다          │
└──────────────────────────────────────┘
```

출석부와 참가자 명단에 회원을 적을 때 총무는 카드의 내용을 베껴 적지 않는다. 그 회원의 카드가 카드함의 어디에 있는지를 적는다. 연락처 수첩에는 회원 번호와 연락처를 짝지어 적는다. 그래서 출석부의 두 줄과 참가자 명단의 한 줄이 카드 한 장을 가리킬 수 있다. 회원이 이름을 바꾸어서 카드의 이름을 고쳐 적으면, 어느 종이에서 카드를 찾아가도 고친 이름이 보인다. 카드가 한 장이기 때문이다.

출석부의 줄에는 0부터 번호가 붙어 있다. 12번, 7번, 12번, 31번 회원이 차례로 왔다면 출석부는 이렇다.

```text
줄 번호  가리키는 카드
┌────┬──────────────────┐
│ 0  │ 12번 회원의 카드 │
│ 1  │ 7번 회원의 카드  │
│ 2  │ 12번 회원의 카드 │
│ 3  │ 31번 회원의 카드 │
└────┴──────────────────┘
```

2번 줄에 적힌 회원은 줄 번호로 바로 찾는다. 7번 회원이 왔는지는 0번 줄부터 한 줄씩, 그 줄이 가리키는 카드의 회원 번호를 견주어 찾는다. 1번 줄을 지우면 아래의 줄을 한 줄씩 당겨 적으므로, 2번 줄에 있던 것이 1번 줄이 된다. 줄 번호는 회원에게 붙은 것이 아니라 자리에 붙은 것이다.

참가자 명단을 두고 회원들이 총무에게 하는 부탁은 세 가지다. 이 회원을 명단에 넣어 달라, 이 회원이 명단에 있는가, 명단의 회원을 모두 불러 달라. 총무가 명단을 두는 방법은 하나가 아니다. 총무는 회원의 카드를 가리키는 쪽지를 써서 다음 둘 가운데 한 방법으로 둔다.

```text
┌─────── 명단을 두는 두 방법 ────────┐
│ 열 칸 서랍                         │
│   회원 번호의 끝자리로 칸을 골라   │
│   그 칸에 쪽지를 넣는다            │
├────────────────────────────────────┤
│ 번호순 쪽지함                      │
│   회원 번호가 작은 것이 앞에 오게  │
│   쪽지를 줄지어 세운다             │
└────────────────────────────────────┘
```

12번, 7번, 31번 회원을 차례로 넣고, 12번 회원을 한 번 더 넣어 달라고 한다. 어느 방법을 쓰든 총무는 넷째 부탁에서 이미 있는 회원이라고 답하고 넣지 않는다. 명단에 있느냐는 물음의 답도 두 방법이 같다. 다른 것은 총무가 찾는 방법과 모두 부를 때의 차례다.

| 두는 방법 | 있는지 찾는 방법 | 모두 부르는 차례 | 왜 |
|:----|:----|:----|:---|
| 열 칸 서랍 | 끝자리로 칸을 고르고, 그 칸에 든 쪽지와만 견준다 | 31번, 12번, 7번 | 1번 칸, 2번 칸, 7번 칸의 차례로 연다 |
| 번호순 쪽지함 | 가운데의 쪽지와 견주어 앞쪽이나 뒤쪽만 남기기를 되풀이한다 | 7번, 12번, 31번 | 회원 번호가 작은 것부터 세워져 있다 |

어느 쪽도 넣어 달라고 한 차례인 12번, 7번, 31번으로 부르지 않는다. 부탁은 같아도 부르는 차례는 총무가 쪽지를 둔 방법을 따른다.

서랍의 한 칸에는 쪽지가 여럿 들어갈 수 있다. 22번 회원의 쪽지도 12번 회원의 쪽지와 같은 2번 칸에 들어간다. 칸이 같다고 같은 회원인 것은 아니므로, 총무는 칸을 고른 다음에 그 칸의 쪽지와 회원 번호를 견준다.

서랍과 쪽지함은 넣을 때의 회원 번호로 자리를 정한다. 그래서 넣은 뒤에 카드의 회원 번호를 고쳐 적으면 어긋난다. 12번 회원의 쪽지는 2번 칸에 있는데, 카드의 번호를 15로 고친 뒤에는 총무가 5번 칸을 연다. 명단에 넣은 회원을 없다고 답하게 된다.

번호순 쪽지함에는 기준이 하나 더 든다. 두 회원 가운데 누가 앞인지를 정하는 기준이다. 이 동아리는 회원 번호가 작은 쪽을 앞에 둔다. 이름의 가나다순으로 정할 수도 있다. 그러면 이름이 같은 두 회원은 앞뒤를 가릴 수 없다. 쪽지함은 앞뒤를 가려서 자리를 찾으므로, 앞뒤를 가릴 수 없는 두 회원을 같은 회원으로 다룬다. 회원 번호가 달라도 이름이 같으면 둘째 회원은 명단에 들어가지 못한다. 서랍은 회원 번호로 같은 회원을 가리고, 이 쪽지함은 이름으로 가린다. 같은 회원들을 넣어도 두 명단에 든 회원의 수가 다를 수 있다.

총무가 출석부를 0번 줄부터 읽어 주는 동안에 다른 사람이 줄을 지우면 차례가 어긋난다. 총무가 1번 줄까지 읽었을 때 누가 1번 줄을 지우고 아래의 줄을 당겨 적었다고 하자. 총무는 다음으로 2번 줄을 읽는데, 2번 줄에 있던 회원은 1번 줄로 올라가 있어서 불리지 않는다. 그래서 이 사무실에서는 읽어 주는 동안에는 읽는 사람을 거쳐서만 줄을 지운다. 읽는 사람은 어디까지 읽었는지를 알므로, 줄을 지운 다음에 읽을 자리를 맞춘다.

이 종이에서 세 가지를 알 수 있다. 총무에게 하는 부탁은 같아도 종이를 두는 방법은 여럿이고, 찾는 방법과 부르는 차례는 두는 방법을 따른다. 같은 회원인지와 누가 앞인지는 동아리가 정한 기준으로 가리고, 총무는 그 기준을 쓴다. 출석부와 명단에 적힌 것은 카드가 아니라 카드를 가리키는 표시여서, 카드를 고치면 그 카드를 가리키는 모든 종이에서 고친 내용이 보인다.

종이의 것들은 자바의 다음 것들에 해당한다.

| 종이 | 자바 | 왜 |
|:----|:----|:---|
| 출석부 | `List` | 요소에 차례가 있고 번호로 요소를 고른다 |
| 참가자 명단 | `Set` | 같은 요소를 한 번만 담는다 |
| 연락처 수첩 | `Map` | 키로 값을 찾는다 |
| 총무에게 하는 부탁 | 인터페이스의 메서드 | 무엇을 할 수 있는지를 정한다 |
| 열 칸 서랍 | `HashSet` | 해시코드로 칸을 고른다 |
| 번호순 쪽지함 | `TreeSet` | 견주어 정한 자리에 둔다 |
| 회원 번호가 같으면 같은 회원 | `equals` | 같음의 기준은 요소의 클래스가 정한다 |
| 회원 번호의 끝자리 | `hashCode()`가 돌려준 수 | 같은 회원이면 같은 칸을 고른다. 같은 칸에 다른 회원의 쪽지도 있을 수 있다 |
| 누가 앞인가 | `compareTo`, 비교자의 `compare` | 순서의 기준은 요소의 클래스나 비교자가 정한다 |
| 카드를 가리키는 표시 | 참조 | 컬렉션은 객체가 아니라 참조를 담는다 |
| 읽어 주는 사람 | `Iterator` | 요소를 하나씩 차례로 돌려주고, 어디까지 돌았는지를 안다 |

---

## 2. 컬렉션과 인터페이스

### 이 장에서 쓰는 패키지

여러 객체의 참조를 모아 담고, 넣고 찾고 빼는 메서드를 가진 객체를 컬렉션이라 한다. 컬렉션을 다루는 인터페이스와 그것을 구현한 클래스, 그리고 정렬처럼 컬렉션에 두루 쓰는 메서드를 한데 묶어 컬렉션 프레임웍이라 한다. `List`, `Set`, `Map` 같은 컬렉션의 인터페이스와 구현 클래스, 그리고 `Iterator`, `Comparator`, `Collections`, `Arrays`는 `java.util` 패키지에 있다. `Iterable`과 `Comparable`은 `java.lang` 패키지에 있어서 `import` 없이 쓴다. 이 장의 조각 코드는 소스 파일의 첫머리에 다음 `import` 문이 있다고 보고 적는다.

```java
import java.util.*;
```

여러 값을 모아 두는 것으로는 배열도 있다. 배열과 컬렉션은 다음이 다르다.

| 견주는 것 | 배열 | 컬렉션 | 왜 |
|:----|:----|:----|:---|
| 요소의 수 | 만들 때 정한 길이 그대로다 | `add`와 `remove`로 달라진다. 이 메서드를 받아들이지 않는 컬렉션도 있다(9절) | 배열의 길이는 바꿀 수 없고, 컬렉션은 요소를 어떻게 둘지를 구현 클래스가 정한다 |
| 담는 것 | 기본형 값이나 참조 | 참조 | 셋째 원리다 |
| 다루는 방법 | `a[i]`와 `a.length` | `get(i)`, `size()` 같은 메서드 | 컬렉션을 다루는 방법은 인터페이스가 정한다 |

### 요소의 타입을 적는다

```java
List<String> names = new ArrayList<>();
names.add("kim");
names.add("lee");
String first = names.get(0);
// first는 "kim"
int size = names.size();
// size는 2
```

`List<String>`은 요소의 타입이 `String`인 리스트의 타입이다. 꺾쇠 안에 요소의 타입을 적는다. 컴파일러는 이 리스트에 `String`으로 다룰 수 없는 것을 넣는 코드를 거절하고, `get`이 돌려준 참조를 `String`으로 다룬다. 그래서 `get`의 결과를 형변환 없이 `String` 타입의 변수에 넣는다. `new ArrayList<>()`처럼 꺾쇠 안을 비워 두면 컴파일러가 요소의 타입을 알아낸다. 이 문장에서는 값을 넣을 변수의 타입에서 `String`을 알아낸다.

```java
List<String> names = new ArrayList<>();
names.add(3);
// 오류: String으로 다룰 수 없다
```

꺾쇠 안에는 `int` 같은 기본형을 적을 수 없다. 정수를 담으려면 래퍼 클래스인 `Integer`를 적는다.

```java
List<int> bad = new ArrayList<>();
// 오류: 기본형은 적을 수 없다
```

```java
List<Integer> scores =
    new ArrayList<>();
scores.add(90);
int s = scores.get(0);
// s는 90
```

`scores.add(90)`에서 `add`의 매개변수의 타입은 `Integer`다. `int` 값 90은 그 값을 담은 `Integer` 객체의 참조로 바뀌어 들어간다. 이 변환을 박싱이라 한다. `int s = scores.get(0);`에서는 `get`이 돌려준 `Integer` 객체의 참조가 그 객체에 담긴 `int` 값으로 바뀐다. 이 변환을 언박싱이라 한다. 리스트에 든 것은 `int` 값이 아니라 `Integer` 객체의 참조다. 셋째 원리다.

주석에 `[kim, lee]`처럼 적은 것은 컬렉션의 `toString()`이 돌려주는 문자열이다. 이 장에서 쓰는 리스트와 집합과 큐는 요소를 차례로 돌며 문자열로 바꾸고, 쉼표와 빈칸으로 이어 대괄호로 감싼다. 맵은 중괄호로 감싼다(7절). 주석의 `names는 [kim, lee]`는 `names`에 요소 `"kim"`과 `"lee"`가 이 차례로 들어 있다는 뜻이다.

### 컬렉션의 인터페이스

| 인터페이스 | 정하는 것 | 이 장에서 다루는 구현 클래스 | 왜 |
|:----|:----|:----|:---|
| `List` | 요소에 차례가 있고, 0부터 센 번호로 요소를 고른다 | `ArrayList`, `LinkedList` | 출석부처럼 차례와 자리가 뜻을 가지는 자료가 있다 |
| `Set` | 같은 요소를 두 번 담지 않는다 | `HashSet`, `LinkedHashSet`, `TreeSet` | 참가자 명단처럼 들어 있는지만 뜻을 가지는 자료가 있다 |
| `Queue`, `Deque` | `Queue`는 다음에 꺼낼 요소를 다루고, `Deque`는 앞과 뒤의 두 끝에서 요소를 다룬다 | `Deque`를 구현하는 `ArrayDeque`와 `LinkedList`, `Queue`를 구현하는 `PriorityQueue` | 기다리는 줄처럼 꺼내는 차례가 정해진 자료가 있다 |
| `Map` | 키로 값을 찾는다. 한 키에 값은 하나다 | `HashMap`, `LinkedHashMap`, `TreeMap` | 연락처 수첩처럼 하나를 알면 다른 하나를 찾는 자료가 있다 |

`List`, `Set`, `Queue`는 `Collection` 인터페이스의 자손이고, `Deque`는 `Queue`의 자손이다. `Map`은 `Collection`의 자손이 아니다. `Collection`의 메서드는 요소 하나를 넣고 찾는데, `Map`은 키와 값의 쌍을 다루어서 메서드의 모양이 다르다. 다음 그림은 이 장에서 다루는 인터페이스의 관계만 보인 것이다. 사이에 있는 다른 인터페이스는 생략했다.

```text
Collection
  ├── List
  ├── Set
  └── Queue
        └── Deque

Map
```

`Collection`에 있는 메서드는 `List`, `Set`, `Queue`를 구현한 어느 클래스의 객체를 두고도 부를 수 있다.

| 메서드 | 하는 일 | 돌려주는 것 | 왜 |
|:----|:----|:----|:---|
| `add(e)` | 요소를 넣는다 | 이 호출로 컬렉션이 달라졌으면 `true` | `Set`은 이미 있는 요소를 넣지 않으므로 넣었는지를 알려 준다 |
| `remove(o)` | `o`와 같은 요소 하나를 뺀다 | 뺐으면 `true` | 같은 요소가 없으면 뺄 것이 없다 |
| `contains(o)` | `o`와 같은 요소가 있는지 알아본다 | 있으면 `true` | 같은지를 가리는 방법은 둘째 원리를 따른다 |
| `size()` | 요소의 수를 센다 | `int` 값 | 요소의 수는 넣고 빼면 달라진다 |
| `isEmpty()` | 요소가 하나도 없는지 알아본다 | 없으면 `true` | `size()`가 0인지를 묻는 것과 같다 |
| `clear()` | 요소를 모두 뺀다 | 없다 | 컬렉션 객체는 그대로 두고 비운다 |
| `iterator()` | 요소를 하나씩 차례로 돌려주는 객체를 만든다 | `Iterator` 객체의 참조 | 요소를 도는 방법은 구현 클래스마다 다르다(4절) |

### 변수의 타입과 객체의 클래스

`List<String> names = new ArrayList<>();`에서 변수의 타입은 `List<String>`이고, 만든 객체의 클래스는 `ArrayList`다. `List`는 인터페이스이고 `ArrayList`는 그것을 구현한 클래스다. 인터페이스 타입의 변수에는 그 인터페이스를 구현한 클래스의 객체를 가리키는 참조를 넣을 수 있다. 인터페이스로는 객체를 만들 수 없다.

```java
List<String> names = new List<>();
// 오류: 인터페이스다
```

구현 클래스를 바꾸어도 `List`의 메서드를 부르는 코드는 그대로다.

```java
List<String> a = new ArrayList<>();
List<String> b = new LinkedList<>();
a.add("kim");
a.add("lee");
b.add("kim");
b.add("lee");
String fromA = a.get(1);
// fromA는 "lee"
String fromB = b.get(1);
// fromB는 "lee"
boolean same = a.equals(b);
// same은 true
```

`a`와 `b`가 가리키는 객체는 클래스가 다르고 요소를 두는 방법도 다르다. `add`와 `get`의 결과는 같다. `List`가 정한 `equals`도 구현 클래스를 묻지 않는다. 두 리스트에 같은 차례로 같은 요소가 들어 있으면 참을 돌려준다. 첫째 원리다.

변수의 타입은 그 변수로 부를 수 있는 메서드도 정한다.

```java
List<String> names = new LinkedList<>();
names.push("kim");
// 오류: List에 없는 메서드다
```

`LinkedList` 클래스에는 `push`라는 메서드가 있다. 그런데 `names`의 타입이 `List`이고 `List`에는 `push`가 없으므로 컴파일되지 않는다. 컴파일러는 변수의 타입에 있는 메서드만 부르게 한다.

---

## 3. List: 차례와 번호가 있는 컬렉션

### ArrayList: 배열에 차례로 둔다

`ArrayList` 객체는 안에 배열을 하나 가지고, 요소의 참조를 그 배열의 앞 칸부터 차례로 둔다.

```text
요소가 셋인 ArrayList 안의 배열
┌─────┬─────┬─────┬─────┬─────┐
│ kim │ lee │ han │     │     │
└─────┴─────┴─────┴─────┴─────┘
   0     1     2     3     4
```

`size()`가 돌려주는 것은 안에 있는 배열의 길이가 아니라 넣은 요소의 수다. 배열의 길이는 바꿀 수 없으므로, 칸이 모자라면 `ArrayList`는 더 긴 배열을 만들어 요소의 참조를 옮겨 담고 그 배열을 쓴다. 이 일은 `ArrayList` 안에서 일어난다. 밖에서 보이는 것은 `size()`가 돌려주는 수가 늘어난다는 것이다.

### 번호로 다루는 메서드

`List`에는 `Collection`의 메서드에 더해 번호로 요소를 다루는 메서드가 있다. 번호는 0부터 센다.

```java
List<String> names = new ArrayList<>();
names.add("kim");
names.add("han");
names.add(1, "lee");
// names는 [kim, lee, han]
String second = names.get(1);
// second는 "lee"
String old = names.set(2, "seo");
// old는 "han"
String gone = names.remove(0);
// gone은 "kim"
// names는 [lee, seo]
```

| 메서드 | 하는 일 | 돌려주는 것 | 왜 |
|:----|:----|:----|:---|
| `add(e)` | 맨 뒤에 넣는다 | `true` | `ArrayList`와 `LinkedList`는 같은 요소가 있어도 넣는다 |
| `add(i, e)` | `i`번 자리에 넣는다. 그 자리와 그 뒤에 있던 요소는 번호가 하나씩 커진다 | 없다 | 번호는 요소가 아니라 자리에 붙어 있다 |
| `get(i)` | `i`번 요소를 알아본다 | 그 요소 | 리스트는 번호로 요소를 고른다 |
| `set(i, e)` | `i`번 요소를 `e`로 바꾼다 | 그 자리에 있던 요소 | 요소의 수와 다른 요소의 번호는 그대로다 |
| `remove(i)` | `i`번 요소를 뺀다. 그 뒤에 있던 요소는 번호가 하나씩 작아진다 | 뺀 요소 | 빈자리를 두지 않는다 |

`ArrayList`에서 가운데에 요소를 넣으면, 그 자리와 그 뒤에 있던 참조가 배열에서 한 칸씩 뒤로 옮겨진다.

```text
names.add(1, "lee")를 하기 전
┌─────┬─────┬─────┐
│ kim │ han │     │
└─────┴─────┴─────┘
   0     1     2

한 뒤
┌─────┬─────┬─────┐
│ kim │ lee │ han │
└─────┴─────┴─────┘
   0     1     2
```

`"han"`의 번호는 1에서 2로 바뀌었다. 요소가 셋인 리스트에서 `get`, `set`, `remove`에 넘길 수 있는 번호는 0부터 2까지다. `add(i, e)`에는 맨 뒤에 넣을 자리인 3까지 넘길 수 있다. 이 범위를 벗어난 번호를 넘기면 `IndexOutOfBoundsException`이 난다.

```java
List<String> names = new ArrayList<>();
names.add("kim");
String none = names.get(5);
// 실행하면 IndexOutOfBoundsException
```

### 같은 요소를 찾는 메서드

`contains(o)`, `indexOf(o)`, `remove(o)`는 번호가 아니라 요소를 받는다. `ArrayList`는 0번 요소부터 차례로 견주어 `o`와 같은 요소를 찾는다. 같은지를 가리는 기준은 `equals`다. 리스트의 요소가 `e`라면 `o.equals(e)`의 답으로 가리고, `o`가 `null`이면 `e`도 `null`인지를 본다. `equals`의 답을 정하는 것은 요소의 클래스다. 둘째 원리다. 회원을 나타내는 클래스로 확인한다.

```java
class Member {
  int id;
  String name;

  Member(int id, String name) {
    this.id = id;
    this.name = name;
  }

  @Override
  public boolean equals(Object other) {
    if (other instanceof Member m) {
      return id == m.id;
    }
    return false;
  }

  @Override
  public int hashCode() {
    return id;
  }
}
```

`Member`는 회원 번호 `id`가 같으면 같다고 답하도록 `equals`를 오버라이딩했다. `other instanceof Member m`은 `other`가 `Member`로 다룰 수 있는 객체를 가리키면 참이고, 그때 `m`이 그 객체를 가리킨다. `hashCode`도 `id`를 돌려주도록 오버라이딩해서, `equals`가 참인 두 객체에서 같은 해시코드가 나오게 했다. `hashCode`는 5절의 `HashSet`이 부른다.

```java
List<Member> log = new ArrayList<>();
log.add(new Member(12, "kim"));
log.add(new Member(7, "lee"));
Member who = new Member(7, "?");
boolean has = log.contains(who);
// has는 true
int at = log.indexOf(who);
// at은 1
int none =
    log.indexOf(new Member(99, "?"));
// none은 -1
```

`who`가 가리키는 객체는 리스트에 넣은 적이 없는 객체다. 그래도 `contains`는 참을 돌려준다. 1번 요소와 `equals`로 견준 답이 참이기 때문이다. `indexOf`는 같은 요소 가운데 맨 앞의 것의 번호를 돌려주고, 없으면 -1을 돌려준다.

| 메서드 | 하는 일 | 돌려주는 것 | 왜 |
|:----|:----|:----|:---|
| `contains(o)` | `o`와 같은 요소가 있는지 알아본다 | 있으면 `true` | `equals`의 답으로 가린다 |
| `indexOf(o)` | `o`와 같은 요소 가운데 맨 앞의 것을 찾는다 | 그 번호. 없으면 -1 | 리스트에는 같은 요소가 여럿 있을 수 있다 |
| `remove(o)` | `o`와 같은 요소 가운데 맨 앞의 것을 뺀다 | 뺐으면 `true` | 하나만 뺀다 |

### remove(int)와 remove(Object)

`List`에는 이름이 `remove`인 메서드가 둘 있다. 번호를 받는 `remove(int index)`와 요소를 받는 `remove(Object o)`다. 정수를 담은 리스트에서는 인자가 `int` 값인지 `Integer` 객체의 참조인지에 따라 불리는 메서드가 갈린다.

```java
List<Integer> nums = new ArrayList<>();
nums.add(10);
nums.add(20);
nums.add(1);
nums.remove(1);
// nums는 [10, 1]
nums.remove(Integer.valueOf(1));
// nums는 [10]
```

컴파일러는 박싱이나 언박싱 없이 부를 수 있는 메서드를 먼저 찾는다. `nums.remove(1)`의 인자 `1`은 `int` 값이므로 `remove(int index)`가 맞는다. 그래서 1번 요소인 20이 빠진다. `Integer.valueOf(1)`은 1을 담은 `Integer` 객체의 참조를 돌려준다. 이 참조는 언박싱 없이 `Object`로 다룰 수 있으므로 `remove(Object o)`가 맞는다. 어느 메서드가 불리는지는 인자의 타입으로 갈린다. `remove(Object o)`는 리스트에 든 `Integer` 객체 가운데 넘긴 객체와 `equals`로 같은 것을 찾아서 뺀다. 리스트에 든 것은 `int` 값이 아니라 `Integer` 객체의 참조다. 셋째 원리다.

`Set`에는 번호를 받는 `remove`가 없다. 정수를 담은 `Set`에서 `remove(1)`을 부르면 `1`이 박싱되어 `remove(Object o)`에 넘어가고, 값 1이 빠진다.

### LinkedList: 노드를 이어서 둔다

`LinkedList`도 `List`를 구현하지만 요소를 배열에 두지 않는다. 요소마다 노드라는 객체를 하나 만든다. 노드는 요소의 참조와, 앞 노드의 참조와, 뒤 노드의 참조를 담는다. `LinkedList` 객체는 첫 노드와 마지막 노드의 참조를 가진다.

```text
 첫 노드          마지막 노드
    ▼                   ▼
 ┌─────┐   ┌─────┐   ┌─────┐
 │ kim │◀─▶│ lee │◀─▶│ han │
 └─────┘   └─────┘   └─────┘
```

노드에는 번호가 없다. 그래서 `get(i)`는 번호로 칸을 고르지 못하고, 첫 노드나 마지막 노드 가운데 가까운 쪽에서 시작해 노드를 하나씩 따라간다. 요소를 넣거나 뺄 때에는 이웃한 노드에 든 참조를 바꾸고, 다른 요소는 옮기지 않는다.

| 하는 일 | `ArrayList` | `LinkedList` | 왜 |
|:----|:----|:----|:---|
| `get(i)` | 배열의 `i`번 칸을 본다 | 가까운 끝에서 노드를 하나씩 따라간다 | 배열은 번호로 칸을 고르고, 노드에는 번호가 없다 |
| 가운데에 넣고 빼기 | 뒤에 있는 참조를 한 칸씩 옮긴다 | 그 자리까지 노드를 따라간 다음, 이웃한 노드의 참조를 바꾼다 | 배열은 칸이 이어져 있고, 노드는 참조로 이어져 있다 |
| 맨 앞에 넣고 빼기 | 모든 참조를 한 칸씩 옮긴다 | 첫 노드와 이웃한 노드의 참조를 바꾼다 | `LinkedList`는 첫 노드의 참조를 가지고 있다 |
| `get(i)`가 돌려주는 요소 | `i`번 요소 | `i`번 요소 | 두 클래스가 `List`가 정한 결과를 지킨다 |

같은 요소가 같은 차례로 든 두 리스트에서 같은 번호로 `get`을 부르면 같은 요소를 얻는다. 다른 것은 그 요소를 찾으려고 안에서 하는 일이다. 첫째 원리다.

---

## 4. Iterator: 요소를 차례로 돌기

### 반복자

컬렉션의 요소를 처음부터 끝까지 하나씩 차례로 읽는 일을 요소를 돈다고 한다. 도는 방법도 요소를 둔 방법에 따라 다르다. 배열에 둔 요소는 칸의 번호를 하나씩 키워 가며 읽고, 노드에 둔 요소는 뒤 노드의 참조를 따라가며 읽는다. 그래서 요소를 도는 일은 구현 클래스가 만들어 주는 객체가 맡는다. 이 객체를 반복자라 하고, 반복자의 타입이 `Iterator` 인터페이스다. `Collection`의 `iterator()`가 반복자를 돌려준다.

```java
List<String> names = new ArrayList<>();
names.add("kim");
names.add("lee");
Iterator<String> it = names.iterator();
String text = "";
while (it.hasNext()) {
  String name = it.next();
  text = text + name + " ";
}
// text는 "kim lee "
```

| 메서드 | 하는 일 | 왜 |
|:----|:----|:---|
| `hasNext()` | 돌려주지 않은 요소가 남았는지 알려 준다 | 남은 것이 없을 때 그만 돌게 한다 |
| `next()` | 다음 요소를 돌려주고 한 요소만큼 나아간다. 돌려준 요소는 컬렉션에 그대로 있다. 남은 요소가 없으면 `NoSuchElementException`을 던진다 | 어디까지 돌았는지를 반복자가 기억한다 |
| `remove()` | 마지막으로 `next()`가 돌려준 요소를 컬렉션에서 뺀다. `next()`를 한 번 부를 때마다 한 번만 부를 수 있고, 어기면 `IllegalStateException`이 난다. 이 메서드를 받아들이지 않는 반복자도 있다 | 도는 중에 요소를 빼는 방법이다 |

쓰는 쪽은 `hasNext()`와 `next()`만 부른다. 요소가 배열에 있는지 노드에 있는지는 알지 못해도 된다. 첫째 원리다.

### 향상된 for와 반복자

향상된 `for`에는 배열뿐 아니라 컬렉션도 적을 수 있다.

```java
List<String> names = new ArrayList<>();
names.add("kim");
names.add("lee");
String text = "";
for (String name : names) {
  text = text + name + " ";
}
// text는 "kim lee "
```

이 향상된 `for`는 `names.iterator()`로 반복자를 얻고, `hasNext()`가 참인 동안 `next()`가 돌려준 요소를 `name`에 넣어 본문을 실행한다. 앞의 `while` 문과 하는 일이 같다. `iterator()`를 가진 인터페이스가 `Iterable`이고, `Collection`은 `Iterable`의 자손이다. 그래서 `List`, `Set`, `Queue`를 구현한 클래스의 객체는 모두 향상된 `for`에 적을 수 있다.

요소가 나오는 차례는 인터페이스가 정해 둔 것도 있고 구현 클래스가 정하는 것도 있다.

| 구현 클래스 | 요소가 나오는 차례 | 왜 |
|:----|:----|:---|
| `ArrayList`, `LinkedList` | 0번 요소부터 번호의 차례 | `List`가 이 차례를 정해 두었다 |
| `HashSet` | 정해져 있지 않다 | `Set`은 차례를 정하지 않았고, `HashSet`은 해시코드로 고른 칸에 요소를 둔다(5절) |
| `TreeSet` | 앞서는 요소부터 | 순서대로 도는 집합이다(6절) |

### 도는 중에 컬렉션을 바꾸면

```java
List<String> names = new ArrayList<>();
names.add("kim");
names.add("lee");
names.add("han");
for (String name : names) {
  if (name.equals("kim")) {
    names.remove(name);
  }
}
// ConcurrentModificationException이
// 날 수 있다
```

향상된 `for`가 얻은 반복자는 0번 요소를 돌려준 다음에 1번 요소를 돌려줄 차례라고 기억한다. 그런데 본문의 `names.remove(name)`이 0번 요소를 빼서 뒤의 요소들의 번호가 하나씩 작아졌다. 반복자가 기억한 차례와 리스트의 모습이 어긋난다. 1절에서 출석부를 읽어 주는 동안에 다른 사람이 줄을 지운 것과 같다.

`ArrayList`의 반복자는 자기가 만들어진 뒤에 리스트에 요소가 들어가거나 빠진 일이 자기를 거치지 않고 일어났는지를 살핀다. 알아차리면 `ConcurrentModificationException`을 던진다. 이 예외는 반복문 하나 안에서도 날 수 있다. 도는 일이 끝나기 전에 반복자를 거치지 않고 리스트의 요소 수를 바꾸었기 때문이다. `set`으로 요소를 바꾸는 것은 요소의 수와 번호가 그대로여서 여기에 들지 않는다.

이 예외는 어긋난 것을 일찍 알리려는 것이고, 던진다는 보장은 없다. 도는 중에 요소를 뺀 코드가 예외 없이 끝나면서 요소 하나를 건너뛸 수도 있다. 도는 중에 요소를 빼려면 반복자의 `remove()`를 부른다.

```java
List<String> names = new ArrayList<>();
names.add("kim");
names.add("lee");
names.add("han");
Iterator<String> it = names.iterator();
while (it.hasNext()) {
  String name = it.next();
  if (name.equals("kim")) {
    it.remove();
  }
}
// names는 [lee, han]
```

반복자의 `remove()`는 마지막으로 `next()`가 돌려준 요소를 리스트에서 빼고, 자기가 기억한 차례도 함께 맞춘다. 그래서 그 뒤의 `next()`가 요소를 건너뛰지 않는다.

| 도는 중에 한 일 | 일어나는 일 | 왜 |
|:----|:----|:---|
| `names.remove(o)`, `names.add(e)` | 반복자가 알아차리면 `ConcurrentModificationException`을 던진다 | 반복자가 기억한 차례와 리스트의 모습이 어긋난다 |
| `it.remove()` | 마지막으로 `next()`가 돌려준 요소가 빠진다 | 반복자가 기억한 차례를 함께 맞춘다 |
| `names.set(i, e)` | `ArrayList`에서는 예외 없이 요소가 바뀐다 | 요소의 수와 번호가 그대로다 |

---

## 5. Set과 HashSet: 같은 요소는 하나만

### 이미 있는 요소는 넣지 않는다

`Set`은 같은 요소를 두 번 담지 않는 컬렉션의 인터페이스다. 번호로 요소를 고르는 메서드는 없다.

```java
Set<String> seen = new HashSet<>();
boolean a = seen.add("kim");
// a는 true
boolean b = seen.add("lee");
// b는 true
boolean c = seen.add("kim");
// c는 false
int size = seen.size();
// size는 2
boolean has = seen.contains("lee");
// has는 true
```

셋째 `add`는 `false`를 돌려주고, 집합은 달라지지 않는다. `Set`이 정한 같음의 기준은 `equals`다. 넣으려는 것과 `equals`로 같은 요소가 이미 있으면 넣지 않는다. 그 요소를 어떻게 찾는지는 구현 클래스가 정한다.

### 해시코드로 칸을 고르고 equals로 견준다

`HashSet`은 요소를 여러 칸에 나누어 둔다. 요소를 넣을 때 그 요소의 `hashCode()`가 돌려준 해시코드로 칸을 고르고, 그 칸에서 같은 요소를 찾는다. 같은 요소가 있으면 넣지 않고, 없으면 그 칸에 넣는다. 찾을 때에도 같은 계산으로 칸을 고르고 그 칸만 본다. `HashSet`은 `null`도 요소로 받아들인다. `null`에는 `hashCode()`를 부를 수 없으므로 `null`이 들 칸은 `HashSet`이 따로 정해 둔다.

```text
members.contains(who)

who.hashCode()로 칸을 고른다
           │
           ▼
┌─────┬─────────┬─────┬─────┐
│     │ 요소 둘 │     │ 요소│
└─────┴─────────┴─────┴─────┘
           │
           ▼
이 칸에서 equals를 기준으로 찾는다
```

1절의 열 칸 서랍과 같다. 총무는 회원 번호의 끝자리로 칸을 골랐고, `HashSet`은 해시코드로 칸을 고른다. 칸이 몇 개이고 해시코드에서 칸의 번호를 어떻게 구하는지는 `HashSet`이 안에서 정한다. 1절의 서랍에서 12번 회원과 22번 회원의 쪽지가 한 칸에 들어간 것처럼, 한 칸에는 요소가 여럿 들 수 있다. 서로 다른 해시코드로 같은 칸을 고를 수도 있고, 해시코드가 같은 두 객체가 다른 객체일 수도 있다. 그래서 해시코드만으로 같은 요소라고 정하지 않고, 고른 칸에서 `equals`를 기준으로 가린다.

```java
Set<Member> members = new HashSet<>();
members.add(new Member(12, "kim"));
boolean again =
    members.add(new Member(12, "kim"));
// again은 false
Member who = new Member(12, "?");
boolean has = members.contains(who);
// has는 true
```

따로 만든 세 `Member` 객체는 `id`가 같다. `Member`의 `hashCode`가 `id`를 돌려주므로 세 객체는 같은 칸을 고르고, 그 칸에서 `equals`가 참을 돌려준다. 그래서 둘째 `add`는 넣지 않고 `contains`는 참을 돌려준다.

이 방법이 맞게 움직이려면 `equals`가 참인 두 객체에서 같은 해시코드가 나와야 한다. 해시코드가 다르면 다른 칸을 고를 수 있고, 그러면 같은 요소와 견주어 보지도 못한다. `equals`만 오버라이딩한 클래스로 확인한다.

```java
class Guest {
  int id;

  Guest(int id) {
    this.id = id;
  }

  @Override
  public boolean equals(Object other) {
    if (other instanceof Guest g) {
      return id == g.id;
    }
    return false;
  }
}
```

```java
List<Guest> list = new ArrayList<>();
list.add(new Guest(12));
boolean inList =
    list.contains(new Guest(12));
// inList는 true
Set<Guest> set = new HashSet<>();
set.add(new Guest(12));
boolean inSet =
    set.contains(new Guest(12));
```

`ArrayList`는 `equals`의 답만으로 같은 요소를 가리므로 `inList`는 참이다. `HashSet`은 해시코드로 찾을 칸을 먼저 고른다. `Guest`는 `hashCode`를 오버라이딩하지 않아서 `Object`의 `hashCode`가 실행되고, 그 값은 `id`와 상관이 없다. 따로 만든 두 객체의 해시코드가 같다는 보장이 없으므로 `inSet`이 참이라는 보장도 없다. `Guest`는 `equals`가 참인 두 객체에서 같은 해시코드가 나와야 한다는 약속을 지키지 않은 클래스다. 리스트에서 답이 맞게 나와도 이 잘못은 그대로 남아 있다. 컬렉션은 스스로 같음을 정하지 않고 요소의 메서드에 기대므로, 요소의 클래스가 약속을 어기면 컬렉션의 답도 어긋날 수 있다. 둘째 원리다.

| 구현 클래스 | 같은 요소를 가리는 데 쓰는 것 | 왜 |
|:----|:----|:---|
| `ArrayList`, `LinkedList` | `equals` | 0번 요소부터 차례로 견준다 |
| `HashSet` | 해시코드로 칸을 고르고, 그 칸에서 `equals` | 견줄 요소를 한 칸으로 줄인다 |

### 넣은 뒤에 요소를 바꾸면

```java
Set<Member> members = new HashSet<>();
Member kim = new Member(12, "kim");
members.add(kim);
kim.name = "KIM";
boolean has = members.contains(kim);
// has는 true
kim.id = 15;
boolean lost = members.contains(kim);
```

집합에 든 것은 `kim`에 든 것과 같은 참조다. 객체는 하나이므로 `kim.name = "KIM";`으로 바꾼 이름은 집합에 든 참조로도 보인다. `name`은 `equals`와 `hashCode`가 쓰지 않는 필드여서 `has`는 참이다. 셋째 원리다.

`kim.id = 15;`는 다르다. 이 객체는 `id`가 12일 때의 해시코드로 고른 칸에 들어 있다. `id`를 15로 바꾼 뒤의 `contains`는 15로 칸을 고른다. 넣을 때의 칸과 찾을 때의 칸이 다를 수 있으므로, 집합에 들어 있는 객체를 두고 `lost`가 참이라는 보장이 없다. 1절에서 서랍에 쪽지를 넣은 뒤에 카드의 회원 번호를 고친 것과 같다. `Set`의 문서는 집합에 든 객체를 `equals`의 답이 달라지게 바꾸었을 때 집합이 어떻게 움직이는지를 정해 두지 않았다.

{{< callout type="warning" >}}
`HashSet`에 넣은 객체에서 `equals`와 `hashCode`가 쓰는 필드를 바꾸어도 컴파일되고, 바꾸는 문장에서 예외가 나지도 않는다. 그 뒤에는 집합에 들어 있는 요소를 찾지 못하거나 같은 요소가 한 번 더 들어갈 수 있다. `HashMap`의 키에서 `equals`와 `hashCode`가 쓰는 필드를 바꾸어도 같은 일이 생길 수 있다. 6절의 `TreeSet`에서는 요소의 앞뒤를 가리는 데 쓰는 필드를 바꾸면, 요소를 둔 자리와 새로 견준 순서가 어긋날 수 있다.
{{< /callout >}}

### 도는 차례

`HashSet`의 요소를 돌 때 요소가 나오는 차례는 정해져 있지 않다. 넣은 차례로 나온다는 약속도 크기의 차례로 나온다는 약속도 없고, 요소를 더 넣으면 달라질 수 있다. 1절의 서랍에서 넣은 차례가 아니라 칸의 차례로 불린 것과 같다. `LinkedHashSet`과 `TreeSet`은 요소가 나오는 차례를 정해 둔 집합이다.

```java
Set<String> linked =
    new LinkedHashSet<>();
linked.add("kim");
linked.add("han");
linked.add("lee");
linked.add("kim");
// linked는 [kim, han, lee]
Set<String> sorted =
    new TreeSet<>(linked);
// sorted는 [han, kim, lee]
```

`new TreeSet<>(linked)`처럼 생성자에 다른 컬렉션을 넘기면 그 컬렉션의 요소를 담은 새 집합이 만들어진다.

| 구현 클래스 | 같은 요소를 가리는 방법 | 요소가 나오는 차례 | 왜 |
|:----|:----|:----|:---|
| `HashSet` | 해시코드로 칸을 고르고 `equals`를 기준으로 가린다 | 정해져 있지 않다 | 요소를 둔 칸은 해시코드가 정한다 |
| `LinkedHashSet` | `HashSet`과 같다 | `add`로 넣은 차례. 이미 있는 요소를 다시 넣어도 자리는 그대로다 | 칸에 두면서, 넣은 차례도 따로 이어 둔다 |
| `TreeSet` | `compareTo`나 비교자의 `compare`가 0을 돌려주는지 본다 | 앞서는 요소부터 | 견주어 정한 자리에 둔다(6절) |

세 클래스 모두 `Set`을 구현하므로 `add`, `contains`, `remove`, `size`를 부르는 코드는 같다. 다른 것은 요소를 두는 방법과 요소가 나오는 차례다. `Set`은 요소가 나오는 차례를 정하지 않았다. `HashSet`은 차례를 약속하지 않고, `LinkedHashSet`은 넣은 차례를 지킨다. `TreeSet`에서는 6절의 `SortedSet`이 정한 대로 앞서는 요소부터 나온다. 첫째 원리다.

---

## 6. Comparable과 Comparator: 누가 앞인지 정하기

### Comparable: 클래스가 정한 순서

요소를 크기의 차례로 놓으려면 두 요소 가운데 어느 것이 앞인지를 알아야 한다. 이 물음에 답하는 메서드가 `Comparable` 인터페이스의 `compareTo`다. `a.compareTo(b)`가 돌려주는 `int` 값의 부호가 답이다.

| `a.compareTo(b)`가 돌려준 값 | 뜻 | 왜 |
|:----|:----|:---|
| 음수 | `a`가 `b`보다 앞선다 | 앞뒤를 가릴 때에는 부호를 쓴다. `Comparable`은 음수와 양수의 크기까지 정하지 않는다 |
| 0 | 둘 사이에 앞뒤가 없다 | 순서로는 두 객체를 가릴 수 없다 |
| 양수 | `a`가 `b`보다 뒤선다 | 음수일 때와 반대다 |

앞뒤를 가리는 답끼리는 서로 맞아야 한다. `a`가 `b`보다 앞서면 `b`는 `a`보다 뒤서야 하고, `a`가 `b`보다 앞서고 `b`가 `c`보다 앞서면 `a`도 `c`보다 앞서야 한다. `a`와 `b`를 견준 답이 0이면, 두 객체를 다른 객체 `c`와 견준 답의 부호도 서로 같아야 한다. 이 약속을 지키지 않는 순서로는 정렬한 결과도, 순서로 요소를 찾은 결과도 보장되지 않는다.

`String`과 `Integer`는 `Comparable`을 구현한다. `Integer`는 작은 수가 앞선다. `String`은 두 문자열을 첫 문자부터 견주어, 처음으로 다른 자리에서 `char` 값이 작은 쪽이 앞선다. 다른 자리가 없이 한쪽이 먼저 끝나면 짧은 쪽이 앞선다. 영어 대문자의 `char` 값은 소문자의 `char` 값보다 작다.

```java
boolean a = "ant".compareTo("cat") < 0;
// a는 true
boolean b = "Dog".compareTo("cat") < 0;
// b는 true
int same = "kim".compareTo("kim");
// same은 0
Integer seven = 7;
boolean c = seven.compareTo(12) < 0;
// c는 true
```

클래스의 `compareTo`가 정하는 순서를 그 클래스의 자연 순서라 한다. 직접 만든 클래스도 `Comparable`을 구현하면 자연 순서를 가진다. `Member`에 회원 번호의 순서를 넣는다.

```java
class Member
    implements Comparable<Member> {
  int id;
  String name;

  Member(int id, String name) {
    this.id = id;
    this.name = name;
  }

  @Override
  public boolean equals(Object other) {
    if (other instanceof Member m) {
      return id == m.id;
    }
    return false;
  }

  @Override
  public int hashCode() {
    return id;
  }

  @Override
  public int compareTo(Member other) {
    return Integer.compare(
        id, other.id);
  }
}
```

`Comparable<Member>`의 꺾쇠 안에는 견줄 상대의 타입을 적는다. 그래서 `compareTo`의 매개변수의 타입이 `Member`다. `Integer.compare(x, y)`는 `x`가 `y`보다 작으면 음수, 같으면 0, 크면 양수를 돌려주는 클래스 메서드다. `id - other.id`처럼 뺄셈의 결과를 돌려주는 방법은 두 값의 차가 `int`의 범위를 벗어날 때 부호가 반대로 나온다. `-2000000000 - 2000000000`을 `int`로 계산한 결과는 양수다.

이 `compareTo`는 `id`가 같을 때 0을 돌려준다. `equals`가 참을 돌려주는 때와 같다. 순서의 기준과 같음의 기준을 이렇게 맞추어 두었다.

### 정렬

```java
List<Member> log = new ArrayList<>();
log.add(new Member(12, "kim"));
log.add(new Member(7, "lee"));
log.add(new Member(31, "han"));
Collections.sort(log);
String first = log.get(0).name;
// first는 "lee"
String last = log.get(2).name;
// last는 "han"
```

`Collections`는 컬렉션을 받아서 일하는 클래스 메서드를 모아 둔 클래스다. 인터페이스 `Collection`과 이름이 비슷하지만 다른 것이다. `Collections.sort(list)`는 요소의 `compareTo`로 앞뒤를 가려서, 받은 리스트의 요소를 앞서는 것부터 다시 놓는다. 누가 앞인지를 정한 것은 `Member`이고, `sort`는 그 답을 쓴다. 둘째 원리다. 컴파일러는 리스트에 적은 요소의 타입을 보고 자연 순서로 견줄 수 있는지를 가린다. `Guest`는 `Comparable`을 구현하지 않았으므로 `List<Guest>`를 넘긴 다음 호출은 컴파일되지 않는다.

```java
List<Guest> guests = new ArrayList<>();
Collections.sort(guests);
// 오류: Guest는 Comparable이 아니다
```

`Collections`의 메서드에는 받은 리스트의 요소를 다시 놓는 것과 받은 컬렉션을 읽기만 하는 것이 있다.

```java
List<Integer> nums = new ArrayList<>();
nums.add(3);
nums.add(1);
nums.add(2);
int max = Collections.max(nums);
// max는 3
Collections.sort(nums);
// nums는 [1, 2, 3]
Collections.reverse(nums);
// nums는 [3, 2, 1]
```

| 메서드 | 하는 일 | 받은 컬렉션에 하는 일 | 왜 |
|:----|:----|:----|:---|
| `Collections.sort(list)` | 요소를 자연 순서로 다시 놓는다 | 그 리스트에서 요소의 차례를 다시 정한다 | 결과를 새 리스트로 돌려주지 않는다 |
| `Collections.reverse(list)` | 요소의 차례를 거꾸로 한다 | 그 리스트에서 요소의 차례를 다시 정한다 | `sort`와 같다 |
| `Collections.max(c)`, `Collections.min(c)` | 자연 순서로 가장 뒤서는 요소, 가장 앞서는 요소를 찾는다 | 읽기만 한다 | 찾은 요소를 돌려준다 |

### Comparator: 따로 넘기는 순서

자연 순서는 한 클래스에 하나다. 회원을 이름의 차례로 놓는 것처럼 다른 순서가 필요할 때에는 순서를 답하는 객체를 따로 만들어 넘긴다. 두 객체를 받아 누가 앞인지를 답하는 객체를 비교자라 하고, 비교자의 타입이 `Comparator` 인터페이스다. `compare(a, b)`가 돌려주는 값의 부호는 `a.compareTo(b)`의 것과 뜻이 같고, 답끼리 서로 맞아야 한다는 약속도 같다.

```java
import java.util.Comparator;

class ByName
    implements Comparator<Member> {
  @Override
  public int compare(
      Member a, Member b) {
    return a.name.compareTo(b.name);
  }
}
```

```java
List<Member> log = new ArrayList<>();
log.add(new Member(12, "kim"));
log.add(new Member(7, "lee"));
log.add(new Member(5, "kim"));
log.sort(new ByName());
int first = log.get(0).id;
// first는 12
int second = log.get(1).id;
// second는 5
int third = log.get(2).id;
// third는 7
```

`List`의 `sort(c)`는 비교자 `c`의 `compare`를 불러서 리스트의 요소를 다시 놓는다. `ByName`은 이름만 견주므로 이름이 `"kim"`인 두 회원에게는 0을 돌려준다. `sort`는 `compare`가 0을 돌려준 두 요소의 차례를 정렬하기 전 그대로 둔다. 그래서 먼저 넣은 12번 회원이 5번 회원보다 앞에 있다. `Collections.sort(list)`도 `compareTo`가 0을 돌려준 두 요소의 차례를 그대로 둔다.

표준 라이브러리에 준비된 비교자도 있다.

```java
List<String> words = new ArrayList<>();
words.add("cat");
words.add("Dog");
words.add("ant");
Collections.sort(words);
// words는 [Dog, ant, cat]
words.sort(
    String.CASE_INSENSITIVE_ORDER);
// words는 [ant, cat, Dog]
words.sort(Collections.reverseOrder());
// words는 [cat, ant, Dog]
```

| 순서를 정하는 것 | 답하는 객체 | 쓰는 예 | 왜 |
|:----|:----|:----|:---|
| `Comparable`의 `compareTo` | 요소 자신 | `Collections.sort(list)` | 객체가 제 클래스의 자연 순서를 답한다 |
| `Comparator`의 `compare` | 따로 넘긴 비교자 | `list.sort(c)` | 자연 순서와 다른 순서도, 자연 순서가 없는 클래스의 순서도 정한다 |
| `String.CASE_INSENSITIVE_ORDER` | `String` 클래스에 준비된 비교자 | `words.sort(...)` | 대문자와 소문자를 가리지 않고 문자열을 견준다 |
| `Collections.reverseOrder()` | 이 메서드가 돌려준 비교자 | `words.sort(...)` | 자연 순서를 거꾸로 해서 뒤서는 요소부터 놓는다 |

### TreeSet: 견주어 정한 자리에 둔다

`TreeSet`은 요소를 견주어서 정한 자리에 둔다. 한 요소의 왼쪽 아래에는 그보다 앞서는 요소들을 두고, 오른쪽 아래에는 뒤서는 요소들을 둔다. 다음 그림은 7, 12, 31을 둘 수 있는 한 가지 모양이다.

```text
      ┌────┐
      │ 12 │
      └─┬──┘
    ┌───┴────┐
  ┌─┴─┐    ┌─┴──┐
  │ 7 │    │ 31 │
  └───┘    └────┘
```

요소를 찾을 때에는 맨 위의 요소와 견준다. 찾는 것이 앞서면 왼쪽으로, 뒤서면 오른쪽으로 내려가서 다시 견준다. 한 번 견줄 때마다 한쪽에 있는 요소들은 더 볼 필요가 없어진다. 1절의 번호순 쪽지함과 같다. 요소를 차례로 돌면 앞서는 것부터 나온다.

앞서는 요소부터 차례로 도는 집합의 인터페이스가 `SortedSet`이다. `first()`와 `last()`로 두 끝의 요소를 얻는다. 그 자손인 `NavigableSet`에는 주어진 값의 앞뒤에 있는 요소를 찾는 메서드도 있다. `TreeSet`은 `NavigableSet`을 구현한다.

```java
NavigableSet<Integer> ids =
    new TreeSet<>();
ids.add(12);
ids.add(7);
ids.add(31);
boolean again = ids.add(12);
// again은 false
// ids는 [7, 12, 31]
int first = ids.first();
// first는 7
int last = ids.last();
// last는 31
Integer up = ids.ceiling(10);
// up은 12
Integer down = ids.floor(10);
// down은 7
Integer none = ids.ceiling(40);
// none은 null
```

| 메서드 | 돌려주는 것 | 왜 |
|:----|:----|:---|
| `first()`, `last()` | 가장 앞서는 요소, 가장 뒤서는 요소. 집합이 비어 있으면 `NoSuchElementException`을 던진다 | 요소가 순서대로 놓여 있다 |
| `ceiling(e)` | `e`와 같거나 `e`보다 뒤서는 요소 가운데 가장 앞서는 것. 없으면 `null` | 들어 있지 않은 값의 이웃도 순서로 찾는다 |
| `floor(e)` | `e`와 같거나 `e`보다 앞서는 요소 가운데 가장 뒤서는 것. 없으면 `null` | `ceiling`과 방향이 반대다 |

이 메서드들은 `Set`에 없다. 순서가 있는 집합에만 뜻이 있는 물음이어서 `SortedSet`과 `NavigableSet`에 있다. 그래서 변수의 타입을 `NavigableSet`으로 적었다.

`TreeSet`은 요소의 자연 순서를 쓰거나, 생성자에 넘긴 비교자를 쓴다. 자연 순서를 쓰려면 요소의 클래스가 `Comparable`을 구현하고, 함께 넣는 요소끼리 서로 견줄 수 있어야 한다. `String`과 `Integer`는 둘 다 `Comparable`을 구현하지만 문자열과 정수를 견주는 자연 순서는 없다. 비교자를 넘기지 않았는데 요소의 클래스가 `Comparable`을 구현하지 않으면 앞뒤를 가릴 방법이 없다. 이 코드는 컴파일되고, 실행하면 예외가 난다.

```java
Set<Guest> guests = new TreeSet<>();
guests.add(new Guest(12));
// 실행하면 ClassCastException
```

`TreeSet`이 요소를 `Comparable`로 다루려고 형변환을 하다가 실패한 것이다. 자연 순서를 쓰는 `TreeSet`에는 `null`도 넣을 수 없다. `null`은 다른 요소와 견줄 수 없어서, 넣으면 `NullPointerException`이 난다.

### 순서로 같은 요소를 가린다

`TreeSet`은 이미 있는 요소인지를 가릴 때에도 순서를 쓴다. 자리를 찾아 내려가다가 `compareTo`나 `compare`가 0을 돌려주는 요소를 만나면 같은 요소가 있다고 본다.

```java
Set<String> hash = new HashSet<>();
hash.add("Java");
hash.add("JAVA");
// hash.size()는 2
Set<String> tree = new TreeSet<>(
    String.CASE_INSENSITIVE_ORDER);
tree.add("Java");
boolean added = tree.add("JAVA");
// added는 false
// tree.size()는 1
boolean has = tree.contains("java");
// has는 true
```

`"Java"`와 `"JAVA"`는 `equals`로 견주면 다른 문자열이다. 그래서 `HashSet`에는 둘 다 들어간다. 대문자와 소문자를 가리지 않는 비교자는 두 문자열에 0을 돌려준다. 이 비교자를 쓰는 `TreeSet`은 둘을 같은 요소로 보고 둘째 것을 넣지 않는다. 1절에서 이름의 가나다순으로 세운 쪽지함이 이름이 같은 두 회원을 한 회원으로 다룬 것과 같다. `Set`이 정한 같음의 기준은 `equals`인데, 이 `TreeSet`은 `equals`로는 다른 두 문자열을 같은 요소로 다루었다. 순서의 기준과 `equals`의 기준이 어긋나면 `TreeSet`은 `Set`이 정한 약속과 다르게 움직이고, 같은 객체들을 넣은 두 집합의 요소 수가 달라질 수 있다. `TreeMap`이 키를 가릴 때에도 같다.

`String`과 `Integer`의 자연 순서, 그리고 앞에서 만든 `Member`의 자연 순서에서는 `compareTo`가 0을 돌려주는 때와 `equals`가 참을 돌려주는 때가 같다. 이런 순서를 쓰는 `TreeSet`은 같은 요소를 `HashSet`과 똑같이 가린다.

컬렉션이 어느 메서드의 답을 쓰는지를 모으면 이렇다. 둘째 원리다.

| 컬렉션이나 메서드 | 쓰는 답 | 왜 |
|:----|:----|:---|
| `ArrayList`와 `LinkedList`의 `contains`, `indexOf`, `remove(o)` | `equals` | 요소를 하나씩 견주어 같은 것을 찾는다 |
| `HashSet`, `LinkedHashSet` | `hashCode`, 그다음에 `equals` | 칸을 고른 다음에 그 칸에서 가린다 |
| `TreeSet` | `compareTo`, 비교자를 받았으면 `compare` | 앞뒤를 가려서 자리를 찾는다 |
| `Collections.sort(list)`, `list.sort(c)` | `compareTo`, `c`의 `compare` | 앞서는 것부터 놓는다 |

---

## 7. Map: 키로 값을 찾기

### 키와 값

`Map`은 키와 값의 쌍을 담는다. 키를 넘기면 그 키와 쌍을 이룬 값을 돌려준다. 한 맵에 같은 키는 하나만 있다.

```java
Map<Integer, String> phones =
    new HashMap<>();
String a = phones.put(12, "111");
// a는 null
String b = phones.put(12, "222");
// b는 "111"
String value = phones.get(12);
// value는 "222"
int size = phones.size();
// size는 1
```

`Map<Integer, String>`의 꺾쇠 안에는 키의 타입과 값의 타입을 차례로 적는다. `phones.put(12, "111")`의 `12`는 `Integer` 객체의 참조로 박싱되어 들어간다. 둘째 `put`은 같은 키로 불렀으므로 쌍을 하나 더 만들지 않고 그 키의 값을 바꾼다.

| 메서드 | 하는 일 | 돌려주는 것 | 왜 |
|:----|:----|:----|:---|
| `put(k, v)` | 키 `k`와 값 `v`의 쌍을 넣는다. 같은 키가 있으면 그 키의 값을 `v`로 바꾼다 | 그 키와 쌍을 이루고 있던 값. 없었으면 `null` | 한 키에 값은 하나다 |
| `get(k)` | 키 `k`의 값을 찾는다 | 그 값. 키가 없으면 `null` | 키로 값을 찾는 것이 맵이 하는 일이다 |
| `containsKey(k)` | 키 `k`가 있는지 알아본다 | 있으면 `true` | `get`의 `null`만으로는 키가 있는지 알 수 없을 때가 있다 |
| `getOrDefault(k, d)` | 키 `k`의 값을 찾는다 | 그 값. 키가 없으면 `d` | 키가 없을 때 쓸 값을 호출하는 쪽이 정한다 |
| `remove(k)` | 키 `k`의 쌍을 뺀다 | 뺀 쌍의 값. 키가 없었으면 `null` | 키로 쌍을 가리킨다 |
| `size()` | 쌍의 수를 센다 | `int` 값 | 키 하나에 쌍이 하나다 |

### 없는 키와 null

```java
Map<Integer, String> phones =
    new HashMap<>();
phones.put(7, null);
String v = phones.get(7);
// v는 null
String w = phones.get(99);
// w는 null
boolean has7 = phones.containsKey(7);
// has7은 true
boolean has99 = phones.containsKey(99);
// has99는 false
String d = phones.getOrDefault(99, "-");
// d는 "-"
String e = phones.getOrDefault(7, "-");
// e는 null
```

`HashMap`은 값으로 `null`을 받는다. 그래서 `get`이 돌려준 `null`에는 뜻이 둘 있다. 키가 없다는 뜻일 수도 있고, 키가 있고 그 값이 `null`이라는 뜻일 수도 있다. 둘을 가리는 메서드가 `containsKey`다. `getOrDefault`는 키가 없을 때에만 둘째 인자를 돌려준다. 키 7처럼 키가 있고 그 값이 `null`이면 `null`을 돌려준다.

값의 타입이 `Integer`인 맵에서는 `get`의 결과를 `int` 타입의 변수에 넣는 문장이 예외를 낼 수 있다.

```java
Map<String, Integer> count =
    new HashMap<>();
int n = count.get("kim");
// 실행하면 NullPointerException
```

맵에 든 값은 `int` 값이 아니라 `Integer` 객체의 참조다. 키가 없으면 `get`은 `null`을 돌려주고, `null`을 `int` 값으로 언박싱하려다 예외가 난다. 셋째 원리다. `getOrDefault`를 쓰면 키가 없을 때의 값을 정할 수 있다.

```java
String[] log = {"kim", "lee", "kim"};
Map<String, Integer> count =
    new TreeMap<>();
for (String name : log) {
  int n = count.getOrDefault(name, 0);
  count.put(name, n + 1);
}
// count는 {kim=2, lee=1}
```

주석의 `{kim=2, lee=1}`은 맵의 `toString()`이 돌려주는 문자열이다. 쌍마다 키와 `=`와 값을 적고, 쉼표와 빈칸으로 이어 중괄호로 감싼다.

### 키를 가리는 기준

`Map`이 정한 같은 키의 기준도 `equals`다. 같은 키를 찾는 방법은 구현 클래스가 정하고, 집합의 세 구현 클래스와 하나씩 짝을 이룬다.

| 구현 클래스 | 같은 키를 가리는 방법 | 쌍이 나오는 차례 | 왜 |
|:----|:----|:----|:---|
| `HashMap` | 키의 해시코드로 칸을 고르고 `equals`를 기준으로 가린다 | 정해져 있지 않다 | `HashSet`이 요소를 두는 방법으로 키를 둔다 |
| `LinkedHashMap` | `HashMap`과 같다 | `new LinkedHashMap<>()`으로 만들고 `put`으로 넣으면 키를 처음 넣은 차례. 있는 키의 값을 바꾸어도 자리는 그대로다 | 넣은 차례도 따로 이어 둔다 |
| `TreeMap` | 키의 `compareTo`나 비교자의 `compare`가 0을 돌려주는지 본다 | 앞서는 키부터 | `TreeSet`이 요소를 두는 방법으로 키를 둔다 |

자연 순서를 쓰는 `TreeMap`의 키에는 6절의 `TreeSet`과 같은 조건이 붙는다. 키의 클래스가 `Comparable`을 구현하지 않으면 `put`에서 `ClassCastException`이 나고, 키로 `null`을 넣으면 `NullPointerException`이 난다. `HashMap`은 키로 `null`도 받아들인다.

같은 키인지를 가릴 때 값은 견주지 않는다. 여러 키가 같은 값을 가질 수 있다. `HashMap`에서는 따로 만든 객체라도 넣어 둔 키와 `equals`로 같고 해시코드도 같으면 그 키의 값을 찾는다.

```java
Map<Member, String> roles =
    new HashMap<>();
Member kim = new Member(12, "kim");
roles.put(kim, "lead");
String role =
    roles.get(new Member(12, "?"));
// role은 "lead"
```

`get`에 넘긴 객체는 `kim`이 가리키는 객체와 다른 객체다. 두 객체의 해시코드가 같아서 같은 칸을 고르고, 그 칸에서 `equals`가 참을 돌려주므로 값을 찾는다. 둘째 원리다.

### 키와 값을 차례로 돌기

`Map`은 `Iterable`의 자손이 아니어서 향상된 `for`에 맵을 바로 적을 수 없다.

```java
Map<String, Integer> count =
    new TreeMap<>();
for (String key : count) { }
// 오류: Map은 Iterable이 아니다
```

맵에 든 것을 하나씩 읽으려면 맵이 내주는 컬렉션을 돈다.

| 메서드 | 돌려주는 것 | 왜 |
|:----|:----|:---|
| `keySet()` | 키들을 보여 주는 `Set` | 한 맵에 같은 키는 하나만 있다 |
| `values()` | 값들을 보여 주는 `Collection` | 같은 값이 여럿 있을 수 있다 |
| `entrySet()` | 쌍들을 보여 주는 `Set`. 쌍의 타입은 `Map.Entry`다 | 키와 값을 함께 얻는다 |

```java
Map<String, Integer> count =
    new TreeMap<>();
count.put("lee", 1);
count.put("kim", 2);
String text = "";
for (Map.Entry<String, Integer> e
    : count.entrySet()) {
  text = text + e.getKey()
      + e.getValue() + " ";
}
// text는 "kim2 lee1 "
```

`Map.Entry`는 `Map` 인터페이스 안에 선언된 인터페이스이고, 쌍 하나를 나타낸다. `getKey()`와 `getValue()`로 키와 값을 얻는다.

세 메서드가 돌려주는 컬렉션은 키나 값을 복사해 담은 것이 아니다. 맵에 든 것을 보여 주는 컬렉션이다.

```java
Map<String, Integer> count =
    new TreeMap<>();
count.put("lee", 1);
count.put("kim", 2);
Set<String> keys = count.keySet();
keys.remove("lee");
// count는 {kim=2}
count.put("han", 3);
// keys는 [han, kim]
```

`keys`에서 키를 빼면 맵에서 그 쌍이 빠지고, 맵에 쌍을 넣으면 `keys`에서 그 키가 보인다. 요소를 둔 곳이 맵 하나이기 때문이다. 이 집합에 키를 넣을 수는 없다.

```java
Map<String, Integer> count =
    new TreeMap<>();
Set<String> keys = count.keySet();
keys.add("seo");
// 실행하면
// UnsupportedOperationException
```

키만으로는 쌍을 만들 수 없으므로 이 집합은 `add`를 받아들이지 않는다. `Set`에 `add`가 있어서 컴파일은 된다. 인터페이스에 있는 메서드를 구현이 받아들이지 않을 때 던지는 예외가 `UnsupportedOperationException`이다. 첫째 원리다.

---

## 8. Deque와 PriorityQueue: 꺼내는 차례가 정해진 컬렉션

### 스택과 큐

나중에 넣은 것을 먼저 꺼내는 자료 구조를 스택이라 하고, 먼저 넣은 것을 먼저 꺼내는 자료 구조를 큐라 한다. 여기에서 꺼낸다는 것은 요소를 돌려주면서 컬렉션에서 빼는 일이다. 자바의 `Queue` 인터페이스는 다음에 꺼낼 요소를 다루는 메서드를 정하고, 어느 요소가 다음인지는 구현 클래스가 정한다. 먼저 넣은 것부터 꺼내는 구현도 있고, 앞서는 것부터 꺼내는 구현도 있다. `Deque`는 `Queue`의 자손이고, 앞과 뒤의 두 끝에서 요소를 넣고 꺼내는 컬렉션의 인터페이스다. 어느 끝에서 넣고 어느 끝에서 꺼내는지에 따라 스택으로도 큐로도 쓴다. 구현 클래스로 `ArrayDeque`와 `LinkedList`가 있다.

| 쓰임 | 넣는 메서드 | 꺼내는 메서드 | 왜 |
|:----|:----|:----|:---|
| 스택 | `push(e)`: 앞에 넣는다 | `pop()`: 앞에서 꺼낸다 | 넣은 끝에서 꺼내므로 나중에 넣은 것이 먼저 나온다 |
| 큐 | `offer(e)`: 뒤에 넣는다 | `poll()`: 앞에서 꺼낸다 | 넣는 끝과 꺼내는 끝이 달라서 먼저 넣은 것이 먼저 나온다 |

```java
Deque<String> stack =
    new ArrayDeque<>();
stack.push("a");
stack.push("b");
stack.push("c");
String top = stack.peek();
// top은 "c"
String out = stack.pop();
// out은 "c"
// stack은 [b, a]
```

```java
Deque<String> line =
    new ArrayDeque<>();
line.offer("a");
line.offer("b");
line.offer("c");
String head = line.peek();
// head는 "a"
String out = line.poll();
// out은 "a"
// line은 [b, c]
```

`peek()`은 앞에 있는 요소를 꺼내지 않고 돌려준다. 두 조각에서 넣은 요소와 넣은 차례는 같다. 넣는 끝이 달라서 꺼내는 차례가 반대다.

### 할 수 없을 때 알리는 두 방법

비어 있는 컬렉션에서는 꺼낼 요소가 없고, 담을 수 있는 요소의 수가 정해진 컬렉션은 꽉 차면 더 넣을 수 없다. `Deque`에는 이 두 경우에 예외를 던지는 메서드와 값으로 알리는 메서드가 짝을 지어 있다.

| 하는 일 | 예외를 던지는 메서드 | 값으로 알리는 메서드 | 왜 |
|:----|:----|:----|:---|
| 뒤에 넣기 | `add(e)`, `addLast(e)` | `offer(e)`, `offerLast(e)`: `false`를 돌려준다 | 담을 수 있는 요소의 수가 정해진 구현은 꽉 찰 수 있다 |
| 앞에서 꺼내기 | `remove()`, `removeFirst()`, `pop()` | `poll()`, `pollFirst()`: `null`을 돌려준다 | 비어 있으면 꺼낼 요소가 없다 |
| 앞의 요소 보기 | `element()`, `getFirst()` | `peek()`, `peekFirst()`: `null`을 돌려준다 | 비어 있으면 볼 요소가 없다 |

```java
Deque<String> line =
    new ArrayDeque<>();
String none = line.poll();
// none은 null
String bad = line.pop();
// 실행하면 NoSuchElementException
```

비어 있거나 꽉 찼다는 것을 예외로 받을지 값으로 받을지는 호출하는 쪽이 메서드를 골라서 정한다. 받아들이지 않는 요소를 넘겼을 때에는 `offer`도 예외를 던진다. `ArrayDeque`는 담을 수 있는 요소의 수가 정해져 있지 않아서 `offer`가 `false`를 돌려주는 일이 없다.

`ArrayDeque`에는 `null`을 넣을 수 없다. 넣으면 `NullPointerException`이 난다. `poll()`과 `peek()`이 비어 있다는 뜻으로 `null`을 돌려주므로, `null`이 요소일 수 있으면 두 경우를 가릴 수 없기 때문이다. 7절에서 `get`이 돌려준 `null`의 뜻이 둘이었던 것과 같은 문제를, `ArrayDeque`는 `null`을 받지 않는 것으로 없앴다.

`LinkedList`는 `List`와 `Deque`를 둘 다 구현한다. 객체 하나를 두 인터페이스 타입의 변수로 가리킬 수 있다.

```java
LinkedList<String> both =
    new LinkedList<>();
List<String> asList = both;
Deque<String> asDeque = both;
asDeque.push("kim");
String first = asList.get(0);
// first는 "kim"
```

세 변수는 한 객체를 가리킨다. `asDeque`로 넣은 요소가 `asList`로 보인다. 변수의 타입이 정하는 것은 그 변수로 부를 수 있는 메서드다. `asList`로는 `push`를 부를 수 없고, `asDeque`로는 `get(0)`을 부를 수 없다. 첫째 원리와 셋째 원리가 함께 쓰였다.

### PriorityQueue: 앞서는 요소부터 꺼낸다

`PriorityQueue`는 `Queue`를 구현하지만 넣은 차례대로 꺼내지 않는다.

```java
Queue<Integer> pq =
    new PriorityQueue<>();
pq.offer(3);
pq.offer(1);
pq.offer(2);
int a = pq.poll();
// a는 1
int b = pq.poll();
// b는 2
int c = pq.poll();
// c는 3
```

`poll()`은 들어 있는 요소 가운데 가장 앞서는 것을 꺼낸다. 가장 앞서는 요소가 여럿이면 그 가운데 어느 것이 나올지는 정해져 있지 않다. 누가 앞인지는 요소의 `compareTo`가 정하고, 생성자에 비교자를 넘겼으면 그 비교자가 정한다. 둘째 원리다. 자연 순서를 쓰는 `PriorityQueue`에는 6절의 `TreeSet`처럼 `Comparable`을 구현하지 않은 클래스의 객체를 넣을 수 없다. `null`은 자연 순서를 쓰든 비교자를 쓰든 받아들이지 않는다. 반복자로 도는 차례는 정해져 있지 않아서, 향상된 `for`로 돈 차례는 `poll()`로 꺼내는 차례와 다를 수 있다.

| 구현 클래스 | `poll()`이 꺼내는 요소 | 왜 |
|:----|:----|:---|
| `ArrayDeque`, `LinkedList` | 맨 앞에 있는 요소. `offer`로만 넣었다면 가장 먼저 넣은 요소다 | 뒤에 넣고 앞에서 꺼낸다 |
| `PriorityQueue` | 가장 앞서는 요소 | 요소를 견주어, 가장 앞서는 것을 꺼낼 자리에 둔다 |

---

## 9. 뷰와 복사본

### 배열을 보여 주는 리스트

```java
String[] arr = {"kim", "lee"};
List<String> view = Arrays.asList(arr);
view.set(0, "han");
// arr[0]은 "han"
arr[1] = "seo";
// view는 [han, seo]
```

`String[]`처럼 참조를 담는 배열 `arr`을 넘기면, `Arrays.asList(arr)`가 돌려주는 리스트는 요소를 제 안에 따로 두지 않는다. 받은 배열 `arr`을 요소를 두는 곳으로 쓴다. 이렇게 다른 배열이나 컬렉션에 든 요소를 보여 주는 컬렉션을 뷰라 한다. 리스트로 바꾼 요소는 배열에서 보이고, 배열에서 바꾼 요소는 리스트에서 보인다. 7절의 `keySet()`이 돌려준 집합도 뷰다. `int[]`처럼 기본형 값을 담는 배열을 넘기면 배열의 칸이 요소가 되지 않고, 그 배열 하나를 요소로 가진 리스트가 된다. 리스트의 요소는 참조인데 `int[]`의 칸에 든 것은 참조가 아니기 때문이다. 셋째 원리다.

```java
String[] arr = {"kim", "lee"};
List<String> view = Arrays.asList(arr);
view.add("han");
// 실행하면
// UnsupportedOperationException
```

배열의 길이는 바꿀 수 없다. 그래서 이 리스트는 요소의 수를 바꿀 수 없다. 요소를 더 넣거나 들어 있는 요소를 빼려 하면 `UnsupportedOperationException`이 난다. `add`와 `remove`는 `List`에 있는 메서드여서 컴파일은 된다. 요소의 수를 바꾸지 않는 일은 받아들인다. `set`으로 요소를 바꿀 수 있고 `Collections.sort(view)`로 정렬할 수도 있으며, 정렬한 차례는 배열에서도 보인다. 요소를 어디에 두는지가 할 수 있는 일을 정한다. 첫째 원리다.

### 참조를 복사한 컬렉션

`ArrayList`의 생성자에 컬렉션을 넘기면, 그 컬렉션의 요소를 제 안에 담은 새 리스트가 만들어진다.

```java
String[] arr = {"kim", "lee"};
List<String> view = Arrays.asList(arr);
List<String> copy =
    new ArrayList<>(view);
copy.add("han");
// copy는 [kim, lee, han]
copy.set(0, "seo");
// arr[0]은 "kim"
```

`copy`는 요소를 제 안의 배열에 둔다. 그래서 요소를 더 넣을 수 있고, `copy`에서 바꾼 것이 `arr`에서 보이지 않는다. 복사되는 것은 참조다. 요소가 가리키는 객체는 복사되지 않는다.

```java
List<Member> a = new ArrayList<>();
a.add(new Member(12, "kim"));
List<Member> b = new ArrayList<>(a);
b.add(new Member(7, "lee"));
// a.size()는 1
b.get(0).name = "KIM";
String name = a.get(0).name;
// name은 "KIM"
```

`a`와 `b`는 따로 있는 두 리스트다. `b`에 요소를 넣어도 `a`의 요소 수는 그대로다. 그런데 두 리스트의 0번 요소는 같은 `Member` 객체를 가리킨다. `b`에서 얻은 참조로 이름을 바꾸면 `a`에서 얻은 참조로도 바뀐 이름이 보인다. 셋째 원리다.

### 바꿀 수 없는 컬렉션

```java
List<String> fixed =
    List.of("kim", "lee");
String first = fixed.get(0);
// first는 "kim"
fixed.set(0, "han");
// 실행하면
// UnsupportedOperationException
```

`List.of(...)`는 넘긴 요소를 담은 리스트를 돌려준다. 이 리스트에는 요소를 넣을 수도, 뺄 수도, 다른 요소로 바꿀 수도 없다. 그렇게 하려 하면 `UnsupportedOperationException`이 난다. `Arrays.asList`로 얻은 리스트와 달리 `set`도 정렬도 받아들이지 않는다. 요소로 `null`을 넘기면 `NullPointerException`이 난다. `Set.of(...)`와 `Map.of(...)`도 바꿀 수 없는 집합과 맵을 돌려준다.

바꿀 수 없는 리스트를 얻는 방법은 둘 더 있다. 하나는 뷰이고 하나는 복사본이다.

```java
List<String> names = new ArrayList<>();
names.add("kim");
List<String> view =
    Collections.unmodifiableList(names);
List<String> copy = List.copyOf(names);
names.add("lee");
// view는 [kim, lee]
// copy는 [kim]
```

`Collections.unmodifiableList(names)`가 돌려주는 리스트는 `names`를 보여 주는 뷰다. 이 뷰로는 요소를 넣거나 빼거나 바꿀 수 없지만, `names`로 바꾼 것은 뷰에서 보인다. `List.copyOf(names)`는 그때 `names`에 든 요소를 같은 차례로 담은, 바꿀 수 없는 리스트를 돌려준다. 그 뒤에 `names`에 요소를 넣고 빼고 바꾸어도 이 리스트의 요소는 달라지지 않는다. `List.of`처럼 `null`을 요소로 받지 않아서, 넘긴 컬렉션에 `null`이 들어 있으면 `NullPointerException`이 난다. `List.of`나 `List.copyOf`로 얻은 리스트를 넘기면 새로 만들지 않고 그 리스트를 그대로 돌려줄 수도 있다.

| 얻는 방법 | 요소를 두는 곳 | 넣고 빼기 | `set`으로 바꾸기 | 왜 |
|:----|:----|:----|:----|:---|
| `Arrays.asList(arr)` | 받은 배열 | 못 한다 | 한다. 배열에서도 보인다 | 배열의 길이는 바꿀 수 없고 칸의 내용은 바꿀 수 있다 |
| `new ArrayList<>(c)` | 새 리스트 안 | 한다 | 한다. `c`에서는 보이지 않는다 | 참조를 복사해 따로 담았다 |
| `List.of(...)` | 돌려준 리스트 안 | 못 한다 | 못 한다 | 바꿀 수 없는 리스트다 |
| `List.copyOf(c)` | 돌려준 리스트 안 | 못 한다 | 못 한다 | `c`를 바꾸어도 달라지지 않는다 |
| `Collections.unmodifiableList(list)` | 받은 리스트 | 이 뷰로는 못 한다 | 이 뷰로는 못 한다 | `list`를 바꾸면 뷰에서 보인다 |

어느 리스트이든 담은 것은 참조다. 바꿀 수 없는 리스트가 막는 것은 리스트에 든 참조를 넣고 빼고 바꾸는 일이다. 요소가 가리키는 객체의 필드를 바꾸는 일은 막지 못한다. 셋째 원리다.

---

## 10. 실행을 따라가기

출석부에서 참가자 명단과 이름표를 만드는 프로그램이다. 6절에서 `Comparable`을 구현한 `Member` 클래스와 함께 컴파일한다.

```java
// Club.java
import java.util.*;

public class Club {
  public static void main(
      String[] args) {
    Member kim = new Member(12, "kim");
    Member lee = new Member(7, "lee");
    List<Member> log =
        new ArrayList<>();
    log.add(kim);
    log.add(lee);
    log.add(new Member(12, "kim"));
    Set<Member> seen =
        new HashSet<>(log);
    Map<Integer, String> names =
        new TreeMap<>();
    for (Member m : log) {
      names.put(m.id, m.name);
    }
    lee.name = "LEE";
    String line = log.size()
        + " " + seen.size()
        + " " + names
        + " " + log.get(1).name;
    System.out.println(line);
  }
}
```

`main`이 하는 일을 차례대로 따라가면 이렇다.

| 차례 | 식 | 하는 일 | 그 뒤의 모습 | 왜 |
|:----|:----|:----|:----|:---|
| 1 | `log.add(kim)`, `log.add(lee)` | 두 변수에 든 참조를 리스트의 맨 뒤에 차례로 넣는다 | `log`의 0번 요소와 `kim`이, 1번 요소와 `lee`가 같은 객체를 가리킨다 | 컬렉션이 담는 것은 참조다 |
| 2 | `log.add(new Member(12, "kim"))` | 따로 만든 객체의 참조를 넣는다 | `log`의 요소는 셋이다 | `ArrayList`는 같은 요소가 있는지 묻지 않고 넣는다 |
| 3 | `new HashSet<>(log)` | `log`의 요소를 차례로 집합에 넣는다 | `seen`의 요소는 둘이다 | 2번 요소는 0번 요소와 해시코드가 같아 같은 칸을 고르고, `equals`가 참이어서 들어가지 않는다 |
| 4 | `for (Member m : log)` | 반복자로 `log`의 요소를 0번부터 돈다 | 본문이 세 번 실행된다 | 요소를 도는 일은 `ArrayList`가 만든 반복자가 맡는다 |
| 5 | `names.put(m.id, m.name)` | `int`인 `m.id`를 박싱해 키로 쓰고, `m.name`에 든 참조를 값으로 넣는다 | `names`는 `{7=lee, 12=kim}`이다 | 키 12로 두 번 불러서 쌍은 둘이다. 둘째로 부를 때 넘긴 값도 같은 문자열 `"kim"`의 참조다. `TreeMap`은 키를 `compareTo`로 견주어 앞서는 것부터 둔다 |
| 6 | `lee.name = "LEE"` | `lee`가 가리키는 객체의 `name`에 다른 문자열의 참조를 넣는다 | `log.get(1).name`은 `"LEE"`이다. `names`에서 키 7의 값은 `"lee"` 그대로다 | 리스트는 그 `Member` 객체의 참조를 담았고, 맵은 `put`을 부를 때 그 객체의 `name`에 들어 있던 문자열의 참조를 담았다 |
| 7 | `log.size() + " " + ...` | 네 값을 빈칸으로 잇는다 | `line`은 `"3 2 {7=lee, 12=kim} LEE"`이다 | 맵은 `toString()`이 돌려준 문자열로 이어진다 |

세 원리가 이 프로그램에 모두 들어 있다. 변수 `log`, `seen`, `names`의 타입은 인터페이스이고, 객체는 `ArrayList`, `HashSet`, `TreeMap`으로 만들었다. 리스트에는 세 번의 출석이 모두 들어가고 집합에는 두 회원만 남은 것은, `ArrayList`는 같은 요소도 받아들이고 `Set`은 같은 요소를 두 번 담지 않기 때문이다. 같은 요소를 찾으려고 `HashSet`은 해시코드로 칸을 골랐고, `TreeMap`은 키를 견주어 자리를 정했다. 첫째 원리다. 3번에서 집합이 같은 회원을 가린 기준과 5번에서 맵이 키를 놓은 순서는 `Member`의 `hashCode`와 `equals`, `Integer`의 `compareTo`가 정했다. 둘째 원리다. 6번에서 변수 `lee`로 바꾼 이름이 리스트에서 얻은 참조로 보이고 맵에 넣어 둔 값은 그대로인 것은, 리스트가 담은 것이 `Member` 객체의 참조이고 맵이 담은 것이 그때 `name`에 들어 있던 문자열의 참조이기 때문이다. 셋째 원리다.

---

## 핵심 정리

| 항목 | 핵심 | 왜 |
|:----|:----|:---|
| 컬렉션 | 여러 객체의 참조를 모아 담고, 넣고 찾고 빼는 메서드를 가진 객체다 | 요소의 수가 달라지는 자료를 다룬다 |
| 인터페이스와 구현 클래스 | 인터페이스 타입의 변수로 그 인터페이스를 구현한 클래스의 객체를 가리킨다. 변수의 타입이 부를 수 있는 메서드를 정한다 | 다루는 방법은 인터페이스가 정하고 요소를 두는 방법은 구현 클래스가 정한다 |
| 요소의 타입 | 꺾쇠 안에 요소의 타입을 적는다. 기본형은 적을 수 없다 | 컬렉션이 담는 것은 참조다. `int` 값은 `Integer` 객체로 박싱되어 들어간다 |
| `ArrayList` | 요소를 배열에 차례로 둔다. 가운데에 넣고 빼면 뒤의 요소의 번호가 달라진다 | 번호는 요소가 아니라 자리에 붙어 있다 |
| `LinkedList` | 요소마다 노드를 만들어 참조로 잇는다. `List`와 `Deque`를 둘 다 구현한다 | 노드에는 번호가 없어서 `get(i)`는 끝에서부터 따라간다 |
| `contains`, `indexOf`, `remove(o)` | 리스트는 요소를 차례로 견주어 `equals`를 기준으로 같은 것을 찾는다 | 같음의 기준은 요소의 클래스가 정한다 |
| `remove(1)` | 정수를 담은 리스트에서는 1번 요소를 뺀다 | 박싱이나 언박싱 없이 부를 수 있는 메서드가 먼저 골라진다. `int`인 `1`에는 `remove(int)`가 맞는다 |
| `Iterator` | `hasNext()`와 `next()`로 요소를 하나씩 읽는다. 읽은 요소는 컬렉션에 남아 있다. `Iterable`을 도는 향상된 `for`가 반복자를 쓴다 | 요소를 도는 방법이 구현 클래스마다 다르다 |
| 도는 중에 바꾸기 | 컬렉션의 메서드로 요소를 넣고 빼면 `ConcurrentModificationException`이 날 수 있다. 반복자의 `remove()`는 마지막으로 `next()`가 돌려준 요소를 한 번 뺀다 | 반복자가 기억한 차례와 컬렉션의 모습이 어긋난다 |
| `Set` | 같은 요소를 두 번 담지 않는다. 이미 같은 요소가 있어서 넣지 않으면 `add`는 `false`를 돌려준다 | 같음의 기준은 `equals`다. 같은 요소를 찾는 방법은 구현 클래스가 정한다 |
| `HashSet` | 해시코드로 칸을 고르고 그 칸에서 `equals`를 기준으로 가린다. 도는 차례는 정해져 있지 않다 | `equals`가 참인 두 객체의 해시코드가 다르면 같은 요소를 찾지 못할 수 있다 |
| 넣은 뒤에 바꾸기 | 해시코드나 순서로 자리를 정하는 집합과 맵에서, 그 기준에 쓰는 필드를 바꾸면 들어 있는 요소나 키를 찾지 못할 수 있다 | 넣을 때 정한 자리와 찾을 때 보는 자리가 달라진다 |
| `Comparable` | `compareTo`의 부호로 누가 앞인지를 답한다. 이 순서가 자연 순서다 | 순서를 요소의 클래스가 정한다 |
| `Comparator` | `compare`의 부호로 누가 앞인지를 답하는 비교자다 | 자연 순서와 다른 순서를 별도의 객체로 넘긴다 |
| 정렬 | `Collections.sort(list)`와 `list.sort(c)`는 받은 리스트의 요소를 다시 놓는다. `compareTo`나 `compare`가 0인 요소의 차례는 그대로다 | 순서의 답은 `compareTo`나 비교자에게서 얻는다 |
| `TreeSet` | 견주어 정한 자리에 요소를 둔다. 견준 답이 0이면 같은 요소로 본다 | 순서로 같은 요소를 가리므로, 순서와 `equals`가 어긋나면 `Set`의 약속과 다르게 움직이고 `HashSet`과 요소의 수가 달라질 수 있다 |
| `Map` | 키로 값을 찾는다. `put`은 같은 키가 있으면 값을 바꾼다 | 한 키에 값은 하나다 |
| `get`의 `null` | 키가 없을 때에도, 값이 `null`일 때에도 `null`을 돌려준다 | `containsKey`로 가린다 |
| `keySet()`, `values()`, `entrySet()` | 맵에 든 것을 보여 주는 컬렉션을 돌려준다 | 맵은 `Iterable`이 아니어서 이 컬렉션을 돈다 |
| `Deque` | 앞에 넣고 앞에서 꺼내면 스택, 뒤에 넣고 앞에서 꺼내면 큐다 | 두 끝에서 넣고 꺼낸다 |
| `Deque`의 두 벌의 메서드 | 비어 있거나 꽉 차서 할 수 없을 때 예외를 던지는 것과 `null`이나 `false`를 돌려주는 것이 있다 | 어느 쪽으로 알릴지를 호출하는 쪽이 고른다 |
| `PriorityQueue` | `poll()`이 가장 앞서는 요소를 꺼낸다. 반복자의 차례는 정해져 있지 않다 | 약속하는 것은 `poll()`이 꺼내는 요소가 가장 앞선다는 것이다 |
| 뷰 | `Arrays.asList(arr)`, `keySet()`, `Collections.unmodifiableList(list)`는 다른 곳에 든 요소를 보여 준다 | 원본을 바꾸면 뷰에서 보인다. 뷰가 받아들이는 변경은 원본에서도 보인다 |
| 복사본 | `new ArrayList<>(c)`와 `List.copyOf(c)`가 돌려준 리스트는 그 뒤에 `c`에 요소를 넣고 빼도 달라지지 않는다. 원본과 복사본의 요소는 같은 객체를 가리킨다 | 복사되는 것은 참조이고, 요소가 가리키는 객체는 복사되지 않는다 |
| `UnsupportedOperationException` | 인터페이스에 있는 메서드를 구현이 받아들이지 않을 때 던진다 | 인터페이스에 선언된 메서드여서 호출은 컴파일되고, 받아들이지 않는다는 것은 실행할 때 드러난다 |

{{< callout type="info" >}}
**용어 정리**
- **컬렉션**: 여러 객체의 참조를 모아 담고, 넣고 찾고 빼는 메서드를 가진 객체
- **컬렉션 프레임웍**: 컬렉션을 다루는 인터페이스와 구현 클래스, 그리고 정렬처럼 컬렉션에 두루 쓰는 메서드를 묶어 부르는 이름
- **요소**: 컬렉션에 든 참조 하나하나
- **구현 클래스**: 인터페이스를 구현한 클래스. 요소를 두는 방법을 정한다
- **`List`**: 요소에 차례가 있고 번호로 요소를 고르는 컬렉션의 인터페이스
- **`Set`**: 같은 요소를 두 번 담지 않는 컬렉션의 인터페이스
- **`Map`**: 키와 값의 쌍을 담고 키로 값을 찾는 인터페이스
- **키와 값**: 맵에 든 쌍의 두 쪽. 키로 찾고 값을 얻는다
- **노드**: `LinkedList`에서 요소의 참조와 앞뒤 노드의 참조를 담는 객체
- **반복자**: 컬렉션의 요소를 하나씩 차례로 돌려주는 객체. 타입은 `Iterator`다
- **박싱과 언박싱**: 기본형 값이 래퍼 객체의 참조로 바뀌는 변환과 그 반대의 변환
- **해시코드**: `hashCode()`가 돌려주는 `int` 값. `HashSet`과 `HashMap`이 칸을 고르는 데 쓴다
- **자연 순서**: 클래스의 `compareTo`가 정하는 순서
- **비교자**: 두 객체를 받아 누가 앞인지를 답하는 객체. 타입은 `Comparator`다
- **정렬**: 요소를 앞서는 것부터 차례로 다시 놓는 일
- **스택**: 나중에 넣은 것을 먼저 꺼내는 자료 구조
- **큐**: 먼저 넣은 것을 먼저 꺼내는 자료 구조
- **`Queue`**: 다음에 꺼낼 요소를 다루는 컬렉션의 인터페이스. 어느 요소가 다음인지는 구현 클래스가 정한다
- **`Deque`**: 앞과 뒤의 두 끝에서 넣고 꺼내는 컬렉션의 인터페이스
- **뷰**: 다른 배열이나 컬렉션에 든 요소를 보여 주는 컬렉션
- **바꿀 수 없는 컬렉션**: 요소를 넣고 빼고 바꾸는 일을 받아들이지 않는 컬렉션. 그렇게 하려 하면 `UnsupportedOperationException`이 난다
{{< /callout >}}
