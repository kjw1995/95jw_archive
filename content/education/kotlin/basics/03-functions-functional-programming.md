---
title: "Chapter 03. 함수와 함수형 프로그래밍"
date: 2026-12-17
weight: 3
---

# 함수와 함수형 프로그래밍

코틀린의 함수 선언과 호출, 함수형 프로그래밍의 개념, 고차 함수와 람다식, 여러 형태의 함수와 범위를 다룬다.

---

## 1. 함수 선언과 호출

### 1.1 함수란

함수는 값(**인자**)을 입력받아 기능을 수행하고 결괏값을 반환하는 코드의 묶음이다. 한 번 정의한 함수는 여러 곳에서 다시 호출할 수 있으므로 같은 코드를 반복해서 쓰지 않아도 된다.

```text
 인자          함수        결괏값
 3, 2  ▶  ┌───────────┐  ▶   5
          │ sum(a, b) │
          └───────────┘
```

### 1.2 함수의 구조

```kotlin
fun sum(a: Int, b: Int): Int {
    val result = a + b
    return result
}
```

```kotlin
fun sum(a: Int, b: Int): Int { ... }
//  ^^^ ^^^^^^^^^^^^^^   ^^^
//  이름   매개변수      반환 자료형
```

| 구성 요소 | 설명 |
|:---------|:-----|
| `fun` | 함수 선언을 시작하는 키워드 (function의 줄임말) |
| 함수 이름 | 역할에 맞게 짓는다. 키워드는 피하고, 길어지면 카멜 표기법(`getUserName`)을 쓴다 |
| 매개변수 | `이름: 자료형` 형태로 쓰고, 여러 개면 쉼표(`,`)로 구분한다. 자료형은 생략할 수 없다 |
| 반환 자료형 | 반환값이 있으면 `)` 뒤에 `: 자료형`으로 명시한다 |
| 본문 | 중괄호 `{ }` 안에 기능을 작성한다 |
| `return` | 결괏값을 돌려주고 함수를 끝낸다. 반환값이 없으면 생략할 수 있다 |

일반적인 형태는 다음과 같다. 대괄호는 생략할 수 있는 부분이다.

```kotlin
fun 함수이름([매개변수이름: 자료형, ...]): [반환 자료형] {
    표현식...
    [return 반환값]
}
```

### 1.3 단일 표현식 함수

본문이 표현식 하나뿐이면 중괄호와 `return`을 생략하고 `=`로 바로 연결할 수 있다.

```kotlin
// 블록 본문
fun sum1(a: Int, b: Int): Int {
    return a + b
}

// 단일 표현식 — 반환 자료형 명시
fun sum2(a: Int, b: Int): Int = a + b

// 단일 표현식 — 반환 자료형 Int를 추론
fun sum3(a: Int, b: Int) = a + b

// if도 표현식이므로 그대로 쓸 수 있다
fun max(a: Int, b: Int) = if (a > b) a else b
```

{{< callout type="warning" >}}
**반환 자료형 추론은 `=` 형태에서만 동작한다.** 블록 본문에서 반환 자료형을 생략하면 `Unit`으로 간주되므로 값을 반환할 수 없다.
```kotlin
fun sum4(a: Int, b: Int) {
    return a + b  // 에러! return type mismatch: expected 'Unit', actual 'Int'
}
```
{{< /callout >}}

### 1.4 함수 호출과 실행 순서

```kotlin
fun sum(a: Int, b: Int): Int {
    val result = a + b
    return result
}

fun main() {
    val result1 = sum(3, 2)
    val result2 = sum(6, 7)

    println(result1)  // 5
    println(result2)  // 13
}
```

1. 프로그램을 실행하면 **진입점**인 `main()`이 가장 먼저 실행된다. `main()`은 매개변수 `args: Array<String>` 없이 선언할 수도 있다.
2. `sum(3, 2)`를 만나면 실행 흐름이 `main()`에서 `sum()`으로 이동한다. 인자 3, 2가 매개변수 `a`, `b`에 전달된다.
3. `sum()`이 `3 + 2`를 계산하고 `return`으로 5를 돌려주면서 종료된다.
4. 흐름이 `main()`의 호출 지점으로 돌아오고, 반환값 5가 `result1`에 저장된다.

```text
   main()               sum()
     │                    │
     │  sum(3, 2)         │
     ├───────────────────▶│
     │                    │ a = 3
     │                    │ b = 2
     │                    │ 3 + 2
     │          return 5  │
     │◀───────────────────┤
     │ result1 = 5        │
     ▼                    ▼
```

### 1.5 매개변수와 인자

둘은 같은 값을 가리키는 것처럼 보이지만 쓰이는 위치가 다르다.

| 구분 | 위치 | 예 |
|:-----|:-----|:---|
| 매개변수 (Parameter) | 함수를 **선언**할 때 값을 받는 변수 | `fun sum(a: Int, b: Int)`의 `a`, `b` |
| 인자 (Argument) | 함수를 **호출**할 때 넘기는 실제 값 | `sum(3, 2)`의 `3`, `2` |

---

## 2. 함수 호출과 스택 프레임

### 2.1 스택 프레임

프로그램이 실행되면 메모리에 프로그램을 위한 공간이 만들어진다. 함수가 호출될 때마다 그 함수의 정보(매개변수, 지역 변수, 돌아갈 위치)가 **스택(Stack)** 영역에 하나의 묶음으로 쌓이는데, 이를 **스택 프레임(Stack Frame)** 이라고 한다.

```text
  sum() 실행 중        sum() 반환 후
┌────────────────┐
│ sum() 프레임   │
│ a, b, result   │
├────────────────┤   ┌────────────────┐
│ main() 프레임  │   │ main() 프레임  │
│ result1        │   │ result1 = 5    │
└────────────────┘   └────────────────┘
```

프레임은 함수마다 분리되어 있으므로 각 함수에 선언된 변수도 서로 독립적이다. 이렇게 프레임 안에만 존재하는 변수를 **지역 변수(Local Variable)** 라고 한다. 지역 변수는 함수가 끝나면 프레임과 함께 사라진다.

### 2.2 프레임의 생성과 소멸 순서

스택 프레임은 호출 순서대로 쌓이고, **생성의 역순으로 소멸**한다(LIFO).

```kotlin
fun a() {
    println("a 시작")
    b()
    println("a 끝")
}

fun b() {
    println("b 시작")
    c()
    println("b 끝")
}

fun c() {
    println("c 실행")
}

fun main() {
    a()
}
// a 시작
// b 시작
// c 실행
// b 끝
// a 끝
```

```text
 호출: a() ▶ b() ▶ c()

  ┌───────┐
  │  c()  │ ◀ 마지막에 생성
  ├───────┤   가장 먼저 소멸
  │  b()  │
  ├───────┤
  │  a()  │ ◀ 처음에 생성
  ├───────┤   가장 나중에 소멸
  │ main()│
  └───────┘

 소멸: c() ▶ b() ▶ a()
```

### 2.3 스택 오버플로

스택 영역의 크기는 정해져 있다. 함수가 끝나지 않은 채 호출이 계속 이어져 프레임이 한도를 넘으면 **스택 오버플로(Stack Overflow)** 가 발생한다.

전통적인 메모리 모델에서는 스택이 높은 주소에서 낮은 주소로, 동적으로 생성한 객체가 담기는 **힙(Heap)** 이 낮은 주소에서 높은 주소로 자란다. 두 영역이 만나지 않도록 관리하는 것이 중요하다.

```text
 높은 주소
┌──────────────────┐
│ 스택             │
│  프레임이 쌓이며 │
│  아래로 자람 ▼   │
├──────────────────┤
│    (빈 공간)     │
├──────────────────┤
│  위로 자람 ▲     │
│  객체가 늘면서   │
│ 힙               │
└──────────────────┘
 낮은 주소
```

```kotlin
fun countDown(n: Int) {
    countDown(n - 1)  // 탈출 조건이 없어 끝없이 호출된다
}
// countDown(10) ▶ StackOverflowError
```

{{< callout type="info" >}}
**JVM의 스택:** JVM에서는 스레드마다 크기가 정해진 스택이 따로 있다. 프레임이 이 한도를 넘으면 `StackOverflowError`가 던져진다.
{{< /callout >}}

---

## 3. 반환값이 없는 함수 — Unit

반환값이 없는 함수는 반환 자료형을 `Unit`으로 지정하거나 생략한다. 반환 자료형을 생략한 블록 본문 함수는 `Unit`으로 추론된다.

```kotlin
fun printSum(a: Int, b: Int): Unit {
    println("sum of $a and $b is ${a + b}")
}

fun printSum2(a: Int, b: Int) {  // Unit 생략
    println("sum of $a and $b is ${a + b}")
}
```

`Unit`은 값이 단 하나뿐인 특수한 자료형이다. 반환값이 없는 함수도 실제로는 `Unit` 객체를 돌려준다.

```kotlin
val r = printSum(3, 4)  // sum of 3 and 4 is 7
println(r)              // kotlin.Unit
println(r == Unit)      // true
```

| 구분 | Java `void` | Kotlin `Unit` |
|:-----|:-----------|:-------------|
| 의미 | 반환값이 없음 | 의미 없는 값 하나를 반환 |
| 자료형 여부 | 자료형이 아님 | 실제 자료형(싱글턴 객체) |
| 제네릭 인자 | 쓸 수 없음 | 쓸 수 있음 (`() -> Unit`) |
| 변수에 담기 | 불가 | 가능 (`val r = printSum(3, 4)`) |

{{< callout type="info" >}}
**JVM 바이트코드에서는 `void`:** `Unit`을 반환하는 일반 함수는 컴파일되면 `void` 메서드가 된다. `Unit`이 자료형이라는 점은 함수 자료형 `() -> Unit`처럼 자료형 자리가 필요한 곳에서 의미가 있다.
{{< /callout >}}

---

## 4. 매개변수 활용

### 4.1 매개변수 기본값

함수를 선언할 때 매개변수에 **기본값(Default Argument)** 을 지정할 수 있다. 인자를 생략하면 기본값이 쓰인다.

```kotlin
fun add(name: String, email: String = "default") {
    println("name: $name, email: $email")
}

fun main() {
    add("Kildong")
    // name: Kildong, email: default
    add("Kildong", "kildong@example.com")
    // name: Kildong, email: kildong@example.com
}
```

모든 매개변수에 기본값이 있으면 인자 없이 `add()`처럼 호출할 수도 있다.

### 4.2 이름 있는 인자

인자를 넘길 때 **매개변수 이름을 함께 쓰면(Named Argument)** 순서와 상관없이 원하는 매개변수에 값을 전달할 수 있다. 기본값이 있는 매개변수를 건너뛸 때 특히 유용하다.

```kotlin
fun namedParam(x: Int = 100, y: Int = 200, z: Int) {
    println(x + y + z)
}

fun main() {
    namedParam(x = 200, z = 100)     // 500 (y는 기본값 200)
    namedParam(z = 150)              // 450 (x, y는 기본값)
    namedParam(1, 2, 3)              // 6   (위치로 전달)
    namedParam(z = 1, x = 2, y = 3)  // 6   (순서 무관)
}
```

{{< callout type="warning" >}}
**기본값이 없는 매개변수는 반드시 값을 받아야 한다.** `namedParam(300)`은 300이 첫 번째 매개변수 `x`로 들어가고 `z`가 비게 되어 `no value passed for parameter 'z'` 에러가 난다.
{{< /callout >}}

{{< callout type="info" >}}
**Java와의 차이:** Java에는 매개변수 기본값이 없어서 같은 이름의 메서드를 매개변수 개수별로 여러 개 만드는 **오버로딩**으로 흉내 낸다. Kotlin은 함수 하나에 기본값을 지정하면 된다. Java 코드에서 이 함수를 부를 때 오버로딩된 형태가 필요하면 `@JvmOverloads`를 붙인다.
{{< /callout >}}

### 4.3 가변 인자 (vararg)

인자의 개수가 정해지지 않은 함수는 매개변수 앞에 `vararg` 키워드를 붙여 **가변 인자(Variable Argument)** 로 만든다. 함수 하나로 인자를 몇 개든 받을 수 있다.

```kotlin
fun normalVarargs(vararg nums: Int) {
    println(nums.joinToString(" "))
}

fun sumAll(vararg nums: Int): Int = nums.sum()

fun main() {
    normalVarargs(1, 2, 3, 4)  // 1 2 3 4
    normalVarargs(4, 5, 6)     // 4 5 6

    val arr = intArrayOf(10, 20, 30)
    println(sumAll(*arr))        // 60 — 배열을 펼쳐서 전달
    println(sumAll(1, *arr, 2))  // 63
}
```

- 함수 안에서 `vararg nums: Int`는 `IntArray`로, `vararg words: String`은 `Array<out String>`으로 다뤄진다
- 이미 있는 배열을 넘길 때는 **스프레드 연산자 `*`** 로 펼친다
- `vararg`는 함수에 하나만 둘 수 있다
- `vararg` 뒤에 다른 매개변수가 있으면 그 매개변수는 이름을 붙여 전달한다

```kotlin
fun join(vararg words: String, sep: String) =
    words.joinToString(sep)

println(join("a", "b", "c", sep = "-"))  // a-b-c
```

---

## 5. 함수형 프로그래밍

### 5.1 다중 패러다임 언어

코틀린은 **함수형 프로그래밍(FP: Functional Programming)** 과 **객체 지향 프로그래밍(OOP: Object-Oriented Programming)** 을 모두 지원하는 다중 패러다임 언어이다.

함수형 프로그래밍은 **순수 함수**를 작성해 프로그램의 부작용을 줄이는 프로그래밍 기법이다. 이를 위해 **람다식**과 **고차 함수**를 사용한다.

### 5.2 순수 함수

다음 두 조건을 만족하는 함수를 **순수 함수(Pure Function)** 라고 한다.

1. 같은 인자에 대하여 항상 같은 결과를 반환한다
2. 함수 외부의 어떤 상태도 바꾸지 않는다 (부작용이 없다)

```kotlin
// 순수 함수: 인자만으로 결과가 정해지고 외부를 건드리지 않는다
fun sum(a: Int, b: Int) = a + b

// 순수하지 않은 함수: 외부 변수 total을 바꾼다
var total = 0

fun addToTotal(a: Int): Int {
    total += a
    return total
}

fun main() {
    println(sum(2, 3))      // 5
    println(sum(2, 3))      // 5 — 항상 같다
    println(addToTotal(2))  // 2
    println(addToTotal(2))  // 4 — 같은 인자인데 결과가 다르다
}
```

| 판단 기준 | 순수 함수 | 순수하지 않은 함수 |
|:---------|:---------|:-----------------|
| 결과를 정하는 것 | 인자뿐 | 인자 + 외부 상태 |
| 외부 상태 변경 | 없음 | 있음 (전역 변수, 파일, 화면 출력 등) |
| 여러 스레드에서 호출 | 안전 | 경쟁 조건 가능 |
| 테스트 | 입력과 출력만 확인 | 외부 상태 준비·확인이 필요 |

### 5.3 람다식

**람다식(Lambda Expression)** 은 람다 대수(Lambda Calculus)에서 유래한 표현으로, 이름이 없는 함수 형태이다.

```kotlin
{ x, y -> x + y }  // x와 y를 받아 x + y를 돌려주는 이름 없는 함수
```

함수형 프로그래밍에서 람다식은 다른 함수의 인자로 넘기는 함수, 함수의 결괏값으로 반환하는 함수, 변수에 저장하는 함수로 쓰인다.

### 5.4 일급 객체

함수형 프로그래밍에서는 함수를 **일급 객체(First-class Citizen)** 로 다룬다. 일급 객체는 다음 세 가지 특징을 가진다.

| 특징 | 예 |
|:-----|:---|
| 함수의 인자로 전달할 수 있다 | `applyTwice(square, 3)` |
| 함수의 반환값으로 사용할 수 있다 | `fun makeAdder(n: Int): (Int) -> Int` |
| 변수에 담을 수 있다 | `val square = { x: Int -> x * x }` |

함수가 일급 객체이면 **일급 함수**라고 부르고, 일급 함수 중 이름이 없는 것을 **람다식**이라고 부른다. 즉 람다식은 일급 객체의 특징을 가진 이름 없는 함수이다.

### 5.5 고차 함수

**고차 함수(Higher-order Function)** 는 다른 함수를 인자로 받거나 함수를 결괏값으로 반환하는 함수이다. 둘 중 하나만 해도 고차 함수이다.

```kotlin
val square: (Int) -> Int = { x -> x * x }  // 변수에 담기

// 함수를 인자로 받는 고차 함수
fun applyTwice(f: (Int) -> Int, x: Int): Int = f(f(x))

// 함수를 반환하는 고차 함수
fun makeAdder(n: Int): (Int) -> Int = { x -> x + n }

fun main() {
    println(square(3))              // 9
    println(applyTwice(square, 3))  // 81 (3 ▶ 9 ▶ 81)

    val add10 = makeAdder(10)
    println(add10(5))               // 15
}
```

**함수형 프로그래밍의 정의와 특징**
- 순수 함수를 사용해야 한다
- 람다식을 사용할 수 있다
- 고차 함수를 사용할 수 있다

---

## 6. 고차 함수와 람다식

### 6.1 함수 자료형

함수를 변수에 담거나 인자로 받으려면 **함수 자료형(Function Type)** 이 필요하다. `(매개변수 자료형들) -> 반환 자료형` 형태로 쓴다.

| 함수 자료형 | 의미 |
|:-----------|:-----|
| `(Int, Int) -> Int` | Int 2개를 받아 Int를 반환 |
| `(String) -> String` | String 1개를 받아 String을 반환 |
| `() -> Unit` | 인자도 반환값도 없음 |
| `() -> Boolean` | 인자 없이 Boolean을 반환 |

### 6.2 값 전달과 함수 전달 구분하기

함수를 다른 함수의 인자 자리에 썼다고 해서 모두 고차 함수인 것은 아니다.

```kotlin
fun sum(a: Int, b: Int) = a + b
fun mul(a: Int, b: Int) = a * b

fun main() {
    val res1 = sum(3, 2)          // 일반 인자
    val res2 = mul(sum(3, 3), 3)  // sum(3, 3)의 결괏값 6이 전달된다

    println("res1: $res1, res2: $res2")  // res1: 5, res2: 18
}
```

`mul(sum(3, 3), 3)`에서는 `sum(3, 3)`이 **먼저 실행**되고 그 결괏값 6이 `mul()`에 넘어간다. `mul()`이 받는 것은 `Int` 값이므로 `mul()`은 고차 함수가 아니다.

{{< callout type="warning" >}}
**흔한 혼동:** 함수의 **결괏값**을 넘기는 것과 **함수 자체**를 넘기는 것은 다르다. 함수 자체를 넘기려면 매개변수가 함수 자료형이어야 하고, 인자로는 람다식이나 함수 참조(`::sum`)를 넘긴다. 마찬가지로 `fun funcFunc(): Int = sum(2, 2)`는 함수가 아니라 `Int` 값을 반환한다.
{{< /callout >}}

### 6.3 변수에 람다식 할당하기

```kotlin
fun main() {
    // 변수의 자료형과 람다식 매개변수의 자료형을 모두 명시
    val multi: (Int, Int) -> Int = { x: Int, y: Int -> x * y }

    // 람다식 매개변수에 자료형이 있으면 변수의 자료형 생략 가능
    val multi2 = { x: Int, y: Int -> x * y }

    // 변수에 자료형이 있으면 람다식 매개변수의 자료형 생략 가능
    val multi3: (Int, Int) -> Int = { x, y -> x * y }

    println(multi(10, 20))  // 200 — 변수를 함수처럼 호출
}
```

```text
 { x: Int, y: Int -> x * y }
   ───────┬──────    ──┬──
      매개변수   본문(반환값)
```

화살표(`->`)를 기준으로 왼쪽에는 매개변수, 오른쪽에는 본문을 쓴다. 본문이 여러 줄이면 **마지막 표현식의 값이 반환값**이 된다. 람다식 안에서는 `return`으로 값을 반환하지 않는다.

```kotlin
val multiLine: (Int, Int) -> Int = { x, y ->
    println("x * y 계산")
    x * y  // 마지막 표현식이 반환값
}
println(multiLine(10, 20))
// x * y 계산
// 200
```

{{< callout type="warning" >}}
**양쪽 자료형을 모두 생략하면 에러:** 변수에도 람다식 매개변수에도 자료형이 없으면 추론할 근거가 없다.
```kotlin
val multi4 = { x, y -> x * y }
// 에러! an explicit type is required on a value parameter
```
{{< /callout >}}

### 6.4 람다식을 인자로 받는 고차 함수

```kotlin
fun highOrder(sum: (Int, Int) -> Int, a: Int, b: Int): Int {
    return sum(a, b)
}

fun main() {
    val result = highOrder({ x, y -> x + y }, 10, 20)
    println(result)  // 30
}
```

매개변수 `sum`의 자료형이 `(Int, Int) -> Int`로 정해져 있으므로, 인자로 넘기는 람다식 `{ x, y -> x + y }`는 매개변수 자료형을 생략해도 추론된다.

### 6.5 인자와 반환값이 없는 람다식

```kotlin
fun main() {
    val out: () -> Unit = { println("Hello World!") }
    // 자료형을 추론할 수 있으므로 val out = { println("Hello World!") }도 가능

    out()          // Hello World! — 함수처럼 호출
    val new = out  // 람다식이 담긴 변수를 다른 변수에 할당
    new()          // Hello World!
}
```

---

## 7. 람다식과 고차 함수의 호출 방식

### 7.1 값에 의한 호출

JVM에서 실행되는 Java와 Kotlin은 함수를 호출할 때 인자의 값을 복사해 전달하는 **값에 의한 호출(Call by Value)** 만 사용한다. 포인터로 변수의 주소 자체를 넘기는 **참조에 의한 호출(Call by Reference)** 은 없다.

| 변수 종류 | 스택에 있는 것 | 함수에 전달되는 것 |
|:---------|:-------------|:-----------------|
| 기본형 값 | 값 자체 | 값의 복사본 |
| 참조형 객체 | 객체의 참조(주소) — 객체는 힙에 있음 | **참조값의 복사본** |

참조형 객체를 넘기면 참조값이 복사되므로 호출된 함수도 같은 객체를 가리킨다. 참조에 의한 호출처럼 보이지만, 복사된 값이 주소일 뿐이다.

```kotlin
fun change(num: Int, list: MutableList<Int>) {
    // num = 100  // 에러! 매개변수는 val이라 재할당할 수 없다
    list.add(4)   // 같은 객체를 가리키므로 원본이 바뀐다
}

fun main() {
    val n = 1
    val items = mutableListOf(1, 2, 3)

    change(n, items)

    println(n)      // 1
    println(items)  // [1, 2, 3, 4]
}
```

```text
 스택                        힙
┌────────────────┐
│ change 프레임  │
│ num = 1        │
│ list ──────────┼──┐
├────────────────┤  │  ┌──────────────┐
│ main 프레임    │  ├─▶│ [1, 2, 3, 4] │
│ n = 1          │  │  └──────────────┘
│ items ─────────┼──┘
└────────────────┘
```

람다식을 다른 함수에 넘기는 방식에 따라 실행 시점이 달라진다.

### 7.2 람다식의 결과를 넘기기

```kotlin
fun callByValue(b: Boolean): Boolean {
    println("callByValue 실행")
    return b
}

val lambda: () -> Boolean = {
    println("lambda 실행")
    true  // 마지막 표현식이 반환값
}

fun main() {
    val result = callByValue(lambda())  // 람다식을 호출한 결과를 전달
    println(result)
}
// lambda 실행
// callByValue 실행
// true
```

`lambda()`처럼 괄호를 붙이면 람다식이 **그 자리에서 먼저 실행**되고, 결괏값 `true`가 `callByValue()`에 전달된다.

### 7.3 람다식 자체를 넘기기

```kotlin
fun callByName(b: () -> Boolean): Boolean {  // 함수 자료형 매개변수
    println("callByName 실행")
    return b()
}

val otherLambda: () -> Boolean = {
    println("otherLambda 실행")
    true
}

fun main() {
    val result = callByName(otherLambda)  // 람다식 이름으로 전달
    println(result)
}
// callByName 실행
// otherLambda 실행
// true
```

괄호 없이 이름만 넘기면 람다식 자체가 전달된다. 람다식은 `callByName()` 본문에서 `b()`를 호출하는 **시점에야 실행**된다.

```text
callByValue(lambda())
 1. lambda() 실행 ▶ true
 2. callByValue(true) 실행

callByName(otherLambda)
 1. callByName 실행
 2. 본문에서 b()를 부를 때
    otherLambda 실행
```

{{< callout type="info" >}}
**실행을 미루는 활용:** 람다식 자체를 넘기면 필요할 때만 실행되게 할 수 있다. 아래에서 `enabled`가 `false`면 `buildMessage()`는 아예 호출되지 않는다.
```kotlin
fun log(enabled: Boolean, message: () -> String) {
    if (enabled) println(message())
}

log(false) { buildMessage() }  // 메시지를 만들지 않음
log(true) { buildMessage() }   // 이때만 메시지를 만든다
```
{{< /callout >}}

### 7.4 함수 참조 (::)

람다식이 아닌 일반 함수를 인자로 넘길 때는 함수 이름 앞에 `::`를 붙여 **함수 참조(Function Reference)** 로 전달한다.

```kotlin
fun sum(a: Int, b: Int) = a + b
fun text(a: String, b: String) = "Hi! $a $b"

fun funcParam(a: Int, b: Int, c: (Int, Int) -> Int): Int {
    return c(a, b)
}

fun hello(body: (String, String) -> String) {
    println(body("Hello", "World"))
}

fun main() {
    // 1. 인자와 반환값이 있는 함수
    val res1 = funcParam(3, 2, ::sum)
    println(res1)              // 5

    // 2. 문자열을 다루는 함수도 자료형만 맞으면 전달 가능
    hello(::text)              // Hi! Hello World

    // 3. 일반 변수에 값처럼 할당
    val likeLambda = ::sum
    println(likeLambda(6, 6))  // 12
}
```

아래 세 표현은 모두 같은 결과를 낸다.

| 표현 | 형태 |
|:-----|:-----|
| `hello(::text)` | 함수 참조 |
| `hello({ a, b -> text(a, b) })` | 람다식 |
| `hello { a, b -> text(a, b) }` | 람다식, 소괄호 생략 |

람다식이 받은 매개변수를 다른 함수에 그대로 넘기기만 한다면 `::`로 더 간결하게 쓸 수 있다.

{{< callout type="info" >}}
**자료형이 맞아야 한다:** `::sum`의 자료형은 `(Int, Int) -> Int`로 쓸 수 있다. 매개변수 개수와 자료형, 반환 자료형이 받는 쪽의 함수 자료형과 일치해야 함수 참조를 넘길 수 있다.
{{< /callout >}}

---

## 8. 람다식 매개변수 표기법

### 8.1 매개변수가 없는 경우

```kotlin
fun noParam(out: () -> String) = println(out())

fun main() {
    noParam({ "Hello World!" })
    noParam { "Hello World!" }  // 위와 동일, 소괄호 생략
}
```

### 8.2 매개변수가 1개인 경우 — it

매개변수가 1개이면 `->`와 매개변수 이름을 생략하고 **`it`** 으로 대신할 수 있다.

```kotlin
fun oneParam(out: (String) -> String) = println(out("OneParam"))

fun main() {
    oneParam({ a -> "Hello World! $a" })
    oneParam { a -> "Hello World! $a" }  // 소괄호 생략
    oneParam { "Hello World! $it" }      // it으로 대체
    // 세 줄 모두: Hello World! OneParam
}
```

### 8.3 매개변수가 2개 이상인 경우

매개변수가 2개 이상이면 이름을 생략할 수 없다. 쓰지 않는 매개변수는 이름 대신 **언더스코어(`_`)** 로 둔다.

```kotlin
fun moreParam(out: (String, String) -> String) =
    println(out("OneParam", "TwoParam"))

fun main() {
    moreParam { a, b -> "Hello World! $a $b" }
    // Hello World! OneParam TwoParam
    moreParam { _, b -> "Hello World! $b" }  // 첫 번째는 사용 안 함
    // Hello World! TwoParam
}
```

### 8.4 마지막 인자가 람다식인 경우

함수의 **마지막 매개변수가 함수 자료형**이면 람다식을 소괄호 바깥으로 빼낼 수 있다(Trailing Lambda).

```kotlin
fun withArgs(a: String, b: String, out: (String, String) -> String) {
    println(out(a, b))
}

fun main() {
    withArgs("Arg1", "Arg2", { a, b -> "Hello World! $a $b" })
    withArgs("Arg1", "Arg2") { a, b -> "Hello World! $a $b" }  // 바깥으로
    // 두 줄 모두: Hello World! Arg1 Arg2
}
```

### 8.5 람다식 인자가 2개 이상인 경우

람다식을 2개 이상 받는 함수는 소괄호를 통째로 생략할 수 없다. 소괄호 바깥으로 뺄 수 있는 것은 **마지막 람다식 하나**뿐이다.

```kotlin
fun twoLambda(
    first: (String, String) -> String,
    second: (String) -> String
) {
    println(first("OneParam", "TwoParam"))
    println(second("OneParam"))
}

fun main() {
    twoLambda({ a, b -> "First $a $b" }, { "Second $it" })
    twoLambda({ a, b -> "First $a $b" }) { "Second $it" }  // 마지막만 바깥으로
    // 두 호출 모두:
    // First OneParam TwoParam
    // Second OneParam
}
```

### 8.6 표기법 정리

| 상황 | 표기 | 예 |
|:-----|:-----|:---|
| 매개변수 없음 | 본문만 | `{ "Hello" }` |
| 매개변수 1개 | `it` 사용 가능 | `{ "Hello $it" }` |
| 매개변수 2개 이상 | 이름 필수 | `{ a, b -> "$a $b" }` |
| 쓰지 않는 매개변수 | `_` | `{ _, b -> b }` |
| 마지막 인자가 람다식 | 소괄호 바깥으로 | `withArgs("x", "y") { ... }` |
| 람다식만 인자로 받음 | 소괄호 생략 | `noParam { ... }` |

---

## 9. 익명 함수

**익명 함수(Anonymous Function)** 는 `fun` 키워드로 선언하지만 이름이 없는 일반 함수이다.

```kotlin
fun(x: Int, y: Int): Int = x + y  // 함수 이름이 생략된 익명 함수
```

변수 선언에 그대로 쓸 수 있다.

```kotlin
val add: (Int, Int) -> Int = fun(x, y) = x + y
println(add(10, 2))  // 12

// 블록 본문이면 일반 함수처럼 return으로 반환한다
val isPositiveEven = fun(n: Int): Boolean {
    if (n <= 0) return false  // 조건에 따라 일찍 반환
    return n % 2 == 0
}
```

람다식으로도 같은 일을 할 수 있는데 익명 함수를 쓰는 이유는 **`return`의 동작** 때문이다.

| 구분 | 람다식 | 익명 함수 |
|:-----|:------|:---------|
| 반환값 | 마지막 표현식 | `return 값` (단일 표현식이면 `=`) |
| `return`의 대상 | 람다식을 감싼 바깥 함수 | 익명 함수 자신 |
| 자신만 빠져나오기 | 레이블 필요 (`return@이름`) | `return`만 쓰면 됨 |

```kotlin
val numbers = listOf(1, 2, 3, 4, 5)

// 익명 함수: return은 익명 함수 자신만 끝낸다
numbers.forEach(fun(n) {
    if (n == 3) return  // 3일 때 이번 호출만 건너뜀
    print("$n ")
})
// 1 2 4 5

// 람다식: 자신만 끝내려면 레이블을 붙인다
numbers.forEach {
    if (it == 3) return@forEach
    print("$it ")
}
// 1 2 4 5
```

함수 본문에서 조건에 따라 중간에 반환해야 한다면 익명 함수가 더 읽기 쉽다.

{{< callout type="warning" >}}
**람다식의 `return`은 바깥 함수를 끝낸다.** 인라인 함수가 아닌 고차 함수에 넘긴 람다식에서는 레이블 없는 `return`을 쓸 수 없다(`'return' is prohibited here`). 인라인 함수에 넘긴 람다식에서는 쓸 수 있지만, 이때는 람다식이 아니라 **바깥 함수 전체가 끝난다.** 이 동작은 아래 인라인 함수의 비지역 반환에서 다룬다.
{{< /callout >}}

---

## 10. 인라인 함수

### 10.1 인라인의 원리

일반 함수를 호출하면 실행 흐름이 다른 코드로 분기한다. 이때 현재 상태를 저장했다가 돌아올 때 복구하는 비용(Overhead)이 든다. 또 고차 함수에 넘긴 람다식은 **함수 객체**로 만들어지고, 그 객체를 통해 호출된다.

**인라인 함수(Inline Function)** 는 함수가 호출되는 곳에 **함수 본문을 그대로 복사해 넣는다.** 인자로 받은 람다식도 함께 펼쳐지므로 분기와 함수 객체 생성 비용이 사라진다.

```kotlin
inline fun shortFunc(a: Int, out: (Int) -> Unit) {
    println("Before calling out()")
    out(a)
    println("After calling out()")
}

fun main() {
    shortFunc(3) { println("First call: $it") }
    shortFunc(5) { println("Second call: $it") }
}
// Before calling out()
// First call: 3
// After calling out()
// Before calling out()
// Second call: 5
// After calling out()
```

컴파일 후 `main()`은 개념적으로 다음과 같다. `shortFunc()` 호출이 사라지고 본문과 람다식이 펼쳐져 있다.

```kotlin
// 인라인된 main()의 모습 (개념)
fun main() {
    println("Before calling out()")
    println("First call: 3")
    println("After calling out()")
    println("Before calling out()")
    println("Second call: 5")
    println("After calling out()")
}
```

| 구분 | 일반 고차 함수 | 인라인 함수 |
|:-----|:-------------|:-----------|
| 호출 | 함수로 분기 | 본문이 호출 위치에 복사됨 |
| 람다식 인자 | 함수 객체로 만들어 전달 | 호출 위치에 펼쳐짐 |
| 코드 크기 | 변화 없음 | 호출한 곳마다 늘어남 |

{{< callout type="warning" >}}
**인라인 함수는 짧게, 람다식 매개변수가 있을 때 쓴다.** 본문이 복사되므로 길거나 여러 곳에서 호출되면 코드가 그만큼 늘어난다. 함수 자료형 매개변수가 없는 함수에 `inline`을 붙이면 효과가 거의 없어 컴파일러가 경고한다.
```kotlin
inline fun plain(a: Int) = a + 1
// warning: expected performance impact from inlining is insignificant.
// Inlining works best for functions with parameters of function types.
```
{{< /callout >}}

### 10.2 noinline — 일부 람다식만 인라인 제외

인라인 함수의 람다식 매개변수 중 일부를 인라인하지 않으려면 `noinline` 키워드를 붙인다. `noinline` 람다식은 펼쳐지지 않고 함수 객체로 전달되어 분기 호출된다.

```kotlin
inline fun sub(out1: () -> Unit, noinline out2: () -> Unit)
```

람다식을 **변수나 컬렉션에 저장**하거나 **다른 일반 함수에 넘기려면** 객체가 있어야 하므로 `noinline`이 필요하다.

```kotlin
val tasks = mutableListOf<() -> Unit>()

inline fun runAndSave(now: () -> Unit, noinline later: () -> Unit) {
    now()             // 호출 위치에 펼쳐진다
    tasks.add(later)  // 객체로 저장해야 하므로 noinline
}

fun main() {
    runAndSave({ println("지금 실행") }, { println("나중에 실행") })
    println("저장된 작업 실행")
    tasks.forEach { it() }
}
// 지금 실행
// 저장된 작업 실행
// 나중에 실행
```

`noinline`을 빼면 `illegal usage of inline parameter ... Add 'noinline' modifier` 에러가 난다. 펼쳐질 람다식은 실체가 없어서 저장할 수 없기 때문이다.

### 10.3 비지역 반환

인라인 함수에 넘긴 람다식에서는 `return`을 쓸 수 있다. 람다식이 호출 위치에 펼쳐지므로 이 `return`은 **람다식을 감싼 바깥 함수(`main()`)를 끝낸다.** 이를 **비지역 반환(Non-local Return)** 이라고 한다.

```kotlin
inline fun shortFunc(a: Int, out: (Int) -> Unit) {
    println("Before calling out()")
    out(a)
    println("After calling out()")
}

fun main() {
    shortFunc(3) {
        println("First call: $it")
        return  // main()이 끝난다
    }
    println("main 끝")
}
// Before calling out()
// First call: 3
```

```text
main()
 └ shortFunc(3) 본문 (펼쳐짐)
    ├ Before calling out()
    ├ First call: 3
    ├ return ▶ main() 종료
    └ After calling out()
      (실행되지 않음)
```

람다식만 빠져나오려면 **레이블 반환**을 쓴다. 기본 레이블은 람다식을 받은 함수의 이름이다.

```kotlin
fun main() {
    shortFunc(3) {
        println("First call: $it")
        return@shortFunc  // 람다식만 끝낸다
    }
    println("main 끝")
}
// Before calling out()
// First call: 3
// After calling out()
// main 끝
```

{{< callout type="warning" >}}
**`forEach`에서 `return`을 쓰면 함수 전체가 끝난다.** `forEach`도 인라인 함수이므로 레이블 없는 `return`은 비지역 반환이 된다.
```kotlin
fun main() {
    listOf(1, 2, 3).forEach {
        if (it == 2) return  // main()이 끝난다
        println(it)
    }
    println("never")  // 실행되지 않음
}
// 1
```
이번 원소만 건너뛰려면 `return@forEach`를 쓴다.
{{< /callout >}}

### 10.4 crossinline — 비지역 반환 금지

인라인 함수 안에서 람다식 매개변수를 **다른 함수에 넘기는 람다식 안에서** 호출하는 경우가 있다. 이때 람다식은 별도 함수 객체 안에서 실행되므로 그 안의 `return`으로 `main()`을 끝낼 수 없다. 이런 람다식 매개변수에는 `crossinline`을 붙여 비지역 반환을 금지한다.

```kotlin
inline fun shortFunc(a: Int, crossinline out: (Int) -> Unit) {
    println("Before calling out()")
    nestedFunc { out(a) }  // 다른 함수에 넘기는 람다식 안에서 호출
    println("After calling out()")
}

fun nestedFunc(body: () -> Unit) {
    body()
}

fun main() {
    shortFunc(3) {
        println("First call: $it")
        // return  // 에러! 'return' is prohibited here
    }
}
// Before calling out()
// First call: 3
// After calling out()
```

```text
main()
 └ shortFunc 본문 (펼쳐짐)
    └ nestedFunc { out(a) }
       └ 별도 함수 객체에서
         out 실행 ▶ 여기서는
         main()을 끝낼 수 없음
```

`crossinline`을 빼면 `cannot inline 'out' here: it might contain non-local returns. Add 'crossinline' modifier` 에러가 난다.

### 10.5 정리

| 키워드 | 붙이는 곳 | 효과 |
|:------|:---------|:-----|
| `inline` | 함수 | 본문과 람다식 인자를 호출 위치에 복사 |
| `noinline` | 람다식 매개변수 | 해당 람다식은 펼치지 않고 객체로 전달 |
| `crossinline` | 람다식 매개변수 | 펼치되 비지역 반환을 금지 |

---

## 11. 확장 함수

클래스에 정의된 함수를 **멤버 메서드**라고 한다. **확장 함수(Extension Function)** 는 클래스를 수정하거나 상속하지 않고, 기존 클래스에 함수를 하나 더 붙인 것처럼 쓰게 해 준다.

```kotlin
fun 확장대상.함수이름(매개변수, ...): 반환 자료형 {
    ...
    return 값
}
```

함수 이름 앞에 확장할 자료형(**수신 객체 자료형**)과 점(`.`)을 쓴다. 본문에서 `this`는 함수를 호출한 객체(**수신 객체**)를 가리킨다.

```kotlin
fun String.getLongString(target: String): String =
    if (this.length > target.length) this else target

fun Int.isEven(): Boolean = this % 2 == 0

fun main() {
    val source = "Hello World!"
    val target = "Kotlin"

    println(source.getLongString(target))  // Hello World!
    println(4.isEven())                    // true
    println(7.isEven())                    // false
}
```

확장 함수는 클래스 안에 실제로 들어가지 않는다. 컴파일러가 수신 객체를 첫 번째 인자로 받는 일반 함수로 바꿔 호출한다.

```text
 source.getLongString(target)
              │
              ▼  컴파일 후 (개념)
 getLongString(source, target)
```

{{< callout type="warning" >}}
**확장 함수의 한계**
- 같은 이름과 매개변수의 멤버 메서드가 있으면 **멤버가 우선**한다. 컴파일러는 `this extension is shadowed by a member` 경고를 낸다
- 클래스 밖의 함수이므로 `private` 멤버에는 접근할 수 없다
```kotlin
class Greeter {
    fun hello() = "멤버 함수"
}

fun Greeter.hello() = "확장 함수"  // 경고: 멤버에 가려짐

println(Greeter().hello())  // 멤버 함수
```
{{< /callout >}}

---

## 12. 중위 함수

**중위 표현법(Infix Notation)** 은 함수를 호출할 때 점(`.`)과 소괄호를 생략하고 `객체 함수이름 인자` 형태로 쓰는 방법이다. 이렇게 호출할 수 있는 **중위 함수**를 쓰면 연산자처럼 읽히는 코드를 만들 수 있다.

**중위 함수의 조건**
- 멤버 메서드 또는 확장 함수여야 한다
- 매개변수가 하나여야 한다 (기본값과 `vararg`는 쓸 수 없다)
- `infix` 키워드를 붙여 정의한다

```kotlin
infix fun Int.multiply(x: Int): Int = this * x

fun main() {
    val multi = 3 multiply 10     // 중위 표현법
    val multi2 = 3.multiply(10)   // 일반 호출

    println(multi)   // 30
    println(multi2)  // 30
}
```

표준 라이브러리에도 중위 함수가 많다.

| 중위 호출 | 일반 호출 | 결과 |
|:---------|:---------|:-----|
| `1 to "one"` | `1.to("one")` | `(1, one)` (Pair) |
| `0b1010 and 0b1100` | `0b1010.and(0b1100)` | `8` |
| `1 shl 3` | `1.shl(3)` | `8` |

{{< callout type="warning" >}}
**중위 함수는 산술 연산자보다 우선순위가 낮다.**
```kotlin
println(1 shl 2 + 1)    // 8 — 1 shl (2 + 1)
println((1 shl 2) + 1)  // 5
```
의도한 순서가 있다면 괄호로 묶는다.
{{< /callout >}}

---

## 13. 꼬리 재귀 함수

### 13.1 재귀 함수의 조건

**재귀(Recursion)** 는 자기 자신을 다시 참조하는 것이고, **재귀 함수**는 자기 자신을 호출하는 함수이다. 호출할 때마다 스택 프레임이 쌓이므로 다음 조건을 지키지 않으면 스택 오버플로가 발생한다.

- 무한 호출에 빠지지 않도록 **탈출 조건**을 만든다
- 스택을 사용하므로 호출 횟수를 무리하게 늘리지 않는다
- 코드를 복잡하지 않게 한다

일반 재귀는 **재귀 호출이 먼저, 계산이 나중**이다. 돌아오면서 곱셈을 해야 하므로 모든 프레임이 끝까지 남아 있어야 한다.

```kotlin
fun factorialRec(n: Int): Long {
    return if (n == 1) 1 else n * factorialRec(n - 1)
}
```

```text
 factorialRec(4)
 4 * factorialRec(3)
     3 * factorialRec(2)
         2 * factorialRec(1)
             1
         2 * 1 = 2
     3 * 2 = 6
 4 * 6 = 24
```

### 13.2 tailrec — 꼬리 재귀

**꼬리 재귀(Tail Recursion)** 는 **계산을 먼저 하고 재귀 호출을 마지막에** 한다. 재귀 호출 뒤에 남은 일이 없으므로 현재 프레임을 유지할 필요가 없다. 코틀린은 `tailrec` 키워드를 붙인 함수를 컴파일할 때 재귀를 **반복문으로 바꿔** 스택이 쌓이지 않게 한다.

```kotlin
tailrec fun factorial(n: Int, run: Long = 1): Long {
    return if (n == 1) run else factorial(n - 1, run * n)
}

fun main() {
    val number = 5
    println("Factorial: $number -> ${factorial(number)}")
    // Factorial: 5 -> 120
}
```

```text
 factorial(4, 1)
 factorial(3, 4)    run = 1 * 4
 factorial(2, 12)   run = 4 * 3
 factorial(1, 24)   run = 12 * 2
   ▶ 24 반환
```

중간 결과를 매개변수 `run`(누적값)에 담아 넘기므로 돌아오면서 할 일이 없다. 컴파일 결과는 개념적으로 다음 반복문과 같다.

```kotlin
// tailrec factorial이 바뀐 모습 (개념)
fun factorialLoop(n: Int, run: Long = 1): Long {
    var curN = n
    var acc = run
    while (true) {
        if (curN == 1) return acc
        acc *= curN
        curN -= 1
    }
}
```

호출 깊이가 매우 깊으면 차이가 드러난다.

```kotlin
fun sumTo(n: Long): Long =
    if (n == 0L) 0 else n + sumTo(n - 1)

tailrec fun sumToTail(n: Long, acc: Long = 0): Long =
    if (n == 0L) acc else sumToTail(n - 1, acc + n)

sumToTail(1_000_000)  // 500000500000
sumTo(1_000_000)      // 스택 한도를 넘으면 StackOverflowError
```

### 13.3 꼬리 호출 조건

`tailrec`은 재귀 호출이 **함수가 하는 마지막 연산**일 때만 동작한다.

| 조건 | 설명 |
|:-----|:-----|
| 마지막 연산이 재귀 호출 | `n * factorialRec(n - 1)`처럼 호출 뒤에 곱셈이 남으면 꼬리 호출이 아니다 |
| `try`/`catch`/`finally` 밖 | 예외 처리 블록 안의 재귀 호출은 변환하지 않는다 |
| `open` 함수가 아님 | 하위 클래스에서 재정의될 수 있는 함수에는 쓸 수 없다 |

{{< callout type="warning" >}}
**`tailrec`을 붙여도 꼬리 호출이 아니면 최적화되지 않는다.** 컴파일 에러가 아니라 경고만 나므로 놓치기 쉽다.
```kotlin
tailrec fun factorialRec(n: Int): Long {
    return if (n == 1) 1 else n * factorialRec(n - 1)
}
// warning: a function is marked as tail-recursive
//          but no tail calls are found.
// warning: recursive call is not a tail call.
```
{{< /callout >}}

{{< callout type="info" >}}
**재귀 함수는 반환 자료형을 명시한다.** 단일 표현식 재귀 함수에서 반환 자료형을 생략하면, 자기 자신의 자료형을 알아야 자료형을 추론할 수 있어 에러가 난다.
```kotlin
fun fact(n: Int) = if (n == 1) 1 else n * fact(n - 1)
// 에러! type checking has run into a recursive problem
```
{{< /callout >}}

---

## 14. 함수와 변수의 범위

함수는 실행 블록(`{ }`)을 가진다. 여는 중괄호에서 실행이 시작되고, 닫는 중괄호에서 함수가 끝나면서 지역 변수가 사라진다. 블록 안에 또 다른 함수를 정의하면 **지역 함수**가 되고, 지역 함수도 블록이 끝나면 함께 사라진다.

### 14.1 최상위 함수와 지역 함수

| 구분 | 선언 위치 | 선언 순서 |
|:-----|:---------|:---------|
| 최상위 함수 (Top-level Function) | 파일의 최상위 (클래스 밖) | 영향 없음 — 앞뒤 어디에 선언해도 호출 가능 |
| 지역 함수 (Local Function) | 다른 함수의 블록 안 | 영향 있음 — 선언한 뒤에만 호출 가능 |

```kotlin
fun main() {
    // localFunc()  // 에러! unresolved reference 'localFunc'

    fun localFunc() = println("지역 함수")
    localFunc()  // 지역 함수

    topFunc()    // 최상위 함수 — main() 뒤에 선언했지만 호출 가능

    val prefix = ">> "
    fun log(msg: String) = println(prefix + msg)  // 바깥 지역 변수 사용
    log("hello")  // >> hello
}

fun topFunc() = println("최상위 함수")
```

지역 함수는 자신을 감싼 함수의 지역 변수(`prefix`)에 접근할 수 있다. 한 함수 안에서만 쓰는 보조 로직을 바깥에 노출하지 않고 묶어 둘 때 쓴다.

{{< callout type="info" >}}
**Java와의 차이:** Java의 메서드는 반드시 클래스 안에 있어야 한다. Kotlin은 파일에 바로 함수를 선언할 수 있고, JVM에서는 파일 이름을 딴 클래스(`Main.kt` ▶ `MainKt`)의 `static` 메서드로 컴파일된다.
{{< /callout >}}

### 14.2 지역 변수와 최상위 변수

| 구분 | 선언 위치 | 생존 기간 |
|:-----|:---------|:---------|
| 지역 변수 (Local Variable) | 함수나 블록 안 | 블록을 벗어나면 사라짐 |
| 최상위 변수 (전역 변수, Global Variable) | 파일의 최상위 | 프로그램이 실행되는 동안 유지 |

```kotlin
var global = 10  // 최상위 변수

fun main() {
    val local1 = 15
    println("global: $global, local1: $local1")
    userFunc()
    println("global: $global, local1: $local1")
}

fun userFunc() {
    global = 15       // 최상위 변수는 어느 함수에서나 접근
    val local1 = 20   // main()의 local1과 별개인 지역 변수
    println("userFunc local1: $local1")
}
// global: 10, local1: 15
// userFunc local1: 20
// global: 15, local1: 15
```

최상위 변수는 기본적으로 `public`이다. 같은 패키지에서는 파일이 달라도 바로 쓸 수 있고, 다른 패키지에서는 `import`해서 쓴다. 가시성 지정자로 범위를 좁힐 수 있다.

| 지정자 | 접근 범위 |
|:------|:---------|
| `public` (기본) | 어디서나 (다른 패키지는 import) |
| `internal` | 같은 모듈 |
| `private` | 같은 파일 |

{{< callout type="warning" >}}
**변경 가능한 최상위 변수는 순수 함수를 깨뜨린다.** `userFunc()`처럼 최상위 `var`를 바꾸는 함수는 외부 상태를 변경하므로 순수 함수가 아니다. 여러 함수가 같은 변수를 바꾸면 값이 언제 어디서 바뀌었는지 추적하기 어렵고, 여러 스레드에서 동시에 바꾸면 경쟁 조건이 생긴다.
{{< /callout >}}

---

## 15. 요약

### 핵심 개념 정리

| 개념 | 설명 |
|:-----|:-----|
| **함수 선언** | `fun 이름(매개변수: 자료형): 반환 자료형 { }` |
| **단일 표현식 함수** | `= 표현식`으로 본문을 대신하고 반환 자료형을 추론 |
| **스택 프레임** | 호출마다 쌓이고 생성의 역순으로 소멸 |
| **Unit** | 반환값이 없음을 나타내는 싱글턴 자료형 |
| **기본값 / 이름 있는 인자** | 매개변수 생략, 순서와 무관한 전달 |
| **vararg** | 개수가 정해지지 않은 인자, 배열은 `*`로 펼침 |
| **순수 함수** | 같은 인자에 같은 결과, 외부 상태 변경 없음 |
| **고차 함수** | 함수를 인자로 받거나 반환하는 함수 |
| **람다식** | 이름 없는 일급 함수, 마지막 표현식이 반환값 |
| **함수 참조 `::`** | 일반 함수를 함수 자료형 값으로 전달 |
| **익명 함수** | 이름 없는 `fun`, `return`이 자신을 끝냄 |
| **인라인 함수** | 본문과 람다식을 호출 위치에 복사 |
| **비지역 반환** | 인라인 람다식의 `return`이 바깥 함수를 끝냄 |
| **확장 함수** | 기존 자료형에 함수를 붙인 것처럼 호출 |
| **중위 함수** | `a 함수 b` 형태로 호출하는 매개변수 1개 함수 |
| **꼬리 재귀** | `tailrec`으로 재귀를 반복문으로 변환 |

### Java와의 주요 차이점

| 항목 | Java | Kotlin |
|:-----|:-----|:-------|
| 함수 위치 | 클래스 안 메서드만 | 최상위·지역 함수 가능 |
| 반환값 없음 | `void` | `Unit` |
| 매개변수 기본값 | 없음 (오버로딩) | 지원 |
| 이름 있는 인자 | 없음 | 지원 |
| 가변 인자 | `int... nums` | `vararg nums: Int` |
| 함수 자료형 | 함수형 인터페이스 (`Function<T, R>`) | `(T) -> R` |
| 메서드 참조 | `Class::method` | `::function` |
| 기존 클래스 확장 | 유틸리티 `static` 메서드 | 확장 함수 |
| 꼬리 재귀 최적화 | 없음 | `tailrec` |
