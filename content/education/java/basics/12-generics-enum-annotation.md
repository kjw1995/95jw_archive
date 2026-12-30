---
title: "Chapter 12. 지네릭스, 열거형, 애너테이션"
description: "아는 사실을 선언에 적으면 컴파일러가 그 사실로 검사한다는 것, 타입 인자는 컴파일할 때 쓰이고 객체에는 적히지 않는다는 것, 열거형은 클래스이고 애너테이션 타입은 인터페이스라는 것을 바탕으로 지네릭 클래스와 지네릭 메서드, 상한, 타입 소거와 원시 타입, 와일드카드, 열거형의 상수와 필드와 메서드, EnumSet과 EnumMap, 애너테이션의 선언과 Retention과 Target을 정리한다"
summary: "과일 가게의 상자, 지네릭 클래스, 상한과 지네릭 메서드, 타입 소거, 와일드카드, 열거형, 열거형의 필드와 메서드, 애너테이션, 애너테이션 타입의 선언과 읽기"
date: 2026-01-08
weight: 12
---

지네릭스는 `Box<String>`처럼 꺾쇠 안에 타입을 적어 쓰는 기능이고, 꺾쇠 안에 적은 `String`을 타입 인자라 한다. 열거형은 가질 수 있는 값을 선언에 늘어놓은 타입이고, 애너테이션은 `@Override`처럼 선언에 붙이는 표시다. 이 셋을 쓰는 코드에서는 이상해 보이는 일을 몇 가지 만난다. `Box<String>` 객체와 `Box<Integer>` 객체에 `getClass()`를 부르면 같은 `Class` 객체가 나온다. `Apple`이 `Fruit`의 자손이어도 `Box<Apple>`을 `Box<Fruit>` 타입의 변수에 넣는 코드는 컴파일되지 않는데, `Apple[]`을 `Fruit[]` 타입의 변수에 넣는 코드는 컴파일된다. 열거형의 상수는 `new`로 만든 적이 없는데 객체이고, 둘이 같은지를 `==`로 견준다. 직접 만든 애너테이션을 클래스에 붙였는데 실행 중에 찾으면 없다는 답이 나올 수 있다. 이 일들은 세 가지 원리에서 나온다.

첫째, **아는 사실을 선언에 적으면 컴파일러가 그 사실로 검사한다.** 이 상자에는 `String`만 넣는다는 것, 이 변수의 값은 정해진 셋 가운데 하나라는 것, 이 메서드는 조상의 메서드를 오버라이딩한 것이라는 것은 프로그래머가 아는 사실이다. 지네릭스는 첫째 것을, 열거형은 둘째 것을, 애너테이션 `@Override`는 셋째 것을 선언에 적는 방법이다. 컴파일러는 선언에 적힌 사실을 바탕으로 잘못된 코드를 찾아낸다. 프로그래머가 아는 사실이 코드에 드러나 있지 않으면, 그 사실에 어긋나는 코드도 컴파일될 수 있다.

둘째, **타입 인자는 컴파일할 때 쓰이고, 객체에는 적히지 않는다.** `Box<String>`의 `String`으로 컴파일러는 넣는 것을 검사하고 꺼낸 것을 `String`으로 다룬다. 실행 중인 `Box` 객체에는 `String`이라는 정보가 없다. 그래서 `new T()`는 적을 수 없고, 타입 인자를 적지 않은 타입을 거치면 검사를 지나칠 수 있다. 배열 객체는 넣을 때마다 스스로 검사하지만 상자 객체는 그러지 못하므로, 잘못 넣을 길이 생기는 대입은 컴파일러가 받아들이지 않는다. 실행 중에 타입을 알아야 할 때에는 `Class` 객체를 따로 넘겨주는 방법이 있다.

셋째, **열거형은 클래스이고 애너테이션 타입은 인터페이스다.** `enum`으로 선언한 것은 클래스이고 상수는 그 클래스의 객체다. 그래서 상수는 필드와 메서드를 가지고, 상수마다 객체가 하나뿐이어서 `==`로 견준다. `@interface`로 선언한 것을 애너테이션 타입이라 하고, 이것은 인터페이스다. 실행 중에 애너테이션을 찾으면 그 인터페이스를 구현한 객체를 얻는다. 애너테이션은 스스로 아무 일도 하지 않는다. 컴파일러나 실행 중인 프로그램이 읽어야 일이 일어나고, 읽는 쪽에 닿을 때까지 남아 있어야 읽을 수 있다.

---

## 1. 과일 가게의 상자

과일 가게의 창고에는 똑같이 생긴 상자가 쌓여 있다. 상자에는 번호만 적혀 있고 무엇을 담는 상자인지는 적혀 있지 않다. 무엇을 담는지는 상자를 쓰는 사람이 가진 보관표에 적는다.

```text
┌─────── 보관표 ───────┐
│ 상자 번호  7         │
│ 담는 것    사과      │
└──────────────────────┘
```

창고 입구에는 검수원이 있다. 검수원은 보관표를 보고 일한다. 보관표에 사과라고 적혀 있으면, 그 상자에 포도를 넣으려는 사람을 돌려보낸다. 그 상자에서 꺼낸 것은 묻지 않고 사과로 다룬다. 넣을 때 사과만 받았기 때문이다. 검수원이 일하는 곳은 입구이고, 창고 안에서는 누구도 검사하지 않는다. 창고 안의 상자에는 표시가 없어서 상자만 보아서는 사과 상자인지 포도 상자인지 알 수 없다.

담는 것 칸을 비워 둔 보관표도 받아 준다. 검수원은 그 상자에 무엇을 담기로 했는지 알 수 없으므로, 그 보관표를 든 사람이 무엇을 넣든 조심하라는 말만 하고 들여보낸다. 한 사람이 담는 것 칸이 빈 7번 상자의 보관표를 들고 와서 포도를 넣었다고 하자. 다음 날 사과라고 적힌 7번 상자의 보관표를 든 점원이 꺼낸 것을 사과 주스 기계에 넣다가 포도인 것을 안다. 잘못은 넣을 때 생겼는데 드러나는 곳은 꺼내어 쓰는 곳이다.

주스 담당은 과일 상자를 받아서 꺼낸 것을 간다. 사과는 과일이므로 사과 상자를 과일 상자로 넘겨주어도 될 것처럼 보인다. 꺼내기만 한다면 문제가 없다. 그런데 과일 상자의 보관표를 받은 사람은 그 상자에 포도를 넣을 수 있다. 그러면 사과 상자에 포도가 든다. 창고 안에서는 검사하는 사람이 없으므로, 검수원은 입구에서 사과 상자의 보관표를 과일 상자의 보관표로 바꾸어 주지 않는다. 대신 조건이 붙은 보관표 두 가지를 쓴다.

```text
┌──────── 조건이 붙은 보관표 ────────┐
│ 어느 과일의 상자                   │
│   어느 과일인지는 적지 않는다      │
│   꺼낸 것은 과일로 다룬다          │
│   넣지는 못한다                    │
├────────────────────────────────────┤
│ 사과를 넣어도 되는 상자            │
│   사과 상자나 과일 상자,           │
│   무엇이든 담는 상자다             │
│   사과를 넣는다                    │
│   꺼낸 것이 무엇인지는 모른다      │
└────────────────────────────────────┘
```

사과 상자도 포도 상자도 어느 과일의 상자로 넘겨줄 수 있다. 받은 사람은 꺼내기만 하므로 사과 상자에 포도가 들 일이 없다. 사과를 넣어도 되는 상자로는 사과 상자와 과일 상자, 그리고 무엇이든 담는 상자를 넘겨줄 수 있고 포도 상자는 넘겨줄 수 없다.

주문서에는 상자의 크기를 적는 칸이 있다. 빈칸으로 두면 손님은 큰 것, 대, L이라고 저마다 다르게 적고, 가게에 없는 크기를 적기도 한다. 그래서 가게는 크기 칸을 고르는 칸으로 만들었다.

```text
┌─── 주문서의 크기 칸 ───┐
│ ( ) 소   3kg까지       │
│ ( ) 중   5kg까지       │
│ ( ) 대   10kg까지      │
└────────────────────────┘
```

고를 수 있는 것은 이 셋뿐이다. 셋에는 적힌 차례가 있고, 크기마다 담을 수 있는 무게가 딸려 있다. 소라는 크기는 가게에 하나뿐이어서, 두 주문서의 크기가 같은지는 같은 줄에 표시했는지만 보면 된다.

상자에는 꼬리표를 붙일 수 있다.

```text
┌───────── 꼬리표 ─────────┐
│ 냉장       5도 이하      │
│ 붙여 두기  배달할 때까지 │
└──────────────────────────┘
```

꼬리표는 스스로 아무 일도 하지 않는다. 꼬리표를 붙였다고 상자가 차가워지지는 않는다. 배달원이 꼬리표를 읽고 그 상자를 냉장 칸에 실어야 일이 일어난다. 꼬리표마다 어디까지 붙여 둘지도 정해져 있다. 검수원만 보는 꼬리표는 입구를 지날 때 뗀다. 배달원이 보아야 하는 꼬리표는 배달할 때까지 붙여 둔다. 배달원이 읽어야 하는 꼬리표를 입구에서 떼도록 정해 두면, 붙인 사람은 붙였다고 알고 있는데 배달원은 꼬리표가 없는 상자로 다룬다. 잘못되었다고 알려 주는 사람도 없다.

이 가게에서 세 가지를 알 수 있다. 무엇을 담는지와 고를 수 있는 크기가 무엇인지를 종이에 적어 두면 검수원이 그것으로 검사한다. 담는 것은 보관표에 있고 상자에는 없어서, 입구를 지난 뒤에는 상자가 스스로 막지 못한다. 크기는 정해진 몇 개의 것이고 저마다 딸린 값을 가지며, 꼬리표는 읽는 사람이 있어야 뜻이 생긴다.

가게의 것들은 자바의 다음 것들에 해당한다.

| 가게 | 자바 | 왜 |
|:----|:----|:---|
| 상자 | 지네릭 클래스의 객체 | 무엇을 담든 상자는 한 가지다 |
| 보관표의 담는 것 | 타입 인자 | 그 상자에 넣고 꺼낼 것의 타입을 적는다 |
| 검수원 | 컴파일러 | 적어 둔 사실로 검사한다 |
| 담는 것 칸이 빈 보관표 | 원시 타입 | 무엇을 담기로 했는지가 적혀 있지 않다 |
| 어느 과일의 상자 | `Box<? extends Fruit>` | 꺼낸 것을 과일로 다룰 수 있는 여러 상자를 받는다 |
| 사과를 넣어도 되는 상자 | `Box<? super Apple>` | 사과를 넣을 수 있는 여러 상자를 받는다 |
| 주문서의 크기 칸 | 열거형 | 고를 수 있는 값이 정해져 있다 |
| 소, 중, 대 | 열거형의 상수 | 하나하나가 딸린 값을 가진 객체다 |
| 꼬리표 | 애너테이션 | 스스로 일하지 않고 읽는 쪽이 일한다 |
| 붙여 두기 | `@Retention` | 읽는 쪽에 닿을 때까지 남아 있어야 한다 |

---

## 2. 지네릭 클래스: 타입을 비워 두고 선언하기

### Object로 담는 상자

무엇이든 담는 상자는 `Object` 타입의 변수 하나로 만들 수 있다. 모든 참조는 `Object` 타입의 변수에 넣을 수 있기 때문이다.

```java
class ObjBox {
  private Object item;

  void put(Object x) {
    item = x;
  }

  Object take() {
    return item;
  }
}
```

```java
ObjBox box = new ObjBox();
box.put("kim");
String s = (String) box.take();
// s는 "kim"
box.put(12);
String t = (String) box.take();
// 실행하면 ClassCastException
```

`take()`의 반환 타입이 `Object`이므로, 꺼낸 것을 `String`으로 쓰려면 형변환을 적는다. 이 상자에 문자열만 넣는다는 것은 프로그래머만 아는 사실이다. `box.put(12)`는 컴파일된다. `put`의 매개변수의 타입이 `Object`이고, `12`를 박싱한 `Integer` 객체의 참조도 `Object`로 다룰 수 있기 때문이다. 잘못은 넣는 줄에 있는데 예외는 꺼내어 형변환하는 줄에서 난다.

### 타입 매개변수와 타입 인자

지네릭 클래스는 타입 매개변수를 두고 선언한 클래스다. 상자에서는 담을 것의 타입을 비워 두고, 비워 둔 자리에 이름을 붙여 클래스 이름 뒤의 꺾쇠 안에 적는다.

```java
class Box<T> {
  private T item;

  void put(T x) {
    item = x;
  }

  T take() {
    return item;
  }
}
```

`T`를 타입 매개변수라 한다. 메서드의 매개변수가 호출하는 쪽이 넘길 값의 자리이듯, 타입 매개변수는 이 클래스를 쓰는 쪽이 정할 타입의 자리다. 쓰는 쪽은 꺾쇠 안에 타입을 적는다. 이 타입을 타입 인자라 한다.

```java
Box<String> names = new Box<>();
names.put("kim");
String s = names.take();
// s는 "kim"
names.put(12);
// 오류: int는 String이 아니다
```

`Box<String>`은 `Box`의 `T` 자리에 `String`을 넣은 타입이다. 컴파일러는 `names`로 부르는 `put`의 매개변수의 타입을 `String`으로, `take`의 반환 타입을 `String`으로 다룬다. 그래서 `names.put(12)`는 컴파일되지 않고, `names.take()`의 결과는 형변환 없이 `String` 타입의 변수에 들어간다. 이 상자에 문자열만 넣는다는 사실을 선언에 적었고, 컴파일러가 그 사실로 검사했다. 첫째 원리다.

`new Box<>()`의 빈 꺾쇠는 타입 인자를 컴파일러가 채우라는 뜻이다. 컴파일러는 변수의 타입 `Box<String>`을 보고 `String`으로 채운다.

| 용어 | 예 | 뜻 | 왜 |
|:----|:----|:----|:---|
| 지네릭 클래스 | `class Box<T>` | 타입 매개변수가 있는 클래스 | 비워 둔 타입을 쓰는 쪽이 정한다 |
| 타입 매개변수 | `T` | 쓰는 쪽이 정할 타입의 자리 | 선언할 때에는 무슨 타입이 올지 모른다 |
| 타입 인자 | `String` | 그 자리에 넣은 타입 | 변수마다 다른 타입을 넣을 수 있다 |
| 타입 인자를 적은 타입 | `Box<String>` | `T`를 `String`으로 읽은 `Box` | 컴파일러는 이 타입으로 검사한다 |

타입 인자가 다르면 컴파일러에게는 다른 타입이다.

```java
Box<String> names = new Box<>();
Box<Integer> counts = new Box<>();
counts.put(7);
int n = counts.take();
// n은 7
counts = names;
// 오류: 타입 인자가 다르다
```

타입 인자의 자리에 기본형은 적을 수 없다. `Box<int>`는 컴파일되지 않고, 래퍼 클래스를 적어 `Box<Integer>`라고 한다. `counts.put(7)`의 `7`은 `Integer` 객체의 참조로 박싱되어 들어가고, `counts.take()`의 결과는 `int` 타입의 변수에 넣을 때 언박싱된다.

```java
Box<int> bad = new Box<>();
// 오류: 기본형은 타입 인자가 못 된다
```

### 타입 매개변수가 여럿인 선언

타입 매개변수는 쉼표로 나누어 여럿 둘 수 있다.

```java
class Pair<A, B> {
  private final A first;
  private final B second;

  Pair(A first, B second) {
    this.first = first;
    this.second = second;
  }

  A first() {
    return first;
  }

  B second() {
    return second;
  }
}
```

```java
Pair<String, Integer> p =
    new Pair<>("kim", 12);
String name = p.first();
// name은 "kim"
int id = p.second();
// id는 12
```

`Pair<String, Integer>`에서 `A`는 `String`이고 `B`는 `Integer`다. `Map<Integer, String>`의 꺾쇠 안에 타입을 둘 적는 것도 `Map`의 선언에 타입 매개변수가 둘 있어서다.

### 지네릭 인터페이스

인터페이스도 타입 매개변수를 가진다.

```java
interface Scale<T> {
  int weigh(T item);
}

class TextScale
    implements Scale<String> {
  @Override
  public int weigh(String item) {
    return item.length();
  }
}
```

```java
Scale<String> scale = new TextScale();
int w = scale.weigh("kim");
// w는 3
```

`TextScale`은 `Scale<String>`을 구현한다고 적었다. 그래서 구현할 메서드는 `weigh(String item)`이다. 표준 라이브러리의 `Comparable<T>`도 이런 인터페이스다. `compareTo`의 매개변수의 타입이 `T`여서, `Comparable<String>`을 구현한 `String`의 `compareTo`는 `String`을 받는다.

`ObjBox`와 `Box<String>`을 견주면 이렇다.

| 견주는 것 | `ObjBox` | `Box<String>` | 왜 |
|:----|:----|:----|:---|
| 넣을 수 있는 것 | 모든 참조 | `String`으로 다룰 수 있는 참조 | `put`의 매개변수의 타입이 `Object`와 `String`이다 |
| 꺼낸 것의 타입 | `Object` | `String` | `take`의 반환 타입이 `Object`와 `String`이다 |
| 꺼낸 것을 `String`으로 쓰려면 | 형변환을 적는다 | 그대로 쓴다 | 형변환은 컴파일러가 넣는다(4절) |
| 잘못 넣은 것이 드러나는 때 | 꺼내어 형변환하는 줄을 실행할 때 | 넣는 줄을 컴파일할 때 | 아는 사실을 선언에 적었다 |

---

## 3. 상한과 지네릭 메서드

### 타입 매개변수로 할 수 있는 일

이 장의 예에서 `Apple`과 `Grape`는 `Fruit`의 자손이고, `Toy`는 `Fruit`와 상속 관계가 없다.

```java
class Fruit {
  String name() {
    return "fruit";
  }
}

class Apple extends Fruit {
  @Override
  String name() {
    return "apple";
  }
}

class Grape extends Fruit {
  @Override
  String name() {
    return "grape";
  }
}

class Toy {
}
```

`Box<T>`처럼 `T`만 적은 선언의 안에서 `T` 타입의 변수로 부를 수 있는 메서드는 `Object`의 메서드뿐이다. `T` 자리에 무슨 타입이 올지 모르기 때문이다.

```java
class LabelBox<T> {
  void show(T item) {
    String s = item.toString();
    String n = item.name();
    // 오류: T에 name()이 없다
  }
}
```

타입 매개변수에 상한을 두면 달라진다. `<T extends Fruit>`는 `T` 자리에 `Fruit`이거나 `Fruit`의 자손인 타입만 올 수 있다는 뜻이다.

```java
class FruitBox<T extends Fruit> {
  private T item;

  void put(T x) {
    item = x;
  }

  T take() {
    return item;
  }

  String label() {
    return item.name();
  }
}
```

```java
FruitBox<Apple> apples =
    new FruitBox<>();
apples.put(new Apple());
String label = apples.label();
// label은 "apple"
FruitBox<Toy> toys = new FruitBox<>();
// 오류: Toy는 Fruit가 아니다
```

상한은 두 가지 일을 한다. 쓰는 쪽에서는 타입 인자로 적을 수 있는 타입을 줄인다. 클래스 안에서는 `T` 타입의 변수를 `Fruit`로 다룰 수 있게 한다. `T`가 무엇이든 `Fruit`로 다룰 수 있다는 사실을 선언에 적었으므로 컴파일러가 `item.name()`을 받아들인다. 첫째 원리다.

상한에 인터페이스를 적을 때에도 `implements`가 아니라 `extends`를 쓴다. 상한을 여럿 둘 때에는 `&`로 잇고, 클래스는 맨 앞에 적는다.

| 선언 | `T` 자리에 올 수 있는 타입 | 안에서 `T` 타입의 변수로 할 수 있는 일 | 왜 |
|:----|:----|:----|:---|
| `<T>` | 모든 참조 타입 | `Object`의 메서드를 부른다 | 상한을 적지 않으면 `Object`가 상한이다 |
| `<T extends Fruit>` | `Fruit`와 그 자손 | `Fruit`의 메서드를 부른다 | 무엇이 오든 `Fruit`로 다룰 수 있다 |
| `<T extends Fruit & Comparable<T>>` | `Fruit`로 다룰 수 있고 `Comparable<T>`도 구현한 타입 | 두 타입의 메서드를 부른다 | 상한을 모두 지키는 타입만 온다 |

### 지네릭 메서드

메서드도 타입 매개변수를 가질 수 있다. 반환 타입 앞의 꺾쇠에 적는다. `static` 메서드에도, `static`이 아닌 메서드에도 둘 수 있다. 이 장에서 `List`와 `ArrayList`처럼 `java.util` 패키지의 것을 쓰는 조각은 `import java.util.*;`가 있다고 본다.

```java
import java.util.List;

class Pick {
  static <T> T first(List<T> list) {
    return list.get(0);
  }

  static <T extends Comparable<T>>
      T max(T a, T b) {
    return a.compareTo(b) >= 0 ? a : b;
  }
}
```

```java
List<String> names = new ArrayList<>();
names.add("kim");
names.add("lee");
String f = Pick.first(names);
// f는 "kim"
String g = Pick.<String>first(names);
// g는 "kim"
String m = Pick.max("ant", "cat");
// m은 "cat"
int n = Pick.max(3, 7);
// n은 7
Toy t = Pick.max(new Toy(), new Toy());
// 오류: Toy는 Comparable이 아니다
```

`first`의 `<T>`는 이 메서드만의 타입 매개변수다. 호출할 때 타입 인자를 적지 않으면 컴파일러가 넘긴 인자의 타입과 결과를 받는 자리의 타입을 보고 타입 인자를 정한다. 이것을 타입 추론이라 한다. `Pick.first(names)`에서는 `names`의 타입이 `List<String>`이므로 `T`를 `String`으로 정하고, 결과를 `String`으로 다룬다. `Pick.max(3, 7)`에서는 두 `int` 값을 박싱한 `Integer`로 정한다. 컴파일러가 정한 타입 인자를 직접 적을 수도 있다. `Pick.<String>first(names)`처럼 메서드 이름 앞의 꺾쇠에 적는다. `max`의 `T`에는 상한이 있어서, `Comparable`을 구현하지 않은 `Toy`로는 부를 수 없다.

지네릭 클래스의 타입 매개변수와 지네릭 메서드의 타입 매개변수는 정해지는 때가 다르다.

| 타입 매개변수를 적는 곳 | 타입 인자가 정해지는 때 | 쓸 수 있는 범위 | 왜 |
|:----|:----|:----|:---|
| 클래스 이름 뒤 `class Box<T>` | 변수의 타입을 적거나 객체를 만들 때 | 그 클래스 안의 `static`이 아닌 자리. 생성자, 인스턴스 변수, 인스턴스 메서드에서 쓴다 | 객체를 다루는 변수마다 타입 인자가 정해진다 |
| 반환 타입 앞 `<T> T first(...)` | 메서드를 호출할 때 | 그 메서드 | 호출마다 타입 인자가 정해진다 |

---

## 4. 타입 소거: 타입 인자는 객체에 적히지 않는다

### 컴파일러가 하는 일

컴파일러는 타입 인자로 검사를 마친 다음, 타입 인자를 지운 코드를 만든다. 이것을 타입 소거라 한다. 타입 매개변수는 맨 앞에 적은 상한에서 타입 인자를 지운 타입으로 바뀐다. 상한을 적지 않은 `T`는 `Object`로, `<T extends Fruit>`의 `T`는 `Fruit`로, `<T extends Comparable<T>>`의 `T`는 `Comparable`로 바뀐다. 꺼낸 것을 타입 인자의 타입으로 써야 하는 자리에는 컴파일러가 형변환을 넣는다. `Object`로 받는 자리처럼 지운 뒤의 타입으로 충분한 자리에는 넣지 않는다.

```text
┌───────────── 적은 코드 ──────────────┐
│ Box<String> names = new Box<>();     │
│ names.put("kim");                    │
│ String s = names.take();             │
├──────────────────────────────────────┤
│ 컴파일된 코드가 하는 일              │
│ Box names = new Box();               │
│ names.put("kim");                    │
│ String s = (String) names.take();    │
└──────────────────────────────────────┘
```

`Box` 클래스는 하나다. `Box<String>`을 위한 클래스와 `Box<Integer>`를 위한 클래스가 따로 만들어지지 않는다. 컴파일된 `Box`의 필드와 메서드는 2절의 `ObjBox`와 같은 타입을 쓴다. `item`의 타입은 `Object`이고, `put`은 `Object`를 받고, `take`는 `Object`를 돌려준다. 2절에서 손으로 적던 형변환은 컴파일러가 넣는다. 둘째 원리다.

```java
Box<String> names = new Box<>();
Box<Integer> counts = new Box<>();
boolean same = names.getClass()
    == counts.getClass();
// same은 true
```

두 객체는 같은 클래스의 객체다. 객체 안에는 타입 인자가 `String`이었는지 `Integer`였는지가 적혀 있지 않다. 그 사실은 변수의 타입에 있고, 변수의 타입은 컴파일러가 쓰는 정보다.

### 적을 수 없는 코드

타입 매개변수만으로는 실행 중에 그 자리에 온 타입을 알아낼 수 없다. 그래서 다음 코드는 컴파일되지 않는다.

```java
class Maker<T> {
  private T item;

  void fill() {
    item = new T();
    // 오류: 어느 클래스인지 모른다
  }
}
```

```java
class Shelf<T> {
  private T[] items = new T[3];
  // 오류: T의 배열을 만들 수 없다
}
```

```java
class Check<T> {
  void test(Object o) {
    boolean b = o instanceof T;
    // 오류: 실행 중에 가릴 수 없다
  }
}
```

```java
Object o = new Box<String>();
boolean isBox = o instanceof Box;
// isBox는 true
boolean b = o instanceof Box<String>;
// 오류: 타입 인자는 객체에 없다
```

`new T()`는 어느 클래스의 객체를 만들지를 실행 중에 알아야 하는데, 타입 인자는 지워지고 없다. `T` 자리에 오는 타입에 인자 없이 부를 수 있는 생성자가 있다는 보장도 없다.

두 `instanceof`에서 `o`의 타입은 `Object`다. `o instanceof T`에 답하려면 `T`가 무엇인지를, `o instanceof Box<String>`에 답하려면 `o`가 가리키는 상자의 타입 인자가 `String`인지를 실행 중에 가려야 한다. `o`가 가리키는 객체가 `Box`인지는 객체에 적혀 있지만, 타입 인자가 `String`이었는지는 적혀 있지 않다. 그래서 두 식은 컴파일되지 않는다.

클래스의 타입 매개변수는 `static` 멤버에서 쓸 수 없다.

```java
class Counter<T> {
  private static T last;
  // 오류: static 멤버에서 T를 쓴다
}
```

클래스 변수는 클래스에 하나다. `Counter<String>`으로 쓰는 코드와 `Counter<Integer>`로 쓰는 코드가 같은 클래스 변수를 쓰는데, 그 변수의 타입이 한쪽에서는 `String`이고 다른 쪽에서는 `Integer`일 수는 없다.

타입 인자만 다른 매개변수로는 메서드를 오버로딩할 수 없다.

```java
class Printer {
  void print(List<String> list) {
  }

  void print(List<Integer> list) {
  }
  // 오류: 지우면 같은 메서드다
}
```

| 적을 수 없는 것 | 왜 |
|:----|:---|
| `new T()` | 어느 클래스의 객체를 만들지를 실행 중에 알 수 없고, 그 타입에 인자 없는 생성자가 있다는 보장도 없다 |
| `new T[3]` | 배열은 요소의 타입을 알고 만들어지는데(5절), `T`가 무엇인지 실행 중에 모른다 |
| `Object` 타입의 `o`에 대한 `o instanceof T`, `o instanceof Box<String>` | 객체에는 타입 인자가 적혀 있지 않아 가릴 수 없다 |
| `static T last` | 클래스 변수는 하나인데 `T`는 쓰는 쪽마다 다르다 |
| `print(List<String>)`과 `print(List<Integer>)`의 오버로딩 | 타입 인자를 지우면 매개변수 목록이 같아진다 |
| `Box<int>` | `T`를 쓴 필드와 매개변수는 타입을 지우면 `Object` 같은 참조 타입의 변수가 된다. 기본형 값은 그대로 담지 못하고 래퍼 객체로 박싱해서 담는다 |

### 원시 타입

지네릭 클래스나 지네릭 인터페이스의 이름에 타입 인자를 붙이지 않고 쓴 타입을 원시 타입이라 한다. `int` 같은 기본형을 가리키는 말이 아니다. `Box`만 적으면 원시 타입이다. 원시 타입의 변수로 부르는 메서드는 타입 매개변수를 지운 타입으로 검사된다. `Box`의 `put`은 `Object`를 받는 것으로 다루어지고, 3절의 `FruitBox`를 원시 타입으로 쓰면 `put`은 `Fruit`를 받는 것으로 다루어진다. 타입 인자로 하는 검사는 없다.

```java
Box<String> names = new Box<>();
Box raw = names;
raw.put(12);
Object o = names.take();
// o는 12
String s = names.take();
// 실행하면 ClassCastException
```

`Box raw = names`는 컴파일된다. `raw.put(12)`도 컴파일되고, 컴파일러는 검사하지 못했다는 경고를 낸다. 실행하면 `Integer` 객체의 참조가 상자에 들어간다. 상자 객체에는 타입 인자가 적혀 있지 않으므로 막지 못한다. 타입 인자를 적은 타입의 변수가 그 타입에 맞지 않는 객체를 가리키는 상태를 힙 오염이라 한다. 이 예에서는 `Box<String>` 타입의 변수 `names`가 문자열 대신 정수를 담은 상자를 가리키게 되었다.

예외가 나는 줄은 넣는 줄이 아니다. `Object o = names.take()`에서도 나지 않는다. 꺼낸 것을 `Object`로 받는 줄에는 컴파일러가 형변환을 넣지 않기 때문이다. `String s = names.take()`에는 `String`으로의 형변환이 들어 있어서, 이 줄에서 `ClassCastException`이 난다. 1절에서 담는 것 칸이 빈 보관표로 넣은 포도가 주스 기계 앞에서 드러난 것과 같다.

거꾸로 원시 타입 `Box`의 변수를 `Box<String>` 타입의 변수에 넣는 코드도 컴파일된다. 컴파일러는 그 상자가 문자열만 담은 상자인지 검사하지 못하고 경고를 낸다.

### 검사하지 않는 형변환

타입 매개변수로 형변환하는 자리에서도 컴파일러가 검사하지 못하는 일이 생긴다.

```java
class Loose {
  static <T> T as(Object o) {
    return (T) o;
  }
}
```

```java
String s = Loose.as("kim");
// s는 "kim"
Integer n = Loose.as("kim");
// 실행하면 ClassCastException
```

`as`의 매개변수의 타입은 `Object`여서, 넘긴 인자의 타입으로는 `T`가 정해지지 않는다. 컴파일러는 결과를 받는 변수의 타입을 보고 첫째 호출에서는 `T`를 `String`으로, 둘째 호출에서는 `Integer`로 정한다.

`(T) o`는 컴파일되고, 컴파일러는 경고를 낸다. 이 예에서 `T`의 상한은 `Object`이므로, 타입을 지우고 나면 이 형변환은 실행 중에 아무것도 검사하지 않는다. `Integer n = Loose.as("kim")`에서 `as` 안의 형변환은 문자열을 그대로 돌려주고, 돌려받은 것을 `Integer` 타입의 변수에 넣는 자리에서 예외가 난다. 이 자리의 형변환은 컴파일러가 넣은 것이다.

{{< callout type="warning" >}}
**컴파일러가 끝까지 검사하지 못하는 코드가 있다**

이 절의 `raw.put(12)`와 `(T) o`는 컴파일되고, 컴파일러는 타입이 맞는지 끝까지 검사하지 못했다는 경고를 낸다. 타입을 지운 뒤의 타입으로 하는 검사는 남아 있지만, 이 두 자리에서는 넘긴 값이 타입 인자에 맞는지 컴파일러가 확인하지 못한다. 실행 중에도 이 자리에서는 그 값이 타입 인자에 맞는지 검사하지 않는다. 잘못 들어간 것은 뒤에서 그것을 다른 타입으로 쓰는 자리의 형변환에서 `ClassCastException`으로 드러날 수 있고, `Object`로만 쓰면 드러나지 않는다.
{{< /callout >}}

---

## 5. 와일드카드: 타입 인자가 다른 타입을 함께 받기

### 배열과 지네릭 타입의 차이

`Apple`이 `Fruit`의 자손이면 `Apple[]`은 `Fruit[]`로 다룰 수 있다.

```java
Fruit[] fruits = new Apple[1];
fruits[0] = new Grape();
// 실행하면 ArrayStoreException
```

`Fruit[] fruits = new Apple[1]`은 컴파일된다. `fruits[0] = new Grape()`도 컴파일된다. `fruits`의 타입이 `Fruit[]`이고 `Grape`는 `Fruit`로 다룰 수 있기 때문이다. 실행하면 둘째 줄에서 `ArrayStoreException`이 난다. 배열 객체는 자기가 `Apple`의 배열이라는 것을 알고 있어서, 참조를 넣을 때마다 `Apple`로 다룰 수 있는 것인지 검사한다. 배열은 잘못된 대입을 실행 중에 스스로 막는다.

`Box`에서는 같은 모양의 대입을 컴파일러가 받아들이지 않는다.

```java
Box<Apple> apples = new Box<>();
Box<Fruit> fruits = apples;
// 오류: 타입 인자가 다르다
```

`Apple`이 `Fruit`의 자손이어도 `Box<Apple>`은 `Box<Fruit>`로 다룰 수 없다. 이 대입이 된다고 하면 다음 일이 일어난다.

```text
┌──────── 대입이 된다고 하면 ────────┐
│ Box<Fruit> fruits = apples;        │
│   두 변수가 같은 상자를 가리킨다   │
│ fruits.put(new Grape());           │
│   Box<Fruit>이므로 컴파일된다      │
│   상자 객체는 막지 못한다          │
│ Apple a = apples.take();           │
│   사과 상자에서 포도가 나온다      │
└────────────────────────────────────┘
```

`Box<Fruit>` 타입의 변수로는 포도도 넣을 수 있다. 사과 상자를 `Box<Fruit>`로 다루게 하면 사과만 담는다는 약속이 깨진다. 상자 객체에는 타입 인자가 적혀 있지 않아서, 배열처럼 넣을 때 스스로 검사하지도 못한다. 그래서 컴파일러가 이 대입을 받아들이지 않는다. 1절에서 검수원이 사과 상자의 보관표를 과일 상자의 보관표로 바꾸어 주지 않은 것과 같다. 둘째 원리다.

컬렉션도 같다. `List<Apple>`은 `List<Fruit>`로 다룰 수 없다. `ArrayList<Apple>`은 `List<Apple>`로 다룰 수 있다. `ArrayList<E>`가 `List<E>`를 구현한다고 선언되어 있기 때문이다.

| 대입 | 컴파일 | 잘못 넣는 것을 막는 곳 | 왜 |
|:----|:----|:----|:---|
| `Fruit[] f = new Apple[1]` | 된다 | 배열 객체가 넣을 때 검사한다 | 배열 객체는 요소의 타입을 안다 |
| `Box<Fruit> f = new Box<Apple>()` | 안 된다 | 컴파일러가 대입을 받아들이지 않는다 | 받아들이면 사과 상자에 포도를 넣을 길이 생긴다. 상자 객체에는 타입 인자가 적혀 있지 않아 넣을 때 검사하지 못한다 |
| `List<Apple> f = new ArrayList<Apple>()` | 된다 | 막을 것이 없다 | `ArrayList<E>`는 `List<E>`를 구현하고, 타입 인자가 같아서 넣고 꺼내는 타입이 같다 |

### `? extends`: 꺼낸 것을 `Fruit`로 다룬다

사과 상자와 포도 상자를 모두 받는 메서드를 만들려면 매개변수의 타입에 와일드카드 `?`를 쓴다. `Box<? extends Fruit>`는 타입 인자가 `Fruit`이거나 `Fruit`의 자손인 `Box`를 모두 받는 타입이다.

```java
class Juicer {
  static String label(
      Box<? extends Fruit> box) {
    Fruit f = box.take();
    return f.name();
  }
}
```

```java
Box<Apple> apples = new Box<>();
apples.put(new Apple());
String a = Juicer.label(apples);
// a는 "apple"
Box<Grape> grapes = new Box<>();
grapes.put(new Grape());
String g = Juicer.label(grapes);
// g는 "grape"
```

`box`가 가리키는 상자의 타입 인자가 `Apple`인지 `Grape`인지 `label`은 모른다. 무엇이든 `Fruit`로 다룰 수 있다는 것만 안다. 그래서 꺼낸 것은 `Fruit`로 다룬다. 사과든 포도든 `put`에 넘기는 코드는 컴파일되지 않는다.

```java
Box<Apple> apples = new Box<>();
Box<? extends Fruit> box = apples;
Fruit f = box.take();
box.put(new Apple());
// 오류: 어느 과일의 상자인지 모른다
box.put(new Grape());
// 오류: 어느 과일의 상자인지 모른다
```

`box`가 가리키는 것이 포도 상자일 수도 있으므로 컴파일러는 `box.put(new Apple())`을 받아들이지 않는다. 이 예에서 `box`가 가리키는 것이 사과 상자라는 것은 컴파일러가 쓰는 사실이 아니다. 컴파일러는 변수의 타입 `Box<? extends Fruit>`로 검사한다. 이 변수로는 과일을 넣지 못하므로 사과 상자에 포도가 들 일이 없고, 그래서 `Box<Apple>`을 `Box<? extends Fruit>`로 다루어도 된다. 1절의 어느 과일의 상자다.

### `? super`: `Apple`을 넣을 수 있다

`Box<? super Apple>`은 타입 인자가 `Apple`이거나 `Apple`의 조상인 `Box`를 모두 받는 타입이다.

```java
class Packer {
  static void pack(
      Box<? super Apple> box) {
    box.put(new Apple());
  }
}
```

```java
Box<Fruit> fruits = new Box<>();
Packer.pack(fruits);
String f = fruits.take().name();
// f는 "apple"
Box<Object> any = new Box<>();
Packer.pack(any);
Box<Grape> grapes = new Box<>();
Packer.pack(grapes);
// 오류: Grape는 Apple의 조상이 아니다
```

`box`가 가리키는 상자의 타입 인자는 `Apple`이거나 `Fruit`이거나 `Object`다. 어느 것이든 `Apple` 객체의 참조를 넣을 수 있다. 꺼낸 것은 `Object`로만 다룬다. `Box<Object>`일 수도 있어서 무엇이 나올지 모르기 때문이다.

```java
Box<? super Apple> box =
    new Box<Fruit>();
box.put(new Apple());
Object o = box.take();
Apple a = box.take();
// 오류: 꺼낸 것은 Object로 다룬다
```

1절의 사과를 넣어도 되는 상자다.

### `?`: 타입 인자를 묻지 않는다

`Box<?>`는 타입 인자가 무엇이든 받는 타입이다. `Box<? extends Object>`와 뜻이 같다. 꺼낸 것은 `Object`로 다루고, `null`이 아닌 것을 `put`에 넘기는 코드는 컴파일되지 않는다.

```java
Box<String> names = new Box<>();
names.put("kim");
Box<?> box = names;
Object o = box.take();
// o는 "kim"
box.put("lee");
// 오류: 타입 인자가 무엇인지 모른다
```

`Box<?>`는 원시 타입 `Box`와 다르다. 원시 타입 `Box`의 변수로는 무엇이든 `put`에 넘길 수 있고 컴파일러는 경고만 낸다. `Box<?>` 타입의 변수로는 `box.put("lee")`가 컴파일되지 않는다.

4절에서 적을 수 없었던 `o instanceof Box<String>`과 달리 `o instanceof Box<?>`는 적을 수 있다. 타입 인자를 묻지 않아서, 객체에 적힌 것만으로 답할 수 있다.

```java
Object o = new Box<String>();
boolean isBox = o instanceof Box<?>;
// isBox는 true
```

| 변수의 타입 | 가리킬 수 있는 것 | 꺼낸 것을 다룰 수 있는 타입 | `put`에 넘길 수 있는 것 | 왜 |
|:----|:----|:----|:----|:---|
| `Box<Fruit>` | `Box<Fruit>` | `Fruit` | `Fruit`로 다룰 수 있는 참조 | 타입 인자를 정확히 안다 |
| `Box<? extends Fruit>` | `Box<Fruit>`, `Box<Apple>`, `Box<Grape>` | `Fruit` | `null`뿐이다 | 무엇이든 `Fruit`로 다룰 수 있지만, 어느 과일의 상자인지 모른다 |
| `Box<? super Apple>` | `Box<Apple>`, `Box<Fruit>`, `Box<Object>` | `Object` | `Apple`로 다룰 수 있는 참조 | 어느 상자이든 `Apple`을 받지만, 무엇이 나올지 모른다 |
| `Box<?>` | 모든 `Box` | `Object` | `null`뿐이다 | 타입 인자를 묻지 않는다 |

`null`은 어느 참조 타입의 변수에도 들어가므로, 네 타입의 변수 어느 것으로도 `put`에 넘길 수 있다.

---

## 6. 열거형: 정해진 값만 받는 타입

### 정수 상수로 나타낸 값

정해진 몇 개의 값 가운데 하나를 나타낼 때, 값마다 정수 상수를 하나씩 둘 수 있다.

```java
class Sizes {
  static final int SMALL = 0;
  static final int MEDIUM = 1;
  static final int LARGE = 2;
}

class Colors {
  static final int RED = 0;
  static final int GREEN = 1;
}
```

```java
int size = Sizes.SMALL;
size = 7;
size = Colors.GREEN;
boolean same =
    Sizes.SMALL == Colors.RED;
// same은 true
```

네 줄이 모두 컴파일된다. `size`의 타입이 `int`이므로 컴파일러는 `int` 값이면 받아들인다. 크기는 셋 가운데 하나라는 것, 크기와 색은 견줄 수 없다는 것은 프로그래머만 아는 사실이다.

### 열거형의 선언

열거형은 가질 수 있는 값을 선언에 늘어놓은 타입이다. `enum`으로 선언한다.

```java
enum Size {
  SMALL, MEDIUM, LARGE
}

enum Color {
  RED, GREEN
}
```

```java
Size s = Size.SMALL;
s = 7;
// 오류: int는 Size가 아니다
s = Color.GREEN;
// 오류: Color는 Size가 아니다
boolean b = Size.SMALL == Color.RED;
// 오류: 견줄 수 없는 타입이다
```

`Size` 타입의 변수에는 `Size`의 상수와 `null`만 들어간다. 크기는 정해진 셋 가운데 하나라는 사실을 선언에 적었고, 컴파일러가 그 사실로 검사한다. 첫째 원리다.

### 상수는 객체다

`enum`으로 선언한 `Size`는 클래스다. `SMALL`, `MEDIUM`, `LARGE`는 `Size` 타입의 `public static final` 변수이고, 저마다 `Size` 객체 하나를 가리킨다. 이 객체들은 `Size` 클래스가 초기화될 때 선언에 적힌 차례로 한 번씩 만들어진다. 셋째 원리다.

```text
┌───── Size 클래스의 변수와 객체 ──────┐
│ SMALL  ──▶ 객체(이름 SMALL, 순서 0)  │
│ MEDIUM ──▶ 객체(이름 MEDIUM, 순서 1) │
│ LARGE  ──▶ 객체(이름 LARGE, 순서 2)  │
└──────────────────────────────────────┘
```

객체를 더 만들 수는 없다. `new Size()`는 컴파일되지 않는다. 그래서 상수마다 객체는 하나뿐이고, 두 변수가 같은 상수를 담았는지는 `==`로 견준다. 같은 상수이면 같은 객체다.

```java
Size s = Size.SMALL;
Size t = Size.SMALL;
boolean same = s == t;
// same은 true
boolean isSize =
    s.getClass() == Size.class;
// isSize는 true
Size u = new Size();
// 오류: 객체를 더 만들 수 없다
```

열거형은 `Enum` 클래스의 자손이다. 열거형의 선언에는 `extends`를 적을 수 없고, 열거형을 조상으로 적은 클래스 선언도 컴파일되지 않는다. 인터페이스는 구현할 수 있다. 상수가 객체이므로 `Enum`에서 물려받은 메서드를 부를 수 있다.

```java
Size s = Size.LARGE;
String name = s.name();
// name은 "LARGE"
int order = s.ordinal();
// order는 2
String text = "" + s;
// text는 "LARGE"
boolean after =
    s.compareTo(Size.SMALL) > 0;
// after는 true
Size[] all = Size.values();
// all은 [SMALL, MEDIUM, LARGE]
Size m = Size.valueOf("MEDIUM");
boolean same = m == Size.MEDIUM;
// same은 true
```

| 메서드 | 돌려주는 것 | 왜 |
|:----|:----|:---|
| `name()` | 선언에 적은 상수의 이름 | 객체마다 이름을 가지고 있다 |
| `ordinal()` | 선언에 적힌 차례. 0부터 센다 | 객체마다 순서 값을 가지고 있다 |
| `toString()` | 오버라이딩하지 않았으면 상수의 이름 | 문자열과 `+`로 이을 때 쓰인다 |
| `compareTo(other)` | 선언에서 앞에 적힌 상수가 앞서는 순서 | `Enum`이 `Comparable`을 구현한다. 그래서 비교자를 따로 주지 않고 정렬하거나 `TreeSet`에 넣으면 선언의 차례로 놓인다 |
| `Size.values()` | 모든 상수를 선언의 차례로 담은 배열 | 컴파일러가 열거형마다 넣어 주는 클래스 메서드다 |
| `Size.valueOf(name)` | 그 이름의 상수 | 컴파일러가 열거형마다 넣어 주는 클래스 메서드다 |

`valueOf`는 이름이 선언에 적힌 것과 글자 그대로 같아야 상수를 돌려준다. 그런 상수가 없으면 예외를 던진다.

```java
Size s = Size.valueOf("small");
// 실행하면 IllegalArgumentException
```

### switch와 열거형

`switch`는 열거형의 값으로 고를 수 있다. `case`에는 상수의 이름을 적는다.

```java
class Order {
  static int limit(Size s) {
    return switch (s) {
      case SMALL -> 3;
      case MEDIUM -> 5;
      case LARGE -> 10;
    };
  }
}
```

```java
int kg = Order.limit(Size.MEDIUM);
// kg는 5
```

`switch` 식에는 빠진 경우가 없어야 한다. `int` 값으로 고르는 `switch` 식에는 `default`가 있어야 하지만, 열거형으로 고르는 `switch` 식은 상수를 모두 적으면 `default` 없이 컴파일된다. 컴파일러가 `Size`의 상수가 셋뿐이라는 것을 알기 때문이다. `case`를 하나 빼면 컴파일되지 않는다.

```java
class Order2 {
  static int limit(Size s) {
    return switch (s) {
      case SMALL -> 3;
      case LARGE -> 10;
    };
    // 오류: MEDIUM이 빠졌다
  }
}
```

`Size`에 상수를 하나 더하면, `default` 없이 적은 `switch` 식 가운데 그 상수를 다루지 않는 것은 다시 컴파일할 때 오류가 된다. 가질 수 있는 값을 선언에 적었으므로, 빠진 경우를 컴파일러가 찾는다. 첫째 원리다.

열거형 타입의 변수도 참조형 변수여서 `null`을 담을 수 있다. 위의 `limit`에 `null`을 넘기면 `switch`에서 `NullPointerException`이 난다.

---

## 7. 열거형의 필드와 메서드

### 상수마다 딸린 값

열거형은 클래스이므로 필드와 생성자와 메서드를 가진다. 상수의 목록 끝에 세미콜론을 적고 그 아래에 선언한다.

```java
enum Size {
  SMALL(3), MEDIUM(5), LARGE(10);

  private final int kg;

  Size(int kg) {
    this.kg = kg;
  }

  int kg() {
    return kg;
  }
}
```

```java
int kg = Size.MEDIUM.kg();
// kg는 5
int sum = 0;
for (Size s : Size.values()) {
  sum += s.kg();
}
// sum은 18
```

상수 이름 뒤의 괄호 안은 그 상수의 객체를 만들 때 생성자에 넘기는 인자다. `SMALL(3)`이라고 적으면 `SMALL`이 가리키는 객체의 `kg`는 3이다. 열거형의 생성자는 상수의 객체를 만들 때에만 불린다. 접근 제어자를 적지 않아도 `private`이고, `public`은 적을 수 없다. 1절의 주문서에서 크기마다 딸려 있던 무게가 이 필드다. 6절의 `limit`처럼 `switch`로 값을 고르는 대신, 값을 상수의 객체에 담아 두었다.

### 상수마다 다른 메서드 본문

상수 뒤에 중괄호를 붙여 그 상수만의 메서드 본문을 적을 수 있다.

```java
enum Op {
  PLUS {
    @Override
    int apply(int a, int b) {
      return a + b;
    }
  },
  MINUS {
    @Override
    int apply(int a, int b) {
      return a - b;
    }
  };

  abstract int apply(int a, int b);
}
```

```java
int sum = Op.PLUS.apply(10, 3);
// sum은 13
int diff = Op.MINUS.apply(10, 3);
// diff는 7
boolean isOp = Op.PLUS instanceof Op;
// isOp는 true
boolean own =
    Op.PLUS.getClass() == Op.class;
// own은 false
```

중괄호를 붙인 상수는 `Op`의 자손인 익명 클래스의 객체다. `PLUS`와 `MINUS`는 저마다 `apply`를 오버라이딩한 클래스의 객체를 가리킨다. 그래서 `Op.PLUS.getClass()`는 `Op.class`와 같지 않고, `Op.PLUS instanceof Op`는 참이다. `Op` 타입의 변수로 `apply`를 부르면 그 변수가 가리키는 객체의 클래스에 있는 본문이 실행된다. `apply`를 추상 메서드로 선언했으므로, 본문을 적지 않은 상수가 있으면 컴파일되지 않는다.

### 순서 값과 필드

`ordinal()`이 돌려주는 값은 선언에 적힌 차례에서 나온다. 상수의 차례를 바꾸면 자리가 바뀐 상수의 순서 값이 달라진다. 사이에 상수를 하나 넣으면 그 뒤에 있는 상수의 순서 값이 하나씩 커진다. 이 절의 `kg`는 상수마다 생성자에 넘긴 인자로 정해진다. 인자를 그대로 두고 상수의 차례만 바꾸면 `kg`의 값은 달라지지 않는다.

| 상수에 딸린 것 | 정해지는 곳 | 선언의 차례를 바꾸면 | 왜 |
|:----|:----|:----|:---|
| 이름 `name()` | 상수의 이름 | 그대로다 | 선언에 적은 이름이다 |
| 순서 값 `ordinal()` | 선언에 적힌 차례 | 자리가 바뀐 상수의 값이 달라진다 | 차례에서 나오는 값이다 |
| 필드의 값 `kg()` | 생성자에 넘긴 인자 | 인자를 그대로 두면 그대로다 | 상수마다 적어 준 값이다 |

### EnumSet과 EnumMap

열거형의 상수는 수가 정해져 있고 순서 값이 0부터 차례로 붙어 있다. `EnumSet`과 `EnumMap`은 이 사실을 쓰는 컬렉션이다. `EnumSet`은 열거형의 상수만 요소로 담는 `Set`이고, `EnumMap`은 열거형의 상수만 키로 쓰는 `Map`이다.

```java
Set<Size> stock =
    EnumSet.of(Size.LARGE, Size.SMALL);
// stock은 [SMALL, LARGE]
boolean has =
    stock.contains(Size.MEDIUM);
// has는 false
Set<Size> none =
    EnumSet.noneOf(Size.class);
// none은 []
Map<Size, String> tags =
    new EnumMap<>(Size.class);
tags.put(Size.LARGE, "L");
tags.put(Size.SMALL, "S");
// tags는 {SMALL=S, LARGE=L}
```

`EnumSet`의 반복자는 요소를 선언의 차례로 돌려주고, `EnumMap`은 키를 선언의 차례로 둔다. 넣은 차례와는 관계가 없다. `EnumSet.noneOf(Size.class)`와 `new EnumMap<>(Size.class)`는 `Class` 객체를 받는다. 꺾쇠 안에 적은 타입 인자는 객체에 적히지 않으므로, 어느 열거형의 상수를 담을지를 `Class` 객체로 따로 넘겨준다. 컬렉션 객체는 넘겨받은 `Class` 객체로 그것을 안다. 둘째 원리다.

열거형 타입의 변수에는 `null`도 들어가므로, `EnumSet`에 `null`을 넣거나 `EnumMap`에 `null`을 키로 넣는 코드는 컴파일된다. 실행하면 `NullPointerException`이 난다. `EnumMap`의 값으로는 `null`을 넣을 수 있다.

| 컬렉션 | 담는 것 | 도는 차례 | 왜 |
|:----|:----|:----|:---|
| `EnumSet` | 한 열거형의 상수 | 선언의 차례 | 상수마다 순서 값으로 자리가 정해져 있다 |
| `EnumMap` | 한 열거형의 상수를 키로 하는 쌍 | 키의 선언의 차례 | 상수마다 순서 값으로 자리가 정해져 있다 |
| `HashSet<Size>` | 상수와 `null` | 정해져 있지 않다 | 해시코드로 칸을 고른다 |
| 비교자를 주지 않은 `TreeSet<Size>` | 상수 | 선언의 차례 | `compareTo`가 선언의 차례를 따른다 |

---

## 8. 애너테이션: 읽는 쪽이 있어야 뜻이 생긴다

### 선언에 붙이는 표시

애너테이션은 선언에 붙이는 표시다. `@` 뒤에 이름을 적어, 클래스나 메서드나 필드의 선언 앞에 둔다. 애너테이션은 스스로 아무 일도 하지 않는다. 붙은 선언의 코드가 하는 일은 그대로다. 일은 애너테이션을 읽는 쪽이 한다. 1절의 꼬리표와 같다.

| 읽는 쪽 | 읽는 때 | 하는 일 | 왜 |
|:----|:----|:----|:---|
| 컴파일러 | 컴파일할 때 | 표시에 적힌 사실로 검사하거나 경고를 낸다 | 선언과 함께 소스에 적혀 있다 |
| 클래스 파일을 읽는 도구 | 컴파일한 뒤 | 클래스 파일에 남은 표시를 찾는다 | 클래스 파일에 남기도록 선언한 애너테이션 타입이 있다 |
| 실행 중인 프로그램 | 실행 중 | `Class` 객체에서 표시를 찾아 그에 따라 일한다 | 실행 중에 읽을 수 있게 선언한 애너테이션 타입이 있다 |

### 컴파일러가 읽는 애너테이션

`@Override`는 바로 아래의 메서드가 조상의 메서드를 오버라이딩한 것이라고 적는 애너테이션이다. 3절의 `Fruit`를 상속하면서 메서드 이름을 잘못 적은 클래스를 보자.

```java
class Pear extends Fruit {
  String nmae() {
    return "pear";
  }
}
```

```java
Fruit f = new Pear();
String n = f.name();
// n은 "fruit"
```

`Pear`는 컴파일된다. `nmae()`는 오버라이딩이 아니라 새 메서드의 선언이기 때문이다. `name()`은 `Fruit`의 것이 그대로 불린다. 오버라이딩하려 했다는 것은 프로그래머만 아는 사실이다. `@Override`를 붙이면 그 사실이 선언에 적힌다.

```java
class Plum extends Fruit {
  @Override
  // 오류: 조상에 nmae()가 없다
  String nmae() {
    return "plum";
  }
}
```

컴파일러는 `@Override`가 붙은 `nmae()`가 조상의 메서드를 오버라이딩하는지 검사한다. `Fruit`에 그런 메서드가 없으므로 오류로 다룬다. 첫째 원리다. `@Override`는 실행되는 코드를 바꾸지 않는다. 이름을 바르게 적은 메서드는 `@Override`가 있든 없든 똑같이 오버라이딩한다.

`@Deprecated`는 붙은 것을 쓰지 말라고 알리는 표시다. 아래의 `OldBox.size()`를 다른 클래스에서 부르는 코드는 컴파일되고 실행된다. 컴파일러는 그 호출에 경고를 낸다.

```java
class OldBox {
  @Deprecated
  static int size() {
    return 3;
  }
}
```

```java
int n = OldBox.size();
// n은 3
```

`@SuppressWarnings`는 붙은 선언 안에서 난 경고 가운데 괄호 안에 적은 종류의 것을 내지 않게 한다. 4절의 `Loose`에 붙이면 형변환의 경고가 나오지 않는다.

```java
class Loose {
  @SuppressWarnings("unchecked")
  static <T> T as(Object o) {
    return (T) o;
  }
}
```

경고가 나오지 않을 뿐 컴파일러가 검사하지 못했다는 사실은 그대로다. `Integer n = Loose.as("kim")`은 이 애너테이션을 붙인 뒤에도 실행하면 `ClassCastException`이 난다.

| 애너테이션 | 붙이는 곳 | 컴파일러가 하는 일 | 왜 |
|:----|:----|:----|:---|
| `@Override` | 메서드 | 붙은 메서드가 조상의 메서드를 오버라이딩하는지 검사한다 | 오버라이딩하려 했다는 사실을 선언에 적었다 |
| `@Deprecated` | 클래스, 메서드, 필드 같은 선언 | 붙은 것을 쓰는 코드에 경고를 낸다. 같은 클래스 안에서 쓰는 자리처럼 경고가 없는 자리도 있다 | 쓰지 말라는 것을 쓰는 쪽에 알린다 |
| `@SuppressWarnings` | 클래스, 메서드, 변수 같은 선언 | 그 선언 안에서 적어 준 종류의 경고를 내지 않는다 | 어느 종류의 경고를 내지 않을지를 선언에 적는다. 코드가 하는 일은 달라지지 않는다 |

세 애너테이션은 `java.lang` 패키지에 있어서 `import` 없이 쓴다.

---

## 9. 애너테이션 타입을 선언하고 읽기

### 애너테이션 타입의 선언

애너테이션을 붙이려면 그 타입이 선언되어 있어야 한다. 애너테이션 타입은 `@interface`로 선언한다. `@Retention`과 `RetentionPolicy`는 `java.lang.annotation` 패키지에 있다. 이 절의 선언은 `import java.lang.annotation.*;`가 있다고 본다.

```java
import java.lang.annotation.*;

@Retention(RetentionPolicy.RUNTIME)
@interface Cold {
  int max() default 5;
}
```

```java
@Cold(max = 2)
class Crate {
}

@Cold
class Pack {
}

class Tray {
}
```

`Cold`는 애너테이션 타입이고, `Crate` 위의 `@Cold(max = 2)`는 그 타입의 애너테이션이다. `Cold`의 본문에 적은 `max()`를 요소라 한다. 요소는 매개변수가 없는 메서드의 모습으로 선언한다. 붙일 때에는 괄호 안에 `max = 2`처럼 요소의 이름과 값을 적는다. `default`로 기본값을 둔 요소는 적지 않아도 되고, 적을 요소가 없으면 괄호도 뺀다. `Cold`의 선언 위에 붙인 `@Retention(RetentionPolicy.RUNTIME)`은 `Cold` 타입의 애너테이션을 실행 중에 읽을 수 있게 남겨 두라는 뜻이다.

### 실행 중에 읽기

`Class` 객체의 `getAnnotation`은 그 클래스에 붙은 애너테이션을 찾는다. 찾을 애너테이션의 타입은 `Cold.class`처럼 `Class` 객체로 넘긴다.

```java
Cold c = Crate.class
    .getAnnotation(Cold.class);
int max = c.max();
// max는 2
Cold d = Pack.class
    .getAnnotation(Cold.class);
int def = d.max();
// def는 5
Cold e = Tray.class
    .getAnnotation(Cold.class);
boolean none = e == null;
// none은 true
boolean isCold = c instanceof Cold;
// isCold는 true
boolean itf = Cold.class.isInterface();
// itf는 true
```

`@interface`로 선언한 `Cold`는 인터페이스다. `Class` 객체의 `isInterface()`는 그 객체가 나타내는 타입이 인터페이스인지를 알려 주는데, `Cold.class`에서는 참이다. 애너테이션 타입은 모두 `java.lang.annotation.Annotation` 인터페이스의 자손이고, 선언에 `extends`는 적지 않는다.

`getAnnotation`이 돌려주는 것은 `Cold`를 구현한 객체의 참조이고, `max()`를 부르면 붙일 때 적은 값이나 기본값을 돌려준다. 그 클래스에 `Cold` 타입의 애너테이션이 붙어 있지 않으면 `null`을 돌려준다. 셋째 원리다.

`@Cold(max = 2)`를 붙였다고 `Crate`가 하는 일이 달라지지는 않는다. 이 프로그램에서 일이 일어나는 것은 `getAnnotation`으로 읽어서 `max()`의 값에 따라 무엇인가를 하는 코드가 있을 때다. 메서드나 필드의 선언에 붙은 애너테이션도, 그 선언을 나타내는 객체에서 같은 이름의 메서드로 찾는다.

### 요소의 타입과 값

요소의 타입으로 쓸 수 있는 것은 기본형, `String`, `Class`, 열거형, 다른 애너테이션 타입, 그리고 이들을 요소로 하는 1차원 배열이다. 기본형과 `String`인 요소의 값에는 컴파일할 때 값이 정해지는 상수식을 적는다. `Class`인 요소에는 `Crate.class`처럼 적고, 열거형인 요소에는 그 열거형의 상수를 적는다. 메서드를 불러서 얻은 값과 `null`은 적을 수 없다. 애너테이션은 컴파일러가 읽거나 클래스 파일에 적어 두는 것이어서, 값이 컴파일할 때 정해져 있어야 한다.

요소의 이름이 `value`이고 그 요소의 값 하나만 적을 때에는 이름을 빼고 값만 적을 수 있다.

```java
@Retention(RetentionPolicy.RUNTIME)
@interface Label {
  String value();
}

@Label("gift")
class Gift {
}
```

```java
Label l = Gift.class
    .getAnnotation(Label.class);
String v = l.value();
// v는 "gift"
```

`@Label("gift")`는 `@Label(value = "gift")`와 같다. `@Retention(RetentionPolicy.RUNTIME)`도 이 방식으로 적은 것이다. `Retention`의 `value` 요소의 타입이 열거형 `RetentionPolicy`이고, `RUNTIME`은 그 상수다. 기본값이 없는 요소를 빠뜨리거나, 없는 요소의 이름을 적거나, 타입이 맞지 않는 값을 적으면 컴파일되지 않는다.

```java
@Label
// 오류: value의 값이 없다
class Wrap {
}
```

```java
@Cold(max = "two")
// 오류: String은 int가 아니다
class Bin {
}
```

애너테이션의 요소에도 첫째 원리가 닿는다. 요소의 이름과 타입을 선언에 적었으므로, 붙이는 자리에서 컴파일러가 검사한다.

### 어디까지 남는가

애너테이션 타입의 선언에 붙이는 애너테이션이 있다. `@Retention`은 그 타입의 애너테이션이 어디까지 남는지를 정한다. 클래스나 메서드나 필드의 선언에 붙인 애너테이션은 다음과 같이 남는다.

| `RetentionPolicy`의 상수 | 남는 곳 | 읽을 수 있는 쪽 | 왜 |
|:----|:----|:----|:---|
| `SOURCE` | 소스까지. 클래스 파일에 적히지 않는다 | 컴파일러 | 컴파일할 때에만 쓰는 표시다. `@Override`가 이렇게 선언되어 있다 |
| `CLASS` | 클래스 파일까지 | 컴파일러, 클래스 파일을 읽는 도구 | `@Retention`을 붙이지 않은 애너테이션 타입이 이렇게 다루어진다 |
| `RUNTIME` | 클래스 파일에 적히고 실행 중에도 읽힌다 | 컴파일러, 클래스 파일을 읽는 도구, 실행 중인 프로그램 | `getAnnotation`이 찾는 것은 이렇게 선언한 타입의 애너테이션이다 |

`@Retention`을 붙이지 않고 선언한 타입의 애너테이션은 실행 중에 찾을 수 없다.

```java
@interface Plain {
}

@Plain
class Sack {
}
```

```java
Plain p = Sack.class
    .getAnnotation(Plain.class);
boolean none = p == null;
// none은 true
```

`Sack`에 `@Plain`을 붙였고 컴파일도 되었는데, `getAnnotation`은 `null`을 돌려준다. `Plain`이 실행 중에 읽을 수 있게 남도록 선언되지 않았기 때문이다. 오류도 경고도 없다. 붙어 있지 않은 것과 같은 답이 나올 뿐이다. 1절에서 배달원이 읽어야 하는 꼬리표를 입구에서 떼도록 정해 둔 것과 같다. 애너테이션은 읽는 쪽에 닿을 때까지 남아 있어야 읽힌다. 셋째 원리다.

### 어디에 붙일 수 있는가

`@Target`은 그 타입의 애너테이션을 어느 선언에 붙일 수 있는지를 정한다. 괄호 안에는 열거형 `ElementType`의 상수를 적는다.

```java
@Target(ElementType.METHOD)
@interface Slow {
}

class Cart {
  @Slow
  void move() {
  }
}
```

```java
@Slow
// 오류: 메서드에만 붙일 수 있다
class Truck {
}
```

| `ElementType`의 상수 | 붙일 수 있는 곳 | 왜 |
|:----|:----|:---|
| `TYPE` | 클래스, 인터페이스, 열거형, 애너테이션 타입의 선언 | 타입을 선언하는 자리다 |
| `FIELD` | 필드의 선언. 열거형의 상수도 든다 | 열거형의 상수는 그 클래스의 변수다 |
| `METHOD` | 메서드의 선언 | `@Override`가 이렇게 선언되어 있다 |
| `PARAMETER` | 매개변수의 선언 | 매개변수마다 표시를 달리할 수 있다 |
| `CONSTRUCTOR` | 생성자의 선언 | 생성자는 메서드와 따로 센다 |
| `LOCAL_VARIABLE` | 지역 변수의 선언 | 메서드 안의 선언에도 붙인다. 지역 변수에 붙인 것은 클래스 파일에 남지 않는다 |

여러 곳에 붙일 수 있게 하려면 `@Target({ElementType.TYPE, ElementType.METHOD})`처럼 중괄호 안에 상수를 늘어놓는다. `Target`의 `value` 요소의 타입이 `ElementType`의 배열이기 때문이다. 값이 하나일 때에는 중괄호를 뺄 수 있다. 붙일 수 없는 곳에 붙인 애너테이션은 컴파일러가 오류로 다룬다. 붙일 곳을 선언에 적었으므로 컴파일러가 검사한다. 첫째 원리다.

`getAnnotation`은 클래스에 붙은 애너테이션을 그 클래스의 자손 클래스에서는 찾아 주지 않는다. 실행 중에 읽을 수 있는 애너테이션 타입의 선언에 `@Inherited`를 붙이면, 찾는 클래스에 그 타입의 애너테이션이 없을 때 조상 클래스를 따라 올라가며 찾는다. 구현한 인터페이스에 붙은 것은 찾지 않는다.

```java
class SubCrate extends Crate {
}
```

```java
Cold c = SubCrate.class
    .getAnnotation(Cold.class);
boolean none = c == null;
// none은 true
```

| 애너테이션 타입의 선언에 붙이는 것 | 정하는 것 | 붙이지 않으면 | 왜 |
|:----|:----|:----|:---|
| `@Retention` | 어디까지 남는지 | 클래스 파일까지 남고 실행 중에는 찾을 수 없다 | 읽는 쪽에 닿을 때까지 남아 있어야 읽힌다 |
| `@Target` | 어느 선언에 붙일 수 있는지 | 클래스, 필드, 메서드, 매개변수 같은 선언에 붙일 수 있다 | 붙일 곳을 적어 두면 컴파일러가 검사한다 |
| `@Inherited` | 클래스에 붙인 것을 자손 클래스에서도 찾는지 | 붙인 그 클래스에서만 찾는다 | 애너테이션은 붙인 선언의 것이다 |

---

## 10. 실행을 따라가기

과일 상자와 크기와 꼬리표를 한 프로그램에 모았다.

```java
// Shop.java
import java.lang.annotation.*;
import java.util.*;

@Retention(RetentionPolicy.RUNTIME)
@interface Cold {
  int max() default 5;
}

enum Size {
  SMALL(3), LARGE(10);

  private final int kg;

  Size(int kg) {
    this.kg = kg;
  }

  int kg() {
    return kg;
  }
}

class Fruit {
  String name() {
    return "fruit";
  }
}

@Cold(max = 2)
class Apple extends Fruit {
  @Override
  String name() {
    return "apple";
  }
}

class Box<T> {
  private T item;

  void put(T x) {
    item = x;
  }

  T take() {
    return item;
  }
}

public class Shop {
  static String label(
      Box<? extends Fruit> box) {
    return box.take().name();
  }

  public static void main(
      String[] args) {
    Box<Apple> apples = new Box<>();
    apples.put(new Apple());
    String label = label(apples);
    Box<String> notes = new Box<>();
    boolean same = apples.getClass()
        == notes.getClass();
    Map<Size, Integer> stock =
        new EnumMap<>(Size.class);
    stock.put(Size.LARGE, 1);
    stock.put(Size.SMALL, 4);
    int kg = 0;
    for (Size s : stock.keySet()) {
      kg += s.kg() * stock.get(s);
    }
    Cold cold = Apple.class
        .getAnnotation(Cold.class);
    String line = label
        + " " + same
        + " " + stock
        + " " + kg
        + " " + cold.max();
    System.out.println(line);
  }
}
```

`main`이 하는 일을 차례대로 따라가면 이렇다.

| 차례 | 식 | 하는 일 | 그 뒤의 모습 | 왜 |
|:----|:----|:----|:----|:---|
| 1 | `apples.put(new Apple())` | `Apple` 객체의 참조를 상자에 넣는다 | 상자의 `item`이 그 객체를 가리킨다 | 컴파일러는 `Box<Apple>`의 `put`이 `Apple`을 받는 것으로 검사한다 |
| 2 | `label(apples)` | `Box<Apple>`을 `Box<? extends Fruit>` 타입의 매개변수로 넘긴다. 꺼낸 것을 `Fruit`로 다루어 `name()`을 부른다 | `label`은 `"apple"`이다 | `label`은 꺼내기만 한다. 불리는 `name()`은 객체의 클래스인 `Apple`의 것이다 |
| 3 | `apples.getClass() == notes.getClass()` | 두 상자 객체의 클래스를 견준다 | `same`은 `true`다 | 두 객체는 같은 `Box` 클래스의 객체이고, 타입 인자는 객체에 없다 |
| 4 | `new EnumMap<>(Size.class)` | `Size`의 상수를 키로 쓰는 맵을 만든다 | `stock`은 비어 있다 | 타입 인자는 객체에 적히지 않으므로 키의 열거형을 `Class` 객체로 따로 받는다 |
| 5 | `stock.put(Size.LARGE, 1)`, `stock.put(Size.SMALL, 4)` | 상수를 키로, 박싱한 정수를 값으로 넣는다 | `stock`은 `{SMALL=4, LARGE=1}`이다 | `EnumMap`은 키를 넣은 차례가 아니라 선언의 차례로 둔다 |
| 6 | `kg += s.kg() * stock.get(s)` | 키마다 그 상수의 `kg` 필드의 값과 맵의 값을 곱해 더한다 | `kg`는 3 곱하기 4에 10 곱하기 1을 더한 22다 | 상수는 객체이고 저마다 필드의 값을 가진다 |
| 7 | `Apple.class.getAnnotation(Cold.class)` | `Apple` 클래스에 붙은 `Cold`를 찾는다 | `cold.max()`는 2다 | `Cold`는 실행 중에 읽을 수 있게 선언되어 있고, 돌려받은 것은 `Cold`를 구현한 객체다 |
| 8 | `label + " " + same + ...` | 다섯 값을 빈칸으로 잇는다 | `line`은 `"apple true {SMALL=4, LARGE=1} 22 2"`이다 | 맵은 `toString()`이 돌려준 문자열로 이어진다 |

세 원리가 이 프로그램에 모두 들어 있다. `apples`의 타입을 `Box<Apple>`이라고 적었으므로 `apples.put("kim")`은 컴파일되지 않고, `stock`의 키의 타입을 `Size`라고 적었으므로 문자열이나 정수를 키로 넣는 코드도 컴파일되지 않는다. 아는 사실을 선언에 적어서 컴파일러가 검사하게 했다. `apples`와 `notes`가 가리키는 두 객체의 클래스가 같은 것과, `EnumMap`을 만들 때 `Size.class`를 넘기는 것은 타입 인자가 객체에 적히지 않기 때문이다. `Size.SMALL`이 `kg()`로 3을 돌려주는 것은 상수가 `Size` 클래스의 객체이기 때문이고, `cold.max()`를 부를 수 있는 것은 `Cold`가 인터페이스이고 `getAnnotation`이 그것을 구현한 객체를 돌려주기 때문이다. `Cold`의 선언에서 `@Retention(RetentionPolicy.RUNTIME)`을 빼면 `getAnnotation`은 `null`을 돌려주고, `cold.max()`에서 `NullPointerException`이 난다.

---

## 핵심 정리

| 항목 | 핵심 | 왜 |
|:----|:----|:---|
| 지네릭 클래스 | 타입 매개변수를 두고 선언한 클래스다. 쓰는 쪽이 타입 인자를 적는다 | 담을 것의 타입을 선언에 적으면 컴파일러가 넣는 것을 검사하고 꺼낸 것을 그 타입으로 다룬다 |
| 타입 인자 | 기본형은 적을 수 없다. 타입 인자가 다르면 컴파일러에게는 다른 타입이다 | `T`를 쓴 필드와 매개변수는 타입을 지우면 참조를 담는 변수가 된다. 기본형 값은 래퍼 객체로 박싱해서 담는다. 컴파일러는 적어 둔 타입 인자로 검사한다 |
| 상한 | `<T extends Fruit>`는 `T` 자리에 `Fruit`와 그 자손만 받는다 | 선언 안에서 `T` 타입의 변수를 `Fruit`로 다룰 수 있다 |
| 지네릭 메서드 | 반환 타입 앞에 타입 매개변수를 적는다. 타입 인자는 호출마다 정해진다 | 컴파일러가 넘긴 인자의 타입과 결과를 받는 자리의 타입을 보고 타입 인자를 정한다 |
| 타입 소거 | 컴파일러는 검사를 마치고 타입 인자를 지운다. 타입 매개변수는 맨 앞의 상한에서 타입 인자를 지운 타입으로 바뀌고, 형변환이 필요한 자리에는 컴파일러가 형변환을 넣는다 | 타입 인자는 객체에 적히지 않는다. `Box<String>`과 `Box<Integer>`의 객체는 같은 클래스의 객체다 |
| 적을 수 없는 코드 | `new T()`, `new T[3]`, `Object` 타입의 `o`에 대한 `o instanceof T`, `static T` | 타입 매개변수만으로는 실행 중에 그 자리에 온 타입을 알아낼 수 없다. `static T`는 클래스에 하나뿐인 것에 쓰는 쪽마다 다른 타입을 쓰려 한다 |
| 원시 타입 | 지네릭 클래스나 지네릭 인터페이스의 이름에 타입 인자를 붙이지 않고 쓴 타입이다. 이 타입의 변수로는 타입을 지운 뒤의 검사만 통과하면, 타입 인자에 맞지 않는 것을 넣는 코드도 경고와 함께 컴파일된다 | 타입 매개변수를 지운 타입으로만 검사한다. 잘못 넣은 것은 뒤에서 다른 타입으로 쓰는 자리의 형변환에서 드러날 수 있다 |
| 배열과 지네릭 타입 | `Apple[]`은 `Fruit[]`로 다룰 수 있고, `Box<Apple>`은 `Box<Fruit>`로 다룰 수 없다 | 배열 객체는 요소의 타입을 알아서 넣을 때 스스로 검사한다. 상자 객체에는 타입 인자가 적혀 있지 않아 그러지 못하므로, 잘못 넣을 길이 생기는 대입을 컴파일러가 받아들이지 않는다 |
| `Box<? extends Fruit>` | 타입 인자가 `Fruit`이거나 그 자손인 `Box`를 받는다. 꺼낸 것은 `Fruit`로 다루고, `null`이 아닌 것은 넣지 못한다 | 어느 과일의 상자인지 모른다 |
| `Box<? super Apple>` | 타입 인자가 `Apple`이거나 그 조상인 `Box`를 받는다. `Apple`을 넣고, 꺼낸 것은 `Object`로 다룬다 | 어느 상자이든 `Apple`을 받지만 무엇이 나올지 모른다 |
| `Box<?>` | 타입 인자가 무엇이든 받는다. 꺼낸 것은 `Object`로 다루고, `null`이 아닌 것은 넣지 못한다 | 원시 타입과 달리 `null`이 아닌 것을 넣는 코드가 컴파일되지 않는다 |
| 열거형 | 가질 수 있는 값을 선언에 늘어놓은 타입이다. `enum`으로 선언한다 | 변수에는 그 열거형의 상수와 `null`만 들어간다 |
| 열거형의 상수 | 열거형은 클래스이고 상수는 그 클래스의 객체를 가리키는 `public static final` 변수다 | 상수마다 객체가 하나뿐이어서 `==`로 견준다. 객체를 더 만들 수 없다 |
| `name()`, `ordinal()` | 선언에 적은 이름과 선언에 적힌 차례를 돌려준다 | 순서 값은 상수의 자리가 바뀌면 달라진다 |
| `values()`, `valueOf(name)` | 모든 상수의 배열과, 그 이름의 상수를 돌려준다 | 컴파일러가 열거형마다 넣어 주는 클래스 메서드다 |
| `switch`와 열거형 | `switch` 식은 상수를 모두 적으면 `default` 없이 컴파일된다 | 가질 수 있는 값이 선언에 있어서 빠진 경우를 컴파일러가 찾는다 |
| 열거형의 필드와 생성자 | 상수 뒤의 괄호 안은 생성자에 넘기는 인자다 | 상수는 객체여서 저마다 필드의 값을 가진다 |
| 본문이 있는 상수 | 중괄호를 붙인 상수는 그 열거형의 자손인 익명 클래스의 객체다 | 상수마다 메서드의 본문을 달리한다 |
| `EnumSet`, `EnumMap` | 한 열거형의 상수만 요소나 키로 담고, 선언의 차례로 돈다 | 상수는 수가 정해져 있고 순서 값이 붙어 있다 |
| 애너테이션 | 선언에 붙이는 표시다. 스스로 아무 일도 하지 않는다 | 읽는 쪽이 일한다 |
| `@Override` | 오버라이딩하려는 메서드에 붙인다. 이름이나 매개변수를 잘못 적어 오버라이딩이 되지 않으면 컴파일러가 오류로 다룬다 | 오버라이딩하려 했다는 사실을 선언에 적었다 |
| `@interface` | 애너테이션 타입을 선언한다. 요소는 매개변수가 없는 메서드의 모습이다 | 애너테이션 타입은 인터페이스이고, 실행 중에 애너테이션을 찾으면 그것을 구현한 객체를 얻는다 |
| `@Retention` | 클래스나 메서드나 필드의 선언에 붙인 애너테이션이 소스까지, 클래스 파일까지, 실행 중까지 가운데 어디까지 남는지를 정한다 | 읽는 쪽에 닿을 때까지 남아 있어야 읽힌다. 붙이지 않으면 실행 중에 찾을 수 없다 |
| `@Target` | 애너테이션을 붙일 수 있는 선언의 종류를 정한다 | 붙일 수 없는 곳에 붙이면 컴파일되지 않는다 |
| `getAnnotation` | `Class` 객체에서 그 클래스에 붙은 애너테이션을 찾는다. 없으면 `null`을 돌려준다 | 실행 중에 읽을 수 있게 선언한 타입의 것만 찾는다. `@Inherited`를 붙여 선언한 타입의 것은 조상 클래스에서도 찾는다 |

{{< callout type="info" >}}
**용어 정리**
- **지네릭스**: 타입을 비워 두고 클래스와 인터페이스와 메서드를 선언하고, 쓰는 쪽에서 타입을 채우는 기능
- **지네릭 클래스**: 타입 매개변수가 있는 클래스
- **지네릭 메서드**: 자기만의 타입 매개변수가 있는 메서드
- **타입 매개변수**: 지네릭 선언에서 쓰는 쪽이 정할 타입의 자리에 붙인 이름. `Box<T>`의 `T`
- **타입 인자**: 타입 매개변수의 자리에 적는 타입이나 와일드카드. `Box<String>`의 `String`
- **타입 추론**: 적지 않은 타입 인자를 컴파일러가 정하는 일
- **상한**: 타입 매개변수나 와일드카드가 나타내는 타입을 어느 타입으로 다룰 수 있는지 정한 것. `extends` 뒤에 적는다. 타입 매개변수를 선언할 때 상한을 적지 않으면 `Object`가 상한이다
- **타입 소거**: 컴파일러가 검사를 마친 뒤 타입 인자를 지우는 일
- **원시 타입**: 지네릭 클래스나 지네릭 인터페이스의 이름에 타입 인자를 붙이지 않고 쓴 타입. 기본형을 가리키는 말이 아니다
- **힙 오염**: 타입 인자를 적은 타입의 변수가 그 타입에 맞지 않는 객체를 가리키는 상태
- **와일드카드**: 타입 인자의 자리에 적는 `?`. 타입 인자가 다른 여러 타입을 함께 받는다
- **열거형**: 가질 수 있는 값을 선언에 늘어놓은 타입. 클래스의 한 종류다
- **열거형의 상수**: 열거형의 선언에 늘어놓은 이름. 그 열거형의 객체를 가리킨다
- **순서 값**: 열거형의 상수가 선언에 적힌 차례. `ordinal()`이 돌려준다
- **`EnumSet`**: 한 열거형의 상수만 요소로 담는 `Set`
- **`EnumMap`**: 한 열거형의 상수만 키로 쓰는 `Map`
- **애너테이션**: 선언에 붙이는 표시. 컴파일러나 실행 중인 프로그램이 읽는다
- **애너테이션 타입**: `@interface`로 선언한 인터페이스. 그 이름 앞에 `@`를 붙여 애너테이션을 적는다
- **요소**: 애너테이션 타입의 선언에 적은, 매개변수가 없는 메서드 모습의 멤버. 애너테이션을 붙일 때 값을 적는다
- **`@Retention`**: 애너테이션이 어디까지 남는지를 정하는 애너테이션
- **`@Target`**: 애너테이션을 붙일 수 있는 선언의 종류를 정하는 애너테이션
{{< /callout >}}
