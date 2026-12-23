---
title: "07. 쿠키와 세션 알아보기"
description: "요청과 요청 사이를 잇는 방법. 쿠키가 돌아오는 조건, 세션과 세션 ID, 로그인과 로그아웃"
summary: "Set-Cookie와 Cookie 헤더, 쿠키의 속성, HttpSession과 세션 ID, 세션의 끝"
date: 2026-02-21
weight: 8
---

로그인을 마친 사람이 다음 화면을 열면, 서버는 그 사람이 조금 전에 로그인한 사람인지 알아야 한다. HTTP는 앞뒤 요청을 저절로 같은 사람의 것으로 묶어 주지 않는다. 이 장은 요청을 잇는 데 쓰는 쿠키와 세션을 본다. 자바 예의 클래스는 `com.example` 패키지에 둔다. `package`와 `import`는 줄이고 접근 제어자는 필요한 것만 남긴다. 원리는 셋이다.

첫째, **요청을 잇는 것은 요청에 실려 오는 값이다.** 같은 연결로 왔다고 같은 사람의 요청인 것은 아니다. 이 장의 방법은 서버가 앞에서 건넨 값을 다음 요청에서 찾는 것이다.

둘째, **쿠키는 브라우저에 맡긴 글자다.** 서버는 맡기면서 언제 어디로 돌려보낼지를 부탁한다. 지키는 것은 브라우저이고, 사용자는 읽고 고치고 지울 수 있다.

셋째, **세션은 내용을 서버에 두고 열쇠만 맡긴다.** 브라우저에서 내용을 직접 고칠 수는 없지만, 유효한 열쇠를 손에 넣은 쪽은 누구든 그 세션을 쓴다.

---

## 1. 앞의 요청을 모른다

HTTP는 상태가 없는 프로토콜이다. 요청 하나의 뜻을 앞의 요청이나 그것이 오간 연결에 기대지 않고 해석할 수 있다는 말이다. 서버가 앞의 일을 기억하면 안 된다는 말은 아니다. 다만 기억해 둔 것 가운데 어느 것이 이 요청의 것인지를 HTTP가 알려 주지 않는다. 그래서 로그인이나 장바구니처럼 이어져야 하는 일은 첫째 원리대로 요청마다 단서를 실어 보내야 한다.

| 단서를 싣는 곳 | 어떻게 실리나 | 이어지는 범위 | 왜 |
|:----|:----|:----|:---|
| 폼의 숨은 칸 | 폼을 보낼 때 함께 간다 | 그 폼을 거치는 동안 | 화면을 그릴 때 심어 둔 값이라, 다른 길로 가면 끊긴다 |
| 주소 | 링크를 따라갈 때 함께 간다 | 그 주소로 가는 동안 | 이어 가려는 링크마다 붙여야 한다 |
| 쿠키 | 조건이 맞는 요청에 브라우저가 싣는다 | 쿠키가 살아 있는 동안 | 화면을 고치지 않아도 된다 |

세 곳 모두 브라우저 쪽에 있다. 사용자가 볼 수 있고 고쳐 보낼 수도 있다. 세션은 네 번째 자리가 아니라, 이 가운데 하나에 열쇠를 싣고 내용은 서버에 두는 방법이다. 이 장의 예는 열쇠를 쿠키에 싣는다.

---

## 2. 쿠키를 맡기고 돌려받기

```text
 맡긴다

 브라우저 ──▶ 서버
 브라우저 ◀── Set-Cookie: a=1; Path=/

 돌려보낸다

 브라우저 ──▶ 서버
   Cookie: a=1
```

둘째 원리에서 말한 글자가 오가는 모습이다. 쿠키는 이름과 값의 쌍이다. 서버가 응답의 `Set-Cookie` 헤더로 맡기면, 브라우저가 저장해 두었다가 조건이 맞는 요청마다 `Cookie` 헤더에 실어 보낸다. 다음은 공지를 보여 주는 서블릿이다. "하루 동안 보지 않기" 단추가 같은 주소로 POST를 보낸다고 하자.

```java
@WebServlet("/notice")
public class NoticeServlet
    extends HttpServlet {
  @Override
  protected void doGet(
      HttpServletRequest request,
      HttpServletResponse response)
      throws IOException {
    response.setContentType(
      "text/plain; charset=UTF-8");
    String hide = Cookies.read(
      request, "hideNotice");
    if ("yes".equals(hide)) {
      return;
    }
    response.getWriter()
      .print("오늘 밤 점검합니다");
  }

  @Override
  protected void doPost(
      HttpServletRequest request,
      HttpServletResponse response)
      throws IOException {
    String root =
      request.getContextPath() + "/";
    Cookie cookie =
      new Cookie("hideNotice", "yes");
    cookie.setPath(root);
    cookie.setMaxAge(60 * 60 * 24);
    response.addCookie(cookie);
    response.sendRedirect(
      root + "notice");
  }
}

class Cookies {
  static String read(
      HttpServletRequest request,
      String name) {
    Cookie[] all = request.getCookies();
    if (all == null) {
      return null;
    }
    for (Cookie cookie : all) {
      if (cookie.getName()
          .equals(name)) {
        return cookie.getValue();
      }
    }
    return null;
  }
}
```

| 코드 | 하는 일 | 왜 |
|:----|:----|:---|
| `addCookie` | 응답에 `Set-Cookie` 헤더를 더한다 | 헤더라서 응답이 커밋되기 전에 불러야 한다 |
| `getCookies` | 요청에 실려 온 쿠키를 배열로 준다 | 하나도 없으면 빈 배열이 아니라 `null`이다 |
| `getName`, `getValue` | 이름과 값을 읽는다 | 돌아오는 것은 이 둘뿐이다. 맡길 때 적은 경로나 수명은 오지 않는다 |

이름으로 하나를 꺼내는 메서드는 없어서 배열을 훑는다. 이 예는 같은 이름의 쿠키가 하나라고 보고 처음 나온 것을 쓴다. 다른 경로에 맡긴 같은 이름의 쿠키가 함께 오면, 어느 것이 어디에 맡긴 것인지 가릴 수 없다.

값에는 쓸 수 없는 글자가 있다. 빈칸, 쉼표, 세미콜론, 큰따옴표, 역슬래시 같은 것은 헤더의 형식과 부딪힌다. 이런 글자나 한글이 들 수 있는 값은 바꿔서 담는다. `URLEncoder`로 바꾸고 `URLDecoder`로 되돌리는 것이 한 방법이다. 쿠키의 규격이 정한 것은 아니므로, 담는 쪽과 읽는 쪽이 같은 방법과 같은 문자 인코딩을 써야 한다.

쿠키는 조건이 맞는 모든 요청에 실린다. 그림이나 스타일을 받는 요청도 마찬가지다. 그래서 크게 담을수록 요청이 모두 무거워지고, 브라우저도 쿠키 하나의 크기와 개수를 제한한다. 많은 내용을 담을 곳이 아니라 작은 표시를 둘 곳이다.

{{< callout type="warning" >}}
돌아온 쿠키는 서버가 맡긴 그대로라는 보장이 없다. 사용자가 고칠 수 있고, 서버가 맡긴 적 없는 값을 만들어 보낼 수도 있다. `hideNotice`는 고쳐도 자기 화면에서 공지가 사라질 뿐이다. 회원 번호나 등급을 쿠키에 적어 그대로 믿으면, 값을 고친 사람이 다른 회원이 된다.
{{< /callout >}}

---

## 3. 언제 어디로 돌려보내나

둘째 원리다. 맡길 때 함께 적는 속성은 브라우저에게 하는 부탁이다.

| 속성 | 적는 메서드 | 부탁하는 것 | 적지 않으면 | 왜 |
|:---|:---|:----|:----|:---|
| `Path` | `setPath` | 이 경로와 그 아래의 요청에만 싣는다 | 맡긴 요청의 경로에서 마지막 `/` 앞까지. 남는 것이 없으면 `/` | 한 서버에 여러 애플리케이션이 있을 수 있다 |
| `Domain` | `setDomain` | 이 도메인과 그 하위 도메인에 싣는다 | 맡긴 호스트에만 | 하위 도메인과도 나누려면 밝혀 적어야 한다 |
| `Max-Age` | `setMaxAge` | 이 시간(초)이 지나면 지운다 | `Expires`도 없으면 브라우저의 한 세션이 끝날 때까지 둔다 | 표시마다 필요한 기간이 다르다 |
| `Secure` | `setSecure` | 암호화된 연결에만 싣는다 | 가리지 않는다 | 중간에서 엿볼 수 있다 |
| `HttpOnly` | `setHttpOnly` | 화면의 스크립트에 보이지 않게 한다 | 그 화면의 스크립트가 읽을 수 있다 | 끼어든 스크립트가 값을 가져갈 수 있다 |
| `SameSite` | `setAttribute` | 다른 사이트에서 시작된 요청에 어디까지 실을지 정한다 | 브라우저가 정한 기본값을 따른다 | 남의 화면이 내 쿠키를 실어 요청하게 할 수 있다 |

`Path`는 경로의 앞부분과 `/`의 자리를 함께 견준다. `/app`에 맡긴 쿠키는 `/app`과 `/app/notice`에 실리고 `/apple`에는 실리지 않는다. `/app/`에 맡기면 `/app`에도 실리지 않는다. `Domain`에는 맡기는 호스트를 품은 도메인만 적을 수 있다. 관계없는 도메인을 적은 쿠키는 브라우저가 받지 않는다.

수명에 따라 부르는 이름이 다르다. 끝나는 때를 정한 것은 지속 쿠키라 브라우저를 닫은 뒤에도 남을 수 있다. 끝나는 때는 `Max-Age` 말고 시각을 적는 `Expires`로도 정할 수 있고, 둘 다 있으면 `Max-Age`를 따른다. 정하지 않은 것은 세션 쿠키라 브라우저가 세션이 끝났다고 보면 지운다. 창을 닫는 것이 꼭 그때는 아니다. 열어 둔 창을 되살리는 브라우저는 세션 쿠키도 되살릴 수 있다. `setMaxAge`에 음수를 주면 적지 않은 것과 같다.

지우는 메서드도 없다. 수명을 0으로 적은 쿠키를 다시 맡기면 브라우저가 지운다.

```java
class NoticeCookie {
  static void remove(
      HttpServletRequest request,
      HttpServletResponse response) {
    Cookie cookie =
      new Cookie("hideNotice", "");
    cookie.setPath(
      request.getContextPath() + "/");
    cookie.setMaxAge(0);
    response.addCookie(cookie);
  }
}
```

브라우저는 이름만으로 같은 쿠키를 가리지 않는다. 경로와 도메인도 처음 맡길 때와 같게 적어야 한다. 도메인을 적지 않고 맡겼으면 지울 때도 적지 않는다. 경로를 빠뜨려 기본 경로가 처음과 달라지면 다른 쿠키를 지우라는 말이 되어, 지우려던 것은 남는다. 값을 바꿀 때도 같다. 경로가 다르면 바뀌는 것이 아니라 같은 이름의 쿠키가 둘이 된다.

---

## 4. 세션

셋째 원리다. 컨테이너는 세션마다 짐작하기 어려운 세션 ID를 만들고, 그 ID로 `HttpSession` 객체를 찾는다. 브라우저에는 ID만 쿠키로 맡긴다. 쿠키의 기본 이름은 `JSESSIONID`다.

```text
 처음

 브라우저 ──▶ 서버: 세션을 만든다
 브라우저 ◀── Set-Cookie:
              JSESSIONID=A1

 다음

 브라우저 ──▶ 서버: A1의 세션을 찾는다
   Cookie: JSESSIONID=A1
```

접속했다고 세션이 생기지는 않는다. 코드가 달라고 할 때 만든다.

| 부르는 것 | 세션이 있으면 | 없으면 | 왜 |
|:----|:----|:----|:---|
| `getSession()` | 그 세션 | 새로 만든다 | 담을 것이 있을 때 쓴다 |
| `getSession(false)` | 그 세션 | `null` | 있는지만 볼 때 쓴다. 보기만 했는데 세션이 생기지 않는다 |

새로 만들면 쿠키를 맡겨야 하므로 응답이 커밋되기 전에 불러야 한다. JSP는 적지 않아도 세션에 참여한다. 있는 세션을 쓰고 없으면 만든다. `<%@ page session="false" %>`를 적은 JSP는 참여하지 않는다.

브라우저가 보낸 ID에 맞는 세션이 없으면 없는 것으로 친다. 세션이 끝났거나 지어낸 ID인 경우다. 세션은 애플리케이션마다 따로 둔다. 같은 서버의 다른 애플리케이션에 같은 ID가 가더라도 담긴 것을 함께 쓰지는 않는다.

| 견줄 것 | 쿠키에 담기 | 세션에 담기 | 왜 |
|:----|:----|:----|:---|
| 내용이 있는 곳 | 브라우저 | 서버 | 세션은 ID만 오간다 |
| 담는 것 | 짧은 글자 | 자바 객체 | 쿠키는 헤더에 실려야 한다 |
| 사용자가 내용을 직접 고치기 | 할 수 있다 | 할 수 없다 | 손에 든 것은 열쇠뿐이다 |
| 서버가 치르는 것 | 요청마다 오가는 크기 | 세션 수와 담은 크기만큼의 저장 공간 | 내용을 둔 쪽이 자리를 차지한다 |
| 서버가 여럿일 때 | 어느 서버나 읽는다 | 세션을 찾을 수 있는 서버만 안다 | 쿠키는 요청에 실려 온다 |

마지막 줄은 서버를 늘릴 때 문제가 된다. 세션을 서버마다 따로 두면 같은 세션의 요청을 같은 서버로 보내야 한다. 서버끼리 세션을 복제하거나, 함께 보는 곳에 두는 방법도 있다.

세션이 알아보는 것은 사람이 아니라 요청에 실린 ID다. 한 사람이 여러 브라우저에서 따로 세션을 만들 수 있고, 같은 세션 쿠키를 쓰는 여러 탭은 세션 하나를 함께 쓴다. 두 요청이 겹치면 여러 스레드가 담긴 객체를 함께 만질 수 있다. 컨테이너가 속성을 담는 곳을 보호해도, 담긴 객체까지 보호해 주지는 않는다.

---

## 5. 로그인과 로그아웃

셋째 원리대로 누구인지는 서버에 적어 둔다. 이 예는 아이디와 비밀번호가 맞으면 세션에 회원의 아이디를 담고, 그 값이 있는 세션을 로그인한 것으로 본다. `Members`는 아이디와 비밀번호가 맞는지 답하는 자리만 보여 준다. 실제로는 저장해 둔 비밀번호의 해시와 견준다.

```java
@WebServlet("/login")
public class LoginServlet
    extends HttpServlet {
  final Members members = new Members();

  @Override
  protected void doGet(
      HttpServletRequest request,
      HttpServletResponse response)
      throws ServletException,
        IOException {
    request
      .getRequestDispatcher(
        "/WEB-INF/views/login.jsp")
      .forward(request, response);
  }

  @Override
  protected void doPost(
      HttpServletRequest request,
      HttpServletResponse response)
      throws ServletException,
        IOException {
    request.setCharacterEncoding(
      "UTF-8");
    String id =
      request.getParameter("id");
    String password =
      request.getParameter("password");
    if (!members.matches(
        id, password)) {
      request.setAttribute(
        "failed", true);
      doGet(request, response);
      return;
    }
    HttpSession session =
      request.getSession();
    request.changeSessionId();
    session.setAttribute(
      "memberId", id);
    response.sendRedirect(
      request.getContextPath() + "/me");
  }
}

class Members {
  boolean matches(
      String id, String password) {
    return "hong".equals(id)
      && "1234".equals(password);
  }
}
```

```jsp
<%@ page
  contentType="text/html; charset=UTF-8"
  pageEncoding="UTF-8"
  session="false" %>
<%@ taglib prefix="c"
  uri="jakarta.tags.core" %>
<c:if test="${requestScope.failed}">
  <p>아이디나 비밀번호가 다릅니다</p>
</c:if>
<c:url var="login" value="/login" />
<form method="post"
  action="${login}">
  <input name="id">
  <input name="password"
    type="password">
  <button>로그인</button>
</form>
```

`getParameter`는 본문의 값뿐 아니라 주소의 쿼리 문자열도 읽고, 같은 이름이면 주소의 것이 앞선다. `action`을 적지 않은 폼은 그 화면의 주소로 보내므로, `/login?id=kim`으로 연 화면에서는 칸에 무엇을 적어도 `kim`이 읽힌다. 폼에 보낼 주소를 밝혀 적은 까닭이다. `<c:url>`은 컨텍스트 경로를 붙여 준다.

로그인이 필요한 화면은 세션에서 아이디를 찾아보고, 없으면 로그인 화면으로 보낸다. 로그아웃은 세션을 없앤다.

```java
@WebServlet("/me")
public class MeServlet
    extends HttpServlet {
  @Override
  protected void doGet(
      HttpServletRequest request,
      HttpServletResponse response)
      throws IOException {
    HttpSession session =
      request.getSession(false);
    Object id = null;
    if (session != null) {
      id = session.getAttribute(
        "memberId");
    }
    if (id == null) {
      response.sendRedirect(
        request.getContextPath()
          + "/login");
      return;
    }
    response.setHeader(
      "Cache-Control", "no-store");
    response.setContentType(
      "text/plain; charset=UTF-8");
    response.getWriter()
      .print(id + "님의 화면");
  }
}
```

```java
@WebServlet("/logout")
public class LogoutServlet
    extends HttpServlet {
  @Override
  protected void doPost(
      HttpServletRequest request,
      HttpServletResponse response)
      throws IOException {
    HttpSession session =
      request.getSession(false);
    if (session != null) {
      session.invalidate();
    }
    response.sendRedirect(
      request.getContextPath()
        + "/login");
  }
}
```

| 코드 | 하는 일 | 왜 |
|:----|:----|:---|
| `changeSessionId` | 담긴 것은 두고 세션 ID만 바꾼다 | 로그인하기 전의 ID를 남이 알고 있을 수 있다 |
| 아이디만 담기 | 이름이나 등급은 필요할 때 다시 읽을 수 있다 | 담아 둔 것은 원본이 바뀌어도 그대로다 |
| `no-store` | 응답을 HTTP 캐시에 저장하지 않게 한다 | 로그아웃한 뒤에 저장해 둔 응답이 다시 쓰일 수 있다 |
| 로그아웃을 POST로 받기 | 링크를 따라가는 것만으로 로그아웃되지 않는다 | 서버의 상태를 바꾸는 일이다 |
| `invalidate` | 세션을 없애고 담긴 것을 놓는다 | 브라우저가 앞의 ID를 다시 보내도 맞는 세션이 없다 |

로그아웃할 때 쿠키만 지우면 부족하다. 세션이 서버에 남아 있어, ID를 베껴 둔 쪽은 그대로 들어온다. 없애야 하는 것은 열쇠가 아니라 열쇠로 여는 쪽이다.

---

## 6. 세션이 끝나는 때

셋째 원리의 열쇠와 내용은 수명도 따로 가진다. 서버는 브라우저가 닫혔다는 것을 알 수 없다. 닫는다고 요청이 오지 않기 때문이다. 그래서 정한 시간 동안 그 세션의 요청이 없으면 끝난 것으로 본다. 그 세션의 요청이 올 때마다 시간은 처음부터 다시 잰다.

```xml
<session-config>
  <session-timeout>20</session-timeout>
  <cookie-config>
    <http-only>true</http-only>
    <secure>true</secure>
  </cookie-config>
  <tracking-mode>COOKIE</tracking-mode>
</session-config>
```

`web.xml`의 `<web-app>` 안에 넣을 부분이다. `<session-timeout>`을 적지 않으면 컨테이너가 정한 시간을 쓴다. 나머지 둘은 세션 ID를 어떻게 실을지 정하는 것으로, 7절에서 본다.

| 정하는 것 | 단위 | 무엇의 수명인가 | 왜 |
|:----|:----|:----|:---|
| `<session-timeout>` | 분 | 애플리케이션의 모든 세션 | 한곳에서 정한다 |
| `setMaxInactiveInterval` | 초 | 그 세션 하나 | 세션마다 다르게 할 수 있다 |
| 쿠키의 `setMaxAge` | 초 | 브라우저에 맡긴 쿠키 | 요청이 와도 늘지 않는다 |

앞의 둘은 0이나 음수를 주면 시간이 지나도 끝나지 않는다. 쿠키의 0은 바로 지우라는 뜻이라 서로 다르다.

브라우저가 쿠키를 지워도 서버의 세션은 곧바로 사라지지 않는다. 거꾸로 서버의 세션이 먼저 끝나면 브라우저는 맞는 세션이 없는 ID를 보내고, `getSession(false)`는 `null`을 준다. 세션이 있다고 로그인한 것도 아니다. 로그인하기 전에 다른 까닭으로 만들어진 세션일 수 있다. 그래서 `MeServlet`은 세션이 있는지와 찾는 속성이 들어 있는지를 둘 다 확인한다.

---

## 7. 열쇠를 지키기

셋째 원리의 뒷면이다. 세션의 내용을 직접 고칠 수 없어도, 유효한 ID를 손에 넣으면 그 사람으로 보인다. 서버가 보는 것이 ID뿐이기 때문이다.

| 열쇠를 노리는 길 | 막는 방법 | 왜 |
|:----|:----|:---|
| 중간에서 엿본다 | 암호화된 연결과 `Secure` | 암호화하지 않은 요청에는 실리지 않는다 |
| 화면에 끼어든 스크립트가 읽는다 | `HttpOnly` | 스크립트에 보이지 않는다 |
| 주소에 붙은 ID가 퍼진다 | 쿠키로만 싣는다 | 주소는 기록에 남고 남에게 건네진다 |
| 미리 알던 ID로 로그인하게 한다 | `changeSessionId` | 로그인한 뒤에는 다른 ID다 |

앞의 셋처럼 로그인한 뒤의 ID를 빼내 쓰는 것을 세션 가로채기라 한다. 넷째 줄은 순서가 거꾸로다. 남이 아는 ID를 먼저 쓰게 해 놓고 그 ID로 로그인하기를 기다리는 것으로, 세션 고정이라 한다.

6절의 설정에서 `<cookie-config>`가 세션 쿠키에 `HttpOnly`와 `Secure`를 붙인다. `Secure`를 붙이면 암호화되지 않은 연결에는 세션 쿠키가 실리지 않아, 그런 연결에서는 로그인이 이어지지 않는다. `HttpOnly`가 막는 것은 스크립트가 값을 읽는 길이다. 끼어든 스크립트가 그 화면에서 이 사이트로 보내는 요청에도, 조건이 맞으면 쿠키가 실린다.

셋째 줄은 쿠키를 받지 않는 브라우저를 위한 방법에서 온다. 주소의 경로 끝에 `;jsessionid=`로 ID를 붙이는 것으로, URL 재작성이라 한다. 링크는 `encodeURL`에, 리다이렉트할 주소는 `encodeRedirectURL`에 건네면 필요할 때 붙여 준다. `<tracking-mode>`에 `COOKIE`만 적으면 이 방법을 쓰지 않는다.

훔치지 않고 쓰는 길도 있다. 다른 사이트의 화면이 이 사이트로 요청을 보내게 하면, 브라우저가 쿠키를 실어 주어 로그인한 사람의 요청처럼 보인다. 사이트 간 요청 위조(CSRF)라 한다. 폼은 다른 사이트에서도 POST로 보낼 수 있으므로, POST로 받는 것만으로는 막지 못한다. 로그인하지 않은 사람의 브라우저를 공격하는 쪽의 계정으로 로그인시키는 위조도 있다.

| `SameSite` | 다른 사이트에서 시작된 요청에 | 왜 |
|:----|:----|:---|
| `Strict` | 싣지 않는다 | 가장 좁다. 대신 링크로 들어온 사람도 로그인하지 않은 것처럼 보인다 |
| `Lax` | 링크를 따라 여는 GET처럼, 화면 전체를 옮기는 안전한 메서드의 요청에만 싣는다 | 링크로 들어온 사람은 알아보고, 남이 보낸 POST에는 싣지 않는다 |
| `None` | 실을 수 있다. `Secure`가 함께 있어야 한다 | 다른 사이트 안에서도 쓰여야 하는 쿠키가 있다 |

사이트는 호스트보다 넓은 말이다. 둘 다 HTTPS로 연 `a.example.com`과 `b.example.com`은 호스트가 달라도 같은 사이트다.

폼에서 확인하는 방법도 있다. 쿠키가 왔다는 것만으로는 이 사이트의 폼에서 보낸 요청인지 알 수 없다. 그래서 세션마다 짐작하기 어려운 값을 만들어 세션과 폼에 함께 두고, 돌아온 값이 세션의 것과 같은지 본다. 다른 사이트는 이 값을 알 수 없다. 5절의 예에서는 이 검사를 생략했다.

---

## 8. 로그인 한 번을 따라가기

애플리케이션을 빈 컨텍스트 경로에 올리고 6절의 설정을 적었다고 하자. 브라우저는 암호화된 연결로 요청하고, 처음에는 쿠키가 없다.

| 요청 | 서버가 하는 일 | 브라우저가 가진 것 | 왜 |
|:--|:-------|:----|:---|
| `GET /me` | 세션이 없어 `/login`으로 보낸다 | 없다 | `getSession(false)`라 세션을 만들지 않는다 |
| `GET /login` | 로그인 화면을 그린다 | 없다 | JSP에 `session="false"`를 적었다 |
| `POST /login` | 세션을 만들고 아이디를 담고 `/me`로 보낸다 | 세션 ID | 응답의 `Set-Cookie`로 맡았다 |
| `GET /me` | ID로 세션을 찾아 화면을 그린다 | 세션 ID | 요청에 ID가 실려 왔다 |
| `POST /logout` | 세션을 없애고 `/login`으로 보낸다 | 쓸모없는 세션 ID | 쿠키를 지우지는 않았다 |
| `GET /login` | 로그인 화면을 그린다 | 쓸모없는 세션 ID | 화면을 그리는 데 세션이 필요 없다 |
| 다시 `GET /me` | 맞는 세션이 없어 `/login`으로 보낸다 | 쓸모없는 세션 ID | ID만으로는 아무것도 열리지 않는다 |

네 번째 요청이 첫 번째와 다른 점은 실려 온 값 하나다(첫째 원리). 그 값은 브라우저에 맡긴 것이고(둘째 원리), 아이디는 서버에 있다(셋째 원리).

## 핵심 정리

| 개념 | 핵심 | 왜 |
|:-----|:-----|:---|
| 상태가 없는 HTTP | 요청마다 단서를 실어야 이어진다 | 요청 하나의 뜻이 앞의 요청에 기대지 않는다 |
| 쿠키 | 브라우저에 맡기고 돌려받는 글자 | 조건이 맞으면 브라우저가 싣는다 |
| 쿠키의 속성 | 언제 어디로 돌려보낼지의 부탁 | 저장하고 싣는 일은 브라우저가 한다 |
| 쿠키 지우기 | 이름, 도메인, 경로를 처음과 같게 하고 수명을 0으로 | 이름만으로는 같은 쿠키로 보지 않는다 |
| 세션 | 내용은 서버에, ID는 브라우저에 | 사용자가 내용을 직접 고칠 수 없다 |
| 로그인 | ID를 바꾸고 아이디를 담는다 | 전의 ID를 남이 알 수 있다 |
| 로그아웃 | 세션을 없앤다 | 쿠키만 지우면 세션이 남는다 |
| 세션의 수명 | 그 세션의 요청이 없는 채 지난 시간으로 끝낸다 | 브라우저가 닫힌 것을 알 수 없다 |

{{< callout type="info" >}}
**용어 정리**
- **상태가 없다**: 요청 하나의 뜻을 앞의 요청에 기대지 않고 해석할 수 있다는 HTTP의 성질
- **지속 쿠키 / 세션 쿠키**: 끝나는 때를 정해 맡긴 쿠키 / 정하지 않아 브라우저의 세션과 함께 사라지는 쿠키
- **세션**: 여러 요청을 같은 ID로 묶어 서버가 기억하는 것
- **세션 ID**: 세션을 찾는 열쇠. 쿠키에 실을 때의 기본 이름은 `JSESSIONID`다
- **URL 재작성**: 쿠키 대신 주소의 경로 끝에 세션 ID를 붙이는 방법
- **세션 가로채기**: 로그인한 세션의 ID를 빼내 그 세션을 쓰는 공격
- **세션 고정**: 미리 알던 세션 ID로 로그인하게 해, 로그인한 세션을 함께 쓰는 공격
- **CSRF**: 다른 사이트의 화면 등이 사용자의 브라우저로 사용자가 뜻하지 않은 요청을 보내게 하는 공격
{{< /callout >}}
