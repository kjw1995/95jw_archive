---
title: "08. 서블릿의 필터와 리스너"
description: "서블릿을 고치지 않고 일을 더하는 방법. 요청에 끼어드는 필터와 그 차례, 일이 일어났음을 알려 받는 리스너"
summary: "Filter와 FilterChain, 필터의 매핑과 차례, ServletContextListener와 HttpSessionListener"
date: 2026-02-22
weight: 8
---

로그인했는지 확인하는 일은 회원의 화면마다 필요하다. 서블릿마다 같은 코드를 적으면 하나쯤 빠뜨리기 쉽고, 규칙이 바뀌면 모두 고쳐야 한다. 애플리케이션이 시작할 때 한 번 할 일처럼 어느 서블릿의 것도 아닌 일도 있다. 이 장은 이런 일을 서블릿 밖에 두는 두 방법, 필터와 리스너를 본다. 자바 예의 클래스는 `com.example` 패키지에 둔다. `package`와 `import`는 줄이고 접근 제어자는 필요한 것만 남긴다. 원리는 셋이다.

첫째, **필터는 요청이 지나는 길에 끼어든다.** 서블릿에 닿기 전에 일하고, 넘길지 말지를 정하고, 돌아온 뒤에 다시 일한다. 서블릿은 필터가 있는지 모른다.

둘째, **맞는 필터는 모두 차례로 늘어선다.** 요청을 맡는 서블릿은 하나지만 필터는 여럿이 겹칠 수 있다. 앞의 것이 넘겨야 다음 것이 돌므로, 어느 것이 바깥에 서느냐에 따라 결과가 달라진다.

셋째, **리스너는 일이 일어났다는 알림을 받는다.** 애플리케이션이 시작하고 세션이 끝나는 것처럼, 컨테이너가 벌이는 일의 앞뒤에 할 일을 적는다.

---

## 1. 서블릿 밖에 두는 일

| 견줄 것 | 필터 | 리스너 | 왜 |
|:----|:----|:----|:---|
| 불리는 때 | 맞는 요청에서 차례가 왔을 때 | 정한 일이 일어날 때 | 필터는 길목에, 리스너는 사건에 걸려 있다 |
| 흐름을 바꾸기 | 넘기지 않고 끝낼 수 있다 | 넘기고 말고가 없다 | 필터는 다음 차례를 직접 부르고, 리스너는 알림만 받는다 |
| 맞는 일 | 여러 주소에 걸친 확인과 기록 | 자원을 마련하고 놓기, 세션 세기 | 요청의 흐름에 끼어들 일인지, 일어난 일을 알려 받아 할 일인지의 차이다 |

등록해 둔 필터와 리스너는 컨테이너가 만들고 부른다. 등록하면 서블릿의 코드를 고치지 않아도 일이 더해지고, 등록을 빼면 사라진다.

---

## 2. 필터

```text
      브라우저
       │    ▲
       ▼    │
┌──────────────────┐
│ 시간 재기        │
│ ┌──────────────┐ │
│ │ 로그인 확인  │ │
│ │ ┌──────────┐ │ │
│ │ │ 서블릿   │ │ │
│ │ └──────────┘ │ │
│ └──────────────┘ │
└──────────────────┘
```

필터는 줄지어 서 있다기보다 서로를 감싼다. 바깥 필터가 안쪽을 부르고, 안쪽이 돌아오면 바깥의 나머지가 돈다. 다음은 회원의 화면 앞에서 로그인을 확인하는 필터다. 세션에 `memberId`가 있으면 로그인한 것으로 본다.

```java
@WebFilter(filterName = "member",
  urlPatterns = "/member/*")
public class MemberFilter
    extends HttpFilter {
  @Override
  protected void doFilter(
      HttpServletRequest request,
      HttpServletResponse response,
      FilterChain chain)
      throws ServletException,
        IOException {
    HttpSession session =
      request.getSession(false);
    if (session == null
        || session.getAttribute(
          "memberId") == null) {
      response.sendRedirect(
        request.getContextPath()
          + "/login");
      return;
    }
    chain.doFilter(request, response);
  }
}
```

`FilterChain`은 남은 길이다. `chain.doFilter`를 부르면 다음 필터로 가고, 남은 필터가 없으면 서블릿이 불린다. 부르지 않으면 거기서 끝이다. 서블릿은 요청이 왔다는 것도 모르므로, 그때의 응답은 필터가 만들어야 한다. 위에서는 로그인 화면으로 보내는 것이 응답이다.

`HttpFilter`는 `Filter` 인터페이스를 HTTP에 맞게 구현해 둔 클래스다. 요청과 응답을 HTTP의 타입으로 받게 해 준다.

다음은 걸린 시간을 적는 필터다. 넘기기 전과 돌아온 뒤에 모두 일한다.

```java
@WebFilter(filterName = "time",
  urlPatterns = "/*")
public class TimeFilter
    extends HttpFilter {
  @Override
  protected void doFilter(
      HttpServletRequest request,
      HttpServletResponse response,
      FilterChain chain)
      throws ServletException,
        IOException {
    long start = System.nanoTime();
    try {
      chain.doFilter(
        request, response);
    } finally {
      long ms = (System.nanoTime()
        - start) / 1_000_000;
      getServletContext().log(
        request.getRequestURI()
          + " " + ms + "ms");
    }
  }
}
```

안쪽에서 처리하지 않은 예외는 `chain.doFilter`를 부른 쪽으로 올라온다. 기록을 `finally`에 두면 예외로 끝날 때도 걸린 시간이 남는다.

| 자리 | 맞는 일 | 왜 |
|:----|:----|:---|
| 넘기기 전 | 자격 확인, 요청의 문자 인코딩 정하기 | 서블릿이 요청을 읽기 전이어야 한다 |
| 넘기지 않기 | 돌려보내기, 거절하기 | 서블릿이 돌지 않아야 한다 |
| 돌아온 뒤 | 시간과 결과를 적기 | 일이 끝나야 알 수 있다 |

돌아온 뒤에 응답을 고치는 일은 생각처럼 되지 않을 수 있다. 서블릿이 적은 것이 이미 나갔으면 상태 코드와 헤더는 바뀌지 않는다. 본문을 줄이거나 바꾸려면 넘기기 전에 손을 써야 한다. 원래 응답 대신 그것을 감싼 객체를 넘기는 것이다. `HttpServletResponseWrapper`는 받은 호출을 원래 응답에 그대로 전하는 클래스다. 이것을 상속해 `getWriter`와 `getOutputStream`이 다른 곳에 쓰도록 재정의하면, 서블릿이 적은 본문을 거기에 모을 수 있다. 필터는 돌아온 뒤에 모인 것을 고쳐 원래 응답에 적는다. 요청도 같은 방법으로 감쌀 수 있다.

---

## 3. 어떤 요청에 끼어드나

주소의 모양은 서블릿의 URL 패턴과 같은 방법으로 적는다. 고르는 방법은 다르다.

| 견줄 것 | 서블릿 | 필터 | 왜 |
|:----|:----|:----|:---|
| 맞는 것이 여럿이면 | 가장 꼭 맞는 하나 | 모두 체인에 든다 | 응답을 만드는 쪽은 하나여야 하고, 덧붙이는 일은 겹쳐도 된다 |
| 모두에 걸기 | 남는 요청을 `/`가 맡는다 | `/*` | 필터의 `/*`는 다른 필터의 몫을 빼앗지 않는다 |
| 이름으로 걸기 | 없다 | 서블릿의 이름을 적어 그 서블릿에 건다 | 주소가 바뀌어도 따라간다 |

`/*`에 건 필터는 그림이나 스타일 같은 파일의 요청에도 돈다. `/member/*`는 `/member`에도 맞는다. 로그인 화면이 로그인을 확인하는 필터에 걸리면, 로그인 화면으로 보내는 일이 끝없이 되풀이된다. 예에서 `/login`이 `/member/*` 밖에 있는 까닭이다.

둘째 원리다. 차례가 바뀌면 뜻도 바뀐다. 시간 재기가 바깥이면 로그인 화면으로 돌려보낸 요청도 시간이 적히고, 로그인 확인이 바깥이면 적히지 않는다. 애노테이션에는 차례를 적는 자리가 없다. 정하려면 `web.xml`의 `<web-app>` 안에 매핑을 차례대로 적는다.

```xml
<filter-mapping>
  <filter-name>time</filter-name>
  <url-pattern>/*</url-pattern>
</filter-mapping>
<filter-mapping>
  <filter-name>member</filter-name>
  <url-pattern>/member/*</url-pattern>
</filter-mapping>
```

애노테이션에 적은 이름과 같은 이름을 쓰면 같은 필터를 말하는 것이 되고, 여기에 적은 주소가 애노테이션의 주소를 대신한다. `filterName`을 적지 않으면 패키지를 포함한 클래스 이름이 이름이 된다. 같은 클래스를 애노테이션과 `<filter>`에 다른 이름으로 등록하면 필터 둘이 된다. 두 매핑이 모두 맞으면 한 요청에서 같은 일을 두 번 할 수 있다. 주소로 건 것이 먼저 적은 차례대로 서고, 서블릿의 이름으로 건 것이 그 안쪽에 선다.

따로 적지 않으면 필터는 밖에서 들어온 요청에만 돈다. 서버 안에서 넘긴 것에도 돌게 하려면 `@WebFilter`의 `dispatcherTypes`나 `web.xml`의 `<dispatcher>`에 거는 때를 적는다.

| `DispatcherType` | 거는 때 | 왜 |
|:----|:----|:---|
| `REQUEST` | 밖에서 들어온 요청. 적지 않으면 이것이다 | 서버 안에서 다시 넘긴 것과 구분한다 |
| `FORWARD`, `INCLUDE` | 서버 안에서 넘기거나 끼워 넣을 때 | 바뀐 경로에 맞는 필터를 다시 찾는다 |
| `ERROR` | 오류 화면으로 넘길 때 | 오류 화면에도 필요한 일이 있다 |
| `ASYNC` | 비동기로 처리하던 요청을 `AsyncContext`의 `dispatch`로 다시 넘길 때 | 처음 들어온 때와 다시 넘긴 때를 구분한다 |

{{< callout type="warning" >}}
예의 `MemberFilter`는 `REQUEST`에만 걸려 있어, 다른 주소의 서블릿이 `/member/orders`로 `forward`한 요청을 확인하지 않는다. 필터는 길목을 지키는 것이지 자원 자체를 지키는 것이 아니다. 같은 자원에 닿더라도 들어온 길에 따라 확인을 거치지 않을 수 있다.
{{< /callout >}}

---

## 4. 필터가 사는 동안

컨테이너는 애플리케이션을 시작할 때 등록한 필터마다 객체를 하나 만들고 `init`을 부른다. 요청마다 새로 만들지 않는다. 내릴 때 `destroy`를 부른다. `init`과 `destroy`는 할 일이 있을 때만 재정의한다. `HttpFilter`를 상속했으면 매개변수가 없는 `init()`을 재정의한다.

| 자리 | 불리는 때 | 왜 |
|:----|:----|:---|
| `init` | 첫 요청을 받기 전에 한 번 | 설정값을 읽어 둔다 |
| `doFilter` | 체인에서 차례가 올 때마다 | 요청이 겹치면 여러 스레드가 같은 객체를 함께 쓴다 |
| `destroy` | 애플리케이션을 내릴 때 한 번. 돌고 있는 `doFilter`가 끝나기를 정해진 시간까지 기다린다 | 필터가 연 것을 놓는다 |

객체 하나를 여러 요청이 함께 쓰므로 요청마다 다른 값을 필드에 두면 섞인다. `TimeFilter`의 `start`가 필드였다면, 앞 요청이 도는 동안 뒤에 온 요청이 시작 시각을 덮어쓸 수 있다. 지역 변수에 두거나, 뒤에서도 써야 하면 요청의 속성에 담는다.

---

## 5. 리스너

셋째 원리다. 알림의 종류마다 인터페이스가 있다. 등록해 두는 리스너는 컨테이너가 부를 메서드를 구현하고 `@WebListener`를 붙이거나 `web.xml`의 `<listener>`에 적는다.

| 인터페이스 | 알리는 일 | 왜 |
|:-----|:----|:---|
| `ServletContextListener` | 애플리케이션이 시작하고 끝난다 | 모든 요청보다 먼저이고 모든 요청보다 나중이다 |
| `HttpSessionListener` | 세션이 생기고 끝난다 | 새 요청이 없어도 시간이 지나면 끝난다 |
| `ServletRequestListener` | 요청이 들어오고 나간다 | 필터보다 바깥이다 |
| 이름이 `AttributeListener`로 끝나는 것 | 속성을 더하고 바꾸고 뺀다 | 어느 코드가 바꾸었든 알 수 있다 |
| `HttpSessionBindingListener` | 이 객체가 세션에 담기고 빠진다 | 담기는 객체가 구현한다. 등록하지 않는다 |

마지막 것은 방향이 다르다. 앞의 것은 밖에서 지켜보는 쪽이고, 이것은 담기는 객체가 자기 일을 알려 받는다. 다른 값으로 바뀔 때도, 세션이 끝날 때도 빠진 것으로 알려 준다.

다음은 애플리케이션이 함께 쓸 스레드 풀을 마련하고 놓는 리스너다.

```java
@WebListener
public class WorkerListener
    implements ServletContextListener {
  ExecutorService workers;

  @Override
  public void contextInitialized(
      ServletContextEvent event) {
    workers =
      Executors.newFixedThreadPool(2);
    event.getServletContext()
      .setAttribute(
        "workers", workers);
  }

  @Override
  public void contextDestroyed(
      ServletContextEvent event) {
    workers.shutdown();
  }
}
```

`contextInitialized`는 필터와 서블릿이 초기화되기 전에 불린다. 그래서 어느 필터나 서블릿이든 `workers`가 있다고 보고 꺼내 쓸 수 있다. `contextDestroyed`는 그것들이 모두 정리된 뒤에 불린다. 쓰는 쪽이 다 사라진 다음에 놓는 것이다.

놓는 일은 컨테이너가 대신해 주지 않는다. 애플리케이션이 만든 스레드는 컨테이너가 모르는 것이라, 그대로 두면 애플리케이션을 내린 뒤에도 남는다. 남은 스레드가 이전 클래스를 붙들고 있으면 메모리도 돌려받지 못한다. `shutdown`을 부르면 풀은 새 일을 받지 않고, 맡은 일을 마친 뒤 스레드를 끝낸다. 그때까지 기다려 주지는 않으므로 `contextDestroyed`가 돌아간 뒤에도 맡은 일이 이어질 수 있다.

리스너가 여럿이면 `web.xml`에 적은 차례로 시작을 알리고, 끝은 거꾸로 알린다. 뒤에 마련한 것이 앞에 마련한 것을 쓸 수 있으므로, 놓을 때는 뒤의 것부터 놓는다. 애노테이션만으로는 차례가 정해지지 않는다. 알림을 받는 쪽이라고 해서 흐름에 영향이 없는 것은 아니다. 시작을 알려 받는 리스너가 예외를 던지면 애플리케이션이 요청을 받지 못할 수 있다.

---

## 6. 세션 세기

```java
@WebListener
public class SessionCounter
    implements ServletContextListener,
      HttpSessionListener {
  final AtomicInteger count =
    new AtomicInteger();

  @Override
  public void contextInitialized(
      ServletContextEvent event) {
    event.getServletContext()
      .setAttribute(
        "sessionCount", count);
  }

  @Override
  public void sessionCreated(
      HttpSessionEvent event) {
    count.incrementAndGet();
  }

  @Override
  public void sessionDestroyed(
      HttpSessionEvent event) {
    count.decrementAndGet();
  }
}
```

한 클래스가 두 알림을 받는다. 컨테이너는 이 클래스의 객체를 하나 만들어 두 가지로 모두 쓴다. 세션은 여러 요청에서 한꺼번에 생길 수 있으므로 `int`를 1씩 늘리면 빠지는 수가 생긴다. `AtomicInteger`를 쓴 까닭이다.

이 수는 생겼다는 알림에서 끝났다는 알림을 뺀 것이다. 접속한 사람의 수와는 다르다.

| 어긋나는 까닭 | 생기는 일 | 왜 |
|:----|:----|:---|
| 세션이 생긴 뒤 브라우저를 닫은 사람 | 떠난 뒤에도 센다 | 떠난 것을 알 수 없어 유효 시간이 지나야 끝난다 |
| 세션 ID를 돌려보내지 않는 쪽 | 세션을 만드는 요청마다 하나씩 는다 | 앞의 세션을 찾지 못해 새로 만든다 |
| 로그인하지 않은 세션 | 함께 센다 | 세션이 생긴 것과 로그인한 것은 다른 일이다 |
| 저장했다가 되살린 세션 | 더해지지 않고 끝날 때 빠지기만 할 수 있다 | 되살리는 것은 새로 생긴 것이 아니라 생겼다는 알림이 없다 |
| 같은 애플리케이션이 자바 프로세스 둘에서 돌 때 | 프로세스마다 따로 센다 | `ServletContext`도 리스너도 프로세스마다 있다 |

`sessionDestroyed`는 `invalidate`를 부를 때와 유효 시간이 지났을 때 불린다. 시간이 지난 바로 그때가 아니라 컨테이너가 알아챈 때다. 이때까지는 세션의 속성을 읽을 수 있어, 끝나는 세션에 무엇이 담겨 있었는지 보고 정리할 수 있다.

---

## 7. 요청 하나를 따라가기

예의 필터와 리스너를 모두 올리고, `web.xml`에 3절의 차례를 적었다고 하자. `/member/orders`를 맡은 서블릿이 있다. 애플리케이션이 시작할 때 `WorkerListener`와 `SessionCounter`가 먼저 알림을 받고, 두 필터가 만들어진다. 그다음 세션이 없는 브라우저가 이 주소를 부른다.

| 차례 | 하는 일 | 왜 |
|:--|:-------|:---|
| `TimeFilter` | 시작한 때를 적어 두고 넘긴다 | 먼저 적은 매핑이 바깥이다 |
| `MemberFilter` | `/login`으로 보내고 돌아온다 | 세션이 없다. 넘기지 않았으므로 서블릿은 불리지 않는다 |
| `TimeFilter` | 걸린 시간을 적는다 | 안쪽이 돌아왔다 |

로그인을 맡은 서블릿은 세션을 새로 만들고 `memberId`를 담는다고 하자. 이때 `SessionCounter`의 수가 하나 늘어난다. 같은 주소를 다시 부르면 끝까지 간다.

| 차례 | 하는 일 | 왜 |
|:--|:-------|:---|
| `TimeFilter` | 시작한 때를 적어 두고 넘긴다 | 앞과 같다 |
| `MemberFilter` | 넘긴다 | 세션에 `memberId`가 있다 |
| 서블릿 | 주문을 보여 준다 | 로그인했는지는 앞에서 확인했다 |
| `MemberFilter` | 할 일 없이 돌아온다 | `chain.doFilter` 뒤에 적은 것이 없다 |
| `TimeFilter` | 걸린 시간을 적는다 | 안쪽이 모두 끝났다 |

두 요청은 같은 길로 들어와 다른 곳에서 돌아섰고(첫째 원리), 시간은 두 번 다 적혔다(둘째 원리). 세션이 생긴 것은 로그인을 맡은 서블릿이 말해 주지 않아도 세어졌다(셋째 원리).

## 핵심 정리

| 개념 | 핵심 | 왜 |
|:-----|:-----|:---|
| 필터 | 요청이 서블릿에 닿기 전과 돌아온 뒤에 일한다 | 여러 서블릿에 걸친 일을 한곳에 둔다 |
| `chain.doFilter` | 부르면 넘기고, 부르지 않으면 끝난다 | 다음 차례는 필터가 부른다 |
| 필터의 매핑 | 맞는 것이 모두 체인에 든다 | 덧붙이는 일은 겹쳐도 된다 |
| 필터의 차례 | 주소로 건 것이 바깥, 서블릿 이름으로 건 것이 안쪽. 각각 `web.xml`에 적은 차례다 | 애노테이션에는 적을 자리가 없다 |
| `DispatcherType` | 적지 않으면 밖에서 들어온 요청에만 돈다 | 서버 안에서 넘긴 것은 따로 건다 |
| 리스너 | 컨테이너에서 일어난 일을 알려 받는다 | 어느 요청의 것도 아닌 일이 있다 |
| 시작과 끝 | 서블릿보다 먼저 마련하고 나중에 놓는다 | 쓰는 동안 자원이 있어야 한다 |

{{< callout type="info" >}}
**용어 정리**
- **필터**: 요청과 응답이 지나는 길에 끼어드는 객체
- **필터 체인**: 한 요청에 걸린 필터들과 마지막의 서블릿을 이은 것. `FilterChain`은 그 가운데 남은 길을 가리킨다
- **래퍼**: 요청이나 응답을 감싸 일부 동작을 바꾼 객체
- **`DispatcherType`**: 요청이 어떻게 왔는지의 구분
- **리스너**: 정한 일이 일어나면 컨테이너가 불러 주는 객체
- **이벤트**: 리스너에게 알리는 일. 무엇에서 일어났는지를 담은 객체로 건네진다
{{< /callout >}}
