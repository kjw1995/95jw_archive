---
title: "03. 보안과 추적성"
date: 2026-04-23
weight: 3
---

[01. REST 기초](../01-basics)에서 서버는 대화를 기억하지 않는다고 했고, 로그인 같은 상태는 클라이언트가 토큰으로 들고 다닌다고 했다. [02](../02-resource-design)장은 401과 403의 차이를 "누군지 모른다"와 "알지만 안 된다"로 갈랐다. 이 장은 그 토큰이 어떻게 생겼고 어디서 오는지, 그리고 요청 하나를 어떻게 지키고 남기는지다. 원리는 셋이다. 첫째, **요청마다 누구인지, 되는지, 맞는지를 다시 묻는다.** 무상태라 앞 요청의 답을 믿을 수 없으므로 인증, 인가, 검증이 요청마다 반복되고, 보통 그 순서가 실패 코드의 순서가 된다. 401, 403, 400. 둘째, **추적 없는 보안은 없다.** 요청 열 대의 서버를 지나는 분산 환경에서 사고를 잇는 실은 요청 ID 하나이고, 그 로그가 두 번째 유출 경로가 되지 않게 민감한 것은 지우고 남긴다. 셋째, **비밀은 보내지 않고 증명만 보낸다.** 비밀번호 대신 토큰을, 제3자에게는 비밀번호 대신 권한만을(OAuth), 회사 안에서는 한 번의 로그인을(SSO). 토큰은 짧게 살고, 갱신은 따로 하며, 서명은 위조를 막지만 내용을 숨기지는 않는다. 이 PC에서 JDK만으로 JWT를 만들고 검증하고 위조해 본 결과와 GitHub의 401·OAuth 끝점 응답, 로컬 서버의 접근 로그를 실었다.

---

## 1. REST API 보안 아키텍처

```text
    Client              Server
  ┌────────┐     ┌──────────────┐
  │Request │     │ Authenticate │
  │ +Token │ ──► │   (누구?)    │
  │ +Data  │     └──────┬───────┘
  └────────┘            ▼
                 ┌──────────────┐
                 │  Authorize   │
                 │   (권한?)    │
                 └──────┬───────┘
                        ▼
                 ┌──────────────┐
                 │  Validate    │
                 │  (데이터?)   │
                 └──────┬───────┘
                        ▼
                 ┌──────────────┐
                 │   Logging    │
                 │  (기록/추적) │
                 └──────────────┘
```

| 단계 | 묻는 것 | 실패하면 | 왜 이 순서인가 |
|:-----|:-------|:--------|:-------------|
| 인증 | 누구인가 | 401 | 누군지 모르면 권한을 따질 수 없다 |
| 인가 | 이 사람이 이것을 해도 되나 | 403 | 알아야 판단한다 |
| 검증 | 보낸 데이터가 맞나 | 400 | 권한 없는 사람의 데이터는 볼 필요도 없다 |
| 로깅 | 무슨 일이 있었나 | - | 위 셋의 결과를 남긴다. 사고는 나중에 안다 |

첫째 원리의 표다. 요청 하나가 서버에 들어오면 이 순서로 문을 지나고, 어느 문에서든 막히면 거기서 끝난다. 순서가 뒤바뀌면 새는 것이 생긴다. 검증을 먼저 하면 로그인도 안 한 사람에게 "이메일 형식이 틀렸다"고 친절히 알려 주는 것이고, 인가를 건너뛰면 로그인만 하면 남의 데이터가 보인다. 각 문은 서로 모르고 자기 것만 묻되, **막히면 빨리** 끝내야 뒤의 비싼 일을 안 한다.

다만 HTTP 규격이 이 순서를 정한 것은 아니다. 본문을 읽어야 어느 자원인지 아는 객체 단위 인가는 파싱 뒤에 오고, 4절 같은 스프링 MVC 컨트롤러에서는 `@RequestBody`의 `@Valid` 검증이 인자를 만들 때 먼저 돌고, `@PreAuthorize` 같은 메서드 보안은 그 뒤 메서드를 부를 때 돈다. 원칙은 "누군지 모르는 상대에게 많이 알려 주지 않는다"이고, 위의 순서는 그 원칙을 지키는 기본값이다. 로깅은 문 하나라기보다 이 과정 전체를 감싸서 성공과 실패를 모두 남긴다.

---

## 2. REST API 로깅

```text
┌──────┐  ┌──────┐  ┌──────┐
│ MSA  │  │ MSA  │  │ MSA  │
│  A   │  │  B   │  │  C   │
└──┬───┘  └──┬───┘  └──┬───┘
   │         │         │
   ▼         ▼         ▼
┌─────────────────────────┐
│     중앙 로그 서버      │
│  트랜잭션 추적 / 분석   │
└─────────────────────────┘
```

| 목적 | 뜻 | 왜 로그여야 하나 |
|:-----|:---|:---------------|
| 디버깅 | 어느 서비스에서 터졌나 | 디버거를 붙일 수 없는 곳이 운영이다 |
| 트랜잭션 추적 | 한 요청이 지난 서비스들을 잇는다 | 요청 ID 하나가 열 대의 로그를 꿴다 |
| 패턴 분석 | 누가 언제 무엇을 많이 부르나 | 색인하고 모으고 나눈다 |
| 장애 재구성 | 그때의 흐름을 좁혀 간다 | 상태와 동시성까지 같을 수는 없으니 로그는 단서다 |

둘째 원리다. 한 대에서 돌던 시절의 로그는 한 파일이었다. 요청이 서비스 셋을 지나는 지금은 로그가 세 곳에 남고, 그것을 하나의 이야기로 잇는 것이 **요청 ID**다. 들어오는 문에서 ID를 하나 매기고, 뒤로 부르는 모든 호출에 헤더로 넘기며, 모든 로그 줄에 찍는다. 받는 쪽은 새로 만들지 않고 받은 ID를 이어 쓴다. 이것을 표준으로 정한 것이 W3C의 `traceparent` 헤더다. 여러 서비스에 걸쳐 그대로 유지되는 `trace-id`와 호출마다 새로 매기는 `parent-id`가 함께 실려, 어느 호출이 어느 호출을 불렀는지까지 잇는다. Micrometer Tracing이나 OpenTelemetry가 그 값을 만들고 넘기는 일을 대신한다. 아래 필터는 그보다 단순한, 한 서비스 안에서 한 요청의 로그를 묶는 예다. 이 PC의 jwebserver도 요청마다 `127.0.0.1 - - [03/12월/2026:10:37:50 +0900] "GET /H2.java HTTP/1.1" 200 -`처럼 한 줄을 남긴다. 누가, 언제, 무엇을, 결과가 어땠나. 1990년대 웹 서버부터 내려온 이 한 줄(Common Log Format)이 로그의 최소 단위다. 다만 이 줄에는 걸린 시간도 요청 ID도 없어서, 아래 필터가 그 둘을 더한다.

```java
@Component
class RequestLogFilter
        extends OncePerRequestFilter {

    static final Logger log =
        LoggerFactory.getLogger(
            RequestLogFilter.class);

    @Override
    protected void doFilterInternal(
            HttpServletRequest req,
            HttpServletResponse res,
            FilterChain chain)
            throws ServletException,
                   IOException {
        String id = UUID.randomUUID()
            .toString();
        MDC.put("reqId", id);
        res.setHeader("X-Request-Id",
            id);
        long start = System.nanoTime();
        try {
            chain.doFilter(req, res);
        } finally {
            long ms = (System.nanoTime()
                - start) / 1_000_000;
            log.info("{} {} {} {}ms",
                req.getMethod(),
                req.getRequestURI(),
                res.getStatus(), ms);
            MDC.remove("reqId");
        }
    }
}
```

필터 하나가 문의 역할이다. 요청이 들어올 때 ID를 만들어 MDC(스레드에 붙는 로그 문맥)에 넣으면, 이 요청을 처리하는 동안 같은 스레드에서 찍히는 로그 줄이 그 ID를 꺼내 쓸 수 있다. 3절의 패턴에 `%X{reqId}`를 넣어야 실제로 찍힌다. 다른 스레드로 넘긴 비동기 작업에는 MDC가 따라가지 않으니 따로 옮겨 준다. 같은 ID를 응답 헤더 `X-Request-Id`로 돌려주면 고객 문의 때 그 값으로 로그를 찾는다.

`finally`에서 지우는 것은 스레드가 풀에서 재사용되기 때문이다. 안 지우면 다음 요청의 로그에 남의 ID가 붙는다. `MDC.clear()`가 아니라 자기 키만 지우는 것은 다른 필터가 넣은 값(추적 ID 등)까지 날리지 않기 위해서다. 그리고 이 필터가 재는 시간과 상태는 동기 처리가 정상으로 돌아온 경우의 값이다. 예외가 빠져나오면 상태가 아직 200일 수 있고(최종 상태는 그 뒤 오류 처리에서 정해진다), 비동기 요청은 첫 디스패치까지만 잰다. 최종 상태까지 정확히 남기려면 컨테이너의 접근 로그를 함께 쓴다. 스프링 부트가 이 필터를 서블릿 필터로 등록하는 기본 구성에서, 스프링 시큐리티에 막힌 401과 403까지 남기려면 이 필터에 `@Order`를 줘서 보안 필터 체인보다 앞에 둔다. 순서를 안 주면 보안 필터 뒤에 서서 막힌 요청은 보지 못한다.

| 자리 | 언제 도는가 | 왜 고르나 |
|:-----|:----------|:---------|
| 서블릿 필터 | 스프링보다 앞, 모든 요청 | 정적 파일까지 전부. 요청 ID는 여기 |
| 스프링 인터셉터 | 컨트롤러 앞뒤 | 어느 핸들러가 받았는지 안다 |
| AOP | 서비스 메서드 앞뒤 | 비즈니스 단위의 시간 |

서블릿 필터의 원리는 [자바 웹 08](../../../java/web-programming/08-filter-and-listener)장에서 봤다.

---

## 3. 로깅 베스트 프랙티스

| 항목 | 뜻 | 예 | 왜 |
|:-----|:---|:---|:---|
| 타임스탬프 | 언제 | `2026-09-15T10:30:03.123+09:00` | 순서와 간격이 사고의 절반. 여러 날, 여러 지역의 로그를 합치려면 날짜와 시간대까지 |
| 레벨 | 얼마나 중요한가 | `INFO`, `WARN`, `ERROR` | 운영에서는 INFO 이상만 |
| 스레드 | 어느 스레드가 | `exec-1` | 동시 요청의 줄이 섞인다 |
| 로거 | 어느 클래스가 | `c.e.api.RequestLogFilter` | 어디서 찍었나 |
| 요청 ID | 어느 요청의 | `7c9e6679...` | 2절. 서비스 사이를 잇는다 |
| 메시지 | 무엇이 | `GET /api/users/123 200 45ms` | 메서드, 주소, 결과, 시간 |

```text
2026-09-15T10:30:03.123+09:00 [exec-1]
  INFO c.e.api.RequestLogFilter
  [7c9e6679...] GET /users/{id} 200 45ms
```

Logback의 패턴으로 쓰면 `%d{yyyy-MM-dd'T'HH:mm:ss.SSSXXX} [%thread] %-5level %logger{36} [%X{reqId}] %msg%n`이고, `%X{reqId}`가 2절의 MDC에서 요청 ID를 꺼낸다. 한 줄에 여섯 가지가 있어야 나중에 그 줄만 보고 "누가 언제 어디서 무엇을"이 재구성된다. 예시처럼 `/users/{id}` 같은 라우트 패턴으로 찍으려면 2절 필터의 `getRequestURI()` 대신 스프링이 요청에 남긴 매핑 패턴을 꺼내 쓴다.

### 민감 데이터 마스킹

```text
  원본          로그에 남는 것
┌──────────┐   ┌─────────────────────┐
│ 패스워드 │ → │ (남기지 않는다)     │
│ 카드번호 │ → │ ****-****-****-1234 │
│ 주민번호 │ → │ (남기지 않는다)     │
│ 이메일   │ → │ j***@example.com    │
└──────────┘   └─────────────────────┘

기법: 빼기 / 치환 / 셔플링 / 토큰화
```

```java
static String maskCard(String n) {
    if (n == null || n.length() < 4)
        return "****";
    return "****-****-****-"
        + n.substring(n.length() - 4);
}

static String maskEmail(String e) {
    if (e == null) return "***";
    int at = e.indexOf("@");
    if (at < 1 || at == e.length() - 1)
        return "***";
    return e.charAt(0) + "***"
        + e.substring(at);
}
```

이 PC에서 돌려 보면 `1234567812345678`은 `****-****-****-5678`로, `john@example.com`은 `j***@example.com`으로 나온다. `null`이거나, `@`가 없거나 맨 앞이나 맨 뒤에 있는 값은 통째로 `***`가 된다. 뒤 네 자리와 도메인은 남기는 이유가 있다. 고객 문의 때 "5678로 끝나는 카드"로 맞춰 볼 수 있어야 하고, 도메인도 대개는 개인을 특정하지 않는다. 다만 작은 회사의 도메인이나 첫 글자는 다른 필드와 합쳐지면 사람을 가리킬 수 있으니, 가린 값도 개인정보로 다룬다.

가장 좋은 마스킹은 애초에 남기지 않는 것이다. 비밀번호와 주민번호는 가리지 말고 빼고, 로그에는 미리 허용한 필드만 남긴다. 경로도 `/users/123` 대신 `/users/{id}` 같은 라우트 패턴으로 남기면 주소에 든 값이 새지 않는다. 개인식별정보를 꼭 남겨야 하면 치환, 셔플링, 암호화, 토큰화로 바꾼 값을 남긴다.

| DO | DON'T | 왜 |
|:---|:------|:---|
| 최초 호출자 기록 | 페이로드 전체 로깅 | 본문에는 무엇이 들었는지 모른다 |
| 요청 메타정보(시간, 상태, 크기) 기록 | 민감 데이터 평문 | 로그 서버는 DB보다 허술하기 쉽다. 크기는 본문 대신 바이트 수로 |
| 소요 시간 기록 | 스택 트레이스 전체 노출 | 내부 구조가 드러난다 |
| 에러 코드와 메시지 | 내부 경로 노출 | 공격의 지도가 된다 |
| 모니터링 연계 | DEBUG를 운영에 | 양이 곧 비용이고 노출이다 |

{{< callout type="warning" >}}
로그에 비밀번호, 토큰, 카드번호, 주민번호가 섞이는 것이 가장 흔한 사고다. 둘째 원리의 뒷면이다. **마스킹을 한 곳에 두고** 로깅 계층에서 일괄 적용해야 하고, 디버깅하려고 잠깐 푼 DEBUG 로그가 그대로 운영에 올라가 요청 본문을 통째로 남기는 일이 실제로 잦다. 로그 서버의 권한은 DB보다 느슨한 경우가 많아서, 로그에 들어간 비밀은 DB에 든 비밀보다 위험하다.
{{< /callout >}}

{{< callout type="info" >}}
**SLA(Service Level Agreement)**: 서비스 수준 계약. 응답 시간과 가용성의 약속이다. 로그의 소요 시간과 상태 코드를 모니터링에 연결하면 "99%의 요청이 300ms 안에 성공"이 지켜지는지 자동으로 센다.
{{< /callout >}}

---

## 4. RESTful 서비스 검증

| 검증 | 뜻 | 예 | 왜 |
|:-----|:---|:---|:---|
| 형식 | 모양이 맞나 | 이메일, 전화번호, 우편번호 | 뒤의 코드가 모양을 믿고 짜여 있다 |
| 필수값 | 있어야 할 것이 있나 | `name`, `email` | 없는 값으로 저장하면 나중에 터진다 |
| 범위 | 값이 말이 되나 | 나이 0~150, 가격 > 0 | 음수 가격은 문법상 정수다 |
| 비즈니스 규칙 | 우리 규칙에 맞나 | 이메일 중복 불가 | DB를 봐야 안다. 중복 같은 충돌은 409 |

첫째 원리의 셋째 문이다. 인증과 인가를 지난 요청이라도 데이터는 못 믿는다. 클라이언트는 버그가 있고, 사람은 실수하고, 공격자는 일부러 이상한 값을 보낸다. 검증의 목적은 **잘못된 데이터가 안으로 들어오기 전에** 400으로 돌려보내는 것이다. API를 공개하기 전에는 정상 요청과 잘못된 요청을 함께 보내, 상태 코드와 오류 본문이 계약대로 나오는지도 확인한다([05](../05-advanced)장 6절).

```java
record UserCreateRequest(
    @NotBlank @Size(min = 2, max = 50)
    String name,
    @NotBlank @Email
    String email,
    @NotNull @Min(0) @Max(150)
    Integer age,
    // 선택값: 들어왔을 때만 다섯 자리
    @Pattern(regexp = "^[0-9]{5}$")
    String zipCode) {}
```

```java
@PostMapping
ResponseEntity<User> create(
        @Valid @RequestBody
        UserCreateRequest req) {
    User user = users.create(req);
    return ResponseEntity
        .status(HttpStatus.CREATED)
        .body(user);
}
```

규칙을 코드가 아니라 **선언**으로 적는 것이 Bean Validation이다(2.0이 JSR 380이고, 3.0부터 패키지가 `jakarta.validation`이 됐다). 이 예처럼 `@RequestBody`에 `@Valid`를 붙인 인자는 컨트롤러에 들어오기 전에 검사되고, 어긋나면 `MethodArgumentNotValidException`이 나서 스프링 MVC가 기본으로 400을 준다. [HTTP 04](../../../network/http/04-http-status-codes)장의 전역 핸들러는 그 400의 본문을 아래 모양으로 다듬는 자리다. `@Pattern`은 `null`을 통과시키므로 `zipCode`는 없어도 되고, 필수로 받으려면 `@NotBlank`를 함께 붙인다. 컨트롤러 안에 `if (name == null)`을 쓰지 않는 이유는 규칙이 DTO 옆에 있어야 한눈에 보이고, 같은 DTO를 쓰는 모든 곳에서 같은 규칙이 돌기 때문이다.

```json
{
  "type": "/errors/validation",
  "title": "입력값 오류",
  "status": 400,
  "errors": [
    { "field": "email",
      "message": "형식이 아니다" },
    { "field": "age",
      "message": "0 이상이어야 한다" }
  ]
}
```

어느 필드가 왜 틀렸는지를 **전부** 돌려준다. 하나씩 알려 주면 사용자가 다섯 번 제출해야 한다. 다만 내부 규칙이나 남의 정보가 드러나는 메시지는 빼고, 클라이언트가 고칠 수 있는 것만 알린다. 형식은 [HTTP 04](../../../network/http/04-http-status-codes)장의 Problem Details를 따른다. `type`, `title`, `status`, `detail`, `instance`가 RFC 9457의 표준 멤버이고 `errors`는 이 API가 더한 확장이라, 핸들러에서 `ProblemDetail`에 직접 채워야 이 모양이 나온다. 전역 핸들러에 모든 예외를 500으로 바꾸는 포괄 처리가 있으면 깨진 JSON(`HttpMessageNotReadableException`)까지 500이 되니, 그 예외는 400으로 따로 잡는다.

---

## 5. 인증과 인가

```text
Authentication     Authorization
┌───────────┐     ┌───────────┐
│  누구?    │     │  무엇을?  │
│ Who are   │     │ What can  │
│  you?     │     │  you do?  │
│ (신원확인)│     │ (권한확인)│
└─────┬─────┘     └─────┬─────┘
      ▼                 ▼
   토큰 발급         접근 허용/거부
```

| 구분 | 인증 (Authentication) | 인가 (Authorization) | 왜 나누나 |
|:-----|:---------------------|:--------------------|:---------|
| 질문 | 누구인가 | 무엇을 해도 되나 | 다른 질문이다 |
| 근거 | 비밀번호, 토큰, 인증서 | 역할, 소유, 정책 | 근거의 출처가 다르다 |
| 시점 | 먼저 | 인증 뒤 | 누군지 알아야 권한을 찾는다 |
| 실패 | 401 | 403 | [HTTP 04](../../../network/http/04-http-status-codes)장 |

이 PC에서 GitHub API의 `/user`를 엉터리 토큰으로 부르면 401과 "Bad credentials"가 오고, 토큰 없이 부르면 401과 "Requires authentication"이 온다. 누군지 확인이 안 됐다는 뜻이고, 같은 토큰을 다시 보내도 401이었다. 규격은 401에 인증 방법을 알리는 `WWW-Authenticate`를 반드시 실으라고 하지만, GitHub의 두 답에는 그 헤더가 없었다. 올바른 토큰이라도 그 토큰에 없는 권한의 자원을 부르면 GitHub는 403이나 404를 준다(비공개 자원이면 [02](../02-resource-design)장의 404 숨김). 인증 실패가 짧은 시간에 쌓이면 올바른 토큰에도 잠시 403을 준다고 문서에 적혀 있다. 두 코드를 섞어 쓰는 API가 많은데, 클라이언트의 다음 행동(로그인 창을 띄울지, 권한 안내를 할지)이 갈리므로 첫째 원리대로 구분한다.

---

## 6. SSO와 SAML

```text
       ┌─────────────┐
       │ ID 저장소   │
       │ (계정 보관) │
       └──────┬──────┘
              │
         한 번 로그인
              │
   ┌──────────┼──────────┐
   ▼          ▼          ▼
┌──────┐   ┌──────┐   ┌──────┐
│App A │   │App B │   │App C │
│이메일│   │업무  │   │ ERP  │
└──────┘   └──────┘   └──────┘
```

셋째 원리의 첫 모습이다. 회사에 앱이 열 개면 비밀번호를 열 곳에 두는 대신 한 곳(IdP)에만 두고, 나머지는 그곳이 써 준 **증명서**를 믿는다. 그것이 SSO이고, 그 증명서의 표준 형식이 SAML이다.

| 구성 요소 | 역할 | 예 | 왜 |
|:---------|:-----|:---|:---|
| Principal | 사용자 | 직원 계정 | 증명의 주인 |
| Identity Provider (IdP) | 비밀번호를 갖고 인증한다 | Okta, Entra ID | 비밀은 한 곳에만 |
| Service Provider (SP) | 증명서를 믿고 서비스한다 | 사내 업무 앱 | 비밀번호를 볼 일이 없다 |

```text
 User      SP        IdP
  │        │          │
  │ 1.접근 │          │
  │───────►│          │
  │◄───2.리다이렉트   │
  │        │          │
  │───3.인증 요청────►│
  │        │          │
  │◄──4.로그인 화면───│
  │        │          │
  │───5.크리덴셜─────►│
  │        │          │
  │◄──6.SAML Assert───│
  │        │          │
  │───7.전달─►│       │
  │        │          │
  │◄─8.서비스 허용───│
```

비밀번호(5)는 IdP에만 간다. SP가 받는 것은 IdP가 서명한 Assertion을 담은 SAML Response(6)이고, 브라우저가 그것을 SP의 수신 주소(ACS)로 전달한다(7). SP는 서명이 믿는 IdP의 것인지에 더해, 자기에게 온 것인지(Audience, Recipient), 유효 시간 안인지, 자기가 보낸 요청의 답인지, 이미 쓴 것은 아닌지까지 확인한 뒤 자기 로그인 세션을 연다. 서명만 보면 다른 SP에게 간 응답이나 다시 보낸 응답을 받아들이게 된다. 사용자가 앱 B로 가면 IdP는 살아 있는 로그인 세션을 보고 화면 없이 6부터 다시 준다. 한 번 로그인이 되는 이유다.

---

## 7. OAuth 2.0

```text
┌──────────┐   ┌──────────┐
│ Resource │   │  Client  │
│  Owner   │   │ (제3자)  │
│ (실 유저)│   │          │
└──────────┘   └──────────┘
      │              │
      ▼              ▼
┌──────────────────────────┐
│   Authorization Server   │
│   (토큰 발급·인증)       │
└──────────────────────────┘
             │
             ▼
      ┌──────────────┐
      │  Resource    │
      │   Server     │
      │ (데이터 보유)│
      └──────────────┘
```

셋째 원리의 둘째 모습이다. 사진 인화 앱이 내 Google Photos의 사진을 가져가려면 예전에는 내 구글 비밀번호를 그 앱에 줘야 했다. OAuth는 비밀번호 대신 **"사진 읽기만 되는 토큰"**을 주게 한다. 앱은 비밀번호를 모르고, 권한은 사진 읽기로 한정되며, 토큰은 회수할 수 있다. 인증(누구인가)이 아니라 **인가(무엇을 해도 되나)의 위임**이 OAuth의 본질이다.

| 역할 | 누구 | 왜 따로 있나 |
|:-----|:-----|:-----------|
| Resource Owner | 사용자 | 허락하는 사람 |
| Client | 제3자 앱 | 허락받는 쪽. 비밀번호를 몰라야 한다 |
| Authorization Server | 토큰 발급자 | 허락을 확인하고 토큰으로 바꿔 준다 |
| Resource Server | API | 토큰만 보고 준다 |

사용자, 클라이언트, 서버 셋이 얽히는 흐름을 3-legged, 사용자 없이 클라이언트가 곧 주인인 흐름(뒤의 Client Credentials)을 2-legged라 부르기도 한다. 규격의 용어는 아니고 참여자 수를 센 별명이다.

### Authorization Code Flow

```text
User   Client   AuthSrv   ResSrv
 │       │        │         │
 │─1.요청►│        │         │
 │       │        │         │
 │◄─2.리다이렉트──│         │
 │       │        │         │
 │───3.로그인+승인►         │
 │       │        │         │
 │◄──4.Auth Code──│         │
 │       │        │         │
 │─5.전달►│       │         │
 │       │        │         │
 │       │─6.Code+Secret►   │
 │       │        │         │
 │       │◄─7.Access Token  │
 │       │        │         │
 │       │─────8.API 호출──►│
 │       │        │         │
 │       │◄────9.리소스─────│
 │       │        │         │
 │◄10.결과│       │         │
```

가장 많이 쓰는 흐름이고, 핵심은 토큰이 리다이렉트 주소에 실리지 않는다는 것이다. 리다이렉트로 오는 것은 한 번만 쓰는 짧은 **코드**(4)이고, 토큰은 토큰 끝점의 응답으로 온다(6, 7). 그래서 브라우저 기록이나 주소창에 토큰이 남지 않는다. 서버가 있는 웹 앱(confidential 클라이언트)은 코드와 자기 비밀을 들고 서버에서 받으므로 토큰이 브라우저에 아예 가지 않는다. SPA처럼 비밀을 둘 곳이 없는 클라이언트는 비밀 대신 PKCE의 증명 값을 내고, 브라우저 안의 앱 코드가 토큰을 받는다. 이 PC에서 GitHub의 인가 끝점 `/login/oauth/authorize`를 curl로 부르니 302로 로그인 페이지에 보내는 답이 왔다. 2와 3 사이, 사용자가 로그인해야 승인 화면이 나오는 단계다. 토큰 끝점 `/login/oauth/access_token`에 없는 client_id로 POST하니 오류가 왔다. 처음 쓸 때는 JSON 오류였고, 2026년 12월에 다시 보내니 404였다. 응답 형식은 `Accept`가 없으면 `text/plain`, `application/json`을 붙이면 `{"error":"Not Found"}`였다. 규격상 토큰 끝점은 그 코드가 이 클라이언트에게 발급된 것인지 확인하고, confidential 클라이언트라면 자기 인증까지 거쳐야 토큰을 준다(RFC 6749 4.1.3).

| 유형 | 쓰는 곳 | 왜 |
|:-----|:-------|:---|
| Authorization Code (PKCE 권장) | 서버가 있는 웹 앱 | 토큰이 브라우저를 안 거친다 |
| Authorization Code (PKCE 필수) | SPA, 모바일 앱 | 비밀을 못 숨기니 비밀 대신 증명 값으로 코드 가로채기를 막는다. PKCE는 별도 유형이 아니라 코드 흐름의 확장 |
| Client Credentials | 서버 대 서버 | 사용자가 없다. 비밀을 가진 클라이언트 자신이 주인 |
| Implicit | (쓰지 않는다) | 토큰이 주소창에 실렸다 |
| Resource Owner Password | (쓰지 않는다) | 비밀번호를 앱에 주는 것이라 OAuth의 뜻에 어긋난다 |

{{< callout type="warning" >}}
**Implicit과 Password 유형은 쓰지 않는다.** 2025년 1월의 OAuth 2.0 보안 모범 사례(RFC 9700)는 Password를 금지(MUST NOT)했고, Implicit은 토큰 주입과 유출을 막을 장치가 없으면 쓰지 말라(SHOULD NOT)고 했다. OAuth 2.1 초안은 둘 다 규격에서 뺐다. SPA와 모바일 앱도 **PKCE를 붙인 Authorization Code**를 쓴다. 클라이언트가 인가 요청마다 임의의 값(`code_verifier`)을 새로 만들어 그 SHA-256 해시를 Base64URL로 적은 값(`code_challenge`, `S256`)을 인가 요청에 싣고, 토큰을 받을 때 원래 값을 내면, 코드를 가로챈 사람은 원래 값을 몰라 토큰을 못 받는다. RFC 9700은 PKCE를 public 클라이언트에 필수로, confidential 클라이언트에도 권장으로 정했다.
{{< /callout >}}

---

## 8. 액세스 토큰과 리프레시 토큰

```text
Access Token        Refresh Token
┌────────────┐     ┌────────────┐
│리소스 접근 │     │토큰 갱신   │
│수명: 짧음  │     │수명: 긺    │
│(분~시간)   │     │(일~주)     │
│ResSrv 전송 │     │AuthSrv 전용│
│피해는 짧게 │     │새 AT 발급  │
└────────────┘     └────────────┘

[Access Token] ──► API 호출
       │
       │ 만료
       ▼
[Refresh Token] ──► 새 AT 발급
```

| | 액세스 토큰 | 리프레시 토큰 | 왜 둘인가 |
|:--|:----------|:------------|:---------|
| 어디로 | 리소스 서버(API)마다 | 인가 서버에만 | 노출되는 곳이 많은 것은 짧게 |
| 수명(예) | 분~시간 | 일~주 | 권한과 피해 범위에 맞춰 정한다. 짧으면 훔쳐도 곧 죽는다 |
| 새면 | 그 시간만큼 피해 | 새 액세스 토큰을 계속 만든다 | 그래서 인가 서버에만 보내고 회수 가능하게 |

셋째 원리의 "토큰은 짧게 살고 갱신은 따로"다. 액세스 토큰은 API마다 실려 다니니 새기 쉽고, 그래서 한 시간이면 죽게 한다. 사용자를 한 시간마다 다시 로그인시킬 수는 없으니, 인가 서버에만 보내는 긴 토큰으로 새것을 받아 온다. 리프레시 토큰이 새면 크므로 한 번 쓰면 새것으로 바꿔 주고(회전), 이전 것이 다시 쓰이면 탈취됐을 수 있다는 신호이니 그 계열의 유효한 리프레시 토큰을 폐기하고 새로 인가를 받게 한다. 리프레시 토큰은 필수가 아니다. 인가 서버가 줄지 정하고, 사용자가 없는 Client Credentials에는 보통 주지 않는다. 비밀을 못 두는 public 클라이언트에 줄 때는 회전시키거나, 그 클라이언트 인스턴스에 암호학적으로 묶는다(DPoP, mTLS. RFC 9700).

```http
POST /oauth/token HTTP/1.1
Host: auth.example.com
Authorization: Basic bXlfY2xpZW50...

grant_type=refresh_token
&refresh_token=dGhpcyBpcy...
```

```json
{
  "access_token": "eyJhbGciOi...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "bmV3IHRva2Vu..."
}
```

본문은 폼 인코딩(`Content-Type: application/x-www-form-urlencoded`)이고 실제로는 한 줄이다. 지면 때문에 나눴다. 클라이언트는 `client_id`와 비밀을 본문에 넣는 대신 `Authorization: Basic`으로 자신을 증명하는 것이 권장이다. 답은 JSON이고 `Cache-Control: no-store`가 붙어 중간에 저장되지 않는다. 회전했으므로 `refresh_token`은 새 값이다. `expires_in`이 초 단위 수명이고, `token_type: Bearer`는 "가진 자가 곧 권한"이라는 뜻이다. [HTTP 05](../../../network/http/05-http-headers)장의 `Authorization: Bearer ...`가 이 토큰을 싣는 자리다.

---

## 9. JWT (JSON Web Token)

```text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
.eyJzdWIiOiIxMjM0IiwibmFtZSI6IkpvaG4i
 LCJleHAiOjE3ODk0MzAwMDB9
.tw5faWRn9t_qYk5ve_vdK3n2wdQDS-u0khlp
 -RKkXKg

┌──────────┐ ┌──────────┐ ┌──────────┐
│  Header  │.│ Payload  │.│Signature │
│(알고리즘)│ │ (클레임) │ │  (서명)  │
├──────────┤ ├──────────┤ ├──────────┤
│ "alg":   │ │ "sub":   │ │ HMACSHA  │
│ "HS256"  │ │ "1234",  │ │ 256(     │
│ "typ":   │ │ "name":  │ │ header.  │
│ "JWT"    │ │ "John"   │ │ payload, │
│          │ │          │ │ secret)  │
└──────────┘ └──────────┘ └──────────┘
```

이 PC에서 JDK만으로 만든 실제 토큰이다(줄바꿈은 지면 때문). 점으로 나뉜 세 부분이 각각 36, 60, 43글자이고, 앞의 둘은 JSON을 Base64URL로 적은 것뿐이라 키 없이 풀린다. 둘째 부분을 풀면 `{"sub":"1234","name":"John","exp":1789430000}`가 그대로 나온다. 셋째 원리의 마지막 문장이 이것이다. **서명은 위조를 막지만 내용을 숨기지 않는다.** 그래서 JWT에 비밀번호나 주민번호를 넣으면 안 된다.

| 실험 | 결과 | 왜 |
|:-----|:-----|:---|
| 만든 서명을 같은 키로 다시 계산 | 일치 | 정상 토큰 |
| 페이로드의 John을 Root로 바꿈 | 불일치 | 한 글자만 바뀌어도 해시가 다르다 |
| 다른 키로 계산 | 불일치 | 키 없이는 유효한 서명을 못 만든다 |

세 실험이 서명 검증의 전부다. 서버는 토큰을 받으면 앞 두 부분을 자기 키로 다시 서명해 셋째 부분과 비교한다. 비교는 `MessageDigest.isEqual`처럼 걸리는 시간이 값에 따라 달라지지 않는 방법으로 한다. 같으면 "이 키를 가진 쪽이 만들었고 안 바뀌었다"는 뜻이다. 위 실험 토큰은 서명 검증만 보이려고 `iss`와 `aud`를 뺐다. 실제 API는 서명에 더해 발급자(`iss`), 받을 대상(`aud`), 만료(`exp`)와 그 토큰 용도의 규칙까지 확인하고서야 DB를 보지 않고 `sub`를 믿는다. 무상태 서버가 로그인을 기억하지 않고도 누구인지 아는 방법이 이것이다. 대가는 **회수가 어렵다**는 것이다. 서명과 만료만 보는 API는 인가 서버가 토큰을 폐기해도 알 길이 없어서, 토큰은 `exp`까지 산다. 당장 끊어야 하는 서비스라면 폐기 목록이나 인가 서버에 지금 유효한지 묻는 인트로스펙션(RFC 7662)을 더하고, 아니면 수명을 짧게 두고 8절의 리프레시 토큰으로 갱신한다.

{{< callout type="warning" >}}
**헤더의 `alg`를 믿지 않는다.** 검증하는 쪽이 알고리즘을 토큰 헤더에서 읽으면, `"alg":"none"`으로 서명을 뺀 토큰이나 공개 키를 HMAC 키로 쓰게 바꾼 토큰이 통과하는 사고가 실제로 있었다. 서버가 받아들일 알고리즘을 미리 정해 두고 그것으로만 검증한다(JWT 모범 사례, RFC 8725).
{{< /callout >}}

| 클레임 | 뜻 | 예 | 왜 |
|:-------|:---|:---|:---|
| iss | 발급자 | `auth.example.com` | 누가 서명했나 |
| sub | 주체 | 사용자 ID | 이 토큰이 누구 것인가 |
| aud | 대상 | API의 식별자 (ID 토큰이면 클라이언트 ID) | 어느 서비스용인가. 남의 것을 들고 오면 거절 |
| exp | 만료 | Unix 시각 | 회수가 안 되니 수명으로 대신 |
| iat | 발급 시각 | Unix 시각 | 얼마나 오래된 토큰인가 |
| jti | 토큰 ID | 고유값 | 토큰을 구별한다. 사용 기록이나 폐기 목록과 함께 써야 재사용을 잡는다 |

```java
var enc = Base64.getUrlEncoder()
    .withoutPadding();
String h = enc.encodeToString(
    header.getBytes(UTF_8));
String p = enc.encodeToString(
    payload.getBytes(UTF_8));
Mac mac = Mac.getInstance("HmacSHA256");
mac.init(new SecretKeySpec(
    secret.getBytes(UTF_8),
    "HmacSHA256"));
String sig = enc.encodeToString(
    mac.doFinal((h + "." + p)
        .getBytes(UTF_8)));
String jwt = h + "." + p + "." + sig;
```

위 실험에 쓴 코드다. 라이브러리 없이 JDK의 Base64와 HMAC만으로 열 줄이다. 키 `secret`은 실험용이고, 실제로는 32바이트(256비트) 이상의 무작위 값을 쓴다. 사람이 정한 문자열은 키를 맞혀 보는 오프라인 대입에 바로 뚫린다. 실무에서는 만료와 클레임 검사를 해 주는 라이브러리를 쓴다.

```java
SecretKey key = Keys.hmacShaKeyFor(
    secret.getBytes(UTF_8));

String token = Jwts.builder()
    .issuer("auth.example.com")
    .audience().add("my-api").and()
    .subject(userId)
    .claim("roles", roles)
    .issuedAt(new Date())
    .expiration(new Date(
        System.currentTimeMillis()
            + validityMs))
    .signWith(key, Jwts.SIG.HS256)
    .compact();

Claims claims = Jwts.parser()
    .verifyWith(key)
    .requireIssuer("auth.example.com")
    .requireAudience("my-api")
    .build()
    .parseSignedClaims(token)
    .getPayload();
```

jjwt 0.12의 API다. `parseSignedClaims`가 서명과 만료를 함께 검사하고, `requireIssuer`와 `requireAudience`로 정한 발급자와 대상이 아니면 예외를 던진다. 서명 없는(`alg: none`) 토큰은 기본으로 거부한다. `Keys.hmacShaKeyFor`는 32바이트보다 짧은 키를 거부하고, 키는 `Jwts.SIG.HS256.key().build()`로 무작위로 만들어 안전하게 보관하는 편이 낫다. `signWith`에 알고리즘을 적어 두면 키 길이에 따라 알고리즘이 바뀌지 않는다. HS256은 발급자와 검증자가 같은 키를 나눠 갖는 방식이라 서비스가 여럿이면 키가 여럿에 퍼진다. 그래서 여러 서비스가 검증하는 토큰은 RS256처럼 비밀 키로 서명하고 공개 키로 검증하는 방식을 쓴다.

---

## 10. OAuth 1.0 vs 2.0

| 항목 | OAuth 1.0 | OAuth 2.0 | 왜 바뀌었나 |
|:-----|:----------|:----------|:-----------|
| 요청 보호 | 요청마다 HMAC-SHA1이나 RSA-SHA1 서명. 서명 없는 PLAINTEXT는 TLS 위에서만 | TLS에 맡긴다 | HTTPS가 흔해지자 서명 계산이 짐이 됐다 |
| 토큰 수명 | 규격에 정한 형식이 없다 | `expires_in`으로 알린다 | 8절. 짧게 살아야 |
| 클라이언트 | 웹 앱 | 웹, 모바일, SPA. 입력이 불편한 기기(TV 등)는 확장(RFC 8628) | 스마트폰 시대 |
| 복잡도 | 높다 | 낮다. Bearer 한 줄 | 구현 실수가 곧 구멍이었다 |
| 대가 | 서명이 자체 보호 | TLS 없이는 무방비 | 그래서 HTTPS가 필수 |

"OAuth 2.0은 암호화가 필수가 아니다"라는 설명을 종종 보는데, 토큰 자체를 암호화하지 않아도 된다는 뜻일 뿐이다. 토큰이 오가는 선은 TLS가 필수다(RFC 6749, RFC 6750). 1.0이 서명으로 하던 일을 2.0은 TLS에 넘긴 것이다.

| 클라이언트 유형 | 특징 | 예 | 왜 |
|:--------------|:-----|:---|:---|
| Confidential | 비밀을 서버에 둘 수 있다 | 서버 사이드 웹 앱 | 비밀로 자기를 증명 |
| Public | 비밀을 둘 곳이 없다 | SPA, 모바일 앱 | 코드를 열면 다 보인다. PKCE로 대신 |
| 네이티브 앱 | Public + 긴 세션 | iOS, Android | 리프레시 토큰을 기기의 안전 저장소에 |

---

## 11. SAML vs OAuth 선택 기준

| 상황 | 고르는 것 | 왜 |
|:-----|:---------|:---|
| 기업 내부 SSO | SAML 또는 OIDC | 오래된 사내 시스템은 SAML. 20년의 연동. 새 시스템은 OIDC도 흔하다 |
| 자원의 임시 접근 | OAuth | 범위와 시간을 자른다 |
| 외부 IdP 연동 | SAML 또는 OIDC | 신원 연합의 표준 |
| 모바일 앱 로그인 | OIDC (OAuth 위) | 가볍고 JSON. API 권한 위임만 필요하면 OAuth만 |
| SAML 인프라가 있는 SOAP 연동 | SAML | 이미 갖춘 XML 서명 체계를 그대로 쓴다 |
| 제3자 API 연동 | OAuth | 권한 위임이 본업 |

둘은 답하는 질문이 다르다. SAML은 "이 사람이 누구인가"(인증)에 대한 서명된 답이고, OAuth는 "이 앱이 무엇을 해도 되는가"(인가)의 토큰이다. OAuth로 로그인을 구현하면 "토큰을 받았으니 로그인됐다"는 논리가 되는데, 그 토큰이 누구 것인지는 OAuth가 말해 주지 않는다. 그 빈자리를 메운 것이 **OIDC(OpenID Connect)**다. OAuth 2.0 위에 "누구인가"를 답하는 ID 토큰(9절의 JWT)을 얹은 것이고, 구글·카카오 로그인이 이것이다. ID 토큰을 받았다고 끝은 아니다. 클라이언트는 서명, 발급자, 대상(`aud`)에 자기 클라이언트 ID가 들어 있는지(믿지 않는 대상이 섞여 있으면 거부), 만료, 보냈다면 `nonce`까지 확인한 뒤에 로그인 처리한다.

---

## 12. OAuth 베스트 프랙티스

| 권장 | 왜 |
|:-----|:---|
| 액세스 토큰은 짧게 | 8절. 권한과 피해 범위에 맞춰. 1시간 이내가 흔하다 |
| 리프레시 토큰은 회전 | 한 번 쓰면 바꾸고, 옛 것이 다시 오면 그 계열의 유효한 토큰을 폐기 |
| HTTPS 필수 | 10절. Bearer는 가진 자가 권한이라 선이 곧 금고 |
| PKCE는 모든 클라이언트에 | RFC 9700. Public은 필수, confidential도 권장 |
| state 파라미터 | 추측 못 할 일회용 값을 브라우저 세션에 묶고, 돌아온 값과 비교한다. 인가 응답이 내가 시작한 요청의 것인지. CSRF 방어 |
| redirect_uri 정확히 일치 | 등록한 주소와 문자열 그대로 비교한다(네이티브 앱의 루프백 포트만 예외). 비슷한 주소로 코드를 빼돌리지 못하게 |
| 최소 범위(scope) | 사진 읽기만 필요하면 그것만 |

| 하지 말 것 | 왜 |
|:----------|:---|
| 토큰을 URL에 | 로그, 기록, Referer에 남는다 |
| 비밀을 프론트엔드에 | 코드를 열면 보인다. Public은 PKCE |
| Implicit, Password 유형 | 7절 |
| JWT에 민감 정보 | 9절. 서명은 숨기지 않는다 |

```java
@Bean
SecurityFilterChain chain(
        HttpSecurity http)
        throws Exception {
    http.authorizeHttpRequests(a -> a
        .requestMatchers("/open/**")
            .permitAll()
        .requestMatchers("/admin/**")
            .hasAuthority("SCOPE_admin")
        .anyRequest().authenticated())
        .oauth2ResourceServer(o ->
            o.jwt(withDefaults()));
    return http.build();
}
```

리소스 서버의 보안 설정이다(`withDefaults`는 `Customizer.withDefaults`의 정적 임포트). 요청의 `Authorization: Bearer` 토큰을 꺼내 서명과 만료를 검사하고, `scope`(또는 `scp`) 클레임을 `SCOPE_` 권한으로 바꿔 인가에 쓴다. 1절의 문 둘(인증, 인가)이 이 설정으로 요청마다 돈다. 이 빈만으로 끝은 아니다. `spring-boot-starter-oauth2-resource-server` 의존성과 토큰을 푸는 `JwtDecoder`도 있어야 하는데, 부트 자동 구성이라면 `spring.security.oauth2.resourceserver.jwt.issuer-uri`(검증 키와 발급자를 찾을 곳)나 `jwk-set-uri`를 주거나 `JwtDecoder` 빈을 직접 둔다. 그리고 대상 검사를 빼면(`audiences` 속성이나 직접 만든 검증기로 할 일이다) 같은 발급자가 다른 API용으로 준 토큰도 나머지 검사를 통과해 받아들여진다. `roles` 같은 다른 클레임을 권한으로 쓰려면 `JwtGrantedAuthoritiesConverter`로 클레임 이름과 접두사를 바꾼 `JwtAuthenticationConverter`를 연결한다. 기본 구성과 비밀번호 저장, HTTPS 설정은 [Spring Security 02](../../../spring/security/02-hello-spring-security)장에서 본다.

---

## 핵심 정리

| 개념 | 핵심 | 왜 |
|:-----|:-----|:---|
| 네 개의 문 | 인증 → 인가 → 검증, 로깅은 전체를 감싼다 | 보통 401, 403, 400 순서 |
| 요청 ID | 한 요청의 로그를 서비스 너머로 잇는다 | 분산 환경의 실 |
| MDC | 스레드에 붙는 로그 문맥 | 모든 줄에 ID가 자동으로 |
| 마스킹 | 허용한 필드만 남기고, 남길 때는 가린다 | 로그는 두 번째 유출 경로 |
| 검증 | 선언으로, 전부 한 번에 | 잘못된 데이터를 문 앞에서 |
| 인증 / 인가 | 누구인가 / 되는가 | 401 / 403 |
| SSO, SAML | 비밀번호는 IdP에만 | 서명, 대상, 유효 시간을 확인하고 믿는다 |
| OAuth | 비밀번호 대신 권한만 위임 | 인가 프레임워크 |
| Authorization Code | 액세스 토큰이 리다이렉트 주소에 실리지 않는다 | 코드는 한 번, 토큰은 토큰 끝점에서 |
| PKCE | 코드 가로채기 방어 | public은 필수, 나머지도 권장 |
| 액세스 / 리프레시 | 짧게 / 길게, 인가 서버에만 | 새는 곳이 많은 것은 짧게 |
| JWT | 서명된 JSON. 숨기지는 않는다 | 서명과 `iss`·`aud`·`exp`를 확인하면 DB 없이 누구인지 안다. 즉시 회수는 따로 |
| OIDC | OAuth 위의 인증 | "누구인가"의 ID 토큰 |
| REST 아키텍처 구성 | HTTP 요청, 콘텐츠 협상, 로깅, 예외 처리, 인증·인가, 검증 | 01~03장과 [HTTP 04](../../../network/http/04-http-status-codes)장에서 하나씩 |

{{< callout type="info" >}}
**용어 정리**
- **Authentication / Authorization**: 누구인가 / 무엇을 해도 되나
- **요청 ID / MDC**: 요청마다 매기는 추적 번호 / 그것을 로그에 자동으로 붙이는 스레드 문맥
- **SSO**: 한 번 로그인으로 여러 서비스에
- **SAML**: IdP가 서명한 XML 증명서로 SSO를 하는 표준
- **ACS**: SP가 SAML Response를 받는 주소(Assertion Consumer Service)
- **IdP / SP**: 비밀번호를 갖고 인증하는 곳 / 증명서를 믿는 서비스
- **OAuth 2.0**: 비밀번호 대신 범위가 정해진 토큰으로 권한을 위임하는 틀
- **PKCE**: 코드 교환에 증명 키를 붙여 가로채기를 막는 확장
- **Access / Refresh Token**: 짧은 접근 토큰 / 긴 갱신 토큰
- **Bearer**: 가진 자가 곧 권한인 토큰 방식
- **JWT**: 헤더, 페이로드, 서명을 점으로 이은 서명된 JSON 토큰
- **인트로스펙션**: 리소스 서버가 인가 서버에 토큰이 지금 유효한지 묻는 것(RFC 7662)
- **OIDC**: OAuth 2.0 위에 ID 토큰을 얹은 인증 규격
- **PII**: 개인식별정보. 로그에서 마스킹할 것
- **SLA**: 서비스 수준 계약
{{< /callout >}}
