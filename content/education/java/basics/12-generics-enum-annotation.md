---
title: "Chapter 12. 지네릭스, 열거형, 애너테이션"
date: 2026-01-08
weight: 12
---

지네릭스, 열거형, 애너테이션은 Java 5에서 함께 들어왔다. 겉모습은 다르지만 원리는 셋으로 모인다. 첫째, **프로그래머가 이미 아는 사실을 코드에 적게 하고, 검사는 컴파일러에게 맡긴다.** 지네릭스는 "이 리스트에는 `String`만 들어간다"를, 열거형은 "이 값은 넷 중 하나다"를, 애너테이션은 "이 메서드는 조상의 것을 재정의한 것이다"를 적는 문법이고, 예전에는 실행해 봐야 알던 실수가 컴파일 오류가 된다. 둘째, **자바의 지네릭스는 컴파일러만 알고 JVM은 모른다.** 하위 호환을 위해 내린 이 결정에서 `List<int>`와 `new T[n]`이 안 되는 이유, 원시 타입으로 검사를 우회할 수 있는 이유, 배열과 달리 실행 중 검사에 기댈 수 없어 대입을 컴파일 시점에 막아야 하는 이유가 나온다. 셋째, **열거형과 애너테이션은 새 종류의 것이 아니라 컴파일러가 대신 써 주는 클래스와 인터페이스다.** 열거형 상수는 클래스의 인스턴스라서 `==`로 비교할 수 있고 필드와 메서드를 가지며, 애너테이션은 인터페이스라서 실행 중에는 그 구현 객체의 메서드로 값을 꺼낸다. 이 셋을 잡으면 와일드카드의 방향도, `ordinal()`을 저장하면 안 되는 이유도, `@Retention`을 빼먹으면 조용히 무시되는 이유도 규칙이 아니라 결과가 된다.

---

## 1. 지네릭스: 타입을 매개변수로

### 1.1 왜 필요한가

```java
// 지네릭스 없이
List list = new ArrayList();
list.add("hello");
list.add(42);   // 컴파일러는 모른다
String s = (String) list.get(1);
// 실행 중 ClassCastException
```

```java
// 지네릭스로
List<String> list = new ArrayList<>();
list.add("hello");
// list.add(42);   컴파일 오류
String s = list.get(0);   // 형변환 없이
```

지네릭스 이전의 컬렉션은 `Object`를 담았다. 무엇이든 넣을 수 있다는 것은 무엇을 넣었는지 컴파일러가 모른다는 뜻이고, 꺼낼 때마다 프로그래머가 형변환으로 "이건 `String`이다"라고 선언해야 했다. 그 선언이 틀리면 실행 중에야 `ClassCastException`이 났고, 잘못 넣은 자리가 아니라 꺼내는 자리에서 났다. 지네릭스는 이 지식을 선언으로 옮긴다. `List<String>`이라고 적으면 넣는 자리에서 컴파일러가 막고, 꺼내는 자리의 형변환은 컴파일러가 대신 넣는다. 첫째 원리 그대로다.

메서드가 값을 매개변수로 받듯 클래스가 타입을 매개변수로 받는다고 보면 된다. 그래서 `T`를 **타입 매개변수**라고 부른다. 얻는 것은 셋이다. 오류가 실행 시점에서 컴파일 시점으로 앞당겨지고, 형변환이 사라져 코드가 읽기 쉬워지며, 한 번 짠 클래스를 여러 타입에 재사용할 수 있다.

### 1.2 선언, 용어, 제한

```java
class Box<T> {
    private T item;
    void set(T x) { item = x; }
    T get() { return item; }
}

Box<String> sb = new Box<>();
// 다이아몬드(Java 7). 타입 인자 추론
sb.set("Hello");
String s = sb.get();

Box<Integer> ib = new Box<>();
ib.set(100);
int n = ib.get();   // 자동 언박싱
```

| 용어 | 예 | 뜻 | 왜 |
|:-----|:---|:---|:---|
| 지네릭 클래스 | `Box<T>` | 타입 매개변수를 가진 클래스 | 어떤 타입에도 쓰이는 "일반적인(generic)" 클래스라는 뜻이다 |
| 타입 매개변수 | `T` | 나중에 채워질 타입의 자리 | 메서드의 매개변수처럼 쓰는 쪽이 채운다 |
| 타입 인자 | `String` | 그 자리에 실제로 넣은 타입 | 메서드 호출의 인자에 해당한다 |
| 매개변수화된 타입 | `Box<String>` | 타입 인자를 채운 타입 | 변수와 필드의 타입으로 쓰는 것은 이것이다 |
| 원시 타입(raw type) | `Box` | 타입 인자를 뺀 채 쓴 것 | 지네릭스 이전 코드와의 호환용. 새 코드에서는 쓰지 않는다(1.4절) |

타입 인자를 채워 `Box<String>`을 쓰는 것을 메서드 호출에 빗대어 **지네릭 타입 호출**이라고도 한다. 타입 매개변수 이름은 관례가 있다. `T`(Type), `E`(Element, 컬렉션), `K`와 `V`(Key, Value), `R`(Result, 반환)이다. 한 글자로 쓰는 것은 일반 클래스 이름과 한눈에 구별하기 위해서다.

타입 매개변수에는 **상한**을 둘 수 있다. 이 장의 예제에서 `Apple`과 `Grape`는 `Fruit`의 자손, `Toy`는 상관없는 클래스, `Eatable`은 인터페이스라고 하자. `<T extends Fruit>`라고 쓰면 `Fruit`와 그 자손만 타입 인자가 될 수 있고, 클래스 안에서 `T`를 `Fruit`로 취급할 수 있다. 상한이 없으면 `T`에 대해 할 수 있는 일은 `Object`의 메서드뿐이다.

```java
class FruitBox<T extends Fruit> {
    // Fruit와 그 자손만
    List<T> list = new ArrayList<>();
    void add(T item) { list.add(item); }
    List<T> getList() { return list; }
}
class SaladBox<
        T extends Fruit & Eatable> { }
// 인터페이스도 extends. 여러 개는 &

FruitBox<Apple> apples =
    new FruitBox<>();
FruitBox<Toy> toys = new FruitBox<>();
// 컴파일 오류. Toy는 Fruit가 아니다
```

인터페이스 제약에도 `implements`가 아니라 `extends`를 쓴다. 상한이 말하는 것은 "구현한다"가 아니라 "이 타입의 하위 타입이다"이고, 인터페이스도 타입이기 때문이다. 상한을 여럿 걸 때는 클래스를 맨 앞에 두고 인터페이스를 `&`로 잇는다.

메서드도 자기만의 타입 매개변수를 가질 수 있다. 반환 타입 앞의 `<T>`가 선언이고, 클래스의 `T`와는 이름만 같을 뿐 별개다. `static` 메서드는 클래스의 `T`를 쓸 수 없으므로(1.4절) 타입 매개변수가 필요하면 이렇게 자기 것을 선언한다.

```java
static <T> List<T> toList(T[] arr) {
    return new ArrayList<>(
        Arrays.asList(arr));
}
static <T extends Comparable<? super T>>
T max(T a, T b) {
    return a.compareTo(b) > 0 ? a : b;
}

List<String> list =
    toList(new String[]{"B", "A"});
// T = String으로 추론
max("apple", "banana");   // "banana"
max(10, 20);              // 20
Collections.<String>sort(list);
// 타입 인자를 직접 적을 수도 있다.
// 추론이 안 될 때 필요하다
```

호출할 때 타입 인자를 적지 않아도 인자에서 추론한다. `max`의 상한이 `Comparable<T>`가 아니라 `Comparable<? super T>`인 이유는 1.5절에서 와일드카드를 본 뒤에 밝힌다.

### 1.3 타입 소거: 하위 호환이 결정한 설계

```text
소스        List<String> list
   │  컴파일러가 검사하고, 지우고,
   │  형변환을 끼워 넣는다
   ▼
클래스 파일 List list
            (String) list.get(0)
   │
   ▼
JVM         지네릭스를 모른다
```

지네릭스를 넣을 때 길은 둘이었다. 하나는 JVM이 `List<String>`과 `List<Integer>`를 실제로 다른 타입으로 알게 만드는 것이고(C#이 택한 길), 다른 하나는 컴파일러만 알고 JVM은 예전 그대로 두는 것이다. 자바는 후자를 골랐다. 이미 컴파일된 수많은 클래스 파일과 라이브러리를 그대로 쓰면서 지네릭스를 얹어야 했기 때문이다. 선언에 적은 지네릭 정보는 클래스 파일의 `Signature` 속성에 부가 정보로만 남고, 실행에 쓰는 타입은 예전 그대로다. 그래서 `java.util`의 컬렉션은 옛 코드와 새 코드가 섞여 돌 수 있었고, 1.4절의 제약 대부분이 이 결정에서 나온다. 둘째 원리의 자리다.

컴파일러가 하는 일은 크게 셋이다. 타입 인자에 맞는지 **검사**하고, 타입 매개변수를 상한(없으면 `Object`, 여럿이면 맨 앞의 것)으로 **바꿔 지우고**, 값을 꺼내는 자리에 **형변환을 끼워 넣는다.** 이것을 타입 소거라고 한다. 필요한 곳에는 아래에서 볼 브리지 메서드도 만든다.

```java
// 컴파일 전
class Box<T> {
    private T item;
    void set(T x) { item = x; }
    T get() { return item; }
}
class FruitBox<T extends Fruit> {
    private T item;
}

// 컴파일 후. 클래스 파일을 소스로
// 옮기면 이런 모양이다
class Box {
    private Object item;
    void set(Object x) { item = x; }
    Object get() { return item; }
}
class FruitBox { private Fruit item; }
```

그래서 실행 중에는 `new ArrayList<String>().getClass() == new ArrayList<Integer>().getClass()`가 `true`다. 둘은 같은 클래스의 인스턴스이고, 객체는 자기가 무엇을 담기로 했는지 모른다. 소거가 남긴 흔적이 둘 있다. `Comparable<Student>`를 구현하면 클래스 파일에는 `compareTo(Student)`와 함께 컴파일러가 만든 `compareTo(Object)`가 들어 있다. 지워진 인터페이스의 `compareTo(Object)`를 호출해도 내 `compareTo(Student)`로 이어지게 하는 **브리지 메서드**다. 그리고 선언에 적은 타입 인자는 클래스 파일의 `Signature` 속성에 남아서 리플렉션으로 읽을 수 있다. 객체는 모르지만 선언은 안다는 이 차이를 이용하는 것이 JSON 라이브러리의 `new TypeReference<List<String>>() {}` 같은 장치다. 익명 자손 클래스를 만들면 그 클래스의 선언에 `List<String>`이 남는다.

### 1.4 소거가 낳은 제약

지네릭스의 제약은 대부분 외울 것이 아니라 "지워진 뒤에도 말이 되는가"로 판정할 수 있다.

| 안 되는 것 | javac 메시지 | 왜 |
|:-----------|:-------------|:---|
| `List<int>` | unexpected type, required: reference | 타입 인자는 참조형이어야 한다. 지우면 `Object` 자리라 기본형이 들어갈 수 없으니 `Integer` 같은 래퍼 클래스를 쓴다 |
| `new T[n]` | generic array creation | 배열은 만들 때 요소 타입을 알아야 하는데 `T`는 지워진다 |
| `T.class` | cannot select from a type variable | 실행 중에 없는 정보 |
| `Object o`에 대한 `o instanceof List<String>`, `o instanceof T` | Object cannot be safely cast to List\<String\> (`T`도 같은 꼴) | 객체는 타입 인자를 모른다. 정적 타입이 이미 보장할 때(`Collection<String>`을 `List<String>`으로 검사)만 허용된다(Java 16) |
| `static T item` | non-static type variable T cannot be referenced from a static context | `T`는 `Box<String>`, `Box<Integer>`처럼 쓰는 자리마다 다른데 `static` 멤버는 타입 인자와 상관없이 클래스에 하나라 어느 `T`인지 정할 수 없다 |
| `m(List<String>)`와 `m(List<Integer>)` 오버로딩 | name clash: ... have the same erasure | 지우면 시그니처가 같다 |

원시 타입은 이 검사를 우회하는 통로다.

```java
List<String> strs = new ArrayList<>();
List raw = strs;   // 원시 타입
raw.add(42);
// unchecked 경고만 내고 통과
String s = strs.get(0);
// 여기서 ClassCastException
```

원시 타입으로 넣는 자리에는 검사할 정보가 없어서 컴파일러는 unchecked 경고만 낸다. 기본 설정에서는 "uses unchecked or unsafe operations"라는 한 줄로 뭉뚱그려 알려 주고, 정확한 위치는 `-Xlint:unchecked`로 컴파일해야 보인다. 꺼내는 자리에는 컴파일러가 끼워 넣은 `(String)` 형변환이 있어서 거기서 터진다. `List<String>` 변수 `strs`가 `Integer`를 품은 리스트를 가리키게 된 것이다. 이처럼 매개변수화된 타입의 변수가 그 타입이 아닌 객체를 가리키게 된 상태를 **힙 오염**이라 한다. `Collections.checkedList()`로 감싸 두면 감싼 리스트를 거쳐 넣는 순간 예외로 잡을 수 있다. 원시 타입은 옛 코드와 잇는 자리에서만 쓰고 새 코드에는 쓰지 않는다.

지네릭 배열이 필요할 때는 우회한다. 안에서만 쓰는 저장소라면 `Object[]`로 두고 꺼낼 때 `(T)`로 형변환하면 된다. `ArrayList`가 이렇게 만들어져 있다. `(T[]) new Object[n]`으로 `T[]` 필드를 만드는 방법도 쓰이지만, 그 배열을 밖으로 내보내 `String[]` 같은 구체적인 배열 타입으로 받으면 터진다. `T`에 상한이 있으면 더 빨리 터진다. `T extends Fruit`라면 이 형변환이 `(Fruit[])`로 지워져 객체를 만드는 순간 실패한다.

```java
class Box<T> {
    @SuppressWarnings("unchecked")
    private T[] arr =
        (T[]) new Object[3];
    // 실제 배열은 Object[]
    T[] getArr() { return arr; }
}
String[] s = new Box<String>().getArr();
// ClassCastException: class
//   [Ljava.lang.Object; cannot be cast
//   to class [Ljava.lang.String;
```

호출한 쪽에서는 `T[]`가 `String[]`이므로 컴파일러가 `String[]`로의 형변환을 끼워 넣는데, 실제 배열은 `Object[]`다. 진짜 `T[]`가 필요하면 요소 타입을 실행 시점까지 따로 넘겨받아야 한다. 흔한 방법이 `Class<T>` 객체를 인자로 받는 것이고, 이것을 **타입 토큰**이라 부른다.

```java
@SuppressWarnings("unchecked")
static <T> T[] create(Class<T> type,
                      int n) {
    return (T[])
        Array.newInstance(type, n);
    // 진짜 String[]
}
String[] arr = create(String.class, 2);
```

컬렉션의 `toArray(new String[0])`가 배열을 받아 그 실행 타입을 쓰고, `toArray(String[]::new)`가 배열을 만드는 함수를 받는 것도 같은 생각이다.

가변 인자도 배열이라 같은 함정이 있다. 호출할 때 컴파일러가 인자를 담을 배열을 만드는데, 그 배열의 타입은 호출하는 자리에서 정해진다. `toArray("a", "b")`처럼 직접 부르면 `String[]`이 만들어지지만, 아래 `pickTwo` 안에서 부를 때는 `T`가 지워진 자리라서 상한인 `Object`의 배열이 만들어진다.

```java
static <T> T[] toArray(T... args) {
    return args;
}
static <T> T[] pickTwo(T a, T b) {
    return toArray(a, b);
    // T가 지워져 Object[]가 생긴다
}
String[] s = pickTwo("a", "b");
// ClassCastException
```

그 `Object[]`가 그대로 돌아와 `String[]`로 받는 순간 예외가 난다. 그래서 컴파일러는 `T...` 같은 지네릭 가변 인자 선언에 "Possible heap pollution" 경고를 낸다. 가변 인자 배열에 엉뚱한 타입을 넣거나 배열을 밖으로 내보내는 식으로 안전하지 않게 다루지 않는다고 작성자가 보증할 수 있을 때만 3.2절의 `@SafeVarargs`로 경고를 끈다. 위의 `toArray`처럼 배열을 그대로 돌려주는 메서드에는 붙이면 안 된다.

### 1.5 불공변과 와일드카드

```java
Object[] objs = new String[1];
objs[0] = 1;
// 실행 중 ArrayStoreException
// 배열은 자기 타입을 안다
```

```java
List<Integer> ints =
    new ArrayList<Integer>();
// OK. 타입 인자가 같으면 상속이 통한다
List<Number> nums = ints;
// 컴파일 오류: List<Integer>
//   cannot be converted to List<Number>
```

`List<Integer>`를 `List<Number>`로 볼 수 있다면 받는 쪽은 거기에 `1.5`를 넣어도 된다고 믿는다. `Integer`만 담기로 한 리스트에 `Double`이 들어가는 구멍이다. 배열은 공변이라 `String[]`을 `Object[]`로 볼 수 있게 허락하는 대신, 실제 요소 타입을 기억해 두고 JVM이 저장할 때마다 검사해서 그 구멍을 막는다. 지네릭스는 그 검사를 할 수 없다. 소거된 `List`는 자기가 `Integer`용인지 모르기 때문이다. 실행 중에 못 막으면 컴파일 시점에 막는 수밖에 없고, 그래서 `List<Integer>`는 `List<Number>`의 하위 타입이 **아니다.** 이것이 불공변이다. 실행 중 예외 대신 컴파일 오류를 택한 것이다. 불공변은 타입 인자끼리의 이야기라서, 타입 인자가 같으면 `ArrayList<Integer>`를 `List<Integer>`로 보는 클래스의 상속은 그대로 통한다.

대신 불편이 생긴다. `Fruit` 상자를 받는 메서드에 `Apple` 상자를 못 넘긴다. 여기서부터의 `FruitBox`는 1.2절에서 선언한 것이다.

```java
static void makeJuice(
        FruitBox<Fruit> box) { ... }

makeJuice(new FruitBox<Fruit>());  // OK
makeJuice(new FruitBox<Apple>());
// 컴파일 오류. 다른 타입이다
```

와일드카드 `?`가 이 불편을 안전한 범위에서 푼다. `FruitBox<? extends Fruit>`는 "`Fruit`이거나 그 자손을 담은 상자 중 하나"라는 뜻이고, 어느 것인지는 모른다.

```text
 <? extends Number>   Number와 그 자손
        Number
       /   |   \
  Integer Long Double

 <? super Integer>    Integer와 그 조상
        Object
          │
        Number
          │
        Integer
```

```java
static void makeJuice(
        FruitBox<? extends Fruit> box) {
    for (Fruit f : box.getList()) {
        ...   // 꺼낸 것은 Fruit로 본다
    }
    // box.add(new Apple());
    // 컴파일 오류. 넣을 수는 없다
}
makeJuice(new FruitBox<Apple>());  // OK
makeJuice(new FruitBox<Grape>());  // OK
```

`? extends Fruit`에서 꺼낸 것은 무엇이든 `Fruit`이므로 읽을 수 있다. 그러나 `null` 말고는 넣을 수 없다. 그 상자가 `FruitBox<Grape>`일지도 모르는데 `Apple`을 넣으면 안 되기 때문이고, 컴파일러는 "무엇을 넣어야 안전한지 모른다"는 뜻으로 `Apple cannot be converted to CAP#1`이라는 메시지를 낸다. `CAP#1`은 `?`의 정체를 모른 채 잡아 둔 이름이다. 반대로 `? super Integer`는 "`Integer`이거나 그 조상을 담은 것"이라 `Integer`를 넣는 것은 항상 안전하지만, 꺼낸 것은 `Object`로만 받을 수 있다. 실제 리스트가 `List<Number>`일 수도, `List<Object>`일 수도 있어서 `Object`까지만 보장되기 때문이다.

`?`만 쓴 `List<?>`는 `List<? extends Object>`와 같다. 무엇을 담은 리스트인지 모르니 꺼낸 것은 `Object`로 읽고, `null` 말고는 넣을 수 없다. 원시 타입 `List`와 달리 컴파일러의 검사를 끄지 않으므로, 크기를 세거나 출력하는 것처럼 요소 타입과 상관없는 코드는 원시 타입 대신 `List<?>`로 쓴다. 타입 인자를 묻지 않으니 `o instanceof List<?>`도 허용된다.

```java
static double sum(
        List<? extends Number> nums) {
    // 꺼내 쓴다
    double s = 0;
    for (Number n : nums) {
        s += n.doubleValue();
    }
    return s;
}
static void fill(
        List<? super Integer> list) {
    // 넣는다
    list.add(1);
    list.add(2);
}

sum(List.of(1, 2.5, 3L));   // 6.5
List<Number> nums = new ArrayList<>();
fill(nums);   // Number는 Integer의 조상
```

이 규칙을 조슈아 블로크는 **PECS**로 줄였다. Producer는 `extends`, Consumer는 `super`. 꺼내 쓰기만 하면 `? extends T`, 넣기만 하면 `? super T`, 둘 다 하면 와일드카드 없이 `T`다. `Collections.copy(List<? super T> dest, List<? extends T> src)`가 교과서적인 예다. `Collections.sort(List<T> list, Comparator<? super T> c)`도 같은 이유다. 비교기는 `T`를 받아 쓰는 소비자라서, `Student`를 정렬할 때 `Comparator<Object>`를 넘겨도 되어야 하니 `super`다.

1.2절에서 미뤄 둔 `<T extends Comparable<? super T>>`도 마찬가지다. `Comparable`도 `T`를 받아 비교하는 소비자다. `Freshman`이 `Student`를 상속하며 `Comparable<Student>`를 물려받았다고 하자. 상한이 `Comparable<T>`였다면 `max(freshman1, freshman2)`는 `T`를 `Student`로 추론해 통과하지만, 결과를 `Freshman` 변수로 받으려 하면 막힌다. `List<Freshman>`을 받는 `sort(List<T> list)`처럼 `T`가 `Freshman`으로 못 박히는 자리에서는 아예 호출이 안 된다. `Freshman`은 `Comparable<Freshman>`이 아니기 때문이다. `Comparable<? super T>`는 "`T`나 그 조상과 비교할 수 있으면 된다"는 뜻이라 두 길을 모두 열고, `Collections.sort()`의 시그니처가 그렇게 생긴 이유다.

---

## 2. 열거형: 상수를 타입으로

### 2.1 int 상수의 세 가지 문제

```java
class Card {
    static final int    // 무늬
        CLOVER = 0, HEART = 1,
        DIAMOND = 2, SPADE = 3;
    static final int    // 숫자
        TWO = 0, THREE = 1, FOUR = 2;
    Card(int kind, int num) { }
}
new Card(Card.TWO, Card.CLOVER);
// 인자 순서가 바뀌었는데 컴파일된다
boolean same = Card.CLOVER == Card.TWO;
// 무늬와 숫자를 비교했는데 true
```

열거형이 없으면 상수 집합을 `int`로 만든다. 문제가 셋이다. 첫째, **타입으로 구분되지 않는다.** 무늬도 숫자도 같은 `int`라서 무늬 자리에 숫자를 넣어도, 아무 정수나 넣어도 컴파일러가 모른다. 둘째, **이름이 없다.** 출력하면 `0`이라 디버깅할 때 무늬인지 숫자인지 알 수 없다. 셋째, **값이 사용하는 쪽에 박힌다.** `static final int`는 컴파일 시점 상수라 컴파일러가 `Card.HEART`를 그 자리에서 `1`로 바꿔 버린다. 바이트코드를 열어 보면 `Card`를 참조하는 흔적조차 없다. 상수를 하나 끼워 넣거나 값을 바꾸면 그것을 쓰는 클래스를 전부 다시 컴파일해야 하고, 빠뜨린 클래스는 조용히 옛 값으로 돈다.

이 문제를 피하려고 클래스와 `private` 생성자, `public static final` 인스턴스로 상수를 만드는 **타입 안전 열거 패턴**이 쓰였고, 그것을 문법으로 만든 것이 `enum`이다.

### 2.2 enum의 정체: 컴파일러가 만드는 클래스

```java
enum Kind {
    CLOVER, HEART, DIAMOND, SPADE
}

// 컴파일러가 만드는 클래스를
// 소스로 옮기면 이런 모양이다
final class Kind extends Enum<Kind> {
    public static final Kind CLOVER =
        new Kind("CLOVER", 0);
    public static final Kind HEART =
        new Kind("HEART", 1);
    // ...
    private static final Kind[]
        $VALUES = { CLOVER, HEART,
                    DIAMOND, SPADE };

    private Kind(String name, int ord) {
        super(name, ord);
    }
    public static Kind[] values() {
        return $VALUES.clone();
    }
    public static Kind valueOf(
            String name) { ... }
}
```

열거형은 `java.lang.Enum`을 상속한 클래스이고, 상수 하나하나가 그 클래스의 **인스턴스**다. 이 모양을 직접 쓰면 "classes cannot directly extend java.lang.Enum"으로 막히고, 컴파일러만 만들 수 있다. 셋째 원리의 앞쪽 절반이고, 이 한 가지에서 성질이 전부 나온다.

- **타입이다.** `Kind` 자리에 `int`도 다른 열거형도 들어갈 수 없다. `default` 없는 `switch` 식(Java 14)에서 상수를 빠뜨리면 "the switch expression does not cover all possible input values"라는 컴파일 오류가 난다.
- **인라이닝되지 않는다.** 상수는 객체 참조라 사용하는 쪽에 값이 박히지 않는다. 상수를 추가하거나 순서를 바꿔도 이미 컴파일된 사용처는 그대로 링크된다. 다만 `default` 없이 모든 상수를 나열해 컴파일된 `switch` 식은 새 상수를 만나면 실행 중에 `MatchException`을 던지므로, 사용처도 다시 컴파일해 빠진 분기를 찾는다.
- **인스턴스가 상수마다 하나뿐이다.** 생성자는 `private`만 허용되고(`public`을 붙이면 "modifier public not allowed here"), 리플렉션으로 만들려 하면 "Cannot reflectively create enum objects"로 막힌다. `clone()`은 예외를 던지고, 직렬화는 이름으로 해서 역직렬화하면 같은 상수가 돌아온다. 그래서 `==` 비교가 안전하고 `equals()`도 `==`로 구현되어 있다.
- **이름과 순번을 안다.** `Enum`이 `name()`과 `ordinal()`을 갖고, `toString()`은 기본으로 이름을 돌려준다. `compareTo()`는 선언 순서로 비교하며, OpenJDK는 순번의 차이를 돌려준다.

```java
enum Direction {
    EAST, SOUTH, WEST, NORTH
}

Direction d = Direction.EAST;
boolean same =
    d == Direction.EAST;   // true
d.name();              // "EAST"
d.ordinal();           // 0
Direction.WEST
    .compareTo(Direction.EAST);   // 2
Direction.valueOf("EAST");   // EAST

for (Direction x : Direction.values()) {
    ...   // 선언 순서대로
}

String arrow = switch (d) {
    // 넷을 다 다루면 default 불필요
    case EAST  -> "→";
    case SOUTH -> "↓";
    case WEST  -> "←";
    case NORTH -> "↑";
};

Direction.valueOf("east");
// IllegalArgumentException:
//   No enum constant Direction.east
```

`values()`가 배열의 복사본을 돌려준다는 점은 알아 둘 만하다. 원본을 내주면 누군가 바꿀 수 있기 때문인데, 그래서 반복문 조건에서 매번 부르면 배열이 매번 만들어진다. `java.time`의 `Month`와 `DayOfWeek`도 이런 열거형이다.

### 2.3 필드, 생성자, 상수별 동작

인스턴스이므로 필드와 메서드를 가질 수 있다. 상수 뒤의 괄호가 생성자 인자이고, 상수 목록 뒤에 필드나 메서드가 오면 목록을 세미콜론으로 끝낸다.

```java
enum Direction {
    EAST(1, "→"), SOUTH(2, "↓"),
    WEST(3, "←"), NORTH(4, "↑");

    private final int value;
    private final String symbol;

    Direction(int value, String sym) {
        // 접근 제어자가 없어도 private
        this.value = value;
        this.symbol = sym;
    }
    public int getValue() {
        return value;
    }
    public String getSymbol() {
        return symbol;
    }

    public Direction turnRight() {
        // NORTH → EAST
        Direction[] all = values();
        return all[(ordinal() + 1)
                   % all.length];
    }
}
```

상수마다 동작이 달라야 하면 추상 메서드를 두고 상수마다 몸체를 붙인다. 이때 컴파일러는 상수마다 **익명 자손 클래스**를 만든다. `Op.PLUS.getClass()`가 `Op$1`인 이유이고, 그래서 이런 열거형은 `final`이 아니다(Java 17부터는 그 익명 클래스들만 자손으로 허락하는 `sealed` 클래스다). 상수가 속한 열거형 타입이 필요하면 `getClass()` 대신 `getDeclaringClass()`를 쓴다.

```java
enum Op {
    PLUS("+") {
        int apply(int x, int y) {
            return x + y;
        }
    },
    MINUS("-") {
        int apply(int x, int y) {
            return x - y;
        }
    };

    private final String symbol;
    Op(String s) { symbol = s; }
    abstract int apply(int x, int y);
}
Op.PLUS.apply(10, 3);   // 13
```

다형성이 그대로 쓰인다. `switch`로 상수를 분기하는 대신 상수가 자기 동작을 들고 있다. 상수를 추가하면서 몸체를 빠뜨리면 추상 메서드를 구현하지 않았으니 컴파일 오류가 나고, 고칠 `switch`를 찾아다닐 필요도 없다.

### 2.4 ordinal에 기대지 말라

`ordinal()`은 선언 순서일 뿐이다. 편해 보여서 의미를 실어 쓰기 쉽다. 주문 상태의 전이를 순번으로 판정해 보자.

```java
enum OrderStatus {
    PENDING, CONFIRMED, SHIPPED,
    DELIVERED, CANCELLED;

    // 순번이 커지면 진행이라고 본다
    boolean canGoTo(OrderStatus next) {
        return next.ordinal()
               > ordinal();
    }
}
```

이 규칙은 배송이 끝난 `DELIVERED`(3)에서 `CANCELLED`(4)로 가는 것을 허락한다. 반품 상태 `RETURNED`를 `DELIVERED`와 `CANCELLED` 사이에 넣으면 아무도 정하지 않은 전이가 생긴다. 끼워 넣은 자리 때문에 `PENDING`에서 곧장 `RETURNED`로 가는 것도, `RETURNED`에서 `CANCELLED`로 가는 것도 허용된다. 규칙이 상수의 뜻이 아니라 선언 위치에서 나오기 때문이다. 전이는 순번이 아니라 상수 자신이 말하게 한다.

```java
enum OrderStatus {
    PENDING, CONFIRMED, SHIPPED,
    DELIVERED, CANCELLED;

    boolean canGoTo(OrderStatus next) {
        return switch (this) {
            case PENDING ->
                next == CONFIRMED
                || next == CANCELLED;
            case CONFIRMED ->
                next == SHIPPED
                || next == CANCELLED;
            case SHIPPED ->
                next == DELIVERED;
            case DELIVERED, CANCELLED ->
                false;   // 최종 상태
        };
    }
}
OrderStatus p = OrderStatus.PENDING;
p.canGoTo(OrderStatus.CONFIRMED);
// true
OrderStatus d = OrderStatus.DELIVERED;
d.canGoTo(OrderStatus.CANCELLED);
// false. 최종 상태에서는 못 나간다
```

`switch` 식이라 상수를 추가하면 컴파일러가 이 메서드를 고치라고 알려 준다. 순번을 저장하는 것은 더 위험하다. JPA의 `@Enumerated`는 기본값이 `EnumType.ORDINAL`이라 순번이 DB에 저장되는데, 그 뒤 상수 순서가 바뀌면 이미 저장된 데이터의 뜻이 바뀐다. 저장하고 전송할 때는 `name()`을 쓰고, 이름마저 바뀔 수 있다면 상수마다 따로 코드 값을 필드로 둔다.

### 2.5 EnumSet과 EnumMap

열거형은 상수가 몇 개인지, 각각이 몇 번째인지가 정해져 있다. 이 사실을 이용하면 해시보다 훨씬 싼 컬렉션을 만들 수 있다.

```text
EnumSet.of(MON, WED, FRI)

상수     SUN SAT FRI THU WED TUE MON
ordinal   6   5   4   3   2   1   0
비트      0   0   1   0   1   0   1

비트 하나가 상수 하나
```

OpenJDK의 `EnumSet`은 상수가 64개 이하면 `long` 하나의 비트로(`RegularEnumSet`), 그보다 많으면 `long` 배열로(`JumboEnumSet`) 집합을 표현한다. 포함 여부는 비트 검사이고 합집합은 비트 OR다. `long` 하나면 OR 한 번으로 끝난다. `EnumMap`은 `ordinal()`을 인덱스로 쓰는 배열이라 해시 계산도 충돌도 없다. 둘 다 순회 순서가 선언 순서로 고정된다. 반면 열거형의 `hashCode()`는 객체마다 JVM이 정하는 identity 해시코드라서, `HashMap`에 열거형을 키로 넣으면 순회 순서가 실행마다 달라질 수 있다.

```java
enum Day {
    MON, TUE, WED, THU, FRI, SAT, SUN
}

EnumSet<Day> weekdays =
    EnumSet.range(Day.MON, Day.FRI);
// [MON, TUE, WED, THU, FRI]
EnumSet<Day> weekend =
    EnumSet.complementOf(weekdays);
// [SAT, SUN]
EnumSet<Day> all =
    EnumSet.allOf(Day.class);

EnumMap<Day, String> schedule =
    new EnumMap<>(Day.class);
schedule.put(Day.FRI, "코드 리뷰");
schedule.put(Day.MON, "회의");
System.out.println(schedule);
// {MON=회의, FRI=코드 리뷰}. 선언 순서
```

2.4절에서 순번에 기대지 말라고 했는데 `EnumSet`과 `EnumMap`은 순번을 쓴다. 모순이 아니다. 순번을 실행 중에만 쓰고 저장하지 않는다. 직렬화할 때도 순번이 아니라 상수 자체를 쓰고, 상수는 이름으로 직렬화된다. 그래서 상수 순서가 바뀌어도 다음 실행에서 다시 계산된다. 위험한 것은 순번이 **프로세스 밖으로** 나가는 것이다.

---

## 3. 애너테이션: 코드에 붙이는 메타데이터

### 3.1 왜 필요한가

애너테이션이 없을 때도 "이 코드에 대한 정보"를 적는 방법은 있었다. Javadoc 주석의 `@deprecated` 태그를 보고 컴파일러가 경고를 냈는데, 컴파일러가 **주석을 읽어야** 하는 셈이었다. `Serializable`, `Cloneable`처럼 메서드가 없는 마커 인터페이스로 "이 클래스는 이렇다"를 표시하기도 했다. 마커 인터페이스는 타입이라 검사에 쓸 수 있다는 장점이 있지만, 타입의 상속 관계로 표시하는 것이라 메서드나 필드에는 붙일 수 없고 값을 실을 수도 없다. 프레임워크 설정은 XML 파일에 따로 적어서 클래스 이름 오타를 실행해 봐야 알았고, 이름이 `test`로 시작하는 메서드를 테스트로 보는 명명 관례도 썼다. 방법은 달라도 문제는 같다. 정보가 코드 밖(주석, XML, 이름)에 있어서 컴파일러가 검사할 수 없고, 코드와 따로 놀다 어긋난다.

애너테이션은 그 정보를 선언 바로 옆에 **구조화된 형태**로 붙인다. 애너테이션 자체는 아무 일도 하지 않는다. 읽는 쪽이 있어야 의미가 생기고, 읽는 쪽은 셋이다.

| 읽는 쪽 | 예 | 언제 | 왜 그 시점인가 |
|:--------|:---|:-----|:---------------|
| 컴파일러 | `@Override`, `@SuppressWarnings` | 컴파일 중 검사, 경고 제어 | 소스만 보면 되는 검사라 실행까지 갈 이유가 없다 |
| 애너테이션 프로세서(컴파일러에 끼우는 도구) | MapStruct, Lombok의 `@Getter` | 컴파일 중 코드 생성 | 생성된 코드도 함께 컴파일되어야 하므로 컴파일 안에서 끝낸다 |
| 실행 중인 프레임워크(리플렉션) | JUnit의 `@Test`, JPA의 `@Entity`, 스프링의 `@Autowired` | 실행 중 동작 결정 | 어떤 클래스가 모였는지는 실행 환경이 정해져야 안다 |

### 3.2 표준 애너테이션

```java
class Parent { void method() {} }
class Child extends Parent {
    @Override void method() {}   // OK
    @Override void methd() {}
    // 컴파일 오류: method does not
    //   override or implement a method
    //   from a supertype
}
```

`@Override`는 "재정의할 의도"를 컴파일러에게 알린다. 없어도 재정의는 되지만, 이름이나 매개변수를 잘못 적으면 재정의가 아니라 **새 메서드**가 되어 조용히 넘어간다. 재정의는 이름과 매개변수 목록이 맞아야 하는데, 그 실수를 컴파일러가 잡게 하는 것이 이 애너테이션의 전부다.

`@Deprecated`는 쓰지 말라는 표시다. Java 9부터 언제부터인지(`since`)와 제거될 예정인지(`forRemoval`)를 적을 수 있고, `Thread.stop()`에는 `@Deprecated(since="1.2", forRemoval=true)`가 붙어 있다. `@SuppressWarnings`는 컴파일러 경고를 끈다. 1.4절의 타입 토큰 예처럼 작성자가 안전을 확인한 자리에 범위를 최소로 붙인다.

| 경고 이름 | 뜻 | 왜 경고인가 |
|:----------|:---|:------------|
| `unchecked` | 검사되지 않은 형변환과 호출. 지네릭스 | 소거 때문에 컴파일러가 안전을 확인할 수 없다 |
| `rawtypes` | 원시 타입 사용 | 힙 오염의 통로다(1.4절) |
| `deprecation` | `@Deprecated` 요소 사용 | 쓰지 말라고 표시된 API에 기대고 있다 |
| `removal` | 제거 예정(`forRemoval=true`) 요소 사용 | 이후 버전에서 컴파일이 깨질 수 있다 |

`@FunctionalInterface`는 이 인터페이스의 추상 메서드가 하나로 모여 람다식 하나로 구현할 수 있음을 컴파일러에게 검사받는다. `equals()`처럼 `Object`의 `public` 메서드를 다시 선언한 것은 세지 않는다. 별개의 추상 메서드를 하나 더 추가하면 "multiple non-overriding abstract methods found"로 컴파일이 실패하므로, 람다식이 들어갈 자리를 누군가 실수로 깨는 일을 막는다. `@SafeVarargs`는 1.4절의 지네릭 가변 인자 경고를 작성자 책임으로 끄는 것이다. 가변 인자 생성자와, 재정의될 수 없는 `static`, `final`, `private`(Java 9) 가변 인자 메서드에만 붙일 수 있다. 자손이 안전하지 않은 구현으로 바꿀 수 있으면 보증이 무의미하기 때문이다.

### 3.3 애너테이션의 정체와 메타 애너테이션

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
@interface TestInfo {
    String author() default "unknown";
    String date();   // 없으면 필수
    int version() default 1;
    String[] tags() default {};
}

@TestInfo(author = "홍길동",
          date = "2024-01-15",
          tags = {"service", "api"})
public void testMethod() {}
```

`@interface`로 선언하는 애너테이션은 실제로 `java.lang.annotation.Annotation`을 상속한 **인터페이스**다. 셋째 원리의 뒷반쪽이다. 요소는 매개변수 없는 추상 메서드이고, 기본값이 없는 요소는 붙일 때 반드시 채워야 한다. 실행 중에 `getAnnotation()`으로 받는 객체는 이 인터페이스의 구현 객체이고(OpenJDK는 `java.lang.reflect.Proxy`로 만든 동적 프록시를 쓴다), 요소 메서드를 부르면 붙일 때 적은 값이나 기본값을 돌려준다.

요소 타입은 기본형, `String`, `Class`, 열거형, 다른 애너테이션, 그리고 이들의 1차원 배열로 제한된다. `Integer`나 `List<String>`은 "invalid type for annotation interface element"로 막힌다. 값이 컴파일 시점에 정해져 클래스 파일에 기록되어야 하기 때문이다. 그래서 요소 타입마다 쓸 수 있는 값의 형식도 정해져 있다. 기본형과 `String`은 상수식, `Class`는 `String.class` 같은 클래스 리터럴, 열거형은 상수 이름이다. `null`은 어느 형식에도 해당하지 않아 값이 될 수 없다(`default null`은 "element value must be a constant expression"). 이름이 `value`인 요소 하나만 채울 때는(나머지 요소에는 기본값이 있어야 한다) `@Test("이름")`처럼 요소 이름을 생략할 수 있다.

애너테이션을 정의할 때 붙이는 애너테이션을 메타 애너테이션이라 한다. 둘이 중요하다.

`@Target`은 붙일 수 있는 자리다. `TYPE`(클래스, 인터페이스, 열거형), `FIELD`, `METHOD`, `PARAMETER`, `CONSTRUCTOR`, `LOCAL_VARIABLE`, `ANNOTATION_TYPE`, `PACKAGE`가 있고, Java 8이 `TYPE_PARAMETER`와 `TYPE_USE`를 더해 `List<@NonNull String>`처럼 타입이 쓰이는 자리에도 붙일 수 있게 했다. 모듈(`MODULE`)과 레코드 구성 요소(`RECORD_COMPONENT`)도 있다. `@Target`을 생략하면 모든 선언에 붙일 수 있지만, 타입이 쓰이는 자리에는 붙일 수 없다.

`@Retention`은 애너테이션이 **어디까지 살아남는가**다.

```text
SOURCE   소스에만
  │      @Override
  ▼
CLASS    클래스 파일까지 (기본값)
  │      바이트코드 도구용
  ▼
RUNTIME  실행 중에도
         리플렉션으로 읽힌다
         @Deprecated
```

| 정책 | 남는 곳 | 예 | 왜 |
|:-----|:--------|:---|:---|
| `SOURCE` | 소스에만. 컴파일러가 읽고 버린다 | `@Override`, `@SuppressWarnings` | 컴파일러가 쓰고 나면 더 필요한 곳이 없다 |
| `CLASS` | 클래스 파일까지. 리플렉션으로는 보이지 않는다. **기본값** | 바이트코드 도구용 | 파일을 읽는 도구에는 보이되 실행 중에는 내놓지 않는 절충이다 |
| `RUNTIME` | 클래스 파일에 남고, 실행 중 리플렉션으로도 읽힌다 | `@Deprecated`, `@FunctionalInterface`, 프레임워크 애너테이션 | 프레임워크는 실행 중에 읽어야 동작을 정한다 |

이 표는 클래스, 필드, 메서드 같은 선언에 붙인 경우다. 지역 변수 선언에 붙인 애너테이션은 보존 정책과 상관없이 클래스 파일에 남지 않는다. `@Override`가 실행 중에 남아 있을 이유가 없고, 프레임워크가 읽어야 하는 것은 남아 있어야 한다. 직접 만든 애너테이션에서 가장 흔한 실수가 `@Retention`을 빼먹는 것이다. 기본값이 `CLASS`라서 클래스 파일에는 들어가지만 `isAnnotationPresent()`는 `false`를 돌려주고, 프레임워크는 아무 일도 하지 않는다. 컴파일 오류도 실행 오류도 없다.

나머지 셋은 쓰임이 좁다. `@Documented`는 Javadoc에 포함시킨다. `@Inherited`는 클래스에 붙인 애너테이션을 자손 클래스가 물려받게 하는데, 클래스끼리의 상속에만 적용된다. 메서드에 붙은 것이나 구현한 인터페이스에 붙은 것은 물려받지 않는다. `@Repeatable`(Java 8)은 같은 애너테이션을 여러 번 붙일 수 있게 하는데, 실제로는 컴파일러가 배열을 가진 컨테이너 애너테이션 하나로 감싸므로 컨테이너 타입을 함께 정의해야 한다. 컨테이너의 `value()`는 반복할 애너테이션의 배열이어야 하고, 컨테이너의 보존 기간은 반복할 애너테이션보다 짧으면 안 된다.

```java
@Repeatable(ToDos.class)
@Retention(RetentionPolicy.RUNTIME)
@interface ToDo { String value(); }

@Retention(RetentionPolicy.RUNTIME)
@interface ToDos { ToDo[] value(); }
// 컨테이너

@ToDo("기능 구현")
@ToDo("테스트 작성")
class MyClass {}
// 실제로는 @ToDos({@ToDo("기능 구현"),
//               @ToDo("테스트 작성")})

MyClass.class
    .getAnnotationsByType(ToDo.class);
// ToDo 둘
MyClass.class
    .getAnnotation(ToDo.class);
// null. 컨테이너에 싸여 있다
```

### 3.4 직접 만들고 리플렉션으로 읽기

```text
소스의 @Test
   │ RUNTIME이면 실행 중에도 남는다
   ▼
Class 객체
   │ getDeclaredMethods()
   │ getAnnotation(Test.class)
   ▼
invoke()  ← 애너테이션이 붙은 것만 실행
```

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
@interface Test {
    String value() default "";
}

class TestRunner {
    @Test("첫 번째")
    public void t1() {
        System.out.println("t1 실행");
    }
    @Test
    public void t2() {
        System.out.println("t2 실행");
    }
    public void normal() {
        System.out.println("일반");
    }
}

static void run(Object target)
        throws Exception {
    Method[] ms = target.getClass()
        .getDeclaredMethods();
    for (Method m : ms) {
        Test t =
            m.getAnnotation(Test.class);
        if (t == null) continue;
        System.out.println(
            "실행: " + m.getName()
            + " " + t.value());
        m.invoke(target);
    }
}
run(new TestRunner());
// 실행: t1 첫 번째
// t1 실행
// 실행: t2
// t2 실행
// (메서드 순서는 보장되지 않는다)
```

이 구조가 테스트 프레임워크의 뼈대다. `Class` 객체로 메서드 목록을 얻고, 애너테이션이 붙은 것만 골라 부른다. `getDeclaredMethods()`가 돌려주는 순서는 명세가 정하지 않으므로 실행 순서에 기대면 안 된다. JPA가 `@Entity`와 `@Id`를 보고 테이블 매핑을 만드는 것도, 스프링이 `@Component`가 붙은 클래스를 찾아 빈으로 등록하는 것도 같은 생각이다. 프레임워크가 "설정 없이" 동작하는 것처럼 보이는 이유는 설정이 없어서가 아니라 설정이 코드 옆에 애너테이션으로 붙어 있고, 프레임워크가 시작할 때 그것을 읽기 때문이다.

리플렉션은 공짜가 아니다. 메서드 목록을 복사해 받고, 접근 검사를 거쳐 간접적으로 호출하므로 일반 호출보다 비용이 든다. 그래서 프레임워크는 대개 시작할 때 한 번 읽어 결과를 캐시해 둔다. 아예 컴파일 시점에 처리하는 쪽이 애너테이션 프로세서다. MapStruct는 컴파일 중에 매퍼 구현 클래스를 새 소스 파일로 만든다. Lombok의 `@Getter`는 이미 있는 클래스에 getter를 넣는데, 표준 프로세서 API는 새 파일을 만드는 것만 허락하므로 컴파일러 내부 API를 건드려 이 일을 한다. 어느 쪽이든 실행 중에는 애너테이션이 필요 없어서 Lombok의 `@Getter`는 `SOURCE`다.

---

## 4. 실전 예제

### 4.1 지네릭 유틸리티

```java
class GenericUtils {
    static <T> T orElse(T v, T def) {
        return v != null ? v : def;
    }

    static <T> List<T> filter(
            List<T> list,
            Predicate<? super T> test) {
        List<T> out = new ArrayList<>();
        for (T item : list) {
            if (test.test(item)) {
                out.add(item);
            }
        }
        return out;
    }
}

GenericUtils.orElse(null, "기본값");
// "기본값"
GenericUtils.filter(List.of(1, 2, 3, 4),
                    n -> n % 2 == 0);
// [2, 4]

Predicate<Object> notNull =
    Objects::nonNull;
List<String> ss =
    Arrays.asList("a", null, "b");
GenericUtils.filter(ss, notNull);
// [a, b]. super 덕분
```

`filter`의 `Predicate<? super T>`가 PECS의 Consumer다. `T`를 받아 소비하는 자리이므로 `Predicate<Object>`처럼 더 넓은 것을 넘겨도 된다. Producer 쪽 예는 1.5절의 `sum`이다.

### 4.2 열거형으로 상태 관리

2.4절의 두 번째 `OrderStatus`, 즉 `switch` 식으로 전이를 판정하는 열거형에 설명과 최종 상태 판정을 더한다. `canGoTo()`는 그대로 두고 지면에서만 생략한다.

```java
enum OrderStatus {
    PENDING("주문 접수"),
    CONFIRMED("주문 확인"),
    SHIPPED("배송 중"),
    DELIVERED("배송 완료"),
    CANCELLED("주문 취소");

    private final String desc;
    OrderStatus(String desc) {
        this.desc = desc;
    }
    public String getDesc() {
        return desc;
    }

    public boolean isFinal() {
        return this == DELIVERED
            || this == CANCELLED;
    }

    // canGoTo()는 2.4절의
    // switch 식 버전 그대로(생략)
}

OrderStatus s = OrderStatus.SHIPPED;
s.getDesc();   // 배송 중
s.isFinal();   // false
s.canGoTo(OrderStatus.CANCELLED);
// false. 배송 중엔 취소 불가
```

상태의 이름, 설명, 전이 규칙이 한 타입 안에 있고, 잘못된 상태는 컴파일 오류이며, 상태를 추가하면 `switch` 식이 빠진 자리를 알려 준다. 이 장의 첫째 원리 그대로다.

---

## 핵심 정리

| 항목 | 핵심 | 왜 |
|:-----|:-----|:---|
| 세 기능의 공통점 | 아는 것을 코드에 적고 컴파일러가 검사 | 실행 시점 오류를 컴파일 시점으로 |
| 지네릭스 | 타입을 매개변수로 | 형변환과 그 실수를 컴파일러에게 넘긴다 |
| 타입 소거 | JVM은 지네릭스를 모른다 | 기존 클래스 파일, 라이브러리, JVM과의 호환 |
| 컴파일러의 일 | 검사, 소거, 형변환 삽입. 필요하면 브리지 메서드 | 실행되는 코드는 지네릭스 이전과 같은 모양이다 |
| 제약들 | `List<int>`, `new T[]`, `T.class`, `static T` 불가 | 대부분 지워진 뒤에 말이 되지 않는다. `static`은 타입 인자와 무관하게 하나뿐이다 |
| 원시 타입 | 힙 오염. 꺼내는 자리에서 예외 | 넣는 자리에는 검사할 정보가 없다 |
| 타입 토큰 | `Class<T>`를 인자로 | 지워진 요소 타입을 실행 시점까지 들고 간다 |
| 불공변 | `List<Integer>`는 `List<Number>`가 아니다 | 배열과 달리 실행 중 검사가 불가능하다 |
| 와일드카드 | `? extends`는 읽기, `? super`는 쓰기 | 무엇이 들었는지 모르는 채로 안전한 연산만 |
| `List<?>` | 요소 타입을 모르는 리스트. 원시 타입 대신 쓴다 | 검사를 끄지 않는다 |
| PECS | Producer extends, Consumer super | 꺼내면 상한, 넣으면 하한 |
| `Comparable<? super T>` | `T`가 정해진 자리에서 조상의 `compareTo`를 쓴다 | 자손은 `Comparable<자손>`이 아니다 |
| 열거형 | `Enum`의 자손 클래스, 상수는 인스턴스 | 타입 안전, 이름, 인라이닝 없음 |
| `==` 비교 | 안전하다 | 생성자, 리플렉션, `clone()`, 직렬화 모두 인스턴스를 늘리지 못한다 |
| `ordinal()` | 저장·전송에 쓰지 않는다 | 상수를 끼워 넣으면 뒤가 밀린다. `name()`을 쓴다 |
| `EnumSet` / `EnumMap` | 비트 벡터 / 배열 | 상수 개수와 순번이 정해져 있다 |
| 상수별 몸체 | 익명 자손 클래스 | `switch` 대신 다형성. 몸체를 빠뜨리면 컴파일 오류 |
| 애너테이션 | 선언 옆의 구조화된 메타데이터 | 주석, XML, 명명 관례는 컴파일러가 검사 못 한다 |
| 애너테이션의 정체 | `Annotation`을 상속한 인터페이스. OpenJDK에서 실행 중 객체는 동적 프록시 | 요소 값은 컴파일 시점에 정해지는 형식만 쓸 수 있다 |
| 읽는 쪽 셋 | 컴파일러, 프로세서, 리플렉션 | 애너테이션 자체는 아무 일도 하지 않는다 |
| `@Retention` | 기본 `CLASS`. 프레임워크용은 `RUNTIME` | 빼먹으면 조용히 무시된다 |
| `@Override` | 재정의 의도를 검사 | 시그니처 오타는 새 메서드가 되어 조용히 넘어간다 |
| 리플렉션 처리 | `getDeclaredMethods` → `getAnnotation` → `invoke` | 테스트 프레임워크의 뼈대. 순서는 보장되지 않는다 |

{{< callout type="info" >}}
**용어 정리**
- **타입 매개변수 / 타입 인자**: `Box<T>`의 `T` / `Box<String>`의 `String`. 자리와 그 자리를 채운 것
- **지네릭 타입 호출**: 타입 인자를 채워 `Box<String>`처럼 쓰는 것
- **상한**: `<T extends Fruit>`. 타입 인자가 될 수 있는 범위의 위쪽 경계. 인터페이스도 `extends`로 쓴다
- **원시 타입(raw type)**: 타입 인자를 뺀 `List`. 지네릭스 이전 코드와의 호환용
- **타입 소거**: 컴파일러가 타입 매개변수를 상한으로 바꿔 지우고 형변환을 끼워 넣는 것
- **브리지 메서드**: 소거 뒤에도 인터페이스 약속을 지키려고 컴파일러가 만드는 `compareTo(Object)` 같은 메서드
- **힙 오염**: 매개변수화된 타입의 변수가 그 타입이 아닌 객체를 가리키는 상태. 원시 타입과 지네릭 가변 인자가 통로
- **타입 토큰**: 타입을 실행 시점까지 들고 가는 `Class<T>` 인자
- **공변 / 불공변**: `String[]`을 `Object[]`로 볼 수 있다 / `List<String>`은 `List<Object>`가 아니다
- **와일드카드**: `?`. 타입 인자를 모른 채 "어떤 타입 하나"를 뜻한다. `CAP#1`은 컴파일러가 그것에 붙인 이름
- **PECS**: Producer extends, Consumer super. 꺼내는 쪽은 `? extends T`, 넣는 쪽은 `? super T`
- **타입 안전 열거 패턴**: `private` 생성자와 `public static final` 인스턴스로 상수를 만드는 방법. `enum`의 전신
- **순번(ordinal)**: 상수의 선언 순서 번호. 실행 중 계산에는 써도 저장과 전송에는 쓰지 않는다
- **`EnumSet` / `EnumMap`**: 순번을 비트와 배열 인덱스로 쓰는 열거형 전용 컬렉션
- **메타 애너테이션**: 애너테이션을 정의할 때 붙이는 애너테이션. `@Target`, `@Retention`, `@Repeatable`
- **보존 정책(`@Retention`)**: 애너테이션이 소스에서만 쓰이는지, 클래스 파일에 남는지, 실행 중에도 읽히는지
- **애너테이션 프로세서**: 컴파일 중에 애너테이션을 읽어 코드를 만드는 도구. MapStruct, Lombok
- **리플렉션**: 실행 중에 `Class` 객체로 메서드와 애너테이션을 조사하고 호출하는 것
- **동적 프록시**: 실행 중에 만들어지는 인터페이스 구현 객체. OpenJDK에서 `getAnnotation()`이 돌려주는 것이 이것이다
- **마커 인터페이스**: `Serializable`처럼 메서드 없이 표시만 하는 인터페이스. 애너테이션 이전의 방법
{{< /callout >}}
