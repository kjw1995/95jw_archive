---
title: "Chapter 13. 쓰레드 (Thread)"
date: 2026-01-08
weight: 13
---

스레드는 한 프로그램 안에서 여러 일을 함께 진행하게 해 주지만, 흐름이 하나일 때는 없던 문제를 데려온다. `StringBuffer`의 동기화는 왜 비용인가, 동기화 래퍼를 씌운 컬렉션은 왜 반쪽짜리이고 왜 `ConcurrentHashMap`을 쓰라는가, `Object`에는 왜 `wait()`와 `notify()`가 있는가. 전부 스레드 이야기다. 이 장의 규칙들은 세 원리에서 나온다. 첫째, **스레드는 스택만 따로 갖고 힙은 함께 쓴다.** 그래서 문제도 해법도 전부 공유된 힙 위의 객체에 있다. 둘째, **"동시에"가 만드는 문제는 원자성, 가시성, 순서 셋으로 나뉜다.** `synchronized`가 무엇을 해결하고 `volatile`이 무엇을 못 하는지는 이 구분에서 결정된다. 셋째, **스레드를 만들지 말고 작업을 넘겨라.** `Runnable`을 권하는 이유, `ExecutorService`가 표준이 된 이유, Java 21의 가상 스레드가 나온 이유가 한 줄로 이어진다. 스레드 실행은 비결정적이라 이 장의 예제 결과는 실행할 때마다 달라질 수 있다.

---

## 1. 프로세스와 스레드: 스택은 따로, 힙은 함께

### 1.1 무엇이 다른가

프로세스는 실행 중인 프로그램이고, 운영체제가 메모리를 따로 떼어 준 단위다. 스레드는 그 프로세스 안에서 실제로 명령을 실행하는 흐름이고, 모든 프로세스에는 스레드가 적어도 하나 있다. 자바 프로그램에서는 `main()`을 실행하는 `main` 스레드가 그 첫 번째다.

```text
┌──────────────────────────────┐
│ 프로세스                     │
│ ┌──────┐ ┌──────┐ ┌──────┐   │
│ │ T1   │ │ T2   │ │ T3   │   │
│ │ 스택 │ │ 스택 │ │ 스택 │   │
│ └──────┘ └──────┘ └──────┘   │
│ 공유: 힙, 메서드 영역, 코드  │
└──────────────────────────────┘
```

메서드는 호출 스택의 프레임 위에서 실행되고, 스레드마다 그 스택이 하나씩 있다. 지역 변수와 매개변수는 스레드가 각자 갖고, 힙의 객체와 `static` 변수는 같은 프로세스의 모든 스레드가 함께 본다. 이 한 문장이 이 장의 절반이자 첫째 원리다. 지역 변수에 담긴 기본형 값과, 메서드 안에서 만들어 밖으로 내보내지 않은 객체만 다루는 메서드는 스레드가 몇 개든 안전하다. 지역 변수라도 여러 스레드가 함께 보는 객체를 가리키면 이야기가 다르다. 힙의 객체를 여러 스레드가 바꾸는 순간부터 4절의 문제가 시작된다.

스레드가 "가벼운 프로세스"로 불리는 이유도 여기 있다. 프로세스를 새로 만들면 메모리 공간을 통째로 준비해야 하지만, 스레드는 같은 메모리 공간 안에 스택 하나와 실행 상태만 더하면 된다. 스레드끼리 전환할 때도 주소 공간을 바꿀 필요가 없어 프로세스 전환보다 싸다. 다만 싸다는 것이 공짜라는 뜻은 아니다. 스레드 하나가 운영체제 스레드 하나를 차지하고, 스택으로 쓸 주소 공간도 미리 예약한다. 스택의 기본 크기는 플랫폼마다 다르고(64비트에서 대개 1MB) `-Xss`로 조정한다. 스레드를 수만 개씩 만들기 어려운 이유이고, 이 비용이 8절의 가상 스레드를 낳았다.

### 1.2 병행과 병렬, 언제 이득인가

실행 시간이 겹치는 여러 흐름을 함께 다루는 것을 **병행**(concurrent)이라 한다. 코어가 하나면 스레드가 여럿이어도 한 순간에 하나만 실행된다. 운영체제가 아주 짧은 시간 단위로 스레드를 번갈아 실행해서 동시에 도는 것처럼 보일 뿐이다. 코어가 여럿이면 여러 흐름이 같은 순간에 정말 동시에 실행될 수 있고, 이것이 **병렬**(parallel)이다. 하나의 작업을 여러 조각으로 나눠 동시에 처리하는 것을 가리켜 병렬이라 부르기도 한다. 둘의 구분이 중요한 이유는 멀티스레드가 언제 이득인지가 여기서 갈리기 때문이다.

| 작업의 성격 | 코어 | 멀티스레드 효과 | 왜 |
|:------------|:-----|:----------------|:---|
| CPU 계산만 | 1개 | 없다. 전환 비용만 든다 | 한 순간에 하나만 돌고, 바꿔 끼우는 데 비용이 든다 |
| CPU 계산만 | 여러 개 | 코어 수까지 빨라진다 | 정말 동시에 돈다. 나누고 합치는 비용만큼은 못 미친다 |
| 파일, 네트워크, DB 대기 | 상관없음 | 크다. 기다리는 동안 다른 일을 한다 | 기다리는 스레드는 CPU를 쓰지 않는다 |
| 사용자 입력 대기 | 상관없음 | 크다. 화면이 멈추지 않는다 | 입력을 기다리는 스레드와 화면을 그리는 스레드가 따로다 |

CPU 계산은 코어가 여럿일 때만 이득이고, 그마저 스레드 수만큼 정비례하지는 않는다. 같은 계산을 네 스레드로 나누면 네 배가 아니라 그보다 덜 빨라지는 것이 보통인데, 스레드를 만들고 결과를 합치는 비용과 메모리 대역폭을 네 스레드가 나눠 쓰기 때문이다. 반면 대기가 대부분인 작업은 코어가 하나여도 이득이 크다. 네트워크 응답을 기다리는 동안 CPU는 놀고 있으므로 다른 스레드가 그 시간을 쓸 수 있다. 서버가 요청마다 스레드를 하나씩 쓰는 이유가 이것이다.

이득의 대가는 세 가지다. 공유하는 것을 맞춰야 하고(동기화), 서로 기다리다 영원히 멈출 수 있고(교착), 실행 순서가 매번 달라 재현되지 않는 버그가 생긴다.

---

## 2. 스레드 만들기와 시작하기

### 2.1 Thread를 상속할까, Runnable을 구현할까

```java
// 방법 1. Thread 상속
class MyThread extends Thread {
    @Override public void run() {
        System.out.println(getName());
    }
}
// 방법 2. Runnable 구현
class MyTask implements Runnable {
    @Override public void run() {
        Thread me =
            Thread.currentThread();
        String n = me.getName();
        System.out.println(n);
    }
}

new MyThread().start();
new Thread(new MyTask()).start();
Runnable r =
    () -> System.out.println("lambda");
new Thread(r).start();   // 람다식으로
```

`Thread`를 상속하면 `getName()`처럼 조상의 메서드를 바로 부를 수 있고, `Runnable`을 구현하면 `Thread.currentThread()`로 지금 실행 중인 스레드를 얻어서 부른다. 둘 다 되지만 `Runnable`이 답이다. 이유는 둘이다. 자바는 단일 상속이라 `Thread`를 상속하면 다른 조상을 둘 수 없고, 더 근본적으로 **"할 일"과 "그것을 실행하는 스레드"는 다른 것**이기 때문이다. `Runnable`은 할 일만 담은 객체라서 `Thread`에 넘길 수도, 7절의 `ExecutorService`에 넘길 수도, 8절의 가상 스레드에 넘길 수도 있다. `Thread`를 상속하면 할 일이 스레드 하나에 묶인다. 이 장의 셋째 원리가 여기서 시작된다.

### 2.2 start()와 run()은 다른 것이다

```java
Thread t = new Thread(() -> {
    Thread me = Thread.currentThread();
    System.out.println("run by "
        + me.getName());
}, "worker");

t.run();     // run by main
// 그냥 메서드 호출이다
t.start();   // run by worker
// 새 스레드에서 실행된다
t.start();
// IllegalThreadStateException
// 스레드는 한 번만 시작한다
```

`run()`을 직접 부르면 `main` 스레드의 스택 위에서 평범한 메서드 호출로 실행된다. 새 스레드는 `start()`가 만든다. JVM에 새 스택을 요구하고, 운영체제 스레드를 얻고(8절의 가상 스레드는 예외다), 그 위에서 `run()`을 부르는 것이 `start()`의 일이다. `start()`는 아직 시작하지 않은 스레드에만 부를 수 있어서, 실행 중이든 이미 끝났든 두 번째 `start()`는 예외다. 끝난 스레드는 스택이 걷혀 되살릴 수도 없다. 같은 일을 다시 하려면 `Runnable`을 새 `Thread`에 다시 넘긴다.

스택이 다르다는 사실에서 두 가지가 따라온다. 첫째, 예외 전파는 스택을 거슬러 오르는 것이라 **스레드 경계를 넘지 않는다.** 자식 스레드에서 난 예외는 자식의 스택 끝에서 그 스레드만 끝내고, `main`은 모른 채 계속 돈다. 따로 처리기를 달지 않았다면 그 스레드가 속한 스레드 그룹의 `uncaughtException()`이 받고, 전역 기본 처리기(`Thread.setDefaultUncaughtExceptionHandler()`)도 없으면 "Exception in thread ..." 메시지와 스택 트레이스를 찍는다. 스레드의 예외를 잡으려면 `run()` 안에서 잡거나 `setUncaughtExceptionHandler()`를 달아야 한다. 둘째, 프로그램은 `main()`이 끝나도 끝나지 않는다. `System.exit()`로 직접 끝내지 않는 한, JVM은 **사용자 스레드가 하나도 남지 않았을 때** 종료된다.

### 2.3 데몬, 우선순위, 그룹

그 종료 조건에서 제외되는 것이 데몬 스레드다. 자동 저장이나 캐시 정리처럼 다른 스레드를 돕는 배경 작업은 사용자 스레드가 모두 끝나면 같이 끝나야 하므로, `setDaemon(true)`로 표시하면 JVM이 종료를 기다리지 않는다. JVM도 `Reference Handler`, `Finalizer`, `Signal Dispatcher` 같은 데몬 스레드를 띄워 둔다. `Thread.getAllStackTraces()`로 살아 있는 플랫폼 스레드를 모두 받아 보면 `main` 말고는 대부분 이런 데몬이다.

```java
Thread daemon = new Thread(() -> {
    while (true) {
        try { Thread.sleep(1000); }
        catch (InterruptedException e) {
            break;
        }
        // 자동 저장 같은 배경 작업
    }
});
daemon.setDaemon(true);  // start() 전에
daemon.start();
```

`setDaemon()`은 `start()` 전에 불러야 하고, 실행 중인 스레드에 부르면 `IllegalThreadStateException`이다. 데몬 스레드가 만든 스레드는 따로 정하지 않으면 데몬이 된다. 만든 스레드의 설정을 물려받기 때문이다. 데몬은 마지막 사용자 스레드가 끝나 JVM이 종료될 때 하던 일 중간에 끊길 수 있고, `finally` 블록이 실행된다는 보장도 없다. 파일 쓰기처럼 중간에 끊기면 안 되는 일을 데몬에 맡기면 안 되는 이유다.

우선순위는 1부터 10까지이고, 따로 정하지 않으면 만든 스레드의 값을 물려받는다(`main`은 5). `setPriority()`는 실행 중에도 부를 수 있지만 **운영체제에 주는 힌트**일 뿐이라 무시될 수 있고, HotSpot JVM은 리눅스 기본 설정에서 아예 반영하지 않는다. 실행 순서를 정해야 한다면 우선순위가 아니라 `join()`, `CountDownLatch`, `CompletableFuture` 같은 조정 도구를 쓰고, 작업마다 중요도가 다르다면 스레드가 아니라 작업에 우선순위를 매겨 `PriorityQueue`에서 꺼내 쓴다.

스레드 그룹은 관련된 스레드를 묶어 관리하려던 초기 장치다. 그룹을 지정하지 않은 스레드는 만든 스레드의 그룹에 들어가고, 2.2절의 기본 예외 출력도 그룹이 맡는다. 하지만 그룹 단위로 스레드를 멈추고 재개하던 기능은 3.3절의 `stop()`과 같은 이유로 폐기되었고, 스레드 묶음의 관리는 7절의 `ExecutorService`가 대신한다.

---

## 3. 스레드의 상태와 제어

### 3.1 여섯 가지 상태

```text
NEW
 │ start()
 ▼
RUNNABLE ◀──────┐ 락 획득, 깨어남,
 │   │          │ 시간 만료
 │   ▼          │
 │ BLOCKED      │
 │ WAITING      │
 │ TIMED_WAITING┘
 │
 │ run() 종료
 ▼
TERMINATED
```

| 상태 | 언제 | 왜 따로 있나 |
|:-----|:-----|:-------------|
| `NEW` | 만들었지만 `start()` 전 | 스택이 아직 없다 |
| `RUNNABLE` | 실행 중이거나 CPU를 기다리는 중. 플랫폼 스레드가 소켓 읽기처럼 운영체제 안에서 막힌 경우도 여기 든다 | 그 구분은 운영체제의 몫이라 JVM은 합쳐 본다 |
| `BLOCKED` | 다른 스레드가 쥔 `synchronized` 락을 기다림. `wait()`에서 깨어나 락을 다시 얻으려 할 때도 | 락이 풀리면 JVM이 깨운다. 기한이 없다 |
| `WAITING` | `wait()`, `join()`, `LockSupport.park()`로 기한 없이 대기 | 누군가 `notify()`하거나 상대가 끝나야 깬다 |
| `TIMED_WAITING` | `sleep(ms)`, `wait(ms)`, `join(ms)`, `LockSupport.parkNanos()` | 시간이 지나면 스스로 깬다 |
| `TERMINATED` | `run()`이 끝남 | 예외로 끝나도 같다. 스택이 걷혀 다시 시작하지 못한다 |

`RUNNABLE`이 "실행 중"과 "실행 대기"를 합친 상태인 것은 그 구분이 JVM이 아니라 운영체제 스케줄러의 몫이기 때문이다. 같은 이유로 네트워크 응답을 기다리며 운영체제 안에서 멈춘 플랫폼 스레드도 JVM에게는 `RUNNABLE`로 보인다. 락을 기다린다고 모두 `BLOCKED`인 것도 아니다. `BLOCKED`는 `synchronized`의 락을 기다릴 때만이고, 6절의 `ReentrantLock`을 기다리는 스레드는 `LockSupport.park()`로 잠들어 `WAITING`이다(시간을 준 `tryLock()`이면 `TIMED_WAITING`). `notify()`로 깨어난 스레드도 곧바로 `RUNNABLE`이 되지 않는다. 락을 다시 얻을 때까지 `BLOCKED`를 거친다. `getState()`로 상태를 읽을 수 있지만 읽는 순간 이미 바뀌었을 수 있으므로 디버깅용이지 제어용이 아니다.

### 3.2 sleep, join, yield

```java
Thread worker = new Thread(() -> {
    // 오래 걸리는 작업
});
worker.start();

Thread.sleep(1000);  // 나를 1초 재운다
worker.join(3000);   // 최대 3초만
worker.join();       // 끝날 때까지
Thread.yield();      // CPU 양보 힌트
```

`sleep()`이 `static`이라는 점이 자주 오해를 낳는다. `worker.sleep(1000)`이라고 써도 잠드는 것은 `worker`가 아니라 **그 코드를 실행 중인 스레드**다. 다른 스레드를 재우는 방법은 없다. 자는 동안에도 쥐고 있던 락은 놓지 않는다. `join()`은 `static`이 아니다. 부른 스레드가 특정 스레드의 종료를 기다리는 것이라 그 스레드에 대고 부른다. 시간을 준 `join(3000)`은 시간이 다 되어도 그냥 돌아오므로, 돌아왔다고 상대가 끝났다는 뜻은 아니다(`isAlive()`로 확인한다). `yield()`는 CPU를 양보하겠다는 힌트일 뿐 무시될 수 있다. 조건이 될 때까지 빈 루프를 돌며 확인하는 **바쁜 대기**(busy waiting)는 CPU를 태우는데, `yield()`를 끼워도 낭비가 줄 뿐 사라지지는 않는다. 기다림은 5.2절의 `wait()`나 7.5절의 `BlockingQueue`처럼 잠드는 도구로 한다. 스레드는 자기만 재울 수 있고, 남에게는 부탁만 할 수 있다는 것이 3.3절의 원칙이다.

### 3.3 interrupt: 멈추라고 부탁하기

```java
static boolean cancelled() {
    return Thread.currentThread()
                 .isInterrupted();
}
static void download() {
    for (int i = 0; i < 100; i++) {
        if (cancelled()) return;
        // 부탁이 왔으면 스스로 멈춘다
        try { Thread.sleep(100); }
        catch (InterruptedException e) {
            return;   // 자다가 깨워졌다
        }
    }
}

Thread t = new Thread(() -> download());
t.start();
Thread.sleep(500);
t.interrupt();   // 멈추라는 부탁
```

`interrupt()`는 스레드를 멈추지 않는다. 그 스레드의 **인터럽트 플래그**를 켜서 멈춰 달라는 신호를 보낼 뿐이고, 멈출지는 그 스레드가 신호를 보고 스스로 정한다. 잠든 스레드라면 기다리던 도구가 이 신호에 각자 반응한다. `sleep`, `wait`, `join`으로 잠들어 있으면 `InterruptedException`으로 깨워 주는데, 이때 플래그는 지워진 채로 깨어난다. 다른 대기 도구는 각자의 방식으로 반응한다. `LockSupport.park()`는 예외 없이 그냥 돌아오고, 인터럽트 가능한 채널의 I/O는 채널을 닫으며 예외를 던진다. 실행 중인 스레드는 `isInterrupted()`로 직접 확인해야 하며, `Thread.interrupted()`는 확인과 동시에 플래그를 지운다. 예외를 잡고 아무것도 안 하면 부탁이 사라지므로, 처리할 수 없는 자리에서는 `Thread.currentThread().interrupt()`로 플래그를 다시 켜서 위로 전달한다.

왜 이렇게 번거로운가. 처음에는 밖에서 스레드를 제어하는 `stop()`, `suspend()`, `resume()`이 있었다. `stop()`은 스레드를 즉시 죽이는데, 그 스레드가 락을 쥔 채 객체를 반쯤 고치던 중이면 락은 풀리고 객체는 깨진 채로 남는다. 다른 스레드는 깨진 객체를 보게 되고 그것을 막을 방법이 없다. `suspend()`는 반대로 락을 쥔 채 스레드를 세워 둔다. `resume()`을 불러 줄 스레드가 그 락을 기다리고 있으면 둘 다 영원히 멈춘다. 그래서 셋 다 일찍부터 사용 금지였고, JDK 21에서는 부르면 모두 `UnsupportedOperationException`을 던진다. 남은 방법은 협력뿐이다. 멈춰야 하는 스레드가 스스로 안전한 지점에서 멈춘다.

```java
class Worker implements Runnable {
    // volatile인 이유는 4.2절
    volatile boolean running = true;

    public void run() {
        Thread me =
            Thread.currentThread();
        while (running
               && !me.isInterrupted()) {
            // 한 단위의 작업
        }
    }
    void cancel() { running = false; }
}
```

플래그와 인터럽트를 함께 보는 이유는 둘이 맡는 자리가 달라서다. 플래그는 바깥 코드가 이 작업 객체에 직접 내리는 취소 신호이고, 인터럽트는 스레드를 가진 쪽(7절의 풀 같은)이 보내는 신호다. 플래그를 바꿔도 `sleep()`으로 잠든 스레드는 깨어날 때까지 모르지만, 인터럽트는 잠든 스레드에게 취소를 바로 전한다.

---

## 4. 공유의 세 가지 문제: 원자성, 가시성, 순서

### 4.1 원자성: count++는 한 번에 일어나지 않는다

```java
class Counter {
    int count = 0;
    void increment() { count++; }
}

Counter c = new Counter();
Runnable job = () -> {
    for (int i = 0; i < 100_000; i++) {
        c.increment();
    }
};
Thread a = new Thread(job);
Thread b = new Thread(job);
a.start(); b.start();
a.join(); b.join();
System.out.println(c.count);
// 200000이 보장되지 않는다
```

20만보다 작은 값이 나올 수 있고, 20만이 나와도 다음 실행에서 또 그렇다는 보장이 없다. 두 스레드가 실제로 겹쳐 돌았는지, JIT가 루프를 어떻게 바꿨는지에 따라 결과가 달라진다. 문제는 `count++`가 바이트코드에서 읽기, 더하기, 쓰기의 여러 명령으로 나뉜다는 데 있다.

```text
count++  →  getfield count    읽기
            iconst_1
            iadd              더하기
            putfield count    쓰기
 (this를 올리는 aload_0, dup 생략)
```

```text
count = 0
스레드 A          스레드 B
읽기  0
                  읽기  0
더하기 1
                  더하기 1
쓰기  1
                  쓰기  1  ← 손실
```

두 스레드가 같은 0을 읽으면 둘 다 1을 쓰고 한 번의 증가가 사라진다. 이렇게 결과가 실행 순서에 따라 달라지는 상태를 **경쟁 상태**라 한다. 읽고 쓰는 사이에 아무도 끼어들 수 없게 만드는 것, 즉 세 명령을 **하나의 단위(원자적)**로 만드는 것이 첫 번째 과제이고, 5절의 `synchronized`와 6절의 `AtomicInteger`가 그 답이다.

### 4.2 가시성: 바꿨는데 안 보인다

```java
static boolean stop = false;

Thread reader = new Thread(() -> {
    while (!stop) { }
    // stop이 true가 되면 끝날 것 같지만
    System.out.println("멈춤");
});
reader.start();
Thread.sleep(200);
stop = true;
// main이 바꿨는데 reader는
// 계속 돌 수 있다
```

이 코드는 끝난다는 보장이 없다. `main`이 `stop`을 `true`로 바꿨는데 `reader`는 계속 `false`를 볼 수 있다. 자바 메모리 모델은 동기화 없이 바꾼 값이 다른 스레드에 언제 보일지 약속하지 않고, 그 덕에 컴파일러와 CPU는 값을 레지스터에 담아 두거나 명령 순서를 바꾸는 최적화를 마음껏 한다. 예를 들어 JIT 컴파일러는 "이 변수는 루프 안에서 바뀌지 않는다"고 판단해 읽기를 루프 밖으로 끌어낼 수 있고, 그러면 `reader`는 처음 읽은 `false`만 영원히 본다. 한 스레드만 있다면 완전히 올바른 최적화다. 컴파일러는 다른 스레드가 이 변수를 바꿀 것이라는 사실을 **알려 주지 않으면 모른다.**

알려 주는 방법이 `volatile`이다. `volatile` 변수에 쓴 값은 그 뒤에 그 변수를 읽는 다른 스레드에게 반드시 보이고, 컴파일러도 그 읽기를 루프 밖으로 치울 수 없다. 같은 코드에 `volatile`만 붙이면 `reader`는 다음에 `stop`을 읽을 때 `true`를 보고 멈춘다. 3.3절의 `running` 플래그가 `volatile`이어야 하는 이유다.

```java
static volatile int count = 0;
// 두 스레드가 10만 번씩 count++
// 여전히 갱신이 사라질 수 있다
```

그러나 `volatile`은 복합 연산의 원자성을 주지 않는다. 읽기 하나, 쓰기 하나는 각각 원자적이고 다른 스레드에 보이지만, 읽고 더하고 쓰는 세 단계 사이에 끼어드는 것은 막지 못한다. `volatile`은 **"한 스레드가 쓰고 여러 스레드가 읽는 플래그"**에 맞고, 여러 스레드가 갱신하는 값에는 맞지 않는다.

### 4.3 순서: 재배치

컴파일러와 CPU는 결과가 같다면 명령 순서를 바꿔 실행한다. 한 스레드 안에서는 결과가 같다는 것이 보장되지만 다른 스레드가 보는 순서는 보장되지 않는다. 객체를 만들고 참조를 공유 변수에 넣는 두 단계가 뒤바뀌면 다른 스레드가 초기화되지 않은 객체를 볼 수 있다. 자바 메모리 모델(JMM)은 이 문제를 **happens-before** 관계로 정리한다. 같은 락에 대해 `synchronized` 블록의 해제는 다음 획득보다 먼저 일어나고, `volatile` 변수의 쓰기는 같은 변수를 그 뒤에 읽는 것보다 먼저 일어나며, `start()`는 그 스레드의 모든 동작보다, 스레드의 모든 동작은 다른 스레드가 그 종료를 확인하는 것(`join()`이 종료를 보고 돌아오는 것)보다 먼저 일어난다. 이 관계로 이어진 두 동작이라면 앞의 결과가 뒤에 보인다고 약속된다. 동기화 없이 넘긴 값이 우연히 보일 수는 있어도, 보인다는 약속은 이 관계가 있을 때만 생긴다. 둘째 원리를 표로 정리하면 이렇다.

| 도구 | 원자성 | 가시성 | 순서 | 왜 |
|:-----|:-------|:-------|:-----|:---|
| `synchronized` | O | O | O | 한 번에 한 스레드만 들어가고, 해제와 다음 획득 사이에 happens-before가 생긴다 |
| `volatile` | 읽기·쓰기 하나씩만 | O | O | 읽고 더하고 쓰는 사이에 끼어드는 것은 못 막는다 |
| `AtomicInteger` 등 | O | O | O | 읽고 바꾸는 연산을 CPU의 원자적 명령으로 한 번에 한다 |

---

## 5. synchronized: 모니터 락

### 5.1 모든 객체가 락을 하나씩 갖는다

```java
class Counter {
    private int count = 0;

    // this의 락
    synchronized void increment() {
        count++;
    }
}

class LockedCounter {
    private int count = 0;
    private final Object lock =
        new Object();

    // 밖에서 못 보는 lock 객체의 락
    void increment() {
        synchronized (lock) {
            count++;
        }
    }
}
```

자바의 모든 객체는 **모니터**라 부르는 락을 하나씩 갖고 있다. `synchronized`는 그 락을 얻어야 블록에 들어가고 나올 때 돌려준다. 락을 쥔 스레드가 있으면 다른 스레드는 `BLOCKED` 상태로 기다린다. 한 순간에 한 스레드만 블록 안에 있으므로 `count++`의 세 단계 사이에 아무도 끼어들지 못하고, 락을 놓을 때 쓴 값은 다음에 락을 얻는 스레드에게 보인다. 원자성, 가시성, 순서를 한 번에 해결하는 이유다.

```text
스레드 A             스레드 B
lock 획득            lock 대기(BLOCKED)
임계 영역 실행
lock 해제 ─────────▶ lock 획득
                     임계 영역 실행
```

`synchronized` 인스턴스 메서드는 `this`의 락을, `static synchronized` 메서드는 그 클래스의 `Class` 객체의 락을 쓴다. 간단하지만 `this`는 밖에서도 보이는 객체라 누군가 `synchronized (counter)`로 같은 락을 잡아 버릴 수 있다. `LockedCounter`처럼 전용 `lock` 객체를 두면 락이 클래스 안에 갇힌다. 어느 쪽이든 원칙은 하나다. **같은 공유 상태는 언제나 같은 락으로 지킨다.** 한 필드를 어떤 메서드는 `this`로, 어떤 메서드는 `lock`으로 지키면 두 메서드가 동시에 들어가 보호가 무너진다. 같은 스레드가 이미 쥔 락을 다시 요구하면 그냥 들어간다(**재진입**). `synchronized` 메서드가 같은 객체의 다른 `synchronized` 메서드를 부를 수 있는 이유다.

락은 병렬성을 줄이는 대가로 정확성을 산다. 그래서 잠그는 구간은 공유 상태를 만지는 최소한으로 줄이고, 파일이나 네트워크 대기나 `Thread.sleep()`을 락 안에서 하지 않는다. 락을 쥔 채 기다리면 그 시간 동안 모두가 기다린다. `StringBuffer`처럼 모든 메서드에 동기화를 붙인 클래스가 한 스레드만 쓸 때도 비용을 치르는 이유가 이것이다. JVM은 경쟁이 없는 락을 꽤 싸게 처리하지만 공짜는 아니다.

### 5.2 wait와 notify: 조건이 될 때까지 기다리기

```java
class SharedBuffer {
    private int data;
    private boolean hasData = false;

    synchronized void produce(int value)
        throws InterruptedException {
        while (hasData) wait();
        // 자리가 날 때까지
        data = value;
        hasData = true;
        // 소비자를 깨운다
        notifyAll();
    }

    synchronized int consume()
        throws InterruptedException {
        while (!hasData) wait();
        // 데이터가 올 때까지
        hasData = false;
        // 생산자를 깨운다
        notifyAll();
        return data;
    }
}
```

락은 "동시에 들어오지 마라"를 해결하지만 "어떤 조건이 될 때까지 기다려라"는 해결하지 못한다. 락을 쥔 채 루프를 돌며 조건을 확인하면 조건을 바꿔 줄 다른 스레드가 락을 못 얻는다. `wait()`는 이 문제를 **락을 놓고 잠드는 것**으로 푼다.

```text
소비자          생산자
synchronized 진입
조건 거짓 → wait()
  대기 집합에 들어가며 락을 놓는다
                synchronized 진입
                데이터 넣고 notifyAll()
                락 해제
락 재획득 → 조건 다시 검사
```

`wait()`와 `notify()`가 `Object`의 메서드인 이유는 **모든 객체가 모니터**이기 때문이다. 어떤 객체든 락이 될 수 있으니 어떤 객체든 대기 집합을 가질 수 있다. 그리고 반드시 그 객체의 `synchronized` 안에서 불러야 하는 이유는 조건 검사와 대기 사이의 틈 때문이다. 락 없이 검사하고 기다릴 수 있다고 해 보자. 소비자가 "데이터가 없네"라고 확인한 뒤 `wait()`에 들어가기 직전에 생산자가 데이터를 넣고 `notify()`를 해 버리면, 소비자는 이미 지나간 신호를 영원히 기다린다. 락 안에서 검사하고, 락을 놓는 것과 잠드는 것을 한 동작으로 처리해야 이 틈이 사라진다. 그래서 자바는 락 없이 부르면 `IllegalMonitorStateException`을 던진다.

조건을 `if`가 아니라 `while`로 검사하는 것도 같은 맥락이다. 깨어났다는 것은 락을 다시 얻었다는 뜻일 뿐 조건이 참이라는 보장이 아니다. 다른 소비자가 먼저 가져갔을 수 있고, `Object.wait()`의 API 문서가 인정하듯 아무 이유 없이 깨어나는 **가짜 깨어남**도 있다. `notify()`는 대기 중인 스레드 중 아무나 하나만 깨운다. 생산자와 소비자가 한 대기 집합에 섞여 있으면 엉뚱한 쪽만 계속 깨어날 수 있고, 그러면 정작 진행해야 할 스레드가 오래 기다리는 **기아**(starvation)가 생기거나 최악에는 모두가 잠든 채 멈춘다. 그래서 대기하는 조건이 둘 이상이면 `notifyAll()`이 안전하다. 엉뚱한 쪽만 깨우는 문제는 피하지만, 깨어난 스레드들이 락을 얻는 순서까지 공정하게 해 주지는 않는다. 그리고 모두를 깨우면 조건이 맞지 않는 스레드까지 일어나 락을 두고 다투다 다시 잠드는 낭비가 생긴다. 조건마다 대기 집합을 따로 두어 이 낭비를 줄인 것이 6절의 `Condition`이다.

### 5.3 교착상태

```text
T1: A 획득 ─▶ B 기다림
T2: B 획득 ─▶ A 기다림
    서로 영원히 기다린다
```

```java
static void pause(long ms) {
    try { Thread.sleep(ms); }
    catch (InterruptedException e) {
        Thread.currentThread()
              .interrupt();
    }
}

Object A = new Object();
Object B = new Object();

Thread t1 = new Thread(() -> {
    synchronized (A) {
        pause(100);
        synchronized (B) { }
    }
});
Thread t2 = new Thread(() -> {
    synchronized (B) {
        pause(100);
        synchronized (A) { }
    }
});
t1.start();
t2.start();
// 둘이 각자 첫 락을 잡고 나면
// 둘 다 영원히 BLOCKED
```

두 스레드가 각자 첫 락을 잡은 뒤 상대가 쥔 락을 기다리면 둘 다 영원히 `BLOCKED`다. `pause(100)`은 그 상황을 만들기 쉽게 할 뿐이고, 스케줄링에 따라 한쪽이 두 락을 다 잡고 끝나 버리면 교착이 생기지 않는다. 재현되지 않는다고 안전한 것이 아니라는 뜻이다. JVM은 교착을 감지할 수는 있어도(`ThreadMXBean`의 `findDeadlockedThreads()`가 두 스레드의 ID를 돌려주고, `jstack`은 "Found one Java-level deadlock"이라고 보고한다) 풀지는 못한다. 어느 쪽 락을 강제로 빼앗아도 3.3절의 `stop()`과 같은 문제가 생기기 때문이다. 그래서 교착은 예방해야 한다. 락을 여러 개 잡을 때는 **모든 스레드가 같은 순서로** 잡는다. 락을 쥔 채 다른 락이 필요한 일을 하지 않도록 중첩을 줄인다. 6절의 `tryLock(timeout)`을 쓴다면, 못 얻었을 때 이미 쥔 락까지 풀고 물러났다가 다시 시도한다.

---

## 6. Lock, Condition, Atomic: 명시적인 도구

`synchronized`는 블록을 벗어나면 자동으로 풀리고 문법이 간단하지만, 락을 얻으려다 포기할 수도 없고 대기 조건을 나눌 수도 없다. Java 5의 `java.util.concurrent.locks`가 그 자리를 채운다.

```java
class LockCounter {
    private int count = 0;
    private final ReentrantLock lock =
        new ReentrantLock();

    void increment() {
        lock.lock();
        try {
            count++;
        } finally {
            lock.unlock();
            // 예외가 나도 반드시 푼다
        }
    }

    boolean tryIncrement()
        throws InterruptedException {
        if (!lock.tryLock(1,
                TimeUnit.SECONDS)) {
            return false;   // 물러난다
        }
        try {
            count++;
            return true;
        } finally {
            lock.unlock();
        }
    }
}
```

`ReentrantLock`은 `synchronized`와 같은 재진입 락인데 할 수 있는 일이 더 많다. 시간을 준 `tryLock()`으로 기다림에 기한을 둘 수 있고, `lockInterruptibly()`나 시간을 준 `tryLock()`으로 기다리면 인터럽트로 빠져나올 수 있다. 생성자에 `true`를 주면 경합할 때 오래 기다린 스레드를 먼저 주는 공정 모드가 되는데, 대신 처리량이 떨어질 수 있다. 락을 얻고 푸는 것이 메서드 호출이라 한 블록에 갇히지 않고, 같은 스레드라면 한 메서드에서 얻어 다른 메서드에서 풀 수도 있다. 그만큼 풀어 주는 것이 프로그래머 책임이라 예외가 나도 풀리도록 `finally`가 필수다. `Condition`은 하나의 락에 여러 대기 집합을 만든다.

```java
class BoundedBuffer<T> {
    private final Deque<T> q =
        new ArrayDeque<>();
    private final int cap;
    private final Lock lock =
        new ReentrantLock();
    private final Condition notFull =
        lock.newCondition();
    private final Condition notEmpty =
        lock.newCondition();

    BoundedBuffer(int cap) {
        // cap은 양수라고 가정한다
        this.cap = cap;
    }

    void put(T item)
        throws InterruptedException {
        lock.lock();
        try {
            while (q.size() == cap) {
                notFull.await();
            }
            q.addLast(item);
            notEmpty.signal();
            // 소비자 하나만 깨운다
        } finally {
            lock.unlock();
        }
    }

    T take()
        throws InterruptedException {
        lock.lock();
        try {
            while (q.isEmpty()) {
                notEmpty.await();
            }
            T item = q.removeFirst();
            notFull.signal();
            // 생산자 하나만 깨운다
            return item;
        } finally {
            lock.unlock();
        }
    }
}
```

5.2절에서 `notifyAll()`로 모두를 깨우던 것을 조건별로 나눠, 생산자는 `notFull`에서, 소비자는 `notEmpty`에서 기다린다. 한 조건에는 한 종류의 스레드만 기다리므로 `signal()`로 하나만 깨워도 엉뚱한 쪽이 깨어날 일이 없다. 그래도 깨어난 스레드가 락을 다시 얻기 전에 다른 스레드가 상태를 바꿀 수 있으므로 조건은 여전히 `while`로 다시 검사한다.

| 도구 | 언제 | 왜 |
|:-----|:-----|:---|
| `synchronized` | 기본. 간단하고 자동으로 풀린다 | 블록을 벗어나면 JVM이 푼다. 잊을 수 없다 |
| `ReentrantLock` | 기한, 인터럽트, 공정성이 필요할 때 | 락 획득이 메서드 호출이라 조건을 붙일 수 있다 |
| `ReentrantReadWriteLock` | 읽기는 여럿이 동시에, 쓰기만 배타로 | 읽기끼리는 서로를 깨뜨리지 않는다 |
| `StampedLock` (Java 8) | 읽기가 압도적으로 많을 때의 낙관적 읽기 | 낙관적 스탬프를 받아 락 없이 읽은 뒤 스탬프를 검증한다. 그 사이 쓰기 락이 잡혔으면 읽기 락을 얻어 다시 읽는다. 재진입이 안 되고 `Lock` 인터페이스도 구현하지 않는다 |
| `AtomicInteger`, `AtomicLong`, `AtomicReference` | 값 하나를 락 없이 원자적으로 | 경합이 적으면 CPU의 원자적 명령 하나로 끝나 락보다 싸다 |

```java
AtomicInteger n = new AtomicInteger();
n.incrementAndGet();
// 두 스레드 10만 번씩 → 정확히 200000
```

`AtomicInteger`는 CPU가 제공하는 원자적 명령으로 락 없이 원자성을 얻는다. 대표가 **CAS**(compare-and-swap)다. "지금 값이 내가 읽은 값과 같으면 새 값으로 바꿔라"를 하드웨어가 한 번에 처리하고, 그 사이 누가 바꿨으면 실패하므로 다시 읽어 시도한다. `compareAndSet()`이 이 명령을 그대로 드러낸 메서드이고, `incrementAndGet()`처럼 더하기만 하는 연산은 CPU가 지원하면 원자적 더하기 명령 하나로 처리되기도 한다. 경합이 적을 때는 락보다 싸지만, CAS로 갱신하는 값에 경합이 심하면 실패와 재시도가 늘어난다. `ConcurrentHashMap`도 빈 칸에 넣을 때는 CAS를 쓰고, 이미 노드가 있는 칸을 고칠 때는 그 칸만 잠가서 맵 전체를 잠그지 않는다.

---

## 7. 스레드 대신 작업을 넘겨라: Executor

### 7.1 왜 풀인가

요청마다 `new Thread()`를 만들면 세 가지가 문제다. 스레드 생성은 운영체제 호출이라 비싸고, 요청이 몰리면 스레드 수가 무한히 늘어 메모리가 바닥나며, 예외 처리와 종료를 매번 손으로 해야 한다. 스레드 풀은 정해진 수까지 스레드를 만들어 두고 재사용한다. 작업을 큐에 넣으면 놀고 있는 스레드가 꺼내 실행한다. `ExecutorService`는 이렇게 작업을 받아 실행하는 쪽의 인터페이스이고, 셋째 원리의 표준 도구다.

```text
submit() ─▶ [t5][t4][t3] ─▶ T1: t1 실행
   제출        작업 큐       T2: t2 실행
                             워커 스레드
```

```java
ExecutorService pool =
    Executors.newFixedThreadPool(4);
for (int i = 0; i < 10; i++) {
    final int id = i;
    pool.submit(() -> {
        System.out.println("Task" + id);
    });
}
pool.shutdown();
// 새 작업은 거부, 남은 것은 실행
pool.awaitTermination(
    60, TimeUnit.SECONDS);
// 끝나기를 최대 60초 기다린다
```

```java
// Java 19부터 try-with-resources로
try (ExecutorService ex =
    Executors.newFixedThreadPool(4)) {
    ex.submit(() ->
        System.out.println("Task"));
}
// close()가 shutdown()을 부르고
// 끝날 때까지 기다린다
```

`newFixedThreadPool(4)`의 정체는 스레드를 4개까지 두고, 크기 제한이 사실상 없는(`Integer.MAX_VALUE`) `LinkedBlockingQueue`를 가진 `ThreadPoolExecutor`다. 워커는 작업이 들어올 때 4개까지 만들어지고 그 뒤로는 늘지 않지만, 큐는 계속 자라므로 작업이 처리 속도보다 빨리 들어오면 메모리가 큐에서 바닥난다. 실무에서는 큐 크기와 거부 정책을 직접 정한 `ThreadPoolExecutor`를 쓰는 이유다. 종료도 명시적이다. `shutdown()`을 부르지 않으면 워커 스레드가 사용자 스레드로 남아 2.2절의 규칙에 따라 프로그램이 끝나지 않고, 반대로 종료 절차 없이 프로세스가 죽으면 진행 중이던 작업이 사라진다. `awaitTermination()`은 정한 시간까지만 기다리므로, 돌아온 뒤에는 결과(`true`면 모두 끝남)를 확인한다.

### 7.2 Callable과 Future: 결과와 예외를 받는 법

```java
ExecutorService pool =
    Executors.newFixedThreadPool(2);
try (pool) {
    Callable<Integer> task = () -> {
        // 값도 돌려주고 예외도 던진다
        Thread.sleep(100);
        return 42;
    };
    Future<Integer> f =
        pool.submit(task);
    Integer result = f.get();
    // 끝날 때까지 기다렸다가 42

    Future<?> bad = pool.submit(() -> {
        throw new RuntimeException();
    });
    // 아무것도 출력되지 않는다
    bad.get();
    // ExecutionException:
    //   java.lang.RuntimeException
}   // 예외가 나도 close()가 풀을 닫는다
```

`Runnable`은 돌려줄 값이 없고 검사 예외를 던질 수 없다. `Callable<V>`는 둘 다 된다. `submit()`이 돌려주는 `Future`는 "나중에 나올 결과"의 손잡이이고, `get()`은 결과가 나올 때까지 현재 스레드를 세운다. 알아 둬야 할 것은 작업에서 난 **예외가 `Future` 안에 보관된다**는 점이다. `get()`을 부르지 않으면 예외는 어디에도 찍히지 않고 묻힌다. `get()`이 던지는 `ExecutionException`의 `getCause()`가 작업에서 난 원래 예외다. 결과가 필요 없어 `get()`을 안 부르는 작업이라면 작업 안에서 예외를 잡아 기록하거나 `execute()`로 넘긴다. `ThreadPoolExecutor`에 `execute()`로 넘긴 평범한 `Runnable`의 예외는 워커 스레드 밖으로 빠져나가 2.2절의 미처리 예외 처리기에 전달되고, 기본 처리기가 이를 출력한다.

### 7.3 CompletableFuture: 기다리지 않고 잇기

```java
CompletableFuture
    .supplyAsync(() -> "Hello")
    // 다른 스레드에서
    .thenApply(s -> s + " World")
    // 결과가 나오면 이어서
    .thenApply(String::toUpperCase)
    .thenAccept(System.out::println)
    // HELLO WORLD
    .join();
```

`Future.get()`은 결과가 나올 때까지 스레드를 세운다. `CompletableFuture`는 "결과가 나오면 이것을 해라"를 미리 이어 두어 단계마다 결과를 기다릴 필요가 없게 한다. 마지막의 `join()`은 출력 단계까지 끝나기를 기다리는, 예제를 위한 것이다. `supplyAsync()`는 보통 공용 풀(`ForkJoinPool.commonPool()`)에서 실행되는데, 그 스레드는 **데몬**이라 다른 사용자 스레드 없이 `main`이 먼저 끝나면 결과가 찍히기 전에 프로그램이 끝날 수 있다.

### 7.4 Fork/Join: 나눠서 풀고 합친다

```java
class SumTask
        extends RecursiveTask<Long> {
    static final int THRESHOLD = 10_000;
    final long[] arr;
    final int lo, hi;

    SumTask(long[] a, int lo, int hi) {
        this.arr = a;
        this.lo = lo;
        this.hi = hi;
    }

    long sumDirect() {
        long sum = 0;
        for (int i = lo; i < hi; i++) {
            sum += arr[i];
        }
        return sum;
    }

    @Override
    protected Long compute() {
        if (hi - lo <= THRESHOLD) {
            // 충분히 작으면 직접
            return sumDirect();
        }
        int mid = lo + (hi - lo) / 2;
        SumTask left =
            new SumTask(arr, lo, mid);
        SumTask right =
            new SumTask(arr, mid, hi);
        left.fork();
        // 작업 큐에 넣는다. 다른 워커가
        // 훔쳐 가서 실행할 수 있다
        long r = right.compute();
        // 오른쪽은 직접 풀고
        return r + left.join();
        // 왼쪽 결과와 합친다
    }
}

long[] arr = new long[1_000_000];
Arrays.fill(arr, 1);
SumTask all =
    new SumTask(arr, 0, arr.length);
long sum = ForkJoinPool.commonPool()
    .invoke(all);   // 1000000
```

Java 7의 `ForkJoinPool`은 큰 작업을 재귀적으로 쪼개 여러 워커에 나눠 준다. 반환값이 있는 작업은 `RecursiveTask<V>`를 상속해 `V compute()`를, 반환값이 없는 작업은 `RecursiveAction`을 상속해 `void compute()`를 구현한다. 워커마다 자기 작업 큐가 있고 자기 것이 떨어지면 남의 큐에서 **훔쳐 오므로**(work stealing) 할 일이 남아 있는 한 노는 워커가 줄어든다. `invoke()`는 작업을 풀에 맡기고 결과가 나올 때까지 기다린다. 공용 풀의 기본 병렬성은 JVM이 쓸 수 있는 프로세서 수보다 하나 적다(최소 1). 작업을 맡기고 기다리는 스레드도 그동안 작업을 거들 수 있다는 설계 때문이라고 OpenJDK 소스 주석이 밝힌다. 병렬 스트림도 기본으로 이 공용 풀에서 돈다.

### 7.5 조정 도구와 병렬 컬렉션

| 도구 | 하는 일 | 왜 |
|:-----|:--------|:---|
| `CountDownLatch` | N개의 신호가 올 때까지 대기. 한 번만 쓴다 | "준비가 다 됐을 때 시작"이 자주 필요하다 |
| `CyclicBarrier` | N개의 스레드가 모두 도착할 때까지 서로 대기. 재사용 | 단계별 계산은 모두가 한 단계를 끝내야 다음으로 간다 |
| `Semaphore` | 동시에 들어갈 수 있는 수를 제한 | 연결 풀처럼 자원이 N개뿐인 곳이 있다 |
| `BlockingQueue` | 비면 꺼내는 쪽이, 차면 넣는 쪽이 기다리는 큐. 생산자-소비자의 표준 | 5.2절을 손으로 짤 필요가 없다 |
| `ConcurrentHashMap` | 칸 단위 락과 CAS로 동시 갱신을 견디는 맵 | 맵 전체를 잠그면 모두가 줄을 선다 |
| `CopyOnWriteArrayList` | 쓸 때 복사. 읽기가 압도적일 때 | 읽는 쪽은 락 없이 옛 배열을 본다 |

`HashMap`을 여러 스레드가 동기화 없이 갱신하면 결과가 보장되지 않는다. 두 스레드가 같은 `HashMap`에 `merge()`로 개수를 세면 `ConcurrentModificationException`이 날 수도 있고, 예외 없이 합계가 틀릴 수도 있다. `ConcurrentHashMap`은 `merge()` 호출 하나를 원자적으로 처리하므로 같은 코드로 정확히 센다.

---

## 8. 가상 스레드: 스레드가 싸지면 설계가 바뀐다

```java
// Java 21
Thread vt = Thread.ofVirtual()
    .start(() -> { /* 작업 */ });

ExecutorService ex = Executors
    .newVirtualThreadPerTaskExecutor();
try (ex) {
    for (int i = 0; i < 10_000; i++) {
        ex.submit(() -> {
            Thread.sleep(100);
            return null;
        });
    }
}   // 작업마다 가상 스레드 하나
```

지금까지의 스레드(플랫폼 스레드)는 운영체제 스레드와 1:1이다. 1.1절에서 본 대로 스레드마다 운영체제 스레드와 스택 공간이 들고, 만드는 데 운영체제 호출이 든다. 그래서 서버는 스레드 풀로 수를 제한했고, 스레드 하나가 DB 응답을 기다리는 동안 그 비싼 스레드는 아무것도 못 했다. Java 21의 **가상 스레드**(JEP 444)는 이 전제를 바꾼다. 스택을 힙에 작은 조각으로 두어 필요한 만큼만 쓰고, JVM이 직접 스케줄링하며, 캐리어라 부르는 플랫폼 스레드 위에 올렸다 내렸다 한다.

```text
가상 스레드   V1  V2  V3 ... V10000
              │   │
       마운트 ▼   ▼
캐리어 스레드 C1  C2  ... Cn
              │   │
OS 스레드     OS1 OS2 ... OSn

캐리어 수는 기본으로 프로세서 수
대부분의 블로킹에서 캐리어를
내놓고 다른 가상 스레드가 올라간다
```

가상 스레드가 `sleep()`이나 대부분의 블로킹 I/O로 막히면 캐리어에서 내려오고 다른 가상 스레드가 올라간다. 캐리어는 기본으로 JVM이 쓸 수 있는 프로세서 수를 기준으로 두므로 가상 스레드는 수십만 개를 만들어도 된다. 위 코드처럼 잠깐씩 자는 작업 만 개를 던지면, 플랫폼 스레드로는 운영체제 스레드 만 개부터 필요하지만 가상 스레드는 캐리어 몇 개 위에서 그 많은 대기를 겹쳐 처리할 수 있다.

성질도 다르다. 가상 스레드는 항상 데몬이라 `setDaemon(false)`는 `IllegalArgumentException`을 던지고, 우선순위는 5로 고정되어 `setPriority()`가 무시되며, 기본 이름은 빈 문자열이다. 그리고 **풀에 넣지 않는다.** 싸게 만들고 버리는 것이 목적이라 작업마다 하나씩 만드는 것이 맞고, `newVirtualThreadPerTaskExecutor()`가 그 방식이다. DB 연결처럼 수가 정해진 자원은 스레드 수로 제한하지 말고 7.5절의 `Semaphore`로 동시 사용 수를 제한한다. 이득은 대기가 많은 작업에서만 난다. CPU 계산은 어차피 코어 수만큼만 병렬이라 가상 스레드로 빨라지지 않는다.

주의할 점이 하나 있다. Java 21에서는 `synchronized` 블록 안에서 블로킹하면 가상 스레드가 캐리어에 **고정**(pinning)되어 내려오지 못하고, 그동안 캐리어 하나가 묶인다. Java 24(JEP 491)에서 이 제약이 풀려 `synchronized` 코드를 고치지 않고도 쓸 수 있게 되었지만, 네이티브 메서드 안에서 막히는 경우처럼 여전히 고정되는 경우는 남아 있다.

이 장의 셋째 원리가 여기서 완성된다. 할 일을 `Runnable`로 만들어 두었다면 그것을 `Thread`에 넘기든, 풀에 넘기든, 가상 스레드에 넘기든 코드는 같다. 스레드를 어떻게 만들지는 실행 환경의 결정이지 작업의 결정이 아니다.

---

## 핵심 정리

| 항목 | 핵심 | 왜 |
|:-----|:-----|:---|
| 스레드 | 스택은 따로, 힙은 함께 | 문제도 해법도 여러 스레드가 함께 보는 객체에 있다 |
| 이득 | 대기가 많을 때, 코어가 여럿일 때 | 계산만 있으면 코어 수 이상 빨라지지 않는다 |
| `Runnable` | 할 일과 실행자의 분리 | 같은 작업을 스레드, 풀, 가상 스레드에 넘긴다 |
| `start()` | 새 스택을 만들고 `run()`을 부른다. 한 번만 | `run()` 직접 호출은 그냥 메서드다 |
| 예외 | 스레드 경계를 넘지 않는다 | 전파는 자기 스택을 거슬러 오를 뿐이다 |
| 종료 조건 | 사용자 스레드가 없을 때 | 데몬은 배경 작업이라 기다리지 않는다. `finally`도 보장되지 않는다 |
| `interrupt()` | 멈추라는 부탁 | `stop()`은 객체를 깨뜨리고 `suspend()`는 교착을 불렀다 |
| 스레드 상태 | `BLOCKED`는 `synchronized` 락 대기만 | `ReentrantLock` 대기는 `WAITING`, 운영체제 I/O 대기는 `RUNNABLE` |
| 원자성 | `count++`는 읽기, 더하기, 쓰기 | 사이에 끼어들면 갱신이 사라진다 |
| 가시성 | 바꿔도 안 보일 수 있다 | 컴파일러와 CPU의 최적화. `volatile`이 알려 준다 |
| `volatile` | 가시성과 순서 | 읽고 더하고 쓰는 사이는 못 막는다 |
| `synchronized` | 모니터 락. 셋 다 해결 | 같은 상태는 같은 락으로. 해제 후 획득에 가시성 |
| `wait()`가 `Object`에 | 모든 객체가 모니터 | 어떤 객체든 대기 집합을 가질 수 있다 |
| `wait()`는 락 안에서 | 검사와 대기 사이의 틈 | 틈에 온 `notify()`는 사라진다 |
| `while`로 검사 | 깨어남은 조건 보장이 아니다 | 다른 스레드가 먼저 가져가거나 가짜 깨어남 |
| 교착 | 감지는 되지만 못 푼다 | 락을 빼앗으면 객체가 깨진다. 순서 통일로 예방 |
| `ReentrantLock` | 기한, 인터럽트, 조건 분리 | `finally`로 직접 풀어야 한다 |
| `AtomicInteger` | 락 없는 원자성 | CAS 같은 CPU의 원자적 명령. 경합이 적을 때 싸다 |
| `ExecutorService` | 스레드 풀과 작업 큐 | 생성 비용, 개수 제한, 종료 절차 |
| `submit()`의 예외 | `Future` 안에 보관 | `get()`을 안 부르면 묻힌다 |
| `CompletableFuture` | 결과에 다음 일을 잇는다 | 단계마다 기다릴 필요가 없다. 공용 풀은 데몬 |
| 가상 스레드 | 싸서 작업마다 하나 | 스택을 힙에, 스케줄링을 JVM이. 대기 작업용. Java 21은 `synchronized` 안 블로킹에 고정 |

상황별로 고르면 이렇다.

| 필요한 것 | 도구 | 왜 |
|:----------|:-----|:---|
| 스레드 여럿이 읽고 쓰는 값 하나 | `AtomicInteger`, `AtomicReference` | 값 하나라면 CAS로 충분하다 |
| 여러 필드를 함께 바꾸는 임계 영역 | `synchronized`, 필요하면 `ReentrantLock` | 여러 값을 바꾸는 사이에 끼어들면 안 된다 |
| 한 스레드가 쓰고 여럿이 읽는 플래그 | `volatile` | 쓰는 쪽이 하나면 원자성이 필요 없다 |
| 조건이 될 때까지 대기 | `wait`/`notifyAll`, `Condition`, `BlockingQueue` | 락을 놓고 자야 조건을 바꿀 스레드가 들어온다 |
| 작업 실행 | `ExecutorService`. 대기가 많으면 가상 스레드 | 스레드는 만들지 말고 작업을 넘긴다 |
| 여러 스레드가 쓰는 컬렉션 | `ConcurrentHashMap`, `CopyOnWriteArrayList` | 동기화 래퍼는 메서드 사이의 틈을 못 막는다 |

{{< callout type="info" >}}
**용어 정리**
- **프로세스 / 스레드**: 운영체제가 메모리를 떼어 준 실행 단위 / 그 안에서 명령을 실행하는 흐름. 스택은 따로, 힙은 함께
- **병행 / 병렬**: 실행 시간이 겹치는 여러 흐름을 함께 다루는 것 / 여러 코어에서 같은 순간에 정말 동시에 실행되는 것
- **사용자 스레드 / 데몬 스레드**: JVM이 종료를 기다리는 스레드 / 배경 작업이라 기다리지 않는 스레드
- **인터럽트**: 스레드에 멈추라고 부탁하는 플래그. 멈출지는 그 스레드가 정한다
- **경쟁 상태**: 결과가 스레드의 실행 순서에 따라 달라지는 상태
- **원자성 / 가시성 / 순서**: 중간에 끼어들 수 없는가 / 바꾼 값이 다른 스레드에 보이는가 / 명령 순서가 보이는 대로인가
- **happens-before**: 자바 메모리 모델이 "앞의 결과가 뒤에 보인다"고 약속하는 두 동작의 관계
- **모니터**: 모든 자바 객체가 하나씩 가진 락과 대기 집합. `synchronized`와 `wait()`의 바탕
- **재진입**: 같은 스레드가 이미 쥔 락을 다시 요구하면 그냥 들어가는 것
- **임계 영역**: 한 번에 한 스레드만 들어가야 하는 코드 구간
- **대기 집합**: `wait()`로 잠든 스레드들이 모이는 곳. `notify()`가 여기서 깨운다
- **가짜 깨어남**: `notify()` 없이 깨어나는 것. 조건을 `while`로 다시 검사하는 이유
- **바쁜 대기**: 조건이 될 때까지 빈 루프를 돌며 확인하는 것. CPU를 태운다
- **기아**: 깨어나거나 락을 얻을 차례가 계속 밀려 오래 진행하지 못하는 상태
- **교착상태**: 둘 이상의 스레드가 서로가 쥔 락을 기다려 영원히 멈춘 상태
- **CAS**: compare-and-swap. 비교와 교체를 하드웨어가 한 번에 하는 명령. `Atomic*`의 대표적인 바탕
- **스레드 풀 / 작업 큐**: 만들어 두고 재사용하는 워커 스레드들 / 그들이 꺼내 가는 작업의 줄
- **`Future`**: 나중에 나올 결과의 손잡이. 작업의 예외도 여기에 보관된다
- **work stealing**: 자기 큐가 비면 다른 워커의 큐에서 작업을 가져가는 것. `ForkJoinPool`
- **플랫폼 스레드 / 가상 스레드**: 운영체제 스레드와 1:1인 스레드 / JVM이 스케줄링하는 싼 스레드 (Java 21)
- **캐리어 스레드**: 가상 스레드를 올려 실제로 실행하는 플랫폼 스레드. 기본으로 프로세서 수를 기준으로 둔다
- **고정(pinning)**: 가상 스레드가 블로킹 중에도 캐리어에서 내려오지 못하는 것
{{< /callout >}}
