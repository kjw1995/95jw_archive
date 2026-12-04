---
title: "Chapter 09. java.lang 패키지와 유용한 클래스"
date: 2026-02-07
weight: 9
---

`"hello" == "hello"`는 왜 `true`인데 `new String("hello")`끼리는 `false`인가. `String`은 왜 바꿀 수 없게 만들어졌나. `println(tv)`는 왜 `Tv@1b6d3586` 같은 문자열을 찍고, `Object`의 메서드는 언제 재정의해야 하나. `Integer` 127끼리는 `==`가 `true`인데 128에서는 왜 결과가 달라질 수 있나. 이 질문들의 답은 전부 `java.lang` 패키지에 있다. 자바 프로그램의 가장 기본이 되는 클래스들이 모인 곳이라, 컴파일러가 `import java.lang.*;`를 저절로 넣어 준다. `String`과 `System`을 import 없이 써 온 이유다. 원리는 셋이다. 첫째, **"같다"는 것은 클래스가 정의하고, 정의했으면 해시도 같은 기준이어야 한다.** `Object`의 기본은 `==`이고, `String`이 내용으로 비교되는 것은 재정의했기 때문이며, `equals()`와 `hashCode()`가 어긋나면 해시 자료구조가 틀린다. 둘째, **값처럼 쓰이는 객체는 불변으로 만들고, 불변이라서 공유할 수 있다. 그래도 `==`가 맞는 것은 우연이니 비교는 언제나 `equals()`다.** 문자열 풀과 `Integer` 캐시가 그 공유이고, 그 둘이 첫 질문과 마지막 질문의 답이다. 셋째, **고쳐야 하는 문자열은 가변 버퍼로, 계산은 기본형으로 한다. 컴파일러가 대신 넣어 주는 변환에는 보이지 않는 객체가 있다.** `StringBuilder`가 `+=`를 대신하고, `null` 래퍼를 언박싱할 때의 예외와 반복문 박싱이 만드는 객체들이 그 그림자다. `Object`, `String`, `StringBuilder`, `Math`, 래퍼 클래스 다섯을 이 세 원리로 본다.

---

## 1. Object: 모든 객체의 공통 약속

| 메서드 | 약속 | 기본 구현 | 왜 기본이 그런가 |
|:-----|:-----|:-------|:-----------|
| `equals(Object)` | 다른 객체와 같은지 | `==`. 같은 인스턴스인가 | 클래스가 정하기 전까지는 "다른 인스턴스는 다르다"가 가장 안전하다 |
| `hashCode()` | 해시 기반 자료구조에서 쓸 정수 | 인스턴스마다 다르려고 하는 값 | `equals`가 `==`이니 해시도 인스턴스 단위 |
| `toString()` | 자신을 설명하는 문자열 | `클래스이름@해시코드` | 내용을 모르니 정체만 적는다 |
| `clone()` | 자신의 복사본 | `Cloneable`이면 필드를 그대로 복사한 새 인스턴스, 아니면 예외. `protected` | 가장 단순한 복사. 깊은 복사는 클래스만 안다 |
| `getClass()` | 자신의 클래스 정보 | 실행 중의 실제 클래스 | `final`이라 재정의 불가. 거짓말할 수 없어야 한다 |
| `wait()`, `notify()`, `notifyAll()` | 스레드 사이의 대기와 신호 | `final`. 스레드를 다룰 때 쓴다 | 모든 객체가 모니터가 될 수 있다 |
| `finalize()` | 더는 닿을 수 없다고 판단된 객체에 JVM이 부를 수 있는 메서드 | 쓰지 않는다. 제거 예정으로 표시됐다. 자원 정리는 `try-with-resources`로 | 언제 불릴지, 불리기는 할지 보장이 없다 |

`Object`는 클래스 계층의 맨 위에 있고, 다른 모든 클래스는 그 자손이다. `Object`에는 인스턴스 변수가 없고 `public`과 `protected` 메서드만 열한 개(`wait`의 오버로드 셋 포함) 있는데, 그 메서드들은 "자바의 모든 객체는 최소한 이것은 할 수 있다"는 약속이다. 기본 구현은 "인스턴스가 다르면 다른 객체"라는 가장 보수적인 정의다. 그것으로 충분한 클래스도 있지만, 값으로 비교되어야 하는 클래스는 앞의 셋을 재정의한다. 이 절은 그 셋이 핵심이고, 첫째 원리의 자리다.

### 1.1 equals: 같음의 기준을 정한다

```java
public boolean equals(Object obj) {
    return this == obj;   // Object
}
```

```java
Object a = new Object();
Object b = new Object();
boolean r1 = a.equals(b);  // false

String s1 = new String("hello");
String s2 = new String("hello");
boolean r2 = s1 == s2;       // false
boolean r3 = s1.equals(s2);  // true
```

`Object`의 `equals()`는 `==`와 같다. 참조형의 `==`는 두 참조가 같은 인스턴스를 가리키는지(또는 둘 다 `null`인지) 묻는 비교이므로, 자신과 조상 어디에서도 재정의하지 않은 클래스에서 `equals()`는 "같은 인스턴스인가"를 묻는다. `r2`가 `false`인 것은 다른 인스턴스라서, `r3`이 `true`인 것은 `String`이 내용으로 비교하게 재정의했기 때문이다. `String`이 내용으로 비교되는 것은 `String`이 이 메서드를 재정의했기 때문이지 언어의 규칙이 아니다.

```java
public class Person {
    private final long id;
    private final String name;

    Person(long id, String name) {
        this.id = id;
        this.name = name;
    }

    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (obj == null) return false;
        var c = obj.getClass();
        if (c != getClass())
            return false;
        Person other = (Person) obj;
        // 같음의 기준: id
        return id == other.id;
    }

    @Override
    public int hashCode() {
        // 같은 기준으로
        return Long.hashCode(id);
    }
}
```

| 약속 | 뜻 | 왜 지켜야 하나 |
|:-----|:---|:----------|
| 반사성 | `a.equals(a)`는 참 | 자기 자신을 못 찾으면 컬렉션에서 꺼낼 수 없다 |
| 대칭성 | `a.equals(b)`면 `b.equals(a)` | 누가 묻느냐에 따라 답이 다르면 `contains`가 흔들린다 |
| 추이성 | `a.equals(b)`이고 `b.equals(c)`면 `a.equals(c)` | 같음이 사슬로 이어지지 않으면 중복 제거와 검색이 순서에 따라 달라진다 |
| 일관성 | 비교에 쓰는 정보가 바뀌지 않는 한 여러 번 불러도 같다 | 넣을 때와 찾을 때의 답이 같아야 한다 |
| `null`과 다름 | `a.equals(null)`은 거짓 | `null`은 객체가 아니다 |

`equals()`를 재정의한다는 것은 이 클래스에서 무엇이 같음인가를 정하는 일이다. 회원은 이름이 같아도 다른 사람일 수 있으니 `id`로 정했다. 재정의에는 지켜야 할 약속이 있다. 이 약속을 어기면 컬렉션이 이상하게 동작하는데, 이유는 컬렉션이 이 메서드를 믿고 짜여 있기 때문이다.

{{< callout type="info" >}}
`instanceof` 대신 `getClass()`로 비교하는 이유는 대칭성이다. 자손 클래스가 필드를 추가하고 `equals()`를 재정의하면, 조상 쪽 `equals()`는 자손을 같다고 하는데 자손 쪽은 조상을 다르다고 하는 상황이 생긴다. `getClass()`는 정확히 같은 클래스만 같다고 보아 이 문제를 피하지만, 대신 자손 인스턴스가 조상과 절대 같을 수 없게 된다. 둘 중 무엇이 맞는지는 클래스의 의미에 달렸다. 위 `Person`처럼 자손이 생길 수 있는 클래스라면 아예 `final`로 막는 것도 방법이다. 둘 중 하나가 `null`일 수 있는 비교에는 `java.util.Objects.equals(a, b)`를 쓴다.
{{< /callout >}}

### 1.2 hashCode: equals와 반드시 함께

```text
equals가 true  ─▶ hashCode 반드시 같다
hashCode 같다  ─▶ equals는 모른다
                 (충돌이 가능하다)
```

| 방향 | 성립하나 | 왜 |
|:-----|:------|:---|
| `equals` 참 → 해시 같다 | 반드시 | 해시로 칸을 고르고 그 칸에서 `equals`로 확인한다. 칸이 다르면 "없다"가 된다 |
| 해시 같다 → `equals` 참 | 아니다 | 정수는 유한하니 다른 객체가 같은 해시를 가질 수 있다. 충돌은 `equals`가 거른다 |

`hashCode()`는 객체를 정수 하나로 요약한 값이고, `HashMap`이나 `HashSet`이 객체를 어느 칸에 넣을지 정할 때 쓴다. 찾을 때도 먼저 해시코드로 칸을 고른 뒤 그 칸 안에서 `equals()`로 확인한다. 그래서 `equals()`가 참인 두 객체의 해시코드가 다르면, 같은 객체인데 다른 칸을 뒤지거나, 같은 칸이라도 해시가 다르다는 이유로 건너뛰어 "없다"는 답이 나온다. `equals()`를 재정의하면 `hashCode()`도 같은 기준으로 재정의해야 한다는 규칙이 여기서 나온다. 첫째 원리의 뒷반쪽이다. 반대 방향은 성립하지 않아도 된다. 정수는 유한하니 다른 객체가 같은 해시코드를 가질 수 있고, 그 충돌은 `equals()`가 걸러 낸다.

```java
String s1 = new String("abc");
String s2 = new String("abc");
boolean same =
    s1.hashCode() == s2.hashCode();
// true. 내용으로 계산한다
boolean idSame =
    System.identityHashCode(s1)
    == System.identityHashCode(s2);
// 대개 false. 재정의와 무관한 기본 해시
```

기본 구현의 해시코드는 흔히 "주소"라고 설명되지만 정확하지 않다. 객체는 가비지 컬렉션 중에 옮겨질 수 있어 주소가 바뀌는데 해시코드는 바뀌면 안 된다. 그래서 HotSpot은 해시코드가 처음 요청될 때 값을 하나 정해(기본 설정은 스레드마다 두는 의사 난수 생성기) 보관해 두고(보통 객체 헤더에), 그 뒤로는 그 값을 돌려준다. 값을 어떻게 만들지는 JVM이 정할 일이고, 다른 인스턴스가 같은 값을 가질 수도 있다. 재정의하지 않은 클래스의 해시코드는 "인스턴스마다 다르려고 노력하는 값"이지 유일함을 보장하는 값이 아니다.

{{< callout type="info" >}}
`equals()`와 `hashCode()`를 직접 쓰는 일은 줄어들고 있다. 여러 필드를 묶을 때는 `Objects.hash(a, b)`가 편하다. 단, `equals()`가 비교하는 필드만 넣는다. `Person`처럼 `id`로만 같음을 정했는데 `name`까지 해시에 넣으면 같은 `id`를 가진 두 객체의 해시가 달라져 계약을 어길 수 있다. Java 16의 `record`는 선언한 모든 컴포넌트를 기준으로 `equals()`, `hashCode()`, `toString()`을 자동으로 만들어 준다. 좌표나 금액처럼 "값이 같으면 같은 것"인 클래스라면 `record`가 첫 번째 선택이다.
{{< /callout >}}

### 1.3 toString: 자신을 설명한다

```java
public String toString() { // Object
    return getClass().getName() + "@"
        + Integer.toHexString(
            hashCode());
}
```

```java
public class Card {
    private final String suit;
    private final int number;

    Card(String suit, int number) {
        this.suit = suit;
        this.number = number;
    }

    @Override
    public String toString() {
        return suit + " " + number;
    }
}

var c = new Card("SPADE", 1);
System.out.println(c);   // SPADE 1
```

`println(tv)`가 `Tv@1b6d3586` 같은 문자열을 찍는 이유가 이 기본 구현이다. `@` 뒤는 주소가 아니라 해시코드를 16진수로 적은 것이다. 클래스 이름과 해시코드뿐이라 무엇이 들어 있는지는 알 수 없다. `println(Object)`과 문자열 연결이 객체를 문자열로 바꿀 때 `toString()`을 부르고, 로그와 디버거도 대개 이것을 쓴다. 그래서 값을 가진 클래스는 재정의해 두면 그 값이 어디서든 보인다. 재정의하지 않은 클래스의 로그를 뒤지는 것만큼 답답한 일도 없다.

### 1.4 clone: 복사본을 만든다

```java
// 표시 인터페이스. 메서드가 없다
public class Deck implements Cloneable {
    int[] cards = {1, 2, 3};
    // clone()은 아래에
}
```

```java
// Deck 안의 메서드
@Override
public Deck clone() {
    // public으로 열고 타입을 좁힌다
    try {
        var copy = (Deck) super.clone();
        // 여기까지는 얕은 복사본
        copy.cards = cards.clone();
        // 참조 필드는 따로 복사한다
        return copy;
    } catch (
        CloneNotSupportedException e) {
        // Cloneable이니 일어나지 않는다
        throw new AssertionError(e);
    }
}
```

| `clone()`의 이상한 점 | 왜 그렇게 됐나 | 대가 |
|:----------------|:----------|:-----|
| `Cloneable`에 메서드가 없는데 구현 안 하면 예외 | "복사해도 되는 클래스"를 클래스가 표시하게 하려 했다 | 인터페이스가 약속이 아니라 표시로 쓰인다 |
| `protected`라 재정의해 `public`으로 열어야 한다 | 표시한 클래스만 바깥에 복사를 허용한다 | 보일러플레이트 |
| 생성자를 거치지 않는다 | 필드 값을 그대로 옮겨 새 인스턴스를 만든다 | `final` 필드와 어울리지 않고, 생성자의 검증을 거치지 않는다 |

`Object.clone()`은 인스턴스의 필드를 그대로 복사한 새 인스턴스를 만든다. 클래스가 `Cloneable`을 구현하지 않았으면 `CloneNotSupportedException`을 던진다. 배열의 `clone()`처럼 얕은 복사라서, 참조 필드는 같은 객체를 가리킨다. `cards`처럼 원소가 기본형인 배열은 배열만 복제하면 원본과 공유하지 않는다. `Card[]`처럼 참조형 배열은 복제해도 원소 객체를 함께 가리키므로, 독립시켜야 할 가변 원소까지 따로 복사해야 깊은 복사가 된다. 이 설계는 "복사 가능한 클래스인지를 클래스가 표시하게" 하려는 의도였지만, 생성자를 거치지 않고 인스턴스를 만드는 방식이라 `final` 필드와 어울리지 않고 예외 처리도 번거롭다. 위 `cards`가 `final`이었다면 새 배열을 대입할 수 없었다. 그래서 요즘은 복사 생성자나 `static` 복사 메서드를 더 권한다.

### 1.5 getClass: 실행 중의 클래스 정보

```java
Card card = new Card("HEART", 3);
var c1 = card.getClass();  // 인스턴스
var c2 = Card.class;       // 리터럴
var c3 = Class.forName("com.ex.Card");
// 이름으로. 실행 중에 문자열로 찾는다
// Card가 com.ex 패키지에 있다고 가정

String n = c1.getName();   // 전체 이름
var sup = c1.getSuperclass();
// class java.lang.Object
```

| 얻는 법 | 언제 | 왜 셋인가 |
|:------|:-----|:-------|
| `card.getClass()` | 인스턴스가 있을 때 | 변수의 타입이 아니라 실제 클래스를 알아야 할 때 |
| `Card.class` | 클래스 이름을 코드에 적을 수 있을 때 | 컴파일 때 정해진다 |
| `Class.forName("com.ex.Card")` | 이름이 실행 중에 정해질 때 | 설정 파일의 클래스 이름으로 구현을 고르는 식. 없으면 checked 예외인 `ClassNotFoundException`, 찾으면 클래스를 초기화한다 |

`getClass()`는 참조 변수의 타입이 아니라 실제 인스턴스의 클래스를 돌려준다. `Parent p = new Child()`일 때 `p.getClass()`는 `Child`다. 돌려주는 `Class` 객체는 JVM이 클래스를 정의할 때(보통 클래스 로더가 `.class` 파일을 읽어 올릴 때) 만들고, 한 클래스(정확히는 이름과 그것을 정의한 로더의 조합)에 하나뿐이다. 그래서 `c1 == c2`가 `true`다. 이 객체를 통해 클래스의 필드, 메서드, 생성자를 실행 중에 조사하고 호출하는 것이 리플렉션이고, 프레임워크가 애너테이션을 읽어 동작하는 바탕이다.

---

## 2. String: 값처럼 쓰이는 객체

### 2.1 왜 바꿀 수 없게 만들었나

```java
String a = "hello";
String b = a + " world";   // 새 String
// a는 여전히 "hello"
```

| 불변이라서 얻는 것 | 설명 | 왜 불변이어야 가능한가 |
|:-------------|:-----|:---------------|
| 안전 | 파일 경로, URL, 접속 정보가 넘겨진 뒤에 바뀌지 않는다 | 검사한 뒤에 바뀌면 검사가 무의미하다 |
| 공유 | 여러 스레드가 동기화 없이 나눠 쓴다 | 바뀌지 않으니 경쟁이 없다 |
| 해시 캐시 | 해시코드를 한 번 계산해 저장해 둔다 | 내용이 고정이라 값이 안 바뀐다. `HashMap`의 키로 빠르다 |
| 풀 | 같은 내용의 문자열을 하나의 객체로 공유한다 (2.2절) | 한쪽이 바꾸면 다른 쪽도 바뀌는 일이 없다 |

둘째 원리다. `String`은 객체이지만 자바는 이것을 값처럼 다루고 싶어 했다. 그래서 만들어진 뒤 내용을 바꿀 수 없는 불변 객체로 설계했고, `final` 클래스라 자손이 그 성질을 깨지도 못한다. 값처럼 쓰이는 타입은 불변으로 만든다는 원칙을 표준 라이브러리의 가장 기본 타입이 보여 주는 셈이다. 안에는 문자를 담는 배열이 있지만 밖으로는 절대 새지 않는다. Java 9의 Compact Strings 이후 그 배열은 `byte[]`이고, OpenJDK는 기본 설정에서 모든 문자가 Latin-1 범위면 코드 단위당 1바이트, 아니면 UTF-16으로 코드 단위당 2바이트를 쓴다. 서로게이트 쌍으로 적는 문자는 코드 단위가 둘이라 4바이트다. 가변이던 `java.util.Date`의 문제를 겪고 나서 Java 8의 날짜 API(`java.time`)가 불변으로 설계된 것도 같은 교훈이다.

### 2.2 리터럴과 문자열 풀

```java
String s1 = "hello";
String s2 = "hello";
String s3 = new String("hello");
String s4 = new String("hello");

boolean r1 = s1 == s2;       // true
boolean r2 = s3 == s4;       // false
boolean r3 = s3.equals(s4);  // true
```

```text
힙
 풀에 등록됨     풀 밖
┌──────────┐    ┌──────────┐
│ "hello"  │    │ "hello"  │◀─ s3
└──────────┘    └──────────┘
  ▲      ▲      ┌──────────┐
  s1     s2     │ "hello"  │◀─ s4
                └──────────┘
```

| 식 | `== s1` | 왜 |
|:---|:-------:|:---|
| `"hello"` | `true` | 같은 내용의 리터럴은 언제나 같은 인스턴스다. 처음 쓰일 때 풀의 객체로 연결된다 |
| `"hel" + "lo"` | `true` | 상수끼리의 연결은 컴파일 때 `"hello"`로 접힌다 |
| `new String("hello")` | `false` | 풀을 거치지 않고 힙에 새 객체를 만든다 |
| `s1 + ""` | `false` | 상수가 아닌 연결이라 실행 중에 새 문자열을 만든다 |
| `d.intern()` | `true` | 풀에 같은 내용이 있으면 그 객체를, 없으면 `d`를 풀에 넣고 돌려준다 |

불변이기 때문에 가능한 최적화가 문자열 풀이다. 언어는 같은 내용의 문자열 리터럴이 언제나 같은 인스턴스를 가리킨다고 정해 두었고, JVM은 풀에 하나만 두고 공유하는 방식으로 이를 지킨다. 언제 풀에 넣는지는 JVM이 정할 일이고(HotSpot은 리터럴이 처음 쓰일 때 연결한다), 풀의 문자열도 Java 7부터 일반 객체처럼 힙에 있다. 바뀔 수 없으니 공유해도 안전하다. `"hello" == "hello"`가 `true`인 이유이며, 동시에 그 결과에 기대면 안 되는 이유이기도 하다. `new String("hello")`는 풀을 거치지 않고 힙에 새 객체를 만들고, 실행 중에 만들어진 문자열(입력값, 연결 결과)도 풀에 없다. 같은 내용인데 `==`가 `false`인 경우가 얼마든지 있으므로 문자열 비교는 언제나 `equals()`다.

```java
String c = "hel" + "lo"; // 접힌다
// c == s1 은 true
String d = s1 + "";     // 실행 중 생성
// d == s1 은 false
String e = d.intern();   // 풀의 객체
// e == s1 은 true
```

### 2.3 자주 쓰는 메서드

| 메서드 | 하는 일 | 예 | 왜 알아 둘 것 |
|:-----|:------|:---|:---------|
| `length()` | 길이 (`char`, 즉 UTF-16 코드 단위) | `"hello".length()` → `5` | 이모지처럼 서로게이트 쌍으로 적는 문자는 2로 센다 |
| `charAt(i)` | i번째 `char` (코드 단위) | `"abc".charAt(0)` → `'a'` | 배열처럼 0부터 |
| `substring(a, b)` | a부터 b 앞까지 | `"hello".substring(0, 3)` → `"hel"` | 끝 인덱스는 빼고. `copyOfRange`와 같다 |
| `indexOf(s)` | 처음 나오는 위치. 없으면 -1 | `"hello".indexOf("ll")` → `2` | 없음을 예외가 아니라 -1로 |
| `contains(s)` | 포함 여부 | `"hello".contains("ell")` → `true` | `indexOf(s) >= 0`의 이름 |
| `replace(a, b)` | 바꾼 새 문자열 | `"aabb".replace('a', 'c')` → `"ccbb"` | 원본은 그대로. 반환값을 받아야 한다 |
| `trim()`, `strip()` | 양끝 공백 제거 | `" hi ".trim()` → `"hi"` | `trim`은 코드 값 32 이하를, `strip`은 `Character.isWhitespace`가 참인 문자를 지운다 (Java 11) |
| `toUpperCase()`, `toLowerCase()` | 대소문자 | `"abc".toUpperCase()` → `"ABC"` | 기본 로케일을 따른다. 터키어 로케일에서 `"title"`은 `"TİTLE"`이 된다. 식별자나 키에는 `Locale.ROOT`를 준다 |
| `split(regex)` | 정규식으로 나눠 배열로 | `"a,b".split(",")` → `["a", "b"]` | 인자가 정규식이라 `.`은 `"\\."`. 끝의 빈 문자열은 버린다 (`"a,b,,"`도 둘). 남기려면 `split(",", -1)` |
| `String.join(d, ...)` | 구분자로 잇기 | `String.join("-", "a", "b")` → `"a-b"` | 반복문 없이 |
| `compareTo(s)` | 사전순 비교 | `"a".compareTo("b")` → 음수 | 정렬의 기준. 처음 다른 `char` 값으로 순서를 정하므로, 영문은 대문자가 소문자보다 앞선다 |
| `equalsIgnoreCase(s)` | 대소문자 무시 비교 | `"Hi".equalsIgnoreCase("hi")` → `true` | 새 문자열을 만들지 않고 글자마다 비교한다 |

```java
String line = "  KEY=Value  ";
String normalized = line.trim()
    .toLowerCase(Locale.ROOT);
// 원본 line은 그대로다
String[] parts = normalized.split("=");
// ["key", "value"]
```

변환 메서드는 원본을 절대 바꾸지 않는다는 점을 다시 강조해 둔다. 바뀔 것이 없으면 같은 객체를 돌려줄 수도 있지만, 결과는 언제나 반환값으로만 나온다. `line.trim()`을 부르고 결과를 받지 않으면 아무 일도 일어나지 않는다. 불변이니 당연하지만 가장 흔한 실수다.

```java
String empty = "";   // 길이 0. 된다
char c = '';         // 컴파일 오류
// 문자는 반드시 하나여야 한다
```

빈 문자열은 있어도 빈 문자는 없다. javac는 "empty character literal"로 거절한다. `char`는 UTF-16 코드 단위 하나를 담는 값이라 언제나 무언가 하나가 들어 있고, "없음"을 따로 표현할 수 없다. `String`은 길이를 가진 객체라 길이 0이 자연스럽다.

### 2.4 기본형과의 변환

```java
String s = String.valueOf(100); // "100"
String t = 100 + "";             // 같다

int i = Integer.parseInt("100");  // 100
double d = Double.parseDouble("3.14");
int hex = Integer.parseInt("FF", 16);
// 255. 진법을 줄 수 있다
```

문자열을 숫자로 바꾸는 메서드는 5절의 래퍼 클래스에 있다. `Integer.parseInt()`는 형식이 맞지 않거나 `int` 범위를 넘으면 `NumberFormatException`을 던진다. `Double.parseDouble()`은 너무 큰 값을 무한대로, 너무 작은 값을 0으로 바꿀 뿐 예외를 던지지 않는다. 사용자 입력처럼 틀릴 수 있는 문자열이라면 변환을 시도하고 이 예외를 잡아 처리하는 것이 정석이다. `"-12"`, 범위를 넘는 큰 수까지 미리 정확히 검사하기는 어렵기 때문이다. `Integer.valueOf("FF", 16)`처럼 래퍼를 돌려주는 쪽도 진법을 받는다.

---

## 3. StringBuilder: 문자열을 고칠 때

### 3.1 += 반복이 느린 이유

```java
String s = "";
for (int i = 0; i < 10000; i++) {
    s += i;   // 반복마다 새 String
}

StringBuilder sb = new StringBuilder();
for (int i = 0; i < 10000; i++) {
    sb.append(i);   // 버퍼에 이어 쓴다
}
String result = sb.toString();
```

```text
s += i  (반복마다)
  "0" → "01" → "012" → "0123" …
  매번 새 String. 복사량이 누적된다
```

| 방법 | 반복마다 | 총 복사량 | 왜 |
|:-----|:------|:-------|:---|
| `s += i` | 새 `String` | 반복 횟수의 제곱에 비례 (조각 길이가 비슷할 때) | 불변이라 기존 내용을 통째로 복사해 새 객체를 만든다 |
| `sb.append(i)` | 버퍼에 쓰기 | 길이에 비례 | 옮기는 일은 버퍼를 키울 때와 마지막 `toString()` 때뿐이다 (3.2절) |
| 한 식의 `a + b + c` | 한 번에 | 걱정 없음 | 컴파일러가 한 식의 연결을 한 번의 작업으로 만든다. Java 9부터는 `invokedynamic`으로 |

셋째 원리다. `String`이 불변이므로 `s += i`는 기존 문자열과 새 조각을 복사해 합친 새 객체를 만든다. 반복이 만 번이면 문자열이 만 번 새로 만들어지고, 매번 지금까지의 길이만큼 복사하니 총 복사량은 매 단계의 누적 길이를 더한 값, 즉 조각 길이가 비슷하면 반복 횟수의 제곱에 비례한다. `StringBuilder`는 내부에 바꿀 수 있는 배열을 두고 거기에 이어 쓴다. 기존 내용을 옮기는 것은 배열을 키울 때(OpenJDK에서는 Latin-1 밖의 문자가 처음 들어와 내부 표현을 바꿀 때도)와 마지막 `toString()` 때뿐이다. 한 식 안의 `a + b + c`는 걱정할 필요가 없다. 컴파일러가 이런 연결을 한 번에 처리하는 코드로 바꾼다. 다만 그 최적화는 식 하나 안에서만 통한다. 반복문의 `s += i`는 반복마다 별개의 식이라 매번 새 문자열이 생긴다. 그래서 반복문 안에서 누적할 때 `StringBuilder`를 쓴다.

### 3.2 버퍼와 용량

```java
var a = new StringBuilder();    // 16
var b = new StringBuilder(100); // 100
var c = new StringBuilder("hello");
// 용량 16 + 5
```

```text
용량 16 ─▶ 꽉 참 ─▶ 새 배열 34로 교체
            (기존 용량 × 2 + 2)
```

버퍼가 차면 더 큰 배열을 만들어 복사한다. OpenJDK에서 새 용량은 보통 기존 용량의 두 배에 2를 더한 크기이고, 한 번에 그보다 많이 붙이면 필요한 만큼으로 키운다. 이 수치는 구현이 정한 것이지만, 일정 비율로 키운다는 점이 핵심이다. 두 배씩 키우면 교체 횟수가 길이의 로그 규모라서, 0부터 9999까지 만 개의 수(약 3만 9천 글자)를 이어 붙여도 배열 교체는 열두 번이다. 최종 길이를 짐작할 수 있으면 처음부터 그 용량을 주어 교체를 없앨 수 있다.

### 3.3 이어 쓰기와 비교

```java
var sb = new StringBuilder("Hello");
sb.append(" World!")
  .insert(5, ",")
  .replace(7, 12, "Java")
  .reverse();
```

```text
append  ─▶ Hello World!
insert  ─▶ Hello, World!
replace ─▶ Hello, Java!
reverse ─▶ !avaJ ,olleH
```

`append()`, `insert()`, `replace()`, `reverse()` 같은 편집 메서드는 빌더를 고친 뒤 자기 자신을 돌려준다. 그래서 점으로 이어 쓸 수 있는데, 이 반환값은 새 객체가 아니라 같은 객체다. `var sb2 = sb.append("!");`라고 쓰면 `sb2`와 `sb`는 같은 인스턴스를 가리킨다. 원본을 건드리지 않고 결과를 반환값으로만 내는 `String`과 정반대다.

```java
var x = new StringBuilder("abc");
var y = new StringBuilder("abc");
boolean r1 = x.equals(y);  // false
boolean r2 = x.toString()
    .equals(y.toString()); // true
boolean r3 =
    x.compareTo(y) == 0;   // true
```

| 클래스 | `equals()` | 왜 |
|:-----|:----------|:---|
| `String` | 내용 비교 | 불변이라 넣을 때와 찾을 때의 해시가 같다 |
| `StringBuilder` | 재정의 안 함 (`==`) | `Object`의 정의를 그대로 쓴다. 같은 인스턴스만 같다 |

`StringBuilder`는 `equals()`와 `hashCode()`를 재정의하지 않았다. 그래서 내용이 같아도 다른 인스턴스면 다르다. 이 성질이 오히려 안전한 면이 있다. 1.2절에서 본 대로 해시 자료구조는 넣을 때의 해시코드로 칸을 정하는데, 내용 기반 해시를 가진 객체를 키로 넣은 뒤 내용을 바꾸면 해시코드가 달라져 다시 찾지 못할 수 있다. `ArrayList`처럼 내용으로 비교하는 가변 클래스도 있으니, 규칙은 "키로 쓰는 동안에는 `equals()`와 `hashCode()`에 영향을 주는 상태를 바꾸지 않는다"이다. 첫째 원리와 셋째 원리가 만나는 자리다. `StringBuilder`의 내용을 비교하려면 `String`으로 바꾸거나 Java 11부터 생긴 `compareTo()`를 쓴다. 내용이 같은 서로 다른 두 빌더는 `compareTo()`가 0이어도 `equals()`는 `false`라서 둘의 기준이 어긋난다는 점도 알아 둔다. 편집 중인 내용을 키로 쓰고 싶다면 `toString()`으로 그 순간의 값을 고정해 `String`을 키로 쓴다.

### 3.4 StringBuffer와 StringBuilder

| 클래스 | 동기화 | 언제 | 왜 둘인가 |
|:-----|:-----|:-----|:-------|
| `StringBuffer` | 필요한 메서드마다 `synchronized` | 여러 스레드가 같은 인스턴스에 이어 쓸 때 | 먼저 있었다. 안전하지만 동기화 비용이 따른다 |
| `StringBuilder` | 없음 | 그 외 전부. 실무의 대부분 | 한 스레드만 쓰는 흔한 경우에 동기화는 낭비라 Java 5에 추가됐다 |

둘은 주요 편집 기능이 같고, 가장 큰 차이는 동기화다. `StringBuffer`는 같은 인스턴스에 대한 개별 연산을 스레드 안전하게 해 준다. `StringBuffer`가 먼저 있었고, 메서드에 붙은 동기화 비용이 한 스레드만 쓰는 흔한 경우에도 들어가는 것이 낭비라서 Java 5에 `StringBuilder`가 추가됐다. 한 메서드 안에서 만들어 쓰고 버리는 빌더는 다른 스레드가 볼 수 없으니 `StringBuilder`면 된다. 메서드 하나하나가 동기화된다고 해서 "확인하고 이어 쓰기" 같은 여러 호출의 묶음까지 안전해지는 것은 아니라는 점도 기억해 둔다.

---

## 4. Math

```java
int abs = Math.abs(-10);    // 10
int max = Math.max(3, 7);   // 7
double p = Math.pow(2, 10); // 1024.0
double r = Math.sqrt(16);   // 4.0
double x = Math.random();
// 0.0 이상 1.0 미만
int dice = (int) (x * 6) + 1; // 1~6
```

`Math`는 인스턴스가 없다. 생성자가 `private`이고 메서드가 전부 `static`이다. 유틸리티 클래스의 전형인데, 계산에 인스턴스의 상태가 필요 없으니 만들 이유도 없기 때문이다. 셋째 원리의 "계산은 기본형으로"가 가장 분명한 자리다. 인자도 반환값도 전부 기본형이다.

### 4.1 반올림 네 가지

| 메서드 | 하는 일 | `1.5` | `-1.5` | `2.5` | 왜 |
|:-----|:------|:-----|:------|:-----|:---|
| `round()` | 가장 가까운 정수. 정확히 중간이면 양의 무한대 쪽 | `2` | `-1` | `3` | 중간값을 한 방향으로 정해 둔 규칙. 정수 타입을 돌려준다 (`double`이면 `long`, `float`이면 `int`) |
| `rint()` | 가장 가까운 정수. 중간이면 짝수 쪽 | `2.0` | `-2.0` | `2.0` | 통계에서 반올림이 한쪽으로 치우치지 않게 하는 관례 |
| `floor()` | 작은 쪽 정수 | `1.0` | `-2.0` | `2.0` | 내림 |
| `ceil()` | 큰 쪽 정수 | `2.0` | `-1.0` | `3.0` | 올림 |

`round()`만 정수 타입을 돌려주고 나머지는 `double`이다. `round(-1.5)`가 `-1`인 것은 정확히 중간인 값을 언제나 양의 무한대 쪽, 즉 수직선의 오른쪽으로 보내기로 정했기 때문이다. 흔히 `floor(x + 0.5)`와 같다고 설명하지만 정확하지 않다. `0.49999999999999994`에 0.5를 더하면 부동소수점 반올림 때문에 1.0이 되어 `floor`는 1을 주는데, `round()`는 0을 준다. `rint()`가 짝수 쪽으로 가는 것은 통계에서 반올림이 한쪽으로 치우치지 않게 하는 관례다.

```java
double val = 90.7552;
double ok = Math.round(val * 100)
    / 100.0;               // 90.76
long bad = Math.round(val * 100)
    / 100;                 // 90
// 정수 나눗셈이 되어 버린다
```

소수 셋째 자리에서 반올림해 둘째 자리까지 남기려면 100을 곱해 정수로 반올림한 뒤 다시 나눈다. `round()`가 돌려준 `long`을 정수 100으로 나누면 정수 나눗셈이 되어 소수가 버려지므로, `100.0`처럼 한쪽을 `double`로 만들어 나눠야 한다. 이 방법은 이진 부동소수점의 오차를 그대로 안고 있으니, 금액처럼 십진 자릿수가 정확해야 하는 값은 문자열로 만든 `BigDecimal`에 `setScale(2, RoundingMode.HALF_UP)`처럼 반올림 방식을 정해 적용한다.

### 4.2 오버플로우를 잡아 주는 메서드

```java
int a = Integer.MAX_VALUE;
int wrap = a + 1;   // -2147483648
int b = Math.addExact(a, 1);
// ArithmeticException
```

| 메서드 | 넘치면 | 왜 따로 있나 |
|:-----|:-----|:---------|
| `+`, `-`, `*` | 반대쪽 끝으로 돌아간다 | 언어 규칙이 그렇게 정했다. 연산마다 넘침을 검사하지 않는다 |
| `addExact()`, `subtractExact()`, `multiplyExact()`, `negateExact()`, `toIntExact()` | `ArithmeticException` | 검사 비용을 원하는 곳에서만 치른다 (Java 8) |

정수 연산은 넘쳐도 예외를 내지 않는다. 검사 비용을 매번 치르지 않기 위해서다. 그 검사를 원할 때만 하려고 Java 8이 이 메서드들을 두었다. 넘치면 `ArithmeticException`을 던지므로 금액 계산처럼 틀리면 안 되는 곳에 쓴다. 부호를 바꾸는 `negateExact()`도 넘칠 수 있다. `int`는 음수 쪽이 하나 더 많아서 `-Integer.MIN_VALUE`가 `int`에 담기지 않기 때문이다. `StrictMath`라는 쌍둥이 클래스가 있다. `Math`의 함수는 정해진 오차 범위 안에서 JVM이 CPU 명령어 같은 더 빠른 구현을 골라 쓸 수 있어 기계마다 마지막 자리가 다를 수 있는데, `StrictMath`의 `sin`, `log`, `pow` 같은 함수는 정해진 알고리즘(fdlibm)과 같은 결과를 내도록 명세되어 있어 어디서나 같은 비트를 낸다. 실수 계산에서까지 "어디서나 같은 결과"를 원할 때 쓴다.

---

## 5. 래퍼 클래스: 기본형을 객체로

### 5.1 왜 필요한가

| 기본형 | 래퍼 | 기본형 | 래퍼 | 왜 이름이 다른 둘 |
|:-----|:-----|:-----|:-----|:------------|
| `boolean` | `Boolean` | `int` | `Integer` | `int`와 `char`는 축약어라 풀어 썼다 |
| `char` | `Character` | `long` | `Long` | |
| `byte` | `Byte` | `float` | `Float` | |
| `short` | `Short` | `double` | `Double` | |

| 래퍼가 하는 일 | 예 | 왜 |
|:----------|:---|:---|
| 기본형을 객체 자리에 넣는다 | `ArrayList<Integer>` | 컬렉션과 지네릭스는 참조형만 받는다 |
| 그 타입의 도구를 모아 둔다 | `Integer.MAX_VALUE`, `MIN_VALUE`, `SIZE`(비트 수), `BYTES`, `TYPE`, `parseInt()`, `toBinaryString()`, `Character.isDigit()` | 기본형에는 메서드를 붙일 곳이 없다 |

자바의 값은 기본형과 참조형으로 나뉜다. 이 구분은 성능에는 좋지만 한 가지 문제를 낳는다. 객체만 받는 자리에 기본형을 넣을 수 없다. 지네릭스는 타입 인자로 참조형만 받아서 `ArrayList<int>`는 안 되고 `ArrayList<Integer>`여야 한다. 래퍼 클래스는 기본형 하나를 감싼 불변 객체로, 기본형을 객체가 필요한 자리에 넣기 위해 존재한다. 래퍼 클래스는 값을 담는 것 말고도 그 타입에 관한 도구를 모아 두는 자리다. 2절에서 문자열을 숫자로 바꾸는 메서드가 여기 있었던 이유다.

### 5.2 캐시와 ==

```text
Integer.valueOf(127) ─▶ 캐시의 같은 객체
Integer.valueOf(128) ─▶ 보통 새 객체
```

```java
Integer a = Integer.valueOf(127);
Integer b = Integer.valueOf(127);
boolean r1 = a == b;       // true
Integer c = Integer.valueOf(128);
Integer d = Integer.valueOf(128);
boolean r2 = c == d;       // 보통 false
boolean r3 = c.equals(d);  // true
```

| 래퍼 | 캐시 범위 | 왜 |
|:-----|:-------|:---|
| `Byte`, `Short`, `Integer`, `Long` | -128 ~ 127 (`Integer`는 JVM 옵션으로 위쪽을 넓힐 수 있다) | 작은 정수는 워낙 자주 쓰여 매번 만드는 낭비를 줄인다 |
| `Character` | 0 ~ 127 | ASCII 범위 |
| `Boolean` | `TRUE`, `FALSE` 둘뿐 | 값이 둘뿐이다 |
| `Float`, `Double` | 없음 | 자주 겹치는 값이 없다 |

처음의 질문 하나에 대한 답이다. `Integer.valueOf()`는 -128부터 127까지의 값을 미리 만들어 두고 같은 객체를 돌려준다. `Integer.valueOf(int)`의 명세가 이 범위에서는 값을 어떻게 계산했든 캐시된 객체를 돌려준다고 보장하고, 언어도 이 범위의 상수를 박싱하면 같은 객체임을 보장한다. 작은 정수는 워낙 자주 쓰여서 매번 객체를 만드는 낭비를 줄이려는 최적화다. 그 범위 밖은 보통 매번 새 객체라 `==`가 `false`이지만, 캐시를 넓힌 JVM에서는 `true`가 될 수도 있다. 결과가 실행 환경에 달린 비교라는 뜻이다. 둘째 원리다. 래퍼가 불변이라 공유할 수 있고, 문자열 풀과 같은 교훈이 따른다. 최적화 때문에 `==`가 우연히 맞는 경우가 있을 뿐, 래퍼끼리의 비교는 `equals()`다. 한쪽이 기본형이면 사정이 다르다. `Integer x = 1000; int z = 1000;`일 때 `x == z`는 `x`를 언박싱해 값을 비교하므로 `true`다. `<`, `>`도 언박싱해 값으로 비교한다. `new Integer(100)`처럼 생성자로 만드는 방식은 폐기(deprecated)되었고 제거 예정이다. 캐시를 우회해 항상 새 객체를 만들기 때문이다.

### 5.3 Number와 변환

```text
Number (추상 클래스)
 ├─ Byte, Short, Integer, Long
 ├─ Float, Double
 └─ BigInteger, BigDecimal 등

Boolean, Character는 Number가 아니다
```

```java
Integer i = Integer.valueOf("100");
// 문자열 → 래퍼
int n = Integer.parseInt("100");
// 문자열 → 기본형
double d = i.doubleValue();
// 래퍼 → 다른 기본형
```

| 메서드 | 돌려주는 것 | 왜 둘 다 있나 |
|:-----|:--------|:----------|
| `parseXxx(String)` | 기본형 | 계산에 쓸 값 |
| `valueOf(String)`, `valueOf(기본형)` | 래퍼 | 객체 자리에 넣을 값. 캐시를 거친다 |
| `xxxValue()` | 다른 기본형 | `Number`의 약속. 어떤 숫자든 어떤 기본형으로든 꺼낸다 |

숫자 래퍼는 모두 `Number`의 자손이고, `intValue()`, `doubleValue()`처럼 `byte`, `short`, `int`, `long`, `float`, `double` 여섯 숫자 기본형으로 꺼내는 메서드를 약속한다. 꺼내는 타입에 따라 값이 잘리거나(`long` → `int`) 정밀도를 잃을 수 있다(큰 `long` → `double`). `long`으로도 모자란 정수를 다루는 `BigInteger`와 십진 소수를 정확히 다루는 `BigDecimal`도 `Number`의 자손이라 같은 방식으로 꺼낼 수 있다. `parseXxx()`는 기본형을, `valueOf()`는 래퍼를 돌려준다는 것만 구분하면 된다.

### 5.4 오토박싱과 언박싱

```java
Integer num = 100;   // 박싱. valueOf
int n = num;         // num.intValue()

Integer a = 10, b = 20;
int sum = a + b;     // 언박싱해 더함

List<Integer> list = new ArrayList<>();
list.add(100);       // valueOf(100)
int first = list.get(0);   // intValue()
```

Java 5부터 기본형과 래퍼 사이의 변환을 컴파일러가 대신 넣어 준다. 코드는 기본형만 쓰는 것처럼 보이지만 실제로는 객체가 만들어지고 풀린다. 셋째 원리의 그림자다. 편리한 만큼 두 가지를 알고 있어야 한다.

```java
Integer count = null;
int c = count;   // NullPointerException
// null.intValue()

Long total = 0L;
for (long i = 0; i < 1_000_000; i++) {
    total += i;
    // 반복마다 언박싱, 덧셈, 박싱
}
```

| 함정 | 무슨 일이 생기나 | 왜 |
|:-----|:-----------|:---|
| `null` 언박싱 | `NullPointerException` | 래퍼는 `null`일 수 있는데 기본형은 아니다. `null.intValue()`가 된다 |
| 누적 변수를 래퍼로 | 반복마다 언박싱, 계산, 박싱이 일어나고 새 객체가 생길 수 있다 | 래퍼는 불변이라 `+=`의 결과는 다른 객체다. 캐시 범위를 넘으면 반복마다 새로 만든다 |
| 기본형 특화 함수형 인터페이스 | `IntFunction`, `IntPredicate` 등이 따로 있다 | 람다와 스트림에서 박싱을 피하려고 |

래퍼는 `null`일 수 있는데 기본형은 아니므로, `null`인 래퍼를 언박싱하면 `NullPointerException`이다. `Map<String, Integer>`의 `get()`처럼 `Integer`를 돌려주는 메서드의 결과를 `int`에 받을 때 자주 난다. `wrapper`가 `Integer`일 때 조건 연산자 `flag ? wrapper : 0`의 결과 타입은 `int`라서, `flag`가 참이고 `wrapper`가 `null`이면 언박싱 중에 예외가 나는 것도 같은 함정이다. 두 번째는 성능이다. 누적 변수를 래퍼로 두면 반복마다 객체가 새로 만들어진다. 계산은 기본형으로 하고, 객체가 꼭 필요한 자리에서만 래퍼를 쓴다.

---

## 핵심 정리

| 항목 | 핵심 | 왜 |
|:-----|:-----|:---|
| `Object.equals` | 기본은 `==`. 값 비교는 재정의 | 같음의 기준은 클래스가 정한다 |
| `hashCode` | `equals`와 반드시 함께 | 해시 자료구조는 해시코드로 칸을 고른 뒤 `equals`로 확인한다 |
| 기본 해시코드 | 유일하지 않다 | GC로 옮겨져도 바뀌지 않게, HotSpot은 처음 요청 때 만든 값을 헤더에 둔다 |
| `toString` | 재정의하면 어디서든 값이 보인다 | 출력, 연결, 로그가 전부 이 메서드를 부른다 |
| `clone` | 얕은 복사. 설계가 어색하다 | 생성자를 거치지 않는다. 복사 생성자를 권한다 |
| `getClass` | 실제 인스턴스의 클래스 | 리플렉션과 프레임워크의 바탕 |
| `String` 불변 | 바꿀 수 없고 `final` | 안전, 공유, 해시 캐시, 풀 |
| 문자열 풀 | 리터럴은 같은 객체 | 불변이라 공유해도 안전하다. 그래도 비교는 `equals` |
| `StringBuilder` | 반복 누적에 쓴다 | `+=`는 매번 복사해 제곱으로 느리다 |
| `StringBuilder.equals` | 재정의하지 않았다. 같은 인스턴스만 같다 | 내용 비교는 `toString()`이나 `compareTo()`로 |
| `StringBuffer` | 동기화 버전 | 한 스레드만 쓰면 비용만 든다 |
| `Math` | 인스턴스 없는 `static` 도구 | 계산에 상태가 필요 없다 |
| 래퍼 | 기본형을 객체 자리에. 불변 | 지네릭스와 컬렉션은 참조형만 받는다 |
| `Integer` 캐시 | -128~127은 같은 객체 | 작은 정수의 생성 낭비를 줄인다. 비교는 `equals` |
| 오토박싱 | 컴파일러가 변환을 넣는다 | `null` 언박싱과 반복문 박싱 비용에 주의 |

{{< callout type="info" >}}
**용어 정리**
- **`Object`**: 모든 클래스의 조상. 열한 개 메서드가 모든 객체의 공통 약속
- **`equals` / `hashCode` 계약**: `equals`가 참이면 `hashCode`도 같아야 한다. 역은 성립하지 않아도 된다
- **식별 해시코드**: 재정의와 무관한 기본 해시(`System.identityHashCode`). 주소가 아니라 JVM이 정한 값(HotSpot은 처음 요청될 때 만든 난수)
- **`record`**: 모든 필드 기준의 `equals`, `hashCode`, `toString`을 자동으로 갖는 클래스 (Java 16)
- **얕은 복사 / 깊은 복사**: 참조 필드가 같은 객체를 가리킴 / 참조 필드까지 새로 만듦
- **리플렉션**: `Class` 객체로 실행 중에 클래스의 구조를 조사하고 호출하는 것
- **불변 객체**: 만들어진 뒤 내용이 바뀌지 않는 객체. `String`, 래퍼. 공유와 캐시의 바탕
- **문자열 풀**: 리터럴을 모아 같은 내용이면 같은 객체를 쓰게 하는 곳. `intern()`으로 넣는다
- **`StringBuilder` / `StringBuffer`**: 가변 문자 버퍼. 후자는 동기화 버전
- **용량**: 버퍼에 담을 수 있는 `char` 수. 꽉 차면 더 큰 배열로 교체(OpenJDK는 보통 두 배 + 2)
- **`Exact` 메서드**: 넘치면 `ArithmeticException`을 던지는 산술 (Java 8)
- **래퍼 클래스**: 기본형 하나를 감싼 불변 객체와 그 타입의 도구 모음
- **`Integer` 캐시**: `valueOf`가 -128~127을 같은 객체로 돌려주는 것
- **오토박싱 / 언박싱**: 컴파일러가 `valueOf()` / `xxxValue()`를 대신 넣는 것 (Java 5)
{{< /callout >}}
