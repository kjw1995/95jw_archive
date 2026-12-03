---
title: "02. 리소스 설계"
date: 2026-04-23
weight: 2
---

[01. REST 기초](../01-basics)에서 주소는 자원, 메서드는 행위, 표현이 상태를 옮긴다고 했다. 이 장은 그 표현을 **어떤 모양으로 주고받을지**와 **결과를 어떻게 알릴지**의 설계다. 원리는 셋이다. 첫째, **요청은 셋으로 말하고 응답은 셋으로 답한다.** 무엇을(URI), 어떻게(메서드), 어떤 모양으로(MIME 타입)가 요청이고, 결과(상태 코드), 모양(MIME 타입), 내용(표현)이 응답이다. 설계는 이 여섯 칸을 채우는 일이다. 둘째, **같은 자원의 여러 모양은 협상으로 고르고, 계약이 바뀌면 버전으로 고른다.** JSON과 XML, 한국어와 영어는 같은 자원의 다른 표현이라 클라이언트가 바라는 것을 말하면 서버가 고른다. v1과 v2는 그보다 크다. 요청 필드와 동작과 오류 코드까지 바뀔 수 있는 계약의 차이라, 그 선택을 주소와 쿼리와 헤더 중 어디에 적느냐가 버저닝의 논쟁이다. 셋째, **상태 코드는 계약의 일부다.** 클라이언트는 코드로 분기하므로, 어느 메서드가 언제 어떤 코드를 돌려주는지를 설계 때 정하고 지킨다. 이 PC에서 GitHub API와 PokeAPI에 보낸 요청으로 협상과 버저닝의 실물을 봤고, 스프링 MVC 컨트롤러를 MockMvc로 돌려 415, 406, 400이 어디서 나오는지 확인했다.

---

## 1. REST 리소스 패턴

```text
  Client                  Server
┌─────────┐             ┌─────────┐
│ Method  │             │         │
│ MIME    │── Request ─▶│ 처리    │
│ URI     │             │         │
│         │             │         │
│ Status  │◀─ Response ─│ Status  │
│ MIME    │             │ MIME    │
└─────────┘             └─────────┘
```

| 요소 | 요청 | 응답 | 왜 |
|:-----|:-----|:-----|:---|
| 동작 | HTTP 메서드 | - | 행위는 첫 단어에 |
| 위치 | 타깃 URI | `Location` (생성, 이동 시) | 어느 자원인지 / 새 자원이 어디 생겼는지, 어디로 옮겼는지 |
| 형식 | MIME 타입 | MIME 타입 | 본문이 있으면 무엇인지 `Content-Type`으로 이름표를 붙인다 |
| 결과 | - | 상태 코드 | 프로그램이 숫자로 분기한다 |

첫째 원리의 표다. HTTP 시리즈에서 본 요청과 응답의 부품이 REST 설계에서는 채워야 할 여섯 칸이 된다. GET처럼 요청 본문이 없거나 204처럼 응답 본문이 없으면 그 칸은 비운다. 요청의 셋 중 메서드와 URI는 [01](../01-basics)장에서 정했고, 남은 것이 MIME 타입, 곧 표현의 모양이다. 응답의 셋 중 표현은 그 모양대로 따라오고, 남은 것이 상태 코드다. 이 장의 2~4절이 모양, 5~6절이 코드다.

---

## 2. 콘텐츠 협상 (Content Negotiation)

```text
[HTTP 헤더 방식]
GET /books
Accept: application/json
Accept-Language: ko
      │
      ▼
  같은 주소, 서버가 고른다 (표준)

[URL 패턴 방식]
GET /books.json
GET /books.xml
      │
      ▼
  주소마다 형식이 정해져 있다 (관례)
```

같은 URI의 자원을 **여러 표현으로** 내주고 클라이언트가 고르게 하는 것이다. 둘째 원리의 본진이고, 방식은 크게 둘이다. 헤더로 바라는 것을 말해 서버가 고르게 하거나(규격이 정한 서버 주도 협상), 주소에 확장자를 붙여 아예 다른 주소를 고르거나(관례).

### HTTP 헤더를 이용한 협상

```http
GET /users/kjw1995 HTTP/1.1
Host: api.github.com
Accept: application/vnd.github+json
```

```http
HTTP/1.1 200 OK
Content-Type: application/json
Vary: Accept, Accept-Encoding
```

이 PC에서 GitHub API에 GitHub가 정한 미디어 타입을 `Accept`로 보낸 요청과 답에서 협상에 관계된 헤더만 뽑았다(curl은 `User-Agent` 등을 더 넣는다). 서버는 `Content-Type`으로 고른 모양을 말하고 `X-GitHub-Media-Type: github.v3; format=json`으로 자기 규칙의 어느 판인지를 덧붙이며, `Vary: Accept`로 "이 답은 Accept에 따라 달라지니, 저장한 답을 다시 쓸 때는 Accept도 맞춰 보라"고 캐시에 덧붙인다. 같은 주소에 `Accept: application/xml`을 보내면 415와 함께 "`application/json`을 받아야 한다(Must accept 'application/json')"는 메시지가 온다. `text/html`도 415였다. 규격대로라면 이때는 406 Not Acceptable로 거절하거나, 협상을 무시하고 기본 표현인 JSON을 주는 것이다. 415는 요청 본문의 형식을 못 읽을 때의 코드인데 GitHub는 응답 쪽 실패에도 쓰는 셈이다. 클라이언트는 결국 그 서버가 실제로 주는 코드에 맞춰 분기한다. 셋째 원리의 예다.

`Accept`의 선호도는 `q`값으로 매기고 생략하면 1이다([HTTP 05](../../../network/http/05-http-headers)장 3절). `Accept`를 아예 보내지 않으면 어떤 형식이든 받겠다는 뜻이라 서버는 기본 표현을 준다. 그 기본 표현이 무엇인지도 API 문서에 적어 둔다.

| 헤더 | 방향 | 뜻 | 왜 |
|:-----|:-----|:---|:---|
| Accept | 요청 | 읽을 수 있는 MIME 타입과 선호도(`q`) | 서버가 가진 표현 중에서 고르게 |
| Accept-Language | 요청 | 바라는 언어 | 같은 문서의 언어판. [HTTP 05](../../../network/http/05-http-headers)장에서 MDN이 `/ko/`로 보냈다 |
| Content-Type | 양방향 | 본문의 MIME 타입 | 요청 본문에도, 응답 본문에도 이름표 |
| Vary | 응답 | 표현을 가른 요청 헤더 | 캐시가 JSON을 XML 손님에게 주지 않게 |

| MIME 타입 | 용도 | 왜 |
|:----------|:-----|:---|
| application/json | JSON | 모든 언어가 읽는다. API에서 가장 흔한 선택 |
| application/xml | XML | 기업 연동, 옛 시스템 |
| application/vnd.github+json | GitHub의 JSON | 하위 타입의 `vnd.`는 벤더 트리, `+json`은 구문이 JSON이라는 접미사. 같은 JSON에 자기 규칙을 얹은 것 |
| application/problem+json | 오류 본문 | RFC 9457의 Problem Details. 실패의 모양을 하나로. [HTTP 04](../../../network/http/04-http-status-codes)장 8절 |
| text/html | HTML | 브라우저가 그릴 것 |
| text/plain | 글자 | 로그, 단순 답 |
| image/png, image/jpeg | 그림 | 자원이 파일일 때 |
| multipart/form-data | 파일 업로드 | 파일과 글자를 한 본문에 |

### URL 패턴을 이용한 협상

```http
GET /.../commits/main.atom HTTP/1.1
Host: github.com
```

```http
HTTP/1.1 200 OK
Content-Type: application/atom+xml
```

주소에 확장자를 붙여 모양을 고르는 방식이다. 이 PC에서 GitHub의 커밋 목록 주소 끝에 `.atom`을 붙이면 HTML 대신 Atom 피드가 온다. 반대로 `.atom` 없는 주소에 `Accept: application/atom+xml`을 보내면 HTML이 왔다. 적어도 이 커밋 목록은 헤더로 협상하지 않고 주소로만 형식을 갈랐다. 브라우저 주소창에서 바로 부를 수 있어 편하지만, 같은 자원에 주소가 여럿 생기고 캐시도 링크도 그만큼 갈라진다.

{{< callout type="info" >}}
표준은 `Accept` 헤더다. 확장자 방식은 브라우저에서 직접 열어 볼 보조 경로로만 쓴다. Spring MVC는 `/books`로 매핑한 메서드가 `/books.json`에도 걸리던 암묵적 확장자 매칭을 5.3부터 기본으로 껐고, 6.0의 기본 경로 매처(`PathPatternParser`)는 아예 지원하지 않는다. 옛 설정은 폐기 예정 표시를 달고 남아 있을 뿐이다. 확장자가 경로 해석을 복잡하게 하고, 확장자로 응답 형식이 바뀌는 것이 다운로드 위장 공격(RFD)의 통로가 되기도 했기 때문이다. 이 PC에서 스프링 6.2에 `/coffees/1.json`을 보내니 확장자가 아니라 `{id}`의 일부로 읽혀 "1.json"을 숫자로 못 바꾼다는 400이 났다. 형식을 주소로 고르게 해야 한다면 `/books.json`을 따로 매핑하거나, `?format=json`을 쓰되 `favorParameter(true)`로 켜고, 필요하면 `mediaType("json", MediaType.APPLICATION_JSON)`처럼 이름과 형식을 짝지어 준다.
{{< /callout >}}

---

## 3. POJO 기반 JSON 바인딩

```text
 Java Object              JSON String
┌──────────┐             ┌──────────┐
│ Coffee   │             │ {        │
│  id      │─serialize──▶│ "id": .. │
│  name    │             │ "name":..│
│  price   │◀─deserialize│ "price": │
└──────────┘             │ }        │
                         └──────────┘
    ObjectMapper가 양방향 변환
```

둘째 원리의 뒷면이다. 협상으로 JSON을 고르면 서버 안의 객체가 JSON 표현이 되어 나가고, 들어온 JSON은 다시 객체가 된다. 표현은 선 위의 모양이고 객체는 메모리 안의 모양이라 둘 사이의 변환이 필요하고, 스프링에서는 **Jackson**의 `ObjectMapper`가 그 일을 한다.

```java
record Coffee(Long id, String name,
              int price) {}

var mapper = new ObjectMapper();

// JSON → 객체 (역직렬화). id는 null
String json = """
    {"name":"Espresso","price":4500}
    """;
Coffee coffee = mapper.readValue(
    json, Coffee.class);

// 객체 → JSON (직렬화)
String out = mapper.writeValueAsString(
    new Coffee(1L, "Latte", 5000));
// {"id":1,"name":"Latte","price":5000}
```

이 PC에서 Jackson 2.21로 돌린 결과 그대로다. 자바 레코드는 Jackson 2.12부터 따로 설정 없이 읽고 쓴다. 두 호출은 검사 예외 `JsonProcessingException`을 던지므로 실제 코드에서는 처리하거나 넘긴다.

```java
@RestController
@RequestMapping("/coffees")
public class CoffeeController {

    // save가 id를 붙여 돌려준다
    // (생성자 주입 생략)
    private final CoffeeRepository repo;

    @PostMapping
    ResponseEntity<Coffee> create(
            @RequestBody Coffee c) {
        var saved = repo.save(c);
        URI loc = URI.create(
            "/coffees/" + saved.id());
        return ResponseEntity
            .created(loc).body(saved);
    }
}
```

`@RequestBody`가 들어온 본문을 `Content-Type`에 맞는 변환기로 객체로 바꾸고, 돌려주는 객체는 `Accept`에 맞는 변환기가 다시 표현으로 바꾼다. 2절의 협상이 프레임워크 안에서 변환기 선택으로 이어지는 것이다. 응답 쪽은 `Accept`만이 아니라 반환 타입과 핸들러가 내놓을 수 있는 형식(`produces`)을 함께 본다.

이 PC에서 스프링 6.2의 MockMvc로 이 컨트롤러에 조회 메서드를 더해 돌려 보니, JSON 본문은 201과 `Location: /coffees/1`, XML 본문은 415, `Content-Type` 없는 본문도 415, 깨진 JSON은 400이었다. 조회에 `Accept: application/xml`이나 `text/html`을 보내면 406이었고, `application/xml, application/json;q=0.5`처럼 차선을 함께 말하면 JSON으로 200이 왔다. 정리하면 요청 형식을 못 읽으면 415, 읽을 수 있는 형식인데 내용이 깨졌으면 400, 줄 수 있는 표현이 `Accept`와 안 맞으면 406이다.

---

## 4. API 버저닝

```text
 v1.0        v2.0        v3.0
┌────┐      ┌────┐      ┌────┐
│API │─────▶│API │─────▶│API │
└────┘      └────┘      └────┘
  │            │            │
  ▼            ▼            ▼
 기존         신규         최신
 클라         클라         클라
```

API는 바뀌고 클라이언트는 한꺼번에 못 바꾼다. 앱은 사용자가 업데이트할 때까지 옛 모양을 기대한다. 그래서 새 모양을 내면서 옛 모양도 한동안 살려 두어야 하고, 어느 쪽을 줄지를 정하는 것이 버전이다. v1과 v2의 차이는 표현의 모양에서 그치지 않는다. 요청에 넣을 필드, 동작, 오류 코드까지 바뀔 수 있는 **계약**의 차이다. 그래서 문제는 클라이언트가 어느 계약을 따를지를 **어디에** 적느냐다. 어떤 자원이 언제 바뀔지는 미리 알 수 없으니, 그 자리는 처음 설계할 때 정해 둔다.

| 방법 | 예 | 장점 | 단점 | 실물 |
|:-----|:---|:-----|:-----|:-----|
| URI에 | `/v2/coffees/123` | 눈에 보인다. 링크로 줄 수 있다. 캐시 키가 다르다 | 같은 자원의 주소가 버전마다 갈린다. 저장해 둔 링크도 같이 옮겨야 | PokeAPI `/api/v2/` |
| 쿼리에 | `/coffees?version=2` | 구현이 쉽다 | 빼먹기 쉽고 조건과 섞인다 | |
| 헤더에 | `Accept: application/vnd.foo.v2+json` 또는 전용 헤더 | 주소가 깨끗하다. 자원은 하나 | 주소만 봐서는 버전을 모르고, 캐시가 `Vary`를 알아야 | GitHub `X-GitHub-Api-Version` |

### URI에 버전 지정 (권장)

```http
GET /api/v2/pokemon/1 HTTP/1.1
Host: pokeapi.co
```

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: public, max-age=86400
```

이 PC에서 PokeAPI에 물은 것이다. 버전이 주소에 있으니 그 답을 하루 동안 공용 캐시에 두어도 v1 손님과 섞일 일이 없다. 실제로 물어보니 앞단의 CDN이 `cf-cache-status: HIT`로 저장해 둔 답을 내줬다. 가장 많이 쓰는 이유는 단순함이다. 문서에 적기 쉽고, 링크로 주기 쉽고, 로그에 남는다.

버전 없는 주소(`/coffees/1234`)를 최신 버전에 묶어 두는 API도 있다. 하지만 그러면 새 버전이 나오는 날 그 주소를 쓰던 클라이언트의 계약이 말없이 바뀐다. PokeAPI는 버전 없는 `/api/pokemon/1`에 404를 줬다. 버전을 생략했을 때 무엇을 줄지는 문서에 적어 둔다.

```text
Client                     Server
  │                          │
  │─ GET /api/v1/pokemon/1 ─▶│
  │                          │
  │◀─ 301 Moved Permanently ─│
  │  Location: /api/v2/...   │
  │                          │
  │─ GET /api/v2/pokemon/1 ─▶│
  │                          │
  │◀──────── 200 OK ─────────│
```

옛 버전의 주소로 오는 손님은 어떻게 하는가. 같은 PokeAPI에 `/api/v1/pokemon/1`을 물으니 `301 Moved Permanently`와 "v2로 가라"는 답이 왔다. 옛 주소를 새 주소로 영구히 넘긴 것이고, 클라이언트는 새 주소를 기억하면 된다. 단, 넘기는 것은 새 버전이 옛 요청을 그대로 받아 줄 때만 안전하다. 계약이 다르면 옛 클라이언트는 따라간 곳에서 낯선 모양을 받아 깨진다.

닫기 전에는 시간을 준다. 지원하는 동안은 그 버전의 메서드와 상태 코드 계약을 바꾸지 않고, 지원 중단을 예고하고 종료 날짜를 알린다. 응답에 `Deprecation`(RFC 9745)과 `Sunset`(RFC 8594) 헤더로 실어 보내면 클라이언트가 기계로도 알아챈다.

| 코드 | 뜻 | 언제 |
|:-----|:---|:-----|
| 301 Moved Permanently | 영구 이동 | 같은 계약이 새 주소로 완전히 옮겨 갔을 때 |
| 302 Found | 임시 이동 | 주소는 살아 있는데 잠시 다른 곳에서 답할 때 |
| 308 / 307 | 영구 / 임시 이동, 메서드 유지 | 301·302는 따라가며 POST를 GET으로 바꿔도 된다. POST를 옮기려면 이쪽 |
| 410 Gone | 영영 없다 | 옛 버전을 닫았고 넘길 곳도 없을 때. GitHub도 지원이 끝난 버전에 410을 준다고 문서에 적었다 |

### 쿼리 파라미터에 버전 지정

```http
GET /api/coffees/1234?version=2 HTTP/1.1
Host: api.example.com
```

쿼리도 URL의 일부라 캐시 키에는 들어간다. "쿼리가 붙으면 캐시되지 않는다"는 말이 도는 것은 옛 규격 탓이다. RFC 2616은 `?`가 든 주소의 답을 명시적인 만료 시각 없이는 신선하다고 보지 말라고 했지만, 지금의 RFC 9111에는 그 예외가 없다. 이 방식의 진짜 문제는 빼먹기 쉽다는 것이다. `?version=`을 안 붙인 요청이 무엇을 뜻하는지가 모호해지고, `?sort=`나 `?page=` 같은 조건들과 한 줄에 섞인다.

### Accept 헤더에 버전 지정

```http
GET /users/kjw1995 HTTP/1.1
Host: api.github.com
Accept: application/vnd.github+json
X-GitHub-Api-Version: 2022-11-28
```

`vnd.`가 붙은 벤더 미디어 타입에 버전을 넣는 것이 교과서의 방식이고, GitHub가 오래 `application/vnd.github.v3+json`으로 그렇게 했다. 지금의 GitHub는 형식은 `Accept`로, 버전은 날짜를 값으로 하는 전용 헤더로 나눴다. 이 PC에서 `2022-11-28`을 보내니 `x-github-api-version-selected`에 그 값이 실려 돌아왔고, 이 글을 처음 쓸 때는 없는 날짜 `2020-01-01`에 400과 지원하는 버전 목록이 왔다. 문서도 없는 버전에는 400, 지원이 끝난 버전에는 410을 준다고 적는다. 그런데 2026년 12월에 인증 없이 다시 보내니 `2020-01-01`도 `abc`도 200에 `2022-11-28`이 골라져 왔다. 버전 헤더를 얼마나 엄격히 검사할지도 서버가 정하는 것이고 바뀔 수 있다. 이번에 실제로 골라진 버전은 응답의 `x-github-api-version-selected`로 확인했다.

주소는 하나로 두고 요청 헤더로 계약을 고르는 방식이다. 대가는 주소만 봐서는 어느 버전인지 모른다는 것이다. 브라우저 주소창으로는 못 보내고, curl에서는 `-H`를 붙여야 한다. 버전에 따라 답이 다른데 캐시를 쓴다면 그 헤더도 `Vary`에 적어야 한다.

{{< callout type="warning" >}}
버전 전략은 처음에 정해 **한 가지로 통일**한다. 주소에도 헤더에도 쿼리에도 버전이 있으면 클라이언트는 셋을 다 확인해야 하고, 어느 것이 이겼는지를 디버깅하게 된다. 그리고 버전을 올리는 것은 최후의 수단이다. 응답에 선택 필드를 더하는 것은 **옛 클라이언트가 모르는 필드를 무시한다는 약속이 있을 때만** 버전 없이 된다. 이 PC에서 순수 `ObjectMapper`는 모르는 필드 `origin`에 `UnrecognizedPropertyException`을 던졌고, 같은 JSON을 스프링 MVC 컨트롤러는 받아들였다. 스프링 MVC 6.2의 기본 Jackson 매퍼는 그 검사(`FAIL_ON_UNKNOWN_PROPERTIES`)를 꺼 두기 때문이다. 매퍼를 직접 만들어 끼우면 이 기본값도 사라진다. 클라이언트 쪽 매퍼도 그 검사를 끄거나 `@JsonIgnoreProperties(ignoreUnknown = true)`를 붙이라고 문서에 적는다. 필드를 빼거나, 타입과 뜻을 바꾸거나, 필수 요청 필드를 더할 때는 버전이 필요하다.
{{< /callout >}}

---

## 5. HTTP 응답 코드

```text
2XX 성공         3XX 리다이렉션
┌──────────┐    ┌───────────┐
│ 200 OK   │    │ 301 Moved │
│ 201 Cre  │    │ 302 Found │
│ 202 Acc  │    │ 304 NotMod│
│ 204 No   │    └───────────┘
└──────────┘

4XX 클라이언트 에러
┌─────────────────┐
│ 400 Bad Request │
│ 401 Unauthorized│
│ 404 Not Found   │
│ 406 Not Accept  │
└─────────────────┘

5XX 서버 에러
┌─────────────────┐
│ 500 Internal    │
│ 503 Unavailable │
└─────────────────┘
```

셋째 원리다. 코드의 뜻과 근거는 [HTTP 04](../../../network/http/04-http-status-codes)장에서 봤고, 여기서는 API 설계자가 고를 것들만 추린다.

| 코드 | 이름 | 언제 | 왜 |
|:-----|:-----|:-----|:---|
| 200 | OK | 성공했고 표현이나 처리 결과를 준다 | GET의 표현, PUT·PATCH 뒤의 새 표현, POST의 처리 결과 |
| 201 | Created | POST나 PUT으로 새 자원이 생겼다 | `Location`으로 주소를 알린다. 없으면 요청 주소가 새 자원 |
| 202 | Accepted | 받았지만 처리는 아직 | 오래 걸리는 일. 지금 상태와 확인할 주소를 안내한다 |
| 204 | No Content | 성공했고 줄 본문이 없다 | DELETE, PUT 등. 본문을 기다리지 않게 |

```http
POST /api/v1/users HTTP/1.1
Host: api.example.com
Content-Type: application/json

{"name": "John", "email": "j@x.io"}
```

```http
HTTP/1.1 201 Created
Location: /api/v1/users/456
Content-Type: application/json

{
  "id": 456,
  "name": "John",
  "email": "j@x.io"
}
```

```http
POST /api/v1/reports HTTP/1.1
Host: api.example.com
```

```http
HTTP/1.1 202 Accepted
Location: /api/v1/reports/jobs/789
Content-Type: application/json

{"jobId": 789, "status": "queued"}
```

202는 "받았지만 아직"이라는 최종 답이다. 결과가 아니라 접수증이므로 본문에 지금 상태를 담고, 확인할 주소는 이 예처럼 `Location`이나 본문의 링크로 알린다. 확인하러 오는 흐름은 [04](../04-performance)장 6절에서 본다.

| 코드 | 이름 | 언제 | 왜 |
|:-----|:-----|:-----|:---|
| 301 | Moved Permanently | 주소가 영구히 바뀌었다 | 4절의 v1 → v2 |
| 302 | Found | 잠시 다른 곳에서 | 다음에는 다시 원래 주소로 |
| 307 / 308 | Temporary / Permanent Redirect | 302·301과 같되 메서드를 바꾸지 않는다 | POST를 옮길 때 |
| 304 | Not Modified | 조건부 GET·HEAD에 "그대로다" | 본문 없이 캐시를 쓰게. [04](../04-performance)장 4절 |

| 코드 | 이름 | 언제 | 왜 |
|:-----|:-----|:-----|:---|
| 400 | Bad Request | 구문이나 값이 틀렸다 | 고치기 전엔 다시 보내도 같다 |
| 401 | Unauthorized | 유효한 인증 정보가 없다 | 토큰이 없거나 만료. `WWW-Authenticate`로 인증 방법을 알린다. [03](../03-security)장 |
| 403 | Forbidden | 알아들었지만 허락하지 않는다 | 같은 자격 증명으로 다시 보내도 소용없다 |
| 404 | Not Found | 그런 자원이 없거나, 있는지조차 알리지 않는다 | 남의 비공개 자원에 403을 주면 있다는 사실이 샌다 |
| 406 | Not Acceptable | `Accept`에 맞는 표현이 없다 | 2절의 협상 실패. 대신 기본 표현을 줘도 된다 |
| 409 | Conflict | 자원의 지금 상태와 부딪친다 | 이미 있는 이메일로 가입, 이미 취소된 주문 취소 |
| 412 | Precondition Failed | `If-Match` 같은 조건이 안 맞는다 | 그사이 남이 고쳤다. [01](../01-basics)장 6절 |
| 415 | Unsupported Media Type | 요청 본문의 형식을 못 읽는다 | `Content-Type`이나 `Content-Encoding`이 낯설다 |

| | 401 | 403 |
|:--|:----|:----|
| 서버의 말 | "누구세요?" | "알아들었지만 안 됩니다" |
| 원인 | 토큰 없음, 만료, 위조 | 남의 데이터, 관리자 기능 |
| 다음 행동 | 로그인, 재발급 | 권한을 얻기 전엔 없다 |

404를 숨김에 쓰는 것은 정책이다. 이 PC에서 GitHub API에 없는 저장소를 물으니 404였고, GitHub는 남의 비공개 저장소에도 똑같이 404를 준다고 문서에 적는다. 403을 주면 "거기 뭔가 있다"는 사실부터 새기 때문이다.

| 코드 | 이름 | 언제 | 왜 |
|:-----|:-----|:-----|:---|
| 500 | Internal Server Error | 예상하지 못한 서버 오류 | 잡히지 않은 예외가 대표적. 원인은 로그에만 남기고 응답에 스택 트레이스를 싣지 않는다 |
| 503 | Service Unavailable | 점검, 과부하 | `Retry-After`(초 수나 날짜)로 언제 다시 올지 알려 줄 수 있다 |

---

## 6. HTTP 메서드별 응답 코드 선택

흔히 고르는 조합이다. PUT으로 새로 만들면 201, 있던 것을 바꾸면 200이나 204처럼 규격이 정한 곳도 있지만, 나머지는 API가 고른 뒤 지키는 것이다.

| 메서드 | 성공 | 실패 | 왜 |
|:-------|:-----|:-----|:---|
| GET | 200 | 404 | 있으면 표현, 없으면 없다 |
| POST | 201 + `Location`, 202 | 400, 409, 415 | 만들었으면 어디에, 받아만 뒀으면 어디서 확인 |
| PUT | 바꿨으면 200 또는 204, 만들었으면 201 | 400, 404, 412 | 바꿨으면 그 표현이나 빈 본문, 없어서 만들었으면 201. 404는 PUT으로 새로 만들 수 없는 API에서, 412는 `If-Match`가 어긋날 때 |
| PATCH | 200 또는 204 | 400, 409, 412, 415 | 일부 수정도 결과는 표현. 모르는 패치 형식이면 415 |
| DELETE | 204 | 404 | 줄 것이 없다. 이미 없는 것을 지울 때 404를 줄지 204를 줄지는 계약으로 정한다 |

```java
// users: UserRepository (스프링 데이터)
// User: id()가 있는 레코드

@GetMapping("/{id}")
public ResponseEntity<User> get(
        @PathVariable Long id) {
    return users.findById(id)
        .map(ResponseEntity::ok)
        .orElse(ResponseEntity
            .notFound().build());
}

@PostMapping
public ResponseEntity<User> create(
        @RequestBody User req) {
    var saved = users.save(req);
    URI loc = URI.create(
        "/users/" + saved.id());
    return ResponseEntity
        .created(loc).body(saved);
}

@DeleteMapping("/{id}")
public ResponseEntity<Void> delete(
        @PathVariable Long id) {
    users.deleteById(id);
    return ResponseEntity
        .noContent().build();
}
```

셋째 원리를 코드로 옮긴 것이다. 조회는 있으면 200에 표현, 없으면 404. 생성은 201에 `Location`과 표현. 삭제는 204인데, 스프링 데이터의 `deleteById`는 없는 id를 조용히 넘기므로 이 삭제는 이미 없는 사용자에게도 204다. MockMvc로 같은 모양의 삭제를 두 번 보내니 둘 다 204였다. 멱등은 응답이 아니라 요청한 효과의 약속이라 이것도 맞다. 없는 것을 지우면 404라는 계약을 원하면 실제로 지운 행 수를 돌려주는 삭제 연산으로 분기한다. 먼저 조회하고 지우면 그 사이에 남이 지운 경우를 놓친다.

클라이언트는 이 표를 보고 분기 코드를 짜므로, 한 번 정한 뒤에는 "성공인데 200 대신 201", "없는데 200에 빈 본문" 같은 예외를 두지 않는다. 그 예외 하나가 클라이언트마다 특수 처리가 된다. 실패의 본문도 계약이다. 코드마다 오류 본문의 모양이 다르면 클라이언트가 메시지를 꺼내는 코드를 경우마다 짜야 하니, RFC 9457의 Problem Details(`application/problem+json`)처럼 한 가지 모양으로 통일한다([HTTP 04](../../../network/http/04-http-status-codes)장 8절).

---

## 핵심 정리

| 개념 | 핵심 | 왜 |
|:-----|:-----|:---|
| 여섯 칸 | 요청: 메서드·URI·MIME, 응답: 코드·MIME·표현 | 설계는 이 칸을 채우는 일 |
| 콘텐츠 협상 | `Accept`로 바라고 `Content-Type`으로 답한다 | 같은 자원의 여러 모양 |
| URL 확장자 | `.json`, `.atom` | 보조 경로. Spring MVC는 5.3부터 암묵적 확장자 매칭을 껐다 |
| Vary | 표현을 가른 헤더 | 캐시가 섞지 않게 |
| vnd. | 벤더 트리의 미디어 타입 | 같은 JSON에 자기 규칙 |
| JSON 바인딩 | Jackson이 객체와 표현을 오간다 | 협상이 변환기 선택으로 이어진다 |
| 모르는 필드 | 무시하기로 약속해야 필드 추가가 호환된다 | 순정 `ObjectMapper`는 예외, 스프링 MVC 기본 매퍼는 무시 |
| 버전 | 클라이언트가 따를 계약 | 주소, 쿼리, 헤더 중 어디에 적느냐 |
| URI 버전 | `/v2/`. 권장 | 보이고, 링크되고, 캐시가 갈린다 |
| 헤더 버전 | GitHub의 날짜 헤더 | 주소는 하나. 주소창으로는 못 본다 |
| 옛 버전 | 예고하고, 계약이 같으면 301·308로 넘기고, 닫으면 410 | PokeAPI v1 → v2 |
| 코드는 계약 | 메서드마다 정해 두고 지킨다. 오류 본문도 한 모양으로 | 클라이언트가 코드로 분기한다 |
| 406 / 415 / 400 | 답의 모양이 없다 / 요청의 모양을 못 읽는다 / 모양은 읽었는데 내용이 깨졌다 | 협상과 변환의 세 실패 |

{{< callout type="info" >}}
**용어 정리**
- **콘텐츠 협상**: 클라이언트의 `Accept-*`와 서버의 표현을 맞추는 것
- **MIME 타입**: 본문의 형식 이름. `application/json`
- **vnd**: vendor. 회사나 서비스가 정한 미디어 타입임을 표시하는 하위 타입의 접두사(`application/vnd.github+json`)
- **Vary**: 같은 주소의 표현을 가른 요청 헤더를 캐시 키에 넣으라는 응답 헤더
- **POJO**: 프레임워크에 기대지 않는 순수 자바 객체
- **ObjectMapper**: Jackson의 객체와 JSON 변환기
- **버저닝**: 옛 클라이언트를 깨지 않고 API를 바꾸기 위한 계약 구분
- **Problem Details**: 오류 응답 본문의 표준 모양. RFC 9457, `application/problem+json`
- **페이로드**: 헤더를 뺀 실제 내용물
- **퍼머링크**: 바뀌지 않는 영구 주소
- **크리덴셜**: 토큰, 인증서처럼 누구인지를 증명하는 것. [03](../03-security)장
{{< /callout >}}
