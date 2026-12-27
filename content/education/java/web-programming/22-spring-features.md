---
title: "22. 스프링에서 지원하는 여러 가지 기능"
description: "인터셉터, 다국어, 파일 업로드, 메일을 문의 화면 하나로 잇는 방법. 끼우는 자리에 따라 달라지는 것, 갈아 끼우는 부품, 서버 밖과 주고받는 것"
summary: "앞뒤로 끼우는 사슬을 손으로 만들어 보기, HandlerInterceptor와 필터의 차이, MessageSource와 LocaleResolver, MultipartFile, MailSender"
date: 2026-03-23
weight: 22
aliases:
  - /education/java/web-programming/23-spring-features/
---

쇼핑몰에 문의 화면을 만든다고 하자. 로그인한 사람만 쓸 수 있고, 화면은 한국어와 영어로 나오고, 사진을 여러 장 붙일 수 있고, 문의가 들어오면 담당자에게 메일이 간다. 문의를 받는 일 자체는 단순한데 곁에 붙는 일이 넷이다. 이 장은 스프링이 그 넷을 어디에서 어떻게 맡는지 본다. 자바 예의 클래스는 `com.example` 패키지에 둔다. `package`와 `import`는 줄인다. 원리는 셋이다.

첫째, **끼우는 자리가 할 수 있는 일을 정한다.** 요청이 지나는 길의 어디에 서느냐에 따라 보이는 것도, 막을 수 있는 것도 다르다.

둘째, **무엇을 할지는 코드가 말하고, 어떻게 할지는 갈아 끼우는 부품이 맡는다.** 업무 코드에는 화면의 문장도, 메일 서버의 주소도 없다.

셋째, **서버 밖과 주고받는 것은 내 뜻대로 되지 않는다.** 들어온 파일의 이름은 보낸 쪽이 지은 것이고, 나간 메일은 거두어들일 수 없다.

---

## 1. 앞뒤로 끼우는 사슬 만들기

로그인을 확인하는 일은 문의에만 있지 않다. 주문에도, 회원 정보에도 같은 코드가 앞에 붙는다. 시간을 재는 일은 앞과 뒤에 모두 붙는다. 이런 일을 핸들러 밖으로 꺼내 앞뒤로 끼워 본다.

```java
interface Step {
  boolean before(String path);

  void done(String path);
}

class MiniChain {
  static void run(List<Step> steps,
      String path, Runnable handler) {
    int passed = 0;
    try {
      for (Step step : steps) {
        if (!step.before(path)) {
          return;
        }
        passed++;
      }
      handler.run();
    } finally {
      for (int i = passed - 1;
          i >= 0; i--) {
        steps.get(i).done(path);
      }
    }
  }
}
```

`before`가 `false`를 돌려주면 뒤의 것도 핸들러도 부르지 않는다. `done`은 `before`를 통과한 것만, 들어간 순서의 반대로 부른다. 시간을 재려고 `before`에서 시작한 때를 적은 것만 `done`에서 끝을 적어야 하기 때문이다. 핸들러가 예외를 던져도 `finally`가 있어 `done`은 불린다. 이 예의 `done`은 예외를 던지지 않는다고 하자. 스프링은 한 인터셉터의 마무리에서 예외가 나도 나머지의 마무리를 이어 간다.

핸들러는 자기 앞뒤에 무엇이 있는지 모른다. 스프링 MVC의 인터셉터가 이 모양이다.

---

## 2. 인터셉터

인터셉터는 `HandlerInterceptor`를 구현한 클래스다. `DispatcherServlet`은 요청을 맡을 핸들러를 찾은 다음 이 메서드들을 부른다. 세 메서드에 모두 기본 구현이 있어 필요한 것만 적는다.

| 메서드 | 불리는 때 | 불리지 않는 때 | 왜 |
|:----|:----|:----|:---|
| `preHandle` | 핸들러를 부르기 전 | 앞의 인터셉터가 멈췄다 | `false`를 돌려주면 여기서 끝난다. 응답은 스스로 적어 둔다 |
| `postHandle` | 핸들러가 돌아온 다음, 뷰를 그리기 전 | 누가 멈췄거나 핸들러가 예외를 던졌다 | 모델에 값을 더할 수 있는 자리다. 결과가 없으면 더할 데도 없다 |
| `afterCompletion` | 요청의 처리를 마칠 때. 뒤의 인터셉터가 멈춘 때도 든다 | 자기 `preHandle`이 `true`를 돌려주지 않았다 | 시작한 것을 마무리하는 자리다. 1절의 `done`이다 |

`preHandle`은 등록한 순서로, 나머지 둘은 반대 순서로 불린다. `afterCompletion`은 처리하지 못하고 나가는 예외를 매개변수로 받는다. `@ExceptionHandler`가 맡은 예외라면 이미 처리했으므로 `null`이 온다.

로그인한 사람만 들여보내는 인터셉터다.

```java
class LoginCheck
    implements HandlerInterceptor {
  @Override
  public boolean preHandle(
      HttpServletRequest request,
      HttpServletResponse response,
      Object handler)
      throws IOException {
    HttpSession session =
      request.getSession(false);
    if (session != null
        && session.getAttribute("user")
          != null) {
      return true;
    }
    response.sendRedirect(
      request.getContextPath()
        + "/login");
    return false;
  }
}
```

로그인하면 세션에 `user`를 담는다고 하자. `getSession(false)`는 세션이 없으면 만들지 않고 `null`을 돌려준다. 확인만 하려는데 `getSession()`을 부르면 로그인하지 않은 방문자마다 세션이 생긴다. 세션이 있다는 것만으로는 로그인했는지 알 수 없다. 5절에서 보듯 언어를 적어 두려고 만든 세션도 있다.

어느 요청에 끼울지는 설정에서 정한다.

```java
@Configuration
@ComponentScan
@EnableWebMvc
class WebConfig
    implements WebMvcConfigurer {
  @Bean
  LocaleResolver localeResolver() {
    return new SessionLocaleResolver();
  }

  @Override
  public void addInterceptors(
      InterceptorRegistry registry) {
    var language =
      new LocaleChangeInterceptor();
    language.setParamName("lang");
    registry.addInterceptor(language);
    registry
      .addInterceptor(new LoginCheck())
      .excludePathPatterns("/login");
  }

  @Override
  public void configureViewResolvers(
      ViewResolverRegistry registry) {
    registry.jsp(
      "/WEB-INF/views/", ".jsp");
  }
}
```

`localeResolver`와 언어를 바꾸는 인터셉터는 5절에서 본다. 주소를 정하지 않은 `LoginCheck`는 `@EnableWebMvc`가 등록한 부품이 핸들러를 찾은 요청이면 모두 끼어든다. 맡을 핸들러가 없는 요청에는 끼어들지 않는다. 로그인 화면은 빼야 한다. 빼지 않으면 로그인 화면으로 보낸 요청이 다시 로그인 화면으로 돌려보내지기를 되풀이한다.

{{< callout type="warning" >}}
막을 주소를 `addPathPatterns`에 하나씩 적으면, 나중에 더한 주소는 적기 전까지 열려 있다. 모두 막고 열어 둘 주소를 빼면, 빠뜨렸을 때 닫힌 채로 드러난다. 어느 쪽이든 끼울지 말지를 정하는 기준은 주소다. 남의 문의를 고치려는 것인지는 주소만으로 알 수 없다. 자료를 보아야 아는 일은 업무 코드에서 살핀다.
{{< /callout >}}

---

## 3. 필터와 인터셉터

요청의 앞뒤에 끼우는 것으로 서블릿의 필터도 있다. 첫째 원리대로, 둘의 차이는 서 있는 자리에서 나온다. 파일이 든 요청을 받아 화면을 그리기까지, 멈추거나 예외가 나지 않았을 때의 차례다.

```text
┌─ 필터 ─────────────────────────┐
│ ┌─ DispatcherServlet ────────┐ │
│ │ 1. 파일이 든 본문 풀기     │ │
│ │ 2. 핸들러 찾기             │ │
│ │ ┌─ 인터셉터 ─────────────┐ │ │
│ │ │ 3. preHandle           │ │ │
│ │ │ 4. 핸들러              │ │ │
│ │ │ 5. postHandle          │ │ │
│ │ │ 6. 뷰 그리기           │ │ │
│ │ │ 7. afterCompletion     │ │ │
│ │ └────────────────────────┘ │ │
│ └────────────────────────────┘ │
└────────────────────────────────┘
```

| 견줄 것 | 필터 | 인터셉터 | 왜 |
|:----|:----|:----|:---|
| 끼어드는 요청 | 주소가 맞으면 어느 서블릿의 것이든 | `DispatcherServlet`이 핸들러를 찾은 것 | 핸들러를 찾을 때 끼울 인터셉터를 함께 묶는다 |
| 어느 메서드가 맡는지 | 모른다 | 핸들러가 메서드라면 `handler` 매개변수로 안다 | 필터가 돌 때는 핸들러를 찾기 전이다 |
| 요청과 응답 객체를 바꿔 넘기기 | 할 수 있다 | 할 수 없다 | 다음에 넘길 객체를 고르는 것은 `doFilter`를 부르는 쪽이다 |
| 들어가다가 던진 예외 | `@ExceptionHandler`에 가지 않는다 | `preHandle`에서 던진 것은 맞는 `@ExceptionHandler`가 맡을 수 있다 | 예외를 묻는 것도 `DispatcherServlet`이다 |
| 스프링의 빈 쓰기 | 서블릿 컨테이너가 만든 필터에는 넣어 주지 않는다. 빈으로 만든 필터에 일을 넘기는 `DelegatingFilterProxy`를 등록한다 | 설정에서 만들 때 넣는다 | 만드는 쪽이 넣을 수 있다 |

`handler`는 `@Controller`의 메서드라면 `HandlerMethod`라는 객체다. 메서드에 붙은 애노테이션도 읽을 수 있어서, 주소가 아니라 표시를 보고 할 일을 정하는 인터셉터도 만든다. 파일을 내주는 핸들러처럼 메서드가 아닌 것도 오므로 타입을 살피고 쓴다.

핸들러의 결과를 고치는 일에는 한계가 있다. `@ResponseBody`를 붙인 메서드의 값은 `postHandle`보다 먼저 응답에 쓴다. 응답이 확정된 뒤라면 `postHandle`에서 헤더를 더해도 나가지 않는다. 나가는 내용을 바꾸는 일은 응답 객체를 바꿔 넘길 수 있는 필터에 맞는다.

---

## 4. 문장을 코드 밖에 두기

두 언어로 나오는 화면을 만드는 가장 단순한 방법은 JSP를 둘 만드는 것이다. 그러면 칸을 하나 더할 때마다 두 곳을 고친다. 그 대신 화면에는 문장의 이름만 적고, 문장은 언어마다 파일로 둔다.

```text
messages.properties
  inquiry.title=문의하기
  inquiry.hello={0}님, 무엇을 도울까요?
  inquiry.send=보내기

messages_en.properties
  inquiry.title=Contact us
  inquiry.hello=Hi {0}, what''s up?
  inquiry.send=Send
```

파일은 클래스 경로의 맨 위에 둔다. 앞의 것이 기본이다. 이름으로 문장을 찾아 주는 것이 `MessageSource`다.

```java
@Configuration
class LanguageConfig {
  @Bean
  MessageSource messageSource() {
    var source =
      new ResourceBundleMessageSource();
    source.setBasename("messages");
    source.setDefaultEncoding("UTF-8");
    source
      .setFallbackToSystemLocale(false);
    return source;
  }
}
```

스프링은 이 부품을 `messageSource`라는 빈의 이름으로 찾아 쓴다. 이름이 다르면 만들어지기는 하는데 화면의 문장을 찾을 때 쓰지 않는다.

화면은 문장의 이름으로 부탁한다. 둘째 원리다.

```jsp
<%@ page contentType=
  "text/html; charset=UTF-8" %>
<%@ taglib prefix="spring" uri=
"http://www.springframework.org/tags" %>
<h1><spring:message
  code="inquiry.title"/></h1>
<p><spring:message
  code="inquiry.hello"
  htmlEscape="true">
  <spring:argument value="${user}"/>
</spring:message></p>
```

문장을 찾을 때는 언어와 지역을 함께 나타내는 로케일을 쓴다. `en-US`라면 다음 차례로 찾는다.

| 차례 | 찾는 파일 | 왜 |
|:----|:----|:---|
| 1 | `messages_en_US.properties` | 언어와 지역이 모두 맞는다 |
| 2 | `messages_en.properties` | 지역은 달라도 읽을 수 있다 |
| 3 | 서버의 로케일에 맞는 파일 | 앞의 둘이 하나도 없을 때만 거친다. 위의 설정에서는 껐다 |
| 4 | `messages.properties` | 어느 것도 없을 때의 기본이다 |

셋째 단계는 놀라운 결과를 낸다. 기본 파일이 한국어이고 한국어 파일을 따로 두지 않았는데 서버의 로케일이 영어라면, 한국어를 바라는 사람에게 영어가 나온다. 같은 코드가 서버에 따라 달라지지 않게 하려고 `setFallbackToSystemLocale(false)`로 끈다.

영어 파일은 있는데 그 안에 이름 하나가 빠졌다면 셋째 단계를 거치지 않는다. 고른 파일에서 기본 파일로 거슬러 올라가며 찾는다. 그래서 기본 파일에 문장이 있으면, 번역한 파일에 빠져도 기본 문장이 나온다. 어느 파일에도 없으면 예외가 나고 화면이 그려지다가 멈춘다.

{{< callout type="warning" >}}
영어 파일의 `what''s`는 잘못 적은 것이 아니다. 값을 넘겨 채우는 문장에서 작은따옴표는 글자가 아니라 기호다. 하나만 적으면 `whats up?`으로 나오고, 그 뒤에 `{0}`이 있으면 값도 들어가지 않는다. 두 번 적어야 하나가 나온다. 넘기는 값이 없는 문장은 그대로 내보내므로 한 번만 적는다. 또 따로 정하지 않으면 `<spring:message>`는 값에 든 `<`도 그대로 내보낸다. `htmlEscape="true"`를 붙이면 값을 채운 문장에서 HTML에 뜻이 있는 글자를 바꿔 내보낸다. 사용자가 적은 값을 넘기는 자리에 붙인 까닭이다.
{{< /callout >}}

---

## 5. 어느 언어인지 정하기

어느 로케일로 찾을지는 `LocaleResolver`가 답한다. 종류를 바꿔 끼우면 답을 얻는 곳이 바뀐다. 컨트롤러와 화면은 그대로다.

| 종류 | 답을 얻는 곳 | 바꿀 수 있나 | 왜 |
|:----|:----|:----|:---|
| `AcceptHeaderLocaleResolver` | 브라우저가 보낸 `Accept-Language` 헤더 | 없다. 바꾸려 하면 예외가 난다 | 브라우저의 설정을 서버가 고칠 수는 없다. 빈을 두지 않으면 이것을 쓴다 |
| `SessionLocaleResolver` | 세션. 적은 것이 없으면 위의 헤더 | 있다 | 고른 언어가 세션과 함께 사라진다 |
| `CookieLocaleResolver` | 쿠키. 적은 것이 없으면 위의 헤더 | 있다 | 브라우저가 쿠키를 가지고 있는 동안 기억한다. 수명을 정하면 브라우저를 닫은 뒤에도 남는다 |

2절의 설정이 `SessionLocaleResolver`를 끼웠다. 이 부품도 `localeResolver`라는 이름으로 찾는다. 그런데 `@EnableWebMvc`도 헤더를 읽는 것을 같은 이름으로 등록한다. 스프링 컨테이너가 같은 이름을 덮어쓰게 두었다면 나중에 등록한 정의가 남는다. 이 예에서는 `@EnableWebMvc`를 붙인 `WebConfig`에 두어, 세션을 읽는 것이 나중에 등록된다. 스캔으로 찾은 `LanguageConfig`에 두면 먼저 등록되어, 오류 없이 헤더를 읽는 것으로 바뀐다.

고른 언어를 적는 것은 2절에서 등록한 `LocaleChangeInterceptor`다. `preHandle`에서 `lang`이라는 매개변수가 있는지 보고, 있으면 `LocaleResolver`에 그 로케일로 바꾸라고 한다. 화면에는 링크만 두면 된다.

```jsp
<a href="?lang=ko">한국어</a>
<a href="?lang=en">English</a>
```

이 인터셉터를 `LoginCheck` 앞에 둔 데에는 까닭이 있다. 로그인하지 않은 사람이 `/inquiries/new?lang=en`으로 들어왔다고 하자. `LoginCheck`가 앞에 있으면 먼저 멈춰, 영어를 세션에 적지 못한다. 돌려보낸 로그인 화면은 그전에 정해진 언어로 나온다. 첫째 원리가 말하는 자리에는 줄을 선 차례도 든다.

매개변수로 온 것은 밖에서 온 것이다. `lang=fr`처럼 파일이 없는 언어도 그대로 적히고, 문장은 기본 파일에서 나온다. 로케일로 읽을 수 없는 글자가 오면 예외가 난다. `setIgnoreInvalidLocale(true)`로 두면 그런 값은 없던 것으로 친다. 한국어와 영어만 고르게 하는 기능은 아니다.

컨트롤러에서 로케일이 필요하면 `Locale` 타입의 매개변수를 둔다. `LocaleResolver`가 답한 것이 들어온다. 바뀌는 것은 이름을 붙여 둔 화면의 문장이다. 데이터베이스에 한국어로 적은 상품 설명은 로케일이 바뀌어도 한국어다. 그것까지 나누려면 언어마다 설명을 따로 저장해야 한다.

---

## 6. 파일 받기

사진을 붙이는 폼이다. 앞의 화면에 이어 적는다.

```jsp
<form method="post"
    enctype="multipart/form-data">
  <textarea name="text"></textarea>
  <input type="file" name="photos"
    accept="image/*" multiple>
  <button><spring:message
    code="inquiry.send"/></button>
</form>
```

`enctype`이 있어야 파일의 내용이 실린다. 없으면 파일의 이름만 글자로 온다. 여러 장을 고르면 같은 이름 `photos`로 구획이 여러 개 온다. 이 본문을 구획으로 나누는 것은 서블릿 컨테이너다. 그래서 얼마까지 받을지는 `DispatcherServlet`을 서블릿으로 등록할 때 정한다.

```xml
<multipart-config>
  <max-file-size>
    5000000
  </max-file-size>
  <max-request-size>
    20000000
  </max-request-size>
</multipart-config>
```

`web.xml`에서 `DispatcherServlet`을 적은 `<servlet>` 안에 넣는다. 파일 하나와 요청 전체의 한도이고, 단위는 바이트다. 코드로 등록한다면 같은 값을 `setMultipartConfig`에 넘긴다. 한도를 적지 않으면 컨테이너는 이 값으로는 크기를 막지 않는다. 이 설정 자체가 없으면 컨테이너가 본문을 나누지 않는다.

함께 온 글의 인코딩도 본문을 나누기 전에 정해져 있어야 한다. 나누면서 글자로 바꾸기 때문이다. `web.xml`의 `<request-character-encoding>`에 UTF-8을 적거나 필터에서 정한다. 인터셉터는 늦다. 첫째 원리다.

서블릿은 나눈 구획 하나를 `Part`로 나타낸다. 스프링에서 이것을 맡는 부품이 `MultipartResolver`다. 요청을 감싸, 파일이 든 구획을 `MultipartFile`로 꺼낼 수 있게 한다. 글이 든 구획은 요청 매개변수로 읽는다. `multipartResolver`라는 이름의 빈으로 둔다.

```java
@Configuration
class UploadConfig {
  @Bean
  MultipartResolver
      multipartResolver() {
    return new
     StandardServletMultipartResolver();
  }

  @Bean
  PhotoStore photoStore() {
    return new PhotoStore(
      Path.of("/data/photos"));
  }
}
```

컨트롤러는 파일 구획 하나를 `MultipartFile` 하나로 받는다. 여럿이면 목록으로 받는다.

```java
@Controller
@RequestMapping("/inquiries/new")
class InquiryController {
  private final PhotoStore photos;
  private final InquiryMail mail;

  InquiryController(PhotoStore photos,
      InquiryMail mail) {
    this.photos = photos;
    this.mail = mail;
  }

  @GetMapping
  String form() {
    return "inquiry";
  }

  @PostMapping
  String send(
      @RequestParam("text") String text,
      @RequestParam("photos")
      List<MultipartFile> files)
      throws IOException {
    int count = 0;
    for (MultipartFile file : files) {
      if (!file.isEmpty()) {
        photos.save(file);
        count++;
      }
    }
    mail.received(text, count);
    return "redirect:/inquiries/new";
  }
}
```

문의를 데이터베이스에 적는 코드와, 그림이 맞는지 살피는 코드는 줄였다. 그대로는 그림이 아닌 파일도 저장된다. 사진을 고르지 않고 보내도 목록은 비지 않는다. 브라우저는 `photos`라는 구획 하나를 파일 이름과 내용이 빈 채로 보낸다. `isEmpty`는 이런 구획과, 고르기는 했는데 크기가 0인 파일을 가려낸다.

```java
class PhotoStore {
  private final Path dir;

  PhotoStore(Path dir) {
    this.dir = dir;
  }

  String save(MultipartFile file)
      throws IOException {
    String name =
      UUID.randomUUID().toString();
    file.transferTo(dir.resolve(name));
    return name;
  }
}
```

셋째 원리다. 파일과 함께 온 것은 모두 보낸 쪽의 말이다. 요청은 브라우저를 거치지 않고도 만들 수 있으므로, 폼의 `accept`는 고르는 창을 도울 뿐 막지 못한다.

| 온 것 | 그대로 쓰면 | 대신 할 일 | 왜 |
|:----|:----|:----|:---|
| `getOriginalFilename()` | `../`가 든 이름이 정한 폴더 밖에 저장되고, 같은 이름은 남의 파일을 덮는다 | 이름을 새로 짓는다. 원래 이름은 보여 줄 글자로만 적어 둔다 | 이름은 요청에 적힌 글자다 |
| `getContentType()` | 그림이라고 적힌 HTML을 그림으로 믿는다 | 내용을 읽어 그림으로 풀리는지 본다 | 형식도 요청에 적힌 글자다 |
| `getSize()` | 믿어도 된다 | 업무에 맞는지만 본다 | 컨테이너가 받은 내용을 센 것이다 |

저장할 자리도 가려야 한다. 웹 애플리케이션의 폴더 안이고 이름이 `.jsp`로 끝나면 서블릿 컨테이너가 JSP로 다룰 수 있다. 그 주소를 요청하는 것만으로 남이 적은 코드가 서버에서 실행된다. 애플리케이션 밖의 폴더에 두고, 내줄 때는 컨트롤러가 읽어 보낸다. 목록에 작은 그림이 필요하면 저장할 때 줄인 것을 함께 만들어 둔다. 풀어서 줄이는 동안 그림인지도 드러난다. 다만 파일은 작아도 풀면 아주 큰 그림이 있으므로, 가로와 세로를 먼저 보고 푼다.

`MultipartFile`의 내용은 메모리나 임시 파일에 있고, 요청이 끝나면 치워진다. `MultipartFile`을 간직했다가 나중에 읽을 수 없다. 뒤에도 쓸 내용은 요청을 처리하는 동안 따로 저장한다.

한도를 넘으면 컨테이너가 예외를 던지고, 스프링은 크기 때문임을 알아보면 `MaxUploadSizeExceededException`으로 바꾼다. 3절의 그림에서 본문 풀기는 핸들러 찾기보다 앞이다. 그래서 `InquiryController`에 둔 `@ExceptionHandler`는 이 예외를 받지 못한다. 어느 컨트롤러가 맡을지 정해지기 전이다. 모든 컨트롤러에 걸리는 `@ControllerAdvice`에 두면 받는다. 아무도 맡지 않으면 스프링 MVC의 기본 부품이 413으로 답한다.

{{< callout type="info" >}}
같은 까닭으로, 로그인하지 않은 사람이 보낸 파일도 `LoginCheck`가 막기 전에 이미 구획으로 나뉘어 있다. 저장되지 않고 치워지지만 푸는 수고는 했다. 풀기 전에 막으려면 필터에서, 본문을 읽지 않고 살핀다. 그때까지 네트워크로 도착한 바이트까지 되돌리지는 못한다.
{{< /callout >}}

---

## 7. 메일 보내기

메일을 보내는 일은 메일 서버에 접속해 정해진 말을 주고받는 것이다. 그 규약이 SMTP다. 업무 코드는 `MailSender`에 보낼 것만 말한다.

```java
@Component
class InquiryMail {
  private static final Logger log =
    LoggerFactory.getLogger(
      InquiryMail.class);
  private final MailSender sender;

  InquiryMail(MailSender sender) {
    this.sender = sender;
  }

  void received(String text,
      int photos) {
    var mail = new SimpleMailMessage();
    mail.setFrom("shop@example.com");
    mail.setTo("desk@example.com");
    mail.setSubject("새 문의");
    mail.setText(text
      + "\n사진 " + photos + "장");
    try {
      sender.send(mail);
    } catch (MailException e) {
      log.warn("문의 메일 실패", e);
    }
  }
}
```

어느 서버로 어떻게 보내는지는 설정에 있다. 보내는 대신 내용을 적어 두기만 하는 `MailSender`로 바꿔 끼워도 `InquiryMail`은 그대로다. 둘째 원리다.

```java
@Configuration
class MailConfig {
  @Bean
  JavaMailSender mailSender() {
    var sender =
      new JavaMailSenderImpl();
    sender.setHost("mail.example.com");
    sender.setPort(587);
    sender.setUsername(
      System.getenv("MAIL_USER"));
    sender.setPassword(
      System.getenv("MAIL_PASSWORD"));
    sender.setDefaultEncoding("UTF-8");
    var more =
      sender.getJavaMailProperties();
    more.put("mail.smtp.auth", "true");
    more.put(
      "mail.smtp.starttls.required",
      "true");
    more.put(
      "mail.smtp.connectiontimeout",
      "5000");
    more.put("mail.smtp.timeout",
      "5000");
    return sender;
  }
}
```

비밀번호를 코드에 적으면 소스를 보는 사람이 모두 알게 된다. 그래서 실행할 때 환경 변수로 받는다. 접속을 암호화하는 방법은 둘이고, 접속한 포트에서 서버가 받는 방법과 맞아야 한다.

| 방법 | 메일을 맡길 때 쓰는 표준 포트 | 설정 | 왜 |
|:----|:----|:----|:---|
| 평문으로 접속해 암호화로 바꾸기 | 587 | `mail.smtp.starttls.required` | 암호화로 바꾸지 못하면 실패로 끝낸다. `enable`만 켜면, 서버가 STARTTLS를 모를 때 평문으로 이어 간다 |
| 처음부터 암호화해 접속하기 | 465 | `mail.smtp.ssl.enable` | 평문으로 말하는 때가 없다 |

`send`가 예외 없이 돌아왔다고 메일이 도착한 것은 아니다.

| 일어난 일 | 코드가 아는 것 | 왜 |
|:----|:----|:---|
| 서버에 접속하지 못했다 | `MailSendException` | 보내는 동안 난 일이다 |
| 비밀번호가 틀렸다 | `MailAuthenticationException` | 서버가 바로 거절한다 |
| 서버가 맡았고 접속도 잘 끝났다 | 예외 없이 돌아온다 | 받는 사람에게 전하는 일은 그다음이다 |
| 서버는 맡았는데 그 답을 읽기 전에 접속이 끊겼다 | 예외가 난다. 맡았는지는 모른다 | 메일을 넘긴 것과 답을 받은 것은 다른 일이다 |
| 맡은 다음에, 받는 사람이 없다고 드러났다 | 모른다 | `send`는 이미 돌아왔다. 알게 되더라도 보낸 주소로 온 반송 메일에서다 |

`MailException`은 검사하지 않는 예외라, 잡지 않으면 문의까지 실패로 답한다. 문의는 이미 받았고, 알림이 되었는지가 문의의 성공을 정하지 않는다. 그래서 `received`는 예외를 기록하고 돌아온다. 가입을 확인하는 메일처럼 가지 않으면 다음 일을 할 수 없는 것이라면 실패를 알려야 한다. 어느 쪽인지는 업무가 정한다.

메일은 되돌릴 수 없다. 문의를 적는 트랜잭션 안에서 보내면, 뒤에 되돌려져도 담당자는 없는 문의의 메일을 받는다. 그래서 트랜잭션이 확정된 다음에 보낸다. 파일도 트랜잭션에 들지 않는다. 사진을 저장한 뒤 문의를 적다가 실패하면, 데이터베이스는 되돌려져도 사진은 폴더에 남는다.

메일 서버가 느리면 그동안 사용자도 기다린다. 설정의 두 제한 시간은 접속할 때와 서버의 답을 읽을 때 기다리는 한도다. 적지 않으면 끝없이 기다릴 수 있다. 보내는 데 걸리는 시간 전체의 한도는 아니다. 기다리지 않게 하려면 `received`에 `@Async`를 붙인다. 그러면 다른 스레드가 `received`를 실행하고, 컨트롤러는 메일이 끝나기를 기다리지 않는다. 이 표시는 `@EnableAsync`로 읽는 부품을 등록해야 듣고, 그 부품은 빈을 둘러싼 프록시에서 일한다. 같은 객체 안에서 부르면 듣지 않는다. 다른 스레드에는 요청이 없다. `MultipartFile`이나 요청의 로케일처럼 요청에 딸린 것은 넘기기 전에 값으로 꺼내 둔다.

글자만 보낼 때는 `SimpleMailMessage`로 된다. HTML이나 첨부 파일은 `JavaMailSender`로 `MimeMessage`를 만들고 `MimeMessageHelper`로 채운다. 사용자가 적은 글을 HTML에 넣을 때는 화면에서처럼 `<`와 `&` 들을 바꿔 넣는다.

---

## 8. 문의 하나를 따라가기

로그인한 사람이 문의 화면에서 영어를 고르고, 사진 두 장을 붙여 보낸다. 폼에 보낼 주소를 적지 않았으므로 브라우저는 보고 있던 주소로 보낸다. `POST /inquiries/new?lang=en`이다.

| 차례 | 하는 일 | 왜 |
|:--|:-------|:---|
| 풀기 | 컨테이너가 본문을 글 하나와 사진 둘로 나누고, `MultipartResolver`가 감싼다 | 본문의 형식이 `multipart/form-data`다 |
| 찾기 | `InquiryController`의 `send`를 찾고, 언어와 로그인의 인터셉터를 함께 묶는다 | 주소와 HTTP 메서드가 맞는다 |
| 언어 | 세션에 영어를 적고 지나간다 | 주소에 `lang=en`이 있다 |
| 로그인 | 세션에 `user`가 있어 지나간다 | `true`를 돌려준다 |
| 저장 | 사진마다 새 이름을 지어 폴더에 옮긴다 | 온 이름은 믿지 않는다 |
| 알림 | `MailSender`가 메일 서버에 넘긴다 | 실패해도 문의는 남는다 |
| 답하기 | `/inquiries/new`로 리다이렉트한다 | 새로 고쳐도 문의를 다시 보내지 않는다 |
| 다시 그리기 | `lang`이 없는 새 요청인데도 `messages_en`의 문장이 나온다 | `LocaleResolver`가 세션에서 영어를 답한다 |

로그인하지 않았다면 풀기까지는 같고, 로그인에서 `/login`으로 돌려보낸다. `send`는 불리지 않고 임시 파일은 치워진다. 사진이 한도를 넘었다면 풀기에서 끝나, 인터셉터도 불리지 않는다.

언어와 로그인은 줄을 선 자리에서 제 일을 했고(첫째 원리), `send`에는 문장도 메일 서버도 나오지 않으며(둘째 원리), 온 파일의 이름은 버렸고 메일은 실패해도 문의를 막지 않았다(셋째 원리).

## 핵심 정리

| 개념 | 핵심 | 왜 |
|:-----|:-----|:---|
| 인터셉터 | `DispatcherServlet`이 핸들러의 앞뒤에서 부르는 부품 | 여러 핸들러에 되풀이되는 일을 한곳에 둔다 |
| `preHandle` | `false`를 돌려주면 핸들러를 부르지 않는다 | 응답을 스스로 적고 멈춘다 |
| `afterCompletion` | 자기 `preHandle`을 통과한 것만 반대 순서로 불린다 | 시작한 것만 마무리한다 |
| 필터와의 차이 | 필터는 서블릿의 앞에, 인터셉터는 핸들러를 찾은 다음에 선다 | 자리에 따라 보이는 것과 막을 수 있는 것이 다르다 |
| `MessageSource` | 이름과 로케일로 문장을 찾아 준다 | 언어를 더해도 화면을 고치지 않는다 |
| `LocaleResolver` | 이 요청의 로케일을 답한다 | 헤더, 세션, 쿠키를 갈아 끼울 수 있다 |
| `MultipartFile` | 본문의 파일 구획 하나 | 이름과 형식은 보낸 쪽의 말이다 |
| 받는 한도 | 서블릿을 등록할 때 정한다 | 본문을 나누는 것은 컨테이너다 |
| `MailSender` | 보낼 것을 받아 메일 서버에 넘긴다 | 예외 없이 돌아와도 도착했다는 뜻은 아니다 |

{{< callout type="info" >}}
**용어 정리**
- **인터셉터**: 핸들러를 부르기 전과 부른 뒤, 그리고 요청 처리가 끝난 뒤에 일을 끼우는 스프링 MVC의 부품
- **로케일**: 언어와 지역을 함께 나타내는 값. `ko`나 `en-US`처럼 적는다
- **메시지 코드**: 화면의 문장에 붙인 이름. `inquiry.title`이 그렇다
- **구획**: `multipart/form-data` 본문에서 칸 하나가 차지하는 부분. 파트라고도 한다
- **SMTP**: 메일을 메일 서버에 넘길 때 쓰는 규약
- **STARTTLS**: 평문으로 접속한 다음 그 접속을 암호화로 바꾸는 명령
{{< /callout >}}
