---
title: "16. 스프링 MVC 기능"
description: "요청을 받는 서블릿 하나가 일을 나눠 맡기는 구조. 찾기와 부르기, 결과와 화면의 구별, 예외가 가는 길"
summary: "프론트 컨트롤러를 손으로 만들어 보기, HandlerMapping과 HandlerAdapter, 모델과 ViewResolver, 예외 처리, DispatcherServlet의 등록"
date: 2026-03-09
weight: 17
---

화면마다 서블릿을 두면, 요청을 읽고 화면으로 넘기는 코드가 서블릿마다 되풀이된다. 요청을 서블릿 하나가 받게 하면 그 코드를 한 번만 적는다. 이런 서블릿을 프론트 컨트롤러라 한다. 스프링 MVC의 `DispatcherServlet`이 그것이다. 이 장은 프론트 컨트롤러를 작게 만들어 본 다음, `DispatcherServlet`이 같은 일을 어떻게 나눠 맡기는지 본다. 자바 예의 클래스는 `com.example` 패키지에 둔다. `package`와 `import`는 줄인다. 원리는 셋이다.

첫째, **흐름은 서블릿 하나가 쥐고, 일은 맡긴다.** 찾고, 부르고, 그리는 일에 저마다 맡는 부품이 있다.

둘째, **맡는 부품은 모양이 정해져 있어 갈아 끼운다.** `DispatcherServlet`은 부품의 인터페이스만 안다.

셋째, **무엇을 보여 줄지와 어떻게 그릴지를 떼어 놓는다.** 화면을 보여 줄 때 컨트롤러는 모델을 채우고 뷰의 이름을 정하는 데까지만 한다.

---

## 1. 서블릿 하나로 모으기

주문을 적고 찾아 주는 `OrderService`가 있다고 하자. 주소마다 할 일을 `Handler`로 적고, 서블릿 하나가 골라 부른다.

```java
interface Handler {
  Result handle(
    HttpServletRequest request);
}

record Result(String view,
    Map<String, Object> model) {}

@WebServlet("/front/*")
public class FrontServlet
    extends HttpServlet {
  final OrderService service =
    new OrderService();
  final Map<String, Handler> handlers =
    Map.of("/orders", request ->
      new Result("orders", Map.of(
        "orders", service.all())));

  @Override
  protected void doGet(
      HttpServletRequest request,
      HttpServletResponse response)
      throws ServletException,
        IOException {
    Handler handler = handlers.get(
      Objects.toString(
        request.getPathInfo(), "/"));
    if (handler == null) {
      response.sendError(404);
      return;
    }

    Result result =
      handler.handle(request);

    result.model().forEach(
      request::setAttribute);
    request.getRequestDispatcher(
      "/WEB-INF/views/"
        + result.view() + ".jsp")
      .forward(request, response);
  }
}
```

`doGet`이 하는 일은 셋이다. 주소로 할 일을 찾고, 부르고, 결과를 화면으로 넘긴다. 같은 방식으로 처리할 주소가 늘면 `handlers`에 항목을 더하고 `doGet`은 고치지 않는다.

첫째 원리의 절반이다. 흐름은 한곳에 모였다. 그런데 `doGet`에는 주소를 꼭 맞춰 찾고, `Handler`의 `handle`을 부르고, 결과를 JSP로 넘긴다고 정해져 있다. 주소의 일부를 변수로 받거나 JSP가 아닌 것으로 그리려면 `doGet`을 고쳐야 한다. 나머지 절반은 찾고 부르고 그리는 방법을 부품으로 떼어 내는 것이다.

---

## 2. 일을 나눠 맡는 부품들

컨트롤러가 모델과 뷰 이름으로 화면을 보여 줄 때, `DispatcherServlet`이 요청 하나를 다루는 흐름이다.

```text
┌──────────────────────────────┐
│ HandlerMapping               │
│ 요청에 맞는 핸들러를 찾는다  │
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────┐
│ HandlerAdapter               │
│ 핸들러를 부른다              │
└──────────────┬───────────────┘
               ▼ 모델과 뷰 이름
┌──────────────────────────────┐
│ ViewResolver                 │
│ 이름에 맞는 뷰를 찾는다      │
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────┐
│ View                         │
│ 모델로 응답을 쓴다           │
└──────────────────────────────┘
```

네 상자를 차례로 부르는 것이 `DispatcherServlet`이다. 상자끼리는 서로 부르지 않는다. 어댑터가 돌려준 것에서 이름은 `ViewResolver`에 넘기고, 모델은 찾아낸 뷰에 넘긴다.

| 부품 | 받는 것과 돌려주는 것 | 1절에서는 | 왜 |
|:----|:----|:----|:---|
| `HandlerMapping` | 요청을 받아 핸들러를 돌려준다. 앞뒤로 끼울 인터셉터도 함께 묶는다 | `handlers.get` | 주소만이 아니라 요청의 다른 것도 보고 찾을 수 있다 |
| `HandlerAdapter` | 핸들러를 불러 `ModelAndView`를 돌려준다 | `handler.handle` | 핸들러의 모양이 달라도 `DispatcherServlet`은 한 가지로 부른다 |
| `ViewResolver` | 뷰 이름을 받아 `View`를 돌려준다 | 앞뒤에 글자를 붙이던 것 | 이름이 무엇을 가리키는지를 한곳에서 정한다 |
| `View` | 모델을 받아 응답을 쓴다 | `forward` | JSP로 넘기는 것도, 리다이렉트도 같은 방법으로 부른다 |
| `HandlerExceptionResolver` | 예외를 받아, 맡으면 `ModelAndView`를 돌려주고 맡지 않으면 `null`을 돌려준다 | 없다 | 컨트롤러마다 `try`를 적지 않는다 |

둘째 원리다. 다섯은 모두 인터페이스다. `View`는 화면을 보여 줄 때 이름으로 찾아내고, 나머지 넷은 `DispatcherServlet`이 초기화할 때 스프링 컨테이너에서 그 타입의 빈을 찾아 둔다. 한 종류에 여럿이 있으면 정해 둔 순서로 묻고, 먼저 맡겠다고 한 것을 쓴다. 매핑에는 이 요청을 맡을 핸들러가 있는지를, 어댑터에는 찾아낸 핸들러를 부를 수 있는지를 묻는다.

이 네 종류는 저마다, 빈이 하나도 없으면 `DispatcherServlet`이 기본 부품을 스스로 마련한다. 하나라도 등록하면 그 종류의 기본 부품은 쓰지 않는다. 부품을 하나 더했는데 되던 것이 되지 않는 일은 이렇게 생긴다. 자바 설정에서는 `@EnableWebMvc`가 필요한 부품들을 한꺼번에 등록하므로, 고칠 것만 따로 적는다. 등록하는 것은 부품이지 `DispatcherServlet`이 아니다. 그것은 6절에서 등록한다.

```java
@Configuration
@EnableWebMvc
public class WebConfig
    implements WebMvcConfigurer {
  @Bean
  OrderService service() {
    return new OrderService();
  }

  @Bean
  OrderController orders(
      OrderService service) {
    return new OrderController(service);
  }

  @Bean("/hello")
  HelloController hello() {
    return new HelloController();
  }

  @Override
  public void configureViewResolvers(
      ViewResolverRegistry registry) {
    registry.jsp(
      "/WEB-INF/views/", ".jsp");
  }

  @Override
  public void
      configureDefaultServletHandling(
      DefaultServletHandlerConfigurer
        configurer) {
    configurer.enable();
  }
}
```

컨트롤러 둘은 3절에서, 뷰는 4절에서, 마지막 메서드는 6절에서 본다.

---

## 3. 찾아서 부르기

핸들러는 요청을 맡을 객체나 메서드다. 모양이 다른 둘을 나란히 둔다. 하나는 클래스 하나가 주소 하나를 맡는다.

```java
public class HelloController
    implements Controller {
  @Override
  public ModelAndView handleRequest(
      HttpServletRequest request,
      HttpServletResponse response) {
    return new ModelAndView("hello",
      "message", "안녕하세요");
  }
}
```

여기의 `Controller`는 애노테이션이 아니라 스프링 MVC의 인터페이스다. 다른 하나는 메서드마다 요청 하나를 맡는다. 클래스에 붙은 `@Controller`는 애노테이션이다.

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

  @GetMapping("/orders/{no}")
  public ModelAndView one(
      @PathVariable("no") int no) {
    return new ModelAndView("order",
      "order", service.find(no));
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

  @ExceptionHandler(
    NoSuchElementException.class)
  @ResponseStatus(
    HttpStatus.NOT_FOUND)
  public String none() {
    return "none";
  }
}
```

둘은 찾는 방법도 부르는 방법도 다르다.

| 견줄 것 | `HelloController` | `OrderController` | 왜 |
|:----|:----|:----|:---|
| 핸들러 | 객체 | 메서드 하나 | 앞은 인터페이스가 부를 메서드를 정해 둔다 |
| 찾는 `HandlerMapping` | 빈의 이름 `/hello`를 주소로 읽는 것 | 메서드의 `@GetMapping` 같은 표시를 읽는 것 | 주소를 적어 둔 자리가 다르다 |
| 부르는 `HandlerAdapter` | 요청과 응답을 그대로 넘긴다 | 매개변수마다 알맞은 값을 마련해 넘긴다 | 메서드의 모양이 저마다 달라, 부르기 전에 맞춰야 한다 |
| 돌려주는 것 | `ModelAndView` | 문자열, `ModelAndView` 들 | 어댑터가 `ModelAndView`로 맞춘다 |

`DispatcherServlet`은 이 차이를 모른다. 핸들러를 받으면 어댑터들에게 부를 수 있는지 묻고, 된다고 한 어댑터에 맡긴다. 새로운 모양의 핸들러를 쓰고 싶으면 매핑과 어댑터를 더하면 된다.

메서드의 표시로 찾을 때는 주소만 견주지 않는다. 어디에서 어긋났는지에 따라 답이 달라진다.

| 요청 | 답 | 왜 |
|:----|:----|:---|
| `GET /nothing` | 404 | 주소를 맡은 컨트롤러도, 그런 파일도 없다 |
| `DELETE /orders` | 405 | 주소는 맞는데 그 HTTP 메서드를 맡은 것이 없다 |
| `GET /orders/pen` | 400 | 메서드는 찾았는데 `pen`을 `int`로 바꿀 수 없다 |
| `GET /orders/9` | 404 | 메서드가 불렸고, 주문이 없어 예외를 던졌다. 5절에서 본다 |

첫째는 맡은 컨트롤러가 없어, 2절의 설정에서는 파일을 내주는 서블릿까지 간다. 둘째는 핸들러를 찾는 데에서, 셋째는 부르기 전에 값을 마련하는 데에서 멈춘다. 셋 다 컨트롤러의 메서드는 불리지 않는다. 맞는 메서드가 여럿이면 요청에 더 구체적으로 맞는 쪽을 고른다. `/orders/new`를 맡은 메서드가 있으면 `/orders/{no}`보다 먼저다. 어느 쪽이 앞서는지 가릴 수 없으면 오류가 난다.

{{< callout type="info" >}}
컨트롤러는 업무의 규칙을 두는 곳이 아니다. 요청에서 온 값을 서비스에 넘기고, 받은 것을 모델에 담고, 화면을 고른다. 규칙이 서비스에 있으면 HTTP 없이도 그 규칙을 쓰고 시험할 수 있다.
{{< /callout >}}

---

## 4. 결과와 화면 떼어 놓기

셋째 원리다. 화면을 보여 주는 컨트롤러가 내놓는 것은 모델과 뷰 이름이다. 모델은 이름과 값의 묶음이다. JSP라는 말도, 화면이 놓인 자리도 컨트롤러에는 없다.

`registry.jsp`로 더한 것은 `InternalResourceViewResolver`다. 이름의 앞뒤에 정해 둔 글자를 붙여 자원의 주소를 만든다.

```text
  /WEB-INF/views/ + orders + .jsp
         │            │       │
         ▼            ▼       ▼
       앞 글자     뷰 이름  뒤 글자
```

| 돌려준 것 | 되는 일 | 왜 |
|:----|:----|:---|
| `orders` | 모델의 값을 요청 속성으로 옮기고 `/WEB-INF/views/orders.jsp`로 넘긴다 | JSP의 표현 언어는 요청 속성에서 값을 찾는다 |
| `redirect:/orders` | 앞뒤에 글자를 붙이지 않고, 리다이렉트하는 뷰를 만든다. 그 뷰가 컨텍스트 경로를 붙인 주소로 리다이렉트한다 | `ViewResolver`가 `redirect:`를 알아본다 |
| `forward:/orders` | 앞뒤에 글자를 붙이지 않고, 그 주소로 넘기는 뷰를 만든다 | 서버 안에서 넘길 주소를 직접 적었다 |
| `@ResponseBody`를 붙인 메서드의 값 | 어댑터가 응답의 몸에 바로 쓴다 | 그릴 화면이 없다. 뷰를 찾는 단계를 건너뛴다 |

마지막 줄에서 흐름이 갈린다. 어댑터가 응답을 이미 썼으면 `ModelAndView`가 없고, `DispatcherServlet`은 뷰를 찾지 않는다. 화면 대신 데이터로 답하는 API가 이 길을 쓴다. 3절의 `place`가 화면 대신 리다이렉트를 고른 까닭은 다른 데에 있다. 주문을 적은 응답으로 바로 화면을 그리면, 브라우저가 새로 고칠 때 같은 주문을 다시 보낼 수 있다.

뷰는 만든 화면을 `DispatcherServlet`에 돌려주지 않는다. 받은 응답 객체에 바로 쓴다. 쓴 것이 브라우저로 나가기 시작해 응답이 확정되면, 상태 코드도 화면도 바꿀 수 없다.

JSP를 `/WEB-INF` 아래에 두는 까닭도 여기에 있다. 브라우저가 그 주소를 바로 요청하면 서블릿 컨테이너가 막고, 서버 안의 `forward`는 막지 않는다. JSP는 모델이 채워졌다고 믿고 그리므로, 브라우저가 컨트롤러를 건너뛰고 JSP를 바로 여는 길을 막아 둔다.

{{< callout type="warning" >}}
`InternalResourceViewResolver`는 그 자리에 JSP가 있는지 살피지 않고 뷰를 돌려준다. 그래서 다른 `ViewResolver`와 함께 쓰면 맨 뒤에 둔다. 앞에 두면 뒤의 것에는 차례가 오지 않는다. 없는 JSP를 가리키는 이름도 뷰를 찾는 단계는 지나가고, 넘긴 다음에 404가 될 수 있다. 맡은 컨트롤러가 없을 때와 같은 번호라서, 번호만으로는 어디에서 멈췄는지 알 수 없다.
{{< /callout >}}

---

## 5. 예외가 가는 길

`service.find(9)`가 주문을 찾지 못해 `NoSuchElementException`을 던진다고 하자. `one`은 그것을 잡지 않는다. 예외는 `DispatcherServlet`까지 올라오고, `DispatcherServlet`은 `HandlerExceptionResolver`들에게 차례로 묻는다. 돌아온 것이 셋으로 갈린다. `null`이면 맡지 않은 것이라 다음 것에 묻는다. 뷰 이름이 담긴 `ModelAndView`면 핸들러의 결과처럼 뷰를 찾아 그린다. 빈 `ModelAndView`면 상태 코드를 정하는 것처럼 할 일을 마친 것이라 화면을 그리지 않는다.

| 처리하는 방법 | 적는 자리 | 왜 |
|:----|:----|:---|
| `@ExceptionHandler` 메서드 | 컨트롤러. 여러 컨트롤러에 함께 쓰려면 `@ControllerAdvice` 클래스 | 예외의 타입으로 메서드를 고른다 |
| `@ResponseStatus`를 붙인 예외 | 예외 클래스 | 예외가 스스로 어느 상태 코드인지 말한다 |
| 스프링 MVC의 예외 | 적지 않아도 된다 | 405나 400에 맞는 예외를 기본 부품이 상태 코드로 바꾼다 |

3절의 `none`이 첫 줄이다. 이 메서드도 핸들러처럼 뷰 이름을 돌려준다. `@ResponseStatus`가 상태 코드를 404로 정한다. 그러지 않으면 화면은 오류인데 상태 코드는 200이다.

아무도 맡지 않은 예외는 `DispatcherServlet` 밖으로 나간다. 그다음은 서블릿 컨테이너의 일이다. 응답이 확정되기 전이라면 500으로 답하고, 맞는 오류 화면을 정해 두었으면 그리로 넘긴다.

이 길에 들어오지 않는 예외도 있다. `DispatcherServlet`이 묻는 것은 핸들러를 찾고 부르는 동안에 나온 예외다. 뷰가 그리다가 던진 예외는 묻지 않고 밖으로 내보낸다. 필터가 던진 예외도 `DispatcherServlet`의 바깥에서 났으므로 `@ExceptionHandler`에 오지 않는다.

---

## 6. 서블릿으로 등록하기

`DispatcherServlet`도 서블릿이라, 서블릿 컨테이너가 넘겨준 요청만 받는다. 어떤 주소에 등록하는지가 받는 요청을 정한다. 서블릿 컨테이너는 주소가 꼭 맞는 것, 앞부분이 가장 길게 맞는 것, 확장자가 맞는 것, `/`의 순서로 서블릿을 고른다.

| 주소 | 받는 요청 | 왜 |
|:----|:----|:---|
| `/` | 다른 서블릿이 맡지 않은 모든 주소 | 순서의 맨 끝이다. JSP는 확장자를 맡은 서블릿으로 간다 |
| `*.do` | 더 앞서는 매핑이 없고 `.do`로 끝나는 주소 | 다른 주소는 건드리지 않는다. 그 대신 주소에 확장자가 드러난다 |
| `/*` | 더 앞서는 매핑이 없는 모든 주소. `forward`로 넘긴 JSP도 | 앞부분을 견주는 매핑이라 확장자보다 앞선다. JSP로 넘긴 것이 `DispatcherServlet`으로 되돌아온다 |

`/*`에서 되돌아온 JSP는 맡을 핸들러가 없으면 404가 된다. 2절의 설정에서는 파일을 내주는 서블릿으로 다시 넘어가, JSP의 소스가 파일처럼 드러날 수도 있다.

`/`는 서블릿 컨테이너가 이미지나 스타일 시트 같은 파일을 내주는 서블릿을 두는 자리이기도 하다. `DispatcherServlet`이 그 자리를 차지하면 파일의 요청도 `DispatcherServlet`으로 온다. 맡을 핸들러가 없으니 404가 된다. 2절의 `configurer.enable()`은 다른 핸들러가 맡지 않은 요청을 서블릿 컨테이너의 그 서블릿으로 돌려보내는 핸들러를 맨 뒤에 더한다. 파일을 내주는 핸들러를 스프링에 따로 두는 방법도 있다.

`DispatcherServlet`은 초기화하면서 자기 스프링 컨테이너를 마련한다. 따로 정하지 않으면 `/WEB-INF` 아래에서 서블릿 이름에 `-servlet.xml`을 붙인 파일을 읽는다. 이름이 `app`이면 `app-servlet.xml`이다. 다른 XML 파일이나 2절의 `WebConfig` 같은 자바 설정을 읽게 하려면, 초기화 매개변수로 컨테이너의 종류와 설정의 위치를 알려 준다. 코드로 컨테이너를 만들어 `DispatcherServlet`의 생성자에 넘길 수도 있다.

스프링 컨테이너를 둘로 나누기도 한다. 애플리케이션이 시작할 때 하나를 만들어 서비스와 저장소를 두고, `DispatcherServlet`의 것에는 컨트롤러와 2절의 부품들을 둔다.

```text
┌─ 애플리케이션의 컨테이너 ────┐
│ 서비스, 저장소               │
└──────────────▲───────────────┘
               │ 없으면 찾아간다
┌──────────────┴───────────────┐
│ DispatcherServlet의 컨테이너 │
│ 컨트롤러, ViewResolver       │
└──────────────────────────────┘
```

찾는 길은 한쪽으로만 나 있다. 컨트롤러는 서비스를 받을 수 있지만, 서비스는 컨트롤러를 받을 수 없다. `DispatcherServlet`이 둘이거나 필터가 서비스를 써야 할 때, 함께 쓰는 빈을 한 번만 만들려고 이렇게 나눈다. `DispatcherServlet`이 하나라면 하나에 모두 두어도 된다.

---

## 7. 요청 하나를 따라가기

2절의 설정으로 `DispatcherServlet`을 `/`에 등록했다. 주문 하나가 적혀 있고, 브라우저가 `/orders/1`을 요청한다.

| 때 | 하는 일 | 왜 |
|:--|:-------|:---|
| 받기 | 서블릿 컨테이너가 `DispatcherServlet`을 고른다 | 이 주소를 맡은 다른 서블릿이 없다 |
| 찾기 | `HandlerMapping`이 `OrderController`의 `one`을 돌려준다 | `GET`이고 `/orders/{no}`에 맞는다 |
| 고르기 | 표시가 붙은 메서드를 부를 수 있는 `HandlerAdapter`를 고른다 | 핸들러의 모양이 메서드다 |
| 채우기 | 어댑터가 `1`을 `int`로 바꿔 `one`을 부른다 | `@PathVariable`이 붙은 매개변수다 |
| 업무 | `one`이 서비스에서 주문을 받아 `order`라는 이름으로 모델에 담는다 | 규칙은 서비스에 있다 |
| 뷰 찾기 | `ViewResolver`가 `/WEB-INF/views/order.jsp`로 넘길 뷰를 돌려준다 | 뷰 이름이 `order`다 |
| 그리기 | 뷰가 모델을 요청 속성으로 옮기고 JSP로 넘긴다 | JSP가 응답을 쓴다 |

`/orders/9`는 업무에서 갈라진다. 서비스가 예외를 던지고, `HandlerExceptionResolver`가 `none`을 찾아 부른다. 상태 코드는 404가 되고, 뷰 이름 `none`으로 뷰를 찾는 데부터 다시 같은 길이다.

흐름은 `DispatcherServlet`이 끝까지 쥐고 있었고(첫째 원리), 찾고 부르고 푸는 일은 저마다의 부품이 맡았으며(둘째 원리), `one`은 `order`라는 이름과 값만 돌려주었다(셋째 원리).

## 핵심 정리

| 개념 | 핵심 | 왜 |
|:-----|:-----|:---|
| 프론트 컨트롤러 | 여러 주소의 요청을 한 서블릿이 받는다 | 화면마다 되풀이되던 흐름을 한 번만 적는다 |
| `HandlerMapping` | 요청에 맞는 핸들러를 찾는다 | 주소를 어디에 적었는지 `DispatcherServlet`은 모른다 |
| `HandlerAdapter` | 핸들러를 부르고, 화면을 보여 줄 때는 결과를 `ModelAndView`로 맞춘다 | 핸들러의 모양이 저마다 다르다 |
| 모델과 뷰 이름 | 화면을 보여 줄 때 컨트롤러가 내놓는 결과 | 그리는 방법을 바꿔도 컨트롤러는 그대로다 |
| `ViewResolver`와 `View` | 이름을 뷰로 바꾸고, 뷰가 응답을 쓴다 | JSP가 아닌 것으로도 그릴 수 있다 |
| `HandlerExceptionResolver` | 핸들러를 찾고 부르다 나온 예외를 화면이나 상태 코드로 바꾼다 | 컨트롤러마다 `try`를 적지 않는다 |
| 기본 부품 | 매핑, 어댑터, 예외 처리, `ViewResolver` 가운데 빈이 하나도 없는 종류에만 쓴다 | 직접 등록한 것이 있으면 그것을 따른다 |

{{< callout type="info" >}}
**용어 정리**
- **프론트 컨트롤러**: 여러 요청을 먼저 받아 알맞은 곳에 나눠 주는 객체 하나를 두는 설계
- **핸들러**: 요청 하나를 맡아 처리하는 것. 객체일 수도 있고 메서드일 수도 있다
- **모델**: 화면에 넘길 이름과 값의 묶음
- **뷰**: 모델을 받아 응답을 쓰는 객체. JSP 파일 자체가 아니라, JSP로 넘기는 일을 하는 객체도 뷰다
- **인터셉터**: 핸들러를 부르기 전과 부른 뒤, 그리고 요청 처리가 끝난 뒤에 일을 끼우는 스프링 MVC의 부품
{{< /callout >}}
