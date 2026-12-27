---
title: 웹 프로그래밍
date: 2025-12-27
weight: 6
sidebar:
  open: false
---

JSP와 Servlet 기반 웹 프로그래밍을 다룹니다.

---

| 주제 | 설명 |
|:-----|:-----|
| [JSP](01-web-programming-jsp) | 요청과 응답, 정적과 동적, CGI와 서블릿 컨테이너, JSP의 변환 |
| [웹 애플리케이션](02-web-application) | 정해진 구조와 WEB-INF, 배치 정보, 컨텍스트 경로, 배포 |
| [서블릿](03-servlet) | 컨테이너와의 약속, 생명주기, HTTP 메서드와 URL 패턴으로 고르기 |
| [서블릿 기초](04-servlet-basic) | 폼과 매개변수, 인코딩, 본문과 응답의 형식, GET과 POST |
| [서블릿 비즈니스 로직](05-servlet-business-logic) | SQL과 값의 분리, 커넥션 풀, 서비스와 DAO, 트랜잭션 |
| [서블릿 확장 API](06-servlet-extension-api) | forward와 include와 리다이렉트, 속성의 세 범위, 설정값 |
| [쿠키와 세션](07-cookie-and-session) | 쿠키가 돌아오는 조건, 세션과 세션 ID, 로그인과 로그아웃, 세션 지키기 |
| [필터와 리스너](08-filter-and-listener) | 요청에 끼어드는 필터와 그 차례, 시작과 끝을 알려 받는 리스너, 세션 세기 |
| [JSP 등장 배경](09-jsp-intro) | JSP의 변환과 실행, page 지시자와 두 문자 인코딩, 버퍼, include와 taglib 지시자 |
| [JSP 스크립트 요소](10-jsp-script-elements) | 선언문과 스크립틀릿과 표현식이 옮겨지는 자리, 내장 객체, 주석, 오류 화면과 첫 화면 |
| [액션 태그](11-action-tags) | useBean의 찾기와 만들기, 이름을 맞춰 채우는 setProperty, getProperty와 식, 값을 실어 끼우고 넘기기 |
| [표현 언어와 JSTL](12-expression-language-jstl) | 식이 이름을 찾고 타입을 맞추는 규칙, 조건과 반복 태그, 글자를 놓을 자리에 맞는 출력, 로케일에 맞춘 형식과 글 |
| [스프링 프레임워크 시작하기](13-spring-framework-intro) | 서블릿에 남은 되풀이를 옮기는 세 자리, 제어의 역전과 주입, 프록시로 끼우는 AOP, 요청을 나누는 DispatcherServlet |
| [스프링 의존성 주입과 제어 역전](14-spring-di-ioc) | 조립 코드와 스프링 컨테이너, XML 빈 설정, 생성자와 세터로 넣기, value와 ref, 잘못 적은 설정이 드러나는 때 |
| [스프링 AOP 기능](15-spring-aop) | 손으로 만드는 프록시, 포인트컷과 어드바이스, 끼우는 때 다섯, 두 가지 프록시, 끼워지지 않는 자기 호출과 겹치는 차례 |
| [스프링 MVC 기능](16-spring-mvc) | 손으로 만드는 프론트 컨트롤러, 핸들러를 찾고 부르는 부품들, 모델과 뷰, 예외가 가는 길, DispatcherServlet의 등록과 두 컨테이너 |
| [스프링 JDBC 기능](17-spring-jdbc) | 손으로 만드는 템플릿, 행을 객체로 옮기는 콜백, 하나를 찾을 때, 이름으로 건네는 값, 뜻으로 나눈 예외, 연결을 빌리는 때 |
| [마이바티스 프레임워크](18-mybatis) | 매퍼 인터페이스와 XML, 값을 건네는 두 방법, 결과 매핑, 동적 SQL, 세션 |
| [스프링 트랜잭션](19-spring-transaction) | 경계를 두는 자리, @Transactional과 프록시, 되돌리는 규칙, 전파, 격리 수준 |
| [스프링 애너테이션 기능](20-spring-annotations) | 표시를 읽는 부품, @ComponentScan과 스테레오타입, 주입할 빈을 고르는 차례, @RequestParam, @ModelAttribute와 BindingResult |
| [메이븐 사용법](21-maven) | pom.xml과 약속된 자리, 단계와 플러그인, 의존성의 범위와 충돌, BOM, 로그 API와 구현 |
| [스프링 여러 가지 기능](22-spring-features) | 인터셉터와 필터의 자리, MessageSource와 LocaleResolver, MultipartFile과 받는 한도, MailSender가 알려 주는 것 |
| [스프링 REST API](23-spring-rest-api) | 자원의 주소와 HTTP 메서드, @RestController와 @PathVariable, HttpMessageConverter와 @RequestBody, ResponseEntity와 ProblemDetail |
| [스프링 부트](24-spring-boot) | 내장 서버와 스타터, 조건을 보고 채우는 자동 설정, 설정값의 차례, @Mapper, 타임리프, 그레이들의 태스크 |
| [JNDI](jndi) | 네이밍 서비스, DataSource |
