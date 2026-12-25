---
title: "13. 스프링 프레임워크 시작하기"
description: "서블릿 애플리케이션에 남아 있던 되풀이를 스프링이 맡는 방법. 불리는 코드, 밖에서 이어 주는 객체, 길목에 두는 공통의 일"
summary: "라이브러리와 프레임워크의 차이, 제어의 역전과 주입, AOP와 프록시, DispatcherServlet이 요청을 나누는 과정"
date: 2026-03-04
weight: 14
---

서블릿과 JSP만으로도 웹 애플리케이션을 만들 수 있다. 그런데 화면이 늘수록 서블릿마다 같은 코드가 쌓인다. 객체를 만들어 잇고, 글자를 수로 바꾸고, 다음 화면으로 넘긴다. 걸린 시간을 기록하려면 메서드의 앞뒤에도 코드가 붙는다. 주문을 받아 적는다는 업무의 규칙과는 다른 일이다. 스프링은 이 일을 업무 코드 밖으로 옮기는 프레임워크다. 이 장은 무엇이 어떻게 옮겨지는지를 서블릿 하나를 고쳐 가며 본다. 자바 예의 클래스는 `com.example` 패키지에 둔다. `package`와 `import`는 줄인다. 원리는 셋이다.

첫째, **프레임워크는 내 코드를 부른다.** 흐름은 프레임워크가 쥐고, 나는 불릴 코드를 적는다.

둘째, **객체는 필요한 것을 밖에서 받는다.** 무엇을 만들어 누구에게 이을지는 그 객체를 쓰는 코드의 바깥에서 정한다.

셋째, **되풀이되는 일은 길목에 둔다.** 부르는 쪽과 불리는 쪽 사이에 서면, 양쪽을 고치지 않고 일을 더할 수 있다.

---

## 1. 서블릿에 남아 있던 일

주문을 적고 목록을 보여 주는 서블릿이다. 업무는 `OrderService`에 떼어 놓았다.

```java
@WebServlet("/orders")
public class OrderServlet
    extends HttpServlet {
  final OrderService service =
    new OrderService(
      new MemoryOrderStore());

  @Override
  protected void doGet(
      HttpServletRequest request,
      HttpServletResponse response)
      throws ServletException,
        IOException {
    request.setAttribute(
      "orders", service.all());
    request
      .getRequestDispatcher(
        "/WEB-INF/views/orders.jsp")
      .forward(request, response);
  }

  @Override
  protected void doPost(
      HttpServletRequest request,
      HttpServletResponse response)
      throws IOException {
    String item =
      request.getParameter("item");
    int count;
    try {
      count = Integer.parseInt(
        request.getParameter("count"));
    } catch (NumberFormatException e) {
      response.sendError(400);
      return;
    }
    service.place(item, count);
    response.sendRedirect(
      request.getContextPath()
        + "/orders");
  }
}
```

`OrderService`를 부르는 두 줄 말고는 모두 그 앞뒤의 일이다. 서블릿을 하나 더 만들면 같은 모양을 다시 적는다. 여기에 걸린 시간을 기록하는 일까지 더하려면 메서드마다 앞뒤로 코드가 붙는다.

| 되풀이되는 일 | 되풀이되는 까닭 | 스프링에서 맡는 것 | 왜 |
|:----|:----|:----|:---|
| 객체를 만들어 잇기 | 서블릿을 등록해도 서비스와 저장소가 저절로 이어지지는 않는다 | 스프링 컨테이너 | 밖에서 이어 주면 같은 저장소를 여러 객체에 넣을 수 있다 |
| 더하려는 시간 기록 | 메서드의 앞뒤에 적어야 한다 | AOP | 메서드로 들어가는 길에 서면 한 번만 적는다 |
| 값을 읽어 바꾸고 화면 고르기 | 요청 매개변수는 글자이고, 갈 곳은 주소다 | 스프링 MVC | 요청이 모두 지나는 자리를 하나 두면 거기에서 한다 |

세 줄이 3절, 4절, 5절이다. 그 전에 셋이 함께 기대는 원리부터 본다.

---

## 2. 누가 누구를 부르나

남이 만든 코드와 함께 일하는 방법은 둘이다. 흐름을 내가 쥐고 부르거나, 남이 쥔 흐름 안에서 내 코드가 불린다.

```text
┌─ 라이브러리 ──┐  ┌─ 프레임워크 ──┐
│  내 코드      │  │  프레임워크   │
│    │ 부른다   │  │    │ 부른다   │
│    ▼          │  │    ▼          │
│  라이브러리   │  │  내 코드      │
└───────────────┘  └───────────────┘
```

| 견줄 것 | 라이브러리 | 프레임워크 | 왜 |
|:----|:----|:----|:---|
| 흐름을 쥔 쪽 | 내 코드 | 프레임워크 | 언제 무엇을 할지를 부르는 쪽이 정한다 |
| 내가 맞추는 것 | 부르는 방법 | 불릴 자리의 모양 | 정해진 모양이어야 찾아 부를 수 있다 |
| 얻는 것 | 필요한 기능 하나 | 앞뒤의 일이 갖춰진 흐름 | 부르기 전과 후에 프레임워크가 일을 할 수 있다 |

첫째 원리다. 흐름의 주도권이 바깥으로 넘어간 것을 제어의 역전(IoC)이라 한다. 서블릿에도 같은 원리가 있다. 컨테이너가 서블릿의 `service`를 부르면 `HttpServlet`이 HTTP 메서드에 맞춰 `doPost`를 부른다. 나는 `doPost`를 적기만 한다. 스프링은 이 자리를 넓힌다. 요청을 받는 메서드뿐 아니라, 객체를 만드는 때와 메서드의 앞뒤까지 바깥에서 정한다.

둘은 섞여 있기도 하다. 스프링에도 데이터베이스에 질의하는 도구처럼 내 코드가 부르는 것이 있다. 라이브러리가 내가 건넨 코드를 되불러 줄 때도 있다. 한 번의 호출이 아니라 전체의 흐름을 누가 정하는지로 갈린다.

---

## 3. 객체를 밖에서 이어 주기

1절의 서블릿은 `new MemoryOrderStore()`를 적어, 주문을 어디에 보관하는지까지 알고 있다. 저장하는 곳을 바꾸면 서블릿을 고쳐야 한다. 다른 서블릿이 `new MemoryOrderStore()`를 또 적으면 주문이 두 곳에 나뉘어 쌓인다.

`OrderService`는 만들지 않고 받는다. `OrderStore`는 주문을 보관하는 역할을 적은 인터페이스이고, `MemoryOrderStore`는 그 구현이다.

```java
public class OrderService {
  private final OrderStore store;

  public OrderService(
      OrderStore store) {
    this.store = store;
  }

  public void place(
      String item, int count) {
    store.add(item + " " + count);
  }

  public List<String> all() {
    return store.all();
  }
}
```

둘째 원리다. 필요한 객체를 밖에서 넣어 주는 것을 의존성 주입(DI)이라 한다. 제어의 역전 가운데 객체를 마련하는 일에 관한 것이다. 이 예에서는 생성자로 받는다. 넣어 주는 쪽이 꼭 스프링일 까닭은 없다. 테스트에서는 `new OrderService(가짜 저장소)`로 만든다. 맡길 객체와 그 관계를 설정으로 적으면, 만들어 잇는 일을 스프링이 한다.

```java
@Configuration
@EnableWebMvc
@EnableAspectJAutoProxy
public class AppConfig {
  @Bean
  OrderStore store() {
    return new MemoryOrderStore();
  }

  @Bean
  OrderService service(
      OrderStore store) {
    return new OrderService(store);
  }

  @Bean
  OrderController controller(
      OrderService service) {
    return new OrderController(service);
  }

  @Bean
  TimeAspect timeAspect() {
    return new TimeAspect();
  }

  @Bean
  ViewResolver views() {
    return new
      InternalResourceViewResolver(
        "/WEB-INF/views/", ".jsp");
  }
}
```

`@Configuration`은 빈을 만드는 설정이라는 표시다. 스프링 컨테이너는 이 클래스를 읽어 메서드를 부르고, 돌려받은 객체를 맡아 둔다. 이렇게 맡은 객체를 빈이라 한다. `service`를 부르려면 `OrderStore`가 있어야 하므로 `store`를 먼저 부른다. 차례를 적은 적은 없다. 매개변수가 그것을 말해 준다. 따로 정하지 않으면, 같은 컨테이너에서 같은 빈을 받는 쪽은 모두 같은 객체를 받는다. `OrderStore`를 받는 빈이 늘어도 보관하는 곳이 갈라지지 않는다. 그 대신 여러 요청이 저장소 하나를 동시에 쓰므로, `MemoryOrderStore`는 그래도 어긋나지 않게 만들어야 한다.

나머지 둘은 부품을 갖추는 표시다. `@EnableAspectJAutoProxy`는 `TimeAspect` 같은 것을 읽어 빈에 끼우는 부품을, `@EnableWebMvc`는 요청을 메서드로 나누는 부품을 더한다. 앞은 4절에서, 뒤는 5절에서 쓴다.

컨테이너라는 이름이 둘 나왔다. 하는 일이 다르다.

| 견줄 것 | 서블릿 컨테이너 | 스프링 컨테이너 | 왜 |
|:----|:----|:----|:---|
| 맡는 객체 | 서블릿, 필터, 리스너 | 설정에 적은 빈. 정해진 클래스를 상속하지 않아도 된다 | 앞은 표준이 정한 종류를 안다 |
| 이어 주는 것 | 요청과 서블릿 | 빈과 빈 | 앞은 HTTP를, 뒤는 객체의 관계를 안다 |
| 있는 곳 | 애플리케이션의 바깥 | 애플리케이션의 안. 이것도 자바 객체다 | 앞이 애플리케이션을 올리고, 그 안에서 뒤가 만들어진다 |

{{< callout type="info" >}}
생성자로 받으면 필드를 `final`로 둘 수 있다. `new`를 직접 적은 코드에서 넘길 것을 빠뜨리면 컴파일러가 알려 준다. 스프링이 만들 때는 사정이 다르다. 넣을 것을 찾는 때가 빈을 만들 때라서, 넣을 빈이 없다는 것을 컴파일러는 모른다. 이 설정의 빈들은 컨테이너가 시작하면서 만들어지므로, 빠진 것이 있으면 컨테이너가 시작하지 못한다.
{{< /callout >}}

---

## 4. 메서드로 들어가는 길목

`OrderService`의 메서드마다 걸린 시간을 기록하려 한다. 메서드에 적으면 업무와 섞이고, 메서드가 늘 때마다 다시 적는다. 이렇게 여러 곳에 걸쳐 되풀이되는 일을 따로 떼어 적는 방법이 관점 지향 프로그래밍(AOP)이다.

```java
@Aspect
public class TimeAspect {
  static final System.Logger LOG =
    System.getLogger("time");

  @Around("execution(* com.example."
    + "OrderService.*(..))")
  public Object measure(
      ProceedingJoinPoint point)
      throws Throwable {
    long start = System.nanoTime();
    try {
      return point.proceed();
    } finally {
      LOG.log(System.Logger.Level.INFO,
        System.nanoTime() - start);
    }
  }
}
```

`@Around`에 적은 식은 어디에 끼울지를 말하고, 메서드는 무엇을 할지를 말한다. `proceed`가 원래의 메서드를 부른다. 이 클래스를 애스펙트라 한다.

`OrderService`는 고치지 않았고 부르는 쪽도 고치지 않는다. 그런데도 끼워지는 것은 객체를 이어 주는 쪽이 스프링이기 때문이다. 스프링은 `OrderService`를 달라는 빈에 원래 객체 대신, 그것을 감싼 객체를 넣는다. 이것을 프록시라 한다. 셋째 원리의 첫 모습이다.

```text
┌────────────┐
│ 컨트롤러   │
└─────┬──────┘
      │ place("pen", 2)
      ▼
┌─ 프록시 ───────────────┐
│ 시간을 재기 시작한다   │
│  ┌─ OrderService ───┐  │
│  │ 주문을 적는다    │  │
│  └──────────────────┘  │
│ 걸린 시간을 기록한다   │
└────────────────────────┘
```

`OrderService`에는 구현한 인터페이스가 없어, 이 설정에서 스프링은 이 클래스를 상속한 프록시를 만든다. 그래서 받는 쪽의 타입에 맞는다. 서비스가 업무의 인터페이스를 구현했다면 그 인터페이스를 구현한 프록시를 만든다. 이 프록시는 원래 클래스의 타입이 아니므로, 받는 쪽도 인터페이스로 받아야 한다. 데이터베이스의 일을 하나로 묶는 트랜잭션도 같은 길목에서 다룰 수 있다. 부르기 전에 트랜잭션을 마련하고, 끝나면 정해진 규칙에 따라 확정하거나 되돌리는 일이 메서드의 앞뒤에 있기 때문이다.

{{< callout type="warning" >}}
길목을 지나지 않으면 끼워지지 않는다. `OrderService`의 메서드가 같은 객체의 다른 메서드를 부르면, 프록시를 거치지 않고 안에서 바로 부른다. 그 안쪽 호출의 시간은 따로 기록되지 않고, 바깥 메서드의 시간에 들어갈 뿐이다. `new OrderService(...)`로 직접 만든 객체에도 프록시가 없다. 끼워 넣는 일은 스프링이 건넨 객체를 밖에서 부를 때 일어난다.
{{< /callout >}}

---

## 5. 요청이 지나는 길목

셋째 원리의 다른 모습은 요청 쪽에 있다. 주소마다 서블릿을 두는 대신, 스프링 MVC가 내놓는 서블릿 하나가 여러 주소의 요청을 받는다. `DispatcherServlet`이다. 자기에게 온 요청마다 맞는 메서드를 찾아 부른다. 1절의 `OrderServlet`은 없애고, 하던 일을 다음 클래스로 옮긴다.

```java
@Controller
public class OrderController {
  private final OrderService service;

  public OrderController(
      OrderService service) {
    this.service = service;
  }

  @GetMapping("/orders")
  public String list(Model model) {
    model.addAttribute(
      "orders", service.all());
    return "orders";
  }

  @PostMapping("/orders")
  public String place(
      @RequestParam("item")
      String item,
      @RequestParam("count")
      int count) {
    service.place(item, count);
    return "redirect:/orders";
  }
}
```

`HttpServlet`을 상속하지 않고 요청과 응답 객체도 받지 않는다. 메서드의 매개변수에는 필요한 값을, 돌려주는 값에는 갈 곳을 적었다. 나머지는 부르는 쪽이 한다.

| 1절에서 한 일 | 적은 것 | 부르는 쪽이 하는 일 | 왜 |
|:----|:----|:----|:---|
| 주소와 HTTP 메서드로 나누기 | `@PostMapping("/orders")` | 맞는 메서드를 찾는다 | 표시만 읽으면 어디로 보낼지 안다 |
| 글자를 수로 바꾸기 | `@RequestParam("count") int count` | 바꿔서 건넨다. 바꾸지 못하거나 오지 않았으면 400으로 답한다 | 매개변수의 타입이 바랄 것을 말한다 |
| JSP로 넘기기 | `return "orders"` | 이름의 앞뒤를 채워 `/WEB-INF/views/orders.jsp`로 넘긴다 | 화면이 놓인 자리를 한곳에서 정한다 |
| 다시 요청시키기 | `return "redirect:/orders"` | 컨텍스트 경로를 붙여 리다이렉트한다 | 애플리케이션 안의 주소로 읽는다 |

`@RequestParam`은 따로 정하지 않으면 꼭 와야 하는 값이다. 그래서 1절과 달리 `item`이 오지 않은 요청도 400이 된다.

이 예의 요청에서 일을 나눠 맡는 부품은 이렇다.

| 부품 | 맡는 일 | 왜 |
|:----|:----|:---|
| `DispatcherServlet` | 요청을 받아 차례대로 맡긴다 | 흐름을 쥐고 있고, 세부는 모른다 |
| `HandlerMapping` | 요청에 맞는 메서드를 찾는다 | 찾는 규칙을 바꿔 끼울 수 있다 |
| `HandlerAdapter` | 매개변수를 채워 메서드를 부른다 | 메서드의 모양이 저마다 다르다 |
| 컨트롤러 | 받은 값을 업무에 넘기고 갈 곳을 고른다 | HTTP와 업무 사이를 옮긴다. 업무의 규칙은 서비스에 있다 |
| `ViewResolver` | 돌려준 이름에 맞는 뷰 객체를 마련한다 | 화면을 무엇으로 그리는지를 컨트롤러가 몰라도 된다 |
| 뷰 | 응답을 만든다. JSP라면 모델의 값을 요청 속성으로 옮겨 넘기고, `redirect:`라면 리다이렉트한다 | 응답을 만드는 방법이 달라도 같은 방법으로 부른다 |

`DispatcherServlet`도 서블릿이다. 서블릿 컨테이너에 등록해야 하고, 필터와 세션과 `forward`가 그대로 통한다. 고르는 일도 두 번 일어난다. 서블릿 컨테이너가 주소에 맞는 서블릿을 고르고, 그것이 `DispatcherServlet`이면 그 안에서 메서드를 고른다. `/`에 등록하면 다른 서블릿이 맡지 않은 주소를 모두 받는다. JSP는 `*.jsp`를 맡은 서블릿이 따로 있어 그쪽으로 간다. `/*`에 등록하면 JSP로 넘긴 것까지 `DispatcherServlet`이 다시 받는다.

이 예에서는 `DispatcherServlet`이 자기 스프링 컨테이너를 만들고, 그 안의 빈에 일을 맡긴다. 여러 서블릿이 함께 쓰는 컨테이너를 애플리케이션에 따로 둘 수도 있다.

```text
┌─ 서블릿 컨테이너 ──────────────┐
│ ┌─ DispatcherServlet ────────┐ │
│ │ ┌─ 스프링 컨테이너 ──────┐ │ │
│ │ │ 컨트롤러               │ │ │
│ │ │    │                   │ │ │
│ │ │    ▼                   │ │ │
│ │ │ 프록시로 감싼 서비스   │ │ │
│ │ │    │                   │ │ │
│ │ │    ▼                   │ │ │
│ │ │ 저장소                 │ │ │
│ │ └────────────────────────┘ │ │
│ └────────────────────────────┘ │
└────────────────────────────────┘
```

---

## 6. 골라 쓰는 부분들

스프링 프레임워크는 여러 모듈로 나뉘어 있다. 컨테이너는 객체를 밖에서 이어 주고, AOP와 웹은 메서드와 요청의 길목을 맡는다. 맡은 일이 나뉘어 있어 필요한 것만 골라 쓴다.

| 부분 | 맡는 일 | 왜 |
|:----|:----|:---|
| 컨테이너 | 빈을 만들어 잇고 맡아 둔다 | 다른 부분도 자기 부품을 빈으로 둔다 |
| AOP | 메서드의 앞뒤에 일을 끼운다 | 컨테이너가 객체를 건네므로 감싼 것을 건넬 수 있다 |
| 데이터 접근 | 질의의 되풀이를 줄이고, 트랜잭션을 같은 방법으로 다룬다 | 연결을 얻고 정리하는 코드가 질의마다 되풀이된다 |
| 웹 | 요청을 메서드로 나눈다 | 웹이 아닌 애플리케이션이라면 빼도 된다 |

웹 없이 컨테이너만 써도 되고, 데이터 접근의 도구를 컨테이너 없이 직접 만들어 부를 수도 있다. 스프링 밖의 라이브러리가 자기 객체를 빈으로 만들어 주는 연결 모듈을 내놓기도 한다.

---

## 7. 요청 하나를 따라가기

`DispatcherServlet`을 `/`에 등록하고, 애플리케이션이 시작할 때 초기화하면서 3절의 설정을 읽게 했다고 하자. 등록만 하고 때를 정하지 않으면 첫 요청이 올 때 초기화될 수도 있다. 초기화하는 동안 하는 일이다.

| 맡은 쪽 | 하는 일 | 왜 |
|:--|:-------|:---|
| 서블릿 컨테이너 | `DispatcherServlet`을 만들어 초기화한다 | 서블릿이기 때문이다 |
| `DispatcherServlet` | 스프링 컨테이너를 만들어 설정을 읽게 한다 | 일을 맡길 빈이 있어야 한다 |
| 스프링 컨테이너 | 빈을 만들어 잇는다. `OrderService`는 만들면서 프록시로 감싼다 | 애스펙트의 식에 맞는 빈이다 |
| `HandlerMapping` | 컨트롤러의 `@GetMapping`과 `@PostMapping`을 읽어 둔다 | 요청이 오면 표시를 다시 읽지 않고 찾는다 |

브라우저가 `/orders`에 `item=pen&count=2`를 POST로 보낸다.

| 때 | 하는 일 | 왜 |
|:--|:-------|:---|
| 찾기 | `DispatcherServlet`이 `OrderController`의 `place`를 찾게 한다 | 주소와 HTTP 메서드가 맞는다 |
| 채우기 | `count`를 2로 바꿔 컨트롤러의 `place`를 부르게 한다 | 매개변수가 `int`다 |
| 맡기기 | 컨트롤러가 `service.place`를 부른다 | 업무는 서비스의 일이다 |
| 지나기 | 프록시가 시간을 재며 원래의 `OrderService`를 부른다 | 컨트롤러가 받은 것은 감싼 객체다 |
| 업무 | `OrderService`가 저장소에 적는다 | 서블릿도 스프링도 모르는 코드다 |
| 답하기 | `redirect:`를 보고 `/orders`로 다시 요청하게 한다 | 컨트롤러가 돌려준 글자가 갈 곳이다 |

`count=x`를 보내면 채우는 데에서 멈추고 400으로 답한다. 컨트롤러의 메서드는 불리지 않는다.

요청을 받는 메서드는 스프링이 부르고(첫째 원리), 컨트롤러는 서비스를 밖에서 받으며(둘째 원리), 값을 바꾸고 시간을 재는 일은 요청과 메서드의 길목에서 일어난다(셋째 원리).

## 핵심 정리

| 개념 | 핵심 | 왜 |
|:-----|:-----|:---|
| 프레임워크 | 흐름을 쥐고 내 코드를 부른다 | 앞뒤의 일을 대신할 수 있다 |
| 제어의 역전 | 흐름이나 객체를 마련하는 일이 바깥으로 넘어간 것 | 내 코드에는 불렸을 때 할 일만 남는다 |
| 의존성 주입 | 필요한 객체를 만들지 않고 밖에서 받는다 | 쓰는 쪽이 그 객체를 만드는 방법을 몰라도 된다 |
| 스프링 컨테이너 | 설정을 읽어 빈을 만들고 잇는다 | 같은 객체를 필요한 곳마다 넣어 줄 수 있다 |
| AOP | 여러 곳에 되풀이되는 일을 떼어 메서드의 앞뒤에 끼운다 | 업무 코드를 고치지 않는다 |
| 프록시 | 원래 객체를 감싸 대신 건네는 객체 | 부르는 쪽과 원래 객체 사이에 설 자리가 생긴다. 이것을 거치지 않은 호출에는 끼워지지 않는다 |
| `DispatcherServlet` | 자기에게 온 요청마다 맞는 메서드를 찾아 부르게 하는 서블릿 | 값을 바꾸고 화면을 고르는 일을 한곳에서 한다 |

{{< callout type="info" >}}
**용어 정리**
- **제어의 역전(IoC)**: 언제 부르고 무엇을 만들지를 내 코드가 아니라 바깥이 정하는 것
- **의존성 주입(DI)**: 객체가 쓸 다른 객체를 밖에서 넣어 주는 것. 의존관계 주입이라고도 한다
- **빈**: 스프링 컨테이너가 맡아 관리하는 객체. JSP의 자바 빈은 클래스의 모양에 관한 말이고, 이것은 누가 관리하는지에 관한 말이다
- **애스펙트**: 어디에 끼울지와 무엇을 할지를 함께 적은 클래스
- **컨트롤러**: `DispatcherServlet`에 온 요청을 처리할 메서드를 가진 객체
{{< /callout >}}
