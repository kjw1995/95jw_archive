---
title: "Chapter 04. 조건문과 반복문"
date: 2025-12-30
weight: 4
---

프로그램은 위에서 아래로 한 문장씩 실행되는 것이 기본이다. 그 흐름을 갈라놓거나(조건문) 되돌리는(반복문) 문장이 제어문이다. 자바의 제어문은 C에서 거의 그대로 물려받았지만, 몇 가지 방향으로 손을 봤다. 원리는 셋이다. 첫째, **제어문은 문장 하나를 거느리고, 블록이 여러 문장을 하나로 묶는다.** `if` 뒤의 둘째 줄이 조건과 무관하게 실행되는 것, `else if`가 새 문법이 아니라 `else` 뒤의 `if`인 것, `do-while` 끝에 세미콜론이 붙는 것이 전부 이 문장 단위에서 나온다. 둘째, **사람이 자주 하는 실수를 컴파일러가 잡게 했다.** 조건식에 `boolean`(과 언박싱되는 `Boolean`)만 허용해 정수 `x`의 `if (x = 0)`을 막고, `goto`를 없애고 레이블 `break`·`continue`만 남기고, 화살표 `case`로 흘러내림을 없애고 `switch` 표현식에서는 모든 경우를 다뤘는지 검사한다. 향상된 `for`가 반복문을 컴파일러가 대신 써 주는 것도 같은 방향이다. 셋째, **같은 일을 하는 문법이 여럿일 때 고르는 기준은 성능이 아니라 의도다.** `switch`는 "값 하나로 갈라진다"를, `for`는 "몇 번 돈다"를, `while`은 "무엇이 참인 동안"을, `do-while`은 "한 번은 한다"를 첫 줄에서 말한다. 조기 반환과 이름 붙은 조건, 타입으로 가르는 `switch` 대신 다형성도 같은 기준이다. 이 장은 각 문법이 왜 그렇게 생겼는지와 그래도 남아 있는 함정을 본다.

---

## 1. 조건문

이 장의 코드 조각은 흐름을 보이려고 변수 선언과 예외 처리를 줄였다. `score`, `day` 같은 변수와 `Order`, `User` 같은 타입은 앞뒤 문맥에 있다고 보면 된다.

### 1.1 if: 조건은 반드시 boolean이다

```java
if (조건식) {
    // 조건식이 true일 때 실행
}
```

```java
int num = 1;
if (num) { }        // 컴파일 오류
if (num != 0) { }   // 자바는 이렇게
```

| 조건식 | C | Java | 왜 |
|:-----|:--|:-----|:---|
| `if (num)` | 0이 아니면 참 | 컴파일 오류 | 조건식은 `boolean`(또는 `Boolean`)만 받는다 |
| `if (x = 0)` (`x`는 `int`) | 대입 결과 0이 거짓. 조용히 넘어간다 | 컴파일 오류 | 대입의 결과는 `int`라 조건식에 올 수 없다 |
| `if (x == 0)` | 비교 | 비교 | 비교 연산자의 결과가 `boolean`이다 |

둘째 원리다. C에서는 0이 아닌 값이면 참이라 `if (num)`이 된다. 자바가 이를 막은 이유는 C의 유명한 버그 때문이다. `if (x == 0)`을 `if (x = 0)`으로 잘못 쓰면 C에서는 대입의 결과 0이 거짓으로 평가되어 조용히 넘어간다. 자바에서는 `x = 0`의 결과가 `int`라 조건식에 올 수 없으니 컴파일이 실패한다. `javac`의 메시지는 "int cannot be converted to boolean"이다. 다만 컴파일러가 모든 오타를 잡지는 못한다. `boolean flag`라면 `if (flag = true)`의 결과도 `boolean`이라 컴파일되고, 언제나 참이 된다. 조건식에는 언박싱되는 `Boolean`도 올 수 있는데, 그 값이 `null`이면 `NullPointerException`이다.

```java
if (score >= 90)
    System.out.println("A등급입니다.");
    System.out.println("장학금 대상자");
    // 조건과 무관하게 항상 실행된다
```

첫째 원리다. `if`는 바로 뒤의 문장 하나만 거느린다. 들여쓰기는 사람 눈을 위한 것이지 문법이 아니라서, 두 번째 줄은 `if`와 아무 관계가 없다. 여러 문장을 조건에 묶으려면 중괄호 블록으로 하나의 문장으로 만들어야 한다. 2014년 애플의 "goto fail" 버그가 정확히 이 모양이었다. 중괄호 없는 `if` 아래에 `goto fail;`이 두 번 적혀, 들여쓰기와 달리 두 번째 줄은 `if`에 속하지 않았고 언제나 실행됐다. 그 바람에 서버 키 교환의 서명 검증을 건너뛰었다. 한 줄이어도 블록을 쓰는 것이 관례인 이유다.

```java
if (score >= 90) {
    System.out.println("A등급입니다.");
    System.out.println("장학금 대상자");
}   // 블록 뒤에 세미콜론은 필요 없다
```

### 1.2 if-else와 else if

```java
String passOrFail(int score) {
    if (score >= 60) {
        return "합격";
    } else {
        return "불합격";
    }
}

String passOrFail2(int score) {
    // 값 하나를 고르면 조건 연산자
    return score >= 60
        ? "합격" : "불합격";
}
```

```java
char grade(int score) {
    if (score >= 90) return 'A';
    else if (score >= 80) return 'B';
    else if (score >= 70) return 'C';
    else if (score >= 60) return 'D';
    else return 'F';
}
```

| 형태 | 언제 | 왜 |
|:-----|:-----|:---|
| `if-else` | 두 갈래로 다른 일을 할 때 | 문장이 갈라진다 |
| 조건 연산자 `? :` | 두 값 중 하나를 고를 때 | 값을 돌려주는 식이라 대입의 오른쪽에 바로 온다 (셋째 원리) |
| `else if` 사슬 | 조건이 여럿이고 먼저 맞는 하나를 고를 때 | 처음 참이 된 곳에서 끝나니 나머지는 검사하지 않는다 |

`else if`는 새로운 문법이 아니라 `else` 뒤에 `if`문이 온 것이다. 첫째 원리대로 `else`가 거느리는 문장 하나가 또 다른 `if`문인 것이다. 그래서 조건은 위에서부터 차례로 검사되고 처음 참이 된 곳에서 끝난다. 이 순서 때문에 범위가 겹치는 조건은 우선할 것(대개 좁은 것)을 먼저 써야 한다. 마지막 `else`를 생략하면 모든 조건이 거짓일 때 아무것도 실행하지 않는다. 같은 원리로, 중괄호 없이 `if`를 중첩하면 `else`는 들여쓰기와 상관없이 가장 가까운 `if`에 붙는다. 바깥 `if`에 붙이려면 안쪽 `if`를 블록으로 감싼다.

```java
if (score >= 60) {
    grade = 'D';
} else if (score >= 90) {
    // 90 이상도 위에서 걸렸다. 못 온다
    grade = 'A';
}
```

### 1.3 중첩보다 조기 반환

```java
// 중첩: 조건 셋만 돼도 읽기 어렵다
void processOrderNested(Order order) {
    if (order != null) {
        if (order.isValid()) {
            if (order.hasStock()) {
                order.process();
            }
        }
    }
}

// 조기 반환: 안 되는 경우부터 내보낸다
void processOrder(Order order) {
    if (order == null) return;
    if (!order.isValid()) return;
    if (!order.hasStock()) return;

    order.process();
}
```

| 모양 | 읽는 비용 | 왜 |
|:-----|:-------|:---|
| 중첩 `if` | 바깥 조건을 머릿속에 쌓은 채 안으로 들어간다 | 조건이 셋이면 세 겹을 기억해야 한다 |
| 조기 반환 | 한 줄씩 읽고 잊어도 된다 | 한 줄을 지나면 그 경우는 이미 걸러져 있고, 본래의 처리가 들여쓰기 없이 맨 아래 놓인다 |

셋째 원리다. 두 코드는 같은 일을 하지만 읽는 비용이 다르다. 중첩된 `if`를 읽으려면 바깥 조건을 머릿속에 쌓아 둔 채 안으로 들어가야 한다. 조기 반환은 한 줄을 지나면 그 경우가 이미 걸러져 있다. 뒤의 줄은 앞의 검사를 통과한 상태에서 실행되므로 `order.isValid()`를 부를 때 `order`가 `null`일 걱정이 없다. "주문이 없으면 끝", "유효하지 않으면 끝"을 한 줄씩 읽고 잊어도 된다. 본래의 처리가 들여쓰기 없이 맨 아래에 놓이는 것도 장점이다.

### 1.4 switch: 값을 보고 점프한다

```java
switch (조건식) {
    case 값1:
        // 값1과 같을 때
        break;
    case 값2:
        // 값2와 같을 때
        break;
    default:
        // 어느 case와도 같지 않을 때
}
```

```text
switch (x)      x == 값2 라면
  case 값1: A
  case 값2: B  ◀── 여기로 점프
  case 값3: C      break가 없으면
  default:  D      C, D까지 실행
```

`if-else if`는 조건을 하나씩 검사하지만 `switch`는 조건식을 한 번 계산하고 그 값에 맞는 `case`에서 실행을 시작한다. `case` 값이 컴파일 때 정해진 상수라서, 컴파일러는 값마다 뛸 곳을 미리 표로 만들어 둘 수 있다(점프 테이블). 아래 제약들은 언어가 정한 규칙이지만, "값을 보고 미리 정해 둔 곳으로 뛴다"는 이 그림으로 보면 이유가 보인다.

| 제약 | 왜 |
|:-----|:---|
| 조건식의 기본형은 `byte`, `short`, `char`, `int`, 참조형은 그 래퍼와 `String`, `enum` (Java 21부터는 패턴으로 모든 참조형) | 상수와 같은지 비교해 가를 수 있는 타입이다. `long`, 실수, `boolean`은 안 된다 |
| `case` 값은 상수만. 변수는 안 된다 | 언어 규칙이다. 값이 컴파일 때 정해져야 중복을 검사하고 뛸 곳을 미리 정할 수 있다. `final`이어도 실행 중에 정해지는 값이면 상수가 아니다. `javac`의 메시지는 "constant expression required" |
| `case` 값은 서로 달라야 한다 | 같은 값이 둘이면 어디로 뛸지 정할 수 없다. "duplicate case label" |
| `case` 값은 조건식 타입에 넣을 수 있어야 한다 | `byte` 조건식에 `case 1`은 되지만 `case 300`은 안 된다 |

```java
int choice = readChoice();
final int OPTION_A = 1;
int variable = 2;

switch (choice) {
    case 1: break;
    case OPTION_A: break;
    // 컴파일 오류. 값 1과 겹친다
    case variable: break;
    // 컴파일 오류. 변수는 상수가 아니다
}
```

| 조건식의 타입 | 키를 만드는 법 | 왜 |
|:----------|:----------|:---|
| 정수, `char` | 값 그대로 | 이미 정수다 |
| `String` | `hashCode()`로 뛰고 `equals()`로 확인 (`javac`의 방식) | 문자열은 정수가 아니라서 컴파일러가 해시로 바꾼다. 상수여야 해시를 미리 계산한다 |
| `enum` | 순서 값. 단, 컴파일러가 대응표를 따로 둔다 (`javac`의 방식) | 상수의 순서가 바뀌어도 옛 클래스 파일이 깨지지 않게 |

문자열 `case`는 내용으로 비교한다. `javac`는 이것을 트릭으로 구현한다. `switch (s)`는 `switch (s.hashCode())`로 바뀌고, 해시가 같은 `case`에서 `equals()`로 다시 확인한다. 상수여야 컴파일 시점에 해시를 계산할 수 있다. 조건식이 `null`이면 `NullPointerException`이다. 이것은 트릭의 부작용이 아니라 언어 규칙이다. Java 21부터는 `case null`을 두어 따로 처리할 수 있고, `case null`이 없으면 `default`가 있어도 예외가 난다. `enum`은 순서 값을 키로 쓰며, 상수의 순서가 바뀌어도 깨지지 않도록 컴파일러가 대응표를 따로 만든다.

**fall-through.** 콜론(`:`)으로 쓴 `case`로 뛴 뒤에는 `break`(또는 `return`, `throw`)로 멈출 때까지 아래 `case`와 `default`의 문장까지 계속 실행된다. "어디서 시작할지"만 정하지 "어디서 멈출지"는 정하지 않기 때문이다. C에서 물려받은 이 동작은 `break`를 빠뜨리면 다음 `case`가 딸려 실행되는 버그의 원인이지만, 의도적으로 쓰면 여러 값을 묶을 수 있다. `switch`를 중첩하면 안쪽의 `break`는 안쪽 `switch`만 끝낸다는 점도 함께 기억해 둔다.

```java
switch (month) {
    case 1: case 3: case 5: case 7:
    case 8: case 10: case 12:
        days = 31; break;
    case 4: case 6: case 9: case 11:
        days = 30; break;
    case 2:
        days = isLeapYear ? 29 : 28;
        break;
    default:
        days = -1;
}

switch (userLevel) {
    case 3: grantDelete();
    // 3은 흘러내려 2, 1의 권한도 받는다
    case 2: grantWrite();
    case 1: grantRead(); break;
    default: denyAll();
}
```

### 1.5 switch 표현식과 화살표 case

```java
// 문장 switch: 변수는 밖에, 대입은 안에
String dayType(DayOfWeek day) {
    String type;
    switch (day) {
        case MONDAY: case TUESDAY:
        case WEDNESDAY: case THURSDAY:
        case FRIDAY:
            type = "평일"; break;
        case SATURDAY: case SUNDAY:
            type = "주말"; break;
        default:
            type = "알 수 없음";
    }
    return type;
}

// Java 14의 switch 표현식
String dayType2(DayOfWeek day) {
    return switch (day) {
        case MONDAY, TUESDAY, WEDNESDAY,
             THURSDAY, FRIDAY -> "평일";
        case SATURDAY, SUNDAY -> "주말";
    };
}
```

`switch`를 쓰는 자리의 대부분은 "값에 따라 결과 하나를 정하는" 곳이었다. 그런데 문장 형태의 `switch`는 값을 돌려주지 못해 변수를 밖에 선언하고 `case`마다 대입해야 했고, `break`를 빠뜨리면 조용히 틀렸다. Java 14는 이 두 문제를 각각 푼다. 값을 돌려주는 `switch` 표현식과, 흘러내리지 않는 화살표(`->`) `case`다. 둘째 원리다. 화살표 `case`는 문장 `switch`에도 쓸 수 있고, 거꾸로 표현식에도 콜론 `case`를 쓸 수 있다. 표현식의 콜론 `case`도 다음 `case`로 흘러내리고, 값이 정해지면 `yield`로 그 값을 내며 끝난다. 한 `switch` 안에서는 두 모양 중 하나만 쓴다.

| 특징 | 내용 | 왜 |
|:-----|:-----|:---|
| 값을 돌려준다 | 대입의 오른쪽에 올 수 있다 | 연산자 식처럼 평가하면 값 하나가 된다 |
| `->` 뒤는 흘러내리지 않는다 | `break`가 필요 없다 | 각 `case`가 독립된 결과다. 빠뜨릴 `break`가 없다 |
| 여러 값은 쉼표로 | `case A, B ->` (콜론 `case`에도 쓴다) | fall-through로 묶던 것을 문법으로 |
| 모든 경우를 다뤄야 한다 | 빠진 경우가 없음을 컴파일러가 확인할 수 있어야 한다. `default`를 두거나, `enum` 상수를 전부 쓰거나, 타입 패턴으로 가능한 타입을 다 덮는다 | 값을 돌려줘야 하는데 빠진 경우가 있으면 안 된다. `javac`의 메시지는 "does not cover all possible input values" |
| 블록은 `yield`로 값을 낸다 | `case X -> { ...; yield v; }` | 블록 안에서 `return`으로 메서드를 빠져나갈 수는 없다(컴파일 오류). 예외를 던져 끝낼 수는 있다 |

```java
int numLetters = switch (day) {
    case MONDAY, FRIDAY, SUNDAY -> 6;
    case TUESDAY -> 7;
    case THURSDAY, SATURDAY -> 8;
    case WEDNESDAY -> {
        System.out.println("수요일");
        yield 9;   // 블록은 yield
    }
};
```

{{< callout type="info" >}}
Java 21부터 `switch`는 값의 **타입**으로도 분기한다. `case Integer i when i > 0 ->`처럼 타입과 조건이 모두 맞을 때 고르고, `case null ->`로 `null`도 다룰 수 있다. 타입 패턴 `case`는 앞에 적은 것부터 맞춰 보므로, 가드 없는 `case Number n` 뒤에 `case Integer i`를 두면 앞 패턴이 이미 `Integer`까지 받아 버려 영영 닿지 않는 `case`가 되고, 컴파일 오류다. `instanceof`의 타입 패턴이 `switch`로 넓어진 것이다. `long`, `float`, `double`, `boolean`을 `switch`의 조건식에 쓰는 것은 프리뷰 기능이라 정식 문법으로는 안 된다.
{{< /callout >}}

---

## 2. 반복문

| 반복문 | 언제 | 특징 | 왜 셋인가 |
|:-----|:-----|:-----|:-------|
| `for` | 반복 횟수가 정해져 있을 때 | 초기화, 조건, 증감이 한 줄에 모인다 | "몇 번 돈다"를 첫 줄에서 말한다 |
| `while` | 조건이 유지되는 동안 | 횟수를 모른다 | "무엇이 참인 동안"을 첫 줄에서 말한다 |
| `do-while` | 일단 한 번은 실행해야 할 때 | 본문이 조건보다 먼저 | 검사할 값을 먼저 얻어야 하는 경우가 있다 |

셋째 원리다. 셋은 서로 바꿔 쓸 수 있다. 어느 것을 고르느냐는 성능이 아니라 읽는 사람에게 무엇을 말하고 싶은가의 문제다. `for`는 "몇 번 돈다"를, `while`은 "무엇이 참인 동안 돈다"를 첫 줄에서 말한다.

### 2.1 for

```java
for (초기화; 조건식; 증감식) {
    // 반복할 문장
}
```

```text
1. 초기화 (최초 1회만)
       │
       ▼
2. 조건식 평가
   false면 종료
       │
       ▼
3. 블록 내 문장 수행
       │
       ▼
4. 증감식 실행
       │
       └─→ 2번으로 돌아감
```

```java
for (int i = 0; i < 10; i++) { }
// 0부터 9까지
for (int i = 10; i > 0; i--) { }
// 감소
for (int i = 0; i < 10; i += 2) { }
// 0, 2, 4, 6, 8
for (int i = 0, j = 10;
        i < j; i++, j--) { }
// 변수 둘
for (;;) { }
// 무한 반복. 세 부분 모두 생략 가능
```

| 부분 | 실행 시점 | 왜 |
|:-----|:-------|:---|
| 초기화 | 처음 한 번 | 반복마다 다시 하면 변수가 초기값으로 돌아간다 |
| 조건식 | 매 회차 본문 전 | 거짓이면 본문을 한 번도 안 돌 수 있다 |
| 증감식 | 매 회차 본문 뒤(본문이 끝나거나 `continue`할 때) | 본문이 쓴 값은 이번 회차의 값이어야 한다. `break`나 `return`으로 나가면 실행되지 않는다 |
| 생략 | 셋 다 가능 | 조건식을 비우면 `true`로 정해져 있다 |

초기화가 한 번만 실행되고 증감식이 본문 뒤에 온다는 순서를 알면 나머지는 따라온다. 초기화에서 선언한 변수는 `for`문 안에서만 살아서, 같은 이름 `i`를 다음 `for`문에서 다시 쓸 수 있다. 초기화에는 `int i = 0, j = 10`처럼 같은 타입의 변수 여럿을, 증감식에는 `i++, j--`처럼 식 여럿을 쉼표로 둘 수 있다. 세 부분을 모두 비운 `for (;;)`가 허용되는 이유는 조건식을 생략하면 `true`로 취급한다고 정해져 있기 때문이다.

### 2.2 향상된 for: 인덱스 없이 요소만

```java
int[] numbers = {1, 2, 3, 4, 5};

// 인덱스로 접근
for (int i = 0; i < numbers.length;
        i++) {
    System.out.println(numbers[i]);
}

// 요소를 하나씩 받는다
for (int num : numbers) {
    System.out.println(num);
}

// 컬렉션도 같은 모양
List<String> names = List.of("A", "B");
for (String name : names) { }
```

Java 5의 향상된 `for`는 새로운 반복이 아니라 컴파일러가 대신 써 주는 반복이다. 배열이면 인덱스 반복문으로, 컬렉션처럼 `Iterable`을 구현한 것이면 `Iterator`를 쓰는 반복문으로 바뀐다. 둘째 원리다. 사람이 매번 쓰던 인덱스 변수와 경계 조건을 컴파일러가 쓰니 "하나 모자라거나 하나 넘치는" 실수가 사라진다. 이 사실에서 제약이 나온다.

| 할 수 없는 것 | 왜 |
|:----------|:---|
| 인덱스를 쓸 수 없다 | 컴파일러가 만든 인덱스는 코드에서 보이지 않는다 |
| 요소 변수에 대입해도 원본은 안 바뀐다 | `num`은 요소를 복사한 별도 변수다. 참조형이면 객체 자체는 바꿀 수 있다 |
| 스스로 역순으로 돌 수 없다 | 배열은 인덱스 순서로, 컬렉션은 `Iterator`가 주는 순서로 돈다. 리스트는 Java 21부터 `list.reversed()`를 돌면 역순이다 |
| 돌면서 컬렉션에 요소를 넣거나 빼면 안 된다 | `ArrayList` 같은 컬렉션의 `Iterator`는 변경을 감지하면 `ConcurrentModificationException`을 던진다. 감지는 최선을 다할 뿐이라 예외 없이 요소를 건너뛰고 끝날 때도 있다 |

```java
for (int num : numbers) {
    num = num * 2;   // 복사본만 바뀐다
}
```

마지막 줄의 예외는 실무에서 자주 만난다. 반복 도중에 요소를 지우려면 `Iterator`를 직접 꺼내 그 `remove()`로 지우거나, 반복 대신 `removeIf()`로 한꺼번에 지운다. 순회와 삭제를 같은 통로로 해야 `Iterator`가 자기 위치를 잃지 않는다. 예외가 늘 나지는 않는다는 점이 더 위험하다. 예를 들어 `ArrayList`에서 끝에서 두 번째 요소를 지우면 `Iterator`가 "더 없다"고 판단해 예외 없이 마지막 요소를 건너뛰고 끝난다. 두 삭제 방법 모두 삭제를 지원하는 컬렉션에서만 쓸 수 있다(`List.of()`로 만든 리스트는 바꿀 수 없다).

### 2.3 while

```java
while (조건식) {
    // 조건식이 true인 동안 반복
}
```

```java
// for (int i = 0; i < 10; i++)와 같다
int i = 0;
while (i < 10) {
    System.out.println(i);
    i++;
}

// 횟수를 모를 때 while이 자연스럽다
String line;
while ((line = reader.readLine())
        != null) {
    System.out.println(line);
}
```

| 비교 | `for` | `while` | 왜 |
|:-----|:------|:--------|:---|
| 조건 생략 | `for (;;)`는 무한 반복 | `while ()`은 컴파일 오류 | `for`에만 "비우면 `true`"라는 규칙이 있다 |
| 무한 반복 | `for (;;)` | `while (true)` | 관례는 `while (true)` |
| 증감의 자리 | 증감식 | 본문의 평범한 문장 | 그래서 `continue`가 건너뛴다 (2.5절) |

`for`가 초기화·조건·증감을 한 줄에 모은 것이라면 `while`은 조건만 남긴 것이다. 횟수가 아니라 "파일이 끝날 때까지", "사용자가 종료를 입력할 때까지"처럼 상태로 반복을 말할 때 어울린다. `for (;;)`와 달리 `while ()`은 컴파일 오류다. `for`의 조건은 생략하면 `true`라는 기본값이 있지만 `while`에는 그런 규칙이 없다. 무한 반복은 `while (true)`라고 쓴다.

### 2.4 do-while: 일단 한 번은 실행한다

```text
while:     조건 ─▶ 본문 ─▶ 조건 ─▶ …
do-while:  본문 ─▶ 조건 ─▶ 본문 ─▶ …
           (본문이 최소 한 번)
```

```java
int number;
do {
    System.out.print("1~10 사이: ");
    number = scanner.nextInt();
} while (number < 1 || number > 10);
// 세미콜론이 필요하다
```

입력을 받아 검사하는 코드는 검사할 값을 얻으려면 먼저 한 번 실행해야 한다. `while`로 쓰면 첫 입력을 반복문 밖에서 한 번 더 받거나 조건을 꾸며야 하는데, `do-while`은 "먼저 하고 검사한다"는 순서를 문법으로 드러낸다. 끝의 세미콜론까지가 `do-while`의 문법이다. 왜 그렇게 정했는지는 첫째 원리로 보인다. `while`문의 `while (조건식)` 뒤에는 거느릴 문장이 오지만, `do-while`은 `while (조건식)`에서 문장이 끝나고 뒤에 거느릴 것이 없으니 문장의 끝을 세미콜론으로 적는다.

### 2.5 break와 continue

```java
for (int i = 0; i < numbers.length;
        i++) {
    if (numbers[i] == target) {
        index = i;
        break;   // 찾았으니 그만 본다
    }
}

for (int i = 1; i <= 10; i++) {
    if (i % 2 == 0) continue;
    // 짝수는 이번 회차를 건너뛴다
    System.out.println(i);
    // 1, 3, 5, 7, 9
}
```

| 문장 | 하는 일 | 어디로 가나 | 왜 |
|:-----|:------|:--------|:---|
| `break` | 가장 가까운 반복문(또는 `switch`)을 빠져나간다 | 그 반복문 다음 문장 | 더 볼 필요가 없을 때 |
| `continue` | 이번 회차의 나머지를 건너뛴다 | `for`는 증감식, `while`과 `do-while`은 조건식, 향상된 `for`는 다음 요소 | 다음 회차로 가는 길이 반복문마다 다르다 |

```text
for:   continue ─▶ 증감식 ─▶ 조건식
while: continue ─▶ 조건식 (증감 건너뜀)
```

```java
int i = 0;
while (i < 5) {
    if (i == 2) continue;
    // i++를 건너뛴다. i는 영원히 2
    System.out.println(i);
    i++;
}
```

`break`는 가장 가까운 반복문(또는 `switch`)을 빠져나가고, `continue`는 이번 회차의 나머지를 건너뛰고 다음 회차로 간다. `continue`가 어디로 가는지가 반복문마다 달라서 함정이 생긴다. `for`에서는 `continue`가 증감식을 거쳐 조건식으로 가지만, `while`에는 증감식이라는 자리가 없다. 본문 안에 있는 `i++`는 그냥 문장이라 `continue`가 건너뛴다. `while`에서 `continue`를 쓸 때는 조건식으로 돌아가는 모든 길에서 변수가 나아가는지 본다. 증감을 `continue` 앞에 두거나, 아예 `for`로 바꿔 증감식 자리에 둔다.

### 2.6 레이블: goto 없이 바깥 반복문을 벗어난다

```java
outer:
for (int i = 0; i < 3; i++) {
    for (int j = 0; j < 3; j++) {
        if (i == 1 && j == 1) {
            break outer;
            // outer 전체를 빠져나간다
        }
        System.out.println(i + "," + j);
        // 0,0  0,1  0,2  1,0
    }
}
```

| 수단 | 뛸 수 있는 곳 | 왜 |
|:-----|:----------|:---|
| C의 `goto` | 같은 함수 안 어디든 | 흐름이 옆으로 새서 따라 읽을 수 없다. 자바는 `goto`와 `const`를 예약어로만 남기고 없앴다 |
| `break 이름` | 이름 붙은 바깥 문장(반복문이나 블록)의 다음 | 자기를 감싼 문장으로만 뛴다. 흐름이 바깥으로만 나간다 |
| `continue 이름` | 이름 붙은 바깥 반복문의 다음 회차 | 다음 회차가 있는 반복문에만 쓸 수 있다 |

둘째 원리다. `break`는 가장 가까운 반복문(또는 `switch`)만 벗어난다. 중첩된 반복문을 한 번에 빠져나가려면 C에서는 `goto`를 썼다. 자바는 `goto`를 예약어로만 남겨 두고 문법에서 없앴다. 아무 데로나 뛸 수 있는 `goto`는 흐름을 따라 읽을 수 없게 만들기 때문이다. 대신 문장에 이름(레이블)을 붙이고, `break 이름`으로는 그 문장을 벗어나고 `continue 이름`으로는 그 반복문의 다음 회차로 가게 했다. 뛸 수 있는 곳이 자기를 감싼 문장으로 제한되어 있어, 흐름이 바깥으로 나갈 뿐 옆으로 새지 않는다.

```java
Loop1:
for (int i = 2; i <= 9; i++) {
    for (int j = 1; j <= 9; j++) {
        if (j == 5) {
            break Loop1;
            // 구구단 전체 종료
            // break; 이 단만 4까지
            // continue Loop1; 다음 i
        }
        System.out.println(i + " x " + j
            + " = " + i * j);
    }
}
```

---

## 3. 실전 패턴

| 패턴 | 언제 | 왜 |
|:-----|:-----|:---|
| `while (true)` + `break` | 언제 끝날지 처음에는 모를 때 | 조건을 억지로 앞에 두는 것보다 정직하다 |
| 조건을 식에 담기 | 종료 조건을 말로 할 수 있을 때 | `break`가 흩어지면 종료 조건을 한눈에 못 본다 |
| 바뀌지 않는 값은 바깥으로 | 안쪽 반복이 같은 계산을 반복할 때 | 안쪽 본문은 바깥 × 안쪽 번 실행된다 |
| 조건을 메서드로 | 조건이 길어 "어떻게"만 보일 때 | 이름이 "무엇"을 말한다 |
| 타입 분기 대신 다형성 | `switch`가 종류를 가르고 있을 때 | 종류가 늘면 `switch`들이 함께 는다 |

### 3.1 무한 반복과 탈출 조건

```java
while (true) {   // 서버의 메인 반복
    Request req = server.accept();
    if (req.isShutdown()) break;
    // 종료 조건은 안에서
    process(req);
}

int attempt = 0;   // 재시도
boolean success = false;
while (attempt < max && !success) {
    try {
        doSomething();
        success = true;
    } catch (Exception e) {
        attempt++;
    }
}
```

"언제 끝날지 처음에는 모르는" 반복은 조건을 억지로 앞에 두는 것보다 `while (true)`에 `break`를 두는 편이 정직하다. 다만 `break`가 여러 곳에 흩어지면 종료 조건을 한눈에 볼 수 없으니, 재시도처럼 조건을 말로 표현할 수 있으면 조건식에 담는다.

### 3.2 안쪽 반복문에서 같은 계산을 반복하지 않는다

```java
for (int i = 0; i < 1000; i++) {
    for (int j = 0; j < 1000; j++) {
        int r = expensive(i) + j;
        // i가 같은데 천 번 다시 계산
    }
}

for (int i = 0; i < 1000; i++) {
    int cached = expensive(i);
    // 바깥에서 한 번
    for (int j = 0; j < 1000; j++) {
        int r = cached + j;
    }
}
```

안쪽 반복문의 본문은 바깥 횟수 × 안쪽 횟수만큼 실행된다. 안쪽에서 바뀌지 않는 값은 바깥으로 끌어올린다. 다만 `expensive(i)`가 같은 `i`에 늘 같은 값을 주고, 부르는 위치와 횟수를 바꿔도 동작이 같을 때만 그렇다(부작용이 있거나, 안쪽 반복이 한 번도 안 도는데 호출이 새로 생기면 동작이 달라진다). JIT도 동작이 같다고 증명할 수 있을 때만 계산을 옮기는데, 메서드 호출은 그 증명이 어려워 손대지 못하는 경우가 많다.

### 3.3 조건을 이름 붙은 메서드로

```java
// 조건을 그대로 쓰면
if (user != null && user.isActive()
        && user.hasPermission("admin")
        && !user.isLocked()
        && user.loginAttempts() < 5) { }

// 이름 붙은 메서드로 뽑으면
if (canAccessAdminPanel(user)) { }

// 메서드는 클래스 안에 따로 둔다
boolean canAccessAdminPanel(User user) {
    if (user == null) return false;
    if (!user.isActive()) return false;
    if (!user.hasPermission("admin"))
        return false;
    if (user.isLocked()) return false;
    return user.loginAttempts() < 5;
}
```

조건이 길어지면 무엇을 검사하는지가 아니라 어떻게 검사하는지만 보인다. 메서드 이름이 "무엇"을 말하고, 1.3절의 조기 반환이 "어떻게"를 한 줄씩 풀어 준다. 셋째 원리다.

### 3.4 타입으로 분기하고 있다면 다형성을 떠올린다

```java
double pay(Employee e) {
    return switch (e.type()) {
        case HOURLY ->
            e.hours() * e.hourlyRate();
        case SALARIED ->
            e.monthlySalary();
        case COMMISSION ->
            e.baseSalary()
                + e.sales() * 0.1;
    };
}
```

직원의 종류를 나타내는 값으로 여기저기서 분기한다면, 종류가 늘 때마다 이 `switch`와 비슷한 `switch`들이 코드 곳곳에서 함께 늘어난다. 종류별 계산을 각 클래스의 `pay()`로 옮기면 급여를 계산하는 쪽은 `e.pay()` 한 줄이 되고, 새 종류는 자기 클래스에 자기 계산을 구현할 뿐 그 호출부는 그대로다. 이것이 다형성이고, `switch`가 종류를 나누고 있다면 그 신호로 읽으면 된다. 위 코드가 `enum` 상수를 전부 다뤄 `default` 없이 컴파일되는 것은 1.5절의 규칙이고, 그래서 종류가 하나 늘면 이 `switch`는 다시 컴파일할 때 오류로 알려 준다. 그것이 `switch`로 남겨 둘 때의 최소한의 안전장치다. 다시 컴파일하지 않은 채 새 상수가 들어오면 실행 중에 `MatchException`이 난다.

---

## 4. 성능에 관한 두 가지

| 물음 | 답 | 왜 |
|:-----|:---|:---|
| 조건의 순서 | 지키는 조건을 먼저, 그다음 값싼 조건을 앞에 | `&&`, `\|\|`는 왼쪽에서 정해지면 오른쪽을 보지 않는다 |
| `switch`와 `if-else` | 의도로 고른다 | 실행 비용은 분기 방식, 입력, JIT 최적화에 따라 달라 미리 단정하기 어렵다 |

```java
// null이어도 DB에 먼저 간다
if (dbCheck() && obj != null) { }
// null이면 DB에 가지 않는다
if (obj != null && dbCheck()) { }
```

**조건의 순서.** `&&`는 왼쪽이 거짓이면, `||`는 왼쪽이 참이면 오른쪽을 보지 않는다(단락 평가). 그래서 먼저 뒤 조건을 안전하게 실행할 수 있게 지키는 검사(`obj != null`)를 앞에 둔다. 순서를 바꿔도 결과와 부작용이 같다면, 값싸고 결과를 일찍 정해 줄 가능성이 큰 조건을 앞에 둔다. `&&`라면 거짓이 되기 쉬운 것, `||`라면 참이 되기 쉬운 것이다.

**switch와 if-else.** `case` 값이 촘촘하면 `javac`는 `switch`를 점프 테이블(`tableswitch`)로 만들어 범위만 확인하고 표에서 바로 뛰고, 듬성듬성하면 키와 목적지를 짝지은 정렬된 표(`lookupswitch`)를 쓴다. `if-else if`는 위에서부터 하나씩 비교한다. 그래도 어느 쪽이 빠른지는 입력과 JIT 최적화에 따라 달라 미리 단정하기 어렵다. 고르는 기준은 성능이 아니라 의도다. 값 하나로 갈라지면 `switch`, 서로 다른 조건들이면 `if`다. 셋째 원리의 마지막 적용이다.

---

## 핵심 정리

| 제어문 | 핵심 | 왜 |
|:-----|:-----|:---|
| `if` | 조건은 `boolean`. 블록은 항상 쓴다 | `if (x = 0)` 같은 실수를 컴파일러가 잡는다. 들여쓰기는 문법이 아니다 |
| `else if` | 좁은 조건을 먼저 | `else`가 거느린 `if`다. 위에서부터 검사하고 처음 참에서 끝난다 |
| 조기 반환 | 안 되는 경우를 먼저 내보낸다 | 각 조건을 독립적으로 읽을 수 있다 |
| `switch` | 상수 값으로 시작점을 고른다. 콜론 `case`는 `break`로 멈춘다 | `case` 값이 상수라 뛸 곳을 미리 정할 수 있다. 시작만 정하고 끝은 정하지 않는다 |
| `switch`와 `null` | `case null`이 없으면 조건식이 `null`일 때 NPE | `default`로는 잡히지 않는다. Java 21부터 `case null`로 따로 처리한다 |
| `switch` 표현식 | 값을 돌려준다. 모든 경우 필수. 화살표 `case`는 흘러내리지 않는다 | 대부분의 `switch`는 값 하나를 정하는 데 쓰였다 |
| `for` | 횟수 반복. `for (;;)`는 무한 | 조건 생략 시 `true`가 기본값 |
| 향상된 `for` | 요소만. 인덱스 없음. 돌며 지우려면 `Iterator`를 직접 꺼내 `remove()`, 또는 `removeIf()` | 컴파일러가 인덱스 또는 `Iterator` 반복으로 바꾼다 |
| `while`, `do-while` | 조건 반복. `do`는 최소 한 번 | 검사할 값을 먼저 얻어야 하는 경우가 있다. 끝의 세미콜론은 문장의 끝 |
| `continue` | `while`에서는 증감이 건너뛰어지지 않게 | `while`에는 증감식 자리가 없다 |
| 레이블 | `break 이름`으로 바깥 문장 탈출 | `goto`를 없애고 감싼 문장으로만 뛰게 했다 |
| 고르는 기준 | 성능이 아니라 의도 | 값 하나면 `switch`, 횟수면 `for`, 상태면 `while`, 종류면 다형성 |

{{< callout type="info" >}}
**용어 정리**
- **제어문**: 위에서 아래로의 흐름을 가르거나(조건문) 되돌리는(반복문) 문장
- **블록**: 중괄호로 여러 문장을 하나의 문장으로 묶은 것. 제어문이 거느리는 단위
- **조기 반환 (guard clause)**: 안 되는 경우를 먼저 `return`으로 내보내 중첩을 없애는 쓰기
- **점프 테이블**: `case` 값마다 뛸 곳을 미리 만들어 둔 표. 컴파일러가 `switch`를 옮길 때 고를 수 있는 방식 중 하나
- **fall-through**: 콜론 `case`에서 멈추지 않으면 다음 `case`로 흘러내리는 것. 시작만 정하고 끝은 안 정한다
- **`switch` 표현식**: 값을 돌려주는 `switch` (Java 14). `yield`, 모든 경우 검사
- **화살표 `case`**: `case A, B ->`처럼 쓰는 `case`. 흘러내리지 않는다. 문장과 표현식 모두에 쓴다
- **패턴 매칭 `switch`**: 타입과 조건(`when`), `null`로 분기하는 `switch` (Java 21)
- **향상된 `for`**: 컴파일러가 인덱스 또는 `Iterator` 반복으로 바꿔 주는 `for` (Java 5)
- **`ConcurrentModificationException`**: 향상된 `for` 도중 컬렉션을 바꿀 때 `Iterator`가 던질 수 있는 예외. 늘 던진다는 보장은 없다
- **`break` / `continue`**: 가장 가까운 반복문(또는 `switch`)을 나간다 / 이번 회차의 나머지를 건너뛴다
- **레이블**: 문장에 붙인 이름. `break 이름`으로 감싼 문장까지 나가고, `continue 이름`은 반복문에만 쓴다. `goto`의 대체
- **단락 평가**: `&&`, `||`가 왼쪽에서 결과가 정해지면 오른쪽을 보지 않는 것. 조건 순서의 근거
{{< /callout >}}
