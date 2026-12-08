---
title: "Chapter 14. 람다와 스트림"
date: 2026-01-20
weight: 14
---

람다와 스트림은 Java 8(2014년)에 함께 들어왔다. 람다는 동작을 값처럼 넘기는 문법이고, 스트림은 그렇게 넘긴 동작들을 이어 붙여 데이터를 처리하는 도구다. 이 장의 규칙은 세 원리에서 나온다. 첫째, **람다는 메서드 하나짜리 객체를 만드는 문법이지 익명 클래스의 줄임말이 아니다.** `this`의 뜻, 변수 캡처의 조건, 실행 방식이 전부 다르다. 둘째, **스트림은 "무엇을"을 적는 것이지 "어떻게"를 적는 것이 아니다.** 반복문을 스트림이 대신 돌려 주기 때문에 지연 연산도, 일회용이라는 제약도, 병렬화도 가능해진다. 셋째, **병렬은 공짜가 아니다.** `.parallel()` 한 줄이 이득을 내려면 나눠서 얻는 몫이 나누고 합치는 비용보다 커야 하고, 스레드끼리 바꾸는 상태가 없어야 한다.

---

## 1. 람다: 메서드 하나짜리 객체를 만드는 문법

### 1.1 왜 필요했나

```java
List<String> names = new ArrayList<>(
    List.of("kiwi", "fig", "banana"));

// 익명 클래스: 비교 기준 하나를
// 넘기려고 클래스를 통째로 적는다
names.sort(new Comparator<String>() {
    @Override
    public int compare(String a,
                       String b) {
        return a.length() - b.length();
    }
});

// 람다: 비교 기준만 적는다
names.sort((a, b) ->
    a.length() - b.length());
```

자바에서는 메서드를 값처럼 넘길 수 없다. 넘길 수 있는 것은 객체뿐이라, "이 기준으로 비교해라"라는 동작 하나를 전달하려면 그 동작을 메서드로 가진 클래스를 만들고 인스턴스를 만들어야 했다. 익명 클래스가 클래스에 이름을 붙이는 수고는 덜어 주었지만 여전히 여러 줄이고, 진짜 내용은 `a.length() - b.length()` 한 줄이다. 람다는 그 포장을 언어에 맡긴다. 매개변수와 본문만 적으면 컴파일러가 "이 자리에 필요한 인터페이스가 무엇인지"를 보고, 그 인터페이스를 구현한 객체가 만들어지게 한다.

그래서 람다는 아무 데나 쓸 수 없다. **추상 메서드가 하나뿐인 인터페이스**(함수형 인터페이스)가 필요한 자리에서만 의미가 있다. 메서드가 하나라야 람다의 본문이 어느 메서드의 구현인지 정해지기 때문이다. 이때 `default` 메서드와 `static` 메서드는 세지 않고, `equals()`처럼 `Object`의 `public` 메서드와 시그니처가 같은 추상 메서드도 세지 않는다. `Comparator`에 `equals()`가 선언되어 있는데도 함수형 인터페이스인 이유다. `Object o = () -> {};`는 "incompatible types: Object is not a functional interface"라는 오류다. 람다의 타입은 놓인 자리가 정하므로, `Object o = (Runnable) () -> {};`처럼 캐스트로 함수형 인터페이스 자리를 만들어 주어야 한다. 인터페이스에 `@FunctionalInterface`를 붙이면 컴파일러가 이 조건을 검사해, 추상 메서드가 둘이 되는 순간 오류를 낸다.

### 1.2 문법

```java
// 전체 형태
IntBinaryOperator max1 =
    (int a, int b) -> {
        return a > b ? a : b;
    };
// 식 하나면 return과 중괄호 생략
IntBinaryOperator max2 =
    (int a, int b) -> a > b ? a : b;
// 타입은 추론된다
IntBinaryOperator max3 =
    (a, b) -> a > b ? a : b;
// 매개변수가 하나면 괄호 생략
IntUnaryOperator sq = a -> a * a;
// 매개변수가 없으면 빈 괄호
Runnable hi =
    () -> System.out.println("hi");
// 문장이 여럿이면 중괄호
Consumer<String> twice = x -> {
    System.out.println(x);
    System.out.println(x);
};
```

`IntBinaryOperator`는 `int` 둘을 받아 `int`를 돌려주는 함수형 인터페이스다(2.1절). 람다는 이렇게 **목표 타입**이 있는 자리에 놓여야 무엇인지 정해진다. 매개변수 타입을 적지 않아도 되는 것도 그 자리의 메서드 시그니처에서 컴파일러가 읽어 내기 때문이다. 이것을 **목표 타입 추론**이라 하고, 같은 람다 `(a, b) -> a + b`가 `BinaryOperator<Integer>` 자리에서는 정수 덧셈이, `BinaryOperator<String>` 자리에서는 문자열 연결이 된다.

몇 가지 규칙이 따라붙는다.

- **타입은 전부 적거나 전부 생략한다.** `(Integer a, b) -> a + b`는 "invalid lambda parameter declaration (cannot mix implicitly-typed and explicitly-typed parameters)"다. Java 11부터는 `(var a, var b)`처럼 `var`로 적을 수도 있는데, 이것도 전부 `var`여야 한다.
- **타입을 적은 매개변수는 하나여도 괄호가 필요하다.** `int a -> a * a`는 오류다.
- **`return`을 쓰려면 중괄호도 쓴다.** `(a, b) -> return a`는 오류다.
- **매개변수 이름은 바깥 지역 변수와 겹칠 수 없다.** `int x = 1;` 다음에 `x -> x * 2`를 쓰면 "variable x is already defined"다. 람다는 새 클래스를 만들지 않고 바깥 코드와 이름을 함께 쓰므로, 매개변수가 바깥 지역 변수를 가릴 수 없다.

### 1.3 익명 클래스와 무엇이 다른가

```java
class Outer {
    String name = "outer";

    Runnable lambda = () ->
        System.out.print(this.name);
    // this = Outer. "outer"

    Runnable anon = new Runnable() {
        String name = "anon";
        public void run() {
            System.out.print(this.name);
        }
    };
    // this = 익명 클래스. "anon"
}
```

| | 익명 클래스 | 람다 | 왜 |
|:--|:-----------|:-----|:---|
| `this` | 익명 클래스 자신 | 바깥 클래스의 인스턴스 | 람다는 새 클래스를 만들지 않아 `this`가 바뀌지 않는다 |
| 클래스 파일 | `Outer$1.class`가 컴파일 때 생긴다 | 생기지 않는다 | javac는 `invokedynamic` 자리만 남기고, 구현 클래스는 JVM이 실행 중에 만든다 |
| 본문 | 익명 클래스의 메서드 | 바깥 클래스의 `private` 메서드(`lambda$new$0`) | javac가 본문을 바깥 클래스로 옮긴다 |
| 인스턴스 | 평가할 때마다 새로 만든다 | 새로 만들지 재사용할지는 구현이 정한다 | OpenJDK는 캡처가 없는 람다를 재사용한다 |
| 쓸 수 있는 곳 | 클래스 상속, 메서드 여러 개 | 함수형 인터페이스만 | 본문 하나가 어느 메서드의 구현인지 정해져야 한다 |

`this`의 차이가 핵심이다. 익명 클래스는 클래스이므로 `this`가 자기 자신이고, 바깥 인스턴스는 `Outer.this`로 따로 부른다. 람다는 새 클래스의 유효 범위를 만들지 않으므로 본문 안의 `this`와 이름들은 람다 바깥에서와 같은 뜻이다. 첫째 원리가 바로 이것이다.

구현을 보면 이 차이가 자연스럽다. 언어 명세는 람다가 목표 인터페이스를 구현한 객체로 평가된다는 것만 정하고 방법은 구현에 맡기는데, OpenJDK에서는 이렇게 된다. javac는 람다 본문을 바깥 클래스의 `private` 메서드로 옮긴다. 위 예제처럼 필드 초기화 자리의 람다는 `lambda$new$0`, 메서드 `m()` 안의 람다는 `lambda$m$1`처럼 번호가 붙은 이름이 되고, 바깥 인스턴스가 필요 없는 람다는 `static` 메서드가 된다. 람다가 쓰이는 자리에는 `new` 대신 `invokedynamic` 명령을 둔다. 실행 중에 처음 그 자리를 지날 때 JVM이 그 메서드를 부르는 작은 숨은 클래스(`Outer$$Lambda/0x...` 같은 이름)를 만들고 이후에는 재사용한다. 그래서 람다는 클래스 파일을 만들지 않고, 아무것도 캡처하지 않는 같은 람다 식은 몇 번 평가해도 같은 객체가 나온다. 다만 명세가 약속하는 동작은 아니므로 람다 객체를 `==`로 비교하는 코드는 쓰지 않는다. `javap -c -p`로 보면 익명 클래스 자리에는 `new Outer$1`이, 람다 자리에는 `invokedynamic`이 있다.

### 1.4 캡처: 왜 사실상 final인가

```java
int count = 0;
Runnable r = () ->
    System.out.println(count); // 오류
count++;
// local variables referenced from
//   a lambda expression must be
//   final or effectively final

List<Integer> list = List.of(1, 2, 3);
int sum = 0;
list.forEach(n -> sum += n);
// 같은 오류. 4.2절의 reduce로 푼다
```

오류는 `count++` 줄이 아니라 람다 안에서 `count`를 쓰는 자리에 표시된다. `count++` 때문에 `count`가 "사실상 final"이 아니게 되었고, 람다는 그런 지역 변수를 쓸 수 없기 때문이다. 이유는 지역 변수가 사는 곳에 있다. 지역 변수는 메서드의 호출 스택 프레임에 있고 메서드가 끝나면 사라지는데, 람다 객체는 그 뒤에도 살아서 다른 스레드에서 실행될 수 있다. 그래서 람다는 변수 자체가 아니라 그 순간의 **값을 복사**해 간다. 복사본과 원본이 따로 바뀌면 같은 이름이 두 값을 가리키게 되므로, 언어는 아예 바뀌지 않는 변수만 허용한다. `final`을 붙이지 않아도 처음 값이 정해진 뒤 다시 대입하지 않으면 "사실상 final"로 인정한다.

인스턴스 변수와 배열 요소는 람다 안에서 바꿀 수 있다. 람다가 복사해 가는 것이 `this`나 배열을 가리키는 **참조 값**이기 때문이다. 참조는 그대로이고 그 참조가 가리키는 힙의 객체를 바꾸는 것이니 복사본과 원본이 어긋날 일이 없다. 배열을 담은 지역 변수 자체는 여전히 사실상 final이어야 한다. 그렇다고 람다 안에서 바깥 상태를 바꾸는 것이 안전하지는 않다. 람다가 여러 스레드에서 실행되면 가시성과 원자성 문제가 그대로 따라온다. 바깥 상태를 바꾸는 코드는 대개 스트림의 `reduce`나 `collect`로 바꿔 쓸 수 있고, 그편이 병렬로 돌려도 맞는다.

### 1.5 검사 예외

```java
Function<String, String> read =
    p -> Files.readString(Path.of(p));
// unreported exception IOException;
//   must be caught or declared
//   to be thrown
```

람다 본문이 던질 수 있는 검사 예외는 목표 인터페이스 메서드의 `throws` 절이 허용하는 것뿐이다. `Function.apply()`는 검사 예외를 선언하지 않았으므로 람다 본문도 `IOException`을 던질 수 없다. `Callable.call()`처럼 `throws Exception`을 선언한 인터페이스 자리라면 던질 수 있지만, `java.util.function`의 인터페이스는 어느 것도 검사 예외를 선언하지 않는다. 그래서 람다 안에서 `try-catch`로 잡아 `UncheckedIOException` 같은 비검사 예외로 바꾸거나, `throws`를 선언한 함수형 인터페이스를 따로 만들어 쓴다. 검사 예외가 함수를 값으로 다루는 코드와 잘 맞지 않는 지점이다.

---

## 2. 함수형 인터페이스와 메서드 참조

### 2.1 표준 인터페이스: 왜 넷이면 되나

동작을 넘길 때마다 인터페이스를 새로 만들 필요는 없다. 표준 라이브러리가 준비해 둔 인터페이스들은 **입력이 있는가, 출력이 있는가**의 조합이다. 아래 표에서 `Runnable`만 `java.lang`에 있고 나머지는 `java.util.function` 패키지에 있다.

| 입력 | 출력 | 인터페이스 | 왜 그 이름인가 |
|:-----|:-----|:-----------|:---------------|
| 없음 | 없음 | `Runnable` (`void run()`) | 그냥 실행한다. 스레드에 일을 넘길 때 쓰는 그 인터페이스다 |
| 없음 | 있음 | `Supplier<T>` (`T get()`) | 값을 공급한다 |
| 있음 | 없음 | `Consumer<T>` (`void accept(T)`) | 값을 받아 소비한다 |
| 있음 | 있음 | `Function<T, R>` (`R apply(T)`) | 수학의 함수처럼 입력을 출력으로 바꾼다 |

여기에 출력이 `boolean`인 함수를 따로 이름 붙인 것이 `Predicate<T>`(`boolean test(T)`)다. 조건은 워낙 자주 쓰여서 `and`, `or`, `negate` 같은 결합 메서드를 가질 자격이 있기 때문이다. 입력이 둘이면 `Bi`가 붙고(`BiFunction<T, U, R>`, `BiConsumer<T, U>`, `BiPredicate<T, U>`), 입력과 출력이 같은 타입이면 `Operator`다. `UnaryOperator<T>`는 `Function<T, T>`를, `BinaryOperator<T>`는 `BiFunction<T, T, T>`를 상속하므로 그 자리에 그대로 넘길 수 있다.

```java
Supplier<Integer> rand =
    () -> (int) (Math.random() * 100);
Consumer<String> print =
    s -> System.out.println(s);
Function<String, Integer> len =
    s -> s.length();
Predicate<Integer> positive =
    n -> n > 0;
BinaryOperator<Integer> max =
    (a, b) -> a > b ? a : b;
```

기본형 특화 버전이 따로 있는 이유는 오토박싱이다. 지네릭스는 참조형만 받으므로 `Function<Integer, Integer>`로 `int`를 다루면 넣을 때마다 `Integer`로 감싸고 꺼낼 때마다 푼다. 그 변환을 없애려면 `int`를 직접 받는 인터페이스가 따로 있어야 했고, 이름은 입력과 출력의 기본형을 붙여 짓는다.

| 이름 | 받는 것 → 돌려주는 것 | 이름 규칙 |
|:-----|:---------------------|:----------|
| `IntPredicate`, `IntUnaryOperator` | `int` → `boolean`, `int` → `int` | 앞에 붙은 `Int`는 입력 타입 |
| `IntFunction<R>` | `int` → `R` | 입력만 기본형 |
| `ToIntFunction<T>` | `T` → `int` | `To` 뒤는 출력 타입 |
| `IntToLongFunction` | `int` → `long` | 입력과 출력이 모두 기본형 |
| `ObjIntConsumer<T>` | `T`, `int` → 없음 | 객체 하나와 기본형 하나 |

### 2.2 합성

```java
Function<String, Integer> parse =
    Integer::parseInt;
Function<Integer, String> toBinary =
    Integer::toBinaryString;
parse.andThen(toBinary).apply("8");
// "1000". parse 다음 toBinary
toBinary.compose(parse).apply("8");
// "1000". 같은 뜻

Predicate<Integer> positive =
    n -> n > 0;
Predicate<Integer> even =
    n -> n % 2 == 0;
positive.and(even).test(4);      // true
positive.or(even).test(-2);      // true
positive.negate().test(-1);      // true
Predicate.not(positive).test(-1);
// true. Java 11
```

함수를 값으로 다루면 함수끼리 조합할 수 있다. `f.andThen(g)`는 "f 다음 g"이고 `g.compose(f)`는 "f를 먼저 하고 g"라서, 같은 합성을 어느 쪽에서 부르느냐만 다르다. `Predicate`의 `and`와 `or`는 `&&`, `||`처럼 앞 조건에서 답이 정해지면 뒤 조건을 실행하지 않는다. 입력을 그대로 돌려주는 `Function.identity()`도 있어서, 스트림 요소 자체를 값으로 모을 때 `x -> x` 대신 쓴다. `Comparator.thenComparing()`으로 비교 기준을 이어 붙이는 것도 같은 발상이다. 작은 조각을 만들어 두고 이어 붙이는 것이 함수형 스타일의 핵심이다.

### 2.3 메서드 참조

람다 본문이 메서드 하나를 그대로 부르기만 한다면 그 메서드의 이름만 적을 수 있다. 네 종류가 있고, 구분 기준은 "메서드를 누가 받는가"다.

| 종류 | 람다 | 메서드 참조 | 왜 그 형태인가 |
|:-----|:-----|:-----------|:---------------|
| `static` 메서드 | `s -> Integer.parseInt(s)` | `Integer::parseInt` | 수신자가 없으니 클래스 이름으로 가리킨다 |
| 특정 객체의 메서드 | `() -> greeting.length()` | `greeting::length` | 그 객체가 수신자로 고정된다 |
| 타입의 인스턴스 메서드 | `(s, i) -> s.charAt(i)` | `String::charAt` | 수신자가 매번 다르니 첫 인자가 수신자가 된다 |
| 생성자 | `() -> new ArrayList<>()` | `ArrayList::new` | `new`도 메서드처럼 본다. `int[]::new`도 된다 |

```java
String greeting = "hello";

Function<String, Integer> parse =
    Integer::parseInt;
Supplier<Integer> len =
    greeting::length;   // 수신자 고정
BiFunction<String, Integer, Character>
    charAt = String::charAt;
charAt.apply("hello", 1);   // 'e'
Supplier<List<String>> newList =
    ArrayList::new;
Function<Integer, int[]> newArr =
    int[]::new;
```

`String::charAt`이 헷갈리기 쉽다. `charAt`은 인스턴스 메서드인데 앞에 객체가 없다. 그래서 람다의 **첫 번째 매개변수가 수신자**가 되고 나머지가 인자가 된다. 어느 형태인지는 늘 목표 타입이 정한다.

특정 객체의 메서드 참조는 람다와 평가 시점이 다르다. `greeting::length`는 참조를 **만드는 순간** `greeting`을 평가해 수신자로 붙잡으므로, `greeting`이 `null`이면 그 줄에서 바로 `NullPointerException`이 난다. 람다 `() -> greeting.length()`는 만들 때는 아무 일도 없고, 호출되어 본문을 실행할 때 예외가 난다.

---

## 3. 스트림: 무엇을이지 어떻게가 아니다

### 3.1 반복문을 넘겨준다

학생을 다루는 스트림 예제는 모두 다음 목록을 쓴다.

```java
record Student(String name, int score,
               int grade) {}

List<Student> students = List.of(
    new Student("Kim", 85, 1),
    new Student("Lee", 92, 2),
    new Student("Park", 78, 1),
    new Student("Choi", 60, 2),
    new Student("Jung", 55, 1));
```

```java
// 80점 이상인 학생의 이름을
// 점수 내림차순으로
List<String> top = new ArrayList<>();
List<Student> top80 = new ArrayList<>();
for (Student s : students) {
    if (s.score() >= 80) top80.add(s);
}
top80.sort(Comparator
    .comparingInt(Student::score)
    .reversed());
for (Student s : top80) {
    top.add(s.name());
}
```

```java
// 같은 일을 스트림으로
List<String> top = students.stream()
    .filter(s -> s.score() >= 80)
    .sorted(Comparator
        .comparingInt(Student::score)
        .reversed())
    .map(Student::name)
    .toList();
// [Lee, Kim]
```

위의 반복문은 "어떻게" 할지를 적는다. 임시 리스트를 만들고, 돌면서 넣고, 정렬하고, 다시 돌면서 옮긴다. 아래의 스트림은 "무엇을" 원하는지만 적는다. 걸러서, 정렬해서, 이름만. 반복은 스트림이 안에서 돌린다. 이것을 외부 반복에서 **내부 반복**으로의 전환이라 하고, 이 장의 둘째 원리이자 스트림의 성질 넷이 여기서 나온다.

- **소스를 바꾸지 않는다.** `students`는 그대로이고 결과는 새 리스트다. `Iterator`처럼 소스를 차례로 읽을 뿐이다.
- **일회용이다.** 연산을 한 번 이어 붙였거나 최종 연산을 거친 스트림을 다시 쓰면 `IllegalStateException`("stream has already been operated upon or closed")이다. 다음 연산은 언제나 앞 연산이 돌려준 스트림에 잇는다. 스트림은 데이터가 아니라 **한 번 흐르는 파이프라인**이기 때문이다.
- **지연된다.** 어떻게 돌릴지를 스트림이 정하므로, 필요할 때까지 아무것도 하지 않을 수 있다(3.2절).
- **병렬화할 수 있다.** 반복을 스트림이 맡았으니 그것을 여러 스레드로 나누는 것도 스트림이 할 수 있다(5절).

### 3.2 파이프라인과 지연 연산

```text
list.stream()
  filter ─▶ map ─▶ sorted ─▶ toList
  └── 중간 연산: 지연 ──┘  최종 연산
```

중간 연산은 스트림을 돌려주고, 최종 연산은 결과를 돌려주며 스트림을 소모한다. 중간 연산은 **최종 연산이 불릴 때까지 요소를 하나도 처리하지 않는다.** 그저 "할 일"을 이어 붙일 뿐이다. 아래 코드의 `log()`는 받은 값을 `System.out.println()`으로 찍는 메서드다.

```java
Stream.of(1, 2, 3)
    .peek(n -> log("filter <- " + n))
    .filter(n -> n != 2)
    .peek(n -> log("map <- " + n))
    .map(n -> n * 10)
    .forEach(n -> log("forEach " + n));
// filter <- 1
// map <- 1
// forEach 10
// filter <- 2
// filter <- 3
// map <- 3
// forEach 30
```

출력 순서가 말해 주는 것이 있다. 요소 전체가 `filter`를 거친 뒤 전체가 `map`을 거치는 것이 아니라, **요소 하나가 파이프라인 끝까지 간 뒤에 다음 요소가 출발한다.** 최종 연산이 첫 요소를 요구하면 그 요소가 앞의 연산들을 차례로 통과한다. 이 방식이라 세 가지가 가능해진다.

```java
Stream.of(1, 2, 3)
    .peek(n -> log(n))
    .map(n -> n * 2);
// 아무것도 출력되지 않는다
// 최종 연산이 없다

Optional<Integer> first =
    Stream.of(1, 2, 3, 4, 5)
        .peek(n -> log("peek " + n))
        .filter(n -> n > 2)
        .findFirst();
// peek 1, peek 2, peek 3까지만 찍히고
// first는 Optional[3]

Stream.iterate(0, n -> n + 2)
    .limit(5).toList();
// [0, 2, 4, 6, 8]. 무한 스트림
```

첫째, 최종 연산이 없으면 아무 일도 일어나지 않는다. 둘째, `findFirst()`나 `anyMatch()`처럼 답을 얻는 순간 멈출 수 있는 **단락** 연산은 입력을 끝까지 보지 않고 끝날 수 있다. 위 순차 스트림에서 4와 5는 `peek()`에 닿지도 않았다. 셋째, 끝이 없는 스트림도 `limit()`이 있으면 쓸 수 있다. 요소를 미리 다 만들어 두는 것이 아니라 요구될 때 하나씩 만들기 때문이다.

```text
3 ─▶ filter ─▶ ┐
1 ─▶ filter ─▶ ┤ sorted ─▶ 1,2,3 ─▶ map
2 ─▶ filter ─▶ ┘  (전부 모아야 한다)
```

예외는 `sorted()`처럼 **앞의 요소를 전부 봐야 하는** 연산이다. 정렬은 마지막 요소를 보기 전에는 첫 요소를 내보낼 수 없으므로 여기서 흐름이 한 번 멈추고 모인다. 이런 연산을 **장벽**이라 부른다. 무한 스트림에 `sorted()`를 걸면 결과는 나오지 않고 모아 둔 요소만 쌓여 간다. `distinct()`도 이미 본 요소를 기억해야 하는 **상태 있는** 연산이지만 순차 스트림에서는 장벽이 아니다. 처음 보는 요소를 바로 다음으로 넘기므로 `Stream.iterate(0, n -> n + 1).map(n -> n % 7).distinct().limit(5).toList()`는 `[0, 1, 2, 3, 4]`를 내고 끝난다. 다만 순서를 지켜야 하는 병렬 스트림에서는 `distinct()`도 전부 모아야 해서 장벽이 된다.

하나 더 알아 둘 것은 Java 9부터 `count()`가 결과 개수를 소스만 보고 알 수 있으면 파이프라인을 실행하지 않을 수 있다는 점이다. `List.of(1, 2, 3).stream().peek(n -> log(n)).count()`는 리스트 크기가 곧 답이므로 요소를 하나도 돌지 않고, 중간의 `peek()`는 불리지 않는다. 개수를 바꿀 수 있는 `filter()`가 끼면 그때는 실제로 돈다. `peek()`를 디버깅 이상의 용도, 즉 프로그램의 결과가 걸린 부수 효과를 내는 자리로 쓰면 안 되는 이유다.

### 3.3 스트림 만들기

```java
List<String> list = List.of("a", "b");
int[] arr = {3, 1, 2};

list.stream();          // 컬렉션
Arrays.stream(arr);     // IntStream
Stream.of("a", "b", "c");
Stream.empty();
Stream.concat(Stream.of(1),
              Stream.of(2, 3));
// 1, 2, 3. 두 스트림을 잇는다
IntStream.range(1, 5);  // 1, 2, 3, 4
IntStream.rangeClosed(1, 5);
// 1, 2, 3, 4, 5
"abc".chars();          // 97, 98, 99
new Random().ints(5, 1, 46);
// 1 이상 46 미만의 난수 5개
Stream.iterate(0, n -> n + 2).limit(5);
// 무한. limit 같은 단락 연산으로 끊는다
Stream.iterate(1, n -> n < 50,
    n -> n * 3);
// Java 9. 조건이 거짓이 되면 끝난다
// 1, 3, 9, 27
Stream.generate(Math::random).limit(3);
LocalDate d = LocalDate.of(2024, 1, 1);
d.datesUntil(d.plusMonths(1));
// 1월 1일부터 31일까지

// 파일. 닫아야 한다
Path p = Path.of("data.txt");
try (Stream<String> lines =
        Files.lines(p)) {
    lines.filter(l -> !l.isBlank())
         .forEach(System.out::println);
}
```

`Arrays.stream()`에 `int[]`를 주면 `Stream<Integer>`가 아니라 `IntStream`이 나온다(`long[]`, `double[]`이면 `LongStream`, `DoubleStream`). 파일에서 만든 스트림은 운영체제의 파일 핸들을 쥐고 있으므로 `try-with-resources`로 닫는다. 컬렉션 스트림에는 닫을 자원이 없어 그냥 쓴다.

---

## 4. 연산: 중간, 최종, 수집

### 4.1 중간 연산

| 연산 | 하는 일 | 상태 | 왜 |
|:-----|:--------|:-----|:---|
| `filter(Predicate)` | 조건에 맞는 것만 | 없음 | 요소 하나만 보면 된다 |
| `map(Function)` | 하나를 하나로 바꾼다 | 없음 | 위와 같다 |
| `flatMap(Function)` | 하나를 스트림으로 바꾸고 펼친다 | 없음 | 요소 하나에서 나온 스트림을 이어 붙일 뿐이다 |
| `mapToInt`, `mapToLong`, `mapToDouble` | 기본형 스트림으로 | 없음 | 이후로는 박싱 없이 다루고 숫자 전용 연산을 연다 |
| `boxed()`, `mapToObj` | 기본형 스트림을 객체 스트림으로 | 없음 | 컬렉션에 담으려면 다시 객체가 필요하다 |
| `peek(Consumer)` | 지나가는 요소를 본다. 디버깅용 | 없음 | 요소를 바꾸지 않고 지나보낸다 |
| `takeWhile`, `dropWhile` (Java 9) | 순서가 있는 스트림에서 앞에서부터 조건이 참인 동안 취하거나 버린다 | 있음 | 조건이 한 번 깨졌는지를 기억해야 한다 |
| `distinct()` | 중복 제거. `equals` 기준이라 `hashCode`도 맞아야 한다 | 있음. 순서를 지키는 병렬이면 장벽 | 이미 본 것을 기억해야 한다 |
| `sorted()`, `sorted(Comparator)` | 정렬 | 있음. 장벽 | 마지막을 봐야 첫 요소를 낼 수 있다 |
| `skip(n)`, `limit(n)` | 앞을 건너뛰거나 개수를 자른다 | 있음 | 몇 번째인지 세어야 한다 |

```java
IntStream.range(1, 10)
    .filter(n -> n % 2 == 0)
    .skip(1).limit(2)
    .toArray();   // [4, 6]
Stream.of("apple", "banana")
    .map(String::length)
    .toList();    // [5, 6]
Stream.of(3, 1, 2)
    .sorted(Comparator.reverseOrder())
    .toList();    // [3, 2, 1]

List.of("Hello World", "Java Stream")
    .stream()
    .flatMap(s ->
        Arrays.stream(s.split(" ")))
    .toList();
// [Hello, World, Java, Stream]

IntSummaryStatistics stats =
    students.stream()
            .mapToInt(Student::score)
            .summaryStatistics();
// 출력하면 IntSummaryStatistics{
//   count=5, sum=370, min=55,
//   average=74.000000, max=92}
```

`map`은 요소 하나를 다른 것 하나로 바꾼다. 문장을 단어들로 쪼개면 하나가 여럿이 되어 `Stream<Stream<String>>`이 되는데, 그것을 한 층으로 펴는 것이 `flatMap`이다. `mapToInt`는 `Stream<Integer>`나 `Stream<Student>`의 요소를 `int`로 바꿔 `IntStream`을 만든다. 그 뒤로는 박싱 없이 다루고, `sum()`, `average()`, `summaryStatistics()` 같은 숫자 전용 연산을 열어 준다. 반대로 기본형 스트림을 객체 스트림으로 되돌릴 때는 `boxed()`(`IntStream`에서 `Stream<Integer>`로)나 `mapToObj()`를 쓴다.

### 4.2 최종 연산과 reduce

| 연산 | 돌려주는 것 | 왜 |
|:-----|:-----------|:---|
| `allMatch`, `anyMatch`, `noneMatch` | `boolean` | 답이 정해지는 순간 멈춘다 |
| `findFirst`, `findAny` | `Optional<T>`, 기본형 스트림은 `OptionalInt` 등 | 요소가 없을 수 있다. 첫 요소가 필요 없으면 `findAny`가 병렬에서 싸다 |
| `count` | `long` | 요소 수 |
| `min`, `max` | `Optional<T>` | 객체 스트림은 `Comparator`를 받는다. 기본형 스트림은 `OptionalInt` 등을 돌려준다 |
| `sum`, `average` | `int` 등, `OptionalDouble` | 기본형 스트림 전용. 빈 스트림의 합은 0이지만 평균은 없다 |
| `forEach`, `forEachOrdered` | 없음 | 병렬에서 `forEach`는 순서를 지키지 않는다 |
| `toArray` | 배열 | 객체 스트림은 인자가 없으면 `Object[]`라 `toArray(String[]::new)`로 타입을 정한다. `IntStream`은 `int[]` |
| `reduce`, `collect` | 하나로 접거나 모은 결과 | 아래와 4.4절 |

```java
Stream.of(1, 2, 3).reduce(Integer::sum);
// Optional[6]. 비어 있을 수 있다
Stream.of(1, 2, 3)
    .reduce(0, Integer::sum);   // 6
Stream.of("aa", "bbb", "c").parallel()
    .reduce(0,
        (acc, s) -> acc + s.length(),
        Integer::sum);
// 6. 결과 타입이 요소와 다른 형태
```

`reduce`는 요소들을 하나로 접는다. 1.4절에서 막힌 `sum += n`의 올바른 모습이 `reduce(0, Integer::sum)`이다. 초기값을 주면 빈 스트림에서 초기값을 돌려주므로 반환 타입이 `Optional`이 아니다. 세 인자 형태는 `String`을 접어 정수를 내듯 결과 타입이 요소 타입과 다를 때 쓰고, 마지막 인자는 나눠 접은 부분 결과들을 합치는 함수다. 병렬로 나눠 접어도 순차와 같은 답이 나오려면 조건이 있다.

```java
IntStream.rangeClosed(1, 100)
    .reduce(0, (a, b) -> a - b);
// -5050
IntStream.rangeClosed(1, 100).parallel()
    .reduce(0, (a, b) -> a - b);
// 다른 값. 나누는 방식에 따라 달라진다

IntStream.rangeClosed(1, 100).parallel()
    .reduce(10, Integer::sum);
// 5060이 아니다. 조각마다 10이 더해진다
```

첫째, 접는 연산은 **결합법칙**을 만족해야 한다. `(a - b) - c`와 `a - (b - c)`가 다르므로, 왼쪽부터 접는 순차와 조각별로 접은 뒤 합치는 병렬의 답이 갈린다. 결합법칙은 괄호를 어떻게 묶어도 된다는 뜻이지 순서를 바꿔도 된다는 뜻이 아니다. 문자열 이어 붙이기는 순서를 바꾸면 답이 달라지지만 결합법칙은 지키므로, 순서가 있는 스트림을 병렬로 접어도 순서대로 이어진 결과가 나온다. 둘째, 초기값은 그 연산의 **항등원**이어야 한다(덧셈이면 0, 곱셈이면 1). 병렬 스트림은 조각마다 초기값에서 접기 시작하므로 10을 주면 조각 수만큼 10이 더해진다. 합에 10을 더하고 싶다면 `10 + 스트림.reduce(0, Integer::sum)`이다. 세 인자 형태라면 누적 함수와 결합 함수도 맞물려야 한다. 부분 결과 `u`에 요소 `t`를 바로 누적한 값과, `t`만 따로 접은 값을 `u`와 합친 값이 같아야 한다(`combiner(u, accumulator(identity, t))`가 `accumulator(u, t)`와 같다). 스트림이 어떻게 돌릴지를 자기가 정한다는 것은, 넘긴 함수가 나누는 방식에 기대면 안 된다는 뜻이기도 하다.

### 4.3 Optional: 없음을 타입으로

```java
String s = null;
Optional<String> a = Optional.of("v");
// Optional.of(null)은 NPE
Optional<String> b =
    Optional.ofNullable(s);   // empty
Optional<String> c = Optional.empty();

a.map(String::length);
// Optional[1]
a.filter(v -> v.length() > 3);
// Optional.empty
a.ifPresent(System.out::println);
b.isEmpty();   // true. Java 11

Supplier<String> make = () -> {
    System.out.println("만든다");
    return "기본값";
};
a.orElse(make.get());
// 값이 있어도 "만든다"가 찍힌다
a.orElseGet(make);
// 값이 없을 때만 실행된다
c.orElseThrow();
// NoSuchElementException:
//   No value present
```

`findFirst()`, `max()`, 초기값 없는 `reduce()`는 결과가 없을 수 있다. `null`을 돌려준다면 호출자가 확인을 잊었을 때 엉뚱한 자리에서 `NullPointerException`이 난다. `Optional`은 "없을 수 있다"를 **반환 타입에 적는** 장치다. 받는 쪽은 상자를 열어야 값을 얻으므로 없는 경우를 지나치기 어렵다. `map`, `filter`, `flatMap`은 값이 없으면 아무것도 하지 않고 빈 `Optional`을 그대로 넘기므로, 확인 없이 이어 붙여도 안전하다.

`orElse`와 `orElseGet`의 차이는 무엇을 받느냐다. `orElse`는 이미 만든 기본값을 받는다. 메서드 인자는 호출 전에 평가되므로 `orElse(make.get())`은 값이 있어도 `make.get()`을 먼저 실행한다. `orElseGet`은 값을 만드는 동작(`Supplier`)을 받아 비어 있을 때만 그 동작을 부른다. 기본값을 만드는 비용이 크면 `orElseGet`을 쓴다. 1.1절에서 말한 "동작을 넘긴다"의 실용적인 쓰임이다. `get()`도 값이 없으면 같은 `NoSuchElementException`을 던지지만, 이름만 봐서는 예외가 날 수 있다는 것이 드러나지 않아 JDK 문서는 `orElseThrow()`를 권한다.

JDK 문서는 `Optional`이 "결과 없음"을 나타낼 분명한 필요가 있는 **메서드 반환 타입**으로 쓰려고 만든 것이라고 적고, `Optional` 타입의 변수 자체는 `null`이어서는 안 된다고 덧붙인다. 필드나 매개변수, 컬렉션의 요소로 쓰면 상자를 열고 닫는 비용만 늘고 `null`인 `Optional`이라는 새로운 문제가 생길 수 있어 대개 피한다. 기본형은 `OptionalInt`, `OptionalLong`, `OptionalDouble`이 따로 있다.

### 4.4 collect와 Collectors

이 절과 6절의 코드는 `Collectors`의 메서드를 `import static`으로 들여온 상태다.

```java
List<String> names = students.stream()
    .map(Student::name).toList();
// Java 16. 수정 불가
List<String> mutable = students.stream()
    .map(Student::name)
    .collect(toCollection(
        ArrayList::new));
Set<String> set = students.stream()
    .map(Student::name)
    .collect(toSet());

Map<String, Integer> scores =
    students.stream()
        .collect(toMap(Student::name,
                       Student::score));
```

| 방법 | 돌려주는 것 | 바꿀 수 있나 | `null` 요소 | 왜 |
|:-----|:-----------|:------------|:------------|:---|
| `Stream.toList()` (Java 16) | 수정할 수 없는 리스트 | 불가 | 허용 | 짧고 안전한 기본값. 스트림에는 `null`도 흐를 수 있다 |
| `Collectors.toList()` | 어떤 `List`인지 약속하지 않는다 | 약속하지 않는다 | 허용 | 지금 구현은 `ArrayList`지만 기대면 안 된다 |
| `Collectors.toCollection(ArrayList::new)` | 지정한 컬렉션 | 가능 | 허용 | 수정할 리스트가 필요하다는 의도를 적는다 |
| `Collectors.toUnmodifiableList()` (Java 10) | 수정할 수 없는 리스트 | 불가 | 거부 | `List.of()`와 같은 규칙을 따른다 |

기본 선택은 `toList()`다. 짧고, 결과를 받은 쪽이 리스트를 고칠 수 없어 돌려주기에 안전하다. 요소 객체까지 불변이 되는 것은 아니다. 나중에 요소를 넣고 빼야 하면 `toCollection(ArrayList::new)`처럼 의도를 적는다. 병합 함수 없이 두 인자만 준 `toMap()`은 키가 겹치면 `IllegalStateException`을 던진다. 위 학생 목록을 `toMap(Student::grade, Student::name)`으로 모으면 학년 1에 두 이름이 겹쳐 "Duplicate key 1 (attempted merging values Kim and Park)"이다. 겹칠 수 있으면 세 번째 인자로 병합 함수를 준다. 요소 자체를 값으로 두려면 `toMap(Student::name, Function.identity())`다.

아래 출력에서 `Student` 목록은 이름만 적었다.

```java
Map<Integer, List<Student>> byGrade =
    students.stream().collect(
        groupingBy(Student::grade));
// {1=[Kim, Park, Jung], 2=[Lee, Choi]}

var avg = averagingInt(Student::score);
Map<Integer, Double> avgByGrade =
    students.stream().collect(
        groupingBy(Student::grade,
                   avg));
// {1=72.666..., 2=76.0}

var joined = mapping(Student::name,
                     joining("/"));
Map<Integer, String> namesByGrade =
    students.stream().collect(
        groupingBy(Student::grade,
                   TreeMap::new,
                   joined));
// {1=Kim/Park/Jung, 2=Lee/Choi}

Map<Boolean, List<Student>> pass =
    students.stream().collect(
        partitioningBy(
            s -> s.score() >= 60));
// {false=[Jung],
//  true=[Kim, Lee, Park, Choi]}

students.stream().collect(counting());
// 5
students.stream().collect(
    summingInt(Student::score));
// 370
students.stream().map(Student::name)
    .collect(joining(", ", "[", "]"));
// [Kim, Lee, Park, Choi, Jung]
```

`groupingBy`는 SQL의 `GROUP BY`다. 키를 뽑는 함수 하나만 주면 키마다 `List`로 모으고, 둘째 인자로 **다운스트림 수집기**를 주면 그 그룹을 다시 어떻게 접을지 정한다. 평균을 내거나, 이름만 뽑아 이어 붙이거나, 다시 그룹으로 나누는 식으로 얼마든지 겹친다. 결과 `Map`의 종류는 문서가 약속하지 않으므로(지금 구현은 `HashMap`), 키 순서가 필요하면 `TreeMap::new`처럼 맵을 만드는 함수를 직접 준다. `partitioningBy`는 키가 `boolean`인 특수한 그룹인데, 해당하는 요소가 없어도 `true`와 `false` 두 키가 항상 있다는 점이 `groupingBy`와 다르다.

### 4.5 collect의 원리: 가변 리덕션

```java
Collector<String, ?, List<String>> c =
    Collector.of(
        ArrayList::new,   // 그릇 만들기
        List::add,        // 하나 담기
        (l, r) -> {       // 그릇 합치기
            l.addAll(r);
            return l;
        });
List<String> names = students.stream()
    .map(Student::name)
    .collect(c);
// [Kim, Lee, Park, Choi, Jung]
```

4.2절의 `reduce`는 접은 결과를 새 값으로 돌려주는 연산이라 정수 합 같은 불변 값에 맞는다. 리스트에 모으는 일을 `reduce`로 하면서 초기값으로 준 리스트에 제자리에서 `add`하면, 그 리스트 하나를 모든 조각이 함께 고치게 되어 병렬에서는 요소가 사라지거나 예외가 난다. `collect`는 방식이 다르다. 조각마다 **그릇을 새로 만들고**(supplier), 요소를 그 그릇에 **담고**(accumulator), 조각이 끝나면 그릇끼리 **합친다**(combiner). 필요하면 마지막에 결과의 모양을 바꾸는 함수(finisher)도 둔다. 이 예제처럼 보통의 수집기는 그릇이 조각마다 따로 있으니 병렬로 돌려도 스레드끼리 공유하는 상태가 없다(스레드 안전한 그릇 하나를 함께 쓰는 `CONCURRENT` 수집기도 따로 있다). 이것을 **가변 리덕션**이라 하고, `Collectors.toList()`나 `groupingBy()` 같은 메서드는 모두 이 함수들을 미리 짜 둔 `Collector`다.

---

## 5. 병렬 스트림: 공짜가 아니다

```java
static boolean isPrime(long n) {
    for (long d = 2; d * d <= n; d++)
        if (n % d == 0) return false;
    return true;
}

long primes = LongStream
    .rangeClosed(2, 10_000_000)
    .parallel()
    .filter(n -> isPrime(n))
    .count();
// 664579
```

```text
          소스
           │ 나눈다
    ┌──────┼──────┐
    ▼      ▼      ▼
  조각1  조각2  조각3
    │      │      │  여러 스레드가
    ▼      ▼      ▼  나눠 맡는다
  부분1  부분2  부분3
    └──────┼──────┘
           ▼ 합친다
          결과
```

`.parallel()` 한 줄로 스트림은 소스를 조각내 여러 스레드에 나눠 주고, 조각별 결과를 4.2절의 결합 함수로 합친다. 일을 맡는 것은 기본으로 JVM 전체가 함께 쓰는 Fork/Join 공용 풀(`ForkJoinPool.commonPool()`)의 워커들이고, 호출한 스레드도 일을 거든다. 공용 풀의 기본 병렬도는 JVM이 쓸 수 있는 프로세서 수보다 하나 적다(최소 1). 그림은 나누는 방식의 한 예이고, 실제로 몇 조각으로 나눠 어느 스레드가 맡을지는 스트림이 정한다. 소수 판별처럼 요소마다 할 일이 큰 작업이라면 나눈 만큼 빨라질 여지가 있다. 그러나 다음 경우에는 이득이 없거나 손해다. 셋째 원리다.

- **작업이 싸면** 나누고 합치는 비용이 더 크다. 요소마다 덧셈 하나를 하는 작업은 일을 나눠 주고 결과를 합치는 비용을 넘어서기 어렵다.
- **소스가 잘 나뉘지 않으면** 나누는 비용이 커져 이득이 줄어든다. 배열과 `ArrayList`, `IntStream.range()`는 위치로 접근할 수 있어 절반씩 바로 자를 수 있다. `LinkedList`는 노드를 따라가며 요소를 배열에 옮겨 담아야 나눌 수 있고, `Stream.iterate()`는 앞 요소를 알아야 다음 요소를 만들 수 있어 자르는 일 자체가 순차 작업이 된다.
- **박싱이 있으면** 요소마다 래퍼로 감싸고 푸는 비용이 나눈 이득을 깎는다. 숫자는 `LongStream` 같은 기본형 스트림으로 다룬다.
- **함수가 나누는 방식에 기대면** 답이 틀린다. 결합법칙을 어기는 4.2절의 뺄셈 `reduce`가 그것이다.
- **순서에 기대면** 비싸지거나 순서가 흐트러진다. 병렬 `forEach`는 순서를 지키지 않으므로 순서가 필요하면 `forEachOrdered`를 쓴다. `findFirst()`, `limit()`처럼 순서를 지켜야 하는 연산은 병렬에서 비싸다.
- **공유 상태를 바꾸면** 경쟁 상태다. `parallel().forEach(list::add)`로 `ArrayList`에 모으면 요소가 사라지거나, 자리에 `null`이 끼거나, `ArrayIndexOutOfBoundsException`이 난다. 모으는 일은 `toList()`나 `collect`에 맡기면 스트림이 조각마다 따로 모아 합쳐 준다(4.5절).

`parallel()`과 `sequential()`은 그 뒤의 연산이 아니라 **파이프라인 전체**의 실행 방식을 정한다. 중간에 둘을 섞어 불러도 마지막 호출이 전체에 적용된다. 마지막으로 공용 풀은 JVM 전체가 공유한다. 웹 서버에서 한 요청이 병렬 스트림으로 풀을 다 쓰면 다른 요청의 병렬 작업이 기다리고, 병렬 스트림 안에서 I/O처럼 오래 막히는 일을 하면 워커가 묶여 같은 풀을 쓰는 다른 작업까지 늦어진다. 병렬은 측정한 뒤에 켜는 것이지 기본값이 아니다.

---

## 6. 실전 예제

### 6.1 학생 성적

3.1절의 `students`로 학년별 최고점 학생과 전체 요약을 구한다.

```java
// 학년별 최고점 학생의 이름
var byScore = Comparator
    .comparingInt(Student::score);
Map<Integer, String> topByGrade =
    students.stream().collect(
        groupingBy(Student::grade,
            collectingAndThen(
                maxBy(byScore),
                m -> m.get().name())));
// {1=Kim, 2=Lee}

// Java 12. 두 수집기를 하나로
String summary = students.stream()
    .collect(teeing(
        counting(),
        averagingInt(Student::score),
        (n, a) -> n + "명, 평균 " + a));
// 5명, 평균 74.0
```

`maxBy()`로 모은 결과는 비어 있을 수 있어 `Optional`이다. `collectingAndThen()`은 다운스트림 결과에 마지막 변환(4.5절의 finisher)을 덧붙이는 수집기로, 여기서는 `Optional<Student>`에서 이름을 꺼낸다. `groupingBy`가 만든 그룹에는 요소가 적어도 하나 있으므로 `get()`이 안전하다. 빈 쪽이 생길 수 있는 `partitioningBy`에 같은 코드를 쓰면 빈 `Optional`에서 `NoSuchElementException`이 난다. `teeing()`은 같은 요소를 두 수집기에 함께 흘린 뒤 두 결과를 합친다.

### 6.2 파일 처리

```java
Path p = Path.of("data.txt");
try (Stream<String> lines =
        Files.lines(p)) {
    Map<String, Long> wordCount = lines
        .flatMap(l -> Arrays.stream(
            l.split("\\s+")))
        .filter(w -> !w.isBlank())
        .collect(groupingBy(
            w -> w.toLowerCase(
                Locale.ROOT),
            counting()));
}
```

줄을 단어로 펴고(`flatMap`), 빈 것을 거르고(`filter`), 소문자로 묶어 센다(`collect`). 스트림 연산 세 개다. 반복문과 `Map.merge()`로 짜던 단어 세기가 `groupingBy`와 `counting()`의 조합으로 바뀌었다. 파일은 한 줄씩 흐르므로 파일 전체를 메모리에 올리지는 않는다. 메모리에 남는 것은 처리 중인 줄과, 서로 다른 단어 수만큼 커지는 결과 `Map`이다. `toLowerCase()`에 `Locale.ROOT`를 준 것은 실행 환경의 기본 로케일에 따라 소문자 변환 결과가 달라지는 일을 막기 위해서다.

---

## 핵심 정리

| 항목 | 핵심 | 왜 |
|:-----|:-----|:---|
| 람다 | 함수형 인터페이스 자리에 동작을 적는다 | 자바는 객체만 넘길 수 있어 포장을 언어가 대신한다 |
| 목표 타입 | 매개변수 타입은 자리에서 추론 | 메서드가 하나라야 어느 구현인지 정해진다 |
| `this` | 바깥 인스턴스 | 람다는 새 클래스를 만들지 않아 이름과 `this`가 바깥과 같은 뜻이다 |
| 실행 방식 | `invokedynamic`, 숨은 클래스 | 클래스 파일이 없다. 객체 재사용 여부는 구현이 정한다 |
| 사실상 final | 캡처한 지역 변수는 못 바꾼다 | 값을 복사해 가므로 원본과 어긋나면 안 된다 |
| 검사 예외 | 목표 메서드가 선언한 것만 던진다 | `java.util.function`은 검사 예외를 선언하지 않는다 |
| 표준 인터페이스 | 입력과 출력의 유무 조합 | `Supplier`, `Consumer`, `Function`, `Runnable` + `Predicate` |
| 기본형 특화 | `IntPredicate`, `ToIntFunction` 등 | 지네릭스는 참조형만 받아 박싱을 피하려면 따로 있어야 한다 |
| 메서드 참조 | 메서드 이름만 | 본문이 호출 하나뿐일 때. 특정 객체의 참조는 만들 때 수신자를 평가한다 |
| 스트림 | 무엇을만 적는다 | 반복을 스트림이 맡아 지연, 일회용, 병렬이 된다 |
| 지연 연산 | 최종 연산이 끌어당긴다 | 요소 하나가 끝까지 간 뒤 다음 요소 |
| 단락 | `findFirst`, `anyMatch`, `limit` | 입력을 끝까지 보지 않고 끝날 수 있어 무한 스트림도 다룬다 |
| 장벽 | `sorted` (순서를 지키는 병렬이면 `distinct`도) | 전부 봐야 첫 요소를 낼 수 있다 |
| `count()` | 파이프라인을 건너뛸 수 있다 | `peek`에 부수 효과를 두지 않는 이유 |
| `reduce` | 결합법칙과 항등원 | 병렬은 조각마다 초기값에서 접어 합친다 |
| `Optional` | 없음을 반환 타입에 | 받는 쪽이 없는 경우를 지나치기 어렵다. 주로 반환 타입용 |
| `orElseGet` | 없을 때만 기본값을 만든다 | `orElse`의 인자는 호출 전에 평가된다 |
| `toList()` | 수정 불가, 기본 선택 | 돌려주기에 안전하다 |
| `groupingBy` | 키 함수 + 다운스트림 | `GROUP BY`. 그룹을 다시 접는다 |
| `collect` | 조각마다 그릇을 만들어 담고 합친다 | 가변 리덕션. 보통의 수집기는 병렬에서도 공유 상태가 없다 |
| 병렬 | 측정 뒤에 | 싼 작업, 나쁜 분할, 박싱, 순서 의존, 공유 상태에서 손해 |

{{< callout type="info" >}}
**용어 정리**
- **함수형 인터페이스**: 추상 메서드가 하나뿐인 인터페이스. 람다가 들어갈 수 있는 유일한 자리
- **목표 타입 추론**: 람다가 놓인 자리의 인터페이스에서 매개변수 타입과 구현할 메서드를 읽어 내는 것
- **캡처 / 사실상 final**: 람다가 바깥 지역 변수의 값을 복사해 가는 것 / 값이 정해진 뒤 다시 대입되지 않아 캡처가 허용되는 변수
- **`invokedynamic` / 숨은 클래스**: 람다 자리에 놓이는 명령 / 그 자리를 처음 지날 때 JVM이 만드는 `Outer$$Lambda` 같은 클래스
- **메서드 참조**: 람다 본문이 메서드 호출 하나일 때 `클래스::메서드`나 `객체::메서드`로 줄여 쓰는 것
- **합성**: `andThen`, `compose`, `and`, `or`처럼 함수끼리 이어 새 함수를 만드는 것
- **스트림 / 파이프라인**: 데이터가 한 번 흐르는 통로 / 그 위에 이어 붙인 연산들
- **중간 연산 / 최종 연산**: 스트림을 돌려주며 지연되는 연산 / 결과를 내고 스트림을 소모하는 연산
- **지연 연산**: 최종 연산이 요소를 요구할 때까지 중간 연산이 요소를 처리하지 않는 것
- **내부 반복**: 반복문을 쓰는 쪽이 아니라 스트림이 돌리는 것. 지연, 일회용, 병렬의 바탕
- **상태 있는 연산 / 장벽**: `distinct`, `sorted`, `limit`처럼 앞에서 본 요소를 기억해야 하는 연산 / 그중 `sorted`처럼 요소를 전부 모아야 다음으로 넘기는 연산
- **단락(short-circuit)**: `findFirst`, `anyMatch`, `limit`처럼 답이 나오면 입력을 끝까지 보지 않고 끝날 수 있는 연산
- **`reduce` / 결합법칙 / 항등원**: 요소를 하나로 접는 연산 / 병렬로 조각내 접어도 답이 같기 위한 조건 / 접기를 시작하는 값이 결과를 바꾸지 않을 조건
- **`Optional`**: 값이 없을 수 있음을 반환 타입에 적는 상자
- **수집기(`Collector`) / 다운스트림**: `collect`가 받는 모으기 전략 / `groupingBy` 안에서 그룹을 다시 접는 수집기
- **가변 리덕션**: 조각마다 그릇을 만들어 요소를 담고 그릇끼리 합치는 `collect`의 방식
- **병렬 스트림**: 소스를 조각내 여러 스레드에 나눠 처리하고 결합하는 스트림. 기본으로 공용 Fork/Join 풀을 쓴다
{{< /callout >}}
