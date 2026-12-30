---
title: "Chapter 13. 쓰레드 (Thread)"
description: "스레드마다 호출 스택이 따로 있고 힙의 객체는 참조를 가진 스레드들이 함께 쓴다는 것, 스레드들이 실행되는 차례도 쓴 값이 보이는지도 정해져 있지 않다는 것, synchronized가 쓰는 락은 객체마다 하나씩 있고 한 번에 한 스레드만 쥔다는 것을 바탕으로 Runnable과 Thread, start와 run, sleep과 join, 스레드의 상태, interrupt, 데몬 스레드, 사라지는 갱신, synchronized, volatile, wait와 notifyAll, 교착 상태, Lock과 Condition, AtomicInteger, ExecutorService와 Future를 정리한다"
summary: "가게의 칠판과 분필, 프로세스와 스레드, start와 run, sleep과 join, interrupt, 데몬 스레드, 사라지는 갱신, synchronized, volatile, wait와 notifyAll, 교착 상태, Lock과 AtomicInteger, 스레드 풀"
date: 2026-01-08
weight: 13
---

스레드를 쓰는 코드에서는 이상해 보이는 일을 몇 가지 만난다. `run()`을 부르면 적어 둔 일이 실행되는데 새 스레드는 생기지 않는다. 두 스레드가 같은 변수에 `count++`를 십만 번씩 실행했는데 결과가 이십만보다 작다. 다른 스레드에서 난 예외를 `main`의 `catch`가 잡지 못하고, `main`이 끝났는데 프로그램이 끝나지 않는다. 스레드를 기다리게 하고 깨우는 `wait()`와 `notify()`는 `Thread`가 아니라 `Object`에 선언되어 있다. 이 일들은 세 가지 원리에서 나온다.

첫째, **스레드마다 호출 스택이 따로 있고, 힙의 객체는 그 참조를 가진 스레드들이 함께 쓴다.** 지역 변수와 매개변수는 호출 스택에 있으므로 스레드마다 따로 있다. 객체는 힙에 있고, 그 객체의 참조를 가진 스레드는 어느 것이든 그 객체의 변수를 읽고 쓸 수 있다. 그래서 `run()`을 직접 부르면 부른 스레드의 호출 스택에서 실행되고, 예외는 그것이 난 스레드의 호출 스택만 거슬러 올라간다. 스레드를 여럿 쓸 때 생기는 문제는 함께 쓰는 객체에서 생긴다.

둘째, **스레드들이 어떤 차례로 실행되는지도, 한 스레드가 쓴 값이 다른 스레드에 보이는지도 정해져 있지 않다.** 스레드 하나만 놓고 보면 문장들은 적힌 차례대로 실행한 것과 같은 결과를 낸다. 서로 다른 스레드의 문장이 어떤 차례로 섞이는지는 프로그램이 정하지 못하고, 실행할 때마다 다를 수 있다. 문장 하나로 적은 `count++`의 중간에도 다른 스레드가 끼어든다. 한 스레드가 변수에 쓴 값이 다른 스레드에 보인다는 것도 약속이 있는 자리에서만 성립한다. 필요한 차례와 약속은 프로그램이 만들어야 한다. 다른 스레드가 끝나기를 기다리고, 중간에 끼어들지 못하게 막고, 조건이 맞을 때까지 기다리는 것이 그 방법이다.

셋째, **`synchronized`가 쓰는 락은 객체마다 하나씩 있고, 한 번에 한 스레드만 쥔다.** `synchronized`는 객체의 락을 쥐어야 실행되는 구간을 만든다. 같은 객체의 락을 쥐어야 하는 구간끼리는 서로 끼어들지 못하고, 다른 객체의 락을 쓰는 구간은 서로를 막지 않는다. 락이 객체에 있으므로 락을 놓고 기다리는 `wait()`도, 기다리는 스레드를 깨우는 `notify()`도 객체의 메서드다. 두 스레드가 두 객체의 락을 서로 다른 차례로 쥐면 둘 다 끝없이 기다릴 수 있다.

---

## 1. 가게의 칠판과 분필

가게에 점원이 둘 있다. 점원은 저마다 수첩을 하나씩 가지고 있고, 가게 벽에는 칠판이 하나 걸려 있다. 칠판에는 그날 판 개수가 적혀 있다. 물건을 하나 판 점원은 정해진 절차대로 칠판을 고친다.

```text
┌────── 하나 팔았을 때의 절차 ───────┐
│ 1 칠판의 수를 수첩에 옮겨 적는다   │
│ 2 수첩의 수에 1을 더한다           │
│ 3 수첩의 수를 칠판에 적는다        │
└────────────────────────────────────┘
```

수첩은 점원마다 따로 있어서, 한 점원이 수첩에 적은 것을 다른 점원은 보지 못한다. 칠판은 하나뿐이고 두 점원이 함께 읽고 쓴다.

점원이 절차를 처음부터 끝까지 쉬지 않고 해낸다는 약속은 없다. 가게 주인은 한 점원을 멈춰 세우고 다른 점원에게 일을 시킬 수 있다. 주인은 절차의 어느 단계 뒤에서든 점원을 멈춰 세울 수 있고, 점원은 자기가 언제 멈추게 될지 모른다. 멈췄던 점원은 멈춘 자리에서 일을 잇는다.

칠판에 7이 적혀 있을 때 두 점원이 물건을 하나씩 팔았다고 하자. 주인이 두 점원을 한 단계씩 번갈아 일하게 하면 이렇게 된다.

```text
┌───── 두 점원이 번갈아 일한 날 ─────┐
│ 단계  점원 가    점원 나    칠판   │
│                             7      │
│ 1     수첩 7                7      │
│ 1                수첩 7     7      │
│ 2     수첩 8                7      │
│ 2                수첩 8     7      │
│ 3     칠판에 8              8      │
│ 3                칠판에 8   8      │
└────────────────────────────────────┘
```

두 점원이 하나씩 팔았는데 칠판의 수는 1만 늘었다. 두 점원 모두 절차를 어기지 않았다. 점원 나가 칠판에서 7을 옮겨 적은 것은 점원 가가 8을 적기 전이고, 점원 나의 수첩에 적힌 7은 그 뒤에 칠판이 바뀌어도 그대로다. 주인이 점원 가에게 세 단계를 다 마치게 한 뒤에 점원 나를 일하게 한 날에는 칠판이 9가 된다. 같은 절차가 주인이 정한 차례에 따라 다른 결과를 낸다.

가게는 칠판 옆에 분필을 하나만 둔다. 칠판을 읽거나 쓰려는 점원은 먼저 분필을 쥐어야 하고, 분필이 없으면 분필이 돌아올 때까지 칠판 앞에서 기다린다. 분필을 쥔 점원은 세 단계를 다 마친 뒤에 분필을 내려놓는다. 주인이 점원 가를 둘째 단계 뒤에 멈춰 세워도 분필은 점원 가의 손에 있으므로, 점원 나는 첫째 단계를 시작하지 못한다. 칠판을 읽기만 하는 점원도 분필을 쥐어야 한다. 분필을 쥐고 읽은 수는 어느 점원도 절차의 중간에 있지 않을 때의 수다. 칠판에 적힌 수가 여럿이고 한꺼번에 고쳐야 한다면, 분필 없이 읽는 점원은 그 가운데 일부만 고쳐진 칠판을 볼 수 있다.

물건이 없으면 팔 수 없으므로 가게에는 재고를 적는 칠판도 있다. 재고가 0이면 점원은 재고가 들어오기를 기다려야 한다. 점원이 재고 칠판의 분필을 쥔 채 기다리면, 물건을 채우러 온 사람이 분필을 쥘 수 없어서 칠판을 고치지 못한다. 점원은 재고가 늘기를 기다리고, 채우는 사람은 분필을 기다린다. 그래서 기다리는 점원은 칠판 옆의 의자에 앉으면서 분필을 내려놓는다. 앉는 일과 내려놓는 일이 한 동작이어서, 분필을 내려놓고 앉기 전에 종이 울리는 일은 없다. 채우는 사람은 분필을 쥐고 칠판을 고치고, 종을 친 뒤에 분필을 내려놓는다. 종소리를 들은 점원은 의자에서 일어나 분필이 돌아오기를 기다렸다가 다시 쥐고, 칠판을 다시 읽는다. 다른 점원이 먼저 일어나 그 물건을 팔았을 수 있기 때문이다.

분필은 칠판마다 하나씩 있다. 판매 칠판과 재고 칠판을 함께 고쳐야 하는 일이 있다고 하자. 점원 가는 판매 칠판의 분필을 쥐고 재고 칠판의 분필을 기다리고, 점원 나는 재고 칠판의 분필을 쥐고 판매 칠판의 분필을 기다린다. 둘 다 쥔 분필을 내려놓지 않으므로 둘 다 끝없이 기다린다. 가게는 분필 둘이 필요한 일을 할 때는 재고 칠판의 분필부터 쥔다는 규칙을 둔다. 이 규칙을 따르는 점원들 가운데 재고 칠판의 분필을 쥐지 못한 점원은 판매 칠판의 분필도 쥐고 있지 않으므로, 서로가 쥔 분필을 기다리는 일이 생기지 않는다.

이 장에서 다루는 것은 이 가게에 있는 것들이다.

| 가게 | 자바 | 왜 |
|:----|:----|:---|
| 점원 | 스레드 | 절차를 따라 일하는 흐름이 여럿이다 |
| 수첩 | 호출 스택에 있는 지역 변수 | 스레드마다 따로 있어서 다른 스레드가 보지 못한다 |
| 칠판 | 힙에 있는 객체의 변수 | 하나를 여러 스레드가 함께 읽고 쓴다 |
| 주인 | 스케줄러 | 어느 스레드가 언제 실행되는지를 프로그램 바깥에서 정한다 |
| 분필 | `synchronized`가 쓰는 객체의 락 | 한 번에 한 스레드만 쥔다 |
| 의자와 종 | `wait()`와 `notifyAll()` | 락을 놓고 기다려야 조건을 바꿀 스레드가 들어온다 |
| 분필을 쥐는 차례 | 락을 얻는 차례 | 차례가 엇갈리면 서로 기다린다 |

가게와 자바가 다른 데가 하나 있다. 가게에서는 칠판에 다 적은 수가 칠판 앞에 선 누구에게나 보인다. 자바에서는 한 스레드가 변수에 쓴 값이 다른 스레드에 보인다는 것도 약속이 있는 자리에서만 성립한다(9절). 분필에 해당하는 락은 그 약속도 함께 준다.

---

## 2. 프로세스와 스레드

### 프로세스 안의 실행 흐름

실행 중인 프로그램을 **프로세스**라 한다. 운영체제는 프로세스마다 메모리를 따로 떼어 준다. 프로세스 안에서 코드를 차례로 실행하는 흐름 하나를 **스레드**라 한다. 프로세스에는 스레드가 하나 이상 있다. `java` 명령으로 프로그램을 실행하면 JVM 프로세스가 하나 만들어지고, 그 안의 스레드 하나가 `main` 메서드를 부른다. 이 장에서는 이 스레드를 `main` 스레드라 적는다.

```java
Thread me = Thread.currentThread();
```

스레드 하나는 `Thread` 객체 하나로 나타낸다. `Thread.currentThread()`는 이 문장을 실행하고 있는 스레드의 `Thread` 객체를 돌려준다. `main` 메서드에 적은 이 문장에서 `me`에 들어가는 것은 `main` 스레드를 나타내는 객체다.

### 따로 있는 것과 함께 쓰는 것

```text
┌─────────── JVM 프로세스 ───────────┐
│ main 스레드      스레드 t          │
│ ┌────────────┐   ┌────────────┐    │
│ │ 호출 스택  │   │ 호출 스택  │    │
│ └────────────┘   └────────────┘    │
├────────────────────────────────────┤
│ 힙의 객체, 클래스 변수             │
│   두 스레드가 함께 쓴다            │
└────────────────────────────────────┘
```

메서드를 부르면 그 호출의 매개변수와 지역 변수를 둘 자리가 호출 스택에 쌓인다. 호출 스택은 스레드마다 하나씩 있다. 그래서 두 스레드가 같은 메서드를 실행하고 있어도 그 메서드의 지역 변수는 스레드마다 따로 있다. 객체는 힙에 만들어지고, 힙은 JVM 안의 스레드들이 함께 쓴다. 첫째 원리다.

| 변수 | 스레드 사이에서 | 왜 |
|:----|:----|:---|
| 지역 변수, 매개변수 | 스레드마다 따로 있다 | 호출 스택에 있고, 호출 스택은 스레드마다 하나다 |
| 인스턴스 변수 | 그 객체의 참조를 가진 스레드들이 함께 쓴다 | 객체는 힙에 있고, 참조를 가진 스레드는 어느 것이든 그 객체에 닿는다 |
| 클래스 변수 | 그 클래스를 쓰는 스레드들이 함께 쓴다 | 클래스에 하나뿐이다 |

지역 변수에 든 것이 참조라면, 스레드마다 따로 있는 것은 참조를 담은 변수다. 그 참조가 가리키는 객체는 힙에 있다. 두 스레드의 지역 변수가 같은 객체를 가리키면 두 스레드는 그 객체를 함께 쓴다.

### 실행되는 차례

컴퓨터에서 명령을 실행하는 부분이 CPU이고, CPU 안에서 명령을 실행하는 단위 하나를 **코어**라 한다. 코어는 하나일 수도 여럿일 수도 있다. 어느 스레드를 어느 코어에서 언제 실행시킬지는 프로그램 바깥에 있는 **스케줄러**가 정한다. 스케줄러는 실행되던 스레드를 멈추고 다른 스레드를 실행시킬 수 있다. 그 일은 문장과 문장 사이에서만 일어나지 않고 문장 하나의 중간에서도 일어난다. 코어가 여럿이면 여러 스레드가 같은 시각에 실행될 수 있다. 어느 쪽이든, 어느 스레드가 언제 얼마만큼 실행되는지를 프로그램은 정하지 못한다. 둘째 원리다.

실행되는 동안이 서로 겹치는 흐름이 여럿 있는 것을 **병행**이라 하고, 그 가운데 여러 흐름이 같은 시각에 실행되는 것을 **병렬**이라 한다. 코어가 하나뿐이어도 스레드들이 번갈아 실행되면 병행이다.

스레드를 여럿으로 나누어 얻는 것은 두 가지다.

| 일의 성격 | 스레드를 나누어 얻는 것 | 왜 |
|:----|:----|:---|
| 기다림이 섞인 일 | 한 스레드가 기다리는 동안 다른 스레드가 일한다 | 실행 흐름이 스레드마다 따로여서, 한 스레드의 기다림이 다른 스레드를 멈추지 않는다 |
| 여러 조각으로 나눌 수 있는 계산 | 코어가 여럿이면 조각들을 같은 시각에 계산할 수 있다 | 여러 코어가 서로 다른 스레드를 같은 시각에 실행할 수 있다 |

기다림이 섞인 일은 사람의 입력이나 다른 컴퓨터의 응답을 기다려야 이어지는 일이다. 얻는 것이 있는 만큼 치르는 것도 있다. 스레드들이 객체를 함께 쓰면 7절부터 다루는 문제가 생긴다.

---

## 3. 스레드를 만들고 시작하기

### Runnable: 할 일을 적은 객체

스레드에 시킬 일은 `Runnable` 인터페이스를 구현한 클래스의 `run()`에 적는다. `Runnable`에 선언된 추상 메서드는 `run()` 하나다.

```java
class Hello implements Runnable {
  Thread by;

  @Override
  public void run() {
    by = Thread.currentThread();
  }
}
```

`Hello`의 `run()`은 자기를 실행하고 있는 스레드의 `Thread` 객체를 인스턴스 변수 `by`에 넣는다. `Hello` 객체는 할 일을 적은 객체이고 스레드가 아니다. 스레드는 `Thread` 객체로 나타낸다. `Thread`의 생성자에 `Runnable` 객체를 넘기고 `start()`를 부르면 새 스레드가 시작된다. 새 스레드는 그 `Thread` 객체의 `run()`을 부르고, `Thread`의 `run()`은 생성자로 넘겨받은 `Runnable` 객체의 `run()`을 부른다.

```java
Hello job = new Hello();
Thread t = new Thread(job);
t.start();
t.join();
boolean onT = job.by == t;
// onT는 true
```

`job.by`에 든 것은 `t`다. `Hello`의 `run()`을 실행한 것이 `Thread` 객체 `t`가 나타내는 스레드라는 뜻이다. 이 장에서는 이 스레드를 `t`의 스레드라 적는다. `t`의 `run()`이 끝나면 `t`의 스레드가 끝난다. `t.join()`은 `t`의 스레드가 끝날 때까지 `main` 스레드를 기다리게 한다(4절).

`join()`은 checked 예외를 던질 수 있는 메서드다(5절). 이 장의 코드 조각은 선언에 `throws Exception`을 적은 `main` 메서드 안에 있다고 보고 읽는다.

### start()와 run()

`run()`은 메서드이므로 직접 부를 수도 있다.

```java
Thread me = Thread.currentThread();
Hello job = new Hello();
Thread t = new Thread(job);
t.run();
boolean onMe = job.by == me;
// onMe는 true
t.start();
t.join();
boolean onT = job.by == t;
// onT는 true
```

`t.run()`은 메서드 호출이다. 부른 스레드인 `main` 스레드의 호출 스택에 `run()`의 자리가 쌓이고, `run()`이 끝나야 다음 문장으로 간다. 새 스레드는 생기지 않는다. 그래서 `t.run()` 뒤의 `job.by`에는 `main` 스레드의 객체가 들어 있다. `job.run()`이라고 적어도 같다.

```text
┌──────── t.run()을 부른 때 ─────────┐
│ main 스레드의 호출 스택            │
│   main ▶ Thread.run ▶ Hello.run    │
└────────────────────────────────────┘
```

`t.start()`는 새 스레드를 시작시킨다. `t`의 `run()`을 부르는 것은 새 스레드다. 새 스레드에는 호출 스택이 따로 있고, `run()`의 자리는 `main`의 자리 위가 아니라 그 호출 스택에 쌓인다. 첫째 원리다.

```text
┌─────── t.start()를 부른 뒤 ────────┐
│ main 스레드의 호출 스택            │
│   main                             │
│ t의 스레드의 호출 스택             │
│   Thread.run ▶ Hello.run           │
└────────────────────────────────────┘
```

| 부르는 것 | 일어나는 일 | 왜 |
|:----|:----|:---|
| `t.run()` | 부른 스레드가 `run()`을 실행한다. `run()`이 끝난 뒤에 다음 문장으로 간다 | 메서드 호출이다. 부른 스레드의 호출 스택에 쌓인다 |
| `t.start()` | 새 스레드가 시작되고, 그 스레드가 `run()`을 부른다. `start()`는 `run()`이 끝나기를 기다리지 않고 돌아온다 | 새 스레드에는 호출 스택이 따로 있다 |

`start()`는 `Thread` 객체 하나에 한 번만 부를 수 있다.

```java
Thread t = new Thread(new Hello());
t.start();
t.join();
t.start();
// 둘째 start()에서
// IllegalThreadStateException이
// 난다
```

`start()`를 부른 적이 있는 `Thread` 객체에 `start()`를 다시 부르면 예외가 난다. 그 스레드가 실행되고 있든 끝났든 같다. 끝난 스레드를 다시 시작하는 방법은 없다. 같은 일을 다시 시키려면 `Thread` 객체를 새로 만든다. 할 일을 적은 `Runnable` 객체는 새 `Thread` 객체에 다시 넘길 수 있다.

### 어느 문장이 먼저인가

```java
class Printer implements Runnable {
  String word;

  Printer(String word) {
    this.word = word;
  }

  @Override
  public void run() {
    for (int i = 0; i < 3; i++) {
      System.out.println(word + i);
    }
  }
}
```

```java
Thread a =
    new Thread(new Printer("가"));
Thread b =
    new Thread(new Printer("나"));
a.start();
b.start();
System.out.println("main");
```

이 코드는 일곱 줄을 찍는다. 정해져 있는 것과 정해져 있지 않은 것을 나누면 이렇다.

| 물음 | 답 | 왜 |
|:----|:----|:---|
| `가0`과 `가1` 가운데 어느 것이 먼저 찍히는가 | `가0`이다 | 둘을 한 스레드가 찍는다. 스레드 하나만 놓고 보면 적힌 차례대로 실행한 것과 같은 결과가 나온다 |
| `가1`과 `나0` 가운데 어느 것이 먼저 찍히는가 | 정해져 있지 않다 | 서로 다른 스레드가 찍는다 |
| `main`은 몇째 줄에 찍히는가 | 정해져 있지 않다 | `start()`는 새 스레드가 일을 마치기를 기다리지 않는다 |
| `b.start()`를 부르기 전에 `가0`이 찍힐 수 있는가 | 있다 | `a.start()`를 부른 뒤로 `a`의 스레드는 `main` 스레드와 따로 실행된다. `a.start()`가 돌아오기 전에 `run()`이 시작될 수도 있다 |

한 번 실행해서 본 차례가 다음 실행에서도 나온다는 약속은 없다. 스레드를 시작한 차례도 실행되는 차례를 정해 주지 않는다. 둘째 원리다. `main` 메서드가 끝난 뒤에도 `a`의 스레드와 `b`의 스레드는 `run()`을 끝까지 실행한다(6절).

### Thread를 상속하는 방법

`Thread`를 상속한 클래스에서 `run()`을 오버라이딩해도 할 일을 적을 수 있다.

```java
class Hi extends Thread {
  String by;

  @Override
  public void run() {
    by = getName();
  }
}
```

```java
Hi t = new Hi();
t.setName("hi");
t.start();
t.join();
// t.by는 "hi"
```

`Hi` 객체는 그 자체가 `Thread` 객체다. `run()` 안의 `getName()`은 `this.getName()`이고, `this`는 `start()`로 시작된 그 스레드를 나타내는 객체다. `setName`은 스레드에 이름을 붙인다. `Thread` 클래스도 `Runnable`을 구현한 클래스이고, 생성자로 받은 `Runnable` 객체의 `run()`을 부르는 `run()`을 가지고 있다. `Hi`는 `Thread`에서 물려받은 그 `run()`을 오버라이딩했다. 새 스레드가 부르는 것은 `Thread` 객체의 `run()`이므로, `Hi` 객체의 스레드가 시작되면 오버라이딩한 `run()`이 실행된다.

| 방법 | 할 일을 적는 곳 | 왜 |
|:----|:----|:---|
| `Runnable`을 구현한다 | 그 클래스의 `run()`. 객체를 `Thread`의 생성자에 넘긴다 | 할 일을 적은 객체와 스레드를 나타내는 객체가 따로다. 그 클래스는 다른 클래스를 상속할 수 있고, 그 객체를 스레드 풀에도 넘길 수 있다(13절) |
| `Thread`를 상속한다 | 오버라이딩한 `run()` | 새 스레드가 부르는 것은 `Thread` 객체의 `run()`이다. 클래스는 하나만 상속할 수 있으므로 이 클래스는 다른 클래스를 상속하지 못한다 |

한 자리에서만 쓰는 일은 익명 클래스로 적을 수 있다.

```java
Thread t = new Thread(new Runnable() {
  @Override
  public void run() {
    System.out.println("익명 클래스");
  }
});
t.start();
t.join();
```

---

## 4. 기다리기: sleep과 join

### sleep: 정한 시간쯤 쉰다

`Thread.sleep(1000)`은 이 문장을 실행한 스레드를 1000밀리초쯤 쉬게 한다. 쉬는 동안 그 스레드는 실행되지 않는다. 쉬는 길이는 시계와 스케줄러가 맞출 수 있는 만큼만 정확하다. `sleep`은 클래스 메서드이고, 쉬는 것은 `sleep`을 부른 스레드다. 다른 스레드를 쉬게 하는 메서드는 없다. `Thread` 타입의 변수 `t`로 `t.sleep(1000)`이라고 적어도 쉬는 것은 `t`의 스레드가 아니라 그 문장을 실행한 스레드다.

`sleep`은 checked 예외인 `InterruptedException`을 던질 수 있다(5절). 그래서 `sleep`을 부르는 메서드는 이 예외를 잡거나 선언의 `throws`에 적어야 한다. `Runnable`의 `run()`은 선언에 `throws`가 없으므로, `run()` 안에서 `sleep`을 부르면 그 안에서 잡아야 한다.

다른 스레드가 일을 마쳤으리라 짐작하고 `sleep`으로 시간을 보내는 코드는 둘째 원리에 어긋난다. 그 시간 안에 다른 스레드가 일을 마친다는 약속이 없고, 마쳤더라도 그 스레드가 쓴 값이 보인다는 약속이 `sleep`에는 없다(9절). 다른 스레드가 끝나기를 기다리는 방법은 `join()`이다.

### join: 끝나기를 기다린다

```java
class Sum implements Runnable {
  int total;

  @Override
  public void run() {
    for (int i = 1; i <= 100; i++) {
      total += i;
    }
  }
}
```

```java
Sum job = new Sum();
Thread t = new Thread(job);
t.start();
t.join();
// job.total은 5050
```

`t.join()`을 부른 스레드는 `t`의 스레드가 끝날 때까지 기다린다. `t`의 스레드가 이미 끝났거나 시작된 적이 없으면 기다리지 않고 돌아온다. 시작된 스레드에 부른 `join()`이 돌아온 뒤에는 그 스레드가 끝나 있고, 그 스레드가 변수에 넣은 값이 `join()`을 부른 스레드에 보인다(9절). 끝났다는 것이 일을 다 해냈다는 뜻은 아니다. 예외로 끝난 스레드에도 `join()`은 돌아온다(6절). `t.join()`을 지우면 `job.total`을 읽을 때 `t`의 스레드는 덧셈을 시작하지 않았을 수도, 하는 중일 수도, 마쳤을 수도 있다.

`t.join(1000)`처럼 0보다 큰 시간을 넘기면 그 시간쯤까지만 기다린다. 0을 넘기면 시간을 정하지 않은 `join()`과 같다. 시간을 넘긴 `join`이 돌아왔다고 해서 `t`의 스레드가 끝났다는 뜻은 아니다. 끝났는지는 `t.isAlive()`로 묻는다. `isAlive()`는 스레드가 시작되었고 끝나지 않았으면 `true`를 돌려준다.

| 메서드 | 기다리는 스레드 | 기다림이 끝나는 때 | 왜 |
|:----|:----|:----|:---|
| `Thread.sleep(ms)` | 부른 스레드 | 그 시간쯤이 지났을 때 | 클래스 메서드다. 부른 스레드를 쉬게 한다 |
| `t.join()` | 부른 스레드 | `t`의 스레드가 끝났을 때 | 다른 스레드가 끝난 뒤에 이어서 할 일의 차례를 만든다 |
| `t.join(ms)`, `ms`가 0보다 클 때 | 부른 스레드 | `t`의 스레드가 끝났거나 그 시간쯤이 지났을 때 | 끝없이 기다리지 않게 한다 |

세 메서드 모두 `InterruptedException`을 던질 수 있다. 기다림이 인터럽트 때문에 끝날 때 던진다(5절).

### 스레드의 상태

`getState()`는 스레드의 상태를 열거형 `Thread.State`의 상수로 돌려준다.

```java
Thread t = new Thread(new Sum());
// t.getState()는 NEW
// t.isAlive()는 false
t.start();
t.join();
// t.getState()는 TERMINATED
// t.isAlive()는 false
```

```text
┌────────── 스레드의 상태 ───────────┐
│ NEW             시작되기 전        │
├────────────────────────────────────┤
│ RUNNABLE        시작되어 끝나기 전 │
│ BLOCKED         이 네 상태 사이를  │
│ WAITING         오간다             │
│ TIMED_WAITING                      │
├────────────────────────────────────┤
│ TERMINATED      끝난 뒤            │
└────────────────────────────────────┘
```

시작된 스레드는 끝날 때까지 가운데 네 상태 사이를 오간다.

| 상태 | 그 스레드는 | 왜 |
|:----|:----|:---|
| `NEW` | 만들어졌고 시작되지 않았다 | `Thread` 객체를 만드는 것과 스레드를 시작하는 것은 다른 일이다 |
| `RUNNABLE` | 실행되고 있거나, 실행될 차례를 기다린다 | 둘 가운데 어느 쪽인지는 스케줄러가 정한다 |
| `BLOCKED` | `synchronized` 구간에 들어가려고 객체의 락을 기다린다. `wait()`에서 깨어나 그 락을 다시 얻으려고 기다리는 스레드도 그렇다(10절) | `synchronized`가 쓰는 락을 기다리는 스레드를 가리키는 상태다(8절) |
| `WAITING` | 시간을 정하지 않고 기다린다. `join()`, `wait()`를 부른 스레드가 그렇다 | 시간이 지나는 것만으로는 기다림이 끝나지 않는다 |
| `TIMED_WAITING` | 시간을 정해 기다린다. `sleep(ms)`나 0보다 큰 시간을 넘긴 `join(ms)`, `wait(ms)`로 기다리는 스레드가 그렇다 | 다른 일이 없어도 시간이 지나면 기다림이 끝난다 |
| `TERMINATED` | 끝났다 | `run()`이 끝까지 실행되었거나 예외로 끝났다. 다시 시작하지 못한다 |

`getState()`가 돌려준 값은 그 스레드가 실행을 이어 가는 동안 달라진다. 값을 읽은 뒤 그 값으로 무엇을 하려는 때에는 상태가 이미 달라졌을 수 있다. 그래서 다른 스레드의 상태를 읽어 다음에 할 일을 정하는 코드는 둘째 원리에 어긋난다. 위 코드에서 두 값이 정해져 있는 것은, `start()`를 부르기 전의 스레드는 `NEW`에서 달라지지 않고, 시작된 스레드에 부른 `join()`이 돌아온 뒤의 스레드는 `TERMINATED`에서 달라지지 않기 때문이다.

---

## 5. interrupt: 멈춰 달라고 알리기

### 인터럽트 상태

실행되고 있는 스레드를 다른 스레드가 바깥에서 끊어 버린다고 해 보자. 그 스레드가 어느 문장을 실행하다가 끊길지 정해져 있지 않고, 객체를 고치던 도중에 끊긴 스레드는 그 객체를 고치다 만 채로 남긴다. 그 객체는 다른 스레드도 쓴다. 그래서 `interrupt()`는 멈춰 달라고 알리기만 한다. 알림을 받고 멈출지, 어디에서 멈출지는 알림을 받은 스레드의 코드가 정한다.

스레드마다 **인터럽트 상태**라는 표시가 하나씩 있다. `t.interrupt()`는 `t`의 스레드의 인터럽트 상태를 켠다. `isInterrupted()`는 이 표시가 켜져 있는지를 돌려준다. 다른 스레드가 켠 표시는 표시를 읽는 스레드에 보인다.

```java
class Count implements Runnable {
  long rounds;

  @Override
  public void run() {
    Thread me = Thread.currentThread();
    while (!me.isInterrupted()) {
      rounds++;
    }
  }
}
```

```java
Thread t = new Thread(new Count());
t.start();
Thread.sleep(100);
t.interrupt();
t.join();
// t.getState()는 TERMINATED
```

`t.interrupt()`를 지우면 `while`의 조건이 참으로 남아 `run()`이 끝나지 않고, `t.join()`도 돌아오지 않는다. `interrupt()`는 반복을 끝내지 않는다. 표시를 켤 뿐이다. 반복을 끝내는 것은 표시를 읽는 `while`의 조건이다. 표시가 켜지면 반복을 끝내도록 `Count`를 그렇게 적었다. 표시를 읽지 않는 스레드는 인터럽트를 받아도 하던 일을 이어 간다.

### 기다리는 스레드를 깨운다

기다리고 있는 스레드는 표시를 읽지 못한다. 그래서 `sleep`, `join`, `wait`(10절)는 기다리는 동안 온 인터럽트를 예외로 알린다. 기다림이 인터럽트 때문에 끝나면 그 메서드는 `InterruptedException`을 던지고, 예외를 던질 때 인터럽트 상태는 꺼진다. 기다림이 다른 까닭으로 먼저 끝났으면 예외는 던져지지 않고 표시가 켜진 채 남는다. 인터럽트 상태가 켜져 있는 스레드가 `sleep`을 부를 때도 `sleep`은 쉬지 않고 예외를 던진다.

```java
class Nap implements Runnable {
  boolean woken;
  boolean flag;

  @Override
  public void run() {
    Thread me = Thread.currentThread();
    try {
      while (true) {
        Thread.sleep(1000);
      }
    } catch (InterruptedException e) {
      woken = true;
      flag = me.isInterrupted();
    }
  }
}
```

```java
Nap job = new Nap();
Thread t = new Thread(job);
t.start();
t.interrupt();
t.join();
// job.woken은 true
// job.flag는 false
```

`Nap`의 `run()`은 인터럽트를 받을 때까지 1초씩 쉬기를 되풀이한다. 인터럽트가 쉬는 동안에 왔든 `sleep`을 부르기 전에 왔든 `sleep`이 예외를 던지고, catch 블록에서 읽은 인터럽트 상태는 꺼져 있다. 알림이 예외로 전해졌으므로 표시는 지워진 것이다.

| 메서드 | 하는 일 | 왜 |
|:----|:----|:---|
| `t.interrupt()` | `t`의 스레드의 인터럽트 상태를 켠다. 그 스레드의 `sleep`, `join`, `wait`가 이 인터럽트 때문에 끝나면 그 메서드가 `InterruptedException`을 던지고 상태는 꺼진다 | 멈출 자리는 알림을 받은 스레드가 정한다. 기다리는 스레드는 표시를 읽지 못하므로 예외로 알린다 |
| `t.isInterrupted()` | `t`의 스레드의 인터럽트 상태를 돌려준다. 상태를 바꾸지 않는다 | 일하는 도중에 알림이 왔는지 본다 |
| `Thread.interrupted()` | 이 메서드를 부른 스레드의 인터럽트 상태를 돌려주고, 켜져 있었으면 끈다 | 알림을 받아 처리하는 쪽이 표시를 지운다 |

### 예외를 잡은 뒤

```java
class Ticker implements Runnable {
  int ticks;

  @Override
  public void run() {
    Thread me = Thread.currentThread();
    while (!me.isInterrupted()) {
      ticks++;
      try {
        Thread.sleep(10);
      } catch (InterruptedException e) {
        me.interrupt();
      }
    }
  }
}
```

```java
Thread t = new Thread(new Ticker());
t.start();
Thread.sleep(100);
t.interrupt();
t.join();
// t.isAlive()는 false
```

`Ticker`의 `run()`은 `while`의 조건에서 표시를 읽고, 본문에서는 `sleep`으로 쉰다. 쉬는 동안 인터럽트를 받으면 `sleep`이 예외를 던지고 인터럽트 상태가 꺼진다. catch 블록이 비어 있다면 `while`의 조건은 참으로 남고 반복이 이어진다. 알림이 사라진 것이다. `me.interrupt()`는 꺼진 표시를 다시 켜서, 표시를 읽는 `while`의 조건에 알림을 넘긴다. catch 블록에서 `return`으로 `run()`을 끝내도 스레드는 끝난다. `InterruptedException`을 잡은 자리가 멈출지를 정하는 자리가 아니면 표시를 다시 켜 둔다는 것이 이 코드의 생각이다.

---

## 6. 스레드의 끝과 프로그램의 끝

### 예외는 스레드를 넘지 않는다

```java
class Broken implements Runnable {
  @Override
  public void run() {
    int[] box = new int[2];
    box[2] = 1;
  }
}
```

```java
Thread t = new Thread(new Broken());
String seen = "없음";
try {
  t.start();
  t.join();
} catch (RuntimeException e) {
  seen = "잡음";
}
// seen은 "없음"
// t.getState()는 TERMINATED
```

`box[2] = 1`에서 `ArrayIndexOutOfBoundsException`이 난다. 잡는 곳이 없는 예외는 메서드를 부른 쪽으로 올라가는데, 올라가는 길은 그 예외가 난 스레드의 호출 스택이다. `t`의 스레드의 호출 스택에는 `main`의 자리가 없다. `main` 스레드의 try 블록이 감싼 것은 `t.start()`와 `t.join()`의 호출이고, 다른 스레드의 호출 스택에서 실행되는 `run()`은 그 안에 있지 않다. 첫째 원리다.

`run()`에서도 잡지 못한 예외는 그 스레드를 끝낸다. 다른 스레드는 실행을 이어 간다. 이 예제에서는 스레드가 끝나면서 그 스레드의 이름과 예외의 종류, 예외가 난 자리까지 메서드가 불린 차례가 글로 적혀 나온다.

다른 스레드의 일이 실패했는지를 알려면, 그 스레드가 실패를 객체의 변수에 적어 두게 하고 `join()` 뒤에 읽는다. 13절의 `Future`는 이 일을 대신 해 준다.

### 프로그램이 끝나는 때

`main` 메서드가 끝나면 `main` 스레드가 끝난다. 프로그램도 끝난다는 뜻은 아니다. 스레드에는 **데몬 스레드**인 것과 아닌 것이 있고, JVM은 시작된 스레드 가운데 데몬 스레드가 아닌 것이 모두 끝났을 때 끝내는 절차를 시작한다. 3절의 `Printer` 예제에서 `main` 메서드가 끝난 뒤에도 두 스레드가 `run()`을 끝까지 실행한 것은 두 스레드가 데몬 스레드가 아니기 때문이다.

데몬 스레드인지 아닌지가 가르는 것은 이것이다. JVM은 데몬 스레드가 끝나기를 기다리지 않는다.

```java
class Forever implements Runnable {
  @Override
  public void run() {
    try {
      while (true) {
        Thread.sleep(1000);
      }
    } catch (InterruptedException e) {
    }
  }
}
```

```java
Thread t = new Thread(new Forever());
// t.isDaemon()은 false
t.setDaemon(true);
t.start();
// t.isDaemon()은 true
```

`Forever`의 `run()`은 인터럽트를 받지 않으면 끝나지 않는다. 그래도 이 프로그램은 `main` 메서드가 끝나면 끝난다. 남은 스레드가 데몬 스레드뿐이기 때문이다. `t.setDaemon(true)`를 지우면 `main` 메서드가 끝난 뒤에도 프로그램이 끝나지 않는다.

`setDaemon`은 `start()`를 부르기 전에 부른다. 시작되어 끝나지 않은 스레드에 부르면 `IllegalThreadStateException`이 난다. JVM이 끝날 때 실행되고 있던 데몬 스레드는 하던 일의 어느 자리에서든 실행이 끊긴다. 남은 문장도 `finally` 블록도 실행되지 않는다. 데몬 스레드가 하던 일은 하다 만 채로 남을 수 있다.

스레드에는 이름과 데몬 여부 말고 우선순위도 딸려 있다.

| 딸린 것 | 읽고 정하는 메서드 | 정하지 않으면 | 왜 |
|:----|:----|:----|:---|
| 이름 | `getName()`, `setName(name)`, 생성자의 인자 | 이름이 저절로 붙는다 | 이름은 스레드를 가려 보려고 붙인다. 실행에 영향을 주지 않는다 |
| 데몬 여부 | `isDaemon()`, `setDaemon(on)` | 그 `Thread` 객체를 만든 스레드를 따른다 | 기다려 주지 않아도 되는 스레드가 만든 스레드도 그렇게 본다 |
| 우선순위 | `getPriority()`, `setPriority(p)` | 그 `Thread` 객체를 만든 스레드를 따른다 | 스케줄러가 참고할 수 있는 값이다. 값이 큰 스레드가 먼저 실행된다는 약속이 없으므로 실행되는 차례를 만드는 데 쓰지 못한다 |

`main` 스레드는 데몬 스레드가 아니다. 그래서 `main` 스레드가 만든 스레드는 `setDaemon(true)`를 부르지 않으면 데몬 스레드가 아니다.

---

## 7. 사라지는 갱신

### 두 스레드가 같은 변수를 늘린다

```java
class Counter {
  int count;

  void add() {
    count++;
  }
}
```

```java
class Adder implements Runnable {
  Counter c;

  Adder(Counter c) {
    this.c = c;
  }

  @Override
  public void run() {
    for (int i = 0; i < 100_000; i++) {
      c.add();
    }
  }
}
```

```java
Counter c = new Counter();
Thread a = new Thread(new Adder(c));
Thread b = new Thread(new Adder(c));
a.start();
b.start();
a.join();
b.join();
System.out.println(c.count);
```

두 스레드가 `add()`를 십만 번씩 부르고, `main` 스레드는 두 스레드가 끝난 뒤에 `c.count`를 찍는다. 찍히는 수가 200000이라는 약속은 없다. 200000보다 작은 수가 찍힐 수 있고, 실행할 때마다 다른 수가 찍힐 수 있다.

무엇을 함께 쓰는지부터 가린다. `run()`의 지역 변수 `i`는 스레드마다 따로 있다. 두 `Adder` 객체도 따로다. 두 `Adder` 객체의 `c`는 같은 `Counter` 객체를 가리키고, 그 객체의 `count`는 하나다. 두 스레드가 함께 쓰는 것은 `count`다. 첫째 원리다.

### count++는 세 단계다

`count++`는 문장 하나로 적지만 실행되는 일은 셋이다. `count`의 값을 읽고, 읽은 값에 1을 더하고, 더한 값을 `count`에 쓴다. 읽은 값과 더한 값은 그 스레드만 쓰는 자리에 있다. 가게의 수첩에 해당한다. 한 스레드가 읽기와 쓰기 사이에 있을 때 다른 스레드가 `count`를 읽을 수 있다.

```text
┌─── 두 스레드가 섞인 한 가지 차례 ────┐
│         스레드 a   스레드 b   count  │
│                               7      │
│ 읽기    7                     7      │
│ 읽기               7          7      │
│ 더하기  8                     7      │
│ 더하기             8          7      │
│ 쓰기    8                     8      │
│ 쓰기               8          8      │
└──────────────────────────────────────┘
```

두 스레드가 `add()`를 한 번씩 불렀는데 `count`는 1만 늘었다. 스레드 `b`가 읽은 7은 스레드 `a`가 8을 쓰기 전의 값이고, `b`는 그 7에 1을 더한 8을 쓴다. `a`가 늘린 것이 덮여 사라졌다. 1절의 칠판에서 일어난 일과 같다.

이 코드가 지켜야 할 조건은 `add()`를 부른 횟수만큼 `count`가 느는 것이다. 스레드들이 섞이는 차례에 따라 이런 조건이 깨지는 실행이 생기는 것을 **경쟁 상태**라 한다. 다른 스레드에서 보았을 때 중간이 없는 동작, 곧 하나도 하지 않았거나 다 한 것으로만 보이는 동작을 **원자적**이라고 한다. `count++`는 원자적이지 않다. 값을 확인하고 그 값에 따라 고치는 코드도 같다. `if (count > 0) { count--; }`에서 조건을 확인한 때와 `count`를 줄이는 때 사이에 다른 스레드가 `count`를 바꿀 수 있다.

{{< callout type="warning" >}}
**맞는 결과가 나온 실행은 코드가 맞다는 증거가 아니다**

위 코드를 실행해서 200000이 찍히는 일도 있다. 갱신이 사라지는 차례로 두 스레드가 섞이지 않은 실행에서는 맞는 결과가 나온다. 어떤 차례로 섞일지는 정해져 있지 않으므로, 몇 번 실행해서 맞는 결과를 보았다는 것으로는 다음 실행의 결과를 말하지 못한다. 여러 스레드가 함께 쓰는 변수를 다루는 코드가 맞는지는 실행한 결과가 아니라, 일어날 수 있는 어느 실행에서도 지켜야 할 조건이 깨지지 않는지로 따진다.
{{< /callout >}}

---

## 8. synchronized: 객체의 락

### 락을 쥐어야 실행되는 메서드

```java
class Counter {
  private int count;

  synchronized void add() {
    count++;
  }

  synchronized int get() {
    return count;
  }
}
```

```java
Counter c = new Counter();
Thread a = new Thread(new Adder(c));
Thread b = new Thread(new Adder(c));
a.start();
b.start();
a.join();
b.join();
// c.get()은 200000
```

`Counter`의 두 메서드에 `synchronized`를 붙였다. 7절의 `Adder`는 그대로다. 결과는 어떤 차례로 실행되어도 200000이다.

자바의 객체에는 저마다 **모니터**가 하나씩 딸려 있고, `synchronized`는 그 모니터의 **락**을 얻는다. 이 장에서 객체의 락이라고 적은 것이 이 락이다. 이 락은 한 번에 한 스레드만 쥔다. `synchronized`를 붙인 인스턴스 메서드를 부른 스레드는 그 메서드가 불린 객체의 락을 얻은 뒤에 본문을 실행하고, 메서드가 끝날 때 락을 놓는다. `return`으로 끝나든 예외로 끝나든 놓는다. 다른 스레드가 락을 쥐고 있으면, 락을 얻으려는 스레드는 락이 놓일 때까지 기다린다. 기다리는 동안 그 스레드의 상태는 `BLOCKED`다. 셋째 원리다.

```text
┌─── 두 스레드가 add()를 부른 때 ────┐
│ 스레드 a            스레드 b       │
│ 락을 얻는다                        │
│ count를 읽는다      락을 기다린다  │
│ 1을 더한다          (BLOCKED)      │
│ count에 쓴다                       │
│ 락을 놓는다                        │
│                     락을 얻는다    │
│                     count를 읽는다 │
│                     1을 더한다     │
│                     count에 쓴다   │
│                     락을 놓는다    │
└────────────────────────────────────┘
```

스케줄러는 스레드 `a`를 세 단계의 중간에서 멈출 수 있다. 그래도 락은 `a`가 쥐고 있으므로 스레드 `b`는 `add()`의 본문에 들어가지 못한다. 같은 락을 얻어야 하는 다른 구간에서 보면 세 단계는 원자적이다. 스레드가 멈추지 않아서가 아니라, 멈춰 있는 동안에도 다른 스레드가 같은 락을 얻지 못해서다. 한 번에 한 스레드만 실행해야 하는 코드 구간을 **임계 영역**이라 한다.

### 어느 객체의 락인가

`synchronized`가 얻는 락이 어느 객체의 것인지는 적는 자리에 따라 정해진다.

| 적는 자리 | 얻는 락 | 왜 |
|:----|:----|:---|
| `synchronized`를 붙인 인스턴스 메서드 | 그 메서드가 불린 객체, 곧 `this`의 락 | 그 객체의 인스턴스 변수를 지킨다 |
| `static synchronized`를 붙인 클래스 메서드 | 그 클래스의 `Class` 객체의 락 | 클래스 메서드에는 `this`가 없다. 클래스마다 `Class` 객체가 하나 있다 |
| `synchronized (obj) { }` 블록 | `obj`가 가리키는 객체의 락 | 메서드 전체가 아니라 그 블록만 락을 쥐고 실행한다 |

```java
class Counter {
  private int count;

  void add() {
    synchronized (this) {
      count++;
    }
  }

  int get() {
    synchronized (this) {
      return count;
    }
  }
}
```

이 `Counter`는 앞의 `Counter`와 같은 락을 쓴다. `synchronized` 블록도 블록을 벗어날 때 락을 놓고, 예외로 벗어날 때도 놓는다.

락이 객체마다 따로 있다는 데에서 두 가지가 따라 나온다. `Counter` 객체가 둘이면 락도 둘이다. 한 스레드가 첫째 객체의 `add()`를 실행하는 동안 다른 스레드는 둘째 객체의 `add()`를 실행할 수 있고, 두 객체의 `count`는 다른 변수이므로 그래도 된다. 거꾸로, 같은 변수를 다루는 구간들이 서로 다른 객체의 락을 얻으면 그 구간들은 서로를 막지 못한다.

```java
class Loose {
  private int count;

  void add() {
    synchronized (new Object()) {
      count++;
    }
  }
}
```

`Loose`의 `add()`는 부를 때마다 새로 만든 객체의 락을 얻는다. 두 스레드가 얻는 락이 다른 객체의 것이므로 기다리는 스레드가 없고, `count++`는 7절에서처럼 섞인다. 락으로 변수 하나를 지키려면 그 변수를 다루는 구간이 모두 같은 객체의 락을 얻어야 한다.

### 읽는 메서드에도 붙인다

`Counter`의 `get()`은 `count`를 읽기만 하는데도 `synchronized`를 붙였다. `get()`이 락을 얻지 않는다면, `add()`가 쓴 값이 `get()`을 부른 스레드에 보인다는 약속을 락에서 얻지 못한다(9절). 변수 여럿을 함께 고치는 객체라면, 락 없이 읽는 스레드는 일부만 고쳐진 중간의 모습을 볼 수도 있다. 1절에서 칠판을 읽기만 하는 점원도 분필을 쥔 것과 같다.

### 이미 쥔 락은 다시 얻는다

```java
class Counter {
  private int count;

  synchronized void add() {
    count++;
  }

  synchronized void addTwice() {
    add();
    add();
  }

  synchronized int get() {
    return count;
  }
}
```

```java
Counter c = new Counter();
c.addTwice();
// c.get()은 2
```

`addTwice()`를 실행하는 스레드는 `c`의 락을 쥐고 있다. 그 스레드가 부른 `add()`도 같은 객체의 락을 얻어야 한다. 락을 쥔 스레드가 그 락을 다시 얻으려 하면 기다리지 않고 얻는다. 이것을 **재진입**이라 한다. 락을 쥐는 것은 메서드 호출이 아니라 스레드이기 때문이다. 다시 얻은 락은 얻은 횟수만큼 구간을 벗어나야 놓인다. `add()`에서 돌아올 때는 놓이지 않고, 맨 처음 락을 얻은 `addTwice()`에서 벗어날 때 놓인다.

### 메서드와 메서드 사이

`synchronized` 메서드가 얻은 락은 그 메서드에서 벗어날 때 놓인다. `synchronized` 메서드 둘을 이어서 부르는 코드는, 부르는 쪽이 같은 락을 미리 쥐고 있지 않다면 두 호출 사이에 락을 놓는다.

```java
class Limit {
  static void addOne(Counter c) {
    if (c.get() < 10) {
      c.add();
    }
  }
}
```

`get()`과 `add()`는 저마다 원자적이지만 `addOne`의 `if` 문은 원자적이지 않다. 두 스레드가 같은 `Counter` 객체를 넘겨 `addOne`을 부르면, 한 스레드의 `get()`이 9를 돌려준 뒤 `add()`를 부르기 전에 다른 스레드가 `add()`를 부를 수 있다. 확인과 고치기를 한 덩어리로 만들려면 둘을 한 번 얻은 락 안에 넣는다.

```java
class Counter {
  private int count;

  synchronized void add() {
    count++;
  }

  synchronized boolean addIf(int max) {
    if (count < max) {
      count++;
      return true;
    }
    return false;
  }

  synchronized int get() {
    return count;
  }
}
```

락을 쥔 스레드가 오래 걸리는 일을 하면 같은 락을 기다리는 스레드들도 그만큼 기다린다. `Thread.sleep`으로 쉬는 스레드는 쥐고 있던 락을 놓지 않는다. 락을 쥔 구간에 함께 쓰는 변수를 다루지 않는 문장이 들어 있으면, 같은 락을 기다리는 스레드들은 그 문장이 실행되는 동안에도 기다린다.

---

## 9. volatile: 쓴 값이 보인다는 약속

### 쓴 값이 보이지 않을 수 있다

한 스레드만 쓰는 변수라면, 값을 쓴 다음 그 변수를 읽을 때 쓴 값이 나온다. 한 스레드가 쓰고 다른 스레드가 읽을 때는 그렇다는 약속이 저절로 생기지 않는다.

```java
class Flag {
  boolean stop;
}
```

```java
class Spinner implements Runnable {
  Flag f;

  Spinner(Flag f) {
    this.f = f;
  }

  @Override
  public void run() {
    while (!f.stop) {
    }
  }
}
```

`Spinner`의 `run()`은 `f.stop`이 `true`가 될 때까지 빈 반복을 돈다. 다른 스레드가 같은 `Flag` 객체의 `stop`에 `true`를 넣으면 반복이 끝날 것처럼 보인다. 그런데 이 코드에는 다른 스레드가 쓴 `true`가 `run()`을 실행하는 스레드에 보인다는 약속이 없다. 반복이 끝나는 실행도 있고 끝나지 않는 실행도 있을 수 있다. 둘째 원리다.

JVM은 스레드 하나만 놓고 보았을 때 결과가 달라지지 않고 스레드 사이의 약속도 깨지지 않는 범위에서, 코드를 적힌 것과 다르게 실행할 수 있다. `run()`의 반복 안에는 `f.stop`을 바꾸는 문장이 없고, `stop`에는 스레드 사이의 약속이 붙어 있지 않다. 그러니 `f.stop`을 한 번만 읽고 그 값을 계속 써도 된다. 1절의 점원이 칠판의 수를 수첩에 옮겨 적은 뒤 수첩만 보고 일하는 것과 같다. 다른 스레드가 이 변수를 바꾼다는 것은 코드에 적어 주어야 한다.

### volatile을 붙인 변수

```java
class Flag {
  volatile boolean stop;
}
```

```java
Flag f = new Flag();
Thread t = new Thread(new Spinner(f));
t.start();
Thread.sleep(100);
f.stop = true;
t.join();
// t.getState()는 TERMINATED
```

인스턴스 변수나 클래스 변수의 선언에 `volatile`을 붙이면, 한 스레드가 그 변수에 쓴 값은 그 뒤에 그 변수를 읽는 다른 스레드에 보인다. `t`의 스레드는 `main` 스레드가 `true`를 쓴 뒤에 `f.stop`을 읽을 때 `true`를 읽고, 반복이 끝난다. `volatile`은 지역 변수에는 붙이지 못한다. 지역 변수는 스레드마다 따로 있다.

보이는 것은 쓴 값만이 아니다. 쓴 스레드가 그 쓰기보다 앞서 한 일도 함께 보인다.

```java
class Box {
  int data;
  volatile boolean ready;
}
```

```java
class Watcher implements Runnable {
  Box b;
  int seen;

  Watcher(Box b) {
    this.b = b;
  }

  @Override
  public void run() {
    while (!b.ready) {
    }
    seen = b.data;
  }
}
```

```java
Box b = new Box();
Watcher w = new Watcher(b);
Thread t = new Thread(w);
t.start();
b.data = 10;
b.ready = true;
t.join();
// w.seen은 10
```

`data`에는 `volatile`이 없다. 그래도 `w.seen`은 10이다. `main` 스레드는 `data`에 10을 쓴 다음에 `ready`에 `true`를 썼고, `t`의 스레드는 `ready`에서 `true`를 읽은 다음에 `data`를 읽었다. `ready`에 `true`를 쓰기까지 `main` 스레드가 한 일은, 그 `true`를 읽은 뒤에 `t`의 스레드가 하는 일에 보인다. 두 문장의 차례를 바꾸어 `ready`에 먼저 쓰면 이 약속은 `data`에 닿지 않는다.

### 보인다는 약속이 있는 자리

한 스레드가 한 일이 다른 스레드에 보인다는 약속은 정해진 자리에만 있다. 이 절까지 나온 자리는 다섯이다.

| 앞의 일 | 뒤의 일 | 왜 |
|:----|:----|:---|
| `t.start()`를 부르기까지 한 일 | `t`의 스레드가 하는 일 | 스레드를 시작하기 전에 마련해 둔 객체를 새 스레드가 쓴다 |
| `t`의 스레드가 끝날 때까지 한 일 | 시작된 그 스레드가 끝난 것을 `t.join()`이나 `t.isAlive()`로 확인한 뒤에 하는 일 | 끝난 것을 확인한 스레드가 그 결과를 읽는다 |
| `t.interrupt()`를 부르기까지 한 일 | 그 인터럽트를 알아챈 뒤에 하는 일 | 알림은 받는 스레드에 닿아야 한다 |
| 락을 놓기까지 한 일 | 그 뒤에 같은 락을 얻은 스레드가 하는 일 | 같은 락을 쓰는 구간들은 차례로 실행되고, 뒤의 구간은 앞의 구간이 남긴 값을 읽는다 |
| `volatile` 변수에 값을 쓰기까지 한 일 | 그 뒤에 그 변수를 읽은 스레드가 읽고 나서 하는 일 | 다른 스레드가 바꾸는 변수라고 선언에 적었다 |

표의 앞의 일이 한 결과는 뒤의 일에 보인다. 3절과 4절의 코드가 `join()` 뒤에 `job.by`와 `job.total`을 읽은 것은 둘째 줄의 약속에 기댄 것이다. 8절의 `get()`에 `synchronized`를 붙인 것은 넷째 줄의 약속을 얻기 위해서다. 12절과 13절의 도구에도 저마다 이런 약속이 있다. 약속이 있는 자리를 거치지 않고 다른 스레드가 쓴 값을 읽으면, 쓴 값이 보일 수도 보이지 않을 수도 있다.

### volatile이 하지 않는 일

`volatile`은 락을 쓰지 않는다. 약속이 붙는 것은 쓰기와 그 뒤의 읽기 사이이고, 한 스레드의 읽기와 쓰기 사이에 다른 스레드가 끼어드는 것은 막지 않는다.

```java
class Counter {
  volatile int count;

  void add() {
    count++;
  }
}
```

이 `Counter`로 7절의 코드를 실행해도 200000이 찍힌다는 약속이 없다. 한 스레드가 쓴 값은 그 뒤의 읽기에 보이지만, 두 스레드가 같은 값을 읽고 같은 값을 쓰는 일은 그대로 일어난다.

| 도구 | 끼어들지 못하게 한다 | 쓴 값이 보인다 | 왜 |
|:----|:----|:----|:---|
| `synchronized` | 그렇다 | 그렇다 | 같은 락을 쓰는 구간에는 한 번에 한 스레드만 있고, 락을 놓기까지 한 일은 그 락을 다음에 얻은 스레드에 보인다 |
| `volatile` | 아니다 | 그렇다 | 락을 얻지 않는다. 약속은 쓰기와 그 뒤의 읽기 사이에만 붙는다 |

그래서 `volatile`은 두 가지 변수에 맞는다. 하나는 쓰는 스레드가 하나이고 다른 스레드들은 읽기만 하는 변수다. 다른 하나는 여러 스레드가 쓰더라도, 쓰는 값이 그 변수에 들어 있던 값에 달려 있지 않은 변수다. `Flag`의 `stop`은 둘 다에 해당한다. 여러 스레드가 같은 변수를 읽고, 읽은 값으로 새 값을 계산해 다시 쓴다면, 갱신이 사라지지 않도록 읽기부터 쓰기까지를 원자적으로 묶어야 한다. 락과 12절의 `AtomicInteger`가 그런 도구다.

---

## 10. wait와 notifyAll: 조건을 기다리기

### 락을 놓고 기다린다

락은 다른 스레드가 끼어들지 못하게 하지만, 어떤 조건이 맞을 때까지 기다리게 해 주지는 않는다. 재고가 0이면 물건을 꺼낼 수 없다. 꺼내려는 스레드가 락을 쥔 채 재고가 늘기를 기다리면, 재고를 늘릴 스레드가 락을 얻지 못한다. 기다리는 스레드는 락을 놓고 기다려야 한다.

```java
class Stock {
  private int count;

  synchronized void put() {
    count++;
    notifyAll();
  }

  synchronized void take()
      throws InterruptedException {
    while (count == 0) {
      wait();
    }
    count--;
  }

  synchronized int count() {
    return count;
  }
}
```

```java
class Buyer implements Runnable {
  Stock s;
  int got;

  Buyer(Stock s) {
    this.s = s;
  }

  @Override
  public void run() {
    try {
      for (int i = 0; i < 3; i++) {
        s.take();
        got++;
      }
    } catch (InterruptedException e) {
    }
  }
}
```

```java
Stock s = new Stock();
Buyer buyer = new Buyer(s);
Thread t = new Thread(buyer);
t.start();
for (int i = 0; i < 3; i++) {
  s.put();
}
t.join();
// buyer.got은 3
// s.count()는 0
```

`take()`와 `put()`이 어떤 차례로 섞이는지는 정해져 있지 않다. 그래도 `count`가 0보다 작아지는 일은 없고, `t`의 스레드는 세 개를 꺼낸 뒤에 끝난다.

객체에는 락과 함께 **대기 집합**이 하나씩 있다. `wait()`, `notify()`, `notifyAll()`은 `Object`에 선언된 메서드이고, 메서드가 불린 객체의 락과 대기 집합을 다룬다.

| 메서드 | 하는 일 | 왜 |
|:----|:----|:---|
| `wait()` | 부른 스레드가 그 객체의 대기 집합에 들어가면서 그 객체의 락을 놓고 기다린다. 다른 객체의 락은 놓지 않는다. 깨어난 스레드는 그 락을 다시 얻은 뒤에 `wait()`에서 돌아온다 | 락을 놓아야 조건을 바꿀 스레드가 들어온다. 돌아온 뒤에 조건을 다시 읽으려면 락을 쥐고 있어야 한다 |
| `notifyAll()` | 그 객체의 대기 집합에 있는 스레드를 모두 깨운다 | 조건이 바뀌었으니 기다리던 스레드들이 조건을 다시 확인한다 |
| `notify()` | 그 객체의 대기 집합에 있는 스레드 가운데 하나를 깨운다. 어느 스레드인지는 정해져 있지 않고, 조건이 맞은 스레드를 골라 주지 않는다 | 기다리는 스레드들이 모두 같은 조건을 기다리고 물건이 하나 생겼다면, 어느 스레드가 깨어나도 그 물건을 꺼낼 수 있다 |

`take()` 안의 `wait()`는 `this.wait()`이고, `put()` 안의 `notifyAll()`은 `this.notifyAll()`이다. 두 메서드가 같은 `Stock` 객체에 불렸으므로 같은 락과 같은 대기 집합을 쓴다.

```text
┌─── 재고가 없을 때 take()를 부르면 ───┐
│ t의 스레드         main 스레드       │
│ take()에 들어간다                    │
│ count가 0이다                        │
│ wait(): 대기 집합에                  │
│   들어가며 락을 놓는다               │
│                    put()에 들어간다  │
│                    count를 늘린다    │
│                    notifyAll()       │
│                    put()에서 나온다  │
│ 락을 다시 얻는다                     │
│ count를 다시 읽는다                  │
│ count를 줄인다                       │
└──────────────────────────────────────┘
```

`notifyAll()`을 부른 스레드는 락을 쥔 채 남은 문장을 실행한다. 깨어난 스레드는 그 락이 놓인 뒤에야 락을 얻고 `wait()`에서 돌아온다.

### 락을 쥐고 부른다

세 메서드는 그 객체의 락을 쥔 스레드만 부를 수 있다.

```java
Object o = new Object();
o.notify();
// IllegalMonitorStateException이
// 난다
```

조건을 확인하는 것과 기다리기 시작하는 것 사이에 틈이 있으면 안 되기 때문이다. 락을 놓는 일과 기다리기 시작하는 일이 따로따로라고 해 보자. 한 스레드가 락을 쥐고 `count`가 0인 것을 확인한 뒤 락을 놓았고, 기다리기 시작하지는 않았다. 그 틈에 다른 스레드가 락을 얻어 `count`를 늘리고 `notifyAll()`을 부를 수 있다. 그때 대기 집합은 비어 있으므로 깨울 스레드가 없다. 그 뒤에 첫 스레드가 기다리기 시작하면, 물건이 있는데도 지나간 알림을 끝없이 기다린다. 락을 쥐고 확인하고, 대기 집합에 들어가는 일과 락을 놓는 일을 `wait()`가 한 동작으로 해야 이 틈이 없어진다. 그러려면 `wait()`를 부르는 스레드가 그 락을 쥐고 있어야 한다.

`wait()`와 `notify()`가 `Thread`가 아니라 `Object`에 있는 것도 여기에서 나온다. 기다리는 스레드가 놓는 것은 어떤 객체의 락이고, 그 스레드를 깨우는 것은 그 객체의 조건을 바꾼 스레드다. 락이 객체에 있으므로 락을 놓고 기다리는 자리도 객체에 있다. 셋째 원리다.

### 깨어난 뒤에 조건을 다시 확인한다

`take()`는 조건을 `if`가 아니라 `while`로 확인한다. `wait()`에서 돌아왔다는 것은 락을 다시 얻었다는 뜻이고, 조건이 맞는다는 뜻이 아니다.

| 깨어났는데 조건이 맞지 않는 까닭 | 왜 |
|:----|:---|
| 다른 스레드가 먼저 락을 얻어 `count`를 줄였다 | 깨어난 스레드가 락을 얻기 전에 다른 스레드가 `take()`에 들어올 수 있다 |
| `notifyAll()`이 조건이 다른 스레드까지 깨웠다 | 대기 집합은 객체에 하나이고 `notifyAll()`은 거기 있는 스레드를 모두 깨운다 |
| 알림 없이 깨어났다 | 기다리는 스레드는 `notify()`나 `notifyAll()` 없이도 깨어날 수 있다 |

`while`로 확인하면 `wait()`에서 돌아온 스레드는 조건을 다시 읽고, 맞지 않으면 다시 `wait()`를 부른다.

`wait()`도 `InterruptedException`을 던질 수 있다. 기다림이 인터럽트 때문에 끝나면 락을 다시 얻은 뒤에 예외가 던져진다. `wait(1000)`처럼 0보다 큰 시간을 넘기면 알림이 없어도 그 시간쯤이 지난 뒤에 깨어나 락을 다시 얻으려 한다. 0을 넘기면 시간을 정하지 않은 `wait()`와 같다. 시간이 지나서 돌아왔는지 알림을 받아 돌아왔는지를 `wait`는 알려 주지 않는다. 돌아온 뒤에 조건을 다시 확인하는 것은 같다.

---

## 11. 교착 상태

### 서로가 쥔 락을 기다린다

```java
class Account {
  int money;

  Account(int money) {
    this.money = money;
  }
}
```

```java
class Bank {
  static void move(
      Account from, Account to, int n) {
    synchronized (from) {
      synchronized (to) {
        from.money -= n;
        to.money += n;
      }
    }
  }
}
```

`move`는 한 계좌의 돈을 다른 계좌로 옮긴다. 두 계좌의 `money`를 함께 고치므로 두 객체의 락을 다 얻는다. `from`의 락을 먼저 얻고 그것을 쥔 채 `to`의 락을 얻는다.

계좌 `x`와 `y`가 있고, 스레드 `a`는 `Bank.move(x, y, 1)`을, 스레드 `b`는 `Bank.move(y, x, 1)`을 부른다고 하자.

```text
┌────── 서로 기다리는 두 스레드 ───────┐
│ 스레드 a           스레드 b          │
│ move(x, y, 1)      move(y, x, 1)     │
│ x의 락을 얻는다                      │
│                    y의 락을 얻는다   │
│ y의 락을 기다린다                    │
│                    x의 락을 기다린다 │
└──────────────────────────────────────┘
```

`a`는 `y`의 락이 놓이기를 기다리고, `y`의 락을 쥔 `b`는 `x`의 락이 놓이기를 기다린다. 락은 구간을 벗어나야 놓이는데 두 스레드 모두 구간 안에서 기다리고 있다. 두 스레드는 `BLOCKED` 상태로 끝없이 기다린다. 스레드들이 저마다 다른 스레드가 놓아야 얻을 수 있는 것을 기다려서 어느 스레드도 나아가지 못하는 것을 **교착 상태**라 한다. JVM은 기다리는 스레드에서 락을 빼앗지 않는다. 락을 빼앗긴 스레드가 고치던 객체는 고치다 만 채로 남기 때문이다.

교착 상태도 차례에 달려 있다. `a`가 두 락을 다 얻고 일을 마친 뒤에 `b`가 시작한 실행에서는 일어나지 않는다. 일어나지 않은 실행을 보았다고 해서 일어나지 않는 코드라는 뜻은 아니다. 둘째 원리다.

### 같은 차례로 얻는다

이 교착 상태는 두 스레드가 두 락을 서로 다른 차례로 얻으려 해서 생겼다. 락을 여럿 얻는 스레드들이 모두 같은 차례로 얻으면, 서로가 쥔 락을 기다리는 교착 상태는 생기지 않는다. 앞 차례의 락을 얻지 못한 스레드는 뒤 차례의 락을 쥐고 있지 않기 때문이다. 1절의 가게가 재고 칠판의 분필부터 쥔다는 규칙을 둔 것과 같다.

```java
class Account {
  final int id;
  int money;

  Account(int id, int money) {
    this.id = id;
    this.money = money;
  }
}
```

```java
class Bank {
  static void move(
      Account from, Account to, int n) {
    Account first = from;
    Account second = to;
    if (from.id > to.id) {
      first = to;
      second = from;
    }
    synchronized (first) {
      synchronized (second) {
        from.money -= n;
        to.money += n;
      }
    }
  }
}
```

계좌마다 다른 번호 `id`를 주고, 번호가 작은 계좌의 락부터 얻는다. `move(x, y, 1)`을 부른 스레드도 `move(y, x, 1)`을 부른 스레드도 같은 계좌의 락을 먼저 얻으려 한다.

```java
class Mover implements Runnable {
  Account from;
  Account to;

  Mover(Account from, Account to) {
    this.from = from;
    this.to = to;
  }

  @Override
  public void run() {
    for (int i = 0; i < 10_000; i++) {
      Bank.move(from, to, 1);
    }
  }
}
```

```java
Account x = new Account(1, 100);
Account y = new Account(2, 100);
Thread a = new Thread(new Mover(x, y));
Thread b = new Thread(new Mover(y, x));
a.start();
b.start();
a.join();
b.join();
// x.money는 100
// y.money는 100
```

두 스레드가 서로 반대쪽으로 1씩 만 번을 옮긴다. 두 스레드는 끝나고, 두 계좌의 돈은 처음과 같다.

| 상태 | 기다리는 것 | 끝나는 길 | 왜 |
|:----|:----|:----|:---|
| 락을 기다린다 | 다른 스레드가 쥔 락 | 그 스레드가 구간을 벗어나 락을 놓는다 | 락을 쥔 스레드가 일을 마치고 락을 놓을 수 있다 |
| 교착 상태 | 서로가 쥔 락 | 없다 | 락을 놓을 스레드가 모두 락을 기다리고 있다 |

---

## 12. Lock, Condition, AtomicInteger

### 이 절과 다음 절에서 쓰는 패키지

`synchronized`와 `wait()`는 언어와 `Object`에 들어 있는 도구다. 같은 일을 하는 클래스와 인터페이스가 `java.util.concurrent` 패키지와 그 아래의 두 패키지에 있다. 이 절과 다음 절의 코드는 맨 위에 다음 세 줄을 적었다고 보고 읽는다.

```java
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;
import java.util.concurrent.locks.*;
```

### Lock: 메서드로 얻고 놓는 락

```java
class LockCounter {
  private final Lock lock =
      new ReentrantLock();
  private int count;

  void add() {
    lock.lock();
    try {
      count++;
    } finally {
      lock.unlock();
    }
  }

  int get() {
    lock.lock();
    try {
      return count;
    } finally {
      lock.unlock();
    }
  }
}
```

`Lock`은 락을 나타내는 인터페이스이고 `ReentrantLock`은 그 구현 클래스다. `lock()`은 락을 얻고, 다른 스레드가 쥐고 있으면 놓일 때까지 기다린다. `unlock()`은 락을 놓는다. `ReentrantLock`은 이름대로 재진입이 된다. 락을 쥔 스레드가 같은 락을 다시 얻으려 하면 기다리지 않고 얻는다. 락을 얻은 횟수만큼 `unlock()`을 불러야 다른 스레드가 그 락을 얻을 수 있다. 이 락은 `Lock` 객체가 나타내는 락이고, 그 객체에 `synchronized`를 적을 때 얻는 락과는 다른 락이다. 보인다는 약속은 `synchronized`와 같다. `unlock()`으로 락을 놓기까지 한 일은 그 뒤에 같은 락을 얻은 스레드에 보인다.

`synchronized`는 구간을 벗어날 때 락이 저절로 놓인다. `Lock`은 구간을 벗어나도 놓이지 않고, `unlock()`을 불러야 놓인다. 락을 쥔 구간에서 예외가 나도 놓이도록 `lock()` 다음을 try 블록으로 감싸고 `finally` 블록에서 `unlock()`을 부른다.

얻고 놓는 일이 메서드 호출이어서 `synchronized`로는 적지 못하는 것을 적을 수 있다.

```java
class TryOnce implements Runnable {
  Lock lock;
  boolean got;

  TryOnce(Lock lock) {
    this.lock = lock;
  }

  @Override
  public void run() {
    got = lock.tryLock();
    if (got) {
      lock.unlock();
    }
  }
}
```

```java
Lock lock = new ReentrantLock();
TryOnce job = new TryOnce(lock);
lock.lock();
try {
  Thread t = new Thread(job);
  t.start();
  t.join();
} finally {
  lock.unlock();
}
// job.got은 false
```

`tryLock()`은 락을 얻었으면 `true`를, 다른 스레드가 쥐고 있으면 기다리지 않고 `false`를 돌려준다. `main` 스레드가 락을 쥐고 있는 동안 `t`의 스레드가 `tryLock()`을 불렀으므로 `job.got`은 `false`다. `synchronized`에 들어가려는 스레드는 락을 얻을 때까지 기다리는 길밖에 없다.

| 메서드 | 락을 다른 스레드가 쥐고 있으면 | 왜 |
|:----|:----|:---|
| `lock()` | 놓일 때까지 기다린다 | `synchronized`에 들어갈 때와 같다 |
| `tryLock()` | 기다리지 않고 `false`를 돌려준다 | 락을 얻지 못했을 때 다른 일을 할 수 있다 |
| `tryLock(time, unit)` | 그 시간까지 기다리고, 얻지 못하면 `false`를 돌려준다. 기다리다가 인터럽트를 받으면 `InterruptedException`을 던진다 | 끝없이 기다리지 않는다 |
| `lockInterruptibly()` | 기다리다가 인터럽트를 받으면 `InterruptedException`을 던진다 | 락을 기다리는 스레드에도 멈춰 달라고 알릴 수 있다 |

`tryLock(time, unit)`의 `unit`에는 시간의 단위를 나타내는 열거형 `TimeUnit`의 상수를 넘긴다. `lock.tryLock(1, TimeUnit.SECONDS)`는 1초까지 기다린다. `Lock`을 기다리는 스레드의 상태가 `BLOCKED`라는 약속은 없다. `BLOCKED`는 `synchronized`가 쓰는 락을 기다리는 스레드를 가리키는 상태다(4절).

### Condition: 락에 딸린 대기 집합

`wait()`로는 `Lock`을 놓지 못한다. `wait()`가 놓는 것은 `synchronized`가 쓰는 객체의 락이다. `Lock`을 놓고 기다리는 일은 `Condition`이 한다.

```java
class LockStock {
  private final Lock lock =
      new ReentrantLock();
  private final Condition some =
      lock.newCondition();
  private int count;

  void put() {
    lock.lock();
    try {
      count++;
      some.signalAll();
    } finally {
      lock.unlock();
    }
  }

  void take()
      throws InterruptedException {
    lock.lock();
    try {
      while (count == 0) {
        some.await();
      }
      count--;
    } finally {
      lock.unlock();
    }
  }
}
```

10절의 `Stock`을 `Lock`으로 옮긴 것이다. `await()`는 그 `Condition`을 만든 락을 놓고 기다리고, 깨어나면 락을 다시 얻은 뒤에 돌아온다. 조건을 `while`로 다시 확인하는 것도 같다. `await()`, `signal()`, `signalAll()`은 그 `Condition`을 만든 락을 쥐고 부른다. `ReentrantLock`이 만든 `Condition`은 락을 쥐지 않은 스레드가 이 메서드를 부르면 `IllegalMonitorStateException`을 던진다.

| `synchronized`와 `Object` | `Lock`과 `Condition` | 왜 |
|:----|:----|:---|
| `synchronized` 구간에 들어간다 | `lock.lock()` | 락을 얻는다 |
| 구간을 벗어난다 | `lock.unlock()` | 락을 놓는다. `Lock`은 직접 불러야 놓인다 |
| `wait()` | `condition.await()` | 락을 놓고 기다린다 |
| `notify()` | `condition.signal()` | 기다리는 스레드 하나를 깨운다 |
| `notifyAll()` | `condition.signalAll()` | 기다리는 스레드를 모두 깨운다 |

객체의 대기 집합은 하나인데, `newCondition()`은 락 하나에 여러 번 부를 수 있다. 물건이 생기기를 기다리는 스레드와 빈자리가 나기를 기다리는 스레드를 서로 다른 `Condition`에서 기다리게 하면, 조건이 바뀐 쪽에서 기다리는 스레드만 깨울 수 있다.

### AtomicInteger: 메서드 하나가 원자적이다

```java
AtomicInteger n = new AtomicInteger(5);
int a = n.incrementAndGet();
// a는 6
boolean b = n.compareAndSet(6, 10);
// b는 true
boolean c = n.compareAndSet(6, 20);
// c는 false
// n.get()은 10
```

`AtomicInteger`는 `int` 값 하나를 담은 객체다. `incrementAndGet()`은 값을 읽어 1을 더하고 쓰는 일을 원자적으로 하고 더한 값을 돌려준다. `compareAndSet(expected, value)`는 담긴 값이 `expected`와 같을 때만 `value`로 바꾸고 `true`를 돌려준다. 같지 않으면 바꾸지 않고 `false`를 돌려준다. 값을 견주는 일과 바꾸는 일 사이에 다른 스레드가 끼어들지 못한다. 위에서 둘째 `compareAndSet`은 값이 이미 10이어서 바꾸지 못했다.

```java
class Clicker implements Runnable {
  AtomicInteger n;

  Clicker(AtomicInteger n) {
    this.n = n;
  }

  @Override
  public void run() {
    for (int i = 0; i < 100_000; i++) {
      n.incrementAndGet();
    }
  }
}
```

```java
AtomicInteger n = new AtomicInteger();
Thread a = new Thread(new Clicker(n));
Thread b = new Thread(new Clicker(n));
a.start();
b.start();
a.join();
b.join();
// n.get()은 200000
```

`AtomicInteger`를 쓰는 코드는 락을 얻고 놓지 않는다. 값 하나를 읽고 고쳐 쓰는 일을 메서드 하나가 원자적으로 해 준다. 여기에서 쓴 `get()`, `incrementAndGet()`, `compareAndSet()`에는 보인다는 약속도 있다. 한 스레드가 이 메서드로 쓴 값은 그 뒤에 이 메서드로 읽는 스레드에 보인다.

값을 두 배로 만드는 일을 `compareAndSet`으로 적으면 이렇다.

```java
AtomicInteger n = new AtomicInteger(5);
int old;
int next;
do {
  old = n.get();
  next = old * 2;
} while (!n.compareAndSet(old, next));
// n.get()은 10
```

값을 읽고, 새 값을 계산하고, 담긴 값이 읽은 값과 같을 때만 바꾼다. 그 사이에 다른 스레드가 값을 다른 수로 바꾸어 놓았으면 `compareAndSet`이 `false`를 돌려주므로, 다시 읽어 처음부터 한다. 다른 스레드를 기다리게 하지 않고, 끼어든 스레드가 값을 바꾸어 놓았으면 내 쪽이 다시 하는 방식이다. `compareAndSet`이 견주는 것은 값이다. 그 사이에 값이 바뀐 적이 있는지는 보지 않으므로, 다른 수가 되었다가 같은 수로 돌아온 것은 가려내지 못한다. 두 배로 만드는 일은 값이 같으면 결과도 같아서 그래도 된다.

| 도구 | 맞는 자리 | 왜 |
|:----|:----|:---|
| `synchronized` | 변수 여럿을 함께 고치는 구간, 조건을 기다리는 구간 | 같은 락을 쓰는 구간에는 한 번에 한 스레드만 있다. 구간을 벗어나면 락이 저절로 놓인다 |
| `Lock` | 락을 얻지 못했을 때 물러나야 하거나, 기다리는 조건을 나누어야 하는 구간 | 얻고 놓는 일이 메서드 호출이다 |
| `volatile` | 한 스레드가 쓰고 다른 스레드들은 읽기만 하는 변수, 여러 스레드가 들어 있던 값과 관계없이 값을 넣는 변수 | 쓴 값이 보이게만 한다. 읽기와 쓰기를 한 덩어리로 묶지 않는다 |
| `AtomicInteger` | 여러 스레드가 늘리고 줄이는 수 하나 | 값 하나를 읽고 고쳐 쓰는 일을 메서드 하나가 원자적으로 한다 |

`AtomicInteger`가 원자적으로 만드는 것은 메서드 하나다. `get()`으로 읽고 그 값을 보고 `incrementAndGet()`을 부르는 코드는 8절의 `get()`과 `add()`처럼 두 호출 사이가 비어 있다.

---

## 13. 스레드 풀에 작업 맡기기

### 작업과 스레드를 나눈다

3절의 `Hello` 객체는 할 일을 적은 객체이고 스레드가 아니었다. 할 일을 적은 객체를 **작업**이라 하자. 작업마다 `Thread` 객체를 만들어 시작하는 코드에서는, 작업이 몰리는 만큼 스레드가 늘고, 작업 하나를 마친 스레드는 끝나 버린다. 스레드마다 호출 스택이 따로 있으므로 스레드가 느는 만큼 메모리가 든다.

**스레드 풀**은 작업을 실행할 스레드들을 모아 두고, 맡겨진 작업을 그 스레드들에게 실행시키는 객체다. 작업을 맡기는 쪽은 스레드를 만들지 않는다. 작업을 맡기고 풀을 닫는 메서드를 선언한 인터페이스가 `ExecutorService`다. 스레드를 몇까지 두는지, 맡겨진 작업을 어디에 두는지는 풀마다 다르다. 이 절에서 쓰는 풀은 스레드를 정한 수까지 두고, 그 스레드들이 모두 일하고 있으면 맡겨진 작업을 줄에 세워 두었다가 일을 마친 스레드에게 하나씩 실행시킨다. 작업을 마친 스레드는 끝나지 않고 다음 작업을 기다린다.

```text
┌───── 스레드를 둘까지 두는 풀 ──────┐
│ 맡긴 작업이 서는 줄                │
│   작업 5  작업 4  작업 3           │
├────────────────────────────────────┤
│ 풀의 스레드 1   작업 1을 실행한다  │
│ 풀의 스레드 2   작업 2를 실행한다  │
└────────────────────────────────────┘
```

```java
Thread me = Thread.currentThread();
ExecutorService pool =
    Executors.newFixedThreadPool(2);
boolean onMe = true;
try {
  Hello job = new Hello();
  Future<?> done = pool.submit(job);
  done.get();
  onMe = job.by == me;
} finally {
  pool.shutdown();
}
// onMe는 false
```

`Executors.newFixedThreadPool(2)`는 스레드를 둘까지 두는 스레드 풀을 만든다. `submit`은 작업을 풀에 맡기고 `Future` 객체를 돌려준다. 작업이 끝나기를 기다리지 않는다. `Future`는 맡긴 작업이 끝났는지를 알려 주고 그 결과를 내주는 객체다. `get()`은 작업이 끝날 때까지 부른 스레드를 기다리게 한다. `Runnable`의 `run()`은 값을 돌려주지 않으므로 `Future<?>`로 받았고, 이 `get()`이 돌려주는 것은 `null`이다.

3절의 `Hello` 객체를 그대로 맡겼고, `run()`을 실행한 것은 `main` 스레드가 아니라 풀의 스레드다. 작업이 여럿일 때 어느 작업을 어느 스레드가 실행하는지는 정해져 있지 않다. `shutdown()`은 풀을 닫는다. `get()`이 예외를 던져도 풀이 닫히도록 `finally` 블록에 두었다.

### Callable과 Future: 결과를 받는다

`Runnable`의 `run()`은 값을 돌려주지 않고, checked 예외를 선언에 적지 못한다. 결과가 있는 작업은 `Callable<V>`로 적는다. `Callable<V>`의 추상 메서드는 `V call() throws Exception` 하나다.

```java
class Square
    implements Callable<Integer> {
  int n;

  Square(int n) {
    this.n = n;
  }

  @Override
  public Integer call() {
    return n * n;
  }
}
```

```java
ExecutorService pool =
    Executors.newFixedThreadPool(2);
int sum = 0;
try {
  Future<Integer> f1 =
      pool.submit(new Square(3));
  Future<Integer> f2 =
      pool.submit(new Square(4));
  sum = f1.get() + f2.get();
} finally {
  pool.shutdown();
}
// sum은 25
```

`Callable<V>` 객체를 맡긴 `submit`은 `Future<V>` 객체를 돌려준다. 작업은 다른 스레드에서 실행되므로 `submit`이 돌아온 때에는 결과가 없을 수 있다. `get()`은 작업이 끝날 때까지 부른 스레드를 기다리게 하고, 끝나면 `call()`이 돌려준 값을 돌려준다. 보인다는 약속도 들어 있다. 작업을 맡기기까지 한 일은 그 작업을 실행하는 스레드에 보이고, 작업이 한 일은 `get()`이 돌아온 뒤에 `get()`을 부른 스레드에 보인다.

### 작업에서 난 예외

```java
class Fail
    implements Callable<Integer> {
  @Override
  public Integer call() {
    throw new IllegalStateException(
        "고장");
  }
}
```

```java
ExecutorService pool =
    Executors.newFixedThreadPool(1);
String why = "";
try {
  Future<Integer> f =
      pool.submit(new Fail());
  f.get();
} catch (ExecutionException e) {
  why = e.getCause().getMessage();
} finally {
  pool.shutdown();
}
// why는 "고장"
```

예외는 스레드를 넘지 않는다(6절). `call()`에서 난 예외는 풀의 스레드에서 났고, `main` 스레드의 호출 스택으로 올라오지 못한다. 그 예외는 `Future`에 담긴다. `get()`을 부르면 `ExecutionException`이 던져지고, 작업에서 난 예외는 그 예외의 원인으로 들어 있다. `get()`이 던질 수 있는 checked 예외는 하나 더 있다. 기다림이 인터럽트 때문에 끝나면 `InterruptedException`을 던진다. 이 예제에서 `get()`을 부르지 않으면 `main` 스레드는 작업에서 난 예외를 넘겨받지 않는다. 작업의 실패는 `Future`에 남는다.

| 메서드 | 하는 일 | 왜 |
|:----|:----|:---|
| `pool.submit(작업)` | 작업을 맡기고 `Future`를 돌려준다. 작업이 끝나기를 기다리지 않는다 | 작업은 풀의 스레드가 실행한다 |
| `future.get()` | 작업이 끝날 때까지 기다린 뒤 결과를 돌려준다. 작업이 예외로 끝났으면 `ExecutionException`을 던진다 | `submit`이 돌아온 때에는 작업이 끝나지 않았을 수 있다. 결과와 실패는 `Future`에 담겨 있다 |
| `pool.shutdown()` | 새 작업을 받지 않는다. 이미 맡은 작업은 실행한다. 그 작업들이 끝나기를 기다리지 않고 돌아온다 | 풀의 스레드는 다음 작업을 기다리므로, 작업이 더 없다는 것을 알려야 끝난다 |

### 풀을 닫는다

`newFixedThreadPool`이 만든 풀의 스레드는 데몬 스레드가 아니다. 작업을 실행한 풀의 스레드는 끝나지 않고 다음 작업을 기다리므로, 작업을 맡긴 풀을 닫지 않으면 `main` 메서드가 끝난 뒤에도 프로그램이 끝나지 않는다(6절). `shutdown()`을 부른 뒤에 `submit`을 부르면 `RejectedExecutionException`이 난다. 맡은 작업이 다 끝나면 풀의 스레드도 끝난다.

### 함께 쓰는 컬렉션

`ArrayList`와 `HashMap`은 여러 스레드가 함께 쓸 때 필요한 차례와 약속을 저절로 만들어 주지 않는다. 여러 스레드가 한 컬렉션을 함께 쓰고 그 가운데 하나라도 컬렉션을 고친다면, 그것은 컬렉션을 쓰는 코드가 만들어야 한다. 읽는 구간과 고치는 구간이 모두 같은 락을 얻게 하는 것이 한 가지 방법이다. `java.util.concurrent` 패키지에는 여러 스레드가 함께 쓰도록 만든 컬렉션이 있다.

| 컬렉션 | 하는 일 | 왜 |
|:----|:----|:---|
| `ConcurrentHashMap` | 여러 스레드가 바깥에서 락을 얻지 않고 `get`과 `put`을 불러도 되는 맵이다. 메서드 하나하나가 그렇다. `get`으로 확인한 뒤 `put`을 부르는 코드는 두 호출 사이가 비어 있다 | 맵 전체를 락 하나로 지키면 한 번에 한 스레드만 맵을 쓴다 |
| `BlockingQueue` | 넣고 꺼내는 컬렉션인 큐다. `take()`는 큐가 비어 있으면, `put()`은 큐가 가득 차 있으면 부른 스레드를 기다리게 한다 | 10절의 `Stock`처럼 조건을 기다리는 일을 큐가 맡는다 |

---

## 14. 실행을 따라가기

진열대와 점원을 한 프로그램에 모았다.

```java
// Store.java
class Shelf {
  private int count;

  synchronized void put() {
    count++;
    notifyAll();
  }

  synchronized void take()
      throws InterruptedException {
    while (count == 0) {
      wait();
    }
    count--;
  }

  synchronized int count() {
    return count;
  }
}

class Seller implements Runnable {
  private final Shelf shelf;
  int sold;

  Seller(Shelf shelf) {
    this.shelf = shelf;
  }

  @Override
  public void run() {
    try {
      for (int i = 0; i < 3; i++) {
        shelf.take();
        sold++;
      }
    } catch (InterruptedException e) {
    }
  }
}

public class Store {
  public static void main(
      String[] args)
      throws InterruptedException {
    Shelf shelf = new Shelf();
    Seller s1 = new Seller(shelf);
    Seller s2 = new Seller(shelf);
    Thread a = new Thread(s1, "a");
    Thread b = new Thread(s2, "b");
    a.start();
    b.start();
    for (int i = 0; i < 6; i++) {
      shelf.put();
    }
    a.join();
    b.join();
    String line = s1.sold
        + " " + s2.sold
        + " " + shelf.count()
        + " " + a.getState();
    System.out.println(line);
  }
}
```

세 스레드가 `Shelf` 객체 하나를 함께 쓴다. `main` 스레드는 진열대에 물건을 여섯 번 올리고, 스레드 `a`와 `b`는 세 개씩 꺼낸다. 무엇이 정해져 있고 무엇이 정해져 있지 않은지를 따지면 이렇다.

| 물음 | 답 | 왜 |
|:----|:----|:---|
| `a`와 `b` 가운데 어느 스레드가 먼저 `take()`에 들어가는가 | 정해져 있지 않다 | 시작한 차례가 실행되는 차례를 정하지 않는다 |
| `put()`과 `take()`는 어떤 차례로 섞이는가 | 정해져 있지 않다 | 세 스레드는 저마다 락을 얻는 대로 구간에 들어간다 |
| `wait()`를 부르는 스레드가 있는가 | 실행에 따라 다르다 | `count`가 0일 때 `take()`에 들어간 스레드만 기다린다 |
| `count`가 0보다 작아지는가 | 그런 일은 없다 | `take()`는 락을 쥔 채 `count`가 0이 아닌 것을 확인하고 줄인다. 확인과 줄이기 사이에 다른 스레드가 끼어들지 못한다 |
| 물건이 모자라거나 알림을 놓쳐서 `take()`가 끝없이 기다리는가 | 그런 일은 없다 | `put()`은 부를 때마다 기다리는 스레드를 모두 깨우고, 깨어난 스레드는 락을 쥔 채 `count`를 다시 확인한다. 올리는 것이 여섯이고 꺼내는 것이 여섯이다 |
| `s1.sold`와 `s2.sold` | 둘 다 3이다 | `sold`는 스레드 하나만 고친다. `main` 스레드는 `join()`이 돌아온 뒤에 읽는다 |
| `shelf.count()` | 0이다 | 여섯 번 늘렸고 여섯 번 줄였다. 늘리고 줄이는 구간은 같은 락을 쥔다 |

섞이는 차례 가운데 하나를 골라 따라가면 이렇다. 다른 실행에서는 다른 차례가 나올 수 있다.

| 차례 | 스레드 | 하는 일 | 그 뒤의 모습 | 왜 |
|:----|:----|:----|:----|:---|
| 1 | `main` | `a.start()`, `b.start()` | 스레드가 셋이다 | `start()`는 새 스레드가 일을 마치기를 기다리지 않는다 |
| 2 | `a` | `take()`에 들어가 `wait()`를 부른다 | `count`는 0이고, `a`는 락을 놓고 기다린다 | 락을 쥔 채 기다리면 `put()`이 들어오지 못한다 |
| 3 | `main` | `put()`을 부른다 | `count`는 1이고, `a`가 깨어난다 | `notifyAll()`이 대기 집합의 스레드를 깨운다 |
| 4 | `b` | `take()`에 들어가 `count`를 줄이고, `take()`에서 돌아와 `sold`를 늘린다 | `count`는 0이고 `s2.sold`는 1이다 | 깨어난 `a`보다 `b`가 먼저 락을 얻었다 |
| 5 | `a` | 락을 얻어 `wait()`에서 돌아오고, `count`를 다시 읽는다 | `count`가 0이므로 다시 `wait()`를 부른다 | 깨어났다는 것은 조건이 맞는다는 뜻이 아니다 |
| 6 | 세 스레드 | `main`은 `put()`을 다섯 번 더 부르고, `a`와 `b`는 `a`가 기다리던 것을 포함해 다섯 개를 더 꺼낸다 | `count`는 0이고 두 `sold`는 3이다 | 구간마다 한 스레드씩 실행한다 |
| 7 | `main` | `a.join()`과 `b.join()`이 돌아온다 | 두 스레드가 끝났다 | `join()`이 돌아온 뒤에 읽으므로 두 스레드가 쓴 값이 보인다 |
| 8 | `main` | 네 값을 빈칸으로 잇는다 | `line`은 `"3 3 0 TERMINATED"`이다 | `join()`이 돌아온 뒤의 스레드는 `TERMINATED`에서 달라지지 않는다 |

세 원리가 이 프로그램에 모두 들어 있다. `run()`의 `i`는 스레드마다 따로 있고, `shelf`가 가리키는 객체의 `count`는 세 스레드가 함께 쓴다. 세 스레드가 섞이는 차례는 정해져 있지 않지만, 프로그램이 필요한 차례를 만들었으므로 `line`은 실행할 때마다 같다. 꺼내기는 물건이 있을 때만 일어나고, 결과를 읽는 일은 두 스레드가 끝난 뒤에 일어난다. 그 차례와 보인다는 약속을 만든 것은 `Shelf` 객체 하나의 락과 대기 집합, 그리고 `join()`이다.

---

## 핵심 정리

| 항목 | 핵심 | 왜 |
|:----|:----|:---|
| 스레드 | 프로세스 안에서 코드를 실행하는 흐름이다. 호출 스택은 스레드마다 따로 있고, 힙의 객체는 그 참조를 가진 스레드들이 함께 쓴다 | 지역 변수는 다른 스레드가 보지 못하고, 객체의 변수는 참조를 가진 스레드가 모두 읽고 쓸 수 있다 |
| 실행되는 차례 | 서로 다른 스레드의 문장이 섞이는 차례는 정해져 있지 않다 | 어느 스레드가 언제 실행되는지는 프로그램 바깥의 스케줄러가 정한다 |
| `Runnable` | 할 일을 `run()`에 적는 인터페이스다. 구현한 객체를 만드는 것으로는 스레드가 생기지 않는다 | 할 일과 그것을 실행하는 스레드를 나눈다 |
| `start()` | 새 스레드를 시작시키고 돌아온다. `Thread` 객체 하나에 한 번만 부른다 | `run()`은 새 스레드의 호출 스택에서 실행된다 |
| `run()`을 직접 부르면 | 부른 스레드가 실행한다. 새 스레드는 생기지 않는다 | 메서드 호출이다 |
| `sleep(ms)` | 부른 스레드를 그 시간쯤 쉬게 한다 | 클래스 메서드다. 다른 스레드가 일을 마쳤다는 약속도, 쓴 값이 보인다는 약속도 주지 않는다 |
| `join()` | 그 스레드가 끝날 때까지 부른 스레드를 기다리게 한다 | 시작된 스레드에 부른 `join()`이 돌아온 뒤에는 그 스레드가 끝나 있고, 그 스레드가 쓴 값이 보인다 |
| 스레드의 상태 | `NEW`, `RUNNABLE`, `BLOCKED`, `WAITING`, `TIMED_WAITING`, `TERMINATED` | 읽은 값은 그 뒤에 달라질 수 있어서, 차례를 만드는 데 쓰지 못한다 |
| `interrupt()` | 인터럽트 상태를 켠다. `sleep`, `join`, `wait`의 기다림이 인터럽트 때문에 끝나면 그 메서드가 `InterruptedException`을 던지고 상태는 꺼진다 | 멈출지와 멈출 자리는 알림을 받은 스레드의 코드가 정한다 |
| 예외와 스레드 | 예외는 그것이 난 스레드의 호출 스택만 올라간다. `run()`에서도 잡지 못하면 그 스레드가 끝난다 | 다른 스레드의 try 블록은 이 호출 스택에 있지 않다 |
| 데몬 스레드 | JVM은 데몬 스레드가 아닌 스레드가 모두 끝나면 끝내는 절차를 시작한다 | 데몬 스레드는 끝나기를 기다릴 필요가 없다고 표시한 스레드다 |
| 사라지는 갱신 | `count++`는 읽기, 더하기, 쓰기다. 두 스레드가 같은 값을 읽으면 한 번의 갱신이 사라진다 | 한 스레드의 읽기와 쓰기 사이에 다른 스레드가 끼어든다 |
| `synchronized` | 객체의 락을 쥐어야 실행되는 구간을 만든다. 구간을 벗어나면 락을 놓는다 | 이 락은 객체마다 하나이고 한 번에 한 스레드만 쥔다 |
| 어느 락인가 | 인스턴스 메서드는 `this`, 클래스 메서드는 `Class` 객체, 블록은 괄호 안의 객체 | 같은 변수를 다루는 구간이 같은 객체의 락을 얻어야 서로를 막는다 |
| 재진입 | 락을 쥔 스레드는 그 락을 다시 얻을 수 있다. 얻은 횟수만큼 벗어나야 놓인다 | 락을 쥐는 것은 스레드다 |
| `volatile` | 그 변수에 쓴 값과 쓰기까지 한 일이, 그 뒤에 그 변수를 읽는 다른 스레드에 보인다. `count++`를 원자적으로 만들지 않는다 | 락을 얻지 않는다. 약속은 쓰기와 그 뒤의 읽기 사이에만 붙는다 |
| 보인다는 약속 | `start()`를 부르기까지와 그 스레드, 그 스레드와 그 스레드가 끝난 것을 확인한 뒤, `interrupt()`와 그것을 알아챈 뒤, 락을 놓기까지와 그 락을 얻은 뒤, `volatile` 변수의 쓰기와 그 뒤의 읽기에 있다. `Lock`, `AtomicInteger`, `Future`에도 저마다 있다 | 약속이 있는 자리를 거치지 않으면 다른 스레드가 쓴 값이 보일 수도 보이지 않을 수도 있다 |
| `wait()` | 그 객체의 대기 집합에 들어가며 그 객체의 락을 놓고 기다린다. 락을 쥐고 부르고, 조건은 `while`로 다시 확인한다 | 락을 놓아야 조건을 바꿀 스레드가 들어온다. 깨어났다는 것은 조건이 맞는다는 뜻이 아니다 |
| `notifyAll()` | 그 객체의 대기 집합에 있는 스레드를 모두 깨운다 | 락과 대기 집합이 객체에 있어서 `Object`의 메서드다 |
| 교착 상태 | 스레드들이 저마다 다른 스레드가 놓아야 얻는 것을 기다려 어느 스레드도 나아가지 못한다. 락을 여럿 얻는 스레드들이 같은 차례로 얻으면 서로가 쥔 락을 기다리는 일은 생기지 않는다 | 앞 차례의 락을 얻지 못한 스레드는 뒤 차례의 락을 쥐고 있지 않다 |
| `Lock`, `Condition` | 메서드로 얻고 놓는 락과, 그 락에 딸린 대기 집합이다. `unlock()`은 `finally` 블록에서 부른다 | 얻지 못하면 물러날 수 있고, 기다리는 조건을 나눌 수 있다 |
| `AtomicInteger` | 수 하나를 읽고 고쳐 쓰는 일을 메서드 하나가 원자적으로 한다 | `compareAndSet`은 담긴 값이 기대한 값과 같을 때만 바꾸고, 같지 않으면 부른 쪽이 다시 한다 |
| 스레드 풀 | 모아 둔 스레드들이 맡겨진 작업을 나누어 실행한다. `shutdown()`으로 닫는다 | 작업과 스레드를 나눈다. 작업을 실행한 풀의 스레드는 다음 작업을 기다리므로 닫아야 끝난다 |
| `Future` | 맡긴 작업이 끝났는지를 알려 주고 그 결과를 내주는 객체다. `get()`은 끝날 때까지 기다린다 | `submit`은 작업이 끝나기를 기다리지 않는다. 결과와 실패는 `Future`에 담겨 있다가 `get()`으로 건너온다 |

{{< callout type="info" >}}
**용어 정리**

- **프로세스**: 실행 중인 프로그램. 운영체제가 메모리를 따로 떼어 준다
- **스레드**: 프로세스 안에서 코드를 차례로 실행하는 흐름. 호출 스택을 하나씩 가진다
- **`main` 스레드**: `main` 메서드를 부르는 스레드
- **코어**: CPU 안에서 명령을 실행하는 단위
- **스케줄러**: 어느 스레드를 언제 실행시킬지 정하는, 프로그램 바깥의 부분
- **병행과 병렬**: 실행되는 동안이 겹치는 흐름이 여럿 있는 것과, 여러 흐름이 같은 시각에 실행되는 것
- **`Runnable`**: 할 일을 `run()`에 적는 인터페이스
- **인터럽트 상태**: 멈춰 달라는 알림이 왔는지를 적는, 스레드마다 하나씩 있는 표시
- **데몬 스레드**: JVM이 끝나기를 기다리지 않는 스레드
- **경쟁 상태**: 스레드들이 섞이는 차례에 따라, 지켜야 할 조건이 깨지는 실행이 생기는 것
- **원자적**: 다른 스레드에서 보았을 때 중간이 없는 것. 하나도 하지 않았거나 다 한 것으로만 보인다
- **객체의 락**: 객체마다 딸린 모니터의 락. 한 번에 한 스레드만 쥐고, `synchronized`가 얻고 놓는다
- **임계 영역**: 한 번에 한 스레드만 실행해야 하는 코드 구간
- **재진입**: 락을 쥔 스레드가 그 락을 다시 얻는 것
- **`volatile`**: 변수에 쓴 값과 쓰기까지 한 일이, 그 뒤에 그 변수를 읽는 다른 스레드에 보이게 하는 선언
- **대기 집합**: `wait()`를 부른 스레드들이 기다리는, 객체마다 하나씩 있는 자리
- **교착 상태**: 스레드들이 저마다 다른 스레드가 놓아야 얻는 것을 기다려, 어느 스레드도 나아가지 못하는 상태
- **`Lock`과 `Condition`**: 메서드로 얻고 놓는 락과, 그 락을 놓고 기다리는 자리
- **`AtomicInteger`**: `int` 값 하나를 원자적으로 갱신하는 메서드를 가진 클래스
- **작업**: 스레드에 시킬 일을 적은 객체. `Runnable`이나 `Callable`을 구현한다
- **스레드 풀**: 모아 둔 스레드들에게 맡겨진 작업을 실행시키는 것. `ExecutorService`로 다룬다
- **`Future`**: 맡긴 작업이 끝났는지를 알려 주고 그 결과를 내주는 객체
{{< /callout >}}
