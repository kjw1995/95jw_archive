---
title: "19. 스프링 트랜잭션"
description: "여러 DAO의 일을 한 묶음으로 끝내는 방법. 업무 메서드에 두는 경계, 스레드에 묶은 연결, 예외가 정하는 확정과 되돌리기"
summary: "트랜잭션을 손으로 묶어 보기, 트랜잭션 매니저와 @Transactional, 되돌리는 규칙, 전파와 격리, 확정한 다음에 할 일"
date: 2026-03-16
weight: 19
aliases:
  - /education/java/web-programming/20-spring-transaction/
---

주문을 받으면 재고를 줄이고 주문을 적는다. 재고만 줄고 주문이 남지 않으면 물건이 사라진 셈이다. 이렇게 함께 되거나 함께 안 되어야 하는 일의 묶음이 트랜잭션이다. 데이터베이스는 연결 하나에서 한 일을 함께 확정하거나 되돌려 준다. 그래서 여러 DAO가 같은 연결을 써야 하고, 누군가는 그 앞뒤를 맡아야 한다. 이 장은 그 일을 손으로 해 본 다음 스프링에 맡긴다. 자바 예의 클래스는 `com.example` 패키지에 둔다. `package`와 `import`는 줄인다. 원리는 셋이다.

첫째, **경계는 업무 메서드에 둔다.** 어디까지가 한 묶음인지는 업무의 규칙이다.

둘째, **연결은 스레드에 묶어 두고 함께 쓴다.** 그래서 DAO가 연결을 주고받지 않아도 된다.

셋째, **메서드가 끝난 모양에 따라 확정을 요청하거나 되돌린다.** 기본은 돌아오면 확정을 요청하고, 검사하지 않는 예외가 나오면 되돌리는 것이다.

---

## 1. 손으로 묶어 보기

묶음 하나를 다루는 차례는 업무가 달라도 같다. 연결을 빌리고, 자동 커밋을 끄고, 일을 하고, 확정하거나 되돌리고, 돌려준다. 자동 커밋은 문장이 끝날 때마다 저절로 확정하는 JDBC의 기본 동작이다. 달라지는 것은 가운데의 일뿐이므로 그것만 받는다.

```java
class MiniTx {
  private final DataSource source;
  private final
    ThreadLocal<Connection> bound =
      new ThreadLocal<>();

  MiniTx(DataSource source) {
    this.source = source;
  }

  Connection current() {
    return bound.get();
  }

  void run(Runnable work) {
    try (Connection con =
        source.getConnection()) {
      con.setAutoCommit(false);
      bound.set(con);
      try {
        work.run();
        con.commit();
      } catch (SQLException
          | RuntimeException
          | Error e) {
        con.rollback();
        throw e;
      } finally {
        bound.remove();
      }
    } catch (SQLException e) {
      throw new
        IllegalStateException(e);
    }
  }
}
```

`ThreadLocal`은 스레드마다 값을 따로 두는 상자다. 연결을 여기에 넣어 두면, 같은 스레드에서 도는 DAO가 `current()`로 꺼내 쓴다. 업무 코드는 `tx.run(() -> { ... })`의 안에 재고를 줄이는 일과 주문을 적는 일을 차례로 적으면 된다. 둘째 원리다. 연결을 인자로 넘기지 않아도 두 DAO가 같은 연결을 쓴다. 되돌리다가 또 실패하는 경우와 자동 커밋을 원래대로 돌려 놓는 일은 줄였다. `run` 안에서 `run`을 또 부르지 않는다고도 본다. 이미 묶인 연결이 있을 때 어떻게 할지는 5절에서 본다.

| 하는 일 | 왜 |
|:----|:---|
| 자동 커밋을 끈다 | 켜 두면 첫 문장이 끝날 때 이미 확정된다 |
| 연결을 스레드에 묶는다 | 업무 메서드와 DAO 사이의 모든 메서드에 연결을 인자로 넘기지 않는다 |
| 일이나 확정에 실패하면 되돌리기를 시도하고 알린다 | 부르는 쪽도 실패를 알아야 한다 |
| `finally`에서 묶은 것을 푼다 | 스레드는 다음 요청에 다시 쓰인다. 남겨 두면 닫힌 연결을 꺼내게 된다 |

---

## 2. 스프링이 나누어 맡는 일

스프링은 같은 일을 몇 조각으로 나눈다. 나누어 둔 까닭은 저장 기술이 달라도 업무 코드가 그대로이게 하려는 것이다.

| 조각 | 맡는 일 | 왜 |
|:----|:----|:---|
| `PlatformTransactionManager` | 트랜잭션을 열고, 확정하고, 되돌린다 | 여는 방법은 기술마다 다르다. JDBC와 JPA는 구현이 따로 있다 |
| 스레드에 묶은 자원 | 열어 둔 연결을 `DataSource`마다 보관한다 | 앞의 `current`에 해당한다. `JdbcTemplate`이 여기에서 먼저 찾는다 |
| `TransactionTemplate` | 앞의 `run`처럼 차례를 쥐고 일을 받는다 | 메서드의 일부만 묶을 수 있다 |
| `@Transactional`과 프록시 | 메서드의 앞뒤에서 같은 일을 한다 | 업무 코드에 트랜잭션을 다루는 문장이 남지 않는다 |

DAO는 연결을 모른다. `stock`은 상품 `item`을 기본 키로 하고 남은 수량 `remain`을 담는다. `orders`는 상품과 수량 `cnt`를 담은 테이블이다. 수량은 1 이상인 수만 온다고 본다.

```java
@Repository
class StockDao {
  private final JdbcTemplate jdbc;

  StockDao(JdbcTemplate jdbc) {
    this.jdbc = jdbc;
  }

  boolean take(String item, int n) {
    return jdbc.update("""
      update stock
      set remain = remain - ?
      where item = ? and remain >= ?
      """, n, item, n) == 1;
  }
}

@Repository
class OrderDao {
  private final JdbcTemplate jdbc;

  OrderDao(JdbcTemplate jdbc) {
    this.jdbc = jdbc;
  }

  void add(String item, int n) {
    jdbc.update("""
      insert into orders (item, cnt)
      values (?, ?)
      """, item, n);
  }
}
```

`TransactionTemplate`은 트랜잭션 매니저를 건네받아 만든다. `execute`가 그 매니저에게 열고 끝내는 일을 시킨다.

```java
class TemplateOrders {
  private final TransactionTemplate tx;
  private final StockDao stocks;
  private final OrderDao orders;

  TemplateOrders(
      TransactionTemplate tx,
      StockDao stocks,
      OrderDao orders) {
    this.tx = tx;
    this.stocks = stocks;
    this.orders = orders;
  }

  boolean place(String item, int n) {
    return tx.execute(status -> {
      if (!stocks.take(item, n)) {
        return false;
      }
      orders.add(item, n);
      return true;
    });
  }
}
```

연결을 다루는 코드는 사라졌지만, 묶는다는 말은 코드에 남아 있다. 이것마저 메서드 밖으로 내보낸 것이 다음 절이다.

---

## 3. `@Transactional`이 하는 일

묶을 메서드에 표시를 붙이면, 스프링이 그 빈을 프록시로 감싼다. 프록시는 메서드를 부르기 전에 트랜잭션을 열고, 끝난 모양을 보고 확정하거나 되돌린다.

```java
@Configuration
@ComponentScan
@EnableTransactionManagement
class TxConfig {
  @Bean
  PlatformTransactionManager tx(
      DataSource source) {
    return new
      JdbcTransactionManager(source);
  }

  @Bean
  JdbcTemplate jdbc(
      DataSource source) {
    return new JdbcTemplate(source);
  }
}
```

```java
@Service
class OrderService {
  private final StockDao stocks;
  private final OrderDao orders;

  OrderService(StockDao stocks,
      OrderDao orders) {
    this.stocks = stocks;
    this.orders = orders;
  }

  @Transactional
  public boolean place(
      String item, int n) {
    if (!stocks.take(item, n)) {
      return false;
    }
    orders.add(item, n);
    return true;
  }
}
```

`DataSource` 빈은 따로 있다고 본다. 매니저와 `JdbcTemplate`에는 같은 `DataSource`를 건넨다. 다르면 매니저가 묶어 둔 연결을 `JdbcTemplate`이 찾지 못해, 다른 연결을 빌린다. DAO가 `source.getConnection()`을 직접 불러도 묶어 둔 연결을 찾는 길을 거치지 않으므로 이 묶음에 들지 않는다.

```text
┌──────────────┐
│ 부르는 쪽    │
└──────┬───────┘
       │ place("pen", 2)
       ▼
┌─ 프록시 ─────────────────────┐
│ 연결을 얻어 열고 묶는다      │
│ ┌─ OrderService ───────────┐ │
│ │ take                     │ │
│ │ add                      │ │
│ └──────────────────────────┘ │
│ 끝난 모양을 보고 끝낸다      │
└──────────────────────────────┘
```

첫째 원리다. 표시는 업무를 아는 서비스의 메서드에 붙인다. `take`와 `add`에 저마다 붙이고 `place`에는 붙이지 않으면, 바깥에 열린 트랜잭션이 없을 때 묶음이 둘이 된다. 주문을 적다가 실패해도 줄인 재고는 이미 확정되었다. 클래스에 붙이면 프록시가 가로챌 수 있는 메서드의 기본값이 되고, 메서드에 따로 붙인 것이 있으면 그쪽을 따른다. 인터페이스로 만든 프록시는 그 인터페이스에 있는 메서드만 가로챈다.

프록시가 하는 일이므로, 프록시를 지나지 않은 호출에서는 그 메서드에 붙인 표시가 아무 일도 하지 않는다. 바깥에서 이미 트랜잭션을 열었다면 그 안에서 돌고, 열린 것이 없으면 트랜잭션 없이 돈다. 뒤의 경우에 자동 커밋이 켜져 있으면 문장마다 확정된다. 어느 쪽도 오류가 나지 않아 알아채기 어렵다. 다음은 바깥에 열린 것이 없을 때다.

| 이렇게 하면 | 어떻게 되나 | 왜 |
|:----|:----|:---|
| 같은 객체의 메서드에서 `place`를 부른다 | 트랜잭션이 열리지 않는다 | `this`는 프록시가 아니다. `place`가 다른 빈에 있으면 열린다 |
| `private` 메서드에 붙인다 | 표시가 무시된다 | 프록시가 가로챌 수 없다 |
| `new`로 만든 객체를 부른다 | 트랜잭션이 열리지 않는다 | 스프링이 감싼 적이 없다 |
| 이 설정에서 `@EnableTransactionManagement`를 뺀다 | 표시가 모두 무시된다 | 표시를 읽어 감싸는 부품이 등록되지 않는다 |
| `place` 안에서 다른 스레드에 일을 시킨다 | 그 일은 묶음에 들지 않는다 | 연결은 스레드에 묶여 있다 |

---

## 4. 확정과 되돌리기를 정하는 것

셋째 원리다. 프록시는 메서드가 돌아왔는지, 어떤 예외가 나왔는지를 본다. 다음은 이 메서드가 트랜잭션을 새로 열었고, 뒤에 나올 되돌리기 표시가 없을 때의 기본이다.

| 끝난 모양 | 기본 동작 | 왜 |
|:----|:----|:---|
| 값을 돌려준다 | 확정한다 | 업무가 끝났다고 말한 것이다. `false`를 돌려주어도 그렇다 |
| `RuntimeException`이나 `Error`가 나온다 | 되돌린다 | 생각하지 못한 실패로 본다 |
| 검사하는 예외가 나온다 | 확정한다 | 메서드가 미리 알린, 업무의 다른 결과로 본다 |

마지막 줄은 뜻밖일 수 있다. 검사하는 예외가 나왔을 때도 되돌려야 하면 그렇게 적는다.

```java
class DeliveryException
    extends Exception {}

interface Carrier {
  void book(String item)
    throws DeliveryException;
}

@Service
class ShipService {
  private final StockDao stocks;
  private final Carrier carrier;

  ShipService(StockDao stocks,
      Carrier carrier) {
    this.stocks = stocks;
    this.carrier = carrier;
  }

  @Transactional(rollbackFor =
    DeliveryException.class)
  public void ship(String item)
      throws DeliveryException {
    if (!stocks.take(item, 1)) {
      throw new
        IllegalStateException();
    }
    carrier.book(item);
  }
}
```

`rollbackFor`가 없으면 배송을 잡지 못했는데도 줄어든 재고가 확정된다. 적은 예외의 하위 클래스에도 맞는다. 되돌리지 않을 예외는 `noRollbackFor`에 적는다. 서로 다른 타입을 적었는데 둘 다 맞으면, 나온 예외에 더 가까운 타입을 적은 쪽을 따른다.

예외를 던지지 않고 되돌리고 싶을 때도 있다. `TransactionTemplate`이면 받은 `status`의 `setRollbackOnly()`를 부른다. `@Transactional` 메서드 안에서는 `TransactionAspectSupport.currentTransactionStatus()`로 그 메서드의 상태를 얻어 같은 메서드를 부른다. 이것은 되돌리기로 표시해 두는 일이다. 새로 연 트랜잭션이라면 메서드는 그대로 값을 돌려주고, 끝날 때 확정하는 대신 되돌린다.

{{< callout type="warning" >}}
메서드 안에서 예외를 잡고 끝내면 바깥의 프록시는 실패를 모른다. 주문을 적다가 난 예외를 잡아 기록만 남기고 돌아오면, 줄어든 재고만 확정될 수 있다. 그 실패로 묶음 전체를 되돌려야 한다면, 되돌리는 규칙에 맞는 예외를 밖으로 보내거나 되돌리기로 표시해야 프록시가 안다.
{{< /callout >}}

---

## 5. 트랜잭션 안에서 트랜잭션을 만나면

`@Transactional`이 붙은 메서드가 다른 빈의 `@Transactional` 메서드를 부르면 경계가 겹친다. 이때 어떻게 할지가 전파다. 부르는 쪽을 바깥, 불린 쪽을 안쪽이라 하자. 안쪽 메서드에 적은 전파가 정한다. 경계가 둘이라고 데이터베이스의 트랜잭션도 둘인 것은 아니다. 함께 하면 경계는 둘이어도 실제 묶음은 하나다.

| 전파 | 이미 열려 있으면 | 열려 있지 않으면 | 왜 |
|:----|:----|:----|:---|
| `REQUIRED` | 함께 한다 | 새로 연다 | 기본이다. 혼자 불려도, 더 큰 일의 일부로 불려도 된다 |
| `REQUIRES_NEW` | 멈춰 두고 새로 연다 | 새로 연다 | 바깥이 되돌려져도 남아야 하는 일이다 |
| `NESTED` | 되돌아올 자리인 저장점을 두고 함께 한다 | 새로 연다 | 안쪽에서 한 일만 되돌릴 수 있다. 매니저와 드라이버가 저장점을 지원해야 한다 |
| `SUPPORTS` | 함께 한다 | 트랜잭션 없이 돈다 | 어느 쪽이든 되는 조회다 |
| `NOT_SUPPORTED` | 멈춰 두고 트랜잭션 없이 돈다 | 트랜잭션 없이 돈다 | 묶음에 들면 안 되는 일이다. 멈춰 둔 바깥의 연결은 그대로 쥐고 있다 |
| `MANDATORY` | 함께 한다 | 예외를 던진다 | 혼자 불리면 안 되는 일이다 |
| `NEVER` | 예외를 던진다 | 트랜잭션 없이 돈다 | 묶음 안에서 불리면 안 되는 일이다 |

앞의 셋은 실패했을 때 갈린다. 다음 표는 바깥이 이미 트랜잭션을 열었고, 저장점을 쓸 수 있는 JDBC일 때다. 실패는 4절의 규칙에 따라 되돌릴 예외가 메서드 밖으로 나온 것을 말한다.

| 견줄 것 | `REQUIRED` | `REQUIRES_NEW` | `NESTED` | 왜 |
|:----|:----|:----|:----|:---|
| 쓰는 연결 | 하나 | 둘 | 하나 | 묶음이 따로면 연결도 따로다 |
| 안쪽이 실패하고 바깥이 그 예외를 잡아 끝낸다 | 모두 되돌린다. 바깥이 확정하려 할 때 `UnexpectedRollbackException`이 난다 | 안쪽만 되돌린다 | 안쪽만 되돌린다 | 저장점도 없고 나누지도 않은 묶음은 일부만 되돌릴 수 없다 |
| 안쪽은 끝났고 바깥이 실패한다 | 모두 되돌린다 | 안쪽은 남는다 | 모두 되돌린다 | 따로 확정한 것은 되돌릴 수 없다 |

`REQUIRED`에서 예외를 잡았는데도 실패하는 까닭은 이렇다. 안쪽 메서드의 프록시가 되돌릴 예외를 보고 이 묶음을 되돌리기로 표시한다. 바깥이 예외를 잡고 돌아와도 표시는 남는다. 바깥은 확정된 줄 알 터이므로, 매니저가 되돌린 다음 예외로 알린다.

주문이 실패해도 시도했다는 기록을 남기려면 묶음을 나눈다. `attempts`는 시도한 상품을 적는 테이블이다.

```java
@Service
class AttemptLog {
  private final JdbcTemplate jdbc;

  AttemptLog(JdbcTemplate jdbc) {
    this.jdbc = jdbc;
  }

  @Transactional(propagation =
    Propagation.REQUIRES_NEW)
  public void write(String item) {
    jdbc.update("""
      insert into attempts (item)
      values (?)
      """, item);
  }
}
```

```text
┌─ 바깥 (연결 1) ──────────────┐
│ take                         │
│ ┌─ 안쪽 (연결 2) ──────────┐ │
│ │ write 하고 확정          │ │
│ └──────────────────────────┘ │
│ add 하고 확정하거나 되돌린다 │
└──────────────────────────────┘
```

{{< callout type="warning" >}}
`REQUIRES_NEW`는 바깥의 연결을 쥔 채로 하나를 더 빌린다. 여러 요청이 저마다 하나씩 쥐고 하나를 더 기다리면 풀이 막힌다. 바깥이 고친 행을 안쪽이 고치려 해도 막힐 수 있다. 안쪽이 잠금을 기다리는 데이터베이스라면, 안쪽은 바깥이 끝나기를 기다리고 바깥은 안쪽이 돌아오기를 기다린다.
{{< /callout >}}

---

## 6. 함께 도는 트랜잭션과 격리

묶었다고 해서 혼자 도는 것은 아니다. 같은 때에 도는 다른 트랜잭션의 변경이 어디까지 보이는지를 격리 수준이 정한다. 이름이 붙은 현상이 셋 있다.

| 현상 | 뜻 | 왜 |
|:----|:----|:---|
| 더티 읽기 | 다른 트랜잭션이 고치고 확정하지 않은 값을 읽는다 | 되돌려지면 없던 값을 읽은 것이 된다 |
| 반복되지 않는 읽기 | 같은 행을 다시 읽었더니 값이 다르거나 행이 없다 | 그 사이에 다른 트랜잭션이 고치거나 지우고 확정했다 |
| 유령 읽기 | 같은 조건으로 다시 찾았더니 맞는 행의 모임이 달라졌다 | 그 사이에 다른 트랜잭션이 조건에 맞는 행을 넣는 것과 같은 변경을 하고 확정했다 |

SQL 표준은 수준마다 막아야 할 것을 정한다. 데이터베이스가 그보다 더 막는 것은 괜찮다.

| 수준 | 더티 읽기 | 반복되지 않는 읽기 | 유령 읽기 | 왜 |
|:----|:----|:----|:----|:---|
| `READ_UNCOMMITTED` | 생길 수 있다 | 생길 수 있다 | 생길 수 있다 | 세 현상을 모두 허용한다 |
| `READ_COMMITTED` | 막는다 | 생길 수 있다 | 생길 수 있다 | 다른 트랜잭션의 변경은 확정한 것만 읽는다 |
| `REPEATABLE_READ` | 막는다 | 막는다 | 생길 수 있다 | 읽은 행은 다시 읽어도 같다 |
| `SERIALIZABLE` | 막는다 | 막는다 | 막는다 | 하나씩 차례로 돈 것과 같은 결과여야 한다 |

`@Transactional(isolation = ...)`으로 고른다. 적지 않으면 `DEFAULT`이고, 데이터베이스가 정한 수준을 쓴다. 수준을 지키려고 데이터베이스는 한쪽을 기다리게 하거나, 겹친 것을 알아채고 한쪽을 실패시킬 수 있다. 실패한 쪽이 앞에서 읽은 값은 더는 맞지 않을 수 있으므로, 다시 하려면 트랜잭션을 처음부터 한다.

재고를 읽고, 자바에서 빼고, 그 값을 적는 코드는 `READ_COMMITTED`에서 다른 요청이 뺀 것을 덮어쓸 수 있다. 이것을 갱신 유실이라 한다. 2절의 `take`는 빼는 일과 견주는 일을 SQL 하나에 담아 이 틈을 없앴다.

트랜잭션에 붙이는 속성은 둘이 더 있다.

| 속성 | 하는 일 | 왜 |
|:----|:----|:---|
| `readOnly = true` | 읽기만 한다고 드라이버와 도구에 알린다 | 받은 쪽이 준비를 줄일 수 있다. 막아 준다는 약속은 아니라서, 고치는 문장이 그대로 돌 수도 있다 |
| `timeout` | 초로 적은 시간이 지난 다음 SQL을 보내면 예외가 난다. 도는 SQL에도 남은 시간만큼 제한을 건다 | `JdbcTemplate`이 문장을 보낼 때 남은 시간을 본다. SQL 없이 오래 도는 자바 코드를 끊지는 못한다 |

격리와 이 둘은 트랜잭션을 새로 열 때 정해진다. 이미 열린 것과 함께 하는 메서드에 적은 값은 기본 설정에서 조용히 무시된다.

---

## 7. 되돌릴 수 없는 일

되돌리기는 데이터베이스가 해 주는 일이다. 메일을 보내거나 다른 서버에 결제를 시킨 것은 되돌려지지 않는다. `REQUIRES_NEW`로 나누어도 그렇다. 확정은 메서드가 돌아온 다음에 하는 일이고, 확정할 때 살피는 제약에 걸려 실패할 수도 있다. 트랜잭션 안에서 메일을 보낸 다음 주문이 되돌려지면, 없는 주문의 메일이 간다. 느린 서버를 부르는 동안 연결도 쥐고 있다.

확정한 다음에 할 일은 이벤트로 넘긴다. 서비스는 주문을 적었다는 사실만 알린다. 바깥에 열린 트랜잭션이 없다면 2절처럼 `TransactionTemplate`으로 데이터베이스의 일만 묶고, `execute`가 `true`를 돌려준 다음에 메일을 보내도 된다. 바깥에 열린 것이 있으면 `execute`가 돌아와도 확정된 것이 아니므로 이 방법은 맞지 않는다.

```java
record OrderPlaced(String item) {}

interface Mailer {
  void send(String text);
}

@Component
class OrderMail {
  private final Mailer mailer;

  OrderMail(Mailer mailer) {
    this.mailer = mailer;
  }

  @TransactionalEventListener
  void on(OrderPlaced event) {
    mailer.send(event.item());
  }
}
```

`place`에서 주문을 적은 다음, `true`를 돌려주기 전에 `ApplicationEventPublisher`의 `publishEvent(new OrderPlaced(item))`을 부른다. 재고가 모자라 `false`를 돌려줄 때도 트랜잭션은 확정되므로, 주문을 적기 전에 알리면 안 된다. `on`에 붙인 표시를 보고 스프링은 확정한 다음에 `on`을 부른다. 되돌려지면 부르지 않는다. 트랜잭션 밖에서 알린 이벤트로도, 따로 정하지 않으면 `on`을 부르지 않는다.

| 하는 때 | 주문이 되돌려지면 | 메일에 실패하면 | 왜 |
|:----|:----|:----|:---|
| 트랜잭션 안 | 없는 주문의 메일이 간다 | 되돌릴 예외가 메서드 밖으로 나오면 주문도 되돌려진다 | 둘의 끝이 서로 묶이지 않는다 |
| 확정한 다음 | 메일이 가지 않는다 | 주문은 남고 메일만 빠진다 | 확정한 것은 되돌릴 수 없다 |

어느 쪽도 둘을 하나로 묶지는 못한다. 확정한 다음 서버가 꺼지면 메일은 나가지 않는다. 꼭 나가야 한다면 보낼 것을 주문과 같은 트랜잭션에서 테이블에 적어 두고, 따로 도는 일이 그것을 읽어 보낸다. 그러면 적는 일은 주문과 함께 되거나 함께 안 된다. 대신 보냈다고 적기 전에 꺼지면 같은 메일이 두 번 갈 수 있다.

{{< callout type="info" >}}
이 예의 `on`은 같은 스레드에서, 연결을 돌려주기 전에 돈다. 그래서 메일이 느리면 요청도 느려지고 연결도 그만큼 쥔다. `on`에서 난 예외는 기록만 남고 `place`를 부른 쪽에 가지 않는다. 이미 끝난 트랜잭션이므로, 여기서 데이터를 고치려면 `REQUIRES_NEW`로 새로 연다.
{{< /callout >}}

---

## 8. 주문 하나를 따라가기

`pen`이 5개 남아 있고, 컨트롤러가 `place("pen", 2)`를 부른다.

| 때 | 하는 일 | 왜 |
|:--|:-------|:---|
| 부르기 | 컨트롤러가 받은 빈은 프록시다 | `@Transactional`이 붙은 빈을 감쌌다 |
| 열기 | 매니저가 연결을 얻어 자동 커밋을 끄고 스레드에 묶는다 | 열려 있는 트랜잭션이 없다 |
| 재고 | `take`가 묶인 연결로 5를 3으로 줄인다 | `JdbcTemplate`은 묶인 연결을 먼저 찾는다 |
| 기록 | `add`가 같은 연결로 주문을 적는다 | 같은 트랜잭션에서 같은 `DataSource`에 묶인 연결을 찾는다 |
| 돌아오기 | `place`가 프록시에 `true`를 돌려준다 | 예외가 없다 |
| 끝내기 | 매니저가 확정한다 | 되돌리기로 표시한 것이 없다 |
| 풀기 | 연결을 스레드에서 풀어 풀에 돌려준다 | 다음 요청이 쓴다 |
| 답하기 | 프록시가 컨트롤러에 `true`를 건넨다 | 확정까지 끝났다. 확정에 실패했다면 `true` 대신 예외를 받는다 |

`add`에서 `DataAccessException`이 났다면 `place`를 지나 프록시까지 올라간다. 검사하지 않는 예외이므로 되돌리고, 재고는 5로 돌아간다. 컨트롤러는 같은 예외를 받는다.

`place`에는 업무만 있고 묶음의 범위는 메서드의 모양 그대로이며(첫째 원리), 두 DAO는 연결을 받지 않고도 같은 연결을 썼고(둘째 원리), 확정과 되돌리기는 예외가 나왔는지로 갈렸다(셋째 원리).

## 핵심 정리

| 개념 | 핵심 | 왜 |
|:-----|:-----|:---|
| 트랜잭션 | 함께 확정하거나 함께 되돌리는 묶음 | 절반만 남는 일을 없앤다 |
| 경계 | 업무를 아는 서비스의 메서드에 둔다 | 바깥의 경계 없이 DAO마다 열면 묶음이 나뉜다 |
| 트랜잭션 매니저 | 열고 확정하고 되돌리는 일을 맡는다 | 기술이 달라도 업무 코드는 그대로다 |
| `@Transactional` | 프록시가 메서드의 앞뒤에서 열고 끝낸다 | 프록시를 지나지 않은 호출에서는 표시가 아무 일도 하지 않는다 |
| 되돌리는 규칙 | 기본은 `RuntimeException`과 `Error`다 | 검사하는 예외는 `rollbackFor`에 적어야 되돌린다 |
| 전파 | 이미 열린 트랜잭션이 있는지에 따라 경계를 정하는 규칙 | 함께 확정하고 되돌리는 범위가 달라진다 |
| 격리 수준 | 다른 트랜잭션의 변경이 보이는 정도 | 막아 주는 현상이 수준마다 다르다 |
| 확정한 다음의 일 | 되돌릴 수 없는 일은 확정한 다음에 한다 | 확정하기 전에 보내면, 주문이 되돌려져도 메일은 이미 나갔다 |

{{< callout type="info" >}}
**용어 정리**
- **트랜잭션**: 함께 이루어지거나 함께 취소되어야 하는 일의 묶음
- **경계**: 트랜잭션이 열리고 끝나는 자리
- **선언적 트랜잭션**: 여닫는 코드를 적지 않고, 표시로 경계를 정하는 방법
- **전파**: 메서드를 부를 때 열린 트랜잭션이 있는지에 따라, 함께 할지 새로 열지 없이 돌지를 정하는 규칙
- **저장점**: 트랜잭션 안에 표시해 둔, 되돌아올 자리. `NESTED`가 쓴다
- **격리 수준**: 겹쳐 도는 트랜잭션이 서로의 변경을 어디까지 보는지 정한 단계
- **갱신 유실**: 겹쳐 돈 둘 가운데 한쪽의 변경이 덮여 사라지는 것
{{< /callout >}}
