---
title: "Chapter 09. java.lang 패키지와 유용한 클래스"
description: "모든 객체에는 Object의 메서드가 있고 무엇이 같은지와 어떻게 글로 적는지는 클래스가 정한다는 것, 내용을 바꿀 수 없는 객체는 여러 곳에서 같이 써도 된다는 것, 컴파일러가 적지 않은 변환을 넣는다는 것을 바탕으로 Object의 toString과 equals와 hashCode, String, StringBuilder, Math, 래퍼 클래스를 살펴본다"
summary: "도서관에서 책 찾기, java.lang과 Object, toString, equals, hashCode, String, StringBuilder, Math, 래퍼 클래스"
date: 2026-02-07
weight: 9
---

`java.lang`의 클래스를 쓰다 보면 이상해 보이는 일을 몇 가지 만난다. 필드의 값이 모두 같은 두 객체를 `equals`로 견주었는데 거짓이 나온다. 객체를 문자열에 이었더니 필드의 값이 아니라 클래스 이름과 `@`와 16진수가 나온다. `title.replace("j", "J");`를 실행했는데 `title`의 내용이 그대로다. `Integer` 타입의 두 변수에 127을 넣고 `==`로 견주면 참인데, 1000을 넣으면 참이 된다는 보장이 없다. `int` 타입의 변수에 `Integer` 타입의 변수를 넣는 문장은 점 하나 없는데도 `NullPointerException`을 낼 수 있다. 따로 떨어져 보이는 이 일들을 이해하는 실마리는 객체가 같다는 것을 누가 정하는지, 객체의 내용을 바꿀 수 있는지, 소스에 적지 않았는데 컴파일러가 넣는 코드가 무엇인지에 있다. 이 장은 도서관의 책과 서가를 종이에 그려 이 셋을 본 다음 `Object`, `String`, `StringBuilder`, `Math`, 래퍼 클래스를 차례로 살핀다. 장 전체를 꿰는 원리는 셋이다.

첫째, **모든 객체에는 `Object`의 메서드가 있고, 무엇이 같은지와 어떻게 글로 적는지는 클래스가 정한다.** `Object`는 모든 클래스의 조상이므로 `Object`에 선언된 `equals`, `hashCode`, `toString`은 어느 객체를 두고도 부를 수 있다. `Object`에 적힌 본문은 필드를 모르므로, 같은 객체일 때만 같다고 답하고 클래스 이름과 수 하나로 글을 적는다. 필드의 값으로 견주고 필드의 값을 글로 적게 하려면 클래스가 이 메서드들을 오버라이딩한다. 같음의 기준을 정했으면, 같다고 답하는 두 객체에서는 해시코드도 같게 나와야 한다.

둘째, **내용을 바꿀 수 없는 객체는 여러 곳에서 같이 써도 된다.** `String`과 래퍼 클래스의 객체는 만든 뒤에 내용을 바꿀 수 없다. 그래서 여러 변수가 한 객체를 가리켜도 한쪽에서 한 일이 다른 쪽에 보이지 않고, 자바는 내용이 같은 문자열 리터럴을 한 객체로 두고, 127 같은 작은 정수 리터럴을 박싱해서 얻는 래퍼 객체도 하나를 같이 쓴다. 같이 쓸 수 있다는 것이 같이 쓴다는 약속은 아니다. 두 변수가 가리키는 객체의 내용이 같아도, 두 변수가 같은 객체를 가리키는지는 그 객체를 어떻게 얻었는지에 따라 다르므로, 내용은 `equals`로 견준다. 내용을 고쳐 가며 만드는 문자열에는 내용을 바꿀 수 있는 `StringBuilder`를 쓴다.

셋째, **컴파일러는 적지 않은 변환을 넣는다.** 문자열에 다른 값을 `+`로 이으면 그 값이 문자열로 바뀌고, 객체는 `toString()`이 돌려준 문자열로 바뀐다. `Object` 타입의 변수에 `int` 값을 넣으면 그 값을 담은 `Integer` 객체의 참조로 바뀌고, `int` 타입의 변수에 `Integer` 객체의 참조를 넣으면 객체에 담긴 값으로 바뀐다. 소스에는 보이지 않아도 실행할 때에는 메서드가 불리고, 객체가 만들어지고, 예외가 날 수 있다.

---

## 1. 도서관에서 책 찾기

작은 도서관이 있다. 이 도서관은 찾는 사람이 많은 책을 두 권씩 들여온다. 책의 뒤표지에는 책 번호가 인쇄되어 있고, 같은 책이면 책 번호가 같다. 도서관은 들여온 책에 권 번호를 따로 붙인다. 권 번호는 책 번호마다 1부터 붙이므로, 같은 책의 첫째 권은 1이고 둘째 권은 2다. 책 번호가 다른 두 권에 같은 권 번호가 붙을 수도 있다.

종이로 해 본다. 책 번호가 17인 책 두 권이다.

```text
┌─────── 첫째 권 ────────┐
│ 책 번호  17            │
│ 권 번호  1             │
└────────────────────────┘
```

```text
┌─────── 둘째 권 ────────┐
│ 책 번호  17            │
│ 권 번호  2             │
└────────────────────────┘
```

두 권이 같으냐는 물음에는 뜻이 둘 있다. 하나는 같은 권이냐는 물음이다. 사서 두 사람이 저마다 책을 한 권씩 손으로 가리킬 때, 두 사람이 가리킨 것이 한 권인지를 묻는다. 위의 두 권은 따로 있는 두 권이므로 답은 아니다이다. 다른 하나는 같은 책이냐는 물음이다. 이 물음의 답은 무엇을 같은 책으로 칠지를 정해야 나온다. 이 도서관은 책 번호가 같으면 같은 책으로 치기로 했다. 그 기준으로는 위의 두 권이 같다. 책 번호와 권 번호가 모두 같아야 같다고 정한 도서관이라면 답이 다르다. 기준은 책에 적혀 있지 않고 도서관이 정한다.

서가에 꽂힌 책은 책등만 보인다. 책등에 무엇을 적을지도 도서관이 정한다. 아무것도 정하지 않으면 책이라는 낱말과 권마다 정한 수 하나만 적힌다. 이 수는 책의 내용과 상관이 없고 다른 권의 수와 겹칠 수도 있다. 그 글로는 무슨 책인지 알 수 없으므로 이 도서관은 책등에 책 번호와 권 번호를 적는다.

서가에는 칸이 여덟 개 있고 0부터 7까지 번호가 붙어 있다. 책을 꽂는 규칙과 찾는 규칙은 이렇다.

```text
┌──────────── 서가 규칙 ─────────────┐
│ 꽂을 때                            │
│   책 번호를 8로 나눈 나머지를 구해 │
│   그 번호의 칸에 꽂는다            │
├────────────────────────────────────┤
│ 찾을 때                            │
│   같은 계산으로 칸을 고르고        │
│   그 칸의 책이 같은 책인지 견준다  │
└────────────────────────────────────┘
```

책 번호 17을 8로 나눈 나머지는 1이므로 첫째 권은 1번 칸에 꽂힌다.

```text
칸  0   1   2   3   4   5   6   7
  ┌───┬───┬───┬───┬───┬───┬───┬───┐
  │   │ 17│   │   │   │   │   │   │
  └───┴───┴───┴───┴───┴───┴───┴───┘
```

손님이 둘째 권을 들고 와서 이 책이 서가에도 있는지 묻는다. 사서는 책 번호 17로 같은 계산을 해서 1번 칸을 고르고, 그 칸의 책과 손님의 책을 견준다. 책 번호가 같으므로 있다고 답한다. 여덟 칸을 다 보지 않고 한 칸만 본다. 책 번호가 25인 책을 들고 오면 나머지가 같아서 같은 1번 칸을 고르지만, 그 칸의 책과 견주면 책 번호가 달라 없다고 답한다. 칸의 번호가 같다고 같은 책은 아니므로 칸을 고른 다음에 견준다.

칸을 고르는 수를 책 번호가 아니라 권 번호에서 구하면 어긋난다. 첫째 권은 권 번호 1로 1번 칸에 꽂혀 있다. 둘째 권을 들고 온 손님에게 사서는 권 번호 2로 2번 칸을 고른다. 2번 칸은 비어 있으므로 없다고 답한다. 같은 책이 서가에 있는데 찾지 못한다. 같은 책으로 치는 두 권에서 칸을 고르는 수가 다르게 나왔기 때문이다. 같은 책으로 치는 두 권에서는 칸을 고르는 수가 같게 나와야 한다.

책은 인쇄한 것이라 내용을 고칠 수 없다. 그래서 열람실의 한 권을 여러 사람이 돌려 보아도 된다. 앞사람이 본 뒤에 내용이 달라져 있을 일이 없다. 고친 책이 필요하면 고친 내용으로 새로 찍고, 먼저 찍은 책은 그대로 남는다. 원고는 다르다. 원고는 공책에 쓰고 지우고 끼워 넣으며 고친다. 두 사람이 한 공책을 같이 쓰면 한 사람이 고친 것을 다른 사람이 보게 된다. 원고를 다 쓰면 그때의 내용으로 책을 찍는다. 그 뒤에 공책을 더 고쳐도 찍어 둔 책은 달라지지 않는다.

서가에는 책이나 카드처럼 손으로 집어 꽂을 수 있는 것만 둔다. 대출 횟수 3이라는 수 자체는 꽂을 수 없다. 수를 서가에 두려면 그 수를 적은 카드를 만들어 꽂는다. 이 도서관에서는 손님이 수를 건네면 사서가 카드로 바꾸어 꽂고, 손님이 수를 달라고 하면 카드에 적힌 수를 읽어 준다. 손님은 카드를 만든 적이 없지만 서가에는 카드가 꽂혀 있다. 사서는 1부터 10까지처럼 찾는 사람이 많은 수의 카드를 미리 한 장씩 만들어 두고, 같은 수를 받을 때마다 그 한 장을 쓴다. 카드에 적힌 수도 고칠 수 없으므로 한 장을 여러 곳에 써도 된다.

이 종이에서 세 가지를 알 수 있다. 두 권이 같은지는 같은 권인지와 같은 책인지의 두 물음이고, 같은 책의 기준과 책등에 적는 글은 도서관이 정하며, 같은 책으로 치는 두 권에서는 칸을 고르는 수도 같아야 한다. 고칠 수 없는 것은 여럿이 같이 써도 되고, 고쳐 가며 만드는 것은 따로 둔다. 그리고 손님이 하지 않은 일을 사서가 대신 해서, 손님이 건넨 적 없는 카드가 서가에 생긴다.

종이의 것들은 자바의 다음 것들에 해당한다.

| 종이 | 자바 | 왜 |
|:----|:----|:---|
| 같은 권인가 | `a == b` | 두 변수에 든 참조가 같은 객체를 가리키는지를 본다 |
| 같은 책인가 | `a.equals(b)` | 클래스가 정한 기준으로 견준다 |
| 책등에 적는 글 | `toString()` | 객체를 나타내는 문자열을 클래스가 정한다 |
| 칸을 고르는 수 | `hashCode()` | 같다고 답하는 두 객체에서는 같은 `int` 값이 나와야 한다 |
| 인쇄한 책 | `String` 객체 | 만든 뒤에 내용을 바꿀 수 없다 |
| 원고를 쓰는 공책 | `StringBuilder` 객체 | 내용을 바꿀 수 있고, 다 쓰면 `String`을 만든다 |
| 수를 적은 카드 | `Integer` 같은 래퍼 클래스의 객체 | 기본형 값은 객체가 아니어서, `Object` 타입의 변수 같은 자리에는 값을 담은 객체의 참조가 들어간다 |
| 사서 | 컴파일러 | 소스에 적지 않은 변환을 넣는다 |

---

## 2. java.lang과 Object

### import 없이 쓰는 패키지

`String`, `System`, `Math`, `Integer`, `Object`는 모두 `java.lang` 패키지의 클래스다. `ArithmeticException`이나 `NullPointerException` 같은 예외 클래스도 이 패키지에 있다. 다른 패키지의 클래스는 `java.util.Arrays`처럼 패키지 이름을 붙여 적거나 `import`를 적어야 하지만, `java.lang` 패키지의 `public` 클래스와 인터페이스는 `import`를 따로 적지 않고 이름만 적는다. 컴파일러가 모든 소스 파일에 `import java.lang.*;`가 적혀 있는 것처럼 이름을 찾기 때문이다.

이 패키지가 그런 대우를 받는 까닭은 언어가 이 패키지의 클래스에 기대고 있기 때문이다.

| 언어의 규칙 | 기대는 클래스 | 왜 |
|:----|:----|:---|
| `Book`처럼 부모 클래스를 따로 적지 않고 선언한 클래스의 부모 클래스 | `Object` | 모든 객체가 함께 가지는 메서드를 한 클래스에 둔다 |
| 문자열 리터럴 `"hello"` | `String` | 리터럴의 값이 이 클래스의 객체다 |
| `Object` 타입의 변수에 `int` 값을 넣는 식 | `Integer` 같은 래퍼 클래스 | 값이 이 클래스의 객체의 참조로 바뀐다 |
| 정수를 0으로 나누는 식 | `ArithmeticException` | 정수를 0으로 나누면 이 클래스의 예외가 난다 |

### Object의 메서드

`Object`는 모든 클래스의 조상이다. 그래서 모든 객체에는 `Object`에서 물려받은 메서드가 있고, 그 가운데 `public` 메서드는 어느 객체를 두고도 부를 수 있다. 배열도 객체라서 같다. 이 장에서 다루는 메서드는 다섯이고, `clone()`만 `public`이 아니다.

| 메서드 | 묻는 것 | `Object`에 적힌 본문이 하는 일 | 왜 |
|:----|:----|:----|:---|
| `toString()` | 이 객체를 나타내는 문자열 | 클래스 이름, `@`, 해시코드를 16진수로 적은 것을 이어서 돌려준다 | `Object`는 자손 클래스의 필드를 모른다 |
| `equals(Object)` | 인자로 받은 객체와 같은가 | 같은 객체일 때만 참을 돌려준다 | 무엇을 같다고 칠지는 클래스마다 다르다 |
| `hashCode()` | 이 객체에서 얻는 `int` 값 하나 | 그 객체에 정해진 값을 돌려준다. 다른 객체의 값과 겹칠 수 있다 | `equals`가 같은 객체인지만 보므로 해시코드도 필드의 값과 상관없이 정한다 |
| `getClass()` | 이 객체를 만든 클래스 | 그 클래스를 나타내는 객체를 돌려준다. 오버라이딩할 수 없다 | 객체의 클래스는 객체가 만들어질 때 정해지고 바뀌지 않는다 |
| `clone()` | 이 객체의 복사본 | 필드의 값을 그대로 옮긴 새 객체를 돌려준다. `protected`이고, 복사해도 된다고 표시하지 않은 클래스의 객체에서는 예외를 던진다(7절) | 복사해도 되는지와 어디까지 복사할지는 클래스가 정한다 |

앞의 셋은 클래스가 오버라이딩해서 뜻을 정하는 메서드다. 첫째 원리다. 아무것도 오버라이딩하지 않은 클래스로 `Object`의 본문이 하는 일을 본다. `number`는 책 번호이고 `copy`는 권 번호다.

```java
class Book {
  final int number;
  final int copy;

  Book(int number, int copy) {
    this.number = number;
    this.copy = copy;
  }
}
```

```java
Book a = new Book(17, 1);
Book b = new Book(17, 1);
boolean same = a.equals(b);
// same은 false
boolean self = a.equals(a);
// self는 true
String text = a.toString();
boolean named =
    text.startsWith("Book@");
// named는 true
```

`Book`에는 `equals`도 `toString`도 선언하지 않았지만 `Object`에서 물려받았으므로 부를 수 있다. `a`와 `b`가 가리키는 두 객체는 필드의 값이 모두 같은데도 `a.equals(b)`는 거짓이다. `Object`의 `equals`는 두 참조가 같은 객체를 가리키는지만 본다. `a.toString()`이 돌려준 문자열은 `Book@`으로 시작하고 그 뒤에 해시코드를 16진수로 적은 것이 붙는다. 책 번호도 권 번호도 들어 있지 않다.

### getClass: 객체를 만든 클래스

```java
Object o = new Book(17, 1);
String name = o.getClass().getName();
// name은 "Book"
boolean isBook =
    o.getClass() == Book.class;
// isBook은 true
Object s = "hello";
String full = s.getClass().getName();
// full은 "java.lang.String"
```

변수 `o`의 타입은 `Object`이지만 `o.getClass()`는 `o`가 가리키는 객체를 만든 클래스를 알려 준다. 돌려주는 것은 그 클래스를 나타내는 `Class` 타입의 객체다. `Book.class`는 `Book` 클래스를 나타내는 그 객체를 적는 식이다. 실행 중인 프로그램에서 클래스 하나를 나타내는 `Class` 객체는 하나이므로 `==`로 견줄 수 있다. `getName()`은 클래스의 이름을 문자열로 돌려준다. 여기에서 `package`를 적지 않고 선언한 `Book`은 `"Book"`이고, `String`은 `"java.lang.String"`이다. `Object`의 `toString`이 맨 앞에 적는 클래스 이름이 이 이름이다.

`instanceof`와 `getClass()`는 다른 것을 묻는다. `o instanceof Book`은 `o`가 가리키는 객체를 `Book`으로 다룰 수 있는지를 물으므로, `Book`의 자손 클래스의 객체에도 참이다. `o.getClass() == Book.class`는 그 객체를 만든 클래스가 바로 `Book`인지를 물으므로, 자손 클래스의 객체에는 거짓이다.

---

## 3. toString: 객체를 글로 적기

`toString()`은 객체를 나타내는 문자열을 돌려주는 메서드다. `Object`의 본문은 클래스 이름과 해시코드만 적는다. 필드의 값이 보이게 하려면 클래스가 오버라이딩한다. 첫째 원리다.

```java
class Book {
  final int number;
  final int copy;

  Book(int number, int copy) {
    this.number = number;
    this.copy = copy;
  }

  @Override
  public String toString() {
    return number + "번 책 "
        + copy + "권";
  }
}
```

`Object`의 `toString`이 `public`이므로 오버라이딩하는 메서드에도 `public`을 적는다. 오버라이딩하는 메서드는 접근 범위를 좁힐 수 없다.

```java
Book book = new Book(17, 1);
String a = book.toString();
// a는 "17번 책 1권"
String b = "찾은 책: " + book;
// b는 "찾은 책: 17번 책 1권"
String c = String.valueOf(book);
// c는 "17번 책 1권"
```

`toString()`을 적은 곳은 첫 줄뿐이지만 세 줄 모두에서 `Book`의 `toString`이 실행된다. `"찾은 책: " + book`처럼 `+`의 한쪽이 문자열이면 다른 쪽은 문자열로 바뀐다. 다른 쪽이 객체의 참조이면 그 객체의 `toString()`이 돌려준 문자열을 쓴다. 소스에 적지 않은 변환이고, 셋째 원리다. `String.valueOf(book)`도 같은 문자열을 돌려주고, `System.out.println(book)`도 그 문자열을 출력한다.

참조가 `null`일 때에는 다르다.

```java
Book none = null;
String d = "찾은 책: " + none;
// d는 "찾은 책: null"
String e = String.valueOf(none);
// e는 "null"
```

문자열로 바꾸는 코드는 참조가 `null`이면 `toString()`을 부르지 않고 `"null"`이라는 문자열을 쓴다. `none.toString()`이라고 직접 적으면 `null`인 참조로 인스턴스 메서드를 부르는 것이므로 `NullPointerException`이 난다.

| 적은 식 | 하는 일 | 왜 |
|:----|:----|:---|
| `"글" + x` | `x`를 문자열로 바꾸어 잇는다. `x`가 객체의 참조이면 `toString()`을 부른다. 참조가 `null`이거나 `toString()`이 돌려준 것이 `null`이면 `"null"`을 쓴다. 기본형 값이면 그 값을 적은 문자열을 쓴다 | `+`의 한쪽이 문자열이면 다른 쪽을 문자열로 바꾸는 변환이 들어간다 |
| `String.valueOf(x)` | `x`의 타입에 맞는 `valueOf`가 골라진다. `Object`를 받는 것이 골라지면 `x`가 `null`일 때 `"null"`을, 아닐 때 `x.toString()`이 돌려준 것을 돌려준다 | 받는 타입마다 메서드를 오버로딩해 두었다. `char[]`을 받는 것은 배열에 든 글자를 이은 문자열을 만든다 |
| `x.toString()` | 객체의 `toString`을 부른다. `x`가 `null`이면 `NullPointerException`이 난다 | 인스턴스 메서드를 부르는 식이다 |

배열은 `toString`을 오버라이딩하지 않는다. 그래서 배열을 문자열에 이으면 요소가 차례로 나오지 않고 `Object`의 `toString`이 만든 문자열이 나온다. 요소를 적은 문자열은 `java.util.Arrays`의 `toString` 같은 메서드가 배열을 받아서 만든다.

---

## 4. equals: 같음의 기준

### Object의 equals

```java
Book a = new Book(17, 1);
Book b = new Book(17, 2);
boolean same = a.equals(b);
// same은 false
```

3절의 `Book`은 `equals`를 오버라이딩하지 않았다. 그래서 `Object`의 `equals`가 실행되고, 이 메서드는 `a == b`와 같은 답을 낸다. 두 객체는 따로 만든 것이므로 거짓이다. 1절의 말로는 같은 권이냐는 물음에 답한 것이다.

### 기준을 정하기

같은 책이냐는 물음에 답하게 하려면 `Book`이 `equals`를 오버라이딩해서 기준을 정한다. 이 도서관의 기준은 책 번호다.

```java
class Book {
  final int number;
  final int copy;

  Book(int number, int copy) {
    this.number = number;
    this.copy = copy;
  }

  @Override
  public boolean equals(Object other) {
    if (other instanceof Book b) {
      return number == b.number;
    }
    return false;
  }

  @Override
  public String toString() {
    return number + "번 책 "
        + copy + "권";
  }
}
```

| 적은 것 | 하는 일 | 왜 |
|:----|:----|:---|
| 매개변수 `Object other` | 어느 객체의 참조든 받는다 | `Object`의 `equals`와 매개변수의 타입이 같아야 오버라이딩이다 |
| `other instanceof Book b` | 받은 것이 `Book`으로 다룰 수 있는 객체인지 확인한다. `other`가 `null`이면 거짓이다 | `Book`이 아닌 객체나 `null`과는 같다고 답하지 않는다 |
| `number == b.number` | 책 번호만 견준다 | 이 클래스가 정한 같음의 기준이다. `copy`는 기준에 넣지 않았다 |

```java
Book a = new Book(17, 1);
Book b = new Book(17, 2);
Book c = new Book(25, 1);
boolean same = a.equals(b);
// same은 true
boolean one = a == b;
// one은 false
boolean other = a.equals(c);
// other는 false
boolean none = a.equals(null);
// none은 false
boolean text = a.equals("17");
// text는 false
```

`a`와 `b`가 가리키는 객체는 따로 만든 두 객체라서 `a == b`는 거짓이고, 책 번호가 같아서 `a.equals(b)`는 참이다. 두 식은 다른 것을 묻는다.

| 식 | 묻는 것 | 왜 |
|:----|:----|:---|
| `a == b` | 두 변수에 든 참조가 같은 객체를 가리키는가. 둘 다 `null`일 때에도 참이다 | 참조형 변수에 든 것은 참조다 |
| `a.equals(b)` | `a`가 가리키는 객체의 클래스가 정한 기준으로 두 객체가 같은가 | `equals`는 클래스가 오버라이딩하는 메서드다. `Object`에 적힌 `equals`가 그대로 실행되면 `a == b`와 답이 같다 |

`a.equals(b)`는 `a`가 가리키는 객체의 메서드를 부르는 식이다. `a`가 `null`이면 `NullPointerException`이 난다.

무엇을 기준으로 삼을지는 그 클래스의 객체가 무엇을 나타내는지에 달려 있다. `String`은 문자열의 내용이 같으면 같다고 답하도록 `equals`를 오버라이딩했다. 그래서 따로 만든 두 문자열 객체도 내용이 같으면 `equals`가 참이다. 9절의 `Integer`는 인자도 `Integer` 객체이고 담은 정수가 같으면 같다고 답한다. 배열과 7절의 `StringBuilder`는 `equals`를 오버라이딩하지 않아서 같은 객체일 때만 참이다.

### 매개변수의 타입이 Object인 까닭

`equals`의 매개변수를 제 클래스의 타입으로 적으면 오버라이딩이 되지 않는다.

```java
class Label {
  final String text;

  Label(String text) {
    this.text = text;
  }

  public boolean equals(Label other) {
    return text.equals(other.text);
  }
}
```

```java
Label a = new Label("소설");
Label b = new Label("소설");
Object c = b;
boolean typed = a.equals(b);
// typed는 true
boolean plain = a.equals(c);
// plain은 false
```

`Label`에는 `equals`가 둘 있다. `Object`에서 물려받은 `equals(Object)`와 새로 선언한 `equals(Label)`이다. 이름이 같고 매개변수의 타입이 다르므로 오버로딩이다. 컴파일러는 메서드를 부르는 쪽 식의 타입에서 부를 수 있는 메서드를 찾고, 그 가운데에서 인자로 적은 식의 타입에 맞는 것을 고른다. 여기에서는 `a`의 타입이 `Label`이므로 두 메서드가 모두 후보에 든다. `b`의 타입은 `Label`이라 `equals(Label)`이 골라지고, `c`의 타입은 `Object`라 `equals(Object)`가 골라진다. `b`와 `c`는 같은 객체를 가리키는데도 답이 다르다. `Object` 타입의 매개변수로 객체를 받아 `equals`를 부르는 코드는 모두 `equals(Object)`를 부른다. 5절의 `Shelf`가 그런 코드다. `equals(Label)` 위에 `@Override`를 적으면 오버라이딩할 메서드가 없다는 까닭으로 컴파일되지 않으므로, 이 어긋남을 컴파일할 때 알 수 있다.

### equals가 지킬 약속

`equals`를 부르는 코드는 `equals`가 다음 약속을 지킨다고 믿고 적혀 있다. 아래에서 `a`, `b`, `c`는 `null`이 아닌 참조다.

| 약속 | 뜻 | 왜 |
|:----|:----|:---|
| 자기와 같다 | `a.equals(a)`는 참이다 | 넣어 둔 객체를 그 객체로 찾을 수 있어야 한다 |
| 방향을 바꾸어도 같다 | `a.equals(b)`와 `b.equals(a)`의 답이 같다 | 찾는 코드가 어느 쪽 객체의 `equals`를 부르는지에 따라 답이 달라지면 안 된다 |
| 건너서도 같다 | `a.equals(b)`와 `b.equals(c)`가 참이면 `a.equals(c)`도 참이다 | 같은 것끼리 묶었을 때 한 묶음 안의 것은 모두 서로 같아야 한다 |
| 물을 때마다 같다 | 견주는 데 쓰는 값이 바뀌지 않았으면 여러 번 불러도 답이 같다 | 넣을 때의 답과 찾을 때의 답이 같아야 한다 |
| `null`과 같지 않다 | `a.equals(null)`은 거짓이다 | `null`은 어느 객체도 가리키지 않는다 |

`Book`의 `equals`가 `"17"`이라는 문자열에 참을 돌려주게 만들었다고 해 본다. `a.equals("17")`은 참이지만 `"17".equals(a)`는 거짓이다. `String`의 `equals`는 인자가 문자열이 아니면 거짓을 돌려주기 때문이다. 방향을 바꾸면 답이 달라지므로 둘째 약속이 깨진다. 다른 클래스의 객체와 같다고 답하는 `equals`는 그 클래스의 `equals`와 답을 맞출 수 없으면 이 약속을 지킬 수 없다. `Book`을 상속한 클래스가 `equals`를 다른 기준으로 오버라이딩할 때에도 같은 일이 생길 수 있다. `Book`의 `equals`는 자식 클래스의 객체를 같다고 답하는데, 자식 클래스의 `equals`는 `Book` 객체를 다르다고 답할 수 있다.

---

## 5. hashCode: 같으면 같아야 하는 수

### 칸을 고르는 수

`hashCode()`는 객체에서 `int` 값 하나를 얻는 메서드이고, 그 값을 해시코드라 한다. 해시코드는 많은 객체 가운데에서 같은 객체를 찾을 때, 견줄 대상을 줄이는 데 쓴다. 1절의 서가를 코드로 옮긴다.

```java
class Shelf {
  private final Object[] slots =
      new Object[8];

  void put(Object item) {
    slots[slot(item)] = item;
  }

  boolean has(Object item) {
    Object found = slots[slot(item)];
    return item.equals(found);
  }

  private int slot(Object item) {
    return Math.floorMod(
        item.hashCode(), 8);
  }
}
```

`slot`은 객체의 해시코드를 8로 나눈 나머지를 구한다. `Math.floorMod(n, 8)`은 `n`이 음수여도 0부터 7까지의 수를 돌려준다(8절). `put`은 그 번호의 칸에 참조를 넣는다. `has`는 같은 계산으로 칸을 고르고, 그 칸에 든 것과 `equals`로 견준다. 칸이 비어 있으면 `found`가 `null`이고, 4절의 약속대로 `equals`는 거짓을 돌려준다. 매개변수의 타입이 `Object`이므로 `Shelf`는 어느 클래스의 객체든 받는다. `item.equals(found)`에서 `item`과 `found`의 타입은 모두 `Object`이므로 컴파일러가 고르는 메서드는 `equals(Object)`다. 실행할 때 `item`이 `Book` 객체를 가리키면 `Book`이 오버라이딩한 `equals(Object)`의 본문이 실행된다. `hashCode`도 같다.

이 `Shelf`는 설명하려고 칸마다 객체를 하나만 두게 줄인 것이다. 같은 칸을 고르는 객체를 또 넣으면 앞에 넣은 것의 자리를 차지한다. 표준 라이브러리의 `java.util.HashSet`에서 원소를 찾거나 `java.util.HashMap`에서 키를 찾을 때에도, 해시코드로 견줄 대상을 줄인 다음 `equals`가 정한 기준으로 같은지 판단한다. 이 클래스들은 한 칸에 여러 객체를 둘 수 있다.

### equals가 참이면 같은 해시코드

`Book`의 같음의 기준은 책 번호다. 해시코드도 책 번호에서 만든다.

```java
class Book {
  final int number;
  final int copy;

  Book(int number, int copy) {
    this.number = number;
    this.copy = copy;
  }

  @Override
  public boolean equals(Object other) {
    if (other instanceof Book b) {
      return number == b.number;
    }
    return false;
  }

  @Override
  public int hashCode() {
    return number;
  }

  @Override
  public String toString() {
    return number + "번 책 "
        + copy + "권";
  }
}
```

```java
Shelf shelf = new Shelf();
shelf.put(new Book(17, 1));
Book second = new Book(17, 2);
boolean has = shelf.has(second);
// has는 true
Book third = new Book(25, 1);
boolean other = shelf.has(third);
// other는 false
```

넣은 객체와 찾는 객체는 따로 만든 두 객체다. 둘의 해시코드가 17로 같아서 같은 1번 칸을 고르고, 그 칸에서 `equals`가 참을 돌려주므로 `has`는 참이다. 책 번호가 25인 객체도 해시코드 25를 8로 나눈 나머지가 1이라 같은 칸을 고르지만, `equals`가 거짓을 돌려주므로 거짓이다.

`equals`로 같은 두 객체에서 다른 해시코드가 나오면 1절의 서가에서 본 일이 생길 수 있다. `Book`을 상속해 `hashCode`만 권 번호를 돌려주게 바꾼 클래스다.

```java
class OddBook extends Book {
  OddBook(int number, int copy) {
    super(number, copy);
  }

  @Override
  public int hashCode() {
    return copy;
  }
}
```

```java
Shelf shelf = new Shelf();
shelf.put(new OddBook(17, 1));
OddBook second = new OddBook(17, 2);
boolean has = shelf.has(second);
// has는 false
```

두 객체는 책 번호가 같아서 `equals`로는 같다. 그런데 넣은 객체의 해시코드는 1이고 찾는 객체의 해시코드는 2다. `has`는 2번 칸을 보고, 그 칸이 비어 있으므로 `second.equals(null)`을 부른다. 답은 거짓이다. 1번 칸에 넣어 둔 객체와는 견주어 보지 못한다. `equals`만 오버라이딩하고 `hashCode`를 그대로 두어도 같은 일이 생길 수 있다. `Object`의 `hashCode`가 돌려주는 값은 필드의 값과 상관없이 정해지므로, 따로 만든 두 객체에서 같은 값이 나온다는 보장이 없다.

그래서 `equals`의 기준을 정하면 `equals`가 참인 두 객체에서 같은 해시코드가 나와야 한다. 앞의 `Book`은 이 약속을 지키도록 `hashCode`도 함께 오버라이딩했다. 첫째 원리의 뒤쪽이다.

| 물음 | 답 | 왜 |
|:----|:----|:---|
| `a.equals(b)`가 참이면 두 객체의 해시코드가 같아야 하는가 | 같아야 한다 | 해시코드로 칸을 고른 다음에 `equals`로 견준다. 칸이 다르면 견주지 못한다 |
| 두 객체의 해시코드가 같으면 `a.equals(b)`가 참인가 | 참이 아닐 수 있다 | `int` 값의 가짓수는 정해져 있어서 다른 객체가 같은 값을 가질 수 있다. 같은 칸에 온 다른 객체는 `equals`가 가려낸다 |
| 한 객체의 해시코드가 실행하는 동안 달라져도 되는가 | `equals`가 견주는 값이 바뀌지 않았으면 같아야 한다 | 넣을 때 고른 칸과 찾을 때 고른 칸이 같아야 한다 |

{{< callout type="warning" >}}
`equals`를 오버라이딩하고 `hashCode`를 그대로 두어도 컴파일되고, 두 객체를 `equals`로 직접 견주는 코드도 바르게 실행된다. `equals`가 참인 두 객체의 해시코드가 다르면, 해시코드로 칸을 고르는 코드에서는 넣어 둔 객체와 같다고 치는 객체를 찾는데도 없다는 답이 나올 수 있다.
{{< /callout >}}

`String`은 문자열의 내용에서 해시코드를 만든다. 내용이 같은 두 문자열 객체는 해시코드가 같고, 해시코드가 같은 두 문자열의 내용이 다를 수 있다.

```java
String a = new String("abc");
String b = new String("abc");
boolean hashSame =
    a.hashCode() == b.hashCode();
// hashSame은 true
int h1 = "Aa".hashCode();
// h1은 2112
int h2 = "BB".hashCode();
// h2는 2112
boolean same = "Aa".equals("BB");
// same은 false
```

`Book`의 필드는 `final`이라서 객체를 만든 뒤에 책 번호가 바뀌지 않는다. 책 번호를 바꿀 수 있었다면 어긋날 수 있다. 서가에 넣은 다음에 책 번호를 17에서 18로 바꾸면, 객체는 넣을 때 고른 1번 칸에 그대로 있는데 찾을 때에는 2번 칸을 고른다. 같음의 기준으로 삼은 값을 바꿀 수 없으면 이런 일이 생기지 않는다. 둘째 원리가 여기에서도 쓰인다.

---

## 6. String: 바꿀 수 없는 문자열

### 내용을 바꾸는 메서드가 없다

```java
String title = "java";
String upper = title.toUpperCase();
// upper는 "JAVA"
// title은 "java"
title.replace("j", "J");
// title은 "java"
```

`String`에는 객체의 내용을 바꾸는 메서드가 없다. `toUpperCase()`나 `replace` 같은 메서드는 `title`이 가리키는 객체를 고치지 않고, 결과를 내용으로 하는 문자열을 돌려준다. 돌려준 값을 받지 않은 `title.replace("j", "J");`는 아무것도 남기지 않는다. `String` 객체는 만들어진 뒤에 내용이 바뀌지 않는다. 둘째 원리의 바꿀 수 없는 객체다. 클래스 선언에 `final`을 붙이면 그 클래스를 상속할 수 없는데, `String`은 `final` 클래스다. 그래서 `String`을 상속해 내용을 바꾸는 메서드를 더한 클래스도 만들 수 없다.

변수에 다른 문자열을 넣는 것은 객체를 바꾸는 것이 아니다.

```java
String a = "ab";
String b = a;
a = a + "c";
// a는 "abc"
// b는 "ab"
```

`a + "c"`는 `"abc"`를 내용으로 하는 문자열 객체를 새로 만든다. `a = a + "c";`는 그 객체의 참조를 변수 `a`에 넣는다. 바뀐 것은 변수 `a`에 든 참조이고, `"ab"`인 객체는 그대로다. `b`는 그 객체를 가리키고 있으므로 `"ab"`다. `a += "c";`라고 적어도 같은 일을 한다.

| 바꿀 수 없어서 되는 일 | 뜻 | 왜 |
|:----|:----|:---|
| 여러 곳에서 같이 가리킨다 | 여러 변수와 여러 객체의 필드가 한 문자열 객체를 가리켜도 된다 | 어느 쪽도 내용을 바꿀 수 없으므로 다른 쪽이 보는 내용이 달라지지 않는다 |
| 복사하지 않고 넘긴다 | 메서드에 문자열을 넘겨도 그 메서드가 문자열의 내용을 바꾸지 못한다 | 넘긴 쪽이 가진 문자열이 호출 뒤에도 그대로다 |
| 해시코드가 달라지지 않는다 | 내용에서 만든 해시코드가 넣을 때와 찾을 때 같다 | 5절에서 본 대로, 같음의 기준으로 삼은 값이 바뀌지 않는다 |
| 리터럴을 한 객체로 둔다 | 내용이 같은 문자열 리터럴은 한 객체를 가리킨다 | 같이 가리켜도 서로에게 보이는 변화가 없다 |

### 문자열의 메서드

```java
String s = "hello";
int n = s.length();
// n은 5
char c = s.charAt(1);
// c는 'e'
String sub = s.substring(1, 3);
// sub는 "el"
int at = s.indexOf("l");
// at은 2
int no = s.indexOf("z");
// no는 -1
boolean has = s.contains("ell");
// has는 true
String r = s.replace("l", "L");
// r은 "heLLo"
String t = "  hi  ".strip();
// t는 "hi"
// s는 "hello"
```

| 메서드 | 돌려주는 것 | 왜 |
|:----|:----|:---|
| `length()` | 문자열에 든 `char`의 개수 | 배열의 `length`는 필드이고 문자열의 `length()`는 메서드다 |
| `charAt(i)` | `i`번 자리의 `char`. 번호는 0부터 센다 | 배열의 번호와 같은 방법으로 센다. 범위를 벗어난 번호를 주면 `StringIndexOutOfBoundsException`이 난다 |
| `substring(a, b)` | `a`번 자리부터 `b`번 자리 앞까지를 내용으로 하는 문자열 | 끝 번호를 빼고 세면 `b - a`가 길이다 |
| `indexOf(x)` | `x`가 처음 나오는 자리의 번호. 없으면 -1 | 자리 번호가 될 수 없는 수로 없음을 알린다 |
| `contains(x)` | `x`가 들어 있으면 참 | 자리는 필요 없고 있는지만 물을 때 쓴다 |
| `replace(a, b)` | `a`를 모두 `b`로 바꾼 내용의 문자열 | 원래 객체는 바꿀 수 없으므로 결과를 돌려준다 |
| `strip()` | 양 끝의 공백을 뺀 내용의 문자열 | 위와 같다 |
| `toUpperCase()`, `toLowerCase()` | 대문자나 소문자로 바꾼 내용의 문자열 | 위와 같다 |
| `isEmpty()` | 길이가 0이면 참 | 빈 문자열 `""`도 객체이고 `null`과 다르다 |
| `equals(x)` | `x`도 `String` 객체이고 내용이 같으면 참 | `String`이 정한 같음의 기준이 내용이다 |
| `compareTo(x)` | 차례로 보아 앞이면 음수, 내용이 같으면 0, 뒤이면 양수 | 처음으로 다른 자리의 `char` 값으로 차례를 정한다. 그런 자리가 없으면 짧은 쪽이 앞이다 |

`compareTo`와 여러 문자열을 다루는 메서드의 예다.

```java
int order = "apple".compareTo("banana");
boolean before = order < 0;
// before는 true
String[] parts = "a,b,c".split(",");
// parts.length는 3
// parts[1]은 "b"
String joined = String.join("-", parts);
// joined는 "a-b-c"
```

`split`은 인자로 받은 구분자가 나오는 곳에서 문자열을 잘라 배열로 돌려준다. 인자를 하나만 주면 잘라 낸 결과의 끝에 있는 빈 문자열은 배열에 넣지 않는다. 구분자는 정규 표현식이라는 규칙으로 읽으므로, 그 규칙에서 특별한 뜻을 가진 글자는 그대로 적으면 그 글자 자체를 뜻하지 않을 수 있다. 쉼표는 그런 글자가 아니다. `String.join`은 클래스 메서드이고, 첫 인자를 사이에 끼워 나머지 문자열을 잇는다.

### 같은 내용, 같은 객체

```java
String a = "hello";
String b = "hello";
String c = new String("hello");
String part = "hel";
String d = part + "lo";

boolean ab = a == b;
// ab는 true
boolean ac = a == c;
// ac는 false
boolean ad = a == d;
// ad는 false
boolean eq = a.equals(c) && a.equals(d);
// eq는 true
```

```text
a ──┐
    ├──▶ "hello"  리터럴의 객체
b ──┘
c ─────▶ "hello"  new로 만든 객체
d ─────▶ "hello"  이어서 만든 객체
```

네 변수가 가리키는 문자열은 내용이 모두 같고, 객체는 셋이다.

| 문자열을 얻은 방법 | 가리키는 객체 | 왜 |
|:----|:----|:---|
| 리터럴 `"hello"` | 내용이 같은 리터럴은 어느 클래스에 적혀 있든 한 객체다 | 언어의 규칙이 그렇게 정했다. 내용을 바꿀 수 없으므로 같이 가리켜도 된다 |
| 상수식 `"hel" + "lo"` | 리터럴 `"hello"`와 같은 객체다 | 컴파일러가 값을 미리 구해 리터럴처럼 다룬다 |
| `new String("hello")` | 새로 만든 객체다 | `new`는 객체를 새로 만든다 |
| 실행할 때 이은 `part + "lo"` | 새로 만든 객체다 | 상수식이 아닌 연결의 결과는 실행할 때 만든다 |
| `d.intern()` | 리터럴 `"hello"`와 같은 객체다 | `intern()`은 문자열 풀에서 내용이 같은 문자열 객체를 찾아 돌려준다 |

상수식은 컴파일할 때 값이 정해진다고 자바가 정한 식이다. `"hel" + "lo"`는 문자열 리터럴끼리 이은 상수식이다. 위의 `part`는 `final` 변수가 아니므로 `part + "lo"`는 상수식이 아니다. `final String part = "hel";`로 선언했다면 이 연결도 상수식이다.

문자열 풀은 같은 내용에 대해 문자열 객체를 하나만 두는 곳이다. 문자열 리터럴과 문자열 상수식은 풀의 객체를 가리킨다. `intern()`은 풀에 내용이 같은 객체가 있으면 그 객체를 돌려주고, 없으면 제 객체를 풀에 넣고 돌려준다.

둘째 원리가 말하는 것은 같이 써도 된다는 것까지다. 내용이 같은 두 문자열이 같은 객체인지는 그 문자열을 리터럴로 적었는지, 실행할 때 만들었는지에 따라 다르다. 프로그램이 알려는 것은 내용이 같은지이므로 문자열은 `equals`로 견준다. `==`가 거짓이라고 내용이 다른 것은 아니다. 위의 `ac`와 `ad`가 그렇다.

---

## 7. StringBuilder: 바꿀 수 있는 문자열

### 실행할 때 이어서 만든 문자열

`String`은 내용을 바꿀 수 없으므로, 실행할 때 문자열을 이으면 이은 결과를 담은 새 객체가 생긴다.

```java
String s = "";
for (int i = 1; i <= 4; i++) {
  s += i;
}
// s는 "1234"
```

```text
반복  이어서 만든 문자열  길이
1     "1"                 1
2     "12"                2
3     "123"               3
4     "1234"              4
```

이 반복문의 `s += i;`는 그때까지 이은 문자열과 `i`를 적은 문자열을 이은 새 `String` 객체를 만들고, 그 참조를 `s`에 넣는다. 네 번의 연결 결과는 차례로 `"1"`, `"12"`, `"123"`, `"1234"`다. 앞서 만든 문자열 객체의 내용은 바뀌지 않는다. 반복이 끝나면 `s`는 마지막에 만든 `"1234"`를 가리킨다.

`StringBuilder`는 내용을 바꿀 수 있는 문자열이다.

```java
StringBuilder sb = new StringBuilder();
for (int i = 1; i <= 4; i++) {
  sb.append(i);
}
String s = sb.toString();
// s는 "1234"
```

`StringBuilder` 객체는 글자를 적어 둘 자리를 안에 가지고 있다. 이 자리를 버퍼라 한다. `append`는 받은 값을 문자열로 바꾸어 버퍼에 이어 적는다. 새 `StringBuilder` 객체는 만들지 않는다. 버퍼에 더 적을 자리가 모자라면 버퍼가 늘어나고, 그때에도 `sb`가 가리키는 `StringBuilder` 객체는 그대로다. 다 이은 다음 `toString()`을 부르면 그때의 내용으로 `String` 객체를 만들어 돌려준다. 1절의 공책과 책이다.

| 견줄 것 | `String` | `StringBuilder` | 왜 |
|:----|:----|:----|:---|
| 내용 | 바꿀 수 없다 | 바꿀 수 있다 | 같이 쓰는 값과 고쳐 가며 만드는 것을 다른 클래스로 나누었다 |
| 고치는 메서드 | 결과를 내용으로 하는 문자열을 돌려준다 | 제 내용을 고친다. `append`와 `insert` 같은 메서드는 제 참조를 돌려준다 | 바꿀 수 없는 객체는 결과를 새 값으로 줄 수밖에 없다 |
| 만드는 방법 | 리터럴로 적을 수 있다 | 리터럴이 없어서 `new`로 만든다 | 문자열 리터럴은 `String`의 값이다 |
| `equals` | 내용이 같으면 참 | 같은 객체일 때만 참 | `StringBuilder`는 `equals`를 오버라이딩하지 않았다 |

### 고치는 메서드

```java
StringBuilder sb =
    new StringBuilder("Hello");
sb.append(" World");
// sb.toString()은 "Hello World"
sb.insert(5, ",");
// sb.toString()은 "Hello, World"
sb.replace(7, 12, "Java");
// sb.toString()은 "Hello, Java"
sb.delete(5, 6);
// sb.toString()은 "Hello Java"
sb.reverse();
// sb.toString()은 "avaJ olleH"
int n = sb.length();
// n은 10
```

| 메서드 | 하는 일 | 왜 |
|:----|:----|:---|
| `append(x)` | `x`를 문자열로 바꾸어 끝에 붙인다 | `x`의 타입에 맞는 `append`가 골라진다. `Object`를 받는 것은 `String.valueOf`와 같은 방법으로 바꾼다 |
| `insert(i, x)` | `i`번 자리에 `x`를 끼워 넣는다 | 뒤의 글자는 뒤로 밀린다 |
| `replace(a, b, x)` | `a`번 자리부터 `b`번 자리 앞까지를 `x`로 바꾼다 | 번호는 `substring`과 같은 방법으로 센다 |
| `delete(a, b)` | `a`번 자리부터 `b`번 자리 앞까지를 지운다 | 위와 같다 |
| `reverse()` | 내용을 거꾸로 놓는다. 위의 예에서는 `"Hello Java"`가 `"avaJ olleH"`가 된다 | 제 내용을 고친다 |
| `toString()` | 그때의 내용으로 `String` 객체를 만들어 돌려준다 | 다 만든 문자열은 바꿀 수 없는 값으로 내놓는다 |

`String`의 `replace`는 원래 객체를 두고 결과를 돌려주지만, `StringBuilder`의 `replace`는 제 내용을 고친다. 이름이 같아도 하는 일이 다르다.

위 표의 `append`, `insert`, `replace`, `delete`, `reverse`는 제 내용을 고치고 제 참조를 돌려준다. 그래서 호출을 점으로 이어 적을 수 있다.

```java
StringBuilder sb = new StringBuilder();
StringBuilder back = sb.append("a");
boolean one = back == sb;
// one은 true
sb.append("b").append(1).append('c');
// sb.toString()은 "ab1c"
```

`sb.append("a")`가 돌려준 참조는 `sb`와 같은 객체를 가리킨다. 새 객체가 아니다. `sb.append("b").append(1)`은 `sb.append("b")`가 돌려준 참조로 다시 `append`를 부르는 식이고, 세 번의 `append`가 모두 한 객체를 고친다.

### 한 객체를 두 변수가 가리킬 때

```java
StringBuilder a =
    new StringBuilder("ab");
StringBuilder b = a;
a.append("c");
// b.toString()은 "abc"
String snap = a.toString();
a.append("d");
// snap은 "abc"
// b.toString()은 "abcd"
```

6절의 `String`에서는 `a = a + "c";`를 실행한 뒤에도 `b`가 `"ab"`였다. 여기에서는 `b`로 본 내용이 `"abc"`로 달라졌다. `a.append("c")`는 변수 `a`가 아니라 `a`가 가리키는 객체를 바꾸고, `b`가 같은 객체를 가리키고 있기 때문이다. `toString()`이 만든 `snap`의 문자열은 따로 있는 `String` 객체라서, 그 뒤에 `StringBuilder`를 더 고쳐도 `"abc"` 그대로다.

바꿀 수 있는 객체를 여러 곳에서 같이 가리키면, 한 곳에서 바꾼 것이 다른 곳에 보인다. 그래서 누가 그 객체를 가리키고 누가 바꾸는지를 따져야 한다. 바꿀 수 없는 객체에서는 한쪽이 내용을 고쳐 다른 쪽에 보이게 할 수 없다. 둘째 원리를 뒤집어 본 모습이다.

### StringBuilder의 equals

```java
StringBuilder x =
    new StringBuilder("abc");
StringBuilder y =
    new StringBuilder("abc");
boolean same = x.equals(y);
// same은 false
String xs = x.toString();
boolean text = xs.equals(y.toString());
// text는 true
```

`StringBuilder`는 `equals`와 `hashCode`를 오버라이딩하지 않았다. 내용이 같아도 따로 만든 객체이면 `equals`가 거짓이다. 내용을 견주려면 `toString()`으로 `String`을 만들어 견준다. `"abc".equals(x)`도 거짓이다. `String`의 `equals`는 인자가 `String`이 아니면 거짓을 돌려준다.

### 복사본과 clone

바꿀 수 있는 객체를 따로 가지려면 복사본을 만든다. `Object`의 `clone()`은 객체의 필드에 든 값을 그대로 옮긴 새 객체를 만든다. 원고의 제목과 본문을 가진 클래스다.

```java
class Draft implements Cloneable {
  String title;
  StringBuilder text;

  Draft(String title, String text) {
    this.title = title;
    this.text = new StringBuilder(text);
  }

  @Override
  public Draft clone() {
    try {
      Draft copy =
          (Draft) super.clone();
      copy.text =
          new StringBuilder(text);
      return copy;
    } catch (
        CloneNotSupportedException e) {
      throw new IllegalStateException(
          "복사할 수 없다", e);
    }
  }
}
```

| 적은 것 | 하는 일 | 왜 |
|:----|:----|:---|
| `implements Cloneable` | 이 클래스의 객체를 복사해도 된다고 표시한다 | `Cloneable`에는 선언된 메서드가 없다. `clone()`은 `Object`에서 물려받은 메서드이고, `Object`의 `clone()`은 이 표시가 없는 클래스의 객체에서 부르면 `CloneNotSupportedException`을 던진다 |
| `public Draft clone()` | `protected`인 `clone`을 `public`으로 넓히고 돌려주는 타입을 `Draft`로 적는다 | 다른 클래스에서 부르고, 받은 쪽이 형변환하지 않게 한다. 오버라이딩하는 메서드는 매개변수의 타입을 바꿀 수 없지만, 돌려주는 타입은 자손 타입으로 좁힐 수 있다 |
| `super.clone()` | `Object`의 `clone()`을 부른다. 원본과 클래스가 같고 각 필드에 든 값도 같은 새 객체가 나온다 | 필드를 하나씩 옮기는 일을 `Object`가 한다. 생성자는 실행되지 않는다 |
| `copy.text = ...` | 본문을 담은 `StringBuilder`를 따로 만들어 복사본에 넣는다 | 옮겨진 것은 참조라서, 그대로 두면 두 객체가 한 `StringBuilder`를 가리킨다 |
| `catch` | `CloneNotSupportedException`을 잡아 unchecked 예외로 바꾸어 던진다 | `Draft`는 `Cloneable`을 구현했으므로 이 예외가 나지 않는다. checked 예외라서 잡거나 넘긴다고 적어야 컴파일된다 |

```java
Draft a = new Draft("제목", "가");
Draft b = a.clone();
b.text.append("나");
String at = a.text.toString();
// at은 "가"
String bt = b.text.toString();
// bt는 "가나"
boolean sameTitle = a.title == b.title;
// sameTitle은 true
```

`super.clone()`이 하는 복사는 필드에 든 값만 옮기는 얕은 복사다. 필드에 든 값이 참조이면 참조가 옮겨지고, 그 참조가 가리키는 객체는 복사되지 않는다. `copy.text`에 새 `StringBuilder`를 넣는 줄이 없다면 두 `Draft` 객체의 `text`가 한 객체를 가리켜서, `b.text.append("나")`가 `a`의 본문도 바꾼다. `title`은 따로 복사하지 않았다. 두 객체의 `title`이 한 문자열 객체를 가리키지만, 문자열은 내용을 바꿀 수 없으므로 한쪽에서 한 일이 다른 쪽에 보일 수 없다. 원본과 복사본에서 따로 고칠 내용이라면 그 내용을 담은 객체도 따로 만들어야 한다. 바꿀 수 없는 객체는 고칠 수 없으므로 같이 가리켜도 된다. 둘째 원리다.

배열의 `clone()`도 같은 얕은 복사다. 배열에서는 `clone()`이 `public`이고 `CloneNotSupportedException`을 잡지 않아도 된다.

---

## 8. Math: 클래스 메서드로 하는 계산

`Math`는 수를 계산하는 클래스 메서드를 모아 둔 클래스다. `Math` 객체를 만들지 않고 클래스 이름으로 메서드를 부른다. 생성자가 `private`이라 다른 클래스에서 `new Math()`로 객체를 만들 수 없다.

```java
int a = Math.abs(-10);
// a는 10
int b = Math.max(3, 7);
// b는 7
double c = Math.pow(2, 10);
// c는 1024.0
double d = Math.sqrt(16);
// d는 4.0
int e = Math.floorMod(-3, 8);
// e는 5
int f = -3 % 8;
// f는 -3
```

| 메서드 | 돌려주는 것 | 왜 |
|:----|:----|:---|
| `abs(x)` | `x`의 절댓값. `int`와 `long`에서 가장 작은 값은 그대로 돌려준다 | `int`, `long`, `float`, `double`을 받는 메서드를 오버로딩해 두었고, 받은 타입과 같은 타입으로 돌려준다. `byte`나 `short` 값은 `int`로 넓혀져 넘어간다 |
| `max(a, b)`, `min(a, b)` | 둘 가운데 큰 값, 작은 값 | 위와 같다 |
| `pow(a, b)` | `a`의 `b` 제곱. 타입은 `double`이다 | 인자와 결과가 `double`인 메서드 하나만 있다. `int` 변수에 넣으려면 형변환을 적는다 |
| `sqrt(x)` | `x`의 제곱근. 타입은 `double`이다 | 위와 같다 |
| `floorMod(a, b)` | `a`를 `b`로 나눈 나머지. 0이 아니면 부호가 `b`를 따른다 | `a % b`의 결과는 0이 아니면 부호가 `a`를 따르므로, `a`가 음수이면 음수가 나올 수 있다 |

`Math.pow(2, 10)`에서 2와 10은 `int` 값인데 `pow`의 두 매개변수는 `double` 타입이다. 두 값은 메서드에 넘어갈 때 `double` 값으로 넓혀진다. 소스에 적지 않은 변환이 들어가는 셋째 원리의 한 예다.

`floorMod`와 `%`는 두 수의 부호가 같을 때에는 답이 같다. 부호가 다르고 나누어떨어지지 않을 때 답이 다르다. 5절의 `Shelf`가 `%` 대신 `floorMod`를 쓴 까닭이 이것이다. 해시코드는 음수일 수 있고, 배열의 칸 번호는 음수가 될 수 없다.

`Math.random()`은 0.0보다 크거나 같고 1.0보다 작은 `double` 값을 부를 때마다 새로 골라 돌려준다. `(int) (Math.random() * 6) + 1`은 1부터 6까지의 정수 가운데 하나가 된다.

### 정수로 맞추기

실수를 정수로 맞추는 방법은 여럿이고, 가운데에 놓인 수와 음수에서 답이 갈린다.

| 방법 | 고르는 정수 | 1.5 | -1.5 | 2.5 | 왜 |
|:----|:----|:----|:----|:----|:---|
| `Math.floor(x)` | `x`보다 크지 않은 정수 가운데 가장 큰 것 | 1.0 | -2.0 | 2.0 | 수직선의 왼쪽으로 간다. `double`을 돌려준다 |
| `Math.ceil(x)` | `x`보다 작지 않은 정수 가운데 가장 작은 것 | 2.0 | -1.0 | 3.0 | 수직선의 오른쪽으로 간다. `double`을 돌려준다 |
| `Math.round(x)` | 가장 가까운 정수. 두 정수의 한가운데이면 큰 쪽 | 2 | -1 | 3 | 한가운데의 수를 보낼 쪽을 하나로 정했다. `x`가 `double`이면 `long`을 돌려준다 |
| `Math.rint(x)` | 가장 가까운 정수. 두 정수의 한가운데이면 짝수 쪽 | 2.0 | -2.0 | 2.0 | 한가운데의 수에서 어느 쪽을 고를지가 두 정수 가운데 어느 것이 짝수인지에 달려 있다. `double`을 돌려준다 |
| `(int) x` | `int`로 나타낼 수 있는 범위에서는 소수점 아래를 버린 정수 | 1 | -1 | 2 | 실수를 정수 타입으로 형변환하면 0에 가까운 쪽으로 간다 |

```java
long r = Math.round(-1.5);
// r은 -1
double fl = Math.floor(-1.5);
// fl은 -2.0
int cut = (int) -1.5;
// cut은 -1
```

`Math.round(-1.5)`는 -2가 아니라 -1이다. -1.5는 -2와 -1의 한가운데이고, `round`는 한가운데의 수를 큰 쪽으로 보낸다. `round`가 돌려주는 타입은 인자가 `double`일 때 `long`이므로, `int` 변수에 넣으려면 형변환을 적어야 한다.

### 범위를 벗어나면 예외를 던지는 계산

```java
int max = Integer.MAX_VALUE;
int wrapped = max + 1;
// wrapped는 -2147483648
int sum = Math.addExact(max, 1);
// 실행하면 ArithmeticException이 난다
```

`+`는 결과가 `int`의 범위를 벗어나도 알려 주지 않고 다른 값을 낸다. `Math.addExact`는 같은 덧셈을 하되 결과가 범위를 벗어나면 `ArithmeticException`을 던진다.

| 메서드 | 하는 계산 | 왜 |
|:----|:----|:---|
| `addExact(a, b)`, `subtractExact(a, b)`, `multiplyExact(a, b)` | 더하기, 빼기, 곱하기. 결과가 타입의 범위를 벗어나면 `ArithmeticException`을 던진다 | 범위를 벗어난 값으로 계산을 이어 가지 않게 한다. 검사할 계산을 프로그램이 고른다 |
| `toIntExact(x)` | `long` 값을 `int`로 바꾼다. `int`의 범위를 벗어나면 `ArithmeticException`을 던진다 | `long` 값을 `(int)`로 형변환하면 위쪽 비트를 버리고, 범위를 벗어났다는 것을 알려 주지 않는다 |
| `absExact(x)` | 절댓값. 결과가 타입의 범위를 벗어나면 `ArithmeticException`을 던진다 | `int`에서 가장 작은 값은 절댓값이 `int`의 범위에 없어서, `Math.abs`는 그 값을 그대로 돌려준다 |

---

## 9. 래퍼 클래스: 기본형 값을 담은 객체

### 값을 객체로 쓰는 자리

5절의 `Shelf`는 `Object` 타입으로 객체를 받는다. `Object` 타입의 변수와 매개변수와 배열의 칸에는 참조만 들어가고, 기본형 값은 객체가 아니다. 수 3을 서가에 넣으려면 3을 담은 객체가 있어야 한다. 기본형마다 그 값을 하나 담는 클래스가 `java.lang`에 있고, 이 클래스들을 래퍼 클래스라 한다. 1절의 수를 적은 카드다.

| 기본형 | 래퍼 클래스 | 왜 |
|:----|:----|:---|
| `byte`, `short`, `long`, `float`, `double`, `boolean` | `Byte`, `Short`, `Long`, `Float`, `Double`, `Boolean` | 기본형의 이름에서 첫 글자를 대문자로 적은 이름이다 |
| `int` | `Integer` | 줄이지 않은 낱말을 이름으로 삼았다 |
| `char` | `Character` | 위와 같다 |

```text
Object
 ├─ Number
 │   ├─ Byte, Short, Integer, Long
 │   └─ Float, Double
 ├─ Character
 └─ Boolean
```

수를 담는 여섯 클래스는 추상 클래스 `Number`를 상속한다. 래퍼 클래스는 모두 `final` 클래스이고, 래퍼 클래스의 객체는 `String`처럼 만든 뒤에 담은 값을 바꿀 수 없다.

| 래퍼 클래스로 할 수 있는 일 | 예 | 왜 |
|:----|:----|:---|
| 기본형 값 하나를 객체에 담는다 | `Integer.valueOf(3)` | 참조만 들어가는 자리에 값을 둘 수 있다 |
| 래퍼 타입의 변수로 값이 없음을 나타낸다 | `Integer count = null;` | 참조형 변수에는 어느 객체도 가리키지 않는 `null`을 넣을 수 있다. 기본형 변수에는 넣을 수 없다 |
| 그 타입에 관한 상수와 메서드를 모아 둔다 | `Integer.MAX_VALUE`, `Integer.parseInt("100")` | 기본형 값에는 점을 찍어 부를 메서드가 없다 |

값을 담고 꺼내는 메서드는 이렇다.

```java
Integer boxed = Integer.valueOf(3);
int value = boxed.intValue();
// value는 3
double wide = boxed.doubleValue();
// wide는 3.0
```

`Integer.valueOf(3)`은 3을 담은 `Integer` 객체의 참조를 돌려준다. `intValue()`는 담긴 값을 `int`로 돌려준다. `doubleValue()`처럼 다른 숫자 타입으로 꺼내는 메서드는 `Number`에 선언되어 있어서 수를 담는 래퍼 클래스에 모두 있다.

### 박싱과 언박싱

`Integer.valueOf(3)`이나 `boxed.intValue()`를 직접 적지 않아도 같은 뜻의 변환이 일어나는 자리가 있다. 셋째 원리다.

```java
Integer boxed = 3;
int value = boxed;
// value는 3
int sum = boxed + 4;
// sum은 7
Object any = 3;
boolean isInt = any instanceof Integer;
// isInt는 true
```

| 적은 코드 | 컴파일러가 넣는 변환 | 왜 |
|:----|:----|:---|
| `Integer boxed = 3;` | 3을 담은 `Integer` 객체의 참조로 바꾼다. 이것을 박싱이라 한다 | 변수의 타입이 래퍼 클래스인데 넣는 값이 기본형이다 |
| `int value = boxed;` | `boxed.intValue()`로 값을 꺼낸다. 이것을 언박싱이라 한다 | 변수의 타입이 기본형인데 넣는 값이 래퍼 객체의 참조다 |
| `boxed + 4` | `boxed`를 언박싱한 다음 더한다 | 더하기는 기본형 값으로 한다 |
| `Object any = 3;` | 3을 `Integer`로 박싱하고 그 참조를 넣는다 | `int` 값에 맞는 래퍼 클래스가 `Integer`다 |

박싱은 그 기본형에 맞는 래퍼 클래스로만 된다. `int` 값을 박싱한 것은 `Integer` 객체다.

```java
Long big = 3L;
Long wrong = 3;
// 오류
```

`long` 변수에는 `int` 값 3을 넣을 수 있지만, `Long` 변수에는 넣을 수 없다. `int` 값을 `long`으로 넓힌 다음 `Long`으로 박싱하는 두 변환을 한 번의 대입에서 이어서 하지는 않는다. 3을 박싱한 것은 `Integer` 객체이고, `Integer`는 `Long`의 자손이 아니다.

박싱은 값 하나에 일어난다. `int[]` 타입의 배열을 `Object[]` 타입의 변수에 넣을 수는 없다. 배열의 요소가 하나씩 박싱되지는 않는다.

`Shelf`에 수를 넣는 코드도 같은 변환을 거친다.

```java
Shelf shelf = new Shelf();
shelf.put(3);
boolean has = shelf.has(3);
// has는 true
```

`put`의 매개변수는 `Object` 타입이므로 `shelf.put(3)`의 3은 `Integer` 객체로 박싱되어 넘어간다. `Integer`는 담은 값을 해시코드로 돌려주고, 담은 값이 같으면 `equals`가 참이도록 두 메서드를 오버라이딩했다. 그래서 `has(3)`은 같은 3번 칸을 고르고 참을 돌려준다.

### 래퍼 객체를 견주기

```java
Integer a = 1000;
Integer b = 1000;
boolean eq = a.equals(b);
// eq는 true
boolean prim = a == 1000;
// prim은 true
Integer c = 127;
Integer d = 127;
boolean small = c == d;
// small은 true
```

| 식 | 견주는 것 | 왜 |
|:----|:----|:---|
| `a.equals(b)` | 담은 값 | `Integer`가 `equals`를 오버라이딩했다. 인자도 `Integer` 객체이고 담은 정수가 같으면 참이다 |
| `a == 1000` | 값 | `Integer`와 `int`를 견주므로 `Integer` 쪽을 언박싱해서 값으로 견준다 |
| `a < b` | 값 | `<`는 수에만 쓰는 연산자라서 두 쪽을 언박싱한다 |
| `a == b` | 참조 | 두 쪽이 모두 `Integer` 변수이면 언박싱하지 않고 같은 객체인지를 본다 |

`a == b`는 두 변수가 같은 객체를 가리키는지를 묻는다. 1000을 두 번 박싱해서 얻은 두 참조가 같은 객체를 가리키는지는 정해져 있지 않다. 그래서 `a == b`의 답으로 담은 값이 같은지를 알 수 없다. `c == d`는 참이다. `127`처럼 `int` 타입의 상수식을 박싱할 때 그 값이 -128부터 127까지이면, 같은 값을 박싱한 두 참조가 같은 `Integer` 객체를 가리키도록 정해져 있기 때문이다. `Integer.valueOf`도 이 범위의 값에는 같은 객체의 참조를 돌려준다. 래퍼 객체는 담은 값을 바꿀 수 없으므로 한 객체를 여러 곳에서 같이 써도 된다. 내용이 같은 문자열 리터럴이 한 객체인 것과 같은 까닭이고, 둘째 원리다. 여기에서도 같이 써도 된다는 것이 같이 쓴다는 약속은 아니므로, 래퍼 객체에 담은 값은 `equals`로 견주거나 기본형으로 꺼내서 견준다.

`equals`는 타입도 본다.

```java
Integer one = 1;
boolean mixed = one.equals(1L);
// mixed는 false
```

`1L`은 `Long` 객체로 박싱된다. `Integer`의 `equals`는 인자가 `Integer`가 아니면 거짓을 돌려주므로, 담은 값이 같은 1이어도 거짓이다. `Integer` 변수와 `Long` 변수를 `==`로 견주는 식은 컴파일되지 않는다. 두 클래스는 상속으로 이어져 있지 않다.

### 보이지 않는 변환

소스에 메서드를 부르는 식이 없어도 언박싱은 객체에서 값을 꺼내는 일이다.

```java
Integer count = null;
int n = count;
// 실행하면 NullPointerException이 난다
```

`int n = count;`에는 점이 없지만, 언박싱은 `count.intValue()`를 부르는 것과 같다. `null`인 참조로 인스턴스 메서드를 부르므로 `NullPointerException`이 난다. `count + 1`이나 `count == 0`처럼 언박싱이 들어가는 식도 같다.

```java
Integer a = 127;
Integer b = a;
a++;
// a는 128
// b는 127
```

`a++`는 `a`가 가리키는 객체의 값을 바꾸는 것처럼 보이지만 그렇지 않다. `a`를 언박싱해서 127을 꺼내고, 1을 더하고, 128을 박싱한 참조를 변수 `a`에 넣는다. 127을 담은 객체는 그대로이므로 `b`는 127이다. 6절의 `a = a + "c";`와 같은 모양이다. `a += 1;`이라고 적어도 언박싱해서 더하고, 그 결과를 박싱한 참조를 다시 `a`에 넣는다. 반복문에서 래퍼 타입의 변수에 값을 더해 가면 반복할 때마다 언박싱과 박싱을 거친다. `int` 변수에 1을 더할 때에는 박싱과 언박싱이 없다.

### 문자열과 수 사이

```java
int n = Integer.parseInt("100");
// n은 100
double d = Double.parseDouble("3.5");
// d는 3.5
String s = String.valueOf(100);
// s는 "100"
String t = Integer.toString(100);
// t는 "100"
boolean digit = Character.isDigit('7');
// digit은 true
```

| 메서드 | 받는 것 | 돌려주는 것 | 왜 |
|:----|:----|:----|:---|
| `Integer.parseInt(s)` | 문자열 | `int` | 문자열을 십진 정수로 읽어 계산에 쓸 값으로 바꾼다. 정수로 읽을 수 없거나 `int`의 범위를 벗어나면 `NumberFormatException`을 던진다 |
| `Integer.valueOf(s)` | 문자열 | `Integer` | 같은 일을 하고 결과를 래퍼 객체로 돌려준다 |
| `String.valueOf(n)`, `Integer.toString(n)` | `int` | 문자열 | 값을 적은 문자열을 만든다. `"" + n`이 만드는 문자열과 같다 |
| `Character.isDigit(c)` | `char` | `boolean` | 글자의 종류를 묻는 메서드를 `char`의 래퍼 클래스에 모아 두었다 |

문자열 `"100"`과 수 100은 다른 타입의 값이고, 형변환으로는 서로 바꿀 수 없다. `(int) "100"`은 컴파일되지 않는다. 문자열을 수로 바꾸는 메서드는 그 수의 래퍼 클래스에 있다.

---

## 10. 실행을 따라가기

5절의 `Book`과 `Shelf`를 그대로 쓰는 프로그램이다. 세 원리가 한 프로그램에서 어떻게 맞물리는지 따라간다.

```java
// Library.java
class Book {
  final int number;
  final int copy;

  Book(int number, int copy) {
    this.number = number;
    this.copy = copy;
  }

  @Override
  public boolean equals(Object other) {
    if (other instanceof Book b) {
      return number == b.number;
    }
    return false;
  }

  @Override
  public int hashCode() {
    return number;
  }

  @Override
  public String toString() {
    return number + "번 책 "
        + copy + "권";
  }
}

class Shelf {
  private final Object[] slots =
      new Object[8];

  void put(Object item) {
    slots[slot(item)] = item;
  }

  boolean has(Object item) {
    Object found = slots[slot(item)];
    return item.equals(found);
  }

  private int slot(Object item) {
    return Math.floorMod(
        item.hashCode(), 8);
  }
}

public class Library {
  public static void main(
      String[] args) {
    Shelf shelf = new Shelf();
    Book first = new Book(17, 1);
    shelf.put(first);
    shelf.put(3);

    Book second = new Book(17, 2);
    boolean hasBook = shelf.has(second);
    boolean hasThree = shelf.has(3);

    StringBuilder sb =
        new StringBuilder();
    sb.append(hasBook).append(' ');
    sb.append(hasThree).append(' ');
    sb.append(first);
    String report = sb.toString();
    System.out.println(report);
  }
}
```

`first`가 가리키는 객체를 가, `second`가 가리키는 객체를 나라고 부르며 따라간다.

| 차례 | 줄 | 하는 일 | 그 뒤의 모습 | 왜 |
|:----|:----|:----|:----|:---|
| 1 | `shelf.put(first);` | 가의 `hashCode()`가 17을 돌려주고, 17을 8로 나눈 나머지는 1이다 | 1번 칸이 가를 가리킨다 | `Book`이 책 번호에서 해시코드를 만든다 |
| 2 | `shelf.put(3);` | 3을 `Integer` 객체로 박싱해서 넘긴다. 그 객체의 `hashCode()`가 3을 돌려준다 | 3번 칸이 3을 담은 `Integer` 객체를 가리킨다 | 매개변수의 타입이 `Object`라서 컴파일러가 박싱을 넣는다 |
| 3 | `new Book(17, 2)` | 책 번호가 같고 권 번호가 다른 객체 나를 만든다 | 가와 나는 따로 있는 두 객체다 | `new`는 객체를 새로 만든다 |
| 4 | `shelf.has(second)` | 나의 해시코드 17로 1번 칸을 고르고, 나의 `equals`에 1번 칸의 가를 넘긴다 | 책 번호가 같아서 참이다. `hasBook`은 `true`다 | `equals`로 같은 가와 나에서 같은 해시코드가 나온다 |
| 5 | `shelf.has(3)` | 3을 박싱해서 넘긴다. 해시코드 3으로 3번 칸을 고르고, `Integer`의 `equals`로 견준다 | 담은 값이 같아서 참이다. `hasThree`는 `true`다 | `Integer`가 담은 값으로 `hashCode`와 `equals`를 오버라이딩했다 |
| 6 | `sb.append(hasBook).append(' ');` | `true`를 문자열로 바꾸어 붙이고, 돌려받은 참조로 빈칸을 붙인다 | `sb`의 내용은 `"true "`다 | `append`는 제 참조를 돌려준다 |
| 7 | `sb.append(hasThree).append(' ');` | 같은 방법으로 붙인다 | `sb`의 내용은 `"true true "`다 | `StringBuilder` 객체는 하나이고 그 내용이 바뀐다 |
| 8 | `sb.append(first);` | 가를 문자열로 바꾸어 붙인다. 가의 `toString()`이 실행된다 | `sb`의 내용은 `"true true 17번 책 1권"`이다 | 객체를 문자열로 바꾸는 자리에서 `toString()`이 불린다 |
| 9 | `sb.toString()` | 그때의 내용으로 `String` 객체를 만든다 | `report`가 그 문자열을 가리킨다 | 다 만든 문자열은 바꿀 수 없는 값으로 내놓는다 |

2번과 5번에서 3은 저마다 박싱된다. 3은 -128부터 127까지에 드는 정수 리터럴이므로 두 번의 박싱은 같은 `Integer` 객체의 참조를 낸다. 넣은 값이 1000이었다면 두 참조가 같은 객체를 가리키는지는 정해져 있지 않다. 어느 쪽이든 5번의 답은 참이다. `Shelf`가 `==`가 아니라 `equals`로 견주기 때문이다.

`Book`의 `hashCode`, `equals`, `toString`을 부르는 식도, 3을 `Integer` 객체로 바꾸는 식도 `main`에는 적혀 있지 않다. `hashCode`와 `equals`를 부르는 식은 `Shelf` 안에 있다. `sb.append(first)`에서는 객체를 받는 `append`가 가의 `toString()`을 불러 문자열을 얻는다. `shelf.put(3)`과 `shelf.has(3)`에서는 `Object` 타입의 매개변수에 넘기려고 3이 박싱된다. 세 자리 모두 `main`에 적힌 식만 보아서는 드러나지 않는 일이 있다. 무엇이 같은지와 어떻게 적는지는 `Book`과 `Integer`가 정했다.

---

## 핵심 정리

| 항목 | 핵심 | 왜 |
|:----|:----|:---|
| `java.lang` | 이 패키지의 `public` 클래스와 인터페이스는 `import` 없이 이름만 적는다 | 컴파일러가 모든 소스 파일에 `import java.lang.*;`가 적힌 것처럼 이름을 찾는다 |
| `Object`의 메서드 | `toString`, `equals`, `hashCode`는 어느 객체를 두고도 부를 수 있다 | `Object`는 모든 클래스의 조상이다 |
| `toString` | 객체를 나타내는 문자열을 돌려준다. `Object`의 본문은 클래스 이름, `@`, 해시코드를 16진수로 적은 것을 잇는다 | `Object`는 자손 클래스의 필드를 모른다. 필드의 값을 적으려면 클래스가 오버라이딩한다 |
| 문자열로 바꾸기 | `"글" + x`의 `x`가 객체의 참조이면 `toString()`이 돌려준 문자열을, `null`이면 `"null"`을 쓴다 | `+`의 한쪽이 문자열이면 다른 쪽을 문자열로 바꾸는 변환이 들어간다 |
| `==`와 `equals` | 두 참조의 `==`는 같은 객체인지를, `equals`는 클래스가 정한 기준으로 같은지를 묻는다 | `equals`는 클래스가 오버라이딩하는 메서드다. `Object`의 본문은 `==`와 같은 답을 낸다 |
| `equals`의 매개변수 | 타입을 `Object`로 적는다 | 다른 타입으로 적으면 오버라이딩이 아니라 오버로딩이 된다 |
| `equals`의 약속 | 자기와 같고, 방향을 바꾸어도 답이 같다. 둘이 저마다 같은 대상과 같으면 서로 같다. 견주는 값이 그대로이면 답도 그대로이고, `null`과는 같지 않다 | `equals`를 부르는 코드가 이 약속을 믿고 적혀 있다 |
| `hashCode` | `equals`가 참인 두 객체는 해시코드가 같아야 한다. 해시코드가 같다고 `equals`가 참인 것은 아니다 | 해시코드로 칸을 고른 다음에 `equals`로 견준다 |
| `getClass` | 객체를 만든 클래스를 나타내는 `Class` 객체를 돌려준다 | 변수의 타입이 아니라 객체의 클래스를 알려 준다 |
| `String` | 만든 뒤에 내용을 바꿀 수 없다. 고치는 메서드는 결과를 내용으로 하는 문자열을 돌려준다 | 여러 곳에서 같이 가리켜도 한쪽에서 한 일이 다른 쪽에 보이지 않는다 |
| 문자열 리터럴 | 내용이 같은 리터럴은 한 객체다. `new String`과 실행할 때 이은 문자열은 새 객체다 | 같은 객체인지는 문자열을 얻은 방법에 달려 있으므로 내용은 `equals`로 견준다 |
| `StringBuilder` | 내용을 바꿀 수 있는 문자열이다. `append`처럼 제 내용을 고치고 제 참조를 돌려주는 메서드는 호출을 이어 적을 수 있다 | `String`은 내용을 바꿀 수 없어서, 실행할 때 이으면 이은 결과를 담은 새 객체가 생긴다 |
| 같이 가리킨 객체 | 바꿀 수 있는 객체를 두 변수가 가리키면 한쪽에서 바꾼 것이 다른 쪽에 보인다 | 메서드가 바꾸는 것은 변수가 아니라 객체다 |
| `clone` | `Object`의 `clone()`은 필드에 든 값만 옮기는 얕은 복사를 한다 | 원본과 복사본에서 따로 고칠 내용을 담은 객체는 따로 만들어야 하고, 무엇이 그런지는 클래스가 안다 |
| `Math` | 수를 계산하는 클래스 메서드를 모아 둔 클래스다. 객체를 만들지 않고 클래스 이름으로 부른다 | 생성자가 `private`이라 다른 클래스에서 객체를 만들 수 없다 |
| 정수로 맞추기 | `floor`, `ceil`, `round`, `rint`, `(int)` 형변환은 음수와 한가운데의 수에서 답이 갈린다 | 어느 쪽 정수를 고르는지가 방법마다 다르다 |
| 래퍼 클래스 | 기본형 값 하나를 담는 객체의 클래스다. 담은 값을 바꿀 수 없다 | 참조만 들어가는 자리에는 기본형 값을 둘 수 없다 |
| 박싱과 언박싱 | 기본형 값을 래퍼 객체의 참조로, 래퍼 객체의 참조를 기본형 값으로 바꾸는 변환이 소스에 적지 않아도 들어간다 | 소스에 적지 않아도 실행할 때 일어나는 일이다. `null`인 참조에서는 꺼낼 값이 없으므로 언박싱하면 `NullPointerException`이 난다 |
| 래퍼 객체의 비교 | 두 `Integer` 변수의 `==`는 같은 객체인지를 본다. 담은 값은 `equals`로 견준다 | -128부터 127까지의 정수 상수식을 박싱하면 같은 객체이지만 그 밖의 값은 정해져 있지 않다 |

{{< callout type="info" >}}
**용어 정리**
- **`java.lang`**: 언어가 기대는 클래스를 모아 둔 패키지. 이 패키지의 `public` 클래스와 인터페이스는 `import` 없이 이름만 적어 쓴다
- **`Object`**: 모든 클래스의 조상인 클래스. 모든 객체가 가지는 메서드를 선언한다
- **`toString`**: 객체를 나타내는 문자열을 돌려주는 메서드
- **`equals`**: 인자로 받은 객체와 같은지를 클래스가 정한 기준으로 답하는 메서드
- **해시코드**: `hashCode()`가 돌려주는 `int` 값. 같은 객체를 찾을 때 견줄 대상을 줄이는 데 쓴다
- **`Class` 객체**: 클래스를 나타내는 객체. `getClass()`나 `Book.class`로 얻는다
- **바꿀 수 없는 객체**: 만든 뒤에 내용이 바뀌지 않는 객체. `String`과 래퍼 클래스의 객체가 그렇다
- **`final` 클래스**: 상속할 수 없는 클래스
- **상수식**: 컴파일할 때 값이 정해진다고 자바가 정한 식. 정수 리터럴, 문자열 리터럴, 문자열 리터럴끼리 이은 식이 여기에 든다
- **문자열 풀**: 같은 내용에 대해 문자열 객체를 하나만 두는 곳. 내용이 같은 리터럴은 풀의 한 객체를 가리킨다
- **`intern`**: 풀에 내용이 같은 문자열 객체가 있으면 그 객체를, 없으면 제 객체를 풀에 넣고 돌려주는 `String`의 메서드
- **`StringBuilder`**: 내용을 바꿀 수 있는 문자열을 나타내는 클래스. `toString()`으로 `String`을 만든다
- **얕은 복사**: 필드에 든 값만 옮기는 복사. 값이 참조이면 참조가 옮겨지고 그 참조가 가리키는 객체는 복사되지 않는다
- **`Cloneable`**: 객체를 `Object`의 `clone()`으로 복사해도 된다고 표시하는 인터페이스
- **`Math`**: 수를 계산하는 클래스 메서드를 모아 둔 클래스
- **래퍼 클래스**: 기본형 값 하나를 담는 객체의 클래스. `Integer`, `Double`, `Character`, `Boolean` 등 여덟이다
- **`Number`**: 수를 담는 여섯 래퍼 클래스의 부모인 추상 클래스
- **박싱**: 기본형 값을 그 값을 담은 래퍼 객체의 참조로 바꾸는 것
- **언박싱**: 래퍼 객체에서 담긴 기본형 값을 꺼내는 것
{{< /callout >}}
