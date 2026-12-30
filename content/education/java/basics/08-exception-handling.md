---
title: "Chapter 08. 예외처리 (Exception Handling)"
description: "예외는 하던 일을 멈추게 하고 잡히지 않으면 부른 쪽으로 거슬러 올라간다는 것, 컴파일러가 예외를 두 갈래로 나누어 한 갈래는 메서드 밖으로 나갈 수 있으면 선언에 적게 한다는 것, 예외는 무슨 일이 어디에서 왜 일어났는지를 담을 수 있는 객체라는 것을 바탕으로 예외 객체, try와 catch, 전파, checked 예외와 throws, finally, try-with-resources, 예외 클래스와 원인을 살펴본다"
summary: "쪽지로 실패 알리기, 예외 객체, try와 catch, 전파, checked 예외와 throws, finally, try-with-resources, 예외 클래스와 원인"
date: 2026-02-01
weight: 8
---

예외를 배우면 이상해 보이는 일을 몇 가지 만난다. 길이가 2인 배열의 `box[2]`에 값을 넣는 문장은 컴파일되는데, 실행하면 예외가 나고, 그 예외를 잡는 곳이 없으면 프로그램이 거기에서 끝난다. 메서드를 부르는 문장 하나가, 그 메서드의 선언에 적힌 `throws LowBalanceException`에 대비하지 않았다는 까닭으로 컴파일되지 않는다. `catch (RuntimeException e)`를 위에, `catch (ArithmeticException e)`를 아래에 적으면 컴파일되지 않는데 둘의 차례를 바꾸면 컴파일된다. `return n;`을 실행한 뒤에도 그 메서드의 `finally` 블록이 실행된다. 따로 떨어져 보이는 이 일들을 이해하는 실마리는 예외가 났을 때 실행이 어디로 가는지와, 컴파일러가 그 길을 어디까지 확인하는지에 있다. 이 장은 은행 창구에서 실패를 쪽지로 알려 본 다음, 자바의 예외를 그 쪽지에 견주어 본다. 원리는 셋이다.

첫째, **예외는 하던 일을 멈추게 하고, 잡히지 않으면 부른 쪽으로 거슬러 올라간다.** 예외는 실행하다가 하던 일을 이어 갈 수 없게 되었다는 신호다. 예외가 나면 하던 계산과 문장을 그 자리에서 멈춘다. 그 자리를 감싸고 그 예외를 받겠다고 적어 둔 곳이 메서드 안에 있으면 실행이 그리로 옮겨 간다. 메서드 안에서 잡히지 않고 밖으로 나온 예외는 그 메서드를 부른 자리로 넘어가고, 거기에서 같은 방법으로 받는 곳을 찾는다. 받는 곳을 만나면 실행은 거기에서 이어지고, 예외가 났던 자리로 돌아가지 않는다.

둘째, **컴파일러는 예외를 두 갈래로 나누고, 한 갈래는 메서드 밖으로 나갈 수 있으면 선언에 적게 한다.** 그 갈래가 checked 예외다. 메서드의 본문에서 checked 예외가 잡히지 않고 밖으로 나갈 수 있으면, 그 메서드의 선언에 이 예외가 나갈 수 있다고 적혀 있어야 컴파일된다. 그래서 checked 예외가 날 수 있는 코드를 적는 사람은 그 예외를 잡거나, 넘긴다고 선언에 적게 된다. 다른 갈래인 unchecked 예외에는 그런 것을 적게 하지 않는다.

셋째, **예외는 객체이고, 무슨 일이 어디에서 왜 일어났는지를 담을 수 있다.** 객체의 클래스가 일의 종류를 알려 준다. 객체에는 그때의 사정을 적은 메시지, 객체를 만든 자리를 알려 주는 스택 트레이스, 그 일을 낳은 앞선 예외인 원인을 담을 수 있다. 받는 곳은 예외의 클래스를 보고 받을지를 정하고, 객체에 담긴 것을 읽어 할 일을 정한다.

---

## 1. 쪽지로 실패 알리기

은행 창구에 손님이 와서 돈을 찾는다. 창구 담당은 손님을 맞고, 장부를 가진 계좌 담당이 잔액을 고친다. 창구 담당은 계좌 담당에게 출금을 맡기고 답을 기다린다. 계좌 담당은 장부의 잔액에서 금액을 빼고, 남은 잔액을 답으로 돌려준다.

종이로 해 본다. 두 담당이 따르는 절차서다.

```text
┌──────── 계좌 담당 절차서 ────────┐
│ 출금 (금액)                      │
│   낼 수 있는 쪽지: 잔액 부족     │
├──────────────────────────────────┤
│ 1. 잔액이 금액보다 적으면        │
│    잔액 부족 쪽지를 써서 올리고  │
│    여기에서 멈춘다               │
│ 2. 잔액에서 금액을 뺀다          │
│ 3. 남은 잔액을 답으로 준다       │
└──────────────────────────────────┘
```

```text
┌──────── 창구 담당 절차서 ────────┐
│ 출금 받기 (계좌, 금액)           │
│   낼 수 있는 쪽지: 없음          │
├──────────────────────────────────┤
│ 1. 계좌 담당에게 출금을 맡긴다   │
│ 2. 답을 받으면 손님에게          │
│    남은 잔액을 알린다            │
├──────────────────────────────────┤
│ 잔액 부족 쪽지를 받으면          │
│    손님에게 거절을 알린다        │
└──────────────────────────────────┘
```

잔액이 600인 계좌에서 500을 찾으면 계좌 담당은 2번과 3번을 하고 100을 답으로 준다. 창구 담당은 손님에게 남은 잔액 100을 알린다.

같은 계좌에서 500을 한 번 더 찾으면 계좌 담당은 답을 줄 수 없다. 약속한 답은 출금을 마친 뒤의 잔액인데, 출금하지 못했으므로 그 답을 줄 수 없다. -1 같은 수를 답 대신 주기로 정해 둘 수도 있다. 그러면 답을 받는 사람마다 그 수가 잔액인지 실패의 표시인지 따져야 하고, 따지기를 잊으면 -1이 잔액으로 쓰인다. 그래서 계좌 담당은 답을 주지 않고, 답과 다른 길로 쪽지를 올린다.

```text
┌─────── 잔액 부족 쪽지 ───────┐
│ 사정: 잔액 100, 요청 500     │
├──────────────────────────────┤
│ 지나온 자리                  │
│   계좌 담당, 출금 1번        │
│   창구 담당, 출금 받기 1번   │
└──────────────────────────────┘
```

쪽지를 올린 계좌 담당은 거기에서 멈춘다. 2번과 3번은 하지 않으므로 장부의 잔액은 100 그대로다. 창구 담당도 답을 받지 못했으므로 하던 2번을 하지 않고, 절차서 아래쪽의 쪽지를 받는 항목으로 가서 손님에게 거절을 알린다. 창구 담당의 절차서에 그 항목이 없다면 창구 담당도 하던 일을 멈추고, 받은 쪽지를 자기에게 일을 맡긴 사람에게 그대로 올린다. 쪽지는 받는 항목이 있는 사람을 만날 때까지 올라간다.

절차서의 머리에는 그 절차가 낼 수 있는 쪽지가 적혀 있다. 은행은 절차서대로 일하기에 앞서 절차서를 검사원에게 보인다. 검사원은 잔액 부족 쪽지를 낼 수 있는 절차에 일을 맡기는 절차서마다 둘 가운데 하나가 있는지 본다. 그 쪽지를 받는 항목이 있거나, 자기도 그 쪽지를 낼 수 있다고 머리에 적혀 있어야 한다. 둘 다 없는 절차서는 돌려보낸다. 창구 담당의 절차서에는 받는 항목이 있으므로 머리에 적을 쪽지가 없다. 검사원이 모든 쪽지를 이렇게 살피지는 않는다. 장부에 없는 쪽을 펴라고 적은 절차서처럼, 절차서를 잘못 쓴 탓에 나는 쪽지는 어느 차례에서나 날 수 있으므로 머리에 적게 하지 않는다.

이 종이에서 세 가지를 알 수 있다. 쪽지를 내면 하던 절차의 남은 차례는 하지 않고, 쪽지는 받는 항목을 만날 때까지 일을 맡긴 쪽으로 올라간다. 검사원은 일을 시작하기에 앞서, 머리에 적게 한 쪽지마다 받는 항목이나 넘긴다는 표시가 있는지 확인한다. 그리고 쪽지는 실패했다는 표시 하나가 아니라 종류와 사정과 지나온 자리를 적은 종이다. 받는 사람은 쪽지의 종류를 보고 자기가 받을 것인지 정하고, 적힌 것을 읽어 할 일을 정한다.

같은 것을 자바로 적으면 이렇다. 먼저 쪽지다.

```java
class LowBalanceException
    extends Exception {
  LowBalanceException(String message) {
    super(message);
  }
}
```

`Exception`은 자바가 미리 만들어 둔 클래스다. 이것을 상속한 클래스의 객체는 예외로 던질 수 있다. 생성자가 받은 문자열을 `super(message)`로 부모 클래스의 생성자에 넘기면 그 문자열이 예외의 메시지가 된다.

계좌 담당의 절차서다.

```java
class Account {
  private int balance;

  Account(int balance) {
    this.balance = balance;
  }

  int withdraw(int amount)
      throws LowBalanceException {
    if (balance < amount) {
      throw new LowBalanceException(
          "잔액 " + balance
          + ", 요청 " + amount);
    }
    balance -= amount;
    return balance;
  }
}
```

창구 담당의 절차서다.

```java
class Teller {
  String serve(Account account,
      int amount) {
    String note;
    try {
      int left =
          account.withdraw(amount);
      note = "남은 잔액 " + left;
    } catch (LowBalanceException e) {
      note = "거절: " + e.getMessage();
    }
    return note;
  }
}
```

잔액이 600인 계좌에서 500을 두 번 찾는다.

```java
Account account = new Account(600);
Teller teller = new Teller();
String first =
    teller.serve(account, 500);
// first는 "남은 잔액 100"
String second =
    teller.serve(account, 500);
// second는 "거절: 잔액 100, 요청 500"
```

| 종이 | 자바 | 왜 |
|:----|:----|:---|
| 쪽지 | 예외 객체. 여기에서는 `LowBalanceException`의 객체다 | 실패의 종류와 사정을 값 하나로 묶어 넘긴다 |
| 쪽지를 써서 올리고 멈춘다 | `throw new LowBalanceException(...)` | 돌려줄 값이 없으므로 `return`과 다른 길로 메서드를 끝낸다 |
| 머리에 적은 낼 수 있는 쪽지 | 메서드 선언의 `throws LowBalanceException` | 부르는 쪽이 본문을 읽지 않고도 대비할 예외를 안다 |
| 일을 맡기고 답을 기다리는 차례 | `try { ... }` 블록 | 예외를 받을 범위를 정한다 |
| 쪽지를 받으면 하는 항목 | `catch (LowBalanceException e) { ... }` 블록 | 받을 예외의 종류와 받아서 할 일을 적는다 |
| 검사원 | 컴파일러 | 대비하지 않은 예외를 프로그램을 실행하기에 앞서 찾는다 |
| 지나온 자리 | 스택 트레이스 | 예외 객체를 만든 메서드와 거기까지 부른 메서드들을 알려 준다 |

첫 호출에서 `withdraw`는 `if`의 조건이 거짓이라 `throw`를 건너뛰고 100을 돌려준다. 둘째 호출에서는 잔액 100이 금액 500보다 적으므로 `throw`가 실행된다. `withdraw`는 거기에서 끝나고, `balance -= amount;`와 `return balance;`는 실행되지 않는다. `serve`에서도 `left`에 값이 들어가지 않고, 그 아래의 `note = "남은 잔액 " + left;`는 건너뛴다. 실행은 `catch` 블록으로 가서 `note`에 거절하는 글을 넣는다. 첫째 원리다. `serve`가 `LowBalanceException`을 잡지도 않고 자기 선언의 `throws`에 적지도 않으면 `serve`를 적은 클래스는 컴파일되지 않는다. 둘째 원리다. `e.getMessage()`는 `withdraw`가 예외 객체를 만들 때 넘긴 문자열을 돌려준다. 셋째 원리다.

---

## 2. 예외는 객체다

컴파일 오류는 프로그램을 실행하기에 앞서 컴파일러가 찾는다. 예외는 컴파일된 프로그램을 실행하는 동안에 난다. 예외가 났다는 것은 예외 객체 하나가 던져졌다는 뜻이다. 셋째 원리를 먼저 살펴본다.

### 던지기

`throw` 문은 `throw` 뒤에 식을 하나 적는다. 그 식의 타입은 `Throwable`이거나 그 자손 클래스여야 한다. 문자열은 던질 수 없다.

```java
throw "잔액 부족";
// 오류: Throwable의 자손이 아니다
```

`throw new LowBalanceException(...)`은 두 가지 일을 차례로 한다. `new`가 예외 객체를 만들고, `throw`가 그 객체를 던진다. 만드는 것과 던지는 것은 다른 일이다. `new`로 만들기만 한 예외 객체는 다른 객체와 다를 것이 없고, 실행의 흐름을 바꾸지 않는다. 객체를 던지는 것을 두고 예외가 났다고 한다.

`throw`를 실행하면 실행은 그 뒤의 문장으로 가지 않는다. 그래서 같은 블록 안에서 `throw` 문 바로 뒤에 문장을 적으면, 실행될 수 없는 문장이라 컴파일되지 않는다.

### 예외 클래스의 계층

던질 수 있는 객체의 클래스는 `Throwable`이거나 그 자손이다. 이 장에 나오는 클래스를 상속의 차례로 그리면 이렇다.

```text
Throwable
├─ Error
│  └─ VirtualMachineError
│     └─ StackOverflowError
└─ Exception
   ├─ LowBalanceException
   └─ RuntimeException
      ├─ ArithmeticException
      ├─ NullPointerException
      ├─ ClassCastException
      ├─ IllegalStateException
      ├─ IllegalArgumentException
      │  └─ NumberFormatException
      └─ IndexOutOfBoundsException
```

`ArrayIndexOutOfBoundsException`은 `IndexOutOfBoundsException`의 자식 클래스다.

| 클래스 | 나타내는 일 | 왜 |
|:----|:----|:---|
| `Throwable` | 던질 수 있는 모든 것 | `throw`와 `catch`가 다루는 타입의 맨 위다. 메시지와 스택 트레이스와 원인을 다루는 메서드가 여기에 있다 |
| `Error` | 프로그램이 회복해 하던 일을 이어 가기를 기대하기 어려운 문제. 호출이 끝없이 쌓여 호출 스택의 자리가 모자란 `StackOverflowError`가 그렇다 | `Exception`과 갈래가 달라서, `Exception`을 적은 `catch`에는 잡히지 않는다 |
| `Exception` | 프로그램이 받아서 처리할 수 있는 일 | 프로그램이 던지고 잡는 예외는 이 아래에 둔다 |
| `RuntimeException` | `Exception` 가운데 한 갈래다. 잘못된 참조나 인덱스처럼 여러 식을 계산하다가 생길 수 있는 예외와, 메서드가 받은 값이 그 메서드의 조건에 맞지 않을 때 던지는 예외가 여기에 든다 | 컴파일러가 다루는 방법이 다른 갈래다. 5절에서 본다 |

### JVM이 던지는 예외

`throw`를 적지 않은 코드에서도 예외가 난다.

| 코드가 하는 일 | 나는 예외 | 왜 |
|:----|:----|:---|
| 정수를 0으로 나눈다 | `ArithmeticException` | 정수에는 그 결과를 나타낼 값이 없다 |
| `null`인 참조로 인스턴스 변수를 쓰거나 인스턴스 메서드를 부른다 | `NullPointerException` | 가리키는 객체가 없다 |
| 배열의 범위를 벗어난 인덱스를 적는다 | `ArrayIndexOutOfBoundsException` | 그 번호의 칸이 없다 |
| 참조의 형변환이 컴파일되었는데, 실행할 때 그 객체를 그 타입으로 다룰 수 없다 | `ClassCastException` | 객체의 클래스가 그 타입이 아니고, 그 타입을 상속하거나 구현하지도 않았다 |

자바 프로그램을 실행하는 JVM은 식을 계산하다가 이런 일을 만나면 예외 객체를 만들어 던진다. 그 뒤에 일어나는 일은 `throw`로 던진 예외와 같다. 자바가 미리 만들어 둔 클래스의 메서드도 `throw`로 예외를 던진다. 문자열을 십진수로 읽어 `int` 값으로 바꾸는 클래스 메서드 `Integer.parseInt`는 문자열이 수의 꼴이 아니거나 그 값이 `int`의 범위를 벗어나면 `NumberFormatException`을 던진다.

### 예외 객체에 담긴 것

스택 트레이스는 호출 스택의 자리 하나하나를 적은 것이다. 호출 스택은 실행하고 있는 메서드 호출이 부른 차례로 쌓인 것이다. 자리 하나를 적은 객체가 `StackTraceElement`이고, `getMethodName()`은 그 자리의 메서드 이름을 돌려준다.

```java
Account account = new Account(100);
try {
  account.withdraw(500);
} catch (LowBalanceException e) {
  String text = e.getMessage();
  // text는 "잔액 100, 요청 500"
  StackTraceElement[] trace =
      e.getStackTrace();
  String where =
      trace[0].getMethodName();
  // where는 "withdraw"
  Throwable cause = e.getCause();
  // cause는 null
}
```

| 담긴 것 | 읽는 방법 | 왜 |
|:----|:----|:---|
| 종류 | 객체의 클래스다. `catch`가 이것을 보고 잡을 예외를 고른다 | 종류에 따라 받는 곳과 할 일이 달라진다 |
| 메시지 | `getMessage()`. 예외의 사정을 적은 문자열이다. 이 예제에서는 생성자에 넘긴 문자열이다. `new Exception()`으로 만들면 `null`이다 | 종류가 같아도 그때의 값은 다르다 |
| 스택 트레이스 | `getStackTrace()`. `StackTraceElement`의 배열을 돌려준다. 이 예제에서는 예외 객체를 만든 메서드의 자리가 첫 칸에, 그 메서드를 부른 메서드의 자리가 다음 칸에 차례로 들어 있다 | 종류와 메시지만으로는 코드의 어느 자리에서 난 일인지 알 수 없다 |
| 원인 | `getCause()`. 이 예외를 낳은 바로 앞의 예외다. 없으면 `null`이다 | 예외를 다른 예외로 바꾸어 던져도 처음에 난 일을 잃지 않는다. 8절에서 본다 |

이 장의 예외는 `throw`를 실행할 때가 아니라 예외 객체를 만들 때의 호출 스택을 적는다. `throw new ...`처럼 만들면서 던지면 두 자리가 같다. 위에서 `trace[0]`이 `withdraw`의 자리인 것은 예외 객체를 `withdraw` 안에서 만들었기 때문이다. 다만 JVM은 호출 스택의 자리 가운데 일부를 빼고 적을 수 있어서, 모든 자리가 배열에 들어 있다고 정해져 있지는 않다.

---

## 3. try와 catch

`try` 문에 `catch`를 붙이면 예외를 받는 곳이 생긴다. `try` 뒤의 블록에는 예외가 날 수 있는 일을 적고, `catch` 뒤의 블록에는 예외를 잡았을 때 할 일을 적는다. 첫째 원리에서 말한 받는 곳이 `catch`다.

```java
String log = "";
int count = 0;
try {
  log += "1 ";
  int each = 10 / count;
  log += "2 ";
} catch (ArithmeticException e) {
  log += "3 ";
}
log += "4";
// log는 "1 3 4"
```

`count`가 0이므로 `10 / count`에서 `ArithmeticException`이 난다. `each`에는 값이 들어가지 않고, try 블록의 남은 문장인 `log += "2 ";`도 실행되지 않는다. 실행은 catch 블록으로 가고, catch 블록이 끝나면 try 문의 다음 문장으로 이어진다. 예외가 났던 자리로 돌아가지 않는다. `count`가 2였다면 try 블록이 끝까지 실행되고 catch 블록은 건너뛰어, `log`는 `"1 2 4"`가 된다. `finally`가 없고, 실행에 들어간 블록이 예외가 나지 않는 한 끝까지 실행되는 경우의 차례를 표로 적으면 이렇다.

| try 블록에서 일어난 일 | 실행되는 것 | 왜 |
|:----|:----|:---|
| 예외가 나지 않았다 | try 블록의 끝까지 실행하고, catch 블록은 건너뛰어 try 문의 다음 문장으로 간다 | 받을 예외가 없다 |
| 예외가 났고, 그것을 잡는 `catch`가 있다 | try 블록의 남은 문장을 건너뛰고 그 catch 블록을 끝까지 실행한 다음, try 문의 다음 문장으로 간다 | 잡은 예외는 거기에서 끝난다. 그 뒤는 예외가 없던 것처럼 이어진다 |
| 예외가 났고, 그것을 잡는 `catch`가 없다 | try 블록의 남은 문장도 try 문의 다음 문장도 실행하지 않는다. 예외가 try 문 밖으로 나간다 | 받는 곳을 찾지 못했다 |

`catch` 뒤의 괄호에는 잡을 예외의 타입과 변수 이름을 적는다. 변수 `e`는 잡은 예외 객체를 가리키고, 그 catch 블록 안에서만 쓸 수 있다. `try`와 `catch` 뒤에는 문장이 하나뿐이어도 중괄호를 적는다. `catch`도 `finally`도 붙이지 않고 `try` 블록만 적으면 컴파일되지 않는다. 괄호에 자원을 적는 7절의 try 문만 둘 다 없어도 된다.

### 어느 catch가 잡는가

`catch`는 여럿 적을 수 있다. 예외가 나면 위에서부터 차례로 견주어, 던져진 객체를 그 타입으로 다룰 수 있는 첫 `catch` 하나만 실행한다. `instanceof`가 참이 되는 것과 같은 조건이므로, 부모 타입을 적은 `catch`는 자손 클래스의 예외도 잡는다.

```java
String name = null;
String kind;
try {
  int length = name.length();
  kind = "없음";
} catch (ArithmeticException e) {
  kind = "산술";
} catch (RuntimeException e) {
  kind = "실행";
} catch (Exception e) {
  kind = "그 밖";
}
// kind는 "실행"
```

`name`이 `null`이라 `NullPointerException`이 난다. 이 객체는 `ArithmeticException`으로 다룰 수 없으므로 첫 `catch`를 지나고, `RuntimeException`으로는 다룰 수 있으므로 둘째 `catch`가 잡는다. 셋째 `catch`의 `Exception`으로도 다룰 수 있지만 거기까지 가지 않는다.

그래서 `catch`의 차례에는 규칙이 있다. 조상 타입을 자손 타입보다 위에 적으면 컴파일되지 않는다.

```java
int count = 0;
String kind = "없음";
try {
  int each = 10 / count;
} catch (RuntimeException e) {
  kind = "실행";
} catch (ArithmeticException e) {
  // 오류: 위의 catch가 먼저 잡는다
  kind = "산술";
}
```

`ArithmeticException`은 `RuntimeException`의 자손이라 위의 `catch`가 모두 잡는다. 아래의 `catch`는 실행될 길이 없으므로 컴파일러가 받지 않는다. 좁은 타입을 위에, 넓은 타입을 아래에 적는다.

| `catch`에 적은 타입 | 잡는 것 | 왜 |
|:----|:----|:---|
| `ArithmeticException` | 그 클래스와 자손의 예외 | 처리할 줄 아는 종류만 잡는다 |
| `RuntimeException` | 그 클래스와 자손의 예외. `ArithmeticException`도 `NullPointerException`도 여기에 든다 | 넓게 잡을수록, 생각하지 못한 예외도 같은 처리로 들어온다 |
| `Exception` | `Exception`과 그 자손의 예외. `RuntimeException`의 갈래도 여기에 든다 | `Error`의 갈래는 `Exception`의 자손이 아니라서 잡지 않는다 |
| `Throwable` | 던질 수 있는 모든 것 | 계층의 맨 위다 |

할 일이 같은 예외 여럿은 `|`로 이어 `catch` 하나에 적을 수 있다.

```java
String name = null;
String kind = "없음";
try {
  int length = name.length();
} catch (ArithmeticException
    | NullPointerException e) {
  kind = "계산 실패";
}
// kind는 "계산 실패"
```

`|`로 잇는 타입끼리는 상속으로 이어져 있으면 안 된다. 한쪽이 다른 쪽을 이미 품고 있기 때문이다. 이렇게 적은 `e`에는 다른 값을 넣지 못한다.

같은 try 문에 붙은 `catch`들은 서로의 블록을 감싸지 않는다. 그래서 한 catch 블록에서 나온 예외를 같은 try 문의 다른 `catch`가 잡지는 않는다.

### 변수의 범위

try 블록도 블록이다. 그 안에 선언한 변수는 catch 블록에서도, try 문 뒤에서도 쓸 수 없다. try 문 뒤에서 쓸 변수는 try 문 앞에 선언한다.

```java
int value;
try {
  value = Integer.parseInt("12a");
} catch (NumberFormatException e) {
  value = 0;
}
// value는 0
```

컴파일러는 지역 변수를 읽는 자리마다, 그 앞에서 값이 들어갔다고 확인할 수 있어야 컴파일한다. 위에서는 try 블록이 끝까지 실행되어도, catch 블록이 끝까지 실행되어도 `value`에 값이 들어간다. catch 블록의 `value = 0;`을 지우고 try 문 뒤에서 `value`를 읽으면 컴파일되지 않는다. catch 블록을 거친 길에서는 값이 들어갔다고 확인할 수 없기 때문이다.

---

## 4. 전파

예외가 메서드 안에서 잡히지 않고 밖으로 나오면, 그 메서드를 부른 자리로 넘어간다. 이것을 **전파**라 한다. 첫째 원리다. 예외를 잡는 것은 예외가 난 자리를 감싼 try 문의 `catch`다. 그 자리를 감싼 try 문이 없거나, 있어도 맞는 `catch`가 없으면 그 예외는 잡히지 않는다.

```java
class Chain {
  static String log = "";

  static void first() {
    log += "a ";
    try {
      second();
      log += "b ";
    } catch (ArithmeticException e) {
      log += "c ";
    }
    log += "d";
  }

  static void second() {
    log += "e ";
    third(0);
    log += "f ";
  }

  static int third(int n) {
    log += "g ";
    return 10 / n;
  }
}
```

```java
Chain.first();
// Chain.log는 "a e g c d"
```

`main`에서 `Chain.first()`를 불렀다고 하자. `third`의 `10 / n`에서 예외가 난 때부터 호출 스택은 이렇게 바뀐다.

```text
차례  호출 스택 (오른쪽이 위)
1     main ▶ first ▶ second ▶ third
2     main ▶ first ▶ second
3     main ▶ first
```

| 차례 | 일어나는 일 | 왜 |
|:----|:----|:---|
| 1 | `third`의 `10 / n`에서 `ArithmeticException`이 난다. `third`는 값을 돌려주지 않고 끝나고, 그 호출의 자리가 호출 스택에서 없어진다 | 예외가 난 자리가 try 블록 안이 아니다. `third`에는 받는 곳이 없다 |
| 2 | 예외가 `second`에서 `third(0)`을 부른 자리로 나온다. `log += "f ";`는 실행되지 않고 `second`도 끝난다 | 그 자리도 try 블록 안이 아니다 |
| 3 | 예외가 `first`에서 `second()`를 부른 자리로 나온다. `log += "b ";`를 건너뛰고 catch 블록을 실행한 다음 `log += "d";`로 이어진다 | 그 자리는 try 블록 안이고, `catch`에 적은 타입으로 그 예외를 다룰 수 있다 |

try 블록이 받는 예외는 그 블록에 적은 문장에서 난 것만이 아니다. 그 블록에서 부른 메서드가, 또 그 메서드가 부른 메서드가 던진 예외도 잡히지 않고 나오면 받는다.

`second`에는 실패를 다루는 코드가 한 줄도 없다. 실패를 돌려주는 값으로 알리기로 했다면 `second`는 `third`가 돌려준 값이 실패의 표시인지 확인하고, 그렇다면 자기도 실패의 표시를 돌려주어야 한다. 부르는 메서드마다 그 확인을 적어야 하고, 한 곳에서 빠뜨리면 실패가 거기에서 사라진다. 예외는 받겠다고 적은 곳에 이를 때까지 사이의 메서드를 지나간다.

예외가 나도 그 전에 마친 대입은 저절로 취소되지 않는다. `log`에는 `second`와 `third`가 붙인 `e`와 `g`가 남아 있다. 그래서 1절의 `withdraw`는 잔액이 모자란지를 확인한 다음에 `balance`를 고친다. 차례를 바꾸어 `balance`를 고친 다음에 확인하면, 예외를 던진 뒤에도 객체에는 고친 잔액이 남는다. 던질 조건을 객체를 바꾸기 전에 확인했으므로, 잔액이 모자라 예외를 던졌을 때 계좌는 호출하기 전의 모습 그대로다. 예외를 받은 쪽은 그 계좌를 이어서 쓸 수 있다.

### 받는 곳이 없을 때

```java
int count = 0;
int each = 10 / count;
// 잡는 곳이 없다: ArithmeticException
int next = each + 1;
```

예외가 `main`까지 올라왔는데 `main`에도 받는 곳이 없으면 `main`도 거기에서 끝난다. `int next = each + 1;`은 실행되지 않는다. `main`에서 시작한 실행 하나로 이루어진 프로그램이라면 프로그램도 거기에서 끝난다. 따로 정해 둔 것이 없으면, 그 예외 객체에 담긴 종류와 메시지와 스택 트레이스가 글로 적혀 나온다.

### 어디에서 잡는가

예외는 그것을 두고 할 수 있는 일이 있는 곳에서 잡는다. 1절에서 잔액이 모자라다는 것을 아는 곳은 `Account`이고, 손님에게 거절을 알릴 수 있는 곳은 `Teller`다. 그래서 `Account`는 던지기만 하고 `Teller`가 잡는다. 던지는 쪽은 무슨 일이 났는지를 알고, 그 일을 두고 무엇을 할지는 부른 쪽이 안다. 예외가 이 둘을 잇는다.

| 예외를 만난 메서드의 길 | 하는 일 | 왜 |
|:----|:----|:---|
| 잡는다 | `catch`에서 처리하고 실행을 이어 간다 | 여기에서 할 수 있는 일이 있다 |
| 잡지 않고 넘긴다 | 예외가 메서드 밖으로 나가 부른 쪽으로 전파된다 | 무엇을 할지는 부른 쪽이 안다 |
| 잡아서 다시 던진다 | `catch`에서 할 일을 하고, 같은 예외나 다른 예외를 던진다 | 여기에서 할 일도 있고, 부른 쪽도 실패를 알아야 한다. 8절에서 본다 |

---

## 5. checked 예외와 throws

둘째 원리다. 컴파일러는 예외 클래스를 두 갈래로 나눈다.

```text
Throwable                 checked
├─ Error                  unchecked
│  └─ 자손 모두           unchecked
└─ Exception              checked
   ├─ RuntimeException    unchecked
   │  └─ 자손 모두        unchecked
   └─ 그 밖의 자손        checked
```

`RuntimeException`과 그 자손, `Error`와 그 자손이 **unchecked 예외**다. 그 밖의 `Throwable` 자손이 모두 **checked 예외**이고, `Throwable`과 `Exception`도 여기에 든다. `LowBalanceException`은 `Exception`을 바로 상속했으므로 checked 예외다. 갈래는 클래스가 어느 클래스의 자손인지로만 정해진다.

### 잡거나 넘긴다고 적는다

메서드나 생성자의 본문에서 checked 예외가 잡히지 않고 밖으로 나갈 수 있으면, 그 예외는 선언의 `throws`에 적혀 있어야 한다. 본문 안의 `catch`가 잡아 처리하고 다시 던지지 않으면 그 예외는 밖으로 나가지 않는다. 그래서 checked 예외는 잡아서 처리하거나, 넘긴다고 `throws`에 적게 된다. 이 장에서 컴파일러가 checked 예외가 날 수 있다고 보는 자리는 checked 예외를 던지는 `throw` 문과, 선언의 `throws`에 checked 예외가 적힌 메서드나 생성자를 부르는 자리다. 7절에서 볼, 자원을 닫는 호출도 여기에 든다.

```java
class Desk {
  int pay(Account account) {
    return account.withdraw(500);
    // 오류: 잡지도 넘기지도 않았다
  }
}
```

`withdraw`의 선언에 `throws LowBalanceException`이 있으므로, 그것을 부르는 `pay`의 본문에서 이 예외가 날 수 있다. `pay`에는 `catch`도 `throws`도 없어서 컴파일되지 않는다. 길은 둘이다. 1절의 `Teller`처럼 `try` 문으로 감싸 잡거나, 아래처럼 `throws`를 적어 `pay`를 부르는 쪽으로 넘긴다.

```java
class Desk {
  int pay(Account account)
      throws LowBalanceException {
    return account.withdraw(500);
  }
}
```

`throws`를 적은 `pay`를 부르는 메서드도 같은 확인을 받는다. 그래서 checked 예외를 잡지 않고 부른 쪽으로 넘기는 메서드마다 그 예외를 넘길 수 있는 `throws`가 적힌다. 이렇게 부른 쪽으로 계속 넘기면 그 길은 `main`의 `throws`까지 이어질 수 있다.

`throw`와 `throws`는 하는 일이 다르다. `throw`는 실행할 때 예외 객체를 던지는 문장이다. `throws`는 메서드나 생성자 밖으로 나갈 수 있는 예외를 적어 둔 선언이다. `throws`를 적었다고 예외가 나거나 전파되는 것이 아니다. 전파는 4절에서 본 대로 실행할 때 일어나고, `throws`는 그럴 수 있다는 것을 컴파일러와 부르는 쪽에 알린다.

| `throws`의 규칙 | 내용 | 왜 |
|:----|:----|:---|
| 여럿을 적는다 | 클래스를 쉼표로 나누어 적는다 | 메서드 하나에서 여러 종류의 예외가 날 수 있다 |
| 조상 클래스를 적는다 | `throws Exception`이라고 적으면 `LowBalanceException`도 넘길 수 있다 | 자손 클래스의 예외는 조상 타입으로 다룰 수 있다. 다만 부르는 쪽은 어떤 예외가 나는지 선언에서 알 수 없다 |
| 던지지 않는 예외를 적는다 | 본문이 그 checked 예외를 던지지 않아도 부르는 쪽은 잡거나 넘겨야 한다 | 컴파일러는 불리는 메서드의 본문이 아니라 선언을 본다 |
| unchecked 예외를 적는다 | 적을 수 있지만 부르는 쪽에 요구되는 것이 없다 | 잡거나 `throws`에 적었는지를 컴파일러가 확인하지 않는 갈래다 |

### 왜 두 갈래인가

| 갈래 | 드는 예 | 컴파일러 | 왜 |
|:----|:----|:----|:---|
| `RuntimeException`의 갈래 | `null`인 참조로 인스턴스 메서드를 부른 것, 없는 칸의 번호를 적은 것, 메서드에 조건에 맞지 않는 값을 넘긴 것 | 잡거나 넘긴다고 적게 하지 않는다 | 인스턴스 변수나 인스턴스 메서드를 쓰는 식, 배열의 칸을 쓰는 식, 정수 나눗셈처럼 여러 곳에 적는 식을 계산하다가 날 수 있는 예외가 이 갈래에 있다. 모두 적게 하면 메서드마다 같은 `throws`가 붙어 알려 주는 것이 없다 |
| `Error`의 갈래 | 호출 스택의 자리가 모자란 것 | 잡거나 넘긴다고 적게 하지 않는다 | 여러 자리에서 날 수 있고, 프로그램이 회복해 이어 가기를 기대하기 어렵다 |
| checked 예외 | 잔액이 모자란 것 | 밖으로 나갈 수 있으면 `throws`에 적었는지 확인한다 | 부른 쪽이 대비를 빠뜨린 코드를 실행하기에 앞서 찾는다 |

갈래를 정하는 것은 상속뿐이고, 그 클래스가 어떤 실패를 나타내는지는 컴파일러가 따지지 않는다. 어느 갈래에 둘지는 예외 클래스를 만드는 사람이 고른다. checked 예외에는 치르는 값이 있다. 예외를 넘기는 메서드마다 `throws`가 붙고, 던지는 예외가 그 선언들로 넘길 수 없는 타입으로 바뀌면 선언들도 함께 고쳐야 한다. 부른 쪽이 받아도 할 수 있는 일이 없는 실패를 checked 예외로 나타내면 이 값만 치르게 된다. 잔액 부족처럼 부른 쪽이 다른 일을 할 수 있고 그 대비를 빠뜨리지 않게 하려는 실패는 checked 예외로 나타낼 수 있다. 부르는 코드를 고쳐야 없어지는 잘못은 unchecked 예외로 나타낸다.

{{< callout type="warning" >}}
컴파일러는 예외를 잡은 다음에 그 실패에 맞는 일을 했는지까지 따지지 않는다. `catch (LowBalanceException e) { }`처럼 블록을 비워 두어도 컴파일되고, 예외는 잡힌 것이 된다. 실행은 try 문의 다음 문장으로 이어지고, 그 뒤의 코드는 출금하지 못했다는 것을 모른 채 실행된다. 예외 객체에 담긴 것도 읽히지 않고 버려진다. 잡은 자리에서 할 수 있는 일이 없으면 잡지 않고 `throws`로 넘긴다.
{{< /callout >}}

### 컴파일러는 선언을 본다

try 블록에서 날 수 없다고 컴파일러가 보는 checked 예외를 `catch`에 적으면 컴파일되지 않는다.

```java
try {
  int count = 1;
} catch (LowBalanceException e) {
  // 오류: try 블록에서 날 수 없다
}
```

try 블록에 checked 예외를 던지는 `throw` 문도, checked 예외를 `throws`에 적은 메서드나 생성자를 부르는 자리도 없다. 컴파일러가 이 try 블록에서 `LowBalanceException`이 날 수 없다고 보므로 이 `catch`는 컴파일되지 않는다. 컴파일러는 상속도 살핀다. try 블록에서 부르는 메서드의 `throws`에 `Exception`이 적혀 있다면, 그 자손인 `LowBalanceException`을 잡는 `catch`를 적을 수 있다. 다만 그 `catch` 하나로 `Exception`을 모두 잡지는 못하므로, 나머지는 따로 잡거나 넘긴다고 적어야 한다. `ArithmeticException` 같은 unchecked 예외를 적은 `catch`와 `Exception`이나 `Throwable`을 적은 `catch`는 위의 try 블록에도 적을 수 있다. unchecked 예외는 컴파일러가 날 자리를 따지지 않고, `Exception`과 `Throwable`은 unchecked 예외도 잡는 타입이기 때문이다.

자식 클래스가 메서드를 오버라이딩할 때에도 `throws`에 규칙이 있다. 오버라이딩하는 메서드가 `throws`에 적는 checked 예외는 부모 클래스의 메서드가 적은 예외이거나 그 자손이어야 한다.

```java
class LoanAccount extends Account {
  private int debt;

  LoanAccount() {
    super(0);
  }

  @Override
  int withdraw(int amount) {
    debt += amount;
    return -debt;
  }
}
```

```java
class SlowAccount extends Account {
  SlowAccount() {
    super(0);
  }

  @Override
  int withdraw(int amount)
      throws Exception {
    // 오류: 부모의 선언보다 넓다
    return 0;
  }
}
```

`LoanAccount`는 잔액이 없어도 빌려주는 계좌라서 `withdraw`가 `LowBalanceException`을 던질 일이 없다. `throws`를 빼고 오버라이딩했고, 컴파일된다. `SlowAccount`의 `withdraw`가 적은 `Exception`은 `Account`의 `withdraw`가 적은 `LowBalanceException`과 같지도 않고 그 자손도 아니어서 컴파일되지 않는다.

| 오버라이딩하는 메서드의 `throws` | 컴파일 | 왜 |
|:----|:----|:---|
| 적지 않는다 | 된다 | 부모 타입의 변수로 부르는 쪽이 대비한 것보다 적게 던진다 |
| 부모 클래스의 메서드가 적은 예외나 그 자손 | 된다 | 부르는 쪽이 대비해 둔 `catch`나 `throws`가 그 예외도 받는다 |
| 부모 클래스의 메서드가 적은 어느 예외와도 같지 않고 그 자손도 아닌 checked 예외 | 안 된다 | 부모 타입의 변수로 부르는 쪽이 대비하지 못한 예외가 나온다 |
| unchecked 예외 | 된다 | 잡거나 `throws`에 적었는지를 컴파일러가 확인하지 않는 갈래다 |

부모 타입의 변수로 메서드를 부르는 코드는 부모 클래스의 선언만 보고 예외에 대비한다. 그 변수가 가리키는 객체의 클래스가 선언에 없던 checked 예외를 던질 수 있다면, 컴파일러가 확인해 준 대비가 실행할 때 깨진다. 인터페이스의 메서드를 구현할 때에도 같은 규칙을 따른다. 컴파일러가 보는 것이 변수의 타입에 있는 선언이라는 점은 부르는 자리에서도 같다.

```java
LoanAccount loan = new LoanAccount();
int left = loan.withdraw(500);
// left는 -500
Account account = loan;
int more = account.withdraw(100);
// 오류: Account의 선언에 throws가 있다
```

두 변수가 가리키는 객체는 하나이고, 실행될 본문도 `LoanAccount`의 `withdraw`로 같다. `loan`으로 부를 때에는 `LoanAccount`의 선언에 `throws`가 없으므로 잡거나 넘긴다고 적어야 할 checked 예외가 없다. `account`로 부를 때에는 `Account`의 선언에 `throws LowBalanceException`이 있어 잡거나 넘겨야 한다.

생성자의 선언에도 `throws`를 적을 수 있다. 그 생성자를 `new`로 부르는 자리와, 자식 클래스의 생성자가 `super(...)`로 부르는 자리가 같은 확인을 받는다. `super(...)`는 try 블록 안에 적을 수 없으므로, 그 호출로 나갈 수 있는 checked 예외는 자식 클래스의 생성자가 `throws`로 넘길 수 있게 적어야 한다. 그 예외를 적어도 되고 그 조상 타입을 적어도 된다.

---

## 6. finally

try 문의 끝에 `finally` 블록을 적을 수 있다. finally 블록은 try 블록이 어떻게 끝나든 실행된다. 첫째 원리에서 본, 예외가 부른 쪽으로 나가는 길에 해 둘 일을 적는 자리이기도 하다. 은행의 절차서로 치면, 답을 주고 끝나든 쪽지를 올리고 끝나든 장부를 덮으라는 항목이다.

```java
class Paths {
  static String log;

  static int run(int n) {
    try {
      log = "try";
      return 10 / n;
    } catch (ArithmeticException e) {
      log += " catch";
      return -1;
    } finally {
      log += " finally";
    }
  }
}
```

```java
int a = Paths.run(2);
// a는 5
// Paths.log는 "try finally"
int b = Paths.run(0);
// b는 -1
// Paths.log는 "try catch finally"
```

`Paths.run(2)`는 try 블록의 `return`으로 끝나는데, 메서드가 값을 돌려주기 전에 finally 블록이 실행된다. `Paths.run(0)`은 예외가 나서 catch 블록으로 가고, catch 블록의 `return`으로 끝나기 전에 finally 블록이 실행된다. finally 블록이 끝까지 실행될 때의 차례를 표로 적으면 이렇다.

| try 문이 끝나는 길 | finally 블록 | 그 뒤 | 왜 |
|:----|:----|:----|:---|
| try 블록을 끝까지 실행한다 | try 블록 다음에 실행된다 | try 문의 다음 문장으로 간다 | 어떻게 끝나든 할 일이다 |
| try 블록이나 catch 블록에서 `return`을 실행한다 | 메서드가 끝나기 전에 실행된다 | 메서드가 값을 돌려주고 끝난다 | 돌려줄 값은 finally 블록보다 앞에서 정해졌다 |
| 예외가 나고 `catch`가 잡아 catch 블록을 끝까지 실행한다 | catch 블록 다음에 실행된다 | try 문의 다음 문장으로 간다 | 예외는 잡혀서 끝났다 |
| 예외가 나고 잡는 `catch`가 없다 | 예외가 try 문 밖으로 나가기 전에 실행된다 | 예외가 이어서 전파된다 | finally 블록은 예외를 잡지 않는다 |
| catch 블록에서 예외가 난다 | 그 예외가 try 문 밖으로 나가기 전에 실행된다 | 새로 난 예외가 전파된다 | catch 블록을 벗어나는 길도 try 문을 벗어나는 길이다 |

반복문 안의 try 블록을 `break`나 `continue`로 벗어날 때에도 finally 블록이 먼저 실행된다.

`catch` 없이 `try`와 `finally`만 적을 수도 있다. 예외를 잡지는 않지만, 예외가 지나가는 길에 할 일을 해 둔다.

finally 블록에는 try 블록이 어떻게 끝나든 해야 하는 일을 적는다. 쓰려고 열어 둔 것을 닫는 일이 그렇다. try 블록의 끝에만 그 일을 적으면 중간에 예외가 났을 때 건너뛰게 되고, try 블록과 catch 블록에 모두 적으면 같은 코드가 여러 곳에 생긴다.

### 돌려줄 값과 finally

```java
class Later {
  static int value() {
    int n = 1;
    try {
      return n;
    } finally {
      n = 2;
    }
  }
}
```

```java
int value = Later.value();
// value는 1
```

`return n;`을 실행할 때 돌려줄 값 1이 정해지고, 그다음에 finally 블록이 실행된다. finally 블록에서 `n`을 바꾸어도 정해 둔 값은 바뀌지 않는다. 돌려줄 값이 참조이면 정해 두는 것은 참조다. finally 블록이 그 참조가 가리키는 객체의 필드를 바꾸면, 돌려받은 쪽은 바뀐 객체를 보게 된다.

finally 블록 안에 `return`을 적으면 결과가 달라진다.

```java
class Lost {
  static int value() {
    try {
      throw new IllegalStateException();
    } finally {
      return 3;
    }
  }
}
```

```java
int value = Lost.value();
// value는 3
```

try 블록에서 던진 예외가 사라지고 메서드가 3을 돌려준다. finally 블록이 `return`이나 `throw`로 끝나면, try 블록이나 catch 블록이 돌려주려던 값과 밖으로 나가려던 예외가 버려지고 finally 블록의 것이 그 자리를 차지한다. 이때에는 첫째 원리에서 본 예외의 전파도 거기에서 멈춘다. 컴파일러도, finally 블록이 끝까지 실행되는 길 없이 `return`으로 끝나면 앞의 예외가 이 try 문 밖으로 나갈 수 없다고 본다. 예외가 났다는 사실을 부른 쪽이 알 길이 없어지므로 finally 블록에는 `return`을 적지 않는다.

try 블록 안에서 부른 `System.exit(0)`으로 프로그램을 끝내는 절차가 시작되면 그 호출은 돌아오지 않는다. 그 호출을 감싼 try 문을 벗어나는 일이 없으므로 finally 블록도 실행되지 않는다.

---

## 7. try-with-resources

쓰고 나서 닫아야 하는 것을 **자원**이라 한다. 파일처럼 프로그램 밖의 것을 빌려 쓰는 객체가 그렇다. 닫지 않은 자원은 빌린 채로 남는다. 예외가 나가는 길에 자원을 닫는 일을 넣는 것이 이 절의 일이다. 첫째 원리와 이어지고, 닫다가 난 예외를 예외 객체에 담는 데에서 셋째 원리와 이어진다. 여기에서는 칸이 하나뿐인 장부를 자원으로 삼는다. 금액은 적지 않고, 장부를 열고 쓰고 닫은 차례만 `log`에 표시로 붙인다. 이름이 `a`인 장부를 열면 `a+`를, 닫으면 `a-`를 붙인다.

```java
class Ledger implements AutoCloseable {
  static String log = "시작";
  private final String name;
  private boolean full;

  Ledger(String name) {
    this.name = name;
    log += " " + name + "+";
  }

  void write() {
    if (full) {
      throw new IllegalStateException(
          "칸이 없다");
    }
    full = true;
    log += " 쓰기";
  }

  @Override
  public void close() {
    log += " " + name + "-";
  }
}
```

아래의 조각은 저마다 `Ledger.log`가 `"시작"`인 데에서 따로 시작한다. 6절의 방법으로 닫으면 이렇다.

```java
Ledger ledger = new Ledger("a");
try {
  ledger.write();
} finally {
  ledger.close();
}
// Ledger.log는 "시작 a+ 쓰기 a-"
```

같은 일을 `try` 뒤의 괄호에 자원을 적어서 한다. 이 try 문을 **try-with-resources**라 한다.

```java
try (Ledger ledger = new Ledger("a")) {
  ledger.write();
}
// Ledger.log는 "시작 a+ 쓰기 a-"
```

괄호 안에 선언한 자원은 try 블록이 어떻게 끝나든, 블록을 벗어날 때 `close()`가 불린다. 그 호출은 컴파일러가 넣는다. 자원을 적은 try 문에는 `catch`와 `finally`가 없어도 된다.

괄호 안에 선언하는 변수의 타입은 `AutoCloseable`이거나, 그것을 구현한 클래스나 그것을 상속한 인터페이스여야 한다. `AutoCloseable`은 자바가 미리 만들어 둔 인터페이스이고, 메서드는 `void close() throws Exception` 하나다. `Ledger`는 `throws`를 빼고 `close`를 구현했다. 5절의 규칙대로 구현하는 쪽은 `throws`를 줄일 수 있다. 컴파일러는 자원 변수의 타입에 있는 `close`의 선언을 본다. 거기에 checked 예외가 적혀 있으면 컴파일러가 넣는 `close()` 호출도 5절의 확인을 받는다. 그 예외는 이 try 문의 `catch`나 바깥 try 문의 `catch`로 잡거나, 메서드의 `throws`에 적는다. 변수의 타입이 `Ledger`이면 `close`의 선언에 `throws`가 없으므로 잡거나 넘긴다고 적어야 할 checked 예외가 없다.

자원은 세미콜론으로 나누어 여럿 적을 수 있다.

```java
try (Ledger a = new Ledger("a");
    Ledger b = new Ledger("b")) {
  a.write();
}
// Ledger.log는 "시작 a+ b+ 쓰기 b- a-"
```

`catch`와 `finally`를 함께 적으면 자원의 `close()`를 부른 다음에 실행된다.

```java
try (Ledger a = new Ledger("a")) {
  a.write();
  a.write();
} catch (IllegalStateException e) {
  Ledger.log += " 잡음";
} finally {
  Ledger.log += " 끝";
}
String log = Ledger.log;
// log는 "시작 a+ 쓰기 a- 잡음 끝"
```

둘째 `write`에서 예외가 났다. 장부의 `close()`가 먼저 불리고, 그다음에 catch 블록과 finally 블록이 차례로 실행된다.

| 규칙 | 내용 | 왜 |
|:----|:----|:---|
| 자원 변수의 타입 | `AutoCloseable`이거나, 그것을 구현한 클래스나 그것을 상속한 인터페이스다 | 컴파일러가 부를 `close()`가 있어야 한다 |
| 닫는 때 | try 블록이 끝까지 실행되든 `return`이나 예외로 끝나든, 블록을 벗어날 때 `close()`를 부른다 | finally 블록에 적던 일을 빠뜨릴 수 없게 한다 |
| 닫는 차례 | 연 차례의 거꾸로 `close()`를 부른다 | 나중에 연 자원이 먼저 연 자원을 쓰고 있을 수 있다 |
| 여는 도중의 예외 | 그보다 앞에 연 자원만 닫는다. try 블록은 실행되지 않는다 | 열리지 않은 자원은 닫을 것이 없다 |
| 괄호 안에 선언한 변수 | 그 뒤에 적은 자원의 선언과 try 블록에서 쓸 수 있다. 다른 값을 넣지 못한다 | 변수의 범위가 try 블록에서 끝난다. 값을 바꾸지 못하므로 처음 맡긴 객체의 `close()`를 부른다 |

이미 선언한 지역 변수를 `try (ledger)`처럼 이름만 적어 자원으로 맡길 수도 있다. 그 지역 변수는 `final`이거나, 값을 한 번 넣고 다시 넣지 않은 변수여야 한다. try 문 밖에 선언한 변수이므로 try 문 뒤에서도 쓸 수 있지만, 가리키는 객체는 `close()`를 부른 뒤의 것이다.

### 억제된 예외

try 블록에서 예외가 나고, 자원을 닫다가 또 예외가 날 수 있다. 예외 둘 가운데 밖으로 나갈 수 있는 것은 하나다.

```java
class Stuck implements AutoCloseable {
  void write() {
    throw new IllegalStateException(
        "쓰기 실패");
  }

  @Override
  public void close() {
    throw new IllegalStateException(
        "닫기 실패");
  }
}
```

```java
String seen = "";
try (Stuck s = new Stuck()) {
  s.write();
} catch (IllegalStateException e) {
  seen = e.getMessage();
  // seen은 "쓰기 실패"
  Throwable[] rest = e.getSuppressed();
  // rest.length는 1
  // rest[0].getMessage()는 "닫기 실패"
}
```

밖으로 나온 것은 try 블록에서 난 예외다. 이 예제에서 닫다가 난 예외는 버려지지 않고 그 예외에 붙어서 나온다. try-with-resources는 먼저 난 예외에 나중에 난 예외를 붙인다. 이렇게 붙은 예외를 **억제된 예외**라 하고, `getSuppressed()`로 꺼낸다. try 블록은 예외 없이 끝났는데 닫다가 예외가 났다면, 닫다가 난 그 예외가 밖으로 나온다. 자원이 여럿이면 하나를 닫다가 예외가 나도 나머지 자원의 `close()`를 부른다. 닫는 동안에만 예외가 여럿 났다면 먼저 난 예외가 밖으로 나오고, 뒤에 난 예외는 거기에 억제된 예외로 붙는다.

같은 일을 `finally`로 적으면 결과가 다르다.

```java
String seen = "";
Stuck s = new Stuck();
try {
  try {
    s.write();
  } finally {
    s.close();
  }
} catch (IllegalStateException e) {
  seen = e.getMessage();
}
// seen은 "닫기 실패"
```

6절에서 본 대로, finally 블록이 예외로 끝나면 밖으로 나가려던 예외가 버려진다. 처음에 무슨 일이 났는지를 알려 주는 것은 try 블록의 예외인데, 그것이 사라지고 닫다가 난 예외만 남는다. try-with-resources는 처음 난 예외를 지키고 나머지를 거기에 붙인다.

| 닫는 방법 | 두 곳에서 예외가 날 때 밖으로 나오는 것 | 왜 |
|:----|:----|:---|
| finally 블록에서 `close()`를 부른다 | 닫다가 난 예외. try 블록의 예외는 사라진다 | finally 블록이 예외로 끝나면 앞의 예외를 버린다 |
| try-with-resources | try 블록의 예외. 닫다가 난 예외는 억제된 예외로 붙는다 | 실패의 시작을 알려 주는 것은 처음 난 예외다 |

---

## 8. 예외 클래스와 원인

셋째 원리다. 예외 클래스도 클래스이므로 필요한 종류를 만들어 쓰고, 필드와 메서드를 둘 수 있다.

### 예외 클래스 만들기

| 바로 상속하는 클래스 | 갈래 | 이럴 때 고른다 | 왜 |
|:----|:----|:----|:---|
| `Exception` | checked 예외 | 부른 쪽이 다른 일을 할 수 있고, 그 대비를 빠뜨리지 않게 하려 한다 | 밖으로 나갈 수 있으면 선언에 적었는지를 컴파일러가 확인한다 |
| `RuntimeException` | unchecked 예외 | 부르는 코드를 고쳐야 없어지는 잘못이다 | 고칠 곳이 부르는 코드라서, 부르는 메서드마다 대비를 적게 하지 않는다 |

종류에 맞는 클래스를 따로 만들면 받는 쪽이 `catch`에 그 타입을 적어 그 실패만 골라 잡는다. 여러 실패를 모두 `Exception` 객체로 나타내면 `catch`에 적은 타입만으로는 그 실패들을 가려 잡을 수 없다.

```java
class FormException extends Exception {
  private final String text;

  FormException(String text,
      Throwable cause) {
    super("금액 칸: " + text, cause);
    this.text = text;
  }

  String text() {
    return text;
  }
}
```

`FormException`은 신청서의 금액 칸에 적힌 글을 수로 읽을 수 없다는 실패를 나타낸다. 적힌 글을 필드에 담았으므로, 받는 쪽은 메시지를 쪼개지 않고 `text()`로 그 글을 꺼낸다. `super(...)`의 둘째 인자는 원인이 될 예외다. `Exception`에는 메시지와 원인을 함께 받는 생성자가 있다.

### 바꾸어 던지기

```java
class Form {
  static int amount(String text)
      throws FormException {
    try {
      return Integer.parseInt(text);
    } catch (NumberFormatException e) {
      throw new FormException(text, e);
    }
  }
}
```

```java
String text = "5백";
try {
  int amount = Form.amount(text);
} catch (FormException e) {
  // e.text()는 "5백"
  // e.getMessage()는 "금액 칸: 5백"
  Throwable cause = e.getCause();
  boolean number = cause
      instanceof NumberFormatException;
  // number는 true
}
```

`Form.amount`를 부르는 쪽이 알아야 할 것은 금액 칸에 적힌 글이 잘못되었다는 것이다. `NumberFormatException`은 그 메서드가 안에서 `Integer.parseInt`를 썼다는 사정에서 나온 예외다. 그래서 `amount`는 그 예외를 잡아, 자기가 하는 일에 맞는 `FormException`으로 바꾸어 던진다. 이때 잡은 예외를 **원인**으로 넘긴다. `getCause()`는 원인으로 넘긴 예외 객체를 돌려준다. 여기에서는 `NumberFormatException` 객체이고, 받는 쪽은 그 종류와 메시지와 스택 트레이스를 볼 수 있다. 원인을 넘기지 않고 새 예외만 던지면 새 예외에서 앞선 예외를 따라갈 수 없어서, 실패가 어느 자리에서 무슨 일로 시작되었는지 알 수 없다.

같은 방법으로 checked 예외를 unchecked 예외로 바꾸어 던질 수도 있다. 그 checked 예외를 `throws`에 적을 수 없는 자리에서 쓴다. 부모 클래스의 메서드가 checked 예외를 하나도 적지 않았는데, 오버라이딩하는 메서드 안에서 checked 예외가 나는 경우가 그렇다.

### 다시 던지기

잡은 예외를 그대로 다시 던질 수 있다.

```java
class Counter {
  static int failed = 0;

  static int take(Account account,
      int amount)
      throws LowBalanceException {
    try {
      return account.withdraw(amount);
    } catch (LowBalanceException e) {
      failed++;
      throw e;
    }
  }
}
```

```java
Account account = new Account(100);
try {
  Counter.take(account, 500);
} catch (LowBalanceException e) {
  String where = e.getStackTrace()[0]
      .getMethodName();
  // where는 "withdraw"
}
// Counter.failed는 1
```

`take`는 실패한 횟수를 세는 일만 하고, 실패를 어떻게 다룰지는 부른 쪽에 맡긴다. `throw e;`로 나가는 것은 잡았던 그 객체다. 새로 만든 것이 아니므로 스택 트레이스도 `withdraw`에서 만들 때 적힌 그대로다.

| 방법 | 밖으로 나가는 것 | 왜 |
|:----|:----|:---|
| `throw e;` | 잡았던 객체 그대로다 | 이 자리에서 할 일만 하고 처리는 부른 쪽에 맡긴다 |
| `throw new FormException(text, e);` | 새 예외다. 잡았던 예외는 원인으로 들어 있다 | 부른 쪽이 아는 말로 실패를 알리고, 처음 난 일도 잃지 않는다 |

---

## 9. 실행을 따라가기

한 계좌에서 다른 계좌로 돈을 옮기는 `transfer`의 호출을 세 번 적은 프로그램이다. 세 원리가 한 프로그램에서 어떻게 맞물리는지 따라간다.

```java
// Follow.java
class LowBalanceException
    extends Exception {
  LowBalanceException(String message) {
    super(message);
  }
}

class Account {
  private int balance;

  Account(int balance) {
    this.balance = balance;
  }

  void deposit(int amount) {
    balance += amount;
  }

  void withdraw(int amount)
      throws LowBalanceException {
    if (balance < amount) {
      throw new LowBalanceException(
          "부족 " + (amount - balance));
    }
    balance -= amount;
  }
}

public class Follow {
  static int records = 0;

  static void transfer(Account from,
      Account to, int amount)
      throws LowBalanceException {
    try {
      from.withdraw(amount);
      to.deposit(amount);
    } finally {
      records++;
    }
  }

  public static void main(
      String[] args) {
    Account a = new Account(300);
    Account b = new Account(0);
    String result = "완료";
    try {
      transfer(a, b, 200);
      transfer(a, b, 200);
      transfer(a, b, 50);
    } catch (LowBalanceException e) {
      result = e.getMessage();
    }
    System.out.println(result);
  }
}
```

`a`가 가리키는 계좌를 가, `b`가 가리키는 계좌를 나라고 부르며 따라간다.

| 차례 | 자리 | 하는 일 | 그 뒤의 모습 | 왜 |
|:----|:----|:----|:----|:---|
| 1 | 첫째 `transfer(a, b, 200)` | 가에서 200을 빼고 나에 200을 넣는다. try 블록이 끝까지 실행되고 finally 블록이 실행된다 | 가는 100, 나는 200, `records`는 1이다 | finally 블록은 try 블록이 어떻게 끝나든 실행된다 |
| 2 | 둘째 `transfer`가 부른 `withdraw` | 잔액 100이 금액 200보다 적어 `LowBalanceException` 객체를 만들어 던진다 | `withdraw`가 끝난다. 가는 100 그대로다 | 던질 조건을 `balance`를 고치기 전에 확인했다 |
| 3 | `transfer`의 try 블록 | 예외가 `withdraw`를 부른 자리로 나온다. `to.deposit(amount)`를 건너뛴다 | 나는 200 그대로다 | 예외가 난 자리 뒤의 문장은 실행되지 않는다 |
| 4 | `transfer`의 finally 블록 | `records++`를 실행한다. 그다음에 예외가 `transfer` 밖으로 나간다 | `records`는 2다 | `transfer`에는 이 예외를 잡는 `catch`가 없고 finally 블록은 끝까지 실행되었다. 그래서 예외가 부른 쪽으로 나간다 |
| 5 | `main`의 try 블록 | 예외가 둘째 `transfer`를 부른 자리로 나온다. 셋째 `transfer(a, b, 50)`을 건너뛴다 | 가와 나는 그대로다 | try 블록의 남은 문장은 실행되지 않는다 |
| 6 | `main`의 catch 블록 | `e.getMessage()`가 돌려준 문자열을 `result`에 넣는다 | `result`는 `"부족 100"`이다 | `catch`에 적은 타입으로 던져진 객체를 다룰 수 있다 |
| 7 | `System.out.println(result);` | try 문의 다음 문장이 실행된다 | `main`이 끝까지 실행되고 프로그램이 끝난다 | 잡은 예외는 거기에서 끝난다 |

2번에서 6번까지 호출 스택은 이렇게 바뀐다.

```text
차례  호출 스택 (오른쪽이 위)
2     main ▶ transfer ▶ withdraw
        withdraw가 예외를 던진다
4     main ▶ transfer
        finally 블록을 실행하고 넘긴다
6     main
        catch가 잡는다
```

셋째 `transfer`는 가에 남은 100으로 치를 수 있는 금액인데도 실행되지 않았다. 둘째 호출의 예외가 try 블록 밖으로 나가면서 그 뒤에 적은 셋째 호출을 건너뛰었기 때문이다. 첫째 호출에서 옮긴 200은 그대로 남는다. 예외가 `main`에서 잡혔으므로 `main`은 끝까지 실행된다. `main`에서 try 문을 없애고 세 호출만 남긴 다음 `main`의 선언에 `throws LowBalanceException`을 적어도 컴파일된다. 그러면 예외는 `main` 밖으로 나가고 `System.out.println(result);`는 실행되지 않는다.

## 핵심 정리

| 항목 | 핵심 | 왜 |
|:----|:----|:---|
| 예외 | 하던 일을 이어 갈 수 없다는 신호다. 예외 객체를 던져서 알린다 | 돌려주는 값과 다른 길로 알리므로 값과 섞이지 않는다 |
| `throw` | `Throwable`이나 그 자손의 객체를 던진다. 하던 문장을 거기에서 멈추고, 잡는 곳을 찾는다 | 돌려줄 값을 만들 수 없을 때 `return`과 다른 길로 알린다 |
| 예외 객체 | 클래스가 종류를 알려 주고, 메시지와 스택 트레이스와 원인을 담을 수 있다 | 받는 곳이 무슨 일인지 알아야 할 일을 정한다 |
| 스택 트레이스 | 호출 스택의 자리를 적은 것이다. 이 장의 예외는 객체를 만들 때의 호출 스택을 적는다 | 종류와 메시지만으로는 코드의 자리를 알 수 없다 |
| JVM이 던지는 예외 | 정수를 0으로 나누거나, `null`인 참조로 인스턴스 메서드를 부르거나, 없는 칸의 번호를 적으면 JVM이 예외를 던진다 | 계산을 이어 갈 값이 없다 |
| `try`와 `catch` | try 블록에서 예외가 나면 남은 문장을 건너뛰고 맞는 catch 블록을 실행한다. catch 블록이 끝까지 실행되면 try 문의 다음 문장으로 간다 | 잡은 예외는 거기에서 끝난다. 예외가 난 자리로 돌아가지 않는다 |
| `catch`의 차례 | 위에서부터 견주어 맞는 첫 `catch` 하나만 실행한다. 조상 타입을 자손 타입보다 위에 적으면 컴파일되지 않는다 | 부모 타입의 `catch`는 자손 클래스의 예외도 잡는다 |
| 전파 | 메서드 안에서 잡히지 않고 밖으로 나온 예외는 그 메서드를 부른 자리로 넘어간다 | 무엇을 할지는 부른 쪽이 안다 |
| 받는 곳이 없을 때 | `main`에도 없으면 `main`이 거기에서 끝난다. `main`에서 시작한 실행 하나로 이루어진 프로그램은 거기에서 끝난다 | 실패를 처리한 곳이 없다 |
| 예외와 객체의 모습 | 예외가 나도 그 전에 마친 대입은 취소되지 않는다. `withdraw`는 던질 조건을 잔액을 고치기 전에 확인한다 | 예외를 받은 쪽이 호출하기 전의 모습 그대로인 계좌를 이어서 쓴다 |
| checked 예외 | `Throwable`과 그 자손 가운데 `RuntimeException`의 갈래와 `Error`의 갈래를 뺀 것이다. 메서드 밖으로 나갈 수 있으면 `throws`에 적어야 컴파일된다 | 부른 쪽이 대비를 빠뜨린 코드를 실행하기에 앞서 찾는다 |
| unchecked 예외 | `RuntimeException`과 `Error`와 그 자손들이다. 잡거나 `throws`에 적었는지를 컴파일러가 확인하지 않는다 | 여러 식에서 날 수 있는 예외를 선언마다 적게 해도 알려 주는 것이 없다 |
| `throws` | 메서드 밖으로 나갈 수 있는 예외를 선언에 적는다. 예외를 던지는 것은 `throw`이고, `throws`는 선언이다. 부르는 자리에서 컴파일러는 본문이 아니라 이 선언을 본다 | 부르는 쪽이 본문을 읽지 않고 대비한다 |
| 빈 catch 블록 | 컴파일되고 예외는 잡힌 것이 된다. 뒤의 코드는 실패를 모른 채 실행된다 | 컴파일러는 잡은 다음에 실패에 맞는 일을 했는지까지 따지지 않는다 |
| 오버라이딩과 `throws` | 적는 checked 예외는 부모 클래스의 메서드가 적은 예외이거나 그 자손이어야 한다. 줄이거나 빼는 것은 된다 | 부모 타입의 변수로 부르는 코드는 부모 클래스의 선언만 보고 대비한다 |
| `finally` | try 블록이 끝까지 실행되든, `return`으로 끝나든, 예외로 끝나든 실행된다 | 어떻게 끝나든 해야 하는 일을 한 곳에 적는다 |
| finally 블록의 `return` | 돌려주려던 값과 나가려던 예외를 버린다 | finally 블록이 `return`이나 `throw`로 끝나면 그것이 try 문이 끝나는 방법이 된다 |
| try-with-resources | `try` 뒤의 괄호에 적은 자원의 `close()`를 블록을 벗어날 때 부른다. 연 차례의 거꾸로 부르고, catch 블록과 finally 블록은 그 뒤에 실행된다 | 닫는 일을 빠뜨릴 수 없다 |
| 억제된 예외 | try-with-resources에서 예외가 나가는 동안 자원을 닫다가 또 예외가 나면, 먼저 난 예외가 나가고 나중에 난 예외는 거기에 붙는다 | 실패의 시작을 알려 주는 예외를 지킨다 |
| 예외 클래스 | `Exception`을 바로 상속하면 checked 예외, `RuntimeException`을 바로 상속하면 unchecked 예외다. 필드와 메서드를 둘 수 있다 | 받는 쪽이 종류로 골라 잡고, 값은 메시지를 쪼개지 않고 꺼낸다 |
| 원인 | 잡은 예외를 새 예외의 생성자에 넘겨 함께 던진다 | 예외를 바꾸어 던져도 새 예외에서 앞선 예외를 따라갈 수 있다 |

{{< callout type="info" >}}
**용어 정리**
- **예외**: 실행하다가 하던 일을 이어 갈 수 없게 되었다는 신호. 예외 객체를 던져서 알린다
- **던진다**: `throw` 문이나 JVM이 예외 객체를 내놓아 하던 실행을 멈추는 것
- **잡는다**: `catch`가 예외를 받아 전파를 끝내는 것
- **`Throwable`**: 던질 수 있는 객체의 계층에서 맨 위에 있는 클래스. 이 클래스와 그 자손의 객체만 던질 수 있다
- **`Error`**: 프로그램이 회복해 이어 가기를 기대하기 어려운 문제를 나타내는 클래스
- **`Exception`**: 프로그램이 받아서 처리할 수 있는 일을 나타내는 클래스
- **`RuntimeException`**: `Exception`의 자식 클래스. 여러 식을 계산하다가 생길 수 있는 예외와, 받은 값이 조건에 맞지 않을 때 던지는 예외가 이 갈래에 든다
- **checked 예외**: 메서드 밖으로 나갈 수 있으면 `throws`에 적었는지 컴파일러가 확인하는 예외. `Throwable`과 그 자손 가운데 `RuntimeException`의 갈래와 `Error`의 갈래를 뺀 것이다
- **unchecked 예외**: 컴파일러가 그 확인을 하지 않는 예외. `RuntimeException`과 `Error`와 그 자손들이다
- **`try` 문**: `try` 뒤의 블록에 catch 블록이나 finally 블록을 붙이거나, `try` 뒤의 괄호에 자원을 적은 문장
- **`throws`**: 메서드나 생성자 밖으로 나갈 수 있는 예외를 선언에 적는 자리
- **전파**: 메서드 안에서 잡히지 않은 예외가 그 메서드를 부른 자리로 나가는 것
- **메시지**: 예외의 사정을 적은 문자열. `getMessage()`로 읽는다
- **스택 트레이스**: 호출 스택의 자리를 적은 것. 이 장의 예외는 객체를 만들 때의 호출 스택을 적는다. `getStackTrace()`로 읽는다
- **`finally` 블록**: try 블록이 어떻게 끝나든 실행되는 블록
- **자원**: 쓰고 나서 닫아야 하는 것
- **`AutoCloseable`**: `close()` 메서드 하나를 정한 인터페이스. 타입이 이것이거나, 이것을 구현하거나 상속한 것인 변수를 try-with-resources에 적는다
- **try-with-resources**: `try` 뒤의 괄호에 적은 자원의 `close()`를 블록을 벗어날 때 부르는 try 문
- **억제된 예외**: 먼저 난 예외가 나가는 동안 자원을 닫다가 난 예외. try-with-resources가 먼저 난 예외에 붙이고, `getSuppressed()`로 읽는다
- **원인**: 어떤 예외를 낳은 바로 앞의 예외. 생성자에 넘기고 `getCause()`로 읽는다
- **다시 던지기**: 잡은 예외 객체를 `throw e;`로 그대로 던지는 것
{{< /callout >}}
