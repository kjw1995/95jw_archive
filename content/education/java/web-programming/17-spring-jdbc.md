---
title: "17. 스프링 JDBC 기능"
description: "JDBC의 되풀이를 템플릿에 맡기고 달라지는 조각만 건네는 방법. 행을 값으로 옮기기, 하나를 찾기, 뜻으로 나눈 예외"
summary: "템플릿을 손으로 만들어 보기, JdbcTemplate과 RowMapper, 0행과 여러 행, 이름으로 건네는 값, DataAccessException, 연결을 빌리는 때"
date: 2026-03-12
weight: 17
aliases:
  - /education/java/web-programming/18-spring-jdbc/
---

JDBC로 조회하려면 연결을 빌리고, 문장을 만들고, 필요한 값을 넣고, 결과를 읽고, 모두 닫아야 한다. 무엇을 조회하든 이 차례는 같다. 변경할 때도 빌리고 준비하고 닫는 차례는 같고, 실행해서 결과를 받는 방법이 다르다. 스프링 JDBC는 같은 부분을 `JdbcTemplate`이라는 객체에 모아 두었다. 이 장은 그런 객체를 작게 만들어 본 다음, `JdbcTemplate`이 무엇을 맡고 무엇을 남기는지 본다. 자바 예의 클래스는 `com.example` 패키지에 둔다. `package`와 `import`는 줄인다. 원리는 셋이다.

첫째, **차례는 템플릿이 쥐고, 달라지는 조각만 건넨다.** 건네는 것은 SQL과 값, 그리고 행 하나를 읽는 방법이다.

둘째, **결과는 연결을 쥔 동안 자바의 값으로 옮긴다.** 연결을 돌려준 뒤에는 읽을 `ResultSet`이 없다.

셋째, **실패는 뜻으로 나눈 예외로 바꾼다.** 부르는 쪽은 데이터베이스마다 다른 오류 번호를 몰라도 된다.

---

## 1. 되풀이를 한곳에 모으기

예에서 쓰는 `stock` 테이블에는 상품마다 한 행이 있다. `item`이 기본 키이고, 남은 수량 `remain`은 비어 있을 수 없는 정수다. 선반 번호 `shelf_no`는 비어 있을 수 있는 정수다. 한 행을 자바에서는 이렇게 나타낸다.

```java
record Stock(String item, int remain,
    Integer shelfNo) {}
```

조회 하나에서 달라지는 것은 SQL, 넣을 값, 행을 읽는 방법뿐이다. 앞의 둘은 값이라서 그대로 넘기면 된다. 마지막 것은 할 일이라서 인터페이스로 넘긴다.

```java
interface RowReader<T> {
  T read(ResultSet row)
    throws SQLException;
}

class MiniTemplate {
  private final DataSource source;

  MiniTemplate(DataSource source) {
    this.source = source;
  }

  <T> List<T> query(String sql,
      RowReader<T> reader,
      Object... args) {
    try (Connection con =
          source.getConnection();
        PreparedStatement st =
          con.prepareStatement(sql)) {
      for (int i = 0;
          i < args.length; i++) {
        st.setObject(i + 1, args[i]);
      }
      List<T> list =
        new ArrayList<>();
      try (ResultSet rs =
          st.executeQuery()) {
        while (rs.next()) {
          list.add(reader.read(rs));
        }
      }
      return list;
    } catch (SQLException e) {
      throw new
        IllegalStateException(e);
    }
  }
}
```

쓰는 쪽에는 달라지는 조각만 남는다.

```java
class FewStocks {
  static List<Stock> find(
      DataSource source, int limit) {
    String sql = """
      select item, remain, shelf_no
      from stock where remain < ?
      """;
    return new MiniTemplate(source)
      .query(sql,
        row -> new Stock(
          row.getString("item"),
          row.getInt("remain"),
          row.getObject("shelf_no",
            Integer.class)),
        limit);
  }
}
```

첫째 원리다. 차례를 아는 쪽이 `query`를 돌리다가, 행을 만날 때마다 넘겨받은 `read`를 부른다. 이렇게 넘겨 두고 상대가 부르게 하는 코드를 콜백이라 한다. 정해진 차례를 한곳에 두고 달라지는 조각을 콜백으로 받는 구조가 템플릿과 콜백이다.

| 조각 | 누가 정하나 | 왜 |
|:----|:----|:---|
| 연결을 빌리고 닫는 때 | 템플릿 | SQL이 달라도 같다. 조회마다 닫는 코드를 되풀이하지 않는다 |
| SQL과 값 | 쓰는 쪽 | 하려는 일이 여기에 있다 |
| `next`를 부르는 반복 | 템플릿 | 행이 몇이든 같은 모양이다 |
| 행 하나를 읽는 방법 | 쓰는 쪽 | 어느 칼럼을 어떤 객체에 담을지는 조회마다 다르다 |

콜백은 연결이 열려 있는 동안 불리고, `query`가 돌아올 때는 모두 닫혀 있다. 그래서 `read`가 `ResultSet`을 어딘가에 담아 두어도 나중에는 읽을 수 없다. 둘째 원리가 여기서 나온다.

---

## 2. `JdbcTemplate`이 맡는 일

`JdbcTemplate`은 앞의 `MiniTemplate`을 넓힌 것이다. 조회와 변경을 모두 맡고, 예외도 뜻에 맞게 바꾼다.

```java
@Repository
class StockDao {
  static final RowMapper<Stock> ROW =
    (rs, rowNum) -> new Stock(
      rs.getString("item"),
      rs.getInt("remain"),
      rs.getObject("shelf_no",
        Integer.class));
  private final JdbcTemplate jdbc;

  StockDao(JdbcTemplate jdbc) {
    this.jdbc = jdbc;
  }

  List<Stock> few(int limit) {
    return jdbc.query("""
      select item, remain, shelf_no
      from stock where remain < ?
      """, ROW, limit);
  }

  int count() {
    return jdbc.queryForObject(
      "select count(*) from stock",
      Integer.class);
  }

  boolean take(String item, int n) {
    return jdbc.update("""
      update stock
      set remain = remain - ?
      where item = ? and remain >= ?
      """, n, item, n) == 1;
  }
}
```

`take`의 `n`은 가져갈 수량이고, 1 이상인 수만 온다고 본다. `RowMapper`가 1절의 `RowReader`에 해당한다. 둘째 매개변수 `rowNum`은 몇 번째 행인지를 0부터 센 수다. 메서드는 돌려받을 것의 모양에 따라 고른다.

| 메서드 | 돌려주는 것 | 왜 |
|:----|:----|:---|
| `query(sql, RowMapper, 값...)` | 행마다 하나씩 담은 `List` | 행이 없으면 빈 목록이다 |
| `queryForObject(sql, RowMapper, 값...)` | 객체 하나 | 행이 꼭 하나라고 믿는 조회다 |
| `queryForObject(sql, 타입, 값...)` | 칸 하나의 값 | 개수나 합계처럼 행도 칼럼도 하나인 결과에 쓴다 |
| `update(sql, 값...)` | 바뀐 행의 수 | 결과의 행을 받지 않는 `insert`, `update`, `delete`에 쓴다 |
| `batchUpdate(sql, 값의 목록)` | 문장마다 바뀐 행의 수를 담은 배열. 성공했지만 수를 모른다는 표시가 들 수도 있다 | 같은 SQL에 값만 바꿔 여러 번 보낼 것을 모은다. 수를 알려 줄지는 드라이버에 달렸다 |

값은 SQL의 `?`에 차례대로 들어간다. `JdbcTemplate`은 값이 있으면 `PreparedStatement`를 쓴다. 그러나 바깥에서 받은 값을 SQL에 이어 붙이면 템플릿을 써도 SQL 주입을 막지 못한다. 템플릿이 받은 것은 이미 완성된 SQL이고, 어디까지가 바깥에서 온 값인지는 알 수 없다.

---

## 3. 행을 객체로 옮기기

조회의 결과를 읽는 콜백은 `RowMapper` 말고도 둘이 더 있다. 결과를 어디까지 맡을지가 다르다.

| 콜백 | 불리는 때 | 맞는 일 | 왜 |
|:----|:----|:----|:---|
| `RowMapper` | 행마다 | 행 하나가 객체 하나일 때 | 돌려준 객체를 템플릿이 목록에 모은다 |
| `RowCallbackHandler` | 행마다 | 읽는 대로 파일에 쓰는 일 | 돌려주는 것이 없어 목록을 만들지 않는다 |
| `ResultSetExtractor` | 한 번 | 여러 행이 객체 하나가 될 때 | `next`를 부르는 반복까지 넘겨받는다 |

앞의 둘이 불릴 때는 이미 읽을 행에 와 있다. 여기서 `next`를 또 부르면 한 행을 건너뛴다. `ResultSetExtractor`는 첫 행으로 가는 일부터 맡는다.

결과를 모두 목록에 담지 않으려면 `queryForStream`을 쓴다. 스트림을 읽는 만큼 행을 객체로 옮긴다. 드라이버가 결과를 얼마씩 가져오는지는 다른 문제다. 이때는 스트림이 연결을 쥐고 있으므로, 다 읽었더라도 쓰는 쪽이 `try`의 괄호에 적어 닫아야 한다.

주문과 주문 항목을 조인하면 주문 하나가 항목의 수만큼 여러 행으로 나온다. 이런 결과는 `ResultSetExtractor`에서 같은 주문의 행을 모아 객체 하나로 만든다.

칼럼과 이름이 맞으면 매퍼를 적지 않아도 된다. `BeanPropertyRowMapper`는 인자 없는 생성자로 객체를 만들고, 세터가 있는 속성의 이름에 칼럼을 맞춘다. `DataClassRowMapper`는 생성자의 매개변수 이름에 먼저 맞추고, 세터가 있는 나머지 속성을 채운다. 레코드에는 이쪽이 맞는다. `shelf_no`는 `shelfNo`와 맞는 것으로 본다.

```java
RowMapper<Stock> row =
  new DataClassRowMapper<>(
    Stock.class);
```

따로 설정하지 않으면 이름이나 값이 어긋날 때 다음과 같이 된다.

| 어긋난 것 | `DataClassRowMapper`와 레코드 | `BeanPropertyRowMapper` | 왜 |
|:----|:----|:----|:---|
| 결과에 없는 칼럼 | 예외를 던진다 | 그 속성을 건드리지 않는다 | 생성자는 인자가 모두 있어야 부를 수 있다 |
| 객체에 없는 칼럼 | 넘어간다 | 넘어간다 | 맞출 이름이 없다 |
| `null`을 `int`에 넣을 때 | 예외를 던진다 | 예외를 던진다 | `int`는 없음을 담지 못한다 |

이름을 잘못 적은 속성이 조용히 비는 것은 `BeanPropertyRowMapper`의 함정이다. 칼럼의 이름을 바꿔도 컴파일은 된다.

{{< callout type="warning" >}}
직접 적는 매퍼에서 `rs.getInt`는 칸이 비어 있으면 0을 돌려준다. 선반 번호가 없는 상품이 0번 선반에 있는 것이 된다. 비어 있을 수 있는 칼럼은 `rs.getObject("shelf_no", Integer.class)`로 읽으면 `null`을 받는다.
{{< /callout >}}

---

## 4. 하나를 찾을 때

기본 키로 찾으면 행은 하나이거나 없다. `queryForObject`는 꼭 하나를 약속으로 여기므로, 없는 것도 어긋난 결과로 본다.

| 결과의 행 | `queryForObject` | `query` | 왜 |
|:----|:----|:----|:---|
| 없다 | `EmptyResultDataAccessException` | 빈 목록 | 하나를 돌려주겠다고 했는데 돌려줄 것이 없다 |
| 하나 | 그 객체 | 하나가 든 목록 | 약속대로다 |
| 둘 이상 | `IncorrectResultSizeDataAccessException` | 모두 든 목록 | 어느 것을 골라야 할지 모른다 |

없는 것이 있을 수 있는 일이라면 목록으로 받아 `Optional`로 바꾼다.

```java
Optional<Stock> find(String item) {
  return jdbc.query("""
    select item, remain, shelf_no
    from stock where item = ?
    """, ROW, item)
    .stream().findFirst();
}
```

`item`이 기본 키라서 둘 이상은 나오지 않는다. 그런 보장이 없는 조건에 `findFirst`를 쓰면, 둘 이상이 나와도 첫 행만 돌려주어 잘못을 알아채지 못한다. 이럴 때는 목록을 `DataAccessUtils.optionalResult`에 건넨다. 비었으면 빈 `Optional`을 돌려주고, 둘 이상이면 예외를 던진다.

행이 없는 것과 칸이 빈 것도 다르다. `select max(remain) from stock`은 상품이 하나도 없어도 한 행을 돌려주고, 그 칸이 비어 있다. 이때 `queryForObject(sql, Integer.class)`는 예외를 던지지 않고 `null`을 돌려준다. 그것을 `int`로 받으면 `NullPointerException`이 난다. `count(*)`는 행이 없으면 0이라서 이 일이 생기지 않는다.

---

## 5. 값을 건네는 다른 방법

`?`는 자리로 맞추므로, 값이 늘면 차례를 헷갈리기 쉽다. `NamedParameterJdbcTemplate`은 `:이름`으로 적은 자리에 이름으로 값을 넣는다. 안에서는 이름을 `?`로 바꾸어 `JdbcTemplate`에 넘긴다.

```java
@Repository
class StockSearch {
  private final
    NamedParameterJdbcTemplate named;

  StockSearch(
      NamedParameterJdbcTemplate n) {
    this.named = n;
  }

  List<Stock> find(
      List<String> items) {
    if (items.isEmpty()) {
      return List.of();
    }
    return named.query("""
      select item, remain, shelf_no
      from stock
      where item in (:items)
      """,
      Map.of("items", items),
      StockDao.ROW);
  }
}
```

`?` 하나에는 값 하나만 들어간다. `in`의 괄호에 넣을 값의 수가 그때그때 다르면 `?`의 수도 달라져야 한다. 이름으로 목록을 건네면 목록의 크기만큼 `?`를 늘려 준다. 목록이 비면 괄호 안이 비어 SQL이 맞지 않을 수 있으므로 미리 거른다. `Map.of`는 `null`을 담지 못하므로, 비어 있을 수 있는 값은 `MapSqlParameterSource`에 담아 건넨다.

데이터베이스가 만들어 준 키는 바뀐 행의 수로는 알 수 없다. `orders` 테이블의 `id`를 데이터베이스가 매긴다면 `KeyHolder`에 받는다.

```java
@Repository
class OrderDao {
  private final JdbcTemplate jdbc;

  OrderDao(JdbcTemplate jdbc) {
    this.jdbc = jdbc;
  }

  long add(String item, int count) {
    String sql = """
      insert into orders (item, cnt)
      values (?, ?)
      """;
    KeyHolder key =
      new GeneratedKeyHolder();
    jdbc.update(con -> {
      PreparedStatement st =
        con.prepareStatement(sql,
          new String[] {"id"});
      st.setString(1, item);
      st.setInt(2, count);
      return st;
    }, key);
    return key.getKey().longValue();
  }
}
```

여기서 건넨 콜백은 문장을 만드는 `PreparedStatementCreator`다. 키를 돌려받겠다는 말을 문장을 만들 때 해야 하므로, 그 조각까지 쓰는 쪽이 맡는다. 콜백이 돌려준 문장은 템플릿이 실행하고 닫는다. 이 예는 드라이버가 만들어진 키를 돌려주고, 그것이 숫자 하나라고 본 것이다. 키가 오지 않으면 `getKey`는 `null`이다.

| 하려는 일 | 쓰는 것 | 왜 |
|:----|:----|:---|
| 값이 많다 | `NamedParameterJdbcTemplate` | 차례가 아니라 이름으로 맞춘다 |
| 값의 수가 달라진다 | 이름에 목록을 건넨다 | 자리의 수를 템플릿이 맞춘다 |
| 매겨진 키를 받는다 | `KeyHolder` | 바뀐 행의 수와 키를 함께 받는다 |
| `insert`를 직접 적지 않는다 | `SimpleJdbcInsert` | 테이블과 칼럼의 이름으로 문장을 만들고, 만들어진 키도 받을 수 있다 |

두 템플릿의 조회와 변경을 이어 부르는 모양으로 적는 `JdbcClient`도 있다. SQL마다 `?`와 이름 가운데 하나를 골라 값을 건넨다. 조회를 `optional()`로 마치면 행이 없을 때는 빈 `Optional`을 돌려주고, 둘 이상이면 예외를 던진다. 실행은 두 템플릿에 맡기므로 원리는 같다.

---

## 6. 실패를 뜻으로 바꾸기

셋째 원리다. 드라이버는 데이터베이스에 시킨 일이 실패하면 `SQLException`으로 알린다. 까닭을 알려 주는 것은 셋이다. 문법 오류나 제약 위반 같은 갈래를 나타내는 하위 클래스, SQL 상태라는 다섯 글자, 데이터베이스마다 다른 오류 번호다. `JdbcTemplate`은 따로 정하지 않으면 하위 클래스를 먼저 보고, 그것으로 가르지 못하면 SQL 상태를 본다. 겹치는 키를 가려낼 때처럼 오류 번호까지 볼 때도 있다. 이렇게 가른 것을 `DataAccessException`의 하위 클래스로 바꾸어 던진다.

```java
boolean register(String item) {
  try {
    jdbc.update("""
      insert into stock (item, remain)
      values (?, 0)
      """, item);
    return true;
  } catch (DuplicateKeyException e) {
    return false;
  }
}
```

이미 있는 상품이라 `DuplicateKeyException`이 나면 거짓을 돌려준다. 데이터베이스의 번호를 견주는 코드가 없다. 다만 스프링이 보는 것은 드라이버가 알려 준 것뿐이다. 제약을 어긴 것은 알아도 겹치는 키라는 것까지 가리지 못하면 상위 클래스인 `DataIntegrityViolationException`이 나고, 이 코드는 그것을 잡지 않는다. 먼저 조회해서 없으면 넣는 방법과 달리, 조회와 삽입 사이에 다른 요청이 끼어들 틈도 없다.

| 예외 | 뜻 | 부르는 쪽이 할 수 있는 일 | 왜 |
|:----|:----|:----|:---|
| `BadSqlGrammarException` | SQL이 틀렸거나 없는 테이블, 칼럼을 썼다 | 없다 | 코드를 고쳐야 한다 |
| `DataIntegrityViolationException` | 비울 수 없는 칸이나 외래 키 같은 제약을 어겼거나, 칸에 담을 수 없는 값이다 | 값이 맞지 않는다고 알린다 | 어긴 까닭이 그대로면 다시 해도 실패한다 |
| `DuplicateKeyException` | 겹치는 키를 넣었다. 바로 위의 하위 클래스다 | 이미 있다고 알린다 | 업무에서 있을 수 있는 결과다 |
| `TransientDataAccessException` | 같은 일을 다시 하면 될 수도 있는 실패다. 잠금을 얻지 못한 것이 그렇다 | 트랜잭션을 처음부터 다시 해 볼 수 있다 | 다른 트랜잭션이 끝나면 될 수 있다 |
| `CannotGetJdbcConnectionException` | 연결을 얻지 못했다 | 업무 코드에서는 없다 | SQL은 보내지도 않았다 |
| `EmptyResultDataAccessException` | 있어야 할 행이 없다 | 없다고 알린다 | 데이터베이스는 성공했다. 4절의 약속이 어긋난 것이다 |

`DataAccessException`은 검사하지 않는 예외다. 메서드마다 `throws SQLException`을 적지 않아도 되어, DAO의 인터페이스에 JDBC라는 사실이 드러나지 않는다. 처리하지 않아도 된다는 뜻이 아니라, 처리할 수 있는 층까지 올라가게 둔다는 뜻이다. 드라이버가 알린 실패라면 처음의 `SQLException`이 원인으로 함께 들어 있다.

{{< callout type="info" >}}
예외를 바꾸는 일은 `JdbcTemplate`이 스스로 한다. `@Repository`가 없어도 바뀐다. `@Repository`는 자료에 다가가는 빈이라는 표시다. 이 표시를 찾아 예외를 바꾸는 부품과 그 저장 기술의 예외를 알아보는 변환기가 등록되어 있으면, 다른 기술의 예외도 바뀐다.
{{< /callout >}}

---

## 7. 연결을 빌리는 때

`JdbcTemplate`에는 `DataSource`를 건넨다. 다음 설정은 컨테이너가 만들어 둔 것을 이름으로 찾아 쓴다.

```java
@Configuration
@ComponentScan
class DbConfig {
  @Bean(destroyMethod = "")
  DataSource dataSource() {
    return new JndiDataSourceLookup()
      .getDataSource("jdbc/shop");
  }

  @Bean
  JdbcTemplate jdbc(DataSource ds) {
    return new JdbcTemplate(ds);
  }

  @Bean
  NamedParameterJdbcTemplate named(
      JdbcTemplate jdbc) {
    return new
      NamedParameterJdbcTemplate(
        jdbc);
  }
}
```

스프링은 `@Bean`이 돌려준 객체에서 인자 없는 공개 메서드 `close`나 `shutdown`을 찾아, 스프링 컨테이너가 끝날 때 부른다. 여기서는 풀의 주인이 서버의 컨테이너이므로 `destroyMethod`를 비워 찾지 않게 한다. 애플리케이션이 풀을 직접 만든다면 비우지 않는다. 그때는 주소와 비밀번호를 속성 파일에 두고 `${jdbc.url}` 같은 자리로 읽어, 환경이 바뀌어도 코드를 고치지 않게 할 수 있다.

설정을 마친 `JdbcTemplate`은 하나를 여러 DAO가 함께 쓸 수 있다. 연결이나 문장을 필드에 담아 두지 않고, 부를 때마다 쓸 연결을 구한다. 다만 시간 제한 같은 설정은 필드에 있어, 쓰는 도중에 바꾸면 함께 쓰는 쪽이 모두 달라진다.

| 부르는 자리 | 연결 | 확정 | 왜 |
|:----|:----|:----|:---|
| 트랜잭션 밖 | 메서드마다 빌리고 돌려준다. `queryForStream`은 스트림을 닫을 때 돌려준다 | 자동 커밋이면 문장마다 된다 | 다음 호출과 묶여 있다는 것을 알 길이 없다 |
| 같은 `DataSource`로 연 스프링의 트랜잭션 안 | 트랜잭션이 쥔 연결을 쓴다 | 끝날 때 함께 확정하거나 함께 되돌린다 | 스프링이 연결을 스레드에 묶어 두고, 템플릿이 그것을 먼저 찾는다 |

그래서 `take`와 `add`를 이어서 불러도, 트랜잭션 밖에서 자동 커밋이 켜져 있으면 저마다 확정된다. 뒤의 것이 실패해도 앞의 것은 남는다. `batchUpdate`도 모아 보내는 것이지 묶는 것이 아니라서, 자동 커밋이면 일부만 남을 수 있다. 같은 `DataSource`로 연 트랜잭션 안이면 두 DAO가 `Connection`을 주고받지 않아도 같은 연결을 쓴다. 풀에 직접 `getConnection()`을 부른 코드는 묶어 둔 연결을 찾는 길을 거치지 않으므로 이 묶음에 들지 않는다.

{{< callout type="warning" >}}
트랜잭션 밖에서 `RowMapper` 안에 또 다른 조회를 넣으면, 바깥의 조회가 연결을 쥔 채로 연결을 하나 더 빌린다. 여러 요청이 한꺼번에 이렇게 하면 저마다 하나씩 쥐고 하나를 더 기다리다가 풀이 막힐 수 있다. 행마다 조회가 하나씩 늘어나는 것도 문제다. 조인으로 한 번에 읽으면 둘 다 생기지 않는다. 목록을 받은 다음에 행마다 조회하면 연결 둘을 한꺼번에 쥐지는 않지만, 조회의 수는 그대로다.
{{< /callout >}}

---

## 8. 조회 하나를 따라가기

트랜잭션 밖에서 `few(5)`를 부른다. 남은 수량이 5보다 적은 상품은 `pen`과 `cup` 둘이다.

| 때 | 하는 일 | 왜 |
|:--|:-------|:---|
| 부르기 | DAO가 SQL과 `ROW`와 5를 넘긴다 | 달라지는 조각은 이 셋이다 |
| 빌리기 | 템플릿이 묶인 연결을 찾고, 없어서 `DataSource`에서 얻는다 | 트랜잭션 밖이다 |
| 준비 | 문장을 만들고 `?`에 5를 넣는다 | SQL과 값을 따로 건넨다 |
| 읽기 | `next`가 참인 동안 `ROW`를 부른다. 두 번 불린다 | 행이 둘이다 |
| 옮기기 | `ROW`가 돌려준 `Stock`을 목록에 담는다 | 연결을 돌려주면 `ResultSet`은 읽을 수 없다 |
| 닫기 | 결과와 문장을 닫고 연결을 돌려준다 | 예외가 나도 이 차례를 지난다 |
| 돌려주기 | `Stock` 둘이 든 목록을 건넨다 | 받은 쪽은 JDBC를 모른다 |

`stock`이라는 테이블이 없으면 준비하거나 실행하다가 `SQLException`이 난다. 템플릿은 모두 닫고, 드라이버가 SQL의 잘못이라고 알렸으면 `BadSqlGrammarException`으로 바꾸어 던진다. `ROW`는 한 번도 불리지 않는다.

DAO가 적은 것은 SQL과 값과 행을 읽는 방법뿐이고(첫째 원리), `ResultSet`은 템플릿 밖으로 나가지 않았으며(둘째 원리), 실패는 드라이버가 알려 준 만큼 뜻을 가진 예외가 된다(셋째 원리).

## 핵심 정리

| 개념 | 핵심 | 왜 |
|:-----|:-----|:---|
| 템플릿과 콜백 | 차례는 템플릿에, 달라지는 조각은 콜백에 둔다 | 닫는 일을 한 번만 맞게 적는다 |
| `JdbcTemplate` | 연결과 문장과 결과를 열고 닫고, 예외를 바꾼다 | SQL과 값과 매핑만 남는다 |
| `RowMapper` | 행 하나를 객체 하나로 옮긴다 | 연결을 쥔 동안 값으로 바꾼다 |
| `ResultSetExtractor` | 결과 전체를 넘겨받는다 | 여러 행이 객체 하나가 될 때 쓴다 |
| `queryForObject` | 행이 꼭 하나여야 한다 | 없어도 둘 이상이어도 예외다 |
| 이름으로 건네는 값 | 목록을 건네면 자리의 수를 맞춰 준다 | `?` 하나에는 값 하나만 들어간다 |
| `DataAccessException` | 실패를 뜻으로 나눈, 검사하지 않는 예외 | 드라이버가 알려 준 갈래와 SQL 상태를 스프링이 대신 읽는다 |
| 연결을 빌리는 때 | 트랜잭션 밖에서는 메서드마다 빌린다 | 여러 호출을 묶는 것은 템플릿이 아니라 트랜잭션이다 |

{{< callout type="info" >}}
**용어 정리**
- **콜백**: 넘겨 두면 받은 쪽이 때맞춰 부르는 코드
- **템플릿**: 정해진 차례를 맡고, 달라지는 조각을 콜백으로 받는 객체
- **매핑**: 결과의 행과 칼럼을 객체와 그 속성에 맞추는 일
- **배치**: 여러 문장을 모아 보내는 것. 이 장에서는 같은 SQL에 값만 바꾼 것을 모은다
- **SQL 상태**: 실패의 종류를 나타내는 다섯 글자. 앞의 두 글자가 큰 갈래다
- **예외 변환**: 한 층의 예외를 위의 층이 알아들을 예외로 바꾸는 일. 처음의 예외는 원인으로 남긴다
{{< /callout >}}
