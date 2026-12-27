---
title: "20. 스프링 애너테이션 기능"
description: "코드에 붙인 표시로 빈을 등록하고, 잇고, 요청을 받는 방법. 표시와 읽는 부품의 구별, 타입으로 찾는 주입, 글자가 값이 되는 때"
summary: "애노테이션을 읽는 부품을 손으로 만들어 보기, @ComponentScan과 스테레오타입, @Autowired가 고르는 차례, @RequestParam과 @ModelAttribute"
date: 2026-03-17
weight: 20
aliases:
  - /education/java/web-programming/21-spring-annotations/
---

스프링으로 웹 애플리케이션을 만들면 클래스와 메서드와 매개변수에 `@`로 시작하는 말이 붙는다. 그것만 붙이면 객체가 만들어지고, 이어지고, 요청의 값이 들어온다. 그러나 애노테이션은 아무 일도 하지 않는다. 일은 그것을 읽는 부품이 한다. 이 장은 읽는 부품을 작게 만들어 본 다음, 스프링의 부품이 어떤 표시를 읽어 무엇을 하는지 본다. 자바 예의 클래스는 `com.example` 패키지에 둔다. `package`와 `import`는 줄인다. 원리는 셋이다.

첫째, **애노테이션은 표시이고, 일은 읽는 부품이 한다.** 읽는 부품이 없거나 그 부품이 보지 않는 자리라면, 컴파일은 되는데 바라던 일이 일어나지 않는다.

둘째, **넣을 빈은 타입으로 찾고, 여럿이면 표시와 이름으로 가른다.** 하나로 좁히지 못하면 그 빈을 만들 수 없다.

셋째, **요청의 글자는 메서드를 부르기 전에 값이 된다.** 메서드는 받을 것의 모양을 매개변수로 말할 뿐이다.

---

## 1. 표시를 읽는 부품 만들기

매개변수에 붙일 표시를 하나 만든다. 요청에서 어떤 이름의 값을 받고 싶은지를 적는다.

```java
@Target(ElementType.PARAMETER)
@Retention(RetentionPolicy.RUNTIME)
@interface Param {
  String value();
}

class OrderDesk {
  String place(
      @Param("item") String item,
      @Param("count") int count) {
    return item + " " + count;
  }
}
```

`@Retention(RUNTIME)`은 이 표시를 실행할 때도 읽을 수 있게 남기라는 뜻이다. `@Target`은 붙일 수 있는 자리를 정한다. 다른 자리에 붙이면 컴파일되지 않는다. `OrderDesk`를 직접 부르면 `@Param`은 있으나 마나다. 다음 부품이 읽어야 뜻이 생긴다.

```java
class MiniBinder {
  static Object call(Object target,
      Method method,
      Map<String, String> form)
      throws
        ReflectiveOperationException {
    Parameter[] params =
      method.getParameters();
    Object[] args =
      new Object[params.length];
    for (int i = 0;
        i < params.length; i++) {
      Param mark = params[i]
        .getAnnotation(Param.class);
      String text =
        form.get(mark.value());
      args[i] =
        params[i].getType() == int.class
          ? Integer.valueOf(text)
          : text;
    }
    return method.invoke(
      target, args);
  }
}
```

`form`은 요청에서 온 이름과 글자다. `call`은 매개변수마다 표시를 읽어 이름을 알아내고, 타입을 보고 글자를 값으로 바꾼 다음, 메서드를 부른다. `count`에 `x`가 오면 `Integer.valueOf`에서 예외가 나고 `place`는 불리지 않는다. 첫째와 셋째 원리가 이 스무 줄 남짓에 다 들어 있다.

스프링에는 이렇게 표시를 읽는 부품이 여럿 있고, 저마다 보는 자리와 때가 다르다.

| 부품이 하는 일 | 읽는 표시 | 일하는 때 | 왜 |
|:----|:----|:----|:---|
| 클래스를 찾아 등록하기 | `@Component`와 그것을 품은 표시 | 컨테이너가 시작할 때 | 무엇을 만들지부터 알아야 한다 |
| 빈을 이어 주기 | `@Autowired`, `@Qualifier` | 빈을 만들 때 | 넣을 객체가 그때 필요하다 |
| 요청을 메서드에 잇기 | `@Controller`, `@RequestMapping` | 컨테이너가 시작할 때 모아 두고, 요청마다 견준다 | 요청이 올 때마다 클래스를 뒤지지 않는다 |
| 매개변수 채우기 | `@RequestParam`, `@ModelAttribute` | 요청마다 | 값은 요청에 들어 있다 |

---

## 2. 표시로 빈 등록하기

주문을 적어 두는 저장소와, 그것을 쓰는 서비스다.

```java
interface OrderStore {
  void add(String order);

  List<String> all();
}

@Repository
class MemoryOrderStore
    implements OrderStore {
  private final List<String> orders =
    new CopyOnWriteArrayList<>();

  public void add(String order) {
    orders.add(order);
  }

  public List<String> all() {
    return List.copyOf(orders);
  }
}

@Service
class OrderService {
  private final OrderStore store;

  OrderService(OrderStore store) {
    this.store = store;
  }

  void place(String item, int count) {
    store.add(item + " " + count);
  }

  List<String> recent(int limit) {
    List<String> all = store.all();
    int size = all.size();
    int from = Math.max(0,
      size - Math.max(0, limit));
    return all.subList(from, size);
  }
}
```

이 클래스들을 찾아 등록하라고 시키는 것은 설정이다.

```java
@Configuration
@ComponentScan
@EnableWebMvc
class WebConfig
    implements WebMvcConfigurer {
  @Override
  public void configureViewResolvers(
      ViewResolverRegistry registry) {
    registry.jsp(
      "/WEB-INF/views/", ".jsp");
  }
}
```

`@Configuration`은 설정을 담은 클래스라는 표시다. `@EnableWebMvc`는 요청을 메서드에 잇고 매개변수를 채우는 부품들을 등록하고, 이 클래스에 적은 뷰의 설정을 거기에 더한다. `@ComponentScan`은 이 설정 클래스가 있는 패키지와 그 아래에서 클래스를 찾는다. 다른 패키지에 둔 클래스는 표시가 붙어 있어도 찾지 않는다. 첫째 원리에서 말한, 보지 않는 자리다. 찾은 클래스는 바로 객체가 되지 않는다. 어떤 클래스로 만들지를 적은 빈 정의로 먼저 등록되고, 객체는 그것을 보고 만든다. 따로 정하지 않으면 빈 하나에 객체 하나를 만들어 여러 요청이 함께 쓴다. `MemoryOrderStore`가 여러 스레드가 함께 써도 되는 목록을 쓴 까닭이다. 찾을 패키지는 `basePackages`로 따로 정할 수 있다. XML 설정에서는 `<context:component-scan>`이 같은 일을 시킨다.

찾는 것은 `@Component`가 붙은 클래스다. 그런데 위의 예에는 `@Component`가 없다. `@Service`의 정의에 `@Component`가 붙어 있고, 스프링의 부품은 애노테이션에 붙은 애노테이션까지 따라가며 찾기 때문이다. `@Component`와 그것을 품은 `@Service`처럼 클래스의 역할을 나타내는 표시를 스테레오타입이라 부른다.

| 표시 | 등록 말고 더 읽는 부품 | 왜 |
|:----|:----|:---|
| `@Component` | 없다 | 빈이라는 것만 말한다. 역할을 더 좁히지 않는다 |
| `@Service` | 없다 | 업무를 맡는다는 역할을 사람에게 알린다 |
| `@Repository` | 저장 기술의 예외를 스프링의 예외로 바꾸는 부품. 등록되어 있을 때 읽는다 | 자료에 다가가는 자리라는 것을 알아야 끼울 수 있다 |
| `@Controller` | 요청을 메서드에 잇는 부품 | 이 표시가 있는 빈에서만 `@RequestMapping`을 찾는다 |
| `@Configuration` | 설정 클래스를 감싸는 부품. 따로 정하지 않으면 `@Bean` 메서드끼리 불러도 컨테이너에서 빈을 받아 쓰게 한다 | 빈을 만드는 방법을 적은 클래스다. `@Bean` 메서드는 `@Component` 클래스에 두어도 읽는다 |

`@Controller`를 `@Component`로 바꿔 적으면 빈은 등록되는데 요청이 오지 않는다. 등록하는 부품은 읽었고, 요청을 잇는 부품은 지나친 것이다.

빈의 이름은 클래스 이름의 첫 글자를 소문자로 바꾼 것이다. `OrderService`는 `orderService`가 된다. 앞의 두 글자가 모두 대문자면 그대로 둔다. 다른 이름을 쓰려면 `@Service("orders")`처럼 적는다. 패키지가 다른 두 클래스의 이름이 같으면 빈의 이름도 같아져, 스캔하다가 충돌해 시작하지 못한다. 한쪽에 다른 이름을 적으면 된다.

{{< callout type="info" >}}
표시는 내가 고칠 수 있는 클래스에만 붙일 수 있다. 남이 만든 클래스나, 만드는 과정에 코드가 필요한 객체는 설정 클래스의 `@Bean` 메서드로 등록한다. 두 방법으로 등록한 빈은 한 컨테이너에서 똑같이 다뤄진다.
{{< /callout >}}

---

## 3. 표시로 잇기

`OrderService`의 생성자는 `OrderStore`를 받는다. 생성자가 하나뿐이면 스프링은 표시가 없어도 그 생성자를 부르고, 매개변수마다 맞는 빈을 넣는다. 이 장의 예와 같은 일반 클래스에 생성자가 여럿이면 쓸 것 하나에 `@Autowired`를 붙인다. 어디에도 붙이지 않으면 인자 없는 생성자를 부르고, 그것도 없으면 만들지 못한다.

둘째 원리다. 넣을 빈은 매개변수의 타입으로 찾는다. `OrderStore`를 구현한 빈이 하나면 그것이 들어간다. 받는 쪽에 `@Qualifier`가 있으면 그 조건까지 맞아야 후보가 된다. 타입이 맞는 빈이 하나뿐이어도 그렇다. 그러고도 여럿이면 다음 표시와 이름으로 가른다.

| 차례 | 보는 것 | 적는 자리 | 왜 |
|:----|:----|:----|:---|
| 1 | 타입 | 매개변수나 필드 | 타입이 맞지 않으면 넣을 수 없다 |
| 2 | `@Qualifier`의 말 | 받는 쪽 | 받는 쪽이 조건을 말했다. 맞지 않는 것은 뺀다 |
| 3 | `@Primary` | 빈 쪽 | 따로 짚지 않으면 이것을 쓰라는 뜻이다 |
| 4 | 매개변수나 필드의 이름 | 받는 쪽 | 빈의 이름과 같으면 그것으로 본다 |

`@Qualifier`에 적은 말은 빈에 붙인 `@Qualifier`의 말과 견준다. 빈의 이름과 같아도 맞는 것으로 본다. 그래서 `@Qualifier`에 맞는 빈이 하나면, 맞지 않는 다른 빈에 `@Primary`가 붙어 있어도 맞는 쪽이 들어간다. 넷째 차례에서 매개변수의 이름을 쓰려면, 컴파일할 때 그 이름을 클래스 파일에 남겨야 한다. 필드의 이름은 따로 남기지 않아도 있다.

끝까지 하나로 좁히지 못했거나 맞는 빈이 없으면 받는 빈을 만들지 못한다. 이 장의 빈들처럼 컨테이너가 시작할 때 만드는 빈이라면 컨테이너도 시작하지 못한다. 요청을 받다가 아니라 시작할 때 알게 된다는 뜻이다. 다음 표도 그런 빈일 때다. 없어도 되거나 여럿을 다 받고 싶으면 매개변수의 타입으로 말한다.

| 받는 타입 | 맞는 빈이 없을 때 | 여럿일 때 | 왜 |
|:----|:----|:----|:---|
| `OrderStore` | 시작하지 못한다 | 하나로 좁히지 못하면 시작하지 못한다 | 꼭 하나가 있어야 한다는 뜻이다 |
| `Optional<OrderStore>` | 빈 `Optional`이 들어온다 | 위와 같다 | 없을 수 있다고 말했다 |
| `List<OrderStore>` | 후보인 생성자가 하나면 빈 목록이 들어온다. 필드라면 시작하지 못한다 | 모두 담아 준다 | 여럿을 받겠다고 말했다 |
| `Map<String, OrderStore>` | 위와 같이 빈 `Map`이거나 시작하지 못한다 | 빈의 이름을 키로 모두 담아 준다 | 이름으로 골라 쓰려는 것이다 |

필드에 바로 붙이는 방법도 있다.

| 견줄 것 | 생성자로 받기 | 필드에 `@Autowired` | 왜 |
|:----|:----|:----|:---|
| 넣는 때 | 객체를 만들면서 | 객체를 만든 뒤에 | 필드는 객체가 있어야 채운다 |
| 생성자 안에서 쓰기 | 쓸 수 있다 | 들어오기 전이다 | 생성자가 끝난 다음에 채운다 |
| `new`로 직접 만들 때 | 빠뜨리면 컴파일되지 않는다 | 컴파일은 되고, 부를 때 `null`을 만난다 | 필요하다는 사실이 생성자에 드러나지 않는다 |
| `final` | 붙일 수 있다 | 붙이지 않는다 | 생성자가 끝난 다음에 값이 바뀌는 필드다 |

{{< callout type="warning" >}}
`@Autowired`도 읽는 부품을 거쳐야 듣는다. 필드에 `@Autowired`를 붙인 클래스를 `new`로 만들어 그대로 쓰면 그 부품을 거치지 않아 아무도 채우지 않는다. `static` 필드에 붙인 것도 채우지 않는다. 따로 넣어 둔 값이 없으면 둘 다 오류 없이 `null`로 남는다.
{{< /callout >}}

---

## 4. 표시로 요청 잇기

컨트롤러는 요청을 메서드에 잇는다. 주문 목록, 주문을 적는 화면, 주문을 받는 일을 메서드 셋이 맡는다.

```java
@Controller
@RequestMapping("/orders")
class OrderController {
  private final OrderService service;

  OrderController(
      OrderService service) {
    this.service = service;
  }

  @GetMapping
  String list(
      @RequestParam(name = "limit",
        defaultValue = "10")
      int limit, Model model) {
    model.addAttribute("orders",
      service.recent(limit));
    return "orders";
  }

  @GetMapping("/new")
  String form(
      @ModelAttribute("form")
      OrderForm form) {
    return "form";
  }

  @PostMapping
  String place(
      @ModelAttribute("form")
      OrderForm form,
      BindingResult result) {
    if (result.hasErrors()) {
      return "form";
    }
    service.place(form.getItem(),
      form.getCount());
    return "redirect:/orders";
  }
}
```

클래스에 붙인 `/orders`는 메서드에 붙인 주소의 앞에 붙는다. 그래서 `form`은 `/orders/new`를 맡는다. `@GetMapping`은 `@RequestMapping(method = GET)`을 품은 표시다. `@Service`가 `@Component`를 품은 것과 같은 방법이다. `@RequestMapping`에 HTTP 메서드를 적지 않으면 그것으로는 요청을 가리지 않는다. 조회만 하려던 주소가 `DELETE`에도 답하게 된다.

주소 말고도 요청의 여러 가지를 조건으로 적을 수 있다. 주소와 다른 조건은 모두 맞는데 하나만 어긋났고 대신 맡을 메서드도 없으면, 어긋난 조건에 따라 답이 달라진다.

| 조건 | 적는 법 | 맞지 않을 때 | 왜 |
|:----|:----|:----|:---|
| HTTP 메서드 | `@PostMapping` | 405 | 그 주소에서 쓸 수 없는 메서드다 |
| 매개변수가 있는지 | `params = "limit"` | 400 | 있어야 할 것이 빠진 요청이다 |
| 보낸 몸의 형식 | `consumes = "application/json"` | 415 | 이 주소에서 받기로 한 형식이 아니다 |
| 받고 싶은 형식 | `produces = "application/json"` | 406 | 요청이 받겠다는 형식으로 답할 수 없다 |

---

## 5. 값 하나 받기

`@RequestParam`은 요청 매개변수 하나를 메서드의 매개변수에 넣는다. 주소의 `?` 뒤에 온 것도, 폼으로 보낸 것도 같은 방법으로 읽는다. 셋째 원리에 따라 글자를 값으로 바꾸는 일은 메서드를 부르기 전에 끝난다. 문제는 값이 빠졌거나, 비었거나, 바꿀 수 없을 때다. 빠진 것과 빈 것은 다르다. `?q=`는 `q`가 있고 값이 빈 글자다.

| 매개변수 | `q`가 없다 | `q=` | `q=x` | 왜 |
|:----|:----|:----|:----|:---|
| `@RequestParam("q") String` | 400 | 빈 문자열 | `x` | 있어야 한다고 말했지, 비면 안 된다고 하지는 않았다 |
| `@RequestParam("q") int` | 400 | 400 | 400 | 빈 글자도 `x`도 수가 아니다 |
| `required = false`인 `Integer` | `null` | `null` | 400 | 빈 글자는 값이 없는 것으로 바꾼다. `x`는 잘못 적은 것이다 |
| `required = false`인 `int` | 500 | 400 | 400 | 없어도 된다고 했는데 `int`에는 `null`을 담을 수 없다. 요청이 아니라 코드의 잘못이다 |
| `defaultValue = "1"`인 `int` | 1 | 1 | 400 | 없거나 비었을 때 쓰고, 잘못 적은 것까지 덮지는 않는다 |

`defaultValue`를 적으면 `required`를 적지 않아도 없어도 되는 값이 된다. `list`의 `limit`이 그렇다. 없을 때 할 일이 정해져 있으면 기본값을, 없다는 것 자체가 뜻이 있으면 `required = false`인 `Integer`나 `Optional<Integer>`를 쓴다.

같은 이름의 값이 여럿 오면 `@RequestParam("no") List<Integer>`로 받는다. `?no=1&no=2`도, `?no=1,2`도 둘로 나뉜다. 여럿을 `String`으로 받으면 쉼표로 이은 글자 하나가 된다.

표시를 붙이지 않은 매개변수도 채워진다. `String`이나 수처럼 단순한 타입이면 `required = false`인 `@RequestParam`으로, 그 밖의 타입이면 다음 절의 `@ModelAttribute`로 본다. `Model`이나 `HttpServletRequest`처럼 스프링이 알아보는 타입은 그것을 넣는다. `List<Integer>`는 단순한 타입이 아니라서 `@RequestParam`을 생략하면 안 된다. `@RequestParam`을 붙이고 이름만 생략할 수도 있다. 단순한 타입에서 표시를 생략했거나 `@RequestParam`에 이름을 적지 않았으면, 자바의 매개변수 이름으로 요청 매개변수를 찾는다. 컴파일할 때 그 이름을 클래스 파일에 남기지 않았다면 요청을 처리하다가 예외가 난다.

---

## 6. 여러 값을 객체로 모아 받기

폼에 적은 칸이 여럿이면 하나씩 받는 대신 객체에 모은다. `form.jsp`에는 이름이 `item`과 `count`인 칸이 있다고 하자. 화면의 표현 언어가 게터를 부르므로 클래스도 게터도 `public`으로 둔다.

```java
public class OrderForm {
  private String item;
  private int count = 1;

  public String getItem() {
    return item;
  }

  public void setItem(String item) {
    this.item = item;
  }

  public int getCount() {
    return count;
  }

  public void setCount(int count) {
    this.count = count;
  }
}
```

`@ModelAttribute`가 붙은 매개변수를 채우는 차례는 이렇다.

| 차례 | 하는 일 | 왜 |
|:----|:----|:---|
| 마련하기 | 모델에 `form`이라는 객체가 이미 있으면 그것을 쓴다. 이 예에는 없으므로 인자 없는 생성자로 `OrderForm`을 만든다 | 담을 객체가 있어야 한다 |
| 맞추기 | 요청 매개변수의 이름과 같은 속성의 세터를 찾는다 | 칸의 이름이 곧 속성의 이름이다 |
| 바꾸기 | 글자를 속성의 타입으로 바꿔 넣는다. 안 되면 오류로 적어 둔다 | 한 칸이 틀렸다고 다른 칸까지 버리지 않는다 |
| 담기 | 객체를 `form`이라는 이름으로 모델에 넣는다 | 화면이 `${form.item}`으로 꺼낸다 |

이렇게 세터로 채우면 요청에 없는 속성은 건드리지 않아 `count`는 1로 남는다. 객체에 없는 이름은 넘어간다. 그래서 칸의 이름을 잘못 적어도 오류가 나지 않고, 속성이 처음 값으로 남을 뿐이다. 생성자의 매개변수에 이름을 맞춰 넣을 수도 있다. 레코드가 그렇다. 그때 요청에 없는 값은 `null`이 되고, `int`처럼 `null`을 담을 수 없는 것은 오류로 적힌다.

적어 둔 오류를 어떻게 할지는 `BindingResult`가 있는지에 달렸다.

| 받는 모양 | `count=x`가 오면 | 왜 |
|:----|:----|:---|
| `OrderForm`만 | 400으로 답하고 메서드를 부르지 않는다 | 오류를 받을 자리가 없다 |
| `OrderForm` 바로 뒤에 `BindingResult` | 메서드를 부르고 오류를 건넨다 | 메서드가 맡겠다고 말했다 |

`place`는 오류가 있으면 `form`이라는 화면을 다시 그린다. 모델에는 방금 채운 객체가 들어 있어, 화면이 `${form.item}`을 칸에 넣으면 맞게 적은 상품은 다시 나온다. `count`에는 바꾸지 못한 글자 대신 처음 값 1이 들어 있다. 사용자가 적었던 `x`는 `BindingResult`가 가지고 있다. 두 매개변수 사이에 다른 것을 끼우면 짝을 알아보지 못해 첫 줄과 같아진다.

여기서 살피는 것은 글자를 값으로 바꿀 수 있는지뿐이다. 수량이 0보다 큰지, 상품의 이름이 비지 않았는지는 보지 않는다. 그것은 규칙이라서 따로 살펴야 한다. 규칙을 애노테이션으로 적고 `@Valid`를 붙이는 방법이 있는데, 이것도 검사하는 부품이 있어야 듣는다.

{{< callout type="warning" >}}
`@ModelAttribute`는 화면에 없는 칸도 채운다. 요청은 브라우저의 폼을 거치지 않고도 보낼 수 있기 때문이다. 회원을 나타내는 객체에 `setAdmin`이 있고 그 객체로 바로 받으면, 누구나 `admin=true`를 덧붙일 수 있다. 사용자가 적어도 되는 것만 담은 `OrderForm` 같은 클래스를 따로 두면 채울 자리 자체가 없다.
{{< /callout >}}

---

## 7. 화면에 넘기기

`list`의 `Model`은 요청에서 온 것이 아니다. 스프링이 요청마다 마련하는, 화면에 넘길 이름과 값의 묶음이다. 여기에 담은 것은 뷰가 그릴 때 쓴다. 담는 방법이 셋이다.

| 방법 | 모델에 담기는 이름 | 맞는 일 | 왜 |
|:----|:----|:----|:---|
| `model.addAttribute("orders", ...)` | 적은 이름 | 화면에 보일 값 | 뷰 이름은 반환값으로 따로 말한다 |
| 매개변수의 `@ModelAttribute("form")` | 적은 이름 | 받은 값을 다시 보일 때 | 채운 객체를 스프링이 담아 둔다 |
| 요청을 맡지 않는 메서드에 붙인 `@ModelAttribute("items")` | 적은 이름 | 여러 화면이 함께 쓰는 값 | 그 컨트롤러의 요청 메서드보다 먼저 불려, 돌려준 값이 담긴다 |

`@ModelAttribute`의 이름을 적지 않으면 타입에서 만든다. `OrderForm`이면 `orderForm`이다. 매개변수의 이름이 아니다. 화면이 `${form.item}`을 찾는데 표시에 이름을 적지 않으면 빈 칸이 나온다.

`ModelAndView`를 돌려주면 모델과 뷰 이름을 한 객체로 말할 수 있다. 문자열을 돌려주는 것과 결과는 같다. `place`처럼 `redirect:`를 돌려주면 이 모델은 다음 화면으로 가지 않는다. 브라우저가 새 요청을 보내고, 모델도 새로 마련된다. 다음 요청에 넘길 것이 있으면 매개변수로 `RedirectAttributes`를 받아 따로 담는다.

---

## 8. 요청 하나를 따라가기

컨테이너가 시작하고, 브라우저가 `POST /orders`로 `item=pen&count=x`를 보낸다. 앞의 셋은 시작할 때 한 번 하고, 뒤의 넷은 요청마다 한다. 시작할 때의 일은 역할별로 나눠 적은 것이다.

| 차례 | 하는 일 | 왜 |
|:--|:-------|:---|
| 찾기 | `com.example`에서 표시가 붙은 클래스를 찾아 등록한다 | `WebConfig`에 `@ComponentScan`이 있다 |
| 잇기 | `OrderController`의 생성자에 `OrderService`를, 그 생성자에 `MemoryOrderStore`를 넣는다 | 타입이 맞는 빈이 하나씩이다 |
| 모으기 | `@Controller`가 붙은 빈에서 주소와 메서드의 짝을 모은다 | 요청이 오면 이 짝에서 고른다 |
| 고르기 | `/orders`이고 `POST`인 `place`를 고른다 | `list`의 `@GetMapping`은 `POST`와 맞지 않는다 |
| 채우기 | `OrderForm`을 만들어 `item`에 `pen`을 넣고, `count`는 바꾸지 못해 오류로 적는다 | `x`는 `int`가 아니다 |
| 부르기 | 오류가 담긴 `BindingResult`와 함께 `place`를 부른다 | 바로 뒤에 받을 자리가 있다 |
| 답하기 | `form` 화면을 다시 그린다 | 모델의 `form`에 `pen`이 들어 있다 |

`count=2`였다면 `place`가 주문을 적고 `/orders`로 리다이렉트한다. `OrderForm` 뒤에 `BindingResult`가 없었다면 채우기에서 400이 되고, `place`는 불리지 않는다.

클래스들은 표시만 달고 있었고 일은 저마다의 부품이 했으며(첫째 원리), 이을 상대는 타입으로 찾았고(둘째 원리), `pen`과 `x`라는 글자는 `place`가 불리기 전에 값이 되거나 오류가 되었다(셋째 원리).

## 핵심 정리

| 개념 | 핵심 | 왜 |
|:-----|:-----|:---|
| 애노테이션 | 코드에 붙인 표시. 스스로는 아무 일도 하지 않는다 | 읽는 부품이 없으면 바라던 일이 일어나지 않는다 |
| `@ComponentScan` | 정한 패키지와 그 아래에서 표시가 붙은 클래스를 찾아 등록한다 | 클래스마다 설정을 적지 않는다 |
| 스테레오타입 | `@Component`와, 그것을 품고 역할을 더한 표시 | 역할을 보고 다른 부품이 일을 더할 수 있다 |
| 주입 | 타입으로 찾고, `@Qualifier`와 `@Primary`와 이름으로 가른다 | 하나로 정해지지 않으면 그 빈을 만들지 못한다 |
| `@RequestMapping` | 요청의 조건을 메서드에 적는다 | HTTP 메서드를 적지 않으면 그것으로 가리지 않는다 |
| `@RequestParam` | 요청 매개변수 하나를 값으로 바꿔 넣는다 | 없는 것과 빈 것과 틀린 것이 저마다 다르다 |
| `@ModelAttribute` | 요청 매개변수를 객체의 속성에 모아 넣고 모델에 담는다 | 세터가 있는 것은 화면에 없어도 채워진다 |
| `BindingResult` | 바꾸지 못한 것을 적어 메서드에 건넨다 | 오류가 났는데 받을 자리가 없으면 메서드를 부르지 않고 400이 된다 |

{{< callout type="info" >}}
**용어 정리**
- **애노테이션**: 클래스나 메서드나 매개변수에 붙여 두는 표시. 애너테이션이라고도 적는다
- **메타 애노테이션**: 애노테이션에 붙인 애노테이션. `@Service`에 붙은 `@Component`가 그렇다
- **스테레오타입**: 빈의 역할을 나타내는 애노테이션
- **컴포넌트 스캔**: 패키지를 뒤져 표시가 붙은 클래스를 빈으로 등록하는 일
- **바인딩**: 요청의 글자를 자바의 값으로 바꿔 매개변수나 속성에 넣는 일
- **폼 객체**: 폼의 칸들을 모아 받으려고 만든 객체. 이 장의 `OrderForm`이다
{{< /callout >}}
