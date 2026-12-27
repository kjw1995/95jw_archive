---
title: "23. 스프링 REST API 사용하기"
description: "화면 대신 데이터로 답하는 컨트롤러. 주소와 HTTP 메서드로 말하는 요청, 본문과 객체를 오가는 변환기, 상태 코드로 말하는 결과"
summary: "서블릿으로 데이터를 답해 보기, @RestController와 @PathVariable, HttpMessageConverter와 @RequestBody, ResponseEntity와 ProblemDetail"
date: 2026-03-24
weight: 23
aliases:
  - /education/java/web-programming/24-spring-rest-api/
---

화면을 그려 보내는 컨트롤러는 사람이 볼 것을 답한다. 휴대 전화의 앱이나 브라우저에서 도는 스크립트가 주문을 물을 때는 사정이 다르다. 화면은 그쪽이 그리므로 필요한 것은 주문의 내용뿐이고, 답을 읽는 것도 사람이 아니라 프로그램이다. 이 장은 데이터로 답하는 컨트롤러를 만든다. 자바 예의 클래스는 `com.example` 패키지에 둔다. `package`와 `import`는 줄인다. 원리는 셋이다.

첫째, **주소는 무엇인지를, HTTP 메서드는 무엇을 할지를 말한다.** 주소에 할 일을 적지 않으므로, 주소 하나로 읽고 고치고 지운다.

둘째, **오가는 것은 객체가 아니라 그것을 나타낸 데이터다.** 자바 객체와 본문 사이에는 변환기가 있다. 어느 변환기를 쓸지는 타입과 헤더를 보고 고른다.

셋째, **결과는 상태 코드로 말한다.** 부른 프로그램은 본문의 모양을 몰라도 요청이 되었는지 알 수 있다.

---

## 1. 서블릿으로 데이터 답하기

주문 하나를 데이터로 답하는 서블릿을 만들어 본다. 데이터의 형식은 JSON이다. 값을 글자로 적는 형식으로, 객체는 이름과 값을 짝지어 중괄호로, 여럿은 대괄호로 묶는다.

```java
record Order(int id, String item,
    int count) {}

@WebServlet("/hand/orders/*")
public class HandOrders
    extends HttpServlet {
  private final Map<Integer, Order>
    orders = Map.of(1,
      new Order(1, "pen", 2));

  @Override
  protected void doGet(
      HttpServletRequest request,
      HttpServletResponse response)
      throws IOException {
    String path = request.getPathInfo();
    int id = Integer.parseInt(
      path.substring(1));
    Order order = orders.get(id);
    if (order == null) {
      response.setStatus(404);
      return;
    }
    response.setContentType(
      "application/json");
    response.setCharacterEncoding(
      "UTF-8");
    response.getWriter().write(
      "{\"id\":" + order.id()
        + ",\"item\":\"" + order.item()
        + "\",\"count\":"
        + order.count() + "}");
  }
}
```

`/hand/orders/1`을 요청하면 `{"id":1,"item":"pen","count":2}`를 답한다. 짧은 예인데 손이 가는 데가 셋이다. 주소에서 번호를 잘라 수로 바꾸고, 객체를 글자로 적고, 없을 때의 상태 코드를 정한다. 허술한 데도 있다. 번호가 `x`면 예외가 나서 500이 되고, 상품 이름에 큰따옴표가 있으면 JSON이 깨진다.

| 손으로 한 일 | 스프링에서 맡는 것 | 왜 |
|:----|:----|:---|
| 주소를 잘라 번호를 꺼낸다 | `@GetMapping("/{id}")`과 `@PathVariable` | 주소의 모양에서 값을 꺼내고, 그 값을 매개변수에 넣는다 |
| 객체를 글자로 적는다 | `HttpMessageConverter` | 타입마다 적는 코드를 되풀이하지 않는다 |
| 상태 코드와 헤더를 정한다 | `ResponseEntity`와 예외 처리 | 메서드의 반환값과 예외가 결과를 말한다 |

---

## 2. 주소와 메서드로 말하기

첫째 원리다. API가 다루는 대상을 자원이라 한다. 주문 하나도, 주문들의 묶음도 자원이다. 자원마다 주소를 주고, 그 주소에 무엇을 할지는 HTTP가 정해 둔 메서드로 말한다. 이 장의 API는 다음과 같이 정한다. 쓰지 않는다는 것은 이 API가 그 요청을 받지 않는다는 뜻이다.

| 메서드 | `/api/orders` | `/api/orders/1` | 왜 |
|:----|:----|:----|:---|
| `GET` | 주문들을 읽는다 | 1번을 읽는다 | 읽기만 한다. 상태를 바꿔 달라는 뜻이 없다 |
| `POST` | 주문을 하나 더한다 | 쓰지 않는다 | 새 번호는 서버가 정하므로 묶음에 부탁한다 |
| `PUT` | 쓰지 않는다 | 1번을 보낸 것으로 바꾼다 | 바꿀 대상의 주소를 이미 안다 |
| `DELETE` | 쓰지 않는다 | 1번을 지운다 | 지울 대상의 주소를 이미 안다 |

`/deleteOrder?id=1`처럼 할 일을 주소에 적으면 일마다 주소가 생기고, 부르는 쪽은 그 이름을 하나하나 알아야 한다. 메서드로 말하면 처음 보는 주소라도 `GET`이 읽기라는 것은 안다. 부르는 프로그램과 서버 사이에 있는 것들도 이 약속을 본다. 캐시는 `GET`의 답을 간직했다가, 다시 확인하지 않고 써도 되는 동안에는 서버에 묻지 않고 다음 `GET`에 답할 수 있다. `POST`는 간직한 답으로 대신하지 못하고 서버까지 간다.

약속에는 다시 보내도 되는지도 들어 있다. 답이 오기 전에 연결이 끊기면 부른 쪽은 서버가 일을 했는지 모른다. `PUT`과 `DELETE`는 같은 요청을 여러 번 보내도 서버에 일으키려는 효과가 한 번 보낸 것과 같다. 이 성질을 멱등이라 한다. 그래서 다시 보내면 된다. 읽기만 하는 `GET`도 멱등이다. `POST`는 그런 약속이 없다. 다시 보내면 주문이 둘이 될 수 있다. 멱등은 답이 같다는 뜻이 아니다. 1번을 지운 다음 또 지우면 두 번째 답은 404일 수 있지만, 1번이 없다는 사실은 같다.

`PUT`은 자원을 어떤 상태로 바꿀지를 통째로 보낸다. 이 예에서는 상품과 수량을 함께 보내고, 번호는 주소가 말한다. 일부만 고칠 때는 고칠 것을 적어 보내는 `PATCH`라는 메서드가 있다. 목록을 추리는 기능을 더한다면 조건은 `/api/orders?item=pen`처럼 쿼리 문자열에 적는다.

REST는 웹처럼 여러 프로그램이 이어지는 시스템을 짓는 설계 양식이고, 지킬 것 여럿으로 이루어져 있다. 그 하나가, 자원마다 주소를 주고 어느 자원이든 같은 방법으로 표현을 주고받는 것이다. 표현은 자원의 상태를 나타낸 데이터이고, 이 장에서는 JSON이다. 무상태도 그 하나다. 주문 같은 자원의 상태는 서버가 간직하되, 요청의 뜻을 알려고 앞선 요청의 대화를 기억하고 있을 필요가 없게 한다. 이 장은 주소와 메서드와 표현에 머문다.

---

## 3. 컨트롤러로 옮기기

요청으로 받을 것의 모양과, 주문이 없을 때 던질 예외와, 주문을 간직하는 저장소다.

```java
record OrderRequest(String item,
    int count) {}

class NoOrderException
    extends RuntimeException {
  NoOrderException(int id) {
    super(id + "번 주문이 없다");
  }
}

@Repository
class OrderStore {
  private final Map<Integer, Order>
    orders =
      new ConcurrentSkipListMap<>();
  private final AtomicInteger last =
    new AtomicInteger();

  Order add(OrderRequest body) {
    int id = last.incrementAndGet();
    Order order = new Order(id,
      body.item(), body.count());
    orders.put(id, order);
    return order;
  }

  List<Order> all() {
    return List.copyOf(
      orders.values());
  }

  Order find(int id) {
    return must(id, orders.get(id));
  }

  Order replace(int id,
      OrderRequest body) {
    Order order = new Order(id,
      body.item(), body.count());
    must(id,
      orders.replace(id, order));
    return order;
  }

  void remove(int id) {
    must(id, orders.remove(id));
  }

  private Order must(int id,
      Order found) {
    if (found == null) {
      throw new NoOrderException(id);
    }
    return found;
  }
}
```

컨트롤러는 2절의 표를 그대로 옮긴 것이다.

```java
@RestController
@RequestMapping("/api/orders")
class OrderApi {
  private final OrderStore store;

  OrderApi(OrderStore store) {
    this.store = store;
  }

  @GetMapping
  List<Order> list() {
    return store.all();
  }

  @GetMapping("/{id}")
  Order one(
      @PathVariable("id") int id) {
    return store.find(id);
  }

  @PostMapping
  ResponseEntity<Order> add(
      @RequestBody OrderRequest body) {
    Order order = store.add(body);
    return ResponseEntity
      .created(URI.create(
        "/api/orders/" + order.id()))
      .body(order);
  }

  @PutMapping("/{id}")
  Order replace(
      @PathVariable("id") int id,
      @RequestBody OrderRequest body) {
    return store.replace(id, body);
  }

  @DeleteMapping("/{id}")
  @ResponseStatus(HttpStatus.NO_CONTENT)
  void remove(
      @PathVariable("id") int id) {
    store.remove(id);
  }
}
```

`@RestController`는 `@Controller`와 `@ResponseBody`를 품은 표시다. `@Controller`의 메서드가 문자열을 돌려주면 뷰의 이름으로 읽는다. `@ResponseBody`가 있으면 `Order` 같은 반환값을 본문에 적고, 뷰를 찾지 않는다. 메서드마다 붙이는 대신 클래스에 한 번 붙인 것이다. `ResponseEntity`를 돌려주면 그 안의 상태 코드와 헤더를 적용하고, 담긴 것을 본문에 적는다. 화면을 그리는 컨트롤러와 데이터를 답하는 컨트롤러는 한 애플리케이션에 함께 있어도 된다.

`@PathVariable`은 `{id}` 자리에 온 글자를 매개변수의 타입으로 바꿔 넣는다. `/{id}`는 주소의 한 자리를 요구한다. 번호가 빠진 `/api/orders`는 이 모양에 맞지 않고, `list`에 맞는다.

| 요청 | 일어나는 일 | 왜 |
|:----|:----|:---|
| `GET /api/orders/1` | `one(1)` | `{id}` 자리의 글자가 수로 바뀐다 |
| `GET /api/orders/x` | 400 | `x`를 `int`로 바꿀 수 없다. 메서드는 불리지 않는다 |
| `GET /api/orders` | `list()` | 번호가 없으면 묶음의 주소다 |
| `PATCH /api/orders/1` | 405 | 주소는 맞는데 그 메서드를 맡은 것이 없다 |

`{id}`라고 적고 `@PathVariable("no")`로 받으면 요청이 올 때 500이 된다. 요청이 아니라 코드가 어긋났기 때문이다. 이름은 컴파일할 때 견주지 않는다.

---

## 4. 본문과 객체 사이

둘째 원리다. `one`은 `Order`를 돌려주는데 나가는 것은 바이트다. 그 사이의 일은 `HttpMessageConverter`가 맡는다. 본문을 읽어 객체로 만들고, 객체를 본문으로 적는 부품이다. 스프링은 변환기를 여럿 가지고 있다가 하나를 고른다. 이 장은 `@EnableWebMvc`가 마련한 것을 쓴다.

```text
 요청 본문               응답 본문
 {"item":"pen",...}      {"id":1,...}
     │                       ▲
     ▼ Content-Type          │ Accept
┌────────────────────────────┴─┐
│    HttpMessageConverter      │
└────┬───────────────────────┬─┘
     │                       ▲
     ▼                       │
 OrderRequest              Order
  @RequestBody       @ResponseBody
```

`OrderApi`처럼 매핑에 형식을 따로 정하지 않았을 때는 다음과 같이 고른다. 부르는 쪽이 받을 형식을 알리고 서버가 그것을 보고 답의 형식을 고르는 일을 내용 협상이라 한다.

| 때 | 고르는 근거 | 맞는 것이 없으면 | 왜 |
|:----|:----|:----|:---|
| 요청을 읽을 때 | `Content-Type` 헤더와 매개변수의 타입 | 415 | 보낸 형식을 읽을 줄 모른다 |
| 응답을 적을 때 | `Accept` 헤더와 돌려준 값의 타입 | 406 | 받겠다는 형식으로 적을 줄 모른다 |

JSON을 다루는 변환기는 스프링이 아는 JSON 라이브러리가 클래스 경로에 있을 때 등록된다. 이 장은 그 가운데 잭슨을 쓰는 변환기를 기본 설정으로 둔 경우를 말한다. 라이브러리가 하나도 없으면 `Order`를 적을 변환기가 없어 406이, JSON을 보낸 요청에는 415가 나온다. 번호만 보면 요청이 잘못된 것 같지만 서버에 변환기가 없는 것이다.

문자열은 다르게 다뤄진다. `String`을 돌려주면 JSON 변환기가 아니라 문자열 변환기가 앞서 맡아, 글자를 있는 그대로 적는다.

| 돌려준 것 | 나가는 본문 | 왜 |
|:----|:----|:---|
| `Order` | `{"id":1,...}` | 레코드가 가진 칸의 이름과 값을 적는다 |
| `List<Order>` | `[{...},{...}]`. 비었으면 `[]` | 여럿은 대괄호로 묶는다 |
| `String` | 문자열의 내용 그대로 | JSON의 문자열로 만드는 따옴표를 더하지 않는다. `pen`은 JSON으로 읽을 수 없다 |
| `null` | 빈 본문에 200 | 없다는 뜻이 상태 코드에 드러나지 않는다 |

게다가 문자열 변환기가 형식을 `text/plain`으로 적을 때 쓰는 기본 인코딩은 한글을 담지 못한다. 인코딩을 고치는 것과 JSON으로 적는 것은 다른 일이다. 알릴 것이 있으면 이름을 붙여 객체에 담고, 성공했다는 것은 상태 코드로 말한다.

`@RequestBody`는 본문 전체를 객체 하나로 읽는다. 폼의 값을 받는 `@RequestParam`이나 `@ModelAttribute`와는 읽는 자리가 다르다. 둘은 이름과 값으로 나뉜 요청 매개변수에서 찾고, JSON 본문은 요청 매개변수가 되지 않는다. 본문은 한 번 흘러가는 바이트라 `@RequestBody`를 둘로 나눠 받을 수도 없다. `Content-Type`은 `application/json`인데 본문과 객체가 꼭 맞지 않을 때의 답은 다음과 같다.

| 온 본문 | 되는 일 | 왜 |
|:----|:----|:---|
| `{"item":"pen","count":"x"}` | 400 | `x`를 수로 바꿀 수 없다 |
| 비었거나 JSON의 문법이 깨졌다 | 400 | 본문은 따로 정하지 않으면 꼭 있어야 하고, 읽을 수 있어야 한다 |
| `{"item":"pen"}` | `count`가 0이다 | 이 변환기는 빠진 칸을 오류로 보지 않는다. `int`에는 0이, 객체에는 `null`이 남는다 |
| `{"itme":"pen","count":2}` | `item`이 `null`이다 | 이 변환기는 모르는 이름을 지나친다 |

뒤의 둘은 조용히 지나간다. 변환기가 살피는 것은 글자를 값으로 바꿀 수 있는지이지, 값이 업무에 맞는지가 아니다. 빠진 것과 0을 가르려면 `Integer`로 받는다. 그다음에 있어야 할 것이 있는지를 따로 살핀다.

{{< callout type="warning" >}}
변환기는 레코드의 칸이나 게터처럼 객체가 밖에 내놓은 값을 찾아 적는다. 회원을 나타내는 객체를 그대로 돌려주면 비밀번호까지 나갈 수 있다. 저장에 쓰는 타입을 답에도 쓰면, 저장하는 모양을 바꿀 때 API의 모양도 바뀔 수 있다. 받을 때도 같다. `OrderRequest`에 `id`가 없는 것은 번호를 서버가 정하기 때문이다. 주고받을 것만 담은 타입을 따로 두면, 보일 것과 받을 것을 그 타입이 말한다.
{{< /callout >}}

---

## 5. 결과를 상태 코드로 말하기

셋째 원리다. `Order`나 `List<Order>`를 돌려주고 상태 코드를 따로 정하지 않으면 200으로 나간다. 다른 것을 말하려면 `ResponseEntity`에 상태 코드와 헤더와 본문을 함께 담는다. 상태 코드가 정해져 있고 헤더가 필요 없으면 메서드에 `@ResponseStatus`를 붙여도 된다.

| 메서드 | 성공의 답 | 함께 가는 것 | 왜 |
|:----|:----|:----|:---|
| `list`, `one` | 200 | 읽은 것 | 물은 것이 본문에 있다 |
| `add` | 201 | `Location` 헤더에 새 주문의 주소, 본문에 새 주문 | 번호는 서버가 정했으므로 부른 쪽은 모른다 |
| `replace` | 200 | 바뀐 주문 | 고친 결과를 다시 묻지 않아도 된다 |
| `remove` | 204 | 본문 없음 | 지웠으니 보일 것이 없다 |

예의 `Location`은 애플리케이션이 `/`에 놓였다고 보고 적은 것이다. 다른 컨텍스트 경로에 놓이면 그 경로를 앞에 붙인다.

실패인데 200으로 답하고 본문에 `실패`라고 적으면, 상태 코드를 보는 프로그램은 성공으로 읽는다. 본문을 읽어야 실패를 안다면, 부르는 쪽은 API마다 다른 그 규칙을 알고 있어야 한다.

상태 코드의 첫 자리는 결과의 부류를 가른다. 2는 되었다는 것이고, 4는 요청에 문제가 있다는 것이고, 5는 서버가 해내지 못했다는 것이다. 처음 보는 번호라도 첫 자리로 어느 부류인지 안다.

---

## 6. 실패를 말하기

`OrderApi`에는 주문이 없을 때의 코드가 없다. `OrderStore`가 예외를 던지고, 예외를 상태 코드로 바꾸는 일은 한곳에 모은다.

```java
@RestControllerAdvice
class ApiErrors extends
    ResponseEntityExceptionHandler {
  @ExceptionHandler(
    NoOrderException.class)
  ProblemDetail none(
      NoOrderException e) {
    return ProblemDetail
      .forStatusAndDetail(
        HttpStatus.NOT_FOUND,
        e.getMessage());
  }
}
```

`@RestControllerAdvice`는 여러 컨트롤러에 함께 쓰는 예외 처리에 `@ResponseBody`를 더한 표시다. `ProblemDetail`은 HTTP API의 오류를 담는 표준 형식을 나타낸다. 이것을 돌려주면 스프링은 여기에 적은 번호를 응답의 상태 코드로 쓴다. `Content-Type`은 `application/problem+json`이 되어, 주문이 아니라 오류의 설명이라는 것까지 헤더가 말한다. `Accept`에 맞는 형식이 없으면 스프링은 이 형식으로 다시 고른다. 그래서 `application/json`만 받겠다고 한 요청에도 406이 아니라 404와 설명이 간다.

```text
{
  "type": "about:blank",
  "title": "Not Found",
  "status": 404,
  "detail": "9번 주문이 없다",
  "instance": "/api/orders/9"
}
```

`NoSuchElementException`처럼 여러 곳에서 나는 예외를 404로 바꾸면, 주문과 상관없는 코드의 잘못까지 404가 된다. 주문이 없다는 뜻만 담은 예외를 따로 만든 까닭이다.

`ResponseEntityExceptionHandler`를 상속한 까닭은 스프링 MVC가 스스로 던지는 예외에 있다. 번호를 바꾸지 못한 400이나 405 같은 것이다. 아무도 맡지 않으면 스프링의 기본 부품이 상태 코드와 필요한 헤더를 정하고 서블릿 컨테이너의 오류 처리에 넘긴다. JSON을 기다리던 프로그램에 HTML로 된 오류 화면이 갈 수 있다. 상속하면 이것들도 `ProblemDetail`로 나간다.

| 실패 | 상태 코드 | 정하는 곳 | 왜 |
|:----|:----|:----|:---|
| 읽을 수 없는 본문, 바꿀 수 없는 번호 | 400 | 스프링 MVC | 메서드를 부르기 전에 안다 |
| 인증 정보가 없거나 맞지 않는다 | 401 | 인증을 맡은 코드 | 맞는 인증 정보를 보내면 달라질 수 있다. 어떻게 인증할지를 `WWW-Authenticate` 헤더로 알린다 |
| 요청은 알아들었는데 허락하지 않는다 | 403 | 권한을 살피는 코드 | 같은 인증 정보로 다시 보내도 허락되지 않는다 |
| 그런 주문이 없다 | 404 | 위의 `none` | 저장소를 보아야 안다 |
| 요청은 맞는데 재고가 없다 | 409 | 업무의 예외를 받는 메서드 | 자원의 상태와 부딪친다. 상태가 바뀌면 될 수 있다 |
| 예상하지 못한 예외 | 500 | 맡은 것이 없으면 서블릿 컨테이너 | 서버가 요청을 해내지 못했다 |

마지막 줄은 `ApiErrors`가 맡지 않는다. 이것까지 `ProblemDetail`로 답하려면 `Exception`을 받는 메서드를 하나 더 둔다. 그때 예외의 메시지를 그대로 담으면 테이블의 이름 같은 내부가 드러날 수 있다. 서버에서 원인을 찾는 데 쓸 것과 부른 쪽에 알릴 것은 다르다.

{{< callout type="info" >}}
범위를 정하지 않으면 화면을 그리는 컨트롤러에서 난 예외도 이것이 맡을 수 있다. 오류 화면 대신 JSON이 나간다. `@RestControllerAdvice(annotations = RestController.class)`로 좁히면 데이터를 답하는 컨트롤러의 예외만 맡는다. 그 대신 맡을 컨트롤러가 정해지기 전에 난 404와 405는 맡지 않는다.
{{< /callout >}}

---

## 7. 브라우저에서 부르기

HTML의 폼은 `GET`과 `POST`만 보내고, 본문도 JSON이 아니다. 이 API는 스크립트로 부른다.

```javascript
const answer = await fetch(
  "/api/orders", {
    method: "POST",
    headers: { "Content-Type":
      "application/json" },
    body: JSON.stringify(
      { item: "pen", count: 2 })
  });
if (answer.ok) {
  const order = await answer.json();
  console.log(order.id);
}
```

자바스크립트 객체도 그대로 나가지 않는다. `JSON.stringify`가 글자로 적고, `Content-Type`이 그 형식을 알린다. 헤더를 빼면 글자를 보낸 것으로 알려져 415가 된다. `fetch`는 404나 500이 와도 예외를 내지 않는다. 답은 왔기 때문이다. 그래서 `ok`로 상태 코드가 200번대인지 본다. 셋째 원리가 부르는 쪽에서 쓰이는 자리다.

스크립트 없이 폼으로 `PUT`과 `DELETE`를 말해야 할 때는 `HiddenHttpMethodFilter`를 쓴다. 폼에 숨긴 칸을 하나 둔다.

```jsp
<form method="post"
    action="/api/orders/1">
  <input type="hidden"
    name="_method" value="delete">
  <button>지우기</button>
</form>
```

브라우저가 보내는 것은 `POST`다. 필터가 `_method`를 읽어, 메서드가 `DELETE`라고 답하는 요청으로 감싸 다음으로 넘긴다. 컨트롤러의 메서드를 고르기 전에 바꿔야 하므로 필터가 맡는다. `POST`에서만 듣는다. `GET`에서도 들으면 링크를 여는 것만으로 지울 수 있게 된다. 바뀌는 것은 메서드이고 본문의 형식은 폼 그대로다. `remove`는 본문을 읽지 않으므로 이 폼으로도 불린다. `replace`는 JSON을 받으므로 `_method`를 `put`으로 바꿔도 415가 된다. 또 204를 받은 브라우저는 보던 화면을 그대로 둔다. 폼에는 일을 마치고 다른 화면으로 보내는 컨트롤러가 어울린다.

---

## 8. 요청 하나를 따라가기

주문이 하나 있고, 프로그램이 `PUT /api/orders/1`에 `{"item":"pen","count":5}`를 보낸다. `Content-Type`과 `Accept`는 `application/json`이다.

| 차례 | 하는 일 | 왜 |
|:--|:-------|:---|
| 고르기 | `/{id}`이고 `PUT`인 `replace`를 고른다 | 같은 주소에 메서드가 셋이다 |
| 번호 | `1`을 `int`로 바꾼다 | `@PathVariable`이 붙었다 |
| 읽기 | JSON 변환기가 본문으로 `OrderRequest`를 만든다 | `Content-Type`과 타입이 맞는다 |
| 업무 | 1번 주문을 바꾼다 | 있는 번호다 |
| 적기 | 돌려준 `Order`를 JSON으로 적는다 | 뷰를 찾지 않고, `Accept`에 맞게 적을 변환기가 있다 |
| 답하기 | 200과 바뀐 주문이 나간다 | 상태 코드를 따로 말하지 않았다 |

같은 요청을 다시 보내도 1번 주문은 그대로 펜 다섯이다. `/api/orders/9`에 보냈다면 업무에서 예외가 나고, `none`이 404와 `ProblemDetail`로 바꾼다. 본문이 깨졌다면 읽기에서 멈춰 400이 되고, `replace`는 불리지 않는다. `Accept`에 적을 수 없는 형식만 있었다면 다르다. 적기는 업무 다음이라, 주문은 바뀌고도 406이 나간다. 실패라는 답이 서버가 아무 일도 하지 않았다는 뜻은 아니다.

주소는 1번 주문만 가리켰고 바꾸라는 말은 메서드가 했으며(첫째 원리), 객체와 본문 사이는 변환기가 오갔고(둘째 원리), 되었는지는 본문을 읽기 전에 상태 코드로 알 수 있다(셋째 원리).

## 핵심 정리

| 개념 | 핵심 | 왜 |
|:-----|:-----|:---|
| 자원과 메서드 | 자원에 주소를 주고 정해진 메서드로 표현을 주고받는다. REST가 정한 것의 하나다 | 처음 보는 주소라도 메서드의 뜻은 같다 |
| 멱등 | 같은 요청을 여러 번 보내도 일으키려는 효과가 한 번과 같다 | 답을 못 받았을 때 다시 보낼 수 있다 |
| `@RestController` | 돌려준 값을 본문에 적는 컨트롤러 | 뷰를 찾지 않는다 |
| `@PathVariable` | 주소의 한 자리를 값으로 바꿔 넣는다 | 자원을 가리키는 값은 주소에 있다 |
| `HttpMessageConverter` | 본문과 객체 사이를 오간다 | 타입과 헤더를 보고 고른다 |
| `@RequestBody` | 본문 전체를 객체 하나로 읽는다 | JSON 본문은 요청 매개변수가 되지 않는다. 값이 업무에 맞는지는 따로 살핀다 |
| `ResponseEntity` | 상태 코드와 헤더와 본문을 함께 돌려준다 | 결과를 200 말고 다른 것으로도 말한다 |
| `ProblemDetail` | 오류를 표준 형식으로 답한다 | 실패도 프로그램이 읽는다 |

{{< callout type="info" >}}
**용어 정리**
- **자원**: API가 다루는 대상. 주문 하나도, 주문들의 묶음도 자원이다
- **표현**: 자원의 상태를 나타낸 데이터. 같은 자원을 JSON으로도 HTML로도 나타낼 수 있다
- **JSON**: 객체와 목록과 값을 글자로 적는 데이터 형식
- **REST API**: REST의 방식에 맞춰 만든, 프로그램이 부르는 창구
- **내용 협상**: 부르는 쪽이 받을 형식을 알리고 서버가 그것을 보고 답의 형식을 고르는 일
{{< /callout >}}
