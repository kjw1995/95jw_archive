---
title: "06. 서블릿 확장 API 사용하기"
description: "한 요청을 여럿이 나눠 처리하는 방법. forward와 include와 리다이렉트, 속성과 범위, ServletContext와 설정값"
summary: "RequestDispatcher와 sendRedirect의 차이, 요청과 세션과 애플리케이션 범위의 속성, 초기화 매개변수"
date: 2026-02-19
weight: 7
---

서블릿 하나가 모든 일을 하지는 않는다. 값을 마련하는 서블릿과 화면을 그리는 JSP가 나뉘고, 처리를 마친 서블릿이 다른 화면으로 보내기도 한다. 나누고 나면 두 가지를 정해야 한다. 다음 차례를 누가 부르는지, 그리고 앞에서 만든 값을 뒤에서 어떻게 받는지다. 이 장은 이 두 물음에 서블릿 API가 주는 답을 본다. 자바 예의 클래스는 `com.example` 패키지에 둔다. `package`와 `import`는 줄이고 접근 제어자는 필요한 것만 남긴다. 원리는 셋이다.

첫째, **다음 차례는 서버가 부르거나 브라우저가 부른다.** 서버 안에서 넘기면 같은 요청이 이어지고, 서버가 알려 준 주소를 브라우저가 따라가면 새 요청이 시작된다.

둘째, **값은 필요한 동안만 사는 곳에 둔다.** 요청, 세션, 애플리케이션은 사는 길이와 함께 쓰는 범위가 다르다.

셋째, **설정값은 이름으로 물어서 쓴다.** 서블릿 하나의 설정과 애플리케이션 전체의 설정을 묻는 자리가 따로 있다. 올리는 곳마다 다른 값은 코드 밖에 적어 둘 수 있다.

---

## 1. 이어 가기와 다시 시키기

```text
 서버 안에서 넘긴다 (forward)

 브라우저 ──▶ 서블릿 A
                 │ 같은 요청
                 ▼
 브라우저 ◀── 서블릿 B
```

```text
 브라우저에게 시킨다 (리다이렉트)

 브라우저 ──▶ 서블릿 A
 브라우저 ◀── "B로 가라"
 브라우저 ──▶ 서블릿 B
 브라우저 ◀── 응답
```

| 견줄 것 | `forward` | 리다이렉트 | 왜 |
|:----|:----|:----|:---|
| 다음 차례를 부르는 쪽 | 컨테이너 | 브라우저 | 앞은 메서드 호출이고, 뒤는 응답이다 |
| 요청의 수 | 하나 | 따라가면 둘 | 뒤에서는 첫 요청이 응답으로 끝났다 |
| 주소창 | 처음 주소 그대로 | 새 주소 | 브라우저가 아는 것은 자기가 보낸 요청이다 |
| 요청 속성 | 이어진다 | 이어지지 않는다 | 같은 요청을 이어 가는지, 새 요청이 시작되는지의 차이다 |
| 갈 수 있는 곳 | 컨테이너 안의 자원 | 다른 서버의 주소도 된다 | 안에서 찾는지, 주소로 찾는지의 차이다 |

첫째 원리에서 나머지가 따라 나온다. 어느 쪽을 쓸지도 여기서 정해진다. 한 요청의 일을 나눠 맡는 것이면 이어 가고, 앞의 일은 끝났고 다른 것을 보여 주려는 것이면 다시 시킨다.

브라우저에게 시키는 방법은 더 있다. `Refresh` 헤더나 HTML에 적은 스크립트로도 다른 문서를 요청하게 할 수 있다. 리다이렉트는 HTTP가 정한 방법이라는 점이 다르다. 상태 코드로 다른 곳을 보라는 뜻을 밝히고 `Location` 헤더로 주소를 알리므로, 화면을 그리지 않는 프로그램도 알아듣는다.

---

## 2. `forward`

`RequestDispatcher`는 컨테이너 안의 자원 하나를 가리키는 객체다. 요청에서 경로로 얻고, 요청과 응답을 건네 넘긴다. 다음 예는 글을 적고 목록을 보여 주는 서블릿이다.

```java
@WebServlet(name = "notes",
  urlPatterns = "/notes")
public class NoteServlet
    extends HttpServlet {
  @Override
  public void init() {
    getServletContext().setAttribute(
      "notes", new Notes());
  }

  Notes notes() {
    return (Notes) getServletContext()
      .getAttribute("notes");
  }

  @Override
  protected void doGet(
      HttpServletRequest request,
      HttpServletResponse response)
      throws ServletException,
        IOException {
    request.setAttribute(
      "list", notes().all());
    moveMessage(request);
    request
      .getRequestDispatcher(
        "/WEB-INF/views/notes.jsp")
      .forward(request, response);
  }

  @Override
  protected void doPost(
      HttpServletRequest request,
      HttpServletResponse response)
      throws IOException {
    request.setCharacterEncoding(
      "UTF-8");
    String text =
      request.getParameter("text");
    if (text == null
        || text.isBlank()) {
      response.sendError(400);
      return;
    }
    notes().add(text);
    request.getSession().setAttribute(
      "message", "적었습니다");
    response.sendRedirect(
      request.getContextPath()
        + "/notes");
  }

  void moveMessage(
      HttpServletRequest request) {
    HttpSession session =
      request.getSession(false);
    if (session == null) {
      return;
    }
    request.setAttribute("message",
      session.getAttribute("message"));
    session.removeAttribute("message");
  }
}

class Notes {
  final List<String> list =
    new CopyOnWriteArrayList<>();

  void add(String text) {
    list.add(text);
  }

  List<String> all() {
    return List.copyOf(list);
  }
}
```

두 주소의 모양이 다르다. `getRequestDispatcher`의 `/`는 애플리케이션의 맨 위라 컨텍스트 경로를 적지 않는다. `sendRedirect`의 `/`는 서버의 맨 위라 붙여야 한다. 앞은 컨테이너가 안에서 찾고, 뒤는 브라우저가 주소로 찾기 때문이다. `/WEB-INF` 아래의 JSP는 브라우저가 직접 부를 수 없지만 서버 안에서는 넘길 수 있어, 서블릿을 거치지 않고 화면만 열리는 일이 없다.

`forward`는 응답을 마치는 일을 받는 쪽에 맡긴다. 앞에서 적어 버퍼에 있던 본문은 버리고 시작한다. 정해 둔 상태 코드와 헤더는 남는다. 이미 나간 것은 버릴 수 없으므로, 응답이 커밋된 뒤에 부르면 실패한다.

| 넘긴 뒤 | 어떻게 되나 | 왜 |
|:----|:----|:---|
| HTTP 메서드 | 그대로다. POST를 넘기면 받는 서블릿의 `doPost`가 불린다 | 요청이 그대로 이어진다 |
| 요청의 경로 | 이 예처럼 경로로 넘기면 받는 쪽의 경로로 바뀌어 보인다. 처음 경로는 컨테이너가 요청 속성에 담아 둔다 | 받는 쪽은 자기가 불린 경로로 일한다 |
| 화면 속 상대 주소 | 브라우저의 주소를 기준으로 풀린다 | 브라우저는 넘긴 것을 모른다 |
| `forward` 뒤에 적은 코드 | 돌기는 한다. 응답에 적어도 나가지 않는다 | 메서드 호출이라 돌아오지만, 컨테이너가 응답을 마친 뒤다 |

마지막 줄에서 실수가 생긴다. `forward`나 `sendRedirect`는 그것을 부른 메서드를 끝내지 않는다. 조건에 따라 넘기고 끝낼 생각이었다면 `return`으로 돌아가야 한다. 그러지 않으면 넘기지 않을 때를 위해 적은 코드까지 이어서 돈다.

---

## 3. `include`

`include`는 다른 자원의 출력을 내 응답의 그 자리에 끼워 넣는다. 넘기는 것이 아니라 잠깐 맡기는 것이다.

```jsp
<%@ page
  contentType="text/html; charset=UTF-8"
  pageEncoding="UTF-8" %>
<%@ taglib prefix="c"
  uri="jakarta.tags.core" %>
<jsp:include page="header.jsp" />
<p>
  <c:out
    value="${requestScope.message}" />
</p>
<c:forEach var="note"
  items="${requestScope.list}">
  <p><c:out value="${note}" /></p>
</c:forEach>
```

`<jsp:include>`는 JSP에서 `include`를 부르는 태그다. 여러 화면에 되풀이되는 머리말 같은 것을 한곳에 두고 끼워 넣는다.

| 견줄 것 | `forward` | `include` | 왜 |
|:----|:----|:----|:---|
| 응답을 책임지는 쪽 | 받는 쪽 | 부른 쪽 | 앞은 넘기는 것이고, 뒤는 일부를 맡기는 것이다 |
| 앞에서 적은 본문 | 버린다 | 남는다 | 끼워 넣으려면 앞뒤가 있어야 한다 |
| 받는 쪽이 정한 상태와 헤더 | 응답에 반영된다 | 무시된다 | 일부를 맡은 쪽이 전체의 형식을 바꾸면 안 된다 |
| 요청의 경로 | 받는 쪽의 것으로 바뀐다 | 부른 쪽 그대로다. 끼워 넣는 자원의 경로는 요청 속성에 담긴다 | 응답을 책임지는 쪽의 경로가 보인다 |

---

## 4. 리다이렉트로 값을 건네기

`NoteServlet`의 `doPost`는 글을 적은 뒤 화면을 그리지 않고 목록의 주소로 보낸다. 앞의 일은 끝났고, 보여 줄 것은 따로 읽는 요청이기 때문이다. `sendRedirect`는 상태 코드 302와 `Location` 헤더를 적어 응답을 커밋한다. 브라우저가 이것을 따라 목록을 GET으로 요청한다. 이때 "적었습니다"라는 말을 다음 화면에 보여 주려면, 요청 속성으로는 건넬 수 없다. 앞의 요청이 끝나면 그 속성도 함께 사라진다.

| 건네는 방법 | 맞는 것 | 왜 |
|:----|:----|:---|
| 주소의 쿼리 문자열 | 글 번호나 검색어처럼 보여 줄 것을 고르는 값 | 주소만으로 같은 화면을 다시 열 수 있다 |
| 세션 | 다음 화면에서만 보여 줄 말 | 주소에 남지 않는다. 읽은 쪽이 지워야 거기서 끝난다 |

예의 `moveMessage`가 뒤의 방법이다. 목록을 요청하면 세션에서 꺼내 요청으로 옮기고, 세션에서는 지운다. 지우지 않으면 목록을 볼 때마다 "적었습니다"가 나온다. 필요한 동안만 사는 곳에 두라는 둘째 원리를, 두 요청에 걸친 값에 적용한 것이다. 요청이 차례로 올 때의 이야기다. 같은 세션의 다른 창이 먼저 목록을 부르면, 알릴 말은 그 창에 나온다.

쿼리 문자열은 보내는 사람이 고칠 수 있고 기록에 남을 수도 있다. `?price=1000`처럼 서버가 정할 값을 실어 그대로 쓰면, 고쳐 보낸 값을 믿게 된다. 글 번호를 받아 내용을 서버에서 다시 읽으면, 주소를 고쳐도 서버에 있는 값은 바뀌지 않는다. 그 글을 볼 자격이 있는지는 따로 확인해야 한다.

---

## 5. 속성과 세 범위

둘째 원리다. 이름을 붙여 담아 둔 자바 객체를 속성이라 하고, 담는 일을 바인딩이라 한다. 담는 방법은 세 곳이 같다. `setAttribute`로 담고, `getAttribute`로 꺼내고, `removeAttribute`로 지운다.

| 담는 곳 | 사는 동안 | 함께 쓰는 쪽 | 왜 |
|:----|:----|:----|:---|
| `HttpServletRequest` | 요청 하나 | 그 요청을 이어받는 서블릿과 JSP | 요청이 끝나면 함께 사라진다 |
| `HttpSession` | 세션 하나 | 같은 세션의 여러 요청 | 요청 사이에 이어져야 하는 것을 담는다 |
| `ServletContext` | 애플리케이션 하나 | 모든 요청 | 누구에게나 같은 것을 담는다 |

속성은 요청 매개변수와 이름이 비슷한 메서드로 읽지만 다른 것이다. 요청 매개변수는 요청에 실려 온 글자이고, 속성은 서버 쪽의 코드나 컨테이너가 담은 자바 객체다. `getAttribute`가 돌려주는 타입은 `Object`라, 담은 쪽과 꺼내는 쪽이 이름과 타입을 같게 알고 있어야 한다. 컴파일러는 이 약속을 확인해 주지 못한다.

넓은 곳에 둘수록 편해 보인다. 어디서든 꺼낼 수 있기 때문이다. 대신 언제 사라지는지, 누가 바꾸는지를 따지기 어려워진다.

| 잘못 둔 곳 | 생기는 일 | 왜 |
|:----|:----|:---|
| 요청에 담을 것을 세션에 | 같은 세션의 두 창에서 한쪽의 값이 다른 쪽 화면에 나올 수 있다 | 같은 세션이면 같은 속성을 읽는다 |
| 세션에 담을 것을 `ServletContext`에 | 다른 사람의 요청에서도 그 값을 읽는다 | 애플리케이션이 함께 쓰는 곳이다 |
| 다 쓰고 지우지 않은 채 세션에 | 세션이 끝날 때까지 남는다 | 컨테이너는 다 썼는지 모른다 |

`ServletContext`에 담은 객체는 여러 스레드가 함께 쓴다. 세션에 담은 것도 같은 세션의 요청이 겹치면 그렇다. 속성을 담고 꺼내는 일이 안전해도, 담긴 객체를 고치는 일까지 안전해지지는 않는다. `Notes`가 여러 스레드가 함께 고쳐도 되는 목록을 쓰는 까닭이다.

JSP에는 그 페이지 안에서만 사는 페이지 범위가 하나 더 있다. 반복 태그가 마련한 `note`가 여기에 있다. `${list}`처럼 이름만 적으면 페이지, 요청, 세션, 애플리케이션의 차례로 찾아 처음 나온 것을 쓴다. 요청에 없으면 더 넓은 곳의 같은 이름을 쓰게 되므로, 예에서는 `${requestScope.list}`처럼 어디의 것인지를 밝혔다.

---

## 6. `ServletContext`와 설정값

셋째 원리다. 시간대나 파일을 둘 위치처럼 올리는 곳마다 다른 값을 코드에 적으면, 바꿀 때마다 다시 컴파일해야 한다. 밖에 적어 두고 이름으로 물으면 코드는 그대로다. 적는 곳은 `WEB-INF/web.xml`이다. 다음은 `<web-app>` 안에 넣을 부분이다. 서블릿의 이름이 애노테이션에 적은 `notes`와 같으므로, 주소는 애노테이션에서 오고 설정값은 여기서 온다.

```xml
<context-param>
  <param-name>zone</param-name>
  <param-value>Asia/Seoul</param-value>
</context-param>
<servlet>
  <servlet-name>notes</servlet-name>
  <servlet-class>
    com.example.NoteServlet
  </servlet-class>
  <init-param>
    <param-name>limit</param-name>
    <param-value>100</param-value>
  </init-param>
</servlet>
```

```java
class Settings {
  String zone(HttpServlet servlet) {
    return servlet.getServletContext()
      .getInitParameter("zone");
  }

  String limit(HttpServlet servlet) {
    return servlet
      .getInitParameter("limit");
  }
}
```

| 적는 자리 | 읽는 방법 | 보이는 범위 | 왜 |
|:----|:----|:----|:---|
| `<context-param>` | `ServletContext`의 `getInitParameter` | 애플리케이션 전체 | 여러 서블릿이 함께 쓰는 값이다 |
| `<init-param>` | 서블릿의 `getInitParameter` | 그 이름으로 등록한 서블릿 | 같은 클래스를 다른 설정으로 두 번 등록할 수 있다 |

서블릿의 설정값은 `@WebServlet`의 `initParams`에 `@WebInitParam`으로 적을 수도 있다. 이것은 코드에 든 기본값이라, 바꾸려면 다시 컴파일하거나 `web.xml`에서 같은 서블릿의 같은 이름에 다른 값을 적어 덮어쓴다.

메서드의 이름이 같아서 헷갈리기 쉽다. 서블릿 안에서 바로 부른 `getInitParameter`는 그 서블릿의 설정인 `ServletConfig`에 묻고, `getServletContext()`를 거치면 애플리케이션에 묻는다. 한쪽에 없다고 다른 쪽을 찾아 주지 않는다.

설정값은 속성과도 다르다. 설정값은 시작할 때 정해지는 글자이고 도는 동안 바꿀 수 없다. 속성은 도는 동안 담고 바꾸는 객체다.

`ServletContext`는 보관소와 설정을 넘어, 애플리케이션이 컨테이너와 이야기하는 창구다. 애플리케이션 안의 파일을 읽고, 기록을 남기고, 자원을 가리키는 `RequestDispatcher`를 얻는 일도 여기서 한다.

하나라는 것은 한 자바 프로세스 안에서 애플리케이션마다 하나라는 뜻이다. 같은 애플리케이션을 서버 둘에 올리면 `ServletContext`도 둘이고, 한쪽에 담은 것이 다른 쪽에 보이지 않는다. 예의 `Notes`도 그렇고, 프로세스가 끝나면 사라진다. 범위를 보여 주려고 여기에 둔 것이지, 글을 보관하는 자리로 맞는 것은 아니다.

---

## 7. 글 하나를 따라가기

애플리케이션을 빈 컨텍스트 경로에 올렸다고 하자. 브라우저가 `/notes`에 `text=회의`를 POST로 보낸다.

| 때 | 일어나는 일 | 값이 있는 곳 | 왜 |
|:--|:-------|:----|:---|
| 적기 | `Notes`에 "회의"를 더한다 | 글은 `ServletContext` | 누가 보아도 같은 목록이다 |
| 알릴 말 | "적었습니다"를 담는다 | 알릴 말은 세션 | 다음 요청까지 살아야 한다 |
| 답하기 | 302로 목록의 주소를 알린다 | 그대로다 | 적는 일은 끝났다 |
| 새 요청 | 브라우저가 `/notes`를 GET으로 부른다 | 그대로다 | 요청은 새로 시작하지만, 세션과 `ServletContext`는 이어진다 |
| 마련하기 | 목록과 알릴 말을 요청에 담고, 세션에서는 알릴 말을 지운다 | 화면에 쓸 것은 요청 | 이 화면에서만 쓴다 |
| 넘기기 | JSP로 `forward`한다 | 그대로다 | 같은 요청이라 JSP에서도 보인다 |
| 그리기 | 머리말을 끼우고 목록을 그린다 | 응답의 본문 | 화면을 만드는 일은 JSP가 맡았다 |

처리를 마친 뒤에는 브라우저에게 시켰고 화면을 그릴 때는 서버 안에서 넘겼으며(첫째 원리), 값은 목록, 알릴 말, 화면에 쓸 것의 차례로 점점 짧게 사는 곳에 두었다(둘째 원리).

## 핵심 정리

| 개념 | 핵심 | 왜 |
|:-----|:-----|:---|
| `forward` | 같은 요청을 서버 안에서 넘긴다 | 한 요청의 일을 나눠 맡는다 |
| 리다이렉트 | 다음 주소를 알려 새 요청을 하게 한다 | 앞의 일이 끝났다 |
| `include` | 다른 자원의 출력을 끼워 넣는다 | 응답은 부른 쪽이 책임진다 |
| 넘긴 뒤의 코드 | 이어서 돈다 | 메서드 호출이라 돌아온다 |
| 속성 | 이름을 붙여 담아 둔 자바 객체 | 나눠 맡은 쪽끼리 값을 주고받는다 |
| 세 범위 | 요청, 세션, 애플리케이션 | 사는 길이와 함께 쓰는 쪽이 다르다 |
| 초기화 매개변수 | 시작할 때 정해지는 설정값 | `web.xml`에 적으면 코드를 다시 컴파일하지 않고 바꾼다 |

{{< callout type="info" >}}
**용어 정리**
- **`RequestDispatcher`**: 컨테이너 안의 자원을 가리키고, 요청을 넘기거나 끼워 넣는 객체
- **포워드**: 요청과 응답을 서버 안에서 다른 자원에 넘기는 일
- **리다이렉트**: 다음에 요청할 주소를 알려 주는 응답
- **바인딩**: 이름을 붙여 객체를 속성으로 담는 일
- **범위**: 속성이 사는 동안과 함께 쓰이는 넓이
- **`ServletContext` / `ServletConfig`**: 애플리케이션 하나가 컨테이너와 이야기하는 창구 / 서블릿 하나의 설정
{{< /callout >}}
