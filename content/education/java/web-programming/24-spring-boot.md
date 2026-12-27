---
title: "24. 스프링 부트 사용하기"
description: "서버를 품고 스스로 뜨는 스프링 애플리케이션. 클래스패스와 빈을 보고 정하는 자동 설정, 코드 밖에 두는 값, 타임리프와 마이바티스와 그레이들"
summary: "내장 서버와 스타터, 자동 설정의 조건과 물러나기, 설정값의 차례, @Mapper, 타임리프의 속성과 이스케이프, 그레이들의 태스크와 버전 고르기"
date: 2026-03-25
weight: 24
aliases:
  - /education/java/web-programming/25-spring-boot/
---

스프링으로 웹 애플리케이션을 하나 띄우려면 업무와 상관없는 일이 앞에 놓인다. 서블릿 컨테이너를 설치하고, `DispatcherServlet`을 등록하고, 서로 맞는 라이브러리의 버전을 고르고, `DataSource`와 트랜잭션 관리자를 빈으로 적는다. 이 일은 애플리케이션이 달라도 비슷하다. 스프링 부트는 이 되풀이를 맡는다. 스프링을 대신하는 다른 프레임워크가 아니라, 스프링을 조립해 띄워 주는 층이다. 이 장은 상품의 남은 수량을 보이는 화면 하나를 만들면서 무엇을 적지 않아도 되는지, 적지 않은 것은 누가 정했는지를 본다. 자바 예의 클래스는 `com.example` 패키지에 둔다. `package`와 `import`는 줄인다. 원리는 셋이다.

첫째, **애플리케이션이 서버를 품고 스스로 띄운다.** 서버에 얹히는 대신 자바의 `main`에서 시작한다.

둘째, **무엇이 있는지를 보고 빈자리를 채운다.** 클래스패스의 라이브러리와 등록된 빈과 설정값을 본다. 내가 먼저 채운 자리에서는 물러난다.

셋째, **놓이는 곳마다 다른 값은 코드 밖에 둔다.** 같은 파일을 값만 바꿔 다른 곳에서 돌린다.

---

## 1. 손으로 서버 띄우기

톰캣은 설치해서 쓰는 프로그램이기도 하지만, 자바로 만든 라이브러리로도 쓸 수 있다. 라이브러리로 두면 `main`에서 객체로 만들어 띄운다.

```java
class HelloServlet extends HttpServlet {
  @Override
  protected void doGet(
      HttpServletRequest request,
      HttpServletResponse response)
      throws IOException {
    response.getWriter()
      .write("hello");
  }
}

public class HandServer {
  public static void main(String[] args)
      throws LifecycleException {
    Tomcat tomcat = new Tomcat();
    tomcat.setPort(8080);
    tomcat.getConnector();
    Context web =
      tomcat.addContext("", null);
    Tomcat.addServlet(web, "hello",
      new HelloServlet());
    web.addServletMappingDecoded(
      "/hello", "hello");
    tomcat.start();
    tomcat.getServer().await();
  }
}
```

`HandServer`를 실행하면 `/hello`에 답한다. `war`로 묶어 서버의 폴더에 넣는 일도, `web.xml`도 없다. 애플리케이션이 품은 이런 서버를 내장 서버라 한다. 첫째 원리다.

여기에서 스프링 MVC로 데이터베이스를 다루려면 적을 것이 늘어난다.

| 더 적을 것 | 스프링 부트에서 맡는 것 | 왜 |
|:----|:----|:---|
| 서로 맞는 라이브러리와 버전 | 스타터와 버전 목록 | 어느 버전끼리 맞는지는 애플리케이션마다 새로 정할 일이 아니다 |
| 서버와 `DispatcherServlet`과 `DataSource` | 자동 설정 | 어떤 라이브러리가 있는지를 보면 무엇이 필요한지 짐작할 수 있다 |
| 포트와 데이터베이스의 주소 | `application.properties`와 환경 변수 | 놓이는 곳마다 다르다 |

---

## 2. 스프링 부트로 옮기기

`pom.xml`에서 달라지는 것은 다음과 같다. 버전의 숫자는 예다.

```xml
<parent>
  <groupId>
    org.springframework.boot
  </groupId>
  <artifactId>
    spring-boot-starter-parent
  </artifactId>
  <version>3.5.16</version>
</parent>

<dependencies>
  <dependency>
    <groupId>
      org.springframework.boot
    </groupId>
    <artifactId>
      spring-boot-starter-web
    </artifactId>
  </dependency>
</dependencies>

<build>
  <plugins>
    <plugin>
      <groupId>
        org.springframework.boot
      </groupId>
      <artifactId>
        spring-boot-maven-plugin
      </artifactId>
    </plugin>
  </plugins>
</build>
```

| 적은 것 | 하는 일 | 왜 |
|:----|:----|:---|
| `<parent>` | 서로 맞춰 본 라이브러리의 버전 목록과 플러그인의 기본 설정을 물려받는다 | 목록에 있는 라이브러리는 버전을 적지 않아도 된다 |
| 스타터 | 한 가지 일에 함께 쓰는 라이브러리를 의존성으로 모아 둔 것 | 웹이라면 스프링 MVC와 JSON 라이브러리와 내장 톰캣이 함께 따라온다 |
| 플러그인 | 내 클래스와 라이브러리와 로더를 `jar` 하나로 묶는다 | 자바는 `jar` 안에 든 `jar`를 스스로 읽지 못한다. 로더가 그것을 읽어 `main`을 부른다 |

시작하는 클래스는 이것이다.

```java
@SpringBootApplication
public class ShopApplication {
  public static void main(
      String[] args) {
    SpringApplication.run(
      ShopApplication.class, args);
  }
}
```

`run`은 스프링 컨테이너를 만든다. 이 예에서는 웹 스타터가 톰캣까지 데려왔으므로, 스프링 컨테이너가 톰캣을 만들어 띄운다. 1절에서 손으로 한 일이다. 무엇을 만들지는 `@SpringBootApplication`이 품은 세 표시가 말한다.

| 품은 표시 | 뜻 | 왜 |
|:----|:----|:---|
| `@SpringBootConfiguration` | 이 클래스가 설정 클래스다. `@Configuration`을 품는다 | 여기에도 `@Bean` 메서드를 둘 수 있다 |
| `@ComponentScan` | 이 클래스의 패키지와 그 아래에서 컴포넌트를 찾는다 | 내가 만든 빈을 등록한다 |
| `@EnableAutoConfiguration` | 라이브러리가 내놓은 설정을 조건에 따라 더한다 | 내가 적지 않은 빈을 채운다 |

둘째 줄 때문에 이 클래스를 두는 자리에 뜻이 있다. `com.example`에 두면 `com.example.stock`의 컨트롤러는 찾지만, `com.other`의 것은 찾지 않는다. 찾지 못한 컨트롤러가 있어도 애플리케이션은 뜬다. 그 주소를 맡을 다른 것이 없으면 요청이 왔을 때 404가 된다. 이 클래스를 뿌리 패키지에 두는 까닭이다.

```text
shop/
├── pom.xml
└── src/main/
    ├── java/com/example/
    │   └── ShopApplication.java
    └── resources/
        ├── application.properties
        ├── static/
        └── templates/
```

`static`에는 그대로 내보낼 CSS나 그림을, `templates`에는 서버에서 채울 화면을 둔다. `webapp`은 없어도 된다. `mvn package`로 묶은 `jar`에는 라이브러리와 서버까지 들어 있다. 이름을 `shop.jar`라 하면 `java -jar shop.jar`로 바로 뜬다. 자바만 있으면 되고, 서버의 버전도 애플리케이션과 함께 정해진다.

이미 있는 서블릿 컨테이너에 올려야 할 때도 있다. 그러면 `war`로 묶고, 컨테이너가 부를 시작점을 하나 더 둔다. 내장 톰캣의 스타터는 `provided`로 적어, 컨테이너의 것과 겹치지 않게 한다.

```java
public class ServletInitializer extends
    SpringBootServletInitializer {
  @Override
  protected SpringApplicationBuilder
      configure(
      SpringApplicationBuilder app) {
    return app.sources(
      ShopApplication.class);
  }
}
```

| 띄우는 쪽 | 시작점 | 포트를 정하는 곳 | 왜 |
|:----|:----|:----|:---|
| `java -jar` | `ShopApplication.main` | 애플리케이션 | 애플리케이션이 서버를 만든다 |
| 바깥의 컨테이너 | `ServletInitializer` | 컨테이너 | 서버가 먼저 떠 있고, `main`은 불리지 않는다 |

---

## 3. 자동 설정

둘째 원리다. 자동 설정은 마술이 아니라 조건이 붙은 설정 클래스다. 마이바티스의 `SqlSessionFactory`를 채워 주는 것을 손으로 만들면 이런 모양이다.

```java
@AutoConfiguration(after =
  DataSourceAutoConfiguration.class)
@ConditionalOnClass({
  SqlSessionFactory.class,
  SqlSessionFactoryBean.class})
@ConditionalOnSingleCandidate(
  DataSource.class)
public class MiniMyBatis {
  @Bean
  @ConditionalOnMissingBean
  SqlSessionFactory sessions(
      DataSource source)
      throws Exception {
    var bean =
      new SqlSessionFactoryBean();
    bean.setDataSource(source);
    return bean.getObject();
  }
}
```

이 클래스는 애플리케이션이 아니라 라이브러리에 들어 있다. 표시만 붙여서는 쓰이지 않는다. 라이브러리의 `META-INF/spring` 아래에 `org.springframework.boot.autoconfigure.AutoConfiguration.imports`라는 목록 파일을 두고, 거기에 클래스의 이름을 패키지까지 한 줄에 하나씩 적는다. `@EnableAutoConfiguration`은 클래스패스에 있는 목록을 모두 읽어 후보로 삼는다. 목록에서 이름을 읽으므로 내 패키지의 밖에 있어도 된다. 컴포넌트 탐색에 함께 걸리면 차례가 흐트러지므로 오히려 밖에 둔다. 후보마다 조건을 보고 맞는 것만 쓴다.

| 조건 | 맞는 때 | 왜 |
|:----|:----|:---|
| `@ConditionalOnClass` | 클래스패스에 그 클래스가 있다 | 라이브러리가 없으면 할 일이 없다 |
| `@ConditionalOnSingleCandidate` | 그 타입의 빈이 있고, 넣을 하나를 고를 수 있다 | 연결할 곳이 있어야 하고, 여럿이면 어느 것을 쓸지 정할 수 있어야 한다 |
| `@ConditionalOnMissingBean` | 그 타입의 빈이 등록되어 있지 않다. 타입을 적지 않으면 메서드의 반환 타입을 본다 | 내가 적었으면 물러난다 |
| `@ConditionalOnProperty` | 설정값이 정한 대로다 | 값 하나로 켜고 끈다 |

빈을 보는 조건은 그때까지 등록된 것만 안다. 여기에서 등록은 객체를 만드는 일이 아니라, 어떤 빈을 만들지 적어 두는 일이다. 그래서 등록하는 차례가 중요하다. 내가 적은 빈을 먼저 등록하고, 그다음에 자동 설정이 빈을 보는 조건을 따진다. 자동 설정끼리의 차례는 `after`로 정한다. `DataSource`를 등록하는 쪽보다 `MiniMyBatis`를 먼저 보면, 뒤에 등록될 것을 모르고 없다고 판단한다. 객체를 만드는 차례는 이것과 상관없이 빈끼리의 의존이 정한다.

```text
┌──────────────────────────────┐
│ 내 설정을 읽고 자동 설정의   │
│ 후보를 줄 세우기             │
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────┐
│ 내가 적은 빈부터 등록        │
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────┐
│ 차례대로 빈을 보는 조건 보기 │
│ 맞으면 등록, 아니면 지나침   │
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────┐
│ 빈을 만들고 요청을 받는다    │
└──────────────────────────────┘
```

물러나는 폭은 조건을 어디에 붙였는지에 달렸다. 메서드에 붙였으면 그 빈만, 클래스에 붙였으면 그 클래스의 설정이 모두 물러난다.

| 내가 적은 것 | 되는 일 | 왜 |
|:----|:----|:---|
| `DataSource` 빈 | 스프링 부트는 `DataSource`를 만들지 않는다. 트랜잭션 관리자를 따로 적지 않았으면 이것으로 만든다 | 찬 자리에서만 물러난다. 두 빈을 채우는 조건은 따로 있다 |
| `WebMvcConfigurer` 빈 | 인터셉터처럼 거기에 적은 것이 자동 설정에 더해진다 | 자리를 채우는 것이 아니라 보태는 약속이다 |
| `@EnableWebMvc` | 스프링 부트의 MVC 자동 설정이 통째로 물러나고, 스프링 MVC의 기본 설정이 들어선다 | MVC의 설정을 내가 맡겠다는 뜻으로 읽는다 |

셋째 줄이 함정이다. 인터셉터 하나를 더하려고 `@EnableWebMvc`까지 붙이면 `static`의 파일이 404가 된다. 문자열을 `text/plain`으로 답할 때의 기본 인코딩도 UTF-8에서 한글을 담지 못하는 것으로 돌아간다. `WebMvcConfigurer`를 구현한 설정 클래스만 두면 자동 설정은 그대로 남고 인터셉터만 더해진다.

{{< callout type="warning" >}}
클래스패스가 설정을 정하므로, 의존성을 더하는 것만으로 동작이 바뀐다. JDBC를 쓰는 스타터를 더하고 `DataSource`도 주소도 적지 않으면, 쓰는 코드가 한 줄도 없어도 애플리케이션이 뜨지 않는다. `DataSource`를 만들려다 연결할 곳을 정하지 못해서다. H2처럼 스프링 부트가 알아보는 내장 데이터베이스의 라이브러리가 있으면 반대로 그것으로 조용히 뜬다. 적지 않은 것은 없는 것이 아니라 다른 곳에서 정해진 것이다. `debug=true`를 설정하면 어느 후보가 어떤 조건으로 쓰이거나 빠졌는지를 시작할 때 알려 준다.
{{< /callout >}}

---

## 4. 값을 코드 밖에 두기

셋째 원리다. 자동 설정이 만드는 빈에도 정할 값이 있다. `src/main/resources`의 `application.properties`에 적는다.

```properties
server.port=8080
spring.datasource.url=jdbc:h2:mem:shop
shop.limit=5
```

앞의 둘은 스프링 부트가 읽는 이름이고, `shop.limit`은 내가 정한 이름이다. 예의 H2는 애플리케이션과 함께 메모리에서 도는 데이터베이스다. 스프링 부트가 이런 내장 데이터베이스에는 계정의 기본값도 채워 주므로 적지 않았다. 따로 도는 데이터베이스라면 `spring.datasource.username`과 `spring.datasource.password`도 정한다. 내가 정한 값은 타입을 만들어 받는다.

```java
@ConfigurationProperties("shop")
record ShopProperties(
    @DefaultValue("5") int limit) {}
```

`ShopApplication`에 `@ConfigurationPropertiesScan`을 붙이면 이런 타입을 찾아 값을 채운 빈으로 등록한다. 값 하나를 주입받는 `@Value("${shop.limit}")`도 있다. 타입으로 받으면 관련된 값이 한곳에 모이고, 어떤 값을 정할 수 있는지가 코드에 드러난다.

같은 이름을 여러 곳에 적을 수 있다. 위에 있는 것이 이긴다.

| 차례 | 적는 곳 | 예 | 왜 |
|:----|:----|:----|:---|
| 1 | 명령줄의 인자 | `--shop.limit=7` | 띄우는 사람이 이번에 말한 것이다 |
| 2 | 자바의 시스템 속성 | `-Dshop.limit=7` | 이 프로세스에만 준 값이다 |
| 3 | 환경 변수 | `SHOP_LIMIT=7` | 그 실행 환경에 정해 둔 값이다 |
| 4 | 실행한 작업 디렉터리의 `application.properties` | `shop.limit=7` | 묶은 파일의 밖에 둔 것이다. `jar`가 있는 폴더가 아니라 명령을 실행한 폴더에서 찾는다 |
| 5 | `jar` 안의 `application.properties` | `shop.limit=5` | 함께 묶은 기본값이다 |

위의 넷은 모두 `jar` 안의 기본값을 이긴다. 그래서 묶은 파일은 그대로 두고 놓인 곳에서 값만 덮는다. 환경 변수에는 점을 쓰기 어려우므로, 점을 밑줄로 바꾸고 대문자로 적은 것을 같은 이름으로 알아본다. `SPRING_DATASOURCE_URL`이 그렇다. 비밀번호를 소스에 남기지 않아도 되는 까닭이기도 하다.

놓이는 곳에 이름을 붙여 묶음으로 바꿀 수도 있다. 이 이름을 프로필이라 한다. `--spring.profiles.active=dev`로 띄우면 `application-dev.properties`도 읽는다. 둘이 같은 자리에 있으면 겹치는 이름은 이쪽이 이기고, 거기에 없는 이름은 `application.properties`의 값이 남는다. 다만 `jar` 밖의 파일은 안의 파일보다 앞선다. 작업 디렉터리의 `application.properties`는 `jar` 안의 `application-dev.properties`도 이긴다.

| 잘못 적은 것 | 되는 일 | 왜 |
|:----|:----|:---|
| `shop.limit=many` | 뜨지 않는다 | `int`로 바꿀 수 없다. 요청이 오기 전에 드러난다 |
| `shop.limitt=7` | 조용히 지나간다 | 아무도 읽지 않는 이름이 있는 것은 잘못이 아니다. `limit`은 다른 곳의 값이나 기본값이다 |

---

## 5. 마이바티스 잇기

스타터는 스프링 부트를 만드는 쪽만 내놓는 것이 아니다. 마이바티스 쪽에서 만든 스타터를 더한다.

```xml
<dependency>
  <groupId>
    org.mybatis.spring.boot
  </groupId>
  <artifactId>
    mybatis-spring-boot-starter
  </artifactId>
  <version>3.0.5</version>
</dependency>

<dependency>
  <groupId>com.h2database</groupId>
  <artifactId>h2</artifactId>
  <scope>runtime</scope>
</dependency>
```

버전을 적은 것은 하나뿐이다. 마이바티스의 스타터는 물려받은 목록에 없고, H2는 목록에 있다. 메모리의 데이터베이스는 띄울 때마다 비어 있으므로 테이블부터 만든다. `src/main/resources`의 `schema.sql`에 적어 두면 스프링 부트가 시작할 때 실행한다.

```sql
create table stock (
  item varchar(20) primary key,
  remain int not null
);

insert into stock values
  ('cap', 9), ('ink', 4), ('pen', 2);
```

따로 정하지 않으면 이런 내장 데이터베이스에서만 실행한다. 주소를 밖에 있는 데이터베이스로 바꾸면 테이블은 그쪽에 있어야 한다. 남은 것은 매퍼와 SQL이다.

```java
record Stock(String item, int remain) {}

@Mapper
interface StockMapper {
  List<Stock> few(int limit);
}
```

```xml
<mapper
  namespace="com.example.StockMapper">
  <select id="few"
    resultType="com.example.Stock">
    select item, remain
    from stock
    where remain &lt; #{limit}
    order by item
  </select>
</mapper>
```

XML은 `src/main/resources`의 `com/example/StockMapper.xml`에 둔다. 앞에 적는 `DOCTYPE`은 줄였다. 스프링만으로 쓸 때와 견주면 이렇다.

| 할 일 | 스프링만 쓸 때 | 스프링 부트 | 왜 |
|:----|:----|:----|:---|
| `DataSource` | 빈으로 적는다 | `spring.datasource`의 값으로 만든다 | 주소를 보면 드라이버도 안다 |
| `SqlSessionFactory` | 빈으로 적는다 | 마이바티스의 자동 설정 | 3절의 `MiniMyBatis`가 하는 일이다 |
| 매퍼 찾기 | `@MapperScan` | `@Mapper`가 붙은 인터페이스를 찾는다 | `ShopApplication`의 패키지와 그 아래에서 찾는다. 컴포넌트 탐색과 자리는 같지만, 마이바티스가 따로 찾아 프록시를 등록한다 |
| 트랜잭션 | 트랜잭션 관리자를 적고 `@EnableTransactionManagement`를 붙인다 | `@Transactional`만 붙인다 | `DataSource`가 하나이고 내가 적은 관리자가 없으면 스프링 부트가 채운다 |

구현 클래스 없이 인터페이스로 부르는 것은 스프링 부트의 기능이 아니다. 마이바티스가 만드는 프록시이고, 스프링 부트는 그것을 빈으로 등록하는 설정을 줄여 줄 뿐이다. `@Mapper`는 이 인터페이스를 매퍼로 골라 달라는 표시다. `@Repository`를 함께 붙이지 않아도 빈이 된다. 직접 `@MapperScan`을 적으면 `@Mapper`를 찾는 자동 설정은 물러난다. 둘째 원리 그대로다.

마이바티스의 설정도 값으로 적는다.

| 이름 | 정하는 것 | 왜 |
|:----|:----|:---|
| `mybatis.mapper-locations` | 매퍼 XML을 찾을 자리 | 인터페이스와 같은 경로에 두면 적지 않아도 된다 |
| `mybatis.type-aliases-package` | 짧은 이름을 줄 타입의 패키지 | `resultType`에 `Stock`만 적을 수 있다 |
| `mybatis.configuration` 아래 | 마이바티스 자체의 설정 | 밑줄이 있는 칼럼의 이름을 맞추는 것 같은 설정이다 |

`classpath:mappers/*.xml`처럼 별표로 적은 자리에 파일이 하나도 없어도 그것 때문에 시작이 막히지는 않는다. 인터페이스와 같은 경로의 XML은 이 설정과 상관없이 찾는다. 어느 쪽에도 문장이 없으면 매퍼를 부를 때 예외로 드러난다.

---

## 6. 타임리프로 화면 그리기

JSP는 서블릿 컨테이너가 자바 코드로 바꿔 컴파일해서 돌리는 화면이다. 스프링 부트의 실행할 수 있는 `jar`에서는 JSP를 지원하지 않는다. 쓰려면 내장 톰캣이라도 `war`로 묶는다. 라이브러리로 도는 템플릿 엔진에는 이런 제한이 없다. 템플릿은 채울 자리가 있는 화면이고, 엔진은 그 자리에 값을 채워 글자를 만든다. 타임리프가 그 하나다. `spring-boot-starter-thymeleaf`를 더하면 자동 설정이 뷰 리졸버까지 등록한다. 라이브러리가 있는 것을 보고 채우는 둘째 원리다.

```java
@Service
class StockService {
  private final StockMapper stocks;

  StockService(StockMapper stocks) {
    this.stocks = stocks;
  }

  @Transactional(readOnly = true)
  public List<Stock> few(int limit) {
    return stocks.few(limit);
  }
}

@Controller
class StockPage {
  private final StockService stocks;
  private final ShopProperties shop;

  StockPage(StockService stocks,
      ShopProperties shop) {
    this.stocks = stocks;
    this.shop = shop;
  }

  @GetMapping("/stocks")
  String page(@RequestParam(
      required = false) Integer limit,
      Model model) {
    int n = limit == null
      ? shop.limit() : limit;
    model.addAttribute("limit", n);
    model.addAttribute("stocks",
      stocks.few(n));
    return "stocks";
  }
}
```

컨트롤러는 스프링 MVC 그대로다. 뷰의 이름 `stocks`는 `templates/stocks.html`이 된다.

```html
<!DOCTYPE html>
<html xmlns:th=
  "http://www.thymeleaf.org">
<body>
  <form action="stocks.html"
      th:action="@{/stocks}">
    <input name="limit" value="5"
      th:value="${limit}">
    <button>찾기</button>
  </form>

  <p th:if="${stocks.isEmpty()}">
    없다
  </p>

  <table>
    <tr th:each="s : ${stocks}">
      <td th:text="${s.item}">연필</td>
      <td th:text="${s.remain}">3</td>
    </tr>
  </table>
</body>
</html>
```

`${ }`는 모델에서 값을 찾아 읽고, `@{ }`는 주소를 만든다. 애플리케이션이 `/shop`에 놓였다면 `@{/stocks}`는 `/shop/stocks`가 된다. 값을 채울 자리와 되풀이할 자리는 태그의 속성으로 말한다. 브라우저는 모르는 속성을 지나치므로, 이 파일은 서버 없이 열어도 연필 3개가 든 표로 보인다. `th:if`도 지나치므로 `없다`까지 함께 보인다. 엔진을 거치면 `연필`과 `3`이 진짜 값으로 바뀌고, 조건에 맞지 않는 문단과 `th:`로 시작하는 속성은 사라진다. 같은 파일이 화면의 견본이면서 템플릿이다.

| 속성 | 하는 일 | 왜 |
|:----|:----|:---|
| `th:text` | 태그 안의 내용을 값으로 바꾼다. `<`와 `&`는 글자로 보이게 바꾼다 | 값에 든 태그가 화면의 태그가 되지 않는다 |
| `th:utext` | 바꾸지 않고 그대로 넣는다 | 값에 든 태그도 화면의 태그가 된다. 바깥에서 받은 값이면 스크립트까지 들어온다 |
| `th:each` | 속성이 붙은 태그를 원소마다 되풀이한다 | 되풀이할 견본이 그 태그다 |
| `th:if` | 거짓이면 태그째 없앤다 | 숨기는 것이 아니라 나가지 않는다 |
| `th:action`, `th:href` | `@{ }`로 만든 주소를 적는다 | 놓인 자리에 따라 앞이 달라진다 |
| `th:value` | 입력 칸의 처음 값을 적는다 | 보낸 값을 다시 보인다 |

한 태그에 여럿을 적으면 적은 차례가 아니라 정해진 차례로 일한다. `th:each`가 `th:if`보다 앞이라, 둘을 한 태그에 적으면 원소마다 조건을 본다.

`th:if`가 거짓으로 보는 것은 자바와 다르다.

| 값 | `th:if` | 왜 |
|:----|:----|:---|
| `null`, `false`, 0 | 거짓 | 없거나 아니라는 뜻이다 |
| 문자열 `false`, `off`, `no` | 거짓 | 글자로 온 아니라는 말도 알아본다 |
| 빈 문자열, 빈 목록 | 참 | 값이 있다는 것만 본다. 비었는지는 `isEmpty()`로 묻는다 |

모델에 없는 이름은 `null`이라, `th:text`에 적으면 빈 채로 나간다. 있는 객체에 없는 속성을 적으면 예외가 난다. 어느 쪽도 컴파일할 때 알 수 없고, 그 화면을 그릴 때 드러난다.

| 견주는 것 | JSP | 타임리프 | 왜 |
|:----|:----|:----|:---|
| 화면을 만드는 쪽 | 서블릿 컨테이너 | 라이브러리 | 앞은 서블릿으로 바뀌고, 뒤는 템플릿을 읽어 채운다 |
| 두는 곳 | `webapp` 아래 | `resources/templates` | 뒤는 클래스패스에서 찾는다 |
| 서버 없이 열기 | JSP의 문법이 처리되지 않은 채 섞인다 | 적어 둔 견본이 보인다 | 앞은 HTML이 아닌 문법이고, 뒤는 HTML의 속성이다 |
| 값을 내보낼 때 | `${ }`를 그냥 적으면 이스케이프하지 않는다 | `th:text`는 이스케이프한다 | 안전한 쪽이 기본이다 |

---

## 7. 그레이들로 빌드하기

첫째 원리의 실행할 수 있는 `jar`도, 둘째 원리가 살피는 클래스패스도 빌드 도구가 만든다. 앞에서 `pom.xml`에 적은 것을 다른 빌드 도구인 그레이들로 옮기면 이렇다. 뿌리의 `build.gradle`에 적는다. 여기에서도 버전의 숫자는 예다.

```groovy
plugins {
  id 'java'
  id('org.springframework.boot')
    .version('3.5.16')
  id('io.spring.dependency-management')
    .version('1.1.7')
}

repositories {
  mavenCentral()
}

def boot = 'org.springframework.boot'
def mybatis = 'org.mybatis.spring.boot'

dependencies {
  implementation(boot +
    ':spring-boot-starter-web')
  implementation(boot +
    ':spring-boot-starter-thymeleaf')
  implementation(mybatis +
    ':mybatis-spring-boot-starter' +
    ':3.0.5')
  runtimeOnly 'com.h2database:h2'
}
```

좌표와 저장소, `src/main/java`라는 자리는 메이븐과 같다. 다른 것은 적는 방식과 일의 순서를 정하는 방식이다.

| 견주는 것 | 메이븐 | 그레이들 | 왜 |
|:----|:----|:----|:---|
| 적는 파일 | `pom.xml` | `build.gradle`이나 `build.gradle.kts` | 앞은 정해진 태그로 된 글이고, 뒤는 코드다. 두 파일은 차례로 그루비와 코틀린으로 적는다 |
| 일의 순서 | 정해진 단계의 줄 | 태스크끼리의 의존 | 앞은 어느 단계까지 갈지를, 뒤는 어느 태스크를 할지를 말한다 |
| 특별한 일을 더하기 | 플러그인을 단계에 묶는다 | 태스크를 적어 이을 수 있다 | 뒤는 파일이 코드라서 짧은 일은 그 자리에 적는다 |
| 바뀐 것이 없을 때 | 플러그인마다 다르다 | 입력과 결과를 밝혀 둔 태스크는 둘 다 그대로면 건너뛴다 | 무엇을 읽고 무엇을 만드는지 알아야 다시 할지를 정한다 |
| 버전이 부딪칠 때 | 가까운 쪽 | 높은 쪽 | 버전 목록 같은 규칙을 더하지 않은 기본이다. 앞은 직접 적은 버전이 이기고, 뒤는 직접 적었어도 더 높은 것이 따라오면 그쪽이 된다 |

태스크는 일 하나이고, 먼저 끝나 있어야 할 태스크를 안다. `gradlew bootJar`라고 하면 그것이 기대는 것만 거슬러 올라가 모은다.

```text
┌──────────────┐  ┌──────────────────┐
│ compileJava  │  │ processResources │
└──────┬───────┘  └────────┬─────────┘
       └─────────┬─────────┘
                 ▼
          ┌─────────────┐
          │ classes     │
          └──────┬──────┘
                 ▼
          ┌─────────────┐
          │ bootJar     │
          └─────────────┘
```

테스트는 이 줄에 없다. `mvn package`는 테스트를 지나야 묶지만, `bootJar`는 테스트에 기대지 않으므로 돌리지 않는다. `gradlew build`는 테스트에도 기대므로 테스트까지 돌린다. 자바 소스만 고치고 `bootJar`를 다시 하면 `processResources`는 건너뛴다. 읽은 것도 만든 것도 그대로이기 때문이다.

의존성에 붙이는 말은 메이븐의 범위와 닮았다. 내 소스를 컴파일하고 돌릴 때를 두고 견준 것이고, 테스트나 다른 프로젝트에서 보이는 범위까지 같지는 않다.

| 그레이들 | 닮은 범위 | 왜 |
|:----|:----|:---|
| `implementation` | `compile` | 컴파일할 때도 돌 때도 쓴다 |
| `compileOnly` | `provided` | 컴파일할 때만 쓰고 묶지 않는다. 다만 `provided`와 달리 테스트에서는 보이지 않는다 |
| `runtimeOnly` | `runtime` | 소스에서는 쓰지 않는다 |
| `testImplementation` | `test` | 테스트에서만 쓴다 |

버전을 적지 않은 라이브러리의 버전은 목록이 정한다. 두 플러그인이 일을 나눈다. 스프링 부트의 플러그인이 자기 버전에 맞는 목록을 가져오고, `io.spring.dependency-management`가 그것을 적용한다. 이 예처럼 둘을 함께 쓰면 기본 규칙보다 목록이 앞선다. 목록에 있는 라이브러리는 더 높은 것이 따라와도 목록의 버전이 되고, 의존성에 버전을 직접 적은 것은 적은 대로다.

{{< callout type="info" >}}
`gradlew`는 프로젝트에 함께 두는 스크립트다. 적어 둔 버전의 그레이들을 받아서 돌린다. 라이브러리의 버전을 적어 두는 것처럼 빌드 도구의 버전도 프로젝트가 정하므로, 사람마다 설치한 버전이 달라도 같은 도구로 빌드한다. 메이븐에도 같은 일을 하는 `mvnw`가 있다.
{{< /callout >}}

---

## 8. 띄우고 요청 하나를 따라가기

`shop.jar`를 다른 기계로 옮겨 `SHOP_LIMIT=3`을 정하고 `java -jar shop.jar`로 띄운다. H2의 데이터는 옮겨 가지 않지만, `schema.sql`이 `jar`에 들어 있어 띄울 때 다시 만든다. 이어서 브라우저가 `/stocks`를 요청한다.

| 차례 | 하는 일 | 왜 |
|:--|:-------|:---|
| 시작 | `main`이 설정값을 읽고 스프링 컨테이너를 만든다 | 서버가 아니라 애플리케이션이 먼저다 |
| 내 것 | `StockPage`와 `StockService`를 등록한다 | `ShopApplication`과 같은 패키지다 |
| 자동 설정 | `DataSource`와 `SqlSessionFactory`와 매퍼와 뷰 리졸버를 등록한다 | 라이브러리가 있고, 내가 적은 것이 없다 |
| 준비 | 톰캣과 `DispatcherServlet`과 나머지 빈을 만든다. `ShopProperties`의 `limit`에는 3을 넣는다 | 환경 변수가 `jar` 안의 5를 이긴다 |
| 서버 | 톰캣이 요청을 받기 시작한다 | 답할 빈이 모두 준비되었다 |
| 요청 | `page`가 `limit` 없이 불려 3으로 조회한다 | 쿼리 문자열이 없다 |
| 화면 | `templates/stocks.html`에 `pen` 한 줄을 채워 답한다 | 남은 수량이 3보다 적은 것은 하나다 |

`main`이 서버를 띄웠고(첫째 원리), 빈을 적지 않은 `DataSource`와 뷰 리졸버는 있는 라이브러리를 보고 채워졌으며(둘째 원리), 옮겨 온 파일은 그대로인데 환경 변수 하나로 기준이 5에서 3이 되었다(셋째 원리).

## 핵심 정리

| 개념 | 핵심 | 왜 |
|:-----|:-----|:---|
| 스프링 부트 | 스프링을 조립해 띄워 주는 층 | 컨트롤러와 서비스는 스프링 그대로다 |
| 내장 서버 | 애플리케이션이 품고 `main`에서 띄우는 서버 | 자바만 있으면 `java -jar`로 뜬다 |
| 스타터 | 함께 쓰는 라이브러리를 모은 의존성 | 하나씩 찾아 적지 않는다. 버전은 스타터가 아니라 버전 목록이 맡는다 |
| 자동 설정 | 조건이 맞을 때만 쓰이는 설정 클래스 | 내 빈을 먼저 등록하므로, 빈이 없을 때만 채우는 자리에서는 물러난다 |
| 설정값 | 명령줄과 환경 변수와 밖의 파일이 `jar` 안의 파일을 이긴다 | 묶은 파일을 고치지 않고 값을 바꾼다 |
| `@Mapper` | 매퍼로 등록할 인터페이스라는 표시 | 구현은 마이바티스가 만든다 |
| 타임리프 | HTML의 속성으로 채울 자리를 말하는 템플릿 엔진 | 서버 없이 열어도 견본이 보인다 |
| 그레이들 | 태스크의 의존을 따라가는 빌드 도구 | 필요한 태스크만 하고, 입력과 결과가 그대로인 것은 건너뛴다 |

{{< callout type="info" >}}
**용어 정리**
- **내장 서버**: 따로 설치하지 않고 애플리케이션이 라이브러리로 품은 서버
- **스타터**: 한 가지 일에 함께 쓰는 라이브러리를 모아 둔 의존성
- **자동 설정**: 클래스패스와 등록된 빈과 설정값을 보고 채우는 설정
- **프로필**: 놓이는 곳에 붙인 이름. 그 이름의 설정값을 덧씌우고, `@Profile`을 붙인 빈을 등록할지도 정한다
- **템플릿 엔진**: 채울 자리가 있는 화면에 값을 넣어 글자를 만드는 라이브러리
- **태스크**: 그레이들에서 일 하나. 먼저 할 태스크를 안다
{{< /callout >}}
