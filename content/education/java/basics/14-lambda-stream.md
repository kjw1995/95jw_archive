---
title: "Chapter 14. 람다와 스트림"
description: "람다식은 구현해야 할 추상 메서드가 하나인 인터페이스의 객체를 값으로 내는 식이고 어느 인터페이스인지는 식이 놓인 자리가 정한다는 것, 넘긴 동작을 언제 몇 번 어떤 차례로 부를지는 받은 쪽이 정한다는 것, 스트림은 요소를 담아 두지 않고 결과를 내는 데 필요한 일을 최종 연산이 실행될 때 한다는 것을 바탕으로 함수형 인터페이스, 목표 타입, 지역 변수의 캡처, 표준 함수형 인터페이스, 메서드 참조, 스트림의 지연과 쇼트서킷, 중간 연산과 최종 연산, reduce, Optional, Collector, 병렬 스트림을 정리한다"
summary: "조교에게 넘기는 쪽지, 람다식과 함수형 인터페이스, 목표 타입, 본문 안의 this와 지역 변수, 표준 함수형 인터페이스, 메서드 참조, 스트림의 지연, 중간 연산과 최종 연산, reduce, Optional, Collector, 병렬 스트림"
date: 2026-01-20
weight: 14
---

람다와 스트림을 쓰는 코드에서는 이상해 보이는 일을 몇 가지 만난다. `Runnable r = () -> {};`는 컴파일되는데, 같은 식을 `Object` 타입의 변수에 넣으면 컴파일되지 않는다. 람다식의 본문에서 바깥의 지역 변수에 값을 더하면 컴파일되지 않는다. `filter`와 `map`에 동작을 넘겼는데 그 동작이 한 번도 실행되지 않는다. 끝이 없는 스트림에서 요소 다섯 개를 얻는 코드가 끝난다. 한 번 쓴 스트림을 다시 쓰려다 예외를 만난다. 값이 든 `Optional`에 `orElse(make())`를 불렀는데 `make()`가 실행된다. 이 일들은 세 가지 원리에서 나온다.

첫째, **람다식은 구현해야 할 추상 메서드가 하나인 인터페이스의 객체를 값으로 내는 식이고, 어느 인터페이스인지는 그 식이 놓인 자리가 정한다.** 람다식에는 매개변수와 본문만 있고, 인터페이스의 이름도 메서드의 이름도 없다. 컴파일러는 식이 놓인 자리가 요구하는 타입에서 인터페이스를 알아내고, 그 인터페이스에서 구현해야 할 하나뿐인 추상 메서드의 본문으로 람다식의 본문을 쓴다. 그래서 글자가 같은 람다식이 자리에 따라 다른 인터페이스의 객체가 되고, 인터페이스를 알려 주지 않는 자리에서는 컴파일되지 않는다. 람다식의 값은 객체의 참조이므로 변수에 넣고, 인자로 넘기고, 메서드에서 돌려줄 수 있다.

둘째, **넘긴 동작을 언제, 몇 번, 어떤 차례로 부를지는 받은 쪽이 정한다.** 람다식을 계산하면 객체가 나올 뿐이고 본문은 실행되지 않는다. 본문은 그 객체를 받은 쪽이 인터페이스의 메서드를 부를 때 실행된다. 받은 쪽은 한 번도 부르지 않을 수도 있고, 요소마다 부를 수도 있고, 람다식을 적은 메서드가 끝난 뒤에 부를 수도 있고, 다른 스레드에서 부를 수도 있다. 그래서 본문이 쓰는 바깥의 지역 변수는 값이 바뀌지 않는 것이어야 하고, 값이 없을 때에만 할 일은 값이 아니라 동작으로 넘기며, 스트림에서 요소를 고르거나 바꾸는 동작은 앞서 어느 요소를 처리했느냐에 따라 답이 달라지지 않게 적는다.

셋째, **스트림은 요소를 담아 두지 않는다. 결과를 내는 데 필요한 일은 최종 연산이 실행될 때 한다.** 스트림은 요소가 있는 원본과, 그 요소에 할 연산들을 이어 놓은 것이다. `filter`나 `map`을 부르면 연산이 하나 더 이어질 뿐이고 원본의 요소는 읽히지 않는다. 결과를 내는 최종 연산이 실행될 때 스트림은 결과를 내는 데 필요한 요소를 원본에서 꺼내 연산들을 거치게 한다. 그래서 최종 연산이 없으면 넘긴 동작은 실행되지 않고, 결과가 정해지면 남은 요소를 다 읽지 않고 끝낼 수 있으므로 끝이 없는 원본에서도 다섯 개를 얻고 끝나며, 원본은 그대로 남는다. 스트림은 요소를 담아 두고 여러 번 꺼내 쓰는 그릇이 아니라 한 번의 처리 과정이어서, 스트림 하나에는 연산을 한 번만 붙인다.

---

## 1. 조교에게 넘기는 쪽지

교사에게 학생 명부가 있다. 명부의 한 줄에는 학생 한 명의 이름과 점수가 적혀 있다. 교사는 80점 이상인 학생의 이름을 알고 싶다.

교사가 직접 한다면 명부를 첫 줄부터 넘기면서 점수를 보고, 80 이상이면 이름을 빈 종이에 옮겨 적는다. 줄을 넘기는 일, 고르는 기준, 옮겨 적을 것이 한 손에 섞여 있다.

교사는 이 일을 조교에게 맡긴다. 조교는 명부의 줄을 차례로 넘기는 일을 할 줄 안다. 조교가 모르는 것은 어떤 줄을 고르고 그 줄에서 무엇을 적느냐다. 교사는 그것을 쪽지에 적어 조교의 작업대에 꽂는다.

```text
┌───────── 조교의 작업대 ──────────┐
│ 명부    학생 다섯 명             │
│ 고르기  [점수가 80 이상인가]     │
│ 바꾸기  [이름을 적는다]          │
│ 결과    목록으로 달라            │
└──────────────────────────────────┘
```

작업대에는 칸이 있고, 칸마다 꽂을 수 있는 쪽지의 모양이 정해져 있다. 고르기 칸에는 줄 하나를 보고 예나 아니오로 답하는 쪽지를 꽂고, 바꾸기 칸에는 줄 하나를 받아 다른 것 하나를 내주는 쪽지를 꽂는다. 쪽지에는 "점수가 80 이상인가"라는 물음만 적혀 있다. 그 쪽지가 줄을 고르는 데 쓰인다는 것은 쪽지가 꽂힌 칸이 정한다. 예나 아니오로 답하지 않는 쪽지는 고르기 칸에 꽂지 못한다.

쪽지를 적어 꽂았다고 일이 된 것은 아니다. 교사가 쪽지를 꽂는 동안 조교는 명부를 펴지 않는다. 쪽지를 언제 읽을지, 몇 번 읽을지, 어느 줄을 두고 읽을지는 조교가 정한다. 조교는 교사가 "결과를 목록으로 달라"고 할 때 명부를 편다.

교사가 쪽지에 "기준 점수 이상인가"라고 적고, 기준 점수 80은 교탁의 메모지에 적어 두었다고 하자. 조교가 쪽지를 읽는 것은 나중이고, 그때 교탁의 메모지는 치워졌을 수 있다. 그래서 쪽지를 넘길 때 메모지의 수를 쪽지에 옮겨 적는다. 옮겨 적은 뒤에 메모지의 수를 고치면 쪽지와 메모지가 서로 달라진다. 그래서 쪽지에 옮겨 적는 수는 고치지 않는 수로 정해 둔다.

조교 한 명이 명부를 맡아 다음과 같이 일한다고 하자. 이 조교는 고르기 쪽지로 명부 전체를 훑어 고른 줄을 따로 적어 둔 다음 그 줄들을 바꾸기 쪽지로 다시 훑는 식으로 일하지 않는다. 줄 하나를 읽으면 그 줄을 고르기 쪽지에 견주고, 통과하면 곧바로 바꾸기 쪽지대로 이름을 적는다. 그다음에 다음 줄을 읽는다.

```text
┌────── 한 줄씩 끝까지 보낸다 ───────┐
│ 줄        고르기    바꾸기    결과 │
│ kim  85   통과   ▶  kim    ▶  kim  │
│ lee  92   통과   ▶  lee    ▶  lee  │
│ park 78   버림                     │
│ choi 60   버림                     │
│ jung 55   버림                     │
└────────────────────────────────────┘
```

교사가 "두 명을 찾으면 된다"고 했다면 조교는 두 명째를 적은 줄에서 명부를 덮는다. 그 뒤의 줄은 읽지 않는다. 명부가 끝없이 이어지더라도, 통과하는 줄이 두 개 나오면 일은 끝난다. "점수가 높은 차례로 적어 달라"는 쪽지가 꽂혀 있으면 사정이 다르다. 마지막 줄의 학생이 맨 앞에 와야 할 수도 있으므로, 조교는 명부를 끝까지 읽은 뒤에야 첫 이름을 적을 수 있다.

조교는 명부에 아무것도 적지 않는다. 결과는 새 종이에 적어 교사에게 준다. 교사가 다른 것을 알고 싶으면 같은 명부로 작업대를 새로 차린다. 일을 마친 작업대는 다시 쓰지 않는다.

명부가 길면 조교 여럿이 명부를 나누어 맡고, 저마다 적은 종이를 나중에 합친다. 쪽지가 줄 하나만 보고 답하는 것이고 저마다 적은 종이를 명부에 놓인 차례대로 합치면, 어느 조교가 어느 줄을 먼저 보든 같은 목록이 나온다. 쪽지에 "교실 칠판의 합계에 이 점수를 더한다"라고 적혀 있으면 조교들이 칠판 하나를 함께 고치게 되고, 두 조교가 같은 수를 읽고 저마다 더해 적으면 한 조교가 더한 것이 사라진다. 조교가 일을 어떻게 나눌지는 쪽지를 적는 쪽이 정하지 못한다. 그래서 쪽지는 어떻게 나누어도 같은 결과가 나오게 적는다.

이 장에서 다루는 것은 이 교실에 있는 것들이다.

| 교실 | 자바 | 왜 |
|:----|:----|:---|
| 쪽지 | 람다식이 값으로 내는 객체 | 할 일을 적어서 남에게 넘길 수 있다 |
| 작업대의 칸 | 함수형 인터페이스 타입의 매개변수 | 쪽지가 무엇에 쓰이는지는 꽂힌 칸이 정한다 |
| 메모지의 수를 옮겨 적기 | 본문이 쓰는 지역 변수의 값을 가져가기 | 쪽지는 나중에 읽히고, 그때 메모지는 없을 수 있다 |
| 조교 | 동작을 받은 메서드 | 쪽지를 언제 몇 번 읽을지를 정한다 |
| 명부 | 스트림의 원본 | 줄이 실제로 적혀 있는 곳이다 |
| 작업대 | 스트림 | 명부와 쪽지들을 이어 놓은 것이고, 줄을 쌓아 두지 않는다 |
| 고르기 칸, 바꾸기 칸 | 중간 연산 | 줄에 할 일을 정해 둘 뿐이다 |
| "결과를 달라" | 최종 연산 | 이 말이 있어야 조교가 명부를 편다 |
| 두 명에서 명부를 덮기 | 쇼트서킷 | 결과가 정해지면 남은 줄은 필요하지 않다 |
| 명부를 나누어 맡은 조교들 | 병렬 스트림 | 줄을 나누어 처리하고 결과를 합친다 |

쪽지의 쓰임을 꽂힌 칸이 정한다는 것이 첫째 원리다. 쪽지를 언제 몇 번 읽을지를 조교가 정한다는 것이 둘째 원리다. 작업대에는 줄이 쌓이지 않고, 조교는 "결과를 달라"는 말을 들은 뒤에야 결과를 내는 데 필요한 일을 한다는 것이 셋째 원리다.

---

## 2. 람다식: 동작을 담은 객체

### 이 장의 코드가 쓰는 패키지

이 장의 코드는 맨 위에 다음 네 줄을 적었다고 보고 읽는다. 컬렉션과 `Comparator`는 `java.util`에, `Callable`은 `java.util.concurrent`에, 5절의 표준 함수형 인터페이스는 `java.util.function`에, 8절부터 다루는 스트림은 `java.util.stream`에 있다.

```java
import java.util.*;
import java.util.concurrent.*;
import java.util.function.*;
import java.util.stream.*;
```

### 동작을 넘기려면 객체가 필요하다

리스트의 문자열을 길이가 짧은 것부터 놓으려 한다. `List`의 `sort`는 요소를 견주어 다시 놓는 일을 할 줄 안다. `sort`가 모르는 것은 두 문자열 가운데 어느 것이 앞서느냐 하나다. 이 물음에 답하는 동작을 `sort`에 넘겨야 한다. 메서드에 넘길 수 있는 것은 값이고, 동작은 메서드의 본문에 적으며, 메서드는 클래스나 인터페이스에 선언한다. 그래서 동작을 넘기려면 그 동작을 메서드로 가진 객체를 만들어 그 참조를 넘긴다.

```java
class ByLength
    implements Comparator<String> {
  @Override
  public int compare(String a,
      String b) {
    return a.length() - b.length();
  }
}
```

```java
List<String> words = new ArrayList<>();
words.add("banana");
words.add("fig");
words.add("kiwi");
words.sort(new ByLength());
// words는 [fig, kiwi, banana]
```

넘기려는 동작은 `a.length() - b.length()`라는 식 하나다. 그것을 넘기려고 클래스의 이름을 짓고, 구현할 인터페이스를 적고, 메서드의 머리를 적었다. 익명 클래스를 쓰면 클래스의 이름은 짓지 않아도 된다.

```java
List<String> words = new ArrayList<>();
words.add("banana");
words.add("fig");
words.add("kiwi");
words.sort(new Comparator<String>() {
  @Override
  public int compare(String a,
      String b) {
    return a.length() - b.length();
  }
});
// words는 [fig, kiwi, banana]
```

`Comparator<String>`이라는 이름과 `compare`의 머리는 그대로 남아 있다. 이것들은 적지 않아도 알 수 있다. `words`가 `List<String>`이므로 `sort`가 받는 것은 문자열을 견주는 `Comparator`이고, `Comparator`에서 본문을 적어야 하는 메서드는 `compare` 하나다. 알 수 있는 것을 모두 덜어 내면 매개변수와 본문이 남는다.

```java
List<String> words = new ArrayList<>();
words.add("banana");
words.add("fig");
words.add("kiwi");
words.sort(
    (a, b) -> a.length() - b.length());
// words는 [fig, kiwi, banana]
```

`(a, b) -> a.length() - b.length()`가 람다식이다. 화살표 `->`의 왼쪽은 매개변수이고 오른쪽은 본문이다. 이 식의 값은 `Comparator<String>`을 구현한 객체의 참조다. 그 객체의 `compare(a, b)`를 부르면 본문이 실행되어 `a.length() - b.length()`의 값이 돌아온다. 첫째 원리다.

람다식을 계산하는 것과 본문을 실행하는 것은 다른 일이다. `sort`의 괄호 안에서 람다식이 계산될 때에는 객체의 참조가 나올 뿐이고 문자열의 길이는 계산되지 않는다. 본문은 `sort`가 정렬하는 동안 그 객체의 `compare`를 부를 때마다 실행된다. `compare`가 몇 번, 어떤 두 요소로 불리는지는 `sort`가 정하고, 람다식을 적은 쪽은 정하지 않는다. 둘째 원리다.

### 함수형 인터페이스

람다식에는 메서드의 이름이 없다. 본문이 어느 메서드의 것인지를 적지 않아도 되려면, 본문을 적어야 하는 메서드가 인터페이스에 하나뿐이어야 한다. 구현해야 할 추상 메서드가 하나인 인터페이스를 함수형 인터페이스라 한다. 람다식의 값은 함수형 인터페이스를 구현한 객체이고, 다른 타입의 객체는 람다식으로 얻지 못한다. 추상 메서드가 하나인 추상 클래스도 인터페이스가 아니므로 람다식으로 구현하지 못한다.

구현해야 할 추상 메서드를 셀 때 `default` 메서드는 세지 않는다. 본문이 있기 때문이다. `Object`의 `public` 메서드와 머리가 같은 추상 메서드도 세지 않는다. 인터페이스를 구현하는 클래스는 그 메서드를 `Object`에서 물려받아 쓸 수 있으므로, 그 인터페이스 때문에 새로 구현해야 하는 메서드가 아니다. `Comparator`에는 `compare`와 함께 `equals(Object)`가 추상 메서드로 적혀 있지만 세는 것은 `compare` 하나이고, 그래서 `Comparator`는 함수형 인터페이스다. 여러 인터페이스에서 물려받은 추상 메서드들이 메서드 하나로 모두 구현되는 것이면 그것들도 하나로 센다.

```java
@FunctionalInterface
interface Rule {
  boolean test(int score);

  default boolean fails(int score) {
    return !test(score);
  }
}
```

```java
Rule pass = score -> score >= 60;
boolean a = pass.test(75);
// a는 true
boolean b = pass.fails(75);
// b는 false
```

`Rule`의 추상 메서드는 `test` 하나다. `score -> score >= 60`의 값은 `Rule`을 구현한 객체이고, 람다식의 본문이 그 객체의 `test`의 본문이 된다. 이 객체에도 `Rule`의 `default` 메서드가 있어서 `pass.fails(75)`를 부를 수 있다. `fails`의 본문이 부르는 `test`가 람다식의 본문이다.

`@FunctionalInterface`는 이 인터페이스를 함수형 인터페이스로 쓰겠다는 뜻을 적는 애너테이션이다. 이것이 붙은 인터페이스가 함수형 인터페이스의 조건에 맞지 않으면 컴파일러가 오류로 알린다. 붙이지 않아도 조건에 맞는 인터페이스는 함수형 인터페이스다. 붙여 두면 구현해야 할 추상 메서드를 하나 더 넣은 사람이 그 인터페이스에서 오류를 만난다.

표준 라이브러리에도 함수형 인터페이스가 있다.

| 인터페이스 | 추상 메서드 | 왜 |
|:----|:----|:---|
| `Runnable` | `void run()` | 받는 것도 돌려주는 것도 없는 일 하나를 나타낸다 |
| `Callable<V>` | `V call() throws Exception` | 결과를 돌려주고 체크 예외를 던질 수 있는 일 하나를 나타낸다 |
| `Comparator<T>` | `int compare(T a, T b)` | 두 객체 가운데 어느 것이 앞서는지 하나를 답한다 |

```java
Runnable job = () -> {};
Thread t = new Thread(job);
```

`() -> {}`는 매개변수가 없고 본문이 빈 람다식이다. `Runnable` 타입의 변수에 넣는 자리에 있으므로 `Runnable`을 구현한 객체가 되고, 그 객체의 `run()`은 아무 일도 하지 않고 돌아온다.

---

## 3. 람다식을 적는 법과 목표 타입

### 매개변수와 본문

```java
interface Calc {
  int apply(int a, int b);
}
```

```java
Calc add = (a, b) -> a + b;
Calc typed = (int a, int b) -> a * b;
Calc max = (a, b) -> {
  if (a > b) {
    return a;
  }
  return b;
};
int x = add.apply(3, 4);
// x는 7
int y = typed.apply(3, 4);
// y는 12
int z = max.apply(3, 4);
// z는 4
```

| 적는 자리 | 적는 법 | 예 | 왜 |
|:----|:----|:----|:---|
| 매개변수의 타입 | 모두 적거나 모두 생략한다. 적을 때에는 추상 메서드의 매개변수 타입과 같게 적는다 | `(a, b) -> a + b` | 생략하면 컴파일러가 추상 메서드의 매개변수 타입을 가져온다 |
| 매개변수가 하나일 때 | 타입을 생략했으면 괄호도 생략할 수 있다 | `score -> score >= 60` | 괄호가 없어도 어디까지가 매개변수인지 알 수 있다 |
| 매개변수가 없을 때 | 빈 괄호를 적는다 | `() -> {}` | 빈 괄호가 매개변수를 적는 자리를 채운다 |
| 본문이 식 하나일 때 | 식만 적는다 | `(a, b) -> a + b` | 식의 값이 돌려주는 값이다. `return`도 세미콜론도 적지 않는다 |
| 본문이 블록일 때 | 중괄호 안에 문장을 적는다 | `(a, b) -> { return a + b; }` | 문장을 여럿 적을 수 있다. 값은 `return`으로 돌려준다 |

```java
Calc left = (int a, b) -> a + b;
// 오류: 타입을 한쪽에만 적었다
Calc right = (a, b) -> return a + b;
// 오류: return은 블록 안에 적는다
```

추상 메서드가 값을 돌려주지 않으면 본문도 값을 돌려주지 않는다. 그런 람다식의 본문을 식 하나로 적을 때에는 메서드 호출이나 대입처럼 문장으로도 쓸 수 있는 식을 적는다. 그 식에 값이 있어도 값은 버려진다.

### 목표 타입

람다식만 보아서는 그것이 어느 인터페이스의 객체가 되는지 알 수 없다.

```java
interface Joiner {
  String join(String a, String b);
}
```

```java
Calc add = (a, b) -> a + b;
Joiner cat = (a, b) -> a + b;
int n = add.apply(1, 2);
// n은 3
String s = cat.join("1", "2");
// s는 "12"
```

두 람다식은 글자가 같다. 앞의 것은 `Calc` 타입의 변수에 넣는 자리에 있으므로 `Calc`를 구현한 객체가 되고, `a`와 `b`는 `int`다. 뒤의 것은 `Joiner`를 구현한 객체가 되고, `a`와 `b`는 `String`이다. `+`가 수를 더하는지 문자열을 잇는지도 그에 따라 정해진다. 람다식이 놓인 자리가 요구하는 타입을 목표 타입이라 한다. 첫째 원리다.

| 람다식이 놓인 자리 | 목표 타입 | 왜 |
|:----|:----|:---|
| 변수에 넣는 자리 | 그 변수의 타입 | 변수에 넣는 값은 변수의 타입에 맞아야 한다 |
| 메서드 호출의 인자 | 그 자리의 매개변수 타입 | 인자는 매개변수에 넣는 값이다 |
| `return` 뒤 | 그 메서드의 반환 타입 | 돌려주는 값은 반환 타입에 맞아야 한다 |
| 캐스트의 괄호 뒤 | 괄호 안에 적은 타입 | 캐스트는 식의 타입을 직접 적는 자리다 |

목표 타입이 함수형 인터페이스가 아니거나 목표 타입을 알 수 없는 자리에는 람다식을 적지 못한다.

```java
Runnable r = () -> {};
Object o = () -> {};
// 오류: 함수형 인터페이스가 아니다
var f = () -> {};
// 오류: 목표 타입이 없다
Object ok = (Runnable) () -> {};
```

`Object` 타입의 변수에는 어떤 객체의 참조든 넣을 수 있지만, 그 자리는 람다식이 어느 인터페이스를 구현해야 하는지를 알려 주지 않는다. `var`는 넣는 식의 타입을 변수의 타입으로 삼는데, 람다식은 놓인 자리에서 타입을 받는다. 서로 상대에게서 타입을 받으려 하므로 정해지는 것이 없다. 마지막 줄처럼 캐스트로 목표 타입을 주면 람다식의 값은 `Runnable`을 구현한 객체가 되고, 그 참조는 `Object` 타입의 변수에 넣을 수 있다.

목표 타입이 함수형 인터페이스여도 람다식이 그 추상 메서드에 맞아야 한다. 매개변수의 수가 같아야 하고, 매개변수의 타입을 직접 적었다면 그 타입도 추상 메서드의 것과 같아야 한다. 본문이 돌려주는 값은 반환 타입에 맞아야 한다.

```java
Rule r = (a, b) -> a > b;
// 오류: test의 매개변수는 하나다
```

메서드가 람다식의 값을 돌려줄 수도 있다. `return` 뒤의 람다식은 반환 타입을 목표 타입으로 받는다.

```java
class Rules {
  static Rule atLeast(int base) {
    return score -> score >= base;
  }
}
```

```java
Rule pass = Rules.atLeast(60);
boolean a = pass.test(75);
// a는 true
Rule high = Rules.atLeast(90);
boolean b = high.test(75);
// b는 false
```

`atLeast`는 기준 점수를 받아서 그 기준으로 답하는 `Rule` 객체를 돌려준다. 동작을 인자로 받는 메서드가 있듯이 동작을 만들어 돌려주는 메서드도 있다.

---

## 4. 본문 안의 이름: this와 지역 변수

### 본문은 새 클래스의 본문이 아니다

익명 클래스의 중괄호 안은 새 클래스의 본문이다. 그 안의 `this`는 익명 클래스의 객체이고, 그 안에 선언한 필드는 바깥의 같은 이름을 가린다. 람다식의 본문은 클래스의 본문이 아니다. 본문 안의 이름은 람다식이 적힌 자리에서와 같은 것을 가리킨다. 람다식은 자기만의 `this`를 만들지 않으므로 본문의 `this`는 람다식이 적힌 자리의 `this`다. 클래스 메서드 안처럼 `this`를 쓰지 못하는 자리에 적은 람다식의 본문에서도 `this`를 쓰지 못한다.

```java
class Counter {
  int count = 0;

  Runnable byLambda() {
    return () -> this.count++;
  }

  Runnable byAnonymous() {
    return new Runnable() {
      int count = 100;

      @Override
      public void run() {
        this.count++;
      }
    };
  }
}
```

```java
Counter c = new Counter();
c.byLambda().run();
// c.count는 1
c.byAnonymous().run();
// c.count는 1
```

`byLambda`가 돌려준 객체의 `run()`은 `c`의 `count`를 1 늘린다. 본문의 `this`가 `byLambda`를 부른 `Counter` 객체이기 때문이다. `byAnonymous`가 돌려준 객체의 `run()`은 익명 클래스에 선언한 `count`를 101로 만들고, `c`의 `count`는 건드리지 않는다.

람다식의 매개변수와 본문 안에 선언한 지역 변수는 그 람다식 안에서만 쓰인다. 다만 람다식은 새 클래스의 본문을 만들지 않으므로, 바깥의 지역 변수나 매개변수가 보이는 자리에서 그 이름을 다시 선언하지 못한다. 블록 안에서 바깥 블록의 지역 변수와 같은 이름을 선언하지 못하는 것과 같다.

```java
int a = 1;
Calc add = (a, b) -> a + b;
// 오류: a라는 지역 변수가 있다
```

### 바깥의 지역 변수는 값을 가져간다

3절의 `Rules.atLeast(60)`이 돌아오면 매개변수 `base`는 사라진다. `pass.test(75)`는 그 뒤에 불리는데도 본문은 60과 견준다. 람다식이 계산될 때 본문이 쓰는 `base`의 값을 객체가 가져갔기 때문이다.

람다식의 본문에서는 바깥의 지역 변수와 매개변수를 쓸 수 있다. 다만 그 변수는 `final`이거나 사실상 `final`이어야 한다. `final`을 적지 않았어도 값을 한 번 넣고 다시 넣지 않는 변수가 사실상 `final`인 변수다. 받은 쪽은 람다식을 적은 메서드가 끝난 뒤에도 본문을 부를 수 있고, 그때 지역 변수는 남아 있지 않다. 둘째 원리다. 그래서 객체는 변수를 함께 쓰지 않고 변수의 값을 가져간다. 이것을 캡처라 한다. 값을 가져간 뒤에 변수가 바뀔 수 있으면 본문이 보는 값과 변수의 값이 어긋나므로, 값이 바뀌지 않는 변수만 쓰게 한다.

```java
int base = 60;
Rule pass = score -> score >= base;
// 오류: base가 사실상 final이 아니다
base = 70;
```

`base`에 값을 두 번 넣었으므로 `base`는 사실상 `final`이 아니고, 본문에서 `base`를 쓴 것이 컴파일되지 않는다. `base = 70;`을 람다식 앞에 적어도 그렇다. 본문 안에서 바깥의 지역 변수에 값을 넣는 것도 같은 이유로 막힌다.

```java
int sum = 0;
Runnable add = () -> sum += 5;
// 오류: 지역 변수에 값을 넣는다
```

필드와 배열의 요소는 지역 변수가 아니므로 이 제한을 받지 않는다.

```java
int[] box = {0};
Runnable add = () -> box[0] += 5;
add.run();
add.run();
// box[0]은 10
```

`box`에는 값을 한 번만 넣었다. 객체가 가져간 것은 `box`에 든 참조이고, 바뀐 것은 그 참조가 가리키는 배열의 요소다. 배열과 객체는 메서드가 끝나도 참조가 남아 있는 동안 남아 있으므로, 본문이 나중에 불려도 읽고 쓸 수 있다. 컴파일러가 막지 않는다는 것이 안전하다는 뜻은 아니다. 받은 쪽이 본문을 여러 스레드에서 부르면 그 배열은 여러 스레드가 함께 쓰는 것이 된다. 14절에서 다룬다.

### 본문에서 던지는 예외

람다식의 본문은 추상 메서드의 본문이 된다. 그래서 본문 밖으로 던질 수 있는 체크 예외는 추상 메서드의 `throws`에 적힌 예외와 그 하위 클래스의 예외뿐이다.

```java
Runnable r = () -> Thread.sleep(100);
// 오류: run()에 throws가 없다
```

```java
Callable<Integer> c = () -> {
  Thread.sleep(100);
  return 1;
};
Runnable r = () -> {
  try {
    Thread.sleep(100);
  } catch (InterruptedException e) {
    Thread.currentThread().interrupt();
  }
};
```

`Thread.sleep`은 체크 예외인 `InterruptedException`을 던질 수 있다. `Callable`의 `call()`에는 `throws Exception`이 있고 `InterruptedException`은 `Exception`의 하위 클래스이므로 본문에서 그대로 부를 수 있다. `Runnable`의 `run()`에는 `throws`가 없으므로 본문 안에서 잡아야 한다. 어느 쪽인지는 람다식이 아니라 목표 타입의 추상 메서드가 정한다.

---

## 5. 표준 함수형 인터페이스

### 네 가지 모양

동작을 넘길 때마다 `Rule`이나 `Calc` 같은 인터페이스를 새로 선언하지 않아도 되도록, 표준 라이브러리는 받는 것과 돌려주는 것의 모양에 따라 함수형 인터페이스를 `java.util.function` 패키지에 준비해 두었다.

| 인터페이스 | 추상 메서드 | 왜 |
|:----|:----|:---|
| `Supplier<T>` | `T get()` | 받는 것 없이 값을 내준다. 값을 만드는 일을 넘길 때 쓴다 |
| `Consumer<T>` | `void accept(T t)` | 값을 받고 돌려주지 않는다. 받은 값으로 할 일을 넘길 때 쓴다 |
| `Function<T, R>` | `R apply(T t)` | 값을 받아 다른 값을 돌려준다. 바꾸는 규칙을 넘길 때 쓴다 |
| `Predicate<T>` | `boolean test(T t)` | 값을 받아 참인지 거짓인지 답한다. 조건을 넘길 때 쓴다 |

```java
Supplier<String> hello = () -> "hi";
Function<String, Integer> length =
    s -> s.length();
Predicate<String> empty =
    s -> s.isEmpty();
List<String> bag = new ArrayList<>();
Consumer<String> put = s -> bag.add(s);
String a = hello.get();
// a는 "hi"
int b = length.apply("kiwi");
// b는 4
boolean c = empty.test("kiwi");
// c는 false
put.accept("fig");
// bag은 [fig]
```

타입 인자가 추상 메서드의 매개변수 타입과 반환 타입을 정한다. `Function<String, Integer>`의 `apply`는 `String`을 받아 `Integer`를 돌려준다. `put`의 본문 `bag.add(s)`는 `boolean` 값을 내는 식이지만, `accept`가 값을 돌려주지 않으므로 그 값은 버려진다.

### 인자가 둘인 것과 타입이 같은 것

| 인터페이스 | 추상 메서드 | 왜 |
|:----|:----|:---|
| `BiFunction<T, U, R>` | `R apply(T t, U u)` | `Function`에서 받는 값이 둘이 된 것이다 |
| `BiConsumer<T, U>` | `void accept(T t, U u)` | `Consumer`에서 받는 값이 둘이 된 것이다 |
| `BiPredicate<T, U>` | `boolean test(T t, U u)` | `Predicate`에서 받는 값이 둘이 된 것이다 |
| `UnaryOperator<T>` | `T apply(T t)` | 받는 타입과 돌려주는 타입이 같은 `Function`이다. `Function<T, T>`를 상속한다 |
| `BinaryOperator<T>` | `T apply(T a, T b)` | 받는 두 값과 돌려주는 값의 타입이 모두 같은 `BiFunction`이다. `BiFunction<T, T, T>`를 상속한다 |

`Supplier`에는 `Bi`가 붙은 것이 없다. 받는 값이 없기 때문이다.

### 기본형을 주고받는 것

타입 인자에는 기본형을 적지 못한다. `Function<Integer, Integer>`의 `apply`는 `Integer` 객체를 받아 `Integer` 객체를 돌려주므로, `int` 값을 넘기고 받는 자리마다 박싱과 언박싱이 들어간다. 기본형 값을 그대로 주고받는 인터페이스가 따로 있고, 이름에 기본형의 이름이 들어 있다.

| 이름의 모양 | 예 | 추상 메서드 | 왜 |
|:----|:----|:----|:---|
| 기본형 이름이 앞에 온다 | `IntPredicate` | `boolean test(int value)` | 받는 값이 기본형이다 |
| 기본형 이름이 앞에 온다 | `IntFunction<R>` | `R apply(int value)` | 받는 값이 기본형이고 돌려주는 값은 `R`이다 |
| `To`와 기본형 이름이 앞에 온다 | `ToIntFunction<T>` | `int applyAsInt(T value)` | 돌려주는 값이 기본형이다 |
| 기본형 이름 뒤에 `Operator`가 온다 | `IntBinaryOperator` | `int applyAsInt(int left, int right)` | 받는 값과 돌려주는 값이 모두 같은 기본형이다 |

`Int` 자리에 `Long`이나 `Double`이 들어간 인터페이스도 같은 모양으로 있다.

```java
BinaryOperator<Integer> add =
    (a, b) -> a + b;
IntBinaryOperator addInt =
    (a, b) -> a + b;
int x = add.apply(3, 4);
// x는 7
int y = addInt.applyAsInt(3, 4);
// y는 7
```

두 람다식은 글자가 같고 목표 타입이 다르다. `add`의 본문에서 `a`와 `b`는 `Integer`다. 두 값을 언박싱해 더하고 그 결과를 박싱해 돌려준다. `addInt`의 본문에서 `a`와 `b`는 `int`이고 박싱이 없다.

### 동작을 이어 새 동작을 만든다

함수형 인터페이스에는 추상 메서드 하나와 함께 `default` 메서드가 있을 수 있다. 표준 함수형 인터페이스의 `default` 메서드 가운데에는 다른 동작을 받아서 둘을 이은 새 동작을 돌려주는 것이 있다.

```java
Predicate<Integer> positive =
    n -> n > 0;
Predicate<Integer> even =
    n -> n % 2 == 0;
Predicate<Integer> both =
    positive.and(even);
boolean a = both.test(4);
// a는 true
boolean b = both.test(-4);
// b는 false
boolean c = even.negate().test(3);
// c는 true
```

`positive.and(even)`은 두 조건이 모두 참일 때 참을 답하는 새 `Predicate`를 돌려준다. 이 객체의 `test`는 `positive`를 먼저 부르고, 그 답이 `false`면 `even`을 부르지 않는다. `&&`와 같다. `or`는 `||`처럼 하나라도 참이면 참을 답하고, `negate()`는 답을 뒤집는다.

```java
Function<String, Integer> parse =
    s -> Integer.parseInt(s);
Function<Integer, Integer> twice =
    n -> n * 2;
Function<String, Integer> both =
    parse.andThen(twice);
int x = both.apply("21");
// x는 42
```

`parse.andThen(twice)`는 `parse`를 적용한 결과에 `twice`를 적용하는 새 `Function`을 돌려준다. `twice.compose(parse)`도 `parse`를 먼저 적용하는 `Function`을 돌려준다. 두 메서드는 적는 차례가 서로 반대다.

### 비교자를 만드는 메서드

`Comparator`에는 동작을 받아 비교자를 만들어 돌려주는 메서드가 있다. `Comparator.comparing(f)`는 객체에서 견줄 값을 꺼내는 `Function`을 받아서, 꺼낸 두 값을 자연 순서로 견주는 비교자를 돌려준다.

```java
Comparator<String> byLength =
    Comparator.comparing(
        s -> s.length());
Comparator<String> order =
    byLength.thenComparing(
        Comparator.naturalOrder());
List<String> words = new ArrayList<>();
words.add("plum");
words.add("fig");
words.add("kiwi");
words.sort(byLength);
// words는 [fig, plum, kiwi]
words.sort(order);
// words는 [fig, kiwi, plum]
words.sort(order.reversed());
// words는 [plum, kiwi, fig]
```

`byLength`는 2절에서 `(a, b) -> a.length() - b.length()`로 적은 비교자와 같은 순서를 답한다. 견주는 식을 적지 않고 무엇으로 견줄지만 적었다. `plum`과 `kiwi`는 길이가 같아서 `byLength`가 0을 돌려준다. `List`의 `sort`는 비교자가 0을 돌려준 두 요소의 차례를 바꾸지 않으므로 둘은 넣은 차례대로 남는다.

| 메서드 | 돌려주는 비교자 | 왜 |
|:----|:----|:---|
| `Comparator.comparing(f)` | `f`가 꺼낸 값을 자연 순서로 견준다 | 견주는 식을 적지 않고 무엇으로 견줄지만 넘긴다 |
| `Comparator.comparingInt(f)` | `f`가 꺼낸 `int` 값의 크기로 견준다 | 꺼낸 값을 박싱하지 않는다 |
| `Comparator.naturalOrder()` | 자연 순서로 견준다 | 비교자를 받는 자리에 자연 순서를 넘길 때 쓴다 |
| `c.thenComparing(d)` | `c`로 견주고, `c`가 0을 돌려주면 `d`로 견준다 | 기준을 차례로 잇는다 |
| `c.reversed()` | `c`의 순서를 거꾸로 답한다 | 있는 비교자에서 반대 순서를 얻는다 |

---

## 6. 메서드 참조

### 이미 있는 메서드를 동작으로 넘긴다

람다식의 본문이 받은 인자를 그대로 넘겨서 메서드 하나를 부르는 것뿐일 때, 같은 동작을 그 메서드의 이름을 적어 나타내는 식이 있다. `::`의 왼쪽에는 타입의 이름이나 객체를 가리키는 식을 적는다. 오른쪽에는 메서드의 이름을 적고, 생성자를 가리킬 때에는 `new`를 적는다. 이것을 메서드 참조라 한다. 메서드 참조의 값도 목표 타입의 함수형 인터페이스를 구현한 객체이고, 그 객체의 추상 메서드를 부르면 `::`의 오른쪽에 적은 메서드나 생성자가 불린다. 이름이 같은 메서드가 여럿이어서 부를 메서드를 컴파일러가 하나로 정하지 못하면 메서드 참조는 컴파일되지 않는다. 그런 자리에는 람다식을 적는다.

| 종류 | 메서드 참조 | 이 예에서 같은 일을 하는 람다식 | 왜 |
|:----|:----|:----|:---|
| 클래스 메서드 | `Integer::parseInt` | `s -> Integer.parseInt(s)` | 받은 인자를 그대로 클래스 메서드에 넘긴다 |
| 정해 둔 객체의 인스턴스 메서드 | `bag::add` | `s -> bag.add(s)` | `::` 앞의 객체를 두고 메서드를 부르고, 받은 인자를 넘긴다 |
| 첫 인자의 인스턴스 메서드 | `String::length` | `s -> s.length()` | 받은 첫 인자를 두고 메서드를 부르고, 나머지 인자를 넘긴다 |
| 생성자 | `ArrayList::new` | `() -> new ArrayList<>()` | 받은 인자를 그대로 생성자에 넘겨 객체를 만든다 |

```java
Function<String, Integer> parse =
    Integer::parseInt;
Function<String, Integer> length =
    String::length;
List<String> bag = new ArrayList<>();
Consumer<String> put = bag::add;
Supplier<List<String>> maker =
    ArrayList::new;
int a = parse.apply("42");
// a는 42
int b = length.apply("kiwi");
// b는 4
put.accept("fig");
// bag은 [fig]
List<String> made = maker.get();
// made.isEmpty()는 true
```

`::` 앞에 타입의 이름을 적고 뒤에 메서드의 이름을 적은 것에는 두 종류가 있다. 이름을 적은 메서드가 클래스 메서드이면 받은 인자를 모두 그 메서드에 넘기고, 인스턴스 메서드이면 받은 첫 인자가 메서드를 부를 객체가 된다. `Function<String, Integer>`의 `apply`는 인자를 하나 받는다. `Integer::parseInt`에서는 그 인자가 `parseInt`의 인자가 되고, `String::length`에서는 그 인자를 두고 `length()`가 불린다.

```java
Comparator<String> natural =
    String::compareTo;
boolean before =
    natural.compare("ant", "cat") < 0;
// before는 true
```

`compare`는 인자를 둘 받는다. `String::compareTo`에서는 첫 인자를 두고 `compareTo`가 불리고 둘째 인자가 그 인자로 넘어간다. `(a, b) -> a.compareTo(b)`와 같다.

메서드 참조에도 매개변수의 타입이나 인터페이스의 이름이 없다. 어느 인터페이스의 객체가 되는지는 람다식과 마찬가지로 목표 타입이 정한다. 첫째 원리다.

### `::` 앞의 식은 먼저 계산된다

정해 둔 객체의 인스턴스 메서드를 적는 메서드 참조는 `::` 앞의 식을 메서드 참조가 계산될 때 계산해서 그 값을 가져간다. 람다식의 본문은 추상 메서드가 불릴 때 실행된다.

```java
String text = null;
Supplier<Integer> byLambda =
    () -> text.length();
Supplier<Integer> byRef = text::length;
// 실행하면 NullPointerException이 난다
```

`byLambda`에 넣는 줄은 예외 없이 지나간다. 본문의 `text.length()`는 `byLambda.get()`을 부를 때 실행되기 때문이다. `byRef`에 넣는 줄에서는 `::` 앞의 `text`가 계산되고, 그 값이 `null`이므로 그 줄에서 `NullPointerException`이 난다. `get()`을 부르기 전이다.

---

## 7. 값을 넘기기와 동작을 넘기기

### 인자의 식은 부르기 전에 계산된다

메서드를 부르면 인자의 식이 먼저 모두 계산되고, 그 값들이 매개변수에 들어간 뒤에 본문이 실행된다. 부른 메서드가 그 값을 쓰지 않더라도 식은 이미 계산되어 있다. 쓰일 때에만 계산하고 싶은 것은 값이 아니라 동작으로 넘긴다.

```java
class Names {
  static String orElse(String name,
      String other) {
    if (name != null) {
      return name;
    }
    return other;
  }

  static String orElseGet(String name,
      Supplier<String> other) {
    if (name != null) {
      return name;
    }
    return other.get();
  }
}
```

```java
List<String> log = new ArrayList<>();
Supplier<String> make = () -> {
  log.add("made");
  return "none";
};
String a =
    Names.orElse("kim", make.get());
// a는 "kim"
// log는 [made]
String b =
    Names.orElseGet("kim", make);
// b는 "kim"
// log는 [made]
String c =
    Names.orElseGet(null, make);
// c는 "none"
// log는 [made, made]
```

`make`는 불릴 때마다 `log`에 `"made"`를 넣고 `"none"`을 돌려준다. 첫 호출의 둘째 인자 `make.get()`은 식이므로 `orElse`의 본문보다 먼저 계산된다. `name`이 `null`이 아니어서 `orElse`는 그 값을 쓰지 않았지만 `log`에는 `"made"`가 들어갔다. 둘째 호출의 둘째 인자 `make`는 객체의 참조이고, 참조를 넘기는 데에는 본문의 실행이 따르지 않는다. `orElseGet`은 `name`이 `null`일 때에만 `other.get()`을 부르므로 `log`는 그대로다. 셋째 호출에서는 `name`이 `null`이어서 `other.get()`이 불렸다. 동작을 부를지 말지를 받은 쪽이 정했다. 둘째 원리다.

### 컬렉션이 받는 동작

컬렉션에는 동작을 받는 메서드가 있다. 요소를 차례로 도는 일은 컬렉션이 하고, 요소 하나로 무엇을 할지만 넘겨받는다.

| 메서드 | 받는 동작 | 하는 일 | 왜 |
|:----|:----|:----|:---|
| `Iterable`의 `forEach(action)` | `Consumer` | 요소마다 `action`을 부른다 | 도는 일을 컬렉션에 맡기고 요소로 할 일만 넘긴다 |
| `Collection`의 `removeIf(filter)` | `Predicate` | `filter`가 `true`를 답한 요소를 뺀다 | 도는 중에 요소를 빼는 일을 컬렉션이 맡는다 |
| `List`의 `replaceAll(operator)` | `UnaryOperator` | 요소마다 `operator`가 돌려준 값으로 바꾼다 | 요소의 타입이 그대로여야 하므로 받는 타입과 돌려주는 타입이 같다 |
| `Map`의 `forEach(action)` | `BiConsumer` | 키와 값의 쌍마다 `action`을 부른다 | 쌍은 값이 둘이므로 인자가 둘인 동작을 받는다 |
| `Map`의 `computeIfAbsent(key, f)` | `Function` | 키가 없거나 그 값이 `null`이면 `f`를 부르고, 결과가 `null`이 아니면 그 값을 넣는다 | 값을 만드는 일을 값이 필요할 때로 미룬다 |

```java
List<Integer> nums = new ArrayList<>();
nums.add(1);
nums.add(2);
nums.add(3);
nums.add(4);
nums.removeIf(n -> n % 2 == 0);
// nums는 [1, 3]
nums.replaceAll(n -> n * 10);
// nums는 [10, 30]
List<Integer> copy = new ArrayList<>();
nums.forEach(n -> copy.add(n));
// copy는 [10, 30]
```

```java
Map<String, List<String>> groups =
    new HashMap<>();
groups.computeIfAbsent("k",
    key -> new ArrayList<>())
    .add("kiwi");
groups.computeIfAbsent("k",
    key -> new ArrayList<>())
    .add("kale");
// groups.get("k")는 [kiwi, kale]
```

첫 호출에서는 `"k"`에 값이 없으므로 넘긴 동작이 불려 빈 리스트가 만들어지고, 그 리스트가 맵에 들어간다. `computeIfAbsent`가 그 리스트를 돌려주므로 거기에 `"kiwi"`를 넣는다. 둘째 호출에서는 `"k"`에 값이 있으므로 넘긴 동작은 불리지 않고, 맵에 있던 리스트가 돌아온다. 둘째 인자가 동작이 아니라 `new ArrayList<>()`라는 값이었다면 쓰이지 않을 리스트가 호출마다 만들어졌을 것이다.

---

## 8. 스트림: 원본과 연산을 이은 줄

### 반복문이 섞어 적는 것

이 절부터는 학생의 이름, 학년, 점수를 담은 클래스를 예로 쓴다.

```java
class Student {
  private final String name;
  private final int year;
  private final int score;

  Student(String name, int year,
      int score) {
    this.name = name;
    this.year = year;
    this.score = score;
  }

  String getName() {
    return name;
  }

  int getYear() {
    return year;
  }

  int getScore() {
    return score;
  }
}
```

```java
class Roster {
  static List<Student> all() {
    return List.of(
        new Student("kim", 1, 85),
        new Student("lee", 2, 92),
        new Student("park", 1, 78),
        new Student("choi", 2, 60),
        new Student("jung", 1, 55));
  }
}
```

80점 이상인 학생의 이름을 리스트로 얻으려 한다. 반복문으로 적으면 이렇다.

```java
List<Student> students = Roster.all();
List<String> names = new ArrayList<>();
for (Student s : students) {
  if (s.getScore() >= 80) {
    names.add(s.getName());
  }
}
// names는 [kim, lee]
```

`for`의 본문에는 네 가지가 섞여 있다. 요소를 차례로 도는 일, 고르는 조건, 고른 요소에서 꺼낼 것, 꺼낸 것을 모으는 일이다. 스트림으로 적으면 도는 일과 모으는 일은 스트림이 하고, 조건과 꺼낼 것만 동작으로 넘긴다.

```java
List<Student> students = Roster.all();
List<String> names = students.stream()
    .filter(s -> s.getScore() >= 80)
    .map(s -> s.getName())
    .toList();
// names는 [kim, lee]
```

`filter`에는 조건을 `Predicate`로 넘겼고, `map`에는 요소를 다른 값으로 바꾸는 규칙을 `Function`으로 넘겼다. 두 동작이 언제, 어느 요소를 두고 불리는지는 스트림이 정한다. 둘째 원리다.

### 파이프라인의 세 부분

```text
┌──────── 스트림 파이프라인 ─────────┐
│ 원본       students.stream()       │
│ 중간 연산  .filter(조건)           │
│ 중간 연산  .map(바꾸는 규칙)       │
│ 최종 연산  .toList()               │
└────────────────────────────────────┘
```

원본에서 스트림을 얻고, 중간 연산을 이어 붙이고, 최종 연산으로 끝낸 것을 스트림 파이프라인이라 한다.

| 부분 | 하는 일 | 돌려주는 것 | 왜 |
|:----|:----|:----|:---|
| 원본 | 요소를 내준다 | 스트림을 얻는 메서드가 스트림을 돌려준다 | 스트림은 요소를 담지 않으므로 요소가 있는 곳이 따로 있어야 한다 |
| 중간 연산 | 요소에 할 일을 하나 더 잇는다 | 스트림 | 스트림을 돌려주므로 그 뒤에 연산을 이어 적을 수 있다 |
| 최종 연산 | 결과를 낸다. 원본을 읽는 일은 이 연산이 실행될 때 시작된다 | 스트림이 아닌 값이거나, 돌려주는 것이 없다 | 결과가 필요해져야 결과를 내는 데 필요한 일을 한다 |

중간 연산은 0개여도 되고 여럿이어도 된다. 최종 연산은 파이프라인의 끝에 하나 있다. 스트림은 요소를 담아 두는 컬렉션이 아니고, 원본의 요소가 연산들을 지나가게 하는 통로다. 셋째 원리다.

### 스트림을 얻는 곳

| 얻는 곳 | 예 | 왜 |
|:----|:----|:---|
| 컬렉션 | `list.stream()` | `Collection`에 `stream()`이 있다. 컬렉션의 요소가 원본이다 |
| 맵 | `map.entrySet().stream()` | 맵은 `Collection`이 아니다. 키의 집합, 값의 컬렉션, 쌍의 집합에서 얻는다 |
| 적어 넣은 값들 | `Stream.of("a", "b")` | 인자로 넘긴 값들이 원본이다 |
| 배열 | `Arrays.stream(array)` | 배열의 요소가 원본이다 |
| 수의 범위 | `IntStream.range(0, 5)` | 0부터 4까지의 `int`가 원본이다. 끝 값까지 넣으려면 `rangeClosed`를 쓴다 |
| 규칙 | `Stream.iterate(1, n -> n * 2)` | 첫 요소와, 앞 요소에서 다음 요소를 만드는 동작이 원본이다 |

### 원본은 그대로다

```java
List<String> words = new ArrayList<>();
words.add("kiwi");
words.add("fig");
List<String> sorted = words.stream()
    .sorted()
    .toList();
// sorted는 [fig, kiwi]
// words는 [kiwi, fig]
```

스트림의 연산은 원본을 고치지 않는다. `sorted()`는 요소를 자연 순서로 놓아 뒤로 보내는 중간 연산이고, 정렬된 결과는 `toList()`가 돌려준 새 리스트에 있다. `words`의 요소는 넣은 차례 그대로다. 리스트의 `sort`와 다른 점이다. 리스트의 `sort`는 그 리스트의 요소를 다시 놓는다.

### 요소의 차례

스트림의 요소에 정해진 차례가 있을 때 그것을 요소의 차례라 하자. 리스트나 배열에서 얻은 스트림은 원본에 놓인 차례를 따르고, `sorted()`를 거친 뒤에는 정렬된 차례를 따른다. `HashSet`처럼 요소의 차례를 정해 두지 않은 원본에서 얻은 스트림에는 요소의 차례가 없다. 요소의 차례가 있는 스트림에서 `toList()`가 돌려준 리스트는 그 차례를 따른다.

요소의 차례는 넘긴 동작이 불리는 차례와 다른 것이다. 결과가 요소의 차례를 따르더라도, 동작이 어느 요소를 두고 먼저 불리는지는 스트림이 정한다.

### 스트림은 한 번만 쓴다

```java
Stream<String> s = Stream.of("a", "b");
long n = s.count();
// n은 2
long again = s.count();
// 실행하면 IllegalStateException이 난다
```

스트림 하나에는 연산을 한 번만 붙인다. 스트림은 요소를 담아 두고 여러 번 꺼내 쓰는 그릇이 아니라 한 번의 처리 과정을 나타내기 때문이다. 최종 연산을 마친 스트림을 다시 쓰지 못하고, 한 스트림에서 연산을 두 갈래로 이어 가지도 못한다. 스트림은 다시 쓰이는 것을 알아차리면 `IllegalStateException`을 던질 수 있다. 위의 둘째 `count()`가 그런 자리다. 같은 원본을 다시 다루려면 원본에서 스트림을 새로 얻는다.

중간 연산을 붙인 스트림도 마찬가지다. `s.filter(...)`를 부른 뒤로 `s`에는 다른 연산을 붙이지 못한다. 다음 연산은 `filter`가 돌려준 스트림에 붙인다. 연산을 이어 적는 것이 그렇게 하는 것이다.

### 기본형 스트림

`Stream<T>`의 요소는 객체다. 수를 다루는 스트림에서 요소마다 박싱하지 않도록 `int`, `long`, `double` 값을 그대로 흘려보내는 `IntStream`, `LongStream`, `DoubleStream`이 따로 있다. 기본형 스트림에는 `sum()`과 `average()` 같은 최종 연산이 있다. `Stream<T>`에는 `sum()`이 없다. 요소의 타입이 무엇이든 될 수 있어서 더할 수 있는 값인지 알 수 없기 때문이다.

| 메서드 | 바꾸는 것 | 왜 |
|:----|:----|:---|
| `mapToInt(f)` | `Stream<T>`를 `IntStream`으로 | `f`가 요소에서 `int` 값을 꺼낸다 |
| `boxed()` | `IntStream`을 `Stream<Integer>`로 | 요소를 박싱한다. 컬렉션에 담는 것은 객체의 참조다 |
| `mapToObj(f)` | `IntStream`을 `Stream<R>`로 | `f`가 `int` 값에서 객체를 만든다 |

```java
List<Student> students = Roster.all();
int total = students.stream()
    .mapToInt(s -> s.getScore())
    .sum();
// total은 370
List<Integer> evens =
    IntStream.rangeClosed(1, 10)
        .filter(n -> n % 2 == 0)
        .boxed()
        .toList();
// evens는 [2, 4, 6, 8, 10]
```

`mapToInt`에 넘긴 동작은 `ToIntFunction`이고, `IntStream`의 `filter`에 넘긴 동작은 `IntPredicate`다. 5절에서 본, 기본형을 주고받는 인터페이스들이 쓰이는 자리다.

---

## 9. 지연: 일은 최종 연산이 실행될 때 한다

### 중간 연산은 이어 둘 뿐이다

동작이 불릴 때마다 `log`에 표시를 남기는 예다.

```java
List<String> log = new ArrayList<>();
Stream<Integer> s = Stream.of(1, 2, 3)
    .filter(n -> {
      log.add("f" + n);
      return n != 2;
    })
    .map(n -> {
      log.add("m" + n);
      return n * 10;
    });
// log.isEmpty()는 true
List<Integer> out = s.toList();
// out은 [10, 30]
```

`filter`와 `map`을 부른 뒤에도 `log`는 비어 있다. 두 메서드는 연산을 이어 붙인 스트림을 돌려주었을 뿐이고, 넘긴 동작은 한 번도 불리지 않았다. 원본의 요소를 읽기 시작하는 것은 최종 연산 `toList()`가 실행될 때다. 최종 연산을 부르지 않으면 넘긴 동작은 끝까지 불리지 않는다. 셋째 원리다.

이 파이프라인은 다음 그림처럼 요소를 하나씩 끝까지 보내는 방식으로 처리할 수 있다. 1이 `filter`를 지나 `map`까지 간 다음에 2가 `filter`에 들어가는 방식이다. `filter`가 세 요소를 모두 가린 다음에 `map`을 시작하지 않아도 된다.

```text
┌───── 요소 하나가 끝까지 간다 ──────┐
│ 요소   filter       map       결과 │
│ 1      통과     ▶   10    ▶   10   │
│ 2      걸러짐                      │
│ 3      통과     ▶   30    ▶   30   │
└────────────────────────────────────┘
```

이 방식에서는 최종 연산이 요소를 요구하면 원본에서 요소 하나가 나와 연산들을 차례로 지나간다. 걸러진 요소는 그 뒤의 연산에 닿지 않는다. 이 예의 `filter`와 `map`은 요소 하나만 보고 일하므로, `filter`를 지난 요소를 따로 모아 두었다가 `map`을 시작할 필요가 없다.

약속된 것과 그렇지 않은 것은 나누어 보아야 한다. 최종 연산이 실행되기 전에는 원본의 요소를 읽지 않는다는 것과 최종 연산이 돌려주는 결과는 약속되어 있다. `filter`와 `map`에 넘긴 동작이 몇 번, 어떤 차례로 불리는지는 약속되어 있지 않다. 그림은 처리하는 한 가지 방식이다. 스트림은 결과가 달라지지 않는다고 판단하면 중간 연산에 넘긴 동작을 부르지 않을 수 있다. 리스트에서 얻은 스트림에 요소의 수를 바꾸지 않는 `map`만 붙이고 요소의 수를 돌려주는 최종 연산 `count()`를 부르면, 스트림은 리스트의 크기를 그대로 돌려주고 `map`에 넘긴 동작을 부르지 않을 수 있다. 둘째 원리다. 이 예의 동작은 불렸다는 표시를 남기려고 바깥의 `log`를 고쳤다. `filter`와 `map`에 넘긴 동작이 바깥의 것을 고치고 그 고친 것에 결과가 달려 있으면, 스트림이 그 동작을 부르지 않을 때 원하는 결과가 나오지 않는다. 그래서 이 두 연산에 넘기는 동작은 받은 값으로 답을 내는 일만 하게 적는다.

### 스트림을 얻을 때 요소를 복사하지 않는다

```java
List<String> words = new ArrayList<>();
words.add("kiwi");
Stream<String> s = words.stream();
words.add("fig");
List<String> out = s.toList();
// out은 [kiwi, fig]
```

`ArrayList`에서 스트림을 얻는다고 그때의 요소가 복사되지는 않는다. 스트림을 얻은 뒤 최종 연산을 시작하기 전에 리스트에 넣은 `"fig"`도 결과에 들어 있다. 원본을 읽는 것이 최종 연산이 실행될 때이기 때문이다. 셋째 원리다. 최종 연산이 실행되는 동안에 원본을 고치는 것은 이것과 다른 일이고, 14절에서 다룬다.

### 요소를 다 읽지 않고 끝낸다

```java
List<Integer> five =
    Stream.iterate(1, n -> n * 2)
        .limit(5)
        .toList();
// five는 [1, 2, 4, 8, 16]
```

`Stream.iterate(1, n -> n * 2)`의 요소는 1, 2, 4, 8로 시작해 끝없이 이어진다. 이 요소들은 어디에도 담겨 있지 않다. 다음 요소는 요구받을 때 앞 요소에 동작을 적용해 만들어진다. `limit(5)`는 요소 다섯 개를 뒤로 보내고 나면 요소가 더 필요하지 않다. 그래서 끝이 없는 원본을 쓴 파이프라인이 끝난다. 끝없이 이어지는 요소를 컬렉션 하나에 모두 담아 둘 수는 없다. 스트림은 다음 요소를 만드는 규칙을 원본으로 삼을 수 있으므로 그 가운데 앞의 다섯 개만 얻을 수 있다. 셋째 원리다.

요소를 모두 읽지 않고도 뒤로 보낼 요소나 최종 결과를 정할 수 있는 연산을 쇼트서킷 연산이라 한다.

| 연산 | 종류 | 결과가 정해지는 때 | 왜 |
|:----|:----|:----|:---|
| `limit(n)` | 중간 연산 | 요소 `n`개가 지나갔을 때 | 뒤로 보낼 요소가 더 없다 |
| `findFirst()` | 최종 연산 | 첫 요소가 닿았을 때 | 찾는 요소가 하나다 |
| `anyMatch(p)` | 최종 연산 | `p`가 참인 요소가 닿았을 때 | 하나라도 있으면 답이 `true`다 |
| `allMatch(p)` | 최종 연산 | `p`가 거짓인 요소가 닿았을 때 | 하나라도 어긋나면 답이 `false`다 |
| `noneMatch(p)` | 최종 연산 | `p`가 참인 요소가 닿았을 때 | 하나라도 있으면 답이 `false`다 |

```java
boolean any =
    Stream.iterate(1, n -> n + 1)
        .anyMatch(n -> n % 7 == 0);
// any는 true
```

7이 닿으면 답이 `true`로 정해지므로 그 뒤의 요소를 더 읽을 필요가 없다. 쇼트서킷 연산이 있다는 것만으로 파이프라인이 끝나지는 않는다. 끝이 없는 스트림에서 `anyMatch`의 조건이 참인 요소가 나오지 않으면 답이 정해지지 않으므로 요소를 끝없이 꺼낸다.

### 모든 요소를 받아야 하는 연산

`filter`와 `map`은 요소 하나만 보고 일하고, 앞서 지나간 요소를 기억하지 않는다. `sorted()`는 다르다. 맨 앞에 올 요소가 무엇인지는 요소를 모두 받아 보아야 정해진다. 그래서 `sorted()`는 앞쪽의 요소를 모두 받은 뒤에야 첫 요소를 뒤로 보낸다.

| 연산 | 기억하는 것 | 왜 |
|:----|:----|:---|
| `filter(p)`, `map(f)` | 없다 | 요소 하나만 보고 답을 낸다 |
| `distinct()` | 지나간 요소들 | 같은 요소가 다시 왔는지를 알아야 한다 |
| `sorted()` | 모든 요소 | 모두 받아야 맨 앞의 요소가 정해진다 |
| `limit(n)`, `skip(n)` | 지나간 요소의 수 | 몇째 요소인지를 알아야 한다 |

{{< callout type="warning" >}}
끝이 없는 스트림에 모든 요소를 받아야 하는 연산을 붙이면 파이프라인이 결과를 내지 못한다. `Stream.iterate(1, n -> n + 1).sorted().limit(5).toList()`를 실행하면 `limit(5)`는 `sorted()`가 첫 요소를 보내 주기를 기다리고, `sorted()`는 끝없이 이어지는 요소를 모두 받으려 한다. `limit(5)`를 `sorted()` 앞에 적으면 `sorted()`가 받는 요소는 다섯 개다. 끝이 없는 스트림의 요소 수를 세는 `count()`와 요소를 모두 모으는 `toList()`도 결과를 내지 못한다.
{{< /callout >}}

### 연산을 적은 차례

```java
List<Integer> a = Stream.of(1, 2, 3, 4)
    .filter(n -> n % 2 == 0)
    .limit(2)
    .toList();
// a는 [2, 4]
List<Integer> b = Stream.of(1, 2, 3, 4)
    .limit(2)
    .filter(n -> n % 2 == 0)
    .toList();
// b는 [2]
```

요소는 연산을 적은 차례대로 지나간다. `a`에서는 짝수만 `limit(2)`에 닿으므로 짝수 둘이 남는다. `b`에서는 `limit(2)`가 앞의 두 요소 1과 2만 보내고, 그 가운데 짝수는 2 하나다. 같은 연산들도 적은 차례가 다르면 결과가 다를 수 있다.

---

## 10. 중간 연산

### 요소를 고르고 바꾸는 연산

이 표에서 앞과 처음은 요소의 차례가 있는 스트림을 두고 하는 말이다.

| 연산 | 뒤로 보내는 요소 | 왜 |
|:----|:----|:---|
| `filter(p)` | `p`가 참인 요소 | 요소를 고른다. 요소의 수가 줄 수 있고 타입은 그대로다 |
| `map(f)` | 요소마다 `f`가 돌려준 값 | 요소를 바꾼다. 요소의 수는 그대로이고 타입이 바뀔 수 있다 |
| `flatMap(f)` | 요소마다 `f`가 돌려준 스트림의 요소들 | 요소 하나가 0개가 될 수도, 여럿이 될 수도 있다 |
| `distinct()` | `equals`로 견주어 처음 나온 요소 | 같은 요소를 하나로 줄인다 |
| `sorted()` | 자연 순서로 놓은 요소 | 순서는 요소의 `compareTo`가 정한다 |
| `sorted(c)` | 비교자 `c`의 순서로 놓은 요소 | 자연 순서와 다른 순서로 놓거나, 자연 순서가 없는 요소를 놓는다 |
| `limit(n)` | 앞에서부터 `n`개까지의 요소 | 요소의 수를 `n`개 이하로 줄인다 |
| `skip(n)` | 앞의 `n`개를 뺀 나머지 요소 | 앞쪽의 요소를 건너뛴다 |

```java
List<Integer> out =
    Stream.of(3, 1, 3, 2, 1)
        .distinct()
        .sorted()
        .skip(1)
        .toList();
// out은 [2, 3]
```

`distinct()`를 지난 요소는 3, 1, 2이고, `sorted()`를 지나면 1, 2, 3이 되며, `skip(1)`이 맨 앞의 1을 건너뛴다.

### map과 flatMap

```java
List<String> lines = List.of(
    "a b", "c d e");
List<String> words = lines.stream()
    .flatMap(line ->
        Arrays.stream(line.split(" ")))
    .toList();
// words는 [a, b, c, d, e]
```

`line.split(" ")`는 문자열을 빈칸에서 나눈 배열을 돌려주고, `Arrays.stream`은 그 배열의 요소를 내는 스트림을 돌려준다. `flatMap`은 요소마다 동작을 불러 스트림을 얻고, 그 스트림들의 요소를 한 줄로 이어서 뒤로 보낸다. 그래서 문자열 둘이 단어 다섯이 되었다. 같은 동작을 `map`에 넘기면 요소 하나가 스트림 하나로 바뀔 뿐이어서, 요소가 스트림인 `Stream<Stream<String>>`이 된다.

### 정렬하고 앞에서 자른다

```java
List<Student> students = Roster.all();
List<String> top = students.stream()
    .sorted(Comparator.comparing(
        Student::getScore).reversed())
    .limit(3)
    .map(Student::getName)
    .toList();
// top은 [lee, kim, park]
```

`Student::getScore`는 `(Student s) -> s.getScore()`와 같은 일을 하는 메서드 참조다. `Comparator.comparing(Student::getScore)`는 점수가 낮은 학생이 앞서는 비교자이고, `reversed()`가 그것을 뒤집어 점수가 높은 학생이 앞서게 한다. `sorted`가 그 순서로 요소를 보내고, `limit(3)`이 앞의 셋만 남기고, `map`이 학생을 이름으로 바꾼다. 원본인 `students`는 그대로다.

---

## 11. 최종 연산과 reduce

### 결과를 내는 연산

| 최종 연산 | 돌려주는 것 | 요소가 없을 때 | 왜 |
|:----|:----|:----|:---|
| `forEach(action)` | 없다 | `action`을 부르지 않는다 | 요소마다 할 일을 하고 끝난다 |
| `count()` | 요소의 수 | 0 | 수는 요소가 없어도 정해진다 |
| `toList()` | 요소를 담은, 고칠 수 없는 리스트 | 빈 리스트 | 요소를 컬렉션으로 옮긴다 |
| `anyMatch(p)` | `p`가 참인 요소가 있는가 | `false` | 참인 요소가 하나도 없다 |
| `allMatch(p)` | 모든 요소에서 `p`가 참인가 | `true` | 어긋나는 요소가 하나도 없다 |
| `noneMatch(p)` | `p`가 참인 요소가 없는가 | `true` | 참인 요소가 하나도 없다 |
| `findFirst()` | 첫 요소를 담은 `Optional` | 빈 `Optional` | 요소가 없으면 내줄 것이 없다 |
| `min(c)`, `max(c)` | 비교자 `c`로 가장 앞서거나 뒤서는 요소를 담은 `Optional` | 빈 `Optional` | 요소가 없으면 가장 앞서는 것도 없다 |
| `reduce`, `collect` | 요소를 합친 값 하나 | 메서드마다 다르다 | 합치는 방법을 동작으로 받는다 |

```java
List<Student> students = Roster.all();
long high = students.stream()
    .filter(s -> s.getScore() >= 80)
    .count();
// high는 2
boolean allPass = students.stream()
    .allMatch(s -> s.getScore() >= 60);
// allPass는 false
boolean anyTop = students.stream()
    .anyMatch(s -> s.getScore() >= 90);
// anyTop은 true
```

요소의 차례가 없는 스트림에서 `findFirst()`는 요소 가운데 아무것이나 하나를 돌려줄 수 있다.

위의 코드는 `students`에서 스트림을 세 번 얻었다. 최종 연산을 부른 스트림은 다시 쓰지 못하므로, 같은 원본으로 다른 것을 알아내려면 스트림을 새로 얻는다.

스트림의 `forEach`는 요소마다 넘긴 동작을 부르고 값을 돌려주지 않는다. 요소를 리스트에 모으려는 것이면 `forEach`에 넘긴 동작에서 바깥의 리스트에 넣는 대신 `toList()`나 13절의 `collect`를 쓴다. 모으는 일도 스트림에 맡기면 넘긴 동작이 바깥의 것을 고치지 않아도 된다.

### reduce: 둘을 하나로 합치기를 거듭한다

```java
int sum = Stream.of(1, 2, 3, 4)
    .reduce(0, (a, b) -> a + b);
// sum은 10
int max = Stream.of(3, 9, 4)
    .reduce(Integer.MIN_VALUE,
        (a, b) -> a > b ? a : b);
// max는 9
```

`reduce`의 첫 인자는 합치기를 시작하는 값이고, 둘째 인자는 값 둘을 받아 하나를 돌려주는 `BinaryOperator`다. 그때까지 합친 값과 다음 요소를 동작에 넘기고, 돌아온 값을 다음 차례에 쓴다. 요소를 앞에서부터 차례로 합친다면 이렇게 된다.

```text
┌──── reduce(0, 더하기) ─────┐
│ 0 + 1  ▶  1                │
│ 1 + 2  ▶  3                │
│ 3 + 3  ▶  6                │
│ 6 + 4  ▶  10               │
└────────────────────────────┘
```

`reduce`는 이렇게 차례로 합친 것과 같은 결과를 내면 된다. 요소의 차례가 있는 스트림에서는 그 차례를 그대로 둔 채 어디까지를 한 묶음으로 먼저 합칠지를 스트림이 정한다. 14절의 병렬 스트림은 요소를 묶음으로 나누어 묶음마다 합친 다음에 그 결과끼리 합칠 수 있다. 그래서 `reduce`에 넘기는 두 인자에는 조건이 있다.

| 조건 | 뜻 | 맞는 예 | 왜 |
|:----|:----|:----|:---|
| 시작하는 값이 항등원이다 | 어떤 `x`에 대해서도 그 값과 `x`를 합친 결과가 `x`다 | `int` 더하기의 0, `int` 곱하기의 1 | 묶음마다 이 값에서 시작해도 결과가 달라지지 않아야 한다 |
| 합치는 동작이 결합 법칙을 지킨다 | `a`와 `b`를 합친 것에 `c`를 합친 결과와, `a`에 `b`와 `c`를 합친 것을 합친 결과가 같다 | `int`의 더하기와 곱하기, 큰 쪽 고르기, 문자열 잇기 | 요소의 차례는 그대로 두고 어디까지를 먼저 묶어 합치든 결과가 같아야 한다 |

결합 법칙은 요소의 차례를 바꾸어도 된다는 뜻이 아니다. 문자열 잇기는 `("a" + "b") + "c"`와 `"a" + ("b" + "c")`가 모두 `"abc"`이므로 결합 법칙을 지킨다. 차례를 바꾼 `"b" + "a"`는 `"a" + "b"`와 다르다. 요소의 차례가 있는 스트림의 `reduce`는 그 차례를 지켜 합친다.

빼기는 결합 법칙을 지키지 않는다. `(1 - 2) - 3`은 -4이고 `1 - (2 - 3)`은 2다. 0은 빼기의 항등원도 아니다. `0 - 5`는 5가 아니다. 빼기를 `reduce`에 넘기면 스트림이 요소를 어떻게 묶었느냐에 따라 결과가 달라진다. 묶는 방법을 받은 쪽이 정하므로, 넘기는 동작은 묶는 방법이 달라져도 같은 결과를 내는 것이어야 한다. 둘째 원리다.

시작하는 값을 받는 `reduce`는 요소가 없으면 그 값을 돌려준다. 시작하는 값 없이 동작만 받는 `reduce`는 요소가 없을 때 돌려줄 값이 없으므로 `Optional`을 돌려준다. `IntStream`의 `sum()`과 `max()`, 스트림의 `count()`는 `reduce`로 적을 수 있는 계산에 이름을 붙여 둔 것이다.

---

## 12. Optional: 값이 없을 수 있다는 표시

### 없을 수 있는 결과

```java
List<Integer> none = new ArrayList<>();
Optional<Integer> a = Stream.of(3, 9, 4)
    .max(Integer::compare);
// a.isPresent()는 true
// a.get()은 9
Optional<Integer> b = none.stream()
    .max(Integer::compare);
// b.isPresent()는 false
```

`Integer.compare(x, y)`는 두 `int`를 견주어 음수, 0, 양수 가운데 하나를 돌려주는 클래스 메서드다. `Integer::compare`를 `Comparator<Integer>`가 필요한 자리에 적었으므로 그 값은 비교자다.

요소가 없는 스트림에는 가장 큰 요소가 없다. `max`가 요소의 타입 `T`를 돌려주고 요소가 없을 때에는 `null`을 돌려준다고 하자. 받은 쪽이 `null`인지 확인하는 것을 잊어도 컴파일된다. `max`는 그렇게 하지 않고 `Optional<T>`를 돌려준다. `Optional<T>` 객체는 `null`이 아닌 `T` 타입의 값을 하나 담고 있거나 비어 있다. 담는 값이 `null`일 수 없으므로, `max`나 `findFirst()`가 고른 요소가 `null`이면 빈 `Optional`이 돌아오지 않고 `NullPointerException`이 난다. `Optional<Integer>`는 `Integer`가 아니므로 값을 쓰려면 꺼내는 메서드를 불러야 하고, 그 자리에서 값이 없을 때 어떻게 할지를 정하게 된다.

| 메서드 | 값이 있을 때 | 비어 있을 때 | 왜 |
|:----|:----|:----|:---|
| `isPresent()` | `true` | `false` | 값이 있는지를 묻는다 |
| `get()`, `orElseThrow()` | 그 값 | `NoSuchElementException`을 던진다 | 값이 있다는 것을 아는 자리에서 꺼낸다. 두 메서드가 하는 일은 같고, 없으면 예외를 던진다는 것이 `orElseThrow`의 이름에 드러나 있다 |
| `orElse(other)` | 그 값 | `other` | 없을 때 쓸 값을 넘긴다 |
| `orElseGet(supplier)` | 그 값 | `supplier`를 불러 얻은 값 | 없을 때 쓸 값을 만드는 동작을 넘긴다 |
| `ifPresent(action)` | 값을 넘겨 `action`을 부른다 | 아무 일도 하지 않는다 | 값이 있을 때에만 할 일을 넘긴다 |
| `map(f)` | `f`가 돌려준 값을 담은 `Optional`. 그 값이 `null`이면 빈 `Optional` | 빈 `Optional` | 꺼내지 않고 담긴 값을 바꾼다 |
| `filter(p)` | `p`가 참이면 그대로, 거짓이면 빈 `Optional` | 빈 `Optional` | 꺼내지 않고 조건을 건다 |

```java
Optional<String> name =
    Optional.of("kim");
Optional<String> none =
    Optional.empty();
String a = name.orElse("-");
// a는 "kim"
String b = none.orElse("-");
// b는 "-"
Optional<Integer> len =
    name.map(String::length);
// len.get()은 3
boolean c = none.map(String::length)
    .isPresent();
// c는 false
```

```java
Optional<String> none =
    Optional.empty();
String s = none.get();
// 실행하면 예외가 난다
// NoSuchElementException
```

### orElse와 orElseGet

```java
List<String> log = new ArrayList<>();
Supplier<String> make = () -> {
  log.add("made");
  return "none";
};
Optional<String> name =
    Optional.of("kim");
String a = name.orElse(make.get());
// a는 "kim"
// log는 [made]
String b = name.orElseGet(make);
// b는 "kim"
// log는 [made]
```

`name`에는 값이 있다. 그런데도 `orElse(make.get())`을 부른 뒤의 `log`에는 `"made"`가 있다. 7절에서 본 대로 인자의 식 `make.get()`은 `orElse`가 실행되기 전에 계산되기 때문이다. `orElse`는 받은 값을 쓰지 않았을 뿐이다. `orElseGet(make)`에는 동작을 넘겼고, `orElseGet`은 값이 없을 때에만 그 동작을 부른다. 없을 때 쓸 값을 만드는 데 일이 들거나 만드는 일이 다른 것을 바꾼다면 `orElseGet`에 동작으로 넘긴다. 둘째 원리다.

### Optional을 만드는 법

| 만드는 법 | 결과 | 왜 |
|:----|:----|:---|
| `Optional.of(v)` | `v`를 담은 `Optional`. `v`가 `null`이면 `NullPointerException`을 던진다 | 값이 있다는 것을 아는 자리에서 쓴다 |
| `Optional.ofNullable(v)` | `v`가 `null`이면 빈 `Optional`, 아니면 `v`를 담은 `Optional` | `null`일 수 있는 값을 `Optional`로 바꾼다 |
| `Optional.empty()` | 빈 `Optional` | 값이 없다는 것을 돌려줄 때 쓴다 |

`IntStream`의 `max()`와 `average()`는 답이 없을 수 있으므로 기본형 값을 담는 `OptionalInt`와 `OptionalDouble`을 돌려준다. 값을 꺼내는 메서드의 이름은 `getAsInt()`, `getAsDouble()`이다.

```java
List<Student> students = Roster.all();
OptionalDouble avg = students.stream()
    .mapToInt(Student::getScore)
    .average();
// avg.getAsDouble()은 74.0
OptionalInt top = students.stream()
    .mapToInt(Student::getScore)
    .max();
// top.getAsInt()는 92
```

`IntStream`의 `sum()`은 요소가 없으면 0을 돌려줄 수 있으므로 `int`를 돌려준다. `average()`와 `max()`는 요소가 없으면 답이 없으므로 `OptionalDouble`과 `OptionalInt`를 돌려준다.

---

## 13. collect와 Collector

### 요소를 그릇에 모은다

`collect`는 요소를 컬렉션이나 문자열 같은 그릇에 모으는 최종 연산이다. 어떤 그릇에 어떻게 모을지는 인자로 넘기는 `Collector` 객체가 정한다. 이 객체를 컬렉터라 한다. 준비된 컬렉터는 `Collectors` 클래스의 클래스 메서드가 돌려준다.

| 컬렉터 | 모은 결과 | 왜 |
|:----|:----|:---|
| `Collectors.toList()` | 요소를 담은 `List` | 리스트의 클래스도, 고칠 수 있는지도 정해 두지 않았다 |
| `Collectors.toSet()` | 요소를 담은 `Set` | 같은 요소를 하나로 줄여 모은다 |
| `Collectors.toCollection(supplier)` | `supplier`가 만든 컬렉션 | 그릇의 클래스를 부르는 쪽이 정한다 |
| `Collectors.joining(separator)` | 요소 사이에 `separator`를 넣어 이은 `String` | 요소가 문자열인 스트림을 문자열 하나로 모은다 |
| `Collectors.toMap(keyFn, valueFn)` | 요소마다 키와 값을 꺼내 넣은 `Map` | 요소 하나가 키와 값의 쌍 하나가 된다 |

```java
List<Student> students = Roster.all();
String line = students.stream()
    .map(Student::getName)
    .collect(Collectors.joining(", "));
// line은 "kim, lee, park, choi, jung"
```

리스트로 모으는 세 방법을 견준다. 스트림의 `toList()`가 돌려준 리스트는 고칠 수 없다. `Collectors.toList()`로 모은 리스트는 어느 클래스의 것인지, 고칠 수 있는지가 정해져 있지 않다. 고칠 리스트가 필요하면 `Collectors.toCollection`에 그릇을 만드는 동작을 넘겨서 클래스를 정한다.

```java
List<Integer> fixed = Stream.of(1, 2)
    .toList();
List<Integer> open = Stream.of(1, 2)
    .collect(Collectors.toCollection(
        ArrayList::new));
open.add(3);
// open은 [1, 2, 3]
fixed.add(3);
// 실행하면 예외가 난다
// UnsupportedOperationException
```

### toMap: 키가 겹칠 때

```java
List<Student> students = Roster.all();
Map<String, Integer> scores =
    students.stream()
        .collect(Collectors.toMap(
            Student::getName,
            Student::getScore));
// scores.get("lee")는 92
```

`toMap`의 첫 인자는 요소에서 키를 꺼내는 동작이고 둘째 인자는 값을 꺼내는 동작이다. 이름은 학생마다 다르므로 학생 다섯이 쌍 다섯이 된다. 학년을 키로 삼으면 키가 겹친다.

```java
List<Student> students = Roster.all();
Map<Integer, String> names =
    students.stream()
        .collect(Collectors.toMap(
            Student::getYear,
            Student::getName));
// 실행하면 IllegalStateException이 난다
```

맵의 키 하나에는 값이 하나다. 키가 겹치면 어느 값을 남길지를 `toMap`이 정할 수 없으므로 `IllegalStateException`을 던진다. 겹친 두 값을 하나로 합치는 동작을 셋째 인자로 넘길 수 있다. 그 동작이 돌려준 값이 `null`이 아니면 그 값이 남고, `null`이면 그 키의 쌍이 빠진다.

```java
List<Student> students = Roster.all();
Map<Integer, Integer> totals =
    students.stream()
        .collect(Collectors.toMap(
            Student::getYear,
            Student::getScore,
            Integer::sum));
// totals.get(1)은 218
// totals.get(2)는 152
```

`Integer.sum(a, b)`는 두 `int`를 더하는 클래스 메서드다. 학년이 같은 학생이 나올 때마다 앞서 들어 있던 값과 새 값을 `Integer::sum`으로 합친다. 1학년 세 학생의 점수 85, 78, 55가 더해져 218이 되었다.

### groupingBy: 키가 같은 요소끼리 묶는다

```text
┌─────── 학년으로 묶는다 ────────┐
│ 키 1  ▶  kim, park, jung       │
│ 키 2  ▶  lee, choi             │
└────────────────────────────────┘
```

```java
List<Student> students = Roster.all();
Map<Integer, List<Student>> byYear =
    students.stream()
        .collect(Collectors.groupingBy(
            Student::getYear));
// byYear.get(1).size()는 3
// byYear.get(2).size()는 2
```

`groupingBy(f)`는 요소마다 `f`로 키를 꺼내고, 키가 같은 요소들을 리스트 하나에 모은다. 결과는 키에서 리스트를 찾는 맵이다. 맵에는 요소가 하나라도 있는 키만 들어 있다.

`groupingBy`의 둘째 인자로 컬렉터를 넘기면 묶음마다 요소를 리스트에 모으는 대신 그 컬렉터로 모은다.

```java
List<Student> students = Roster.all();
Map<Integer, Long> counts =
    students.stream()
        .collect(Collectors.groupingBy(
            Student::getYear,
            Collectors.counting()));
// counts.get(1)은 3
Map<Integer, List<String>> names =
    students.stream()
        .collect(Collectors.groupingBy(
            Student::getYear,
            Collectors.mapping(
                Student::getName,
                Collectors.toList())));
// names.get(1)은 [kim, park, jung]
// names.get(2)는 [lee, choi]
```

| 묶음 안에서 쓰는 컬렉터 | 묶음마다 얻는 값 | 왜 |
|:----|:----|:---|
| `Collectors.counting()` | 요소의 수 | 묶음의 크기만 필요할 때 리스트를 만들지 않는다 |
| `Collectors.summingInt(f)` | `f`가 꺼낸 `int` 값의 합 | 묶음마다 합을 낸다 |
| `Collectors.averagingInt(f)` | `f`가 꺼낸 `int` 값의 평균 | 묶음마다 평균을 낸다 |
| `Collectors.mapping(f, c)` | 요소를 `f`로 바꾼 것을 컬렉터 `c`로 모은 값 | 묶음 안에서 요소를 바꾼 뒤에 모은다 |

### partitioningBy: 조건으로 둘로 나눈다

```java
List<Student> students = Roster.all();
Map<Boolean, List<String>> parts =
    students.stream().collect(
        Collectors.partitioningBy(
            s -> s.getScore() >= 60,
            Collectors.mapping(
                Student::getName,
                Collectors.toList())));
// parts.get(true).size()는 4
// parts.get(false)는 [jung]
Map<Boolean, List<Student>> none =
    students.stream().collect(
        Collectors.partitioningBy(
            s -> s.getScore() > 100));
// none.get(true).isEmpty()는 true
```

`partitioningBy(p)`는 요소를 `p`가 참인 것과 거짓인 것으로 나눈다. 결과는 키가 `true`와 `false`인 맵이다. `groupingBy`의 결과와 달리 두 키가 모두 맵에 들어 있다. 100점을 넘는 학생이 없어도 `none.get(true)`는 `null`이 아니라 빈 리스트다.

### 모으는 일을 이루는 동작

모으는 일은 세 동작으로 이루어진다. 빈 그릇을 만드는 동작, 그릇에 요소 하나를 넣는 동작, 두 그릇을 하나로 합치는 동작이다. `collect`에는 이 세 동작을 직접 받는 꼴이 있다.

```java
ArrayList<String> list =
    Stream.of("a", "b", "c").collect(
        ArrayList::new,
        ArrayList::add,
        ArrayList::addAll);
// list는 [a, b, c]
```

| 인자 | 하는 일 | 이 예에서 | 왜 |
|:----|:----|:----|:---|
| 첫째 | 빈 그릇을 하나 만들어 돌려준다 | `ArrayList::new` | 그릇이 아니라 그릇을 만드는 동작을 받는다. 요소를 묶음으로 나누어 모으면 묶음마다 그릇이 하나씩 필요하다 |
| 둘째 | 그릇에 요소 하나를 넣는다 | `ArrayList::add` | 요소가 닿을 때마다 불린다 |
| 셋째 | 둘째 그릇의 내용을 첫째 그릇에 넣는다 | `ArrayList::addAll` | 묶음마다 채운 그릇들을 하나로 합친다 |

빈 리스트 하나를 넘기지 않고 `ArrayList::new`를 넘기는 것은 7절에서 본 값과 동작의 구별과 같다. 그릇을 언제 몇 개 만들지는 받은 쪽이 정한다. 둘째 원리다.

컬렉터는 이런 동작들을 묶어 놓은 객체다. 그릇을 만드는 동작, 요소를 넣는 동작, 두 그릇을 합쳐 그릇 하나를 돌려주는 동작, 다 모은 그릇을 결과로 바꾸는 동작이 들어 있다. `Collectors.joining`이 돌려준 컬렉터는 모으는 동안 쓴 그릇을 마지막에 `String`으로 바꾼다. 그릇이 곧 결과인 컬렉터에서는 마지막 동작이 그릇을 그대로 돌려준다.

`reduce`와 `collect`는 요소를 하나로 합친다는 점이 같고 합치는 방식이 다르다.

| 연산 | 합치는 방식 | 맞는 결과 | 왜 |
|:----|:----|:----|:---|
| `reduce` | 값 둘을 합친 결과를 돌려준다 | 수처럼 바뀌지 않는 값 | 돌려받은 값을 다음 합치기에 쓴다 |
| `collect` | 그릇 하나를 고쳐 가며 채운다 | 컬렉션처럼 채워 가는 그릇 | 요소마다 새 컬렉션을 만들지 않는다 |

---

## 14. 병렬 스트림: 넘긴 동작이 지켜야 할 것

### 나누고, 처리하고, 합친다

스트림의 파이프라인은 순차로 실행될 수도 있고 병렬로 실행될 수도 있다. 병렬 실행에서는 스트림이 요소를 묶음으로 나누어 여러 스레드가 처리할 수 있게 하고, 묶음마다 나온 결과를 합친다. 컬렉션의 `parallelStream()`을 부르거나 스트림에 `parallel()`을 붙여서 병렬 실행을 요청한다. `sequential()`을 붙이면 순차 실행으로 돌아간다. 병렬로 실행되는 스트림을 병렬 스트림이라 하고, 순차로 실행되는 스트림을 순차 스트림이라 한다.

```text
┌───── 나누어 더하고 합친다 ─────┐
│ 요소      1 2 3 4    5 6 7 8   │
│ 묶음      [1 2 3 4]  [5 6 7 8] │
│ 묶음의 합 10         26        │
│ 합친 결과       36             │
└────────────────────────────────┘
```

```java
int sum = IntStream.rangeClosed(1, 8)
    .parallel()
    .sum();
// sum은 36
```

정수의 합처럼 답이 하나로 정해지는 계산은 순차 스트림에서와 같은 결과를 낸다. 달라지는 것은 넘긴 동작이 불리는 차례와 그것을 부르는 스레드다. 요소를 몇 묶음으로 나누는지, 어느 스레드가 어느 묶음을 맡는지는 스트림이 정한다. 둘째 원리다. 그림의 두 묶음은 나누는 한 가지 모양일 뿐이다.

### 넘긴 동작의 조건

스트림에 넘기는 동작에는 조건이 있다. 순차 스트림에서도 지켜야 하는 조건이다. 첫째 조건은 스트림에 넘기는 모든 동작이 지킬 것이다. 둘째 조건은 `filter`의 조건이나 `map`의 규칙처럼 받은 값으로 답을 내는 동작이 지킬 것이다.

| 조건 | 뜻 | 왜 |
|:----|:----|:---|
| 원본을 고치지 않는다 | 파이프라인이 실행되는 동안 동작이 원본의 요소를 넣거나 빼거나 바꾸지 않는다 | 스트림이 원본에서 요소를 꺼내는 중이다. 그 사이에 원본이 바뀌면 예외가 나거나 결과가 틀릴 수 있다 |
| 바뀌는 상태에 기대지 않는다 | 동작의 답이 파이프라인이 실행되는 동안 바뀔 수 있는 상태에 달려 있지 않다 | 동작이 불리는 차례를 스트림이 정하므로, 앞서 불린 것에 따라 답이 달라지면 결과가 정해지지 않는다 |

바깥의 값이라도 파이프라인이 실행되는 동안 바뀌지 않는 것은 동작이 읽어도 된다. 기준 점수를 담은 지역 변수를 본문에서 읽는 것이 그런 예다.

동작이 바깥의 변수나 컬렉션을 고치는 것은 그 자체로 막혀 있지 않다. 그러나 병렬 스트림에서는 여러 스레드가 같은 동작을 동시에 부를 수 있으므로, 바깥의 것을 고치는 동작은 여러 스레드가 그것을 함께 고치게 만든다.

```java
class Unsafe {
  static List<Integer> gather() {
    List<Integer> out =
        new ArrayList<>();
    IntStream.range(0, 1000)
        .parallel()
        .forEach(n -> out.add(n));
    return out;
  }
}
```

`forEach`에 넘긴 동작이 여러 스레드에서 동시에 불릴 수 있고, 모두 같은 `ArrayList`에 `add`를 한다. `ArrayList`는 여러 스레드가 함께 고쳐도 되게 만든 클래스가 아니다. 그래서 요소가 빠질 수 있고 예외가 날 수 있다. 예외 없이 끝나도 수들이 어떤 차례로 들어 있을지는 정해져 있지 않다. 4절에서 컴파일러가 막지 않는다고 한 것이 이런 코드다.

```java
List<Integer> out =
    IntStream.range(0, 1000)
        .parallel()
        .boxed()
        .toList();
// out.size()는 1000
// out.get(0)은 0
// out.get(999)는 999
```

모으는 일을 `toList()`에 맡기면 넘긴 동작이 바깥의 `ArrayList` 하나를 여러 스레드에서 고치도록 적을 필요가 없다. 13절의 컬렉터로 모을 때에는 스트림이 묶음마다 따로 그릇을 채운 뒤에 그릇들을 합칠 수 있다. 컬렉터에 그릇을 만드는 동작과 그릇을 합치는 동작이 들어 있는 것은 이 때문이다. `reduce`의 시작하는 값이 항등원이어야 하고 합치는 동작이 결합 법칙을 지켜야 하는 것도 스트림이 묶음마다 따로 합친 다음에 그 결과끼리 합칠 수 있기 때문이다.

### 결과의 차례와 동작이 불리는 차례

위의 `out`에는 수가 0부터 999까지 차례대로 들어 있다. 스트림에 요소의 차례가 있으면 병렬 스트림에서도 `toList()`와 `collect(Collectors.toList())`의 결과는 그 차례를 따른다. `sorted()`를 거쳤다면 정렬된 차례다. `Collectors.toSet()`처럼 결과가 요소의 차례를 따른다는 약속이 없는 컬렉터도 있다. 넘긴 동작이 불리는 차례는 결과의 차례와 다른 문제다.

| 연산 | 병렬 스트림에서 하는 일 | 왜 |
|:----|:----|:---|
| `toList()`, `collect(Collectors.toList())` | 요소의 차례를 따른 결과를 낸다 | 결과의 차례는 요소의 차례로 정해져 있고, 동작이 불린 차례와 상관없다 |
| `forEach(action)` | 요소의 차례를 따른다는 약속 없이 `action`을 부른다 | 앞 요소에 대한 동작이 끝나기를 기다릴 필요가 없다 |
| `forEachOrdered(action)` | 요소의 차례대로 한 번에 하나씩 `action`을 부른다 | 앞 요소에 대한 동작이 끝나야 다음 요소에 대한 동작을 시작한다 |
| `findFirst()` | 차례로 첫째인 요소를 준다 | 첫째인지 알려면 앞쪽 묶음의 결과가 필요하다 |
| `findAny()` | 요소 가운데 아무것이나 하나를 준다 | 앞쪽에 다른 요소가 있는지 확인할 필요가 없다 |

### 나누는 데에도 일이 든다

요소를 나누고, 스레드에 맡기고, 결과를 합치는 데에도 일이 든다. 요소가 적거나 요소 하나에 할 일이 가벼우면 나누는 일이 더 클 수 있다. 원본에 따라 나누기 쉬운 정도도 다르다. 배열, `ArrayList`, 수의 범위는 가운데에서 바로 자를 수 있다. `Stream.iterate`는 앞 요소가 있어야 다음 요소가 나오므로 가운데에서 자르지 못한다. 병렬 실행이 순차 실행보다 빠른지는 요소의 수와 동작과 원본에 달려 있다.

---

## 15. 실행을 따라가기

8절의 `Student`와 `Roster`를 쓰는 프로그램이다.

```java
// Report.java
import java.util.*;
import java.util.function.*;
import java.util.stream.*;

public class Report {
  static List<String> names(
      List<Student> all,
      Predicate<Student> rule) {
    return all.stream()
        .filter(rule)
        .map(Student::getName)
        .toList();
  }

  static Map<Integer, Double> average(
      List<Student> all) {
    return all.stream().collect(
        Collectors.groupingBy(
            Student::getYear,
            Collectors.averagingInt(
                Student::getScore)));
  }

  public static void main(
      String[] args) {
    List<Student> all = Roster.all();
    int base = 80;
    List<String> high = names(all,
        s -> s.getScore() >= base);
    Map<Integer, Double> mean =
        average(all);
    String best = all.stream()
        .max(Comparator.comparingInt(
            Student::getScore))
        .map(Student::getName)
        .orElse("-");
    System.out.println(high);
    System.out.println(mean.get(2));
    System.out.println(best);
  }
}
```

| 차례 | 일어나는 일 | 왜 |
|:----|:----|:---|
| 1 | `s -> s.getScore() >= base`가 계산되어 `Predicate<Student>`를 구현한 객체가 나온다. 본문은 실행되지 않는다 | `names`의 둘째 매개변수 타입이 목표 타입이다. 객체는 `base`의 값 80을 가져간다 |
| 2 | `names` 안에서 `filter(rule)`과 `map(...)`이 불린다. 학생은 한 명도 읽히지 않는다 | 중간 연산은 연산을 이은 스트림을 돌려줄 뿐이다 |
| 3 | `toList()`가 실행되어 학생들이 `rule`과 `map`의 동작을 지난다. `rule`의 본문이 실행되는 것은 이때다 | 원본을 읽는 것은 최종 연산이 실행될 때다. 동작을 언제 부를지는 스트림이 정한다 |
| 4 | `high`는 `[kim, lee]`가 된다 | 80점 이상인 학생은 85점인 `kim`과 92점인 `lee`다 |
| 5 | `average(all)`이 `all`에서 스트림을 새로 얻어 학년으로 묶고 묶음마다 점수의 평균을 낸다 | 앞의 스트림은 다시 쓰지 못한다. 원본 `all`은 그대로다 |
| 6 | `mean`에는 키 2에 값 76.0이 들어 있다 | 2학년은 92점과 60점 두 명이다 |
| 7 | `max`가 점수가 가장 높은 학생을 담은 `Optional<Student>`를 돌려준다 | 학생이 없으면 가장 높은 학생도 없으므로 `Optional`이다 |
| 8 | `Optional`의 `map`이 학생을 이름으로 바꾸고, `orElse("-")`가 값을 꺼낸다. `best`는 `"lee"`다 | 값이 있으므로 `"-"`는 쓰이지 않는다 |

`names`는 어떤 학생을 고를지를 모른다. 고르는 조건은 `main`이 람다식으로 적어 넘겼고, `names`는 그것을 `filter`에 다시 넘겼다. 조건이 바뀌어도 `names`는 고치지 않는다. 람다식의 본문은 `main`에 적혀 있지만 실행되는 곳은 `toList()`의 안이고, 그때에도 `base`의 값 80을 쓴다.

---

## 핵심 정리

| 개념 | 내용 | 왜 |
|:----|:----|:---|
| 람다식 | 매개변수와 본문만 적은 식이다. 값은 함수형 인터페이스를 구현한 객체의 참조다 | 동작을 넘기려면 그 동작을 메서드로 가진 객체가 필요하다. 나머지는 놓인 자리에서 알 수 있다 |
| 함수형 인터페이스 | 구현해야 할 추상 메서드가 하나인 인터페이스다 | 메서드의 이름을 적지 않아도 본문이 어느 메서드의 것인지 정해진다 |
| 목표 타입 | 람다식이 놓인 자리가 요구하는 타입이다. 이것이 람다식이 구현할 인터페이스를 정한다 | 람다식에는 인터페이스의 이름이 없다 |
| 본문의 `this` | 람다식이 적힌 자리의 `this`다 | 본문은 새 클래스의 본문이 아니다 |
| 바깥의 지역 변수 | 본문은 `final`이거나 사실상 `final`인 지역 변수와 매개변수만 쓴다. 객체가 그 값을 가져가는 것을 캡처라 한다 | 본문은 나중에 불릴 수 있고, 객체는 변수가 아니라 변수의 값을 가져간다 |
| 표준 함수형 인터페이스 | `Supplier`, `Consumer`, `Function`, `Predicate`와 인자가 둘인 것, 기본형을 주고받는 것이 있다 | 받는 것과 돌려주는 것의 모양마다 인터페이스를 새로 선언하지 않는다 |
| 메서드 참조 | `::`로 이미 있는 메서드나 생성자를 부르는 동작을 나타낸다 | 매개변수와 본문을 적지 않고도 어느 메서드를 부르는 동작인지가 드러난다 |
| 값과 동작 | 인자의 식은 메서드를 부르기 전에 계산된다. 넘긴 동작은 받은 쪽이 부를 때 실행된다 | 쓰일 때에만 계산할 것은 동작으로 넘긴다 |
| 스트림 파이프라인 | 원본, 중간 연산들, 최종 연산 하나로 이루어진다 | 스트림은 요소를 담지 않고 원본의 요소가 연산을 지나가게 한다 |
| 지연 | 중간 연산은 연산을 이을 뿐이고, 원본을 읽는 것은 최종 연산이 실행될 때다 | 결과가 필요해져야 결과를 내는 데 필요한 일을 한다 |
| 쇼트서킷 | 요소를 모두 읽지 않고도 뒤로 보낼 요소나 최종 결과를 정할 수 있는 연산이 있다 | 결과가 정해지면 남은 요소를 읽을 필요가 없으므로 끝이 없는 원본도 쓸 수 있다 |
| 스트림은 한 번만 | 스트림 하나에는 연산을 한 번만 붙인다. 다시 다루려면 원본에서 새로 얻는다 | 스트림은 요소를 담아 둔 그릇이 아니라 한 번의 처리 과정이다 |
| 중간 연산 | `filter`, `map`, `flatMap`, `distinct`, `sorted`, `limit`, `skip`이 스트림을 돌려준다 | 스트림을 돌려주므로 이어 적을 수 있다. 적은 차례대로 요소가 지나간다 |
| `reduce` | 값 둘을 하나로 합치기를 거듭한다. 시작하는 값은 항등원, 합치는 동작은 결합 법칙을 지키는 것이어야 한다 | 어디까지를 먼저 묶어 합칠지는 스트림이 정한다 |
| `Optional` | `null`이 아닌 값을 하나 담았거나 비어 있는 객체다 | 결과가 없을 수 있다는 것을 타입으로 알린다 |
| `orElse`와 `orElseGet` | 앞의 것은 값을 받고 뒤의 것은 값을 만드는 동작을 받는다 | 값은 부르기 전에 계산되고, 동작은 값이 없을 때에만 불린다 |
| `collect` | 컬렉터가 정한 그릇에 요소를 모은다. `groupingBy`는 키가 같은 요소끼리 묶은 맵을 만든다 | 컬렉터는 그릇을 만들고, 요소를 넣고, 그릇을 합치고, 그릇을 결과로 바꾸는 동작을 묶은 것이다 |
| 병렬 스트림 | 요소를 묶음으로 나누어 여러 스레드가 처리할 수 있게 하고 결과를 합친다 | 동작이 불리는 차례와 스레드를 스트림이 정하므로, 원본을 고치거나 함께 쓰는 값의 변화에 기대는 동작을 넘기면 결과가 정해지지 않는다 |

{{< callout type="info" >}}
**용어 정리**

- **람다식**: 매개변수와 본문을 `->`로 이어 적은 식. 값은 함수형 인터페이스를 구현한 객체의 참조다
- **함수형 인터페이스**: 구현해야 할 추상 메서드가 하나인 인터페이스
- **`@FunctionalInterface`**: 인터페이스가 함수형 인터페이스인지를 컴파일러가 확인하게 하는 애너테이션
- **목표 타입**: 식이 놓인 자리가 요구하는 타입
- **사실상 `final`인 변수**: `final`을 적지 않았지만 값을 한 번 넣고 다시 넣지 않는 지역 변수나 매개변수
- **캡처**: 람다식의 값인 객체가 본문이 쓰는 바깥 지역 변수의 값을 가져가는 것
- **`Supplier`, `Consumer`, `Function`, `Predicate`**: 값을 내주는 동작, 값을 받아 쓰는 동작, 값을 바꾸는 동작, 조건을 답하는 동작을 나타내는 표준 함수형 인터페이스
- **메서드 참조**: `::`로 이미 있는 메서드를 부르거나 생성자로 객체를 만드는 동작을 나타낸 식
- **스트림**: 원본의 요소가 연산들을 지나가게 하는 통로. 요소를 담아 두지 않는다
- **원본**: 스트림에 요소를 내주는 컬렉션, 배열, 수의 범위, 요소를 만드는 규칙
- **스트림 파이프라인**: 원본, 중간 연산들, 최종 연산을 이어 놓은 것
- **중간 연산**: 요소에 할 일을 잇고 스트림을 돌려주는 연산
- **최종 연산**: 결과를 내는 연산. 원본을 읽는 일은 이 연산이 실행될 때 시작된다
- **지연**: 연산을 부른 때가 아니라 결과가 필요해진 때에 일을 하는 것
- **쇼트서킷**: 요소를 모두 읽지 않고도 뒤로 보낼 요소나 최종 결과를 정할 수 있다는 연산의 성질
- **요소의 차례**: 스트림의 요소에 정해진 차례. 원본이나 `sorted()`가 정하고, 넘긴 동작이 불리는 차례와는 다르다
- **기본형 스트림**: `int`, `long`, `double` 값을 박싱하지 않고 흘려보내는 `IntStream`, `LongStream`, `DoubleStream`
- **`reduce`**: 값 둘을 하나로 합치는 동작을 거듭 적용해 값 하나를 내는 최종 연산
- **항등원**: 어떤 값과 합쳐도 그 값이 그대로 나오는 값
- **결합 법칙**: 요소의 차례를 그대로 두고 묶는 방법을 바꾸어도 결과가 같다는 성질
- **`Optional`**: `null`이 아닌 값을 하나 담았거나 비어 있는 객체
- **컬렉터**: 요소를 그릇에 모으는 방법을 담은 `Collector` 객체
- **병렬 스트림**: 병렬로 실행되는 스트림. 요소를 묶음으로 나누어 여러 스레드가 처리할 수 있게 하고 결과를 합친다
- **순차 스트림**: 순차로 실행되는 스트림
{{< /callout >}}
