---
title: "Chapter 07. 엔티티 매핑"
description: "필드 접근에서 엔티티의 인스턴스 필드는 빼겠다고 적지 않으면 저장 대상이고 적지 않은 이름과 저장 형식은 기본값으로 정해진다는 것, 기본 키의 값을 만드는 방법에 따라 행을 넣기 전에 값을 얻기도 하고 행을 넣어야 값을 얻기도 한다는 것, 매핑을 적는다고 테이블이 만들어지거나 바뀌지 않는다는 것을 바탕으로 엔티티 클래스의 조건, 필드와 컬럼의 매핑, enum을 저장하는 형식, 기본 키를 만드는 전략, 스키마 생성을 정리한다"
summary: "매핑의 기본값, 엔티티 클래스의 조건, 필드와 컬럼, 기본 키를 만드는 전략, 스키마 생성"
date: 2025-12-19
weight: 7
---

엔티티 클래스에 `@Entity`와 `@Id`만 붙여도 객체가 테이블에 저장된다. 테이블의 이름도, 컬럼의 이름도, 어느 필드를 저장할지도 적지 않았는데 그렇다. 이 장의 예에서는 이런 일이 일어난다. 애노테이션을 붙이지 않은 enum 필드가 상수의 이름이 아니라 숫자로 저장된다. `persist`를 부른 자리에서 INSERT가 나가는 엔티티가 있고 커밋할 때 나가는 엔티티가 있다. 길이를 10으로 적은 필드에 그보다 긴 값이 그대로 저장된다. 세 일을 이해하려면 매핑에 적은 것과 적지 않아 기본값으로 정해진 것, 구현체가 정하는 것, 테이블에 실제로 있는 것을 나누어 보아야 한다. 매핑은 클래스와 테이블이 어떻게 대응하는지를 적은 정보다. JPA는 객체와 테이블 사이의 매핑을 적어 두면 그에 따라 객체를 테이블에 저장하고 꺼내 주는 자바의 표준이고, 명세대로 일하는 라이브러리를 구현체라 한다. 이 장은 매핑에 적는 것과 적지 않았을 때 정해지는 것, 기본 키의 값을 만드는 방법, 매핑에서 테이블을 만드는 일을 다룬다. 다른 엔티티를 가리키는 필드의 매핑은 다루지 않는다. 자바 예는 `import`와 접근 제어자를 줄였다. 원리는 셋이다.

첫째, **필드 접근에서 엔티티의 인스턴스 필드는 빼겠다고 적지 않으면 저장 대상이고, 적지 않은 이름과 저장 형식은 기본값으로 정해진다.** 필드 접근은 구현체가 엔티티의 필드를 바로 읽고 쓰는 방식이고, 이 장의 예가 그 방식이다. `@Table`, `@Column`, `@Enumerated`는 없던 매핑을 만드는 것이 아니라 정해져 있던 기본값을 바꾼다. 기본값이 없어 적어야 하는 것은 따로 있고, 기본 키가 그렇다.

둘째, **기본 키의 값은 코드가 넣을 수도 있고 만들어 받을 수도 있다. 값을 만드는 방법에 따라, 행을 넣기 전에 값을 얻기도 하고 행을 넣어야 값을 얻기도 한다.** 이 차이에 따라 등록의 SQL이 나가는 때도 달라질 수 있다.

셋째, **매핑을 적는다고 테이블이 만들어지거나 바뀌지 않는다. 컬럼의 길이와 제약은 매핑에서 테이블을 만들 때 쓰는 정보다.** 테이블을 그렇게 만들지 않았다면 매핑에 적은 것과 테이블에 있는 것이 다를 수 있다.

---

## 1. 매핑이 정하는 것

```text
┌─────────── 매핑이 잇는 것 ───────────┐
│ 클래스 Member    ◀─▶  테이블 MEMBER  │
│ 필드 name        ◀─▶  컬럼 NAME      │
│ @Id 필드 id      ◀─▶  기본 키 ID     │
│ 객체 하나        ◀─▶  행 하나        │
└──────────────────────────────────────┘
```

**매핑**은 클래스와 테이블이 어떻게 대응하는지를 적은 정보다. 클래스는 테이블에, 필드는 컬럼에, 객체 하나는 행 하나에 대응한다. 행을 구별하는 기본 키에는 `@Id`로 지정한 필드가 대응한다. **엔티티**는 JPA가 테이블의 행으로 저장하도록 지정한 클래스, 또는 그 객체다. 매핑은 엔티티 클래스에 애노테이션으로 적는다. XML 파일에 적을 수도 있는데 이 장은 애노테이션만 쓴다. 구현체는 매핑을 읽어 SQL을 만든다.

이 장의 예는 회원 테이블 하나와 그 엔티티에서 시작한다. 테이블은 DDL을 직접 적어 만든 것이다.

```sql
CREATE TABLE MEMBER (
  ID BIGINT PRIMARY KEY,
  LOGIN_ID VARCHAR(100),
  NAME VARCHAR(100),
  GRADE INT
);
```

```java
enum Grade {
  BASIC, VIP
}
```

```java
@Entity
class Member {
  @Id
  private Long id;
  @Column(name = "LOGIN_ID",
      length = 10, updatable = false)
  private String loginId;
  private String name;
  private Grade grade;
  @Transient
  private String memo;

  protected Member() {
  }

  Member(Long id, String loginId,
      String name, Grade grade) {
    this.id = id;
    this.loginId = loginId;
    this.name = name;
    this.grade = grade;
  }

  String getLoginId() {
    return loginId;
  }

  void setLoginId(String loginId) {
    this.loginId = loginId;
  }

  String getMemo() {
    return memo;
  }

  void setMemo(String memo) {
    this.memo = memo;
  }
}
```

`Grade`는 회원의 등급이다. `loginId`는 로그인할 때 쓰는 아이디이고, `memo`는 저장하지 않고 일하는 동안에만 쓰는 값이다.

엔티티를 저장하고 찾는 창구가 **엔티티 매니저**이고, 엔티티 매니저는 **엔티티 매니저 팩토리**에서 만든다. 엔티티 매니저가 맡아 둔 엔티티 객체의 모음을 **영속성 컨텍스트**라 한다. 등록과 수정과 삭제를 데이터베이스에 보내는 일을 **플러시**라 한다. 플러시는 커밋할 때와 `flush()`를 부를 때 일어나고, 구현체는 그 밖의 때에도 변경을 보낼 수 있다. 이 장의 예는 애플리케이션이 엔티티 매니저를 직접 만들고, 엔티티 매니저에서 얻은 `EntityTransaction`으로 트랜잭션도 직접 시작하고 끝내는 방식이다. 이 장의 조각에서 `emf`는 엔티티 매니저 팩토리다. `em`과 `tx`를 선언 없이 쓰는 조각에서 `em`은 `emf.createEntityManager()`로 새로 만든 엔티티 매니저이고, `tx`는 `em.getTransaction()`으로 얻은 `EntityTransaction`이다. 그런 조각은 `tx.begin()`을 불러 둔 데서 시작한다. 조각이 예외 없이 끝났는데 트랜잭션이 진행 중이면 조각 뒤에 커밋한다고 본다. 조각마다 테이블과 시퀀스를 새로 만들고, 새 엔티티 매니저 팩토리와 새 엔티티 매니저로 시작한다.

`// SQL:` 주석은 바로 위 문장을 실행하는 동안 데이터베이스로 나가는 SQL의 종류와 테이블을 적은 것이고, `없음`은 나가는 SQL이 없다는 뜻이다. 이 주석은 한 구현체가 보내는 SQL을 적은 것이다. SQL의 수와 모양, 나가는 때와 순서는 구현체에 따라 다를 수 있다. 트랜잭션을 커밋하거나 롤백하는 일 자체는 이 주석에 적지 않는다.

```java
Member kim = new Member(
    1L, "kim", "김", Grade.VIP);
em.persist(kim);
// SQL: 없음
tx.commit();
// SQL: INSERT MEMBER
```

클래스에 SQL은 없다. 구현체가 매핑을 읽어 `MEMBER` 테이블에 행을 넣는 INSERT를 만든다. 예의 매핑에서 정해진 것을 적은 것과 적지 않은 것으로 나누면 이렇다.

| 정해진 것 | 예에서 | 적었는가 | 왜 |
|:----|:----|:----|:---|
| 저장할 클래스 | `Member` | `@Entity`를 적었다 | JPA는 엔티티로 지정한 클래스만 맡는다 |
| 테이블 | `MEMBER` | 적지 않았다 | 테이블 이름의 기본값은 엔티티의 이름이다 |
| 기본 키 | `id` 필드, `ID` 컬럼 | `@Id`를 적었다 | 기본 키에는 기본값이 없다 |
| 저장하는 필드 | `id`, `loginId`, `name`, `grade` | 적지 않았다 | 필드 접근에서 엔티티의 인스턴스 필드는 빼겠다고 적지 않으면 저장 대상이다 |
| 저장하지 않는 필드 | `memo` | `@Transient`를 적었다 | 저장 대상에서 빼는 표시다 |
| 컬럼의 이름 | `ID`, `NAME`, `GRADE` | 적지 않았다 | 컬럼 이름의 기본값은 필드의 이름이다 |
| 컬럼의 이름 | `LOGIN_ID` | `@Column(name = ...)`을 적었다 | 필드의 이름 `loginId`와 컬럼의 이름이 다르다 |
| `grade`를 저장하는 형식 | 상수의 순서 번호 | 적지 않았다 | enum을 저장하는 형식의 기본값이다 |

저장되는 필드와 테이블의 이름, `id`와 `name`과 `grade`의 컬럼 이름, enum을 저장하는 형식은 적지 않았는데 정해져 있다. 첫째 원리다. `@Column`에 함께 적은 `length`와 `updatable`은 5절에서 다룬다.

---

## 2. 엔티티 클래스

### 엔티티의 이름과 테이블의 이름

`@Entity`는 이 클래스가 엔티티라는 표시다. 엔티티에는 이름이 있다. 엔티티의 이름은 쿼리에서 엔티티를 가리키는 이름이고, 테이블의 이름과는 다른 것이다. 다만 한쪽이 다른 쪽의 기본값이어서, 아무것도 적지 않으면 클래스의 이름이 엔티티의 이름이 되고 그것이 테이블의 이름이 된다.

| 이름 | 기본값 | 바꾸는 곳 | 왜 |
|:----|:----|:----|:---|
| 엔티티의 이름 | 패키지를 뺀 클래스의 이름 | `@Entity(name = ...)` | 쿼리에서 엔티티를 가리키는 이름이다 |
| 테이블의 이름 | 엔티티의 이름 | `@Table(name = ...)` | SQL에 쓰는 이름이다 |
| 컬럼의 이름 | 필드의 이름 | `@Column(name = ...)` | SQL에 쓰는 이름이다 |

따로 지정하지 않으면 매핑의 이름은 따옴표로 감싸지 않은 이름으로 데이터베이스에 간다. 적은 이름도 기본값으로 정해진 이름도 그렇다. SQL 표준에서 따옴표로 감싸지 않은 이름은 대문자와 소문자를 가리지 않는다. 그래서 이 규칙을 따르는 데이터베이스에서 `Member`와 `MEMBER`, `name`과 `NAME`은 같은 이름이다. 낱말을 잇는 방식까지 맞추어 주지는 않는다. 필드 `loginId`의 컬럼 이름 기본값은 `loginId`이고, 밑줄이 든 `LOGIN_ID`와는 다른 이름이다. 예가 `@Column(name = "LOGIN_ID")`를 적은 까닭이다. 엔티티와 테이블과 컬럼의 이름은 적지 않으면 기본값으로 정해지고, 애노테이션은 그 기본값을 바꾼다. 첫째 원리다.

### 엔티티 클래스의 조건

| 조건 | 왜 |
|:----|:---|
| 인자 없는 생성자가 있어야 한다. `public`이나 `protected`여야 한다 | 구현체는 행을 읽을 때 엔티티의 객체를 만들어야 한다. 예의 구현체는 이 생성자로 객체를 만들고 값을 채운다 |
| 클래스가 `final`이어서는 안 된다. 메서드와 저장하는 필드도 `final`이어서는 안 된다 | 구현체는 엔티티 클래스를 물려받은 클래스를 만들어 쓸 수 있다. 저장하는 필드에는 구현체가 값을 넣는다 |
| 기본 키가 있어야 한다 | 엔티티는 종류와 기본 키의 값으로 구별한다 |

표의 조건은 명세가 정한 것이다. "왜"는 구현체가 엔티티의 객체를 만들고 값을 읽고 쓰는 일에 비추어 그 조건을 풀이한 것이다. 그 밖에 엔티티 클래스는 다른 클래스 안에 든 클래스가 아니어야 하고, enum이나 인터페이스는 엔티티로 지정할 수 없다. 예의 `Member`가 인자 없는 생성자를 `protected`로 둔 것은 첫 조건 때문이다. 애플리케이션 코드는 값을 받는 생성자를 쓴다.

### 접근 방식

구현체가 엔티티의 값을 읽고 쓰는 길은 둘이다. 필드를 바로 읽고 쓰는 **필드 접근**과 게터와 세터를 부르는 **프로퍼티 접근**이다. 어느 쪽인지는 매핑 애노테이션을 붙인 자리로 정해진다. 필드에 붙이면 필드 접근이고 게터에 붙이면 프로퍼티 접근이다. 따로 지정하지 않고 두 자리에 섞어 붙였을 때의 동작은 명세가 정하지 않는다.

이 장의 예는 `@Id`를 비롯한 매핑 애노테이션을 필드에 붙였으므로 필드 접근이다. 게터와 세터는 구현체가 아니라 애플리케이션 코드가 쓴다. 어느 방식에서나 엔티티의 인스턴스 필드는 `public`으로 두지 않는다. 프로퍼티 접근에서는 저장 대상이 필드가 아니라 게터와 세터로 드러나는 프로퍼티이고, 그 게터와 세터는 `public`이나 `protected`여야 한다. 프로퍼티를 저장 대상에서 빼려면 게터에 `@Transient`를 붙인다.

---

## 3. 필드와 컬럼

### 저장되는 필드

```java
Member kim = new Member(
    1L, "kim", "김", Grade.VIP);
kim.setMemo("전화로 가입");
em.persist(kim);
tx.commit();
// SQL: INSERT MEMBER
em.clear();
Member again =
    em.find(Member.class, 1L);
// SQL: SELECT MEMBER
// again.getMemo()는 null
```

`name`과 `grade`에는 애노테이션이 없다. 그래도 저장된다. 필드 접근에서 엔티티의 인스턴스 필드는 빼겠다고 적지 않으면 모두 저장 대상이다. 첫째 원리다. 빼는 표시가 `@Transient`다. `memo`는 INSERT에 들어가지 않는다. `clear()`는 영속성 컨텍스트를 비우는 메서드다. 비우지 않으면 `find`는 앞에서 등록한 그 객체를 돌려준다. 비운 뒤에 데이터베이스에서 다시 읽은 객체의 `memo`는 `null`이다. 자바의 `transient`를 붙인 필드도 저장 대상이 아니다. 객체마다 있는 필드가 아닌 `static` 필드도 그렇다.

기본 매핑으로 컬럼 하나에 저장할 수 있는 타입은 명세가 정해 두었다. 기본형과 그 래퍼, `String`, `BigDecimal`과 `BigInteger`, `UUID`, `java.time`의 `LocalDate`와 `LocalTime`과 `LocalDateTime`과 `OffsetTime`과 `OffsetDateTime`, `byte[]`와 `char[]`, enum, `Serializable`을 구현한 타입이 여기에 든다. 이런 타입의 필드에 매핑 애노테이션을 적지 않으면 `@Basic`을 붙인 것처럼 매핑한다. `@Basic`은 필드 하나의 값을 컬럼 하나에 저장하는 매핑이다. 저장하는 방법이 정해지지 않은 타입의 필드를 애노테이션 없이 두면 잘못된 매핑이다. 자바의 타입이 데이터베이스의 어느 타입에 대응하는지는 명세가 정하지 않는다. 데이터베이스마다 가진 타입이 다르기 때문이다.

`java.util.Date`와 `java.util.Calendar`도 이 타입에 든다. 다만 이 둘은 타입만으로는 날짜를 담는지 시간을 담는지 둘 다를 담는지 알 수 없어, `@Temporal`로 그것을 적어야 한다. 기본값이 없어 적어야 하는 것이다.

`@Lob`은 값을 큰 객체를 담는 컬럼에 저장한다는 표시다. 문자열과 문자 계열 타입은 문자를 담는 큰 객체(`CLOB`)로, 그 밖의 타입은 기본으로 바이트를 담는 큰 객체(`BLOB`)로 매핑한다.

컬럼의 NULL은 필드의 `null`에 대응한다. `int` 같은 기본형 필드는 `null`을 담지 못한다. NULL이 들어갈 수 있는 컬럼에 대응하는 필드는 `Integer` 같은 래퍼 타입이어야 그 값을 담는다. 예의 구현체는 NULL인 컬럼을 기본형 필드로 읽을 때 예외를 던진다.

### enum을 저장하는 형식

```java
Member kim = new Member(
    1L, "kim", "김", Grade.VIP);
em.persist(kim);
em.flush();
// SQL: INSERT MEMBER
Object stored = em
    .createNativeQuery(
        "SELECT GRADE FROM MEMBER")
    .getSingleResult();
// SQL: SELECT MEMBER
// stored는 1
```

`createNativeQuery`는 직접 적은 SQL을 실행할 쿼리 객체를 만든다. `getSingleResult()`를 부르면 그 SQL을 실행하고 결과 하나를 돌려준다. 여기서는 엔티티의 enum으로 바꾸기 전의, 컬럼에 든 값을 보려고 쓴다. `grade` 필드에는 애노테이션이 없다. 그래도 저장되고, 저장된 값은 `VIP`라는 이름이 아니라 1이다. `Grade`에서 `VIP`는 둘째 상수이고 순서 번호는 0부터 센다. enum을 저장하는 형식의 기본값이 순서 번호다. 적지 않았다고 정해지지 않은 것이 아니다. 첫째 원리다. 형식은 `@Enumerated`로 바꾼다.

| 형식 | 저장하는 값 | 상수를 고칠 때 | 왜 |
|:----|:----|:----|:---|
| `EnumType.ORDINAL` (기본값) | 상수의 순서 번호 | 순서를 바꾸거나 있던 상수의 앞에 상수를 넣으면 자리가 달라진 상수의 번호가 달라진다. 달라지기 전의 번호로 저장해 둔 값은 다른 상수로 읽힐 수 있다. 이름을 바꾸는 것은 저장해 둔 값과 관계없다 | 저장된 것은 번호이고, 번호의 뜻은 enum에 상수를 적은 순서가 정한다 |
| `EnumType.STRING` | 상수의 이름 | 이름을 바꾸면 저장해 둔 이름과 맞지 않는다. 순서를 바꾸거나 상수를 넣는 것은 저장해 둔 값과 관계없다 | 저장된 것은 이름이다 |

{{< callout type="warning" >}}
순서 번호로 저장한 enum에서 상수의 순서를 바꾸거나 있던 상수의 앞에 상수를 넣으면, 자리가 달라진 상수의 번호가 달라져 저장해 둔 번호가 다른 상수로 읽힐 수 있다. 예에서 `BASIC`과 `VIP` 사이에 상수를 하나 넣으면, 1로 저장해 둔 `VIP` 회원이 새 상수의 회원으로 읽힌다. 이때 예외는 나지 않고 값의 뜻이 바뀐다. 이름으로 저장하려면 `@Enumerated(EnumType.STRING)`을 적는다.
{{< /callout >}}

---

## 4. 기본 키

### 기본 키의 조건

엔티티에는 기본 키가 있어야 한다. 영속성 컨텍스트는 같은 엔티티인지를 종류와 기본 키의 값으로 가리고, 데이터베이스는 행을 기본 키로 구별한다. 기본 키가 필드 하나이면 `@Id`로 지정한다. 필드 여럿으로 이루어진 기본 키는 이 장에서 다루지 않는다. 명세가 기본 키의 타입으로 드는 것은 기본형과 그 래퍼, `String`, `UUID`, `BigDecimal`, `BigInteger`, `java.util.Date`, `java.sql.Date`다. `float`과 `double`처럼 근삿값을 담는 타입은 기본 키로 쓰지 말라고 적는다. 엔티티에 한 번 정한 기본 키의 값을 바꾸어서는 안 된다.

기본 키로 삼는 값은 둘로 나눌 수 있다. 로그인 아이디나 이메일 주소처럼 업무에서 뜻을 가진 값을 **자연 키**라 하고, 뜻 없이 구별만 하려고 만든 값을 **대리 키**라 한다. 뜻을 가진 값은 업무의 규칙이 달라지면 바꾸어야 할 수 있다. 그런데 저장한 엔티티의 기본 키 값은 바꾸어서는 안 된다. 업무의 뜻을 담지 않은 대리 키는 그런 변경의 영향을 받지 않는다. 예의 `Member`가 `loginId`를 기본 키로 삼지 않고 `id`를 따로 둔 까닭이다.

기본 키의 값을 정하는 길은 둘이다. 코드가 값을 넣는 길과, 만든 값을 받는 길이다. `@Id`만 적으면 앞의 것이다. 1절의 `Member`가 그렇다. 이 길에서는 `persist`를 부르기 전에 값이 들어 있어야 한다. 예의 구현체는 기본 키가 `null`인 객체를 `persist`에 넘기면 예외를 던진다. 만든 값을 받으려면 `@GeneratedValue`를 함께 적고, 값을 만드는 방법을 `strategy`로 고른다.

### 데이터베이스가 행을 넣을 때 만드는 값

```sql
CREATE TABLE NOTE (
  ID BIGINT GENERATED BY DEFAULT
    AS IDENTITY PRIMARY KEY,
  TITLE VARCHAR(100)
);
```

```java
@Entity
class Note {
  @Id
  @GeneratedValue(strategy =
      GenerationType.IDENTITY)
  private Long id;
  private String title;

  protected Note() {
  }

  Note(String title) {
    this.title = title;
  }

  Long getId() {
    return id;
  }
}
```

```java
Note a = new Note("가");
// a.getId()는 null
em.persist(a);
// SQL: INSERT NOTE
// a.getId()는 1
Note b = new Note("나");
em.persist(b);
// SQL: INSERT NOTE
// b.getId()는 2
tx.commit();
// SQL: 없음
```

`NOTE`의 `ID`는 행을 넣을 때 데이터베이스가 값을 채우는 컬럼이다. 이런 컬럼을 식별 컬럼이라 하고, `GenerationType.IDENTITY`는 기본 키의 값을 식별 컬럼에서 받는 전략이다. 예의 식별 컬럼은 1부터 값을 채운다. 이 전략에서 기본 키의 값은 행을 넣어야 얻는다. 예의 구현체는 `persist`가 끝나기 전에 기본 키의 값을 객체에 넣는다. 식별 컬럼에서 값을 받으려면 그때까지 행을 넣어야 하므로 `persist`에서 INSERT를 보낸다. 커밋할 때는 보낼 것이 남아 있지 않다. 코드가 값을 넣는 1절의 회원은 행을 넣기 전부터 기본 키가 있어, 예에서 INSERT가 커밋할 때 나간다. 값을 만드는 방법에 따라 등록의 SQL이 나가는 때가 달라진다. 둘째 원리다.

### 시퀀스에서 받는 값

```sql
CREATE SEQUENCE TICKET_SEQ
  START WITH 1 INCREMENT BY 50;
CREATE TABLE TICKET (
  ID BIGINT PRIMARY KEY,
  TITLE VARCHAR(100)
);
```

```java
@Entity
class Ticket {
  @Id
  @GeneratedValue(strategy =
      GenerationType.SEQUENCE,
      generator = "ticketGen")
  @SequenceGenerator(
      name = "ticketGen",
      sequenceName = "TICKET_SEQ",
      allocationSize = 50)
  private Long id;
  private String title;

  protected Ticket() {
  }

  Ticket(String title) {
    this.title = title;
  }

  Long getId() {
    return id;
  }
}
```

```java
Ticket a = new Ticket("가");
em.persist(a);
// SQL: 시퀀스 TICKET_SEQ
// a.getId()는 1
Ticket b = new Ticket("나");
em.persist(b);
// SQL: 시퀀스 TICKET_SEQ
// b.getId()는 2
Ticket c = new Ticket("다");
em.persist(c);
// SQL: 없음
// c.getId()는 3
tx.commit();
// SQL: INSERT TICKET, INSERT TICKET,
//      INSERT TICKET
```

**시퀀스**는 부를 때마다 다음 번호를 주는 데이터베이스의 객체다. `// SQL: 시퀀스 TICKET_SEQ`는 그 시퀀스에서 다음 번호를 받아 오는 SQL이 나간다는 뜻이다. `GenerationType.SEQUENCE`에서는 행을 넣기 전에 기본 키의 값을 얻을 수 있다. 예의 구현체는 `persist`를 부를 때 값을 정해 객체에 넣고, INSERT는 커밋할 때 보낸다. 값을 먼저 얻을 수 있으니 등록의 SQL을 미룰 수 있다. 둘째 원리다.

`@SequenceGenerator`는 쓸 시퀀스를 적는 자리다. `name`으로 생성기에 이름을 붙이고, `@GeneratedValue`의 `generator`가 그 이름을 가리킨다. `sequenceName`은 데이터베이스에 있는 시퀀스의 이름이고, 적지 않으면 구현체가 정한 이름이다. `initialValue`는 시퀀스가 시작하는 값이고 기본값은 1이다. `allocationSize`는 시퀀스에서 번호를 할당할 때 한 번에 올리는 크기이고 기본값은 50이다. 예의 구현체가 번호를 할당하는 방법에서는 이 크기와 시퀀스의 증가 폭이 같아야 한다. 예의 DDL이 `INCREMENT BY 50`으로 적은 까닭이다.

예의 시퀀스가 처음 두 번 내주는 값은 1과 51이다. 구현체는 시퀀스에서 받은 값을 바탕으로 여러 기본 키에 쓸 번호를 확보한다. 그래서 엔티티에 들어가는 값은 1, 2, 3이고, 셋째 `persist`에서는 시퀀스를 부르지 않는다. 번호를 한 번에 여럿 확보하면 엔티티를 등록할 때마다 시퀀스를 부르지 않아도 된다. 확보하고 쓰지 않은 번호는 버려질 수 있다. 만든 값은 서로 겹치지 않을 뿐, 빈 번호 없이 이어진다는 약속은 없다.

### 전략을 견주기

| 전략 | 값을 만드는 곳 | 예의 구현체가 `persist`에서 하는 일 | 왜 |
|:----|:----|:----|:---|
| `IDENTITY` | 데이터베이스의 식별 컬럼 | INSERT를 보내고 값을 받는다 | 행을 넣어야 값을 얻는다 |
| `SEQUENCE` | 데이터베이스의 시퀀스 | 시퀀스를 불러 번호를 확보한다. 확보해 둔 번호가 있으면 그것을 쓴다. INSERT는 미룬다 | 행을 넣기 전에 값을 얻을 수 있다 |
| `TABLE` | 번호를 적어 두는 테이블 | 그 테이블을 읽고 고쳐 값을 얻는다. INSERT는 미룬다 | 번호를 적어 두는 테이블에서 값을 얻으므로 엔티티의 행을 넣기 전에 기본 키를 정할 수 있다 |
| `UUID` | 구현체 | SQL 없이 값을 만든다. INSERT는 미룬다 | 엔티티의 행을 넣기 전에 값을 만들 수 있다 |
| `AUTO` (기본값) | 구현체가 데이터베이스에 맞추어 고른 방법 | 고른 방법을 따른다 | 데이터베이스마다 쓸 수 있는 방법이 달라 고르는 일을 구현체에 맡긴다. `strategy`를 적지 않으면 이것이다 |

`UUID`는 구현체가 범용 고유 식별자를 만들어 넣는 전략이다. 기본 키 필드의 타입이 `java.util.UUID`이면 `AUTO`는 `UUID`와 같다. 명세는 전략마다 값을 어디서 얻는지를 적을 뿐, 정확한 동작은 정하지 않는다. 표의 셋째 열은 예의 구현체가 하는 일이다. 명세는 행을 넣은 뒤에 불리는 콜백 메서드(`@PostPersist`)에서 만든 기본 키의 값을 쓸 수 있다고 정한다. `persist`가 돌아올 때 값이 들어 있다고 정하지는 않는다. 예의 구현체는 트랜잭션 안에서 부른 `persist`가 돌아올 때 어느 전략에서나 값을 객체에 넣어 둔다.

---

## 5. 매핑과 테이블

### 매핑은 테이블을 고치지 않는다

```java
Member park = new Member(3L,
    "park-the-third-member",
    "박", Grade.BASIC);
em.persist(park);
tx.commit();
// SQL: INSERT MEMBER
```

`loginId`에는 `length = 10`을 적었는데, 스물한 자인 값이 그대로 저장된다. 예의 `MEMBER` 테이블은 DDL을 직접 적어 만든 것이고, 그 DDL에서 `LOGIN_ID`의 길이는 100이다. 매핑에 적은 길이 10은 이 테이블에 없다. 매핑을 적는다고 테이블이 만들어지거나 바뀌지 않는다. 셋째 원리다.

### 스키마 생성

테이블과 시퀀스 같은 데이터베이스의 객체를 구현체가 만들거나 지우는 일을 **스키마 생성**이라 한다. 이 장에서는 구현체가 매핑을 읽어 테이블을 만드는 경우를 다룬다. 스키마 생성은 설정으로 켠다. 설정하지 않으면 구현체는 데이터베이스에 테이블을 만들지도 지우지도 않는다.

```java
Map<String, String> props = Map.of(
    "jakarta.persistence"
        + ".schema-generation"
        + ".database.action",
    "drop-and-create");
Persistence.generateSchema(
    "shop", props);

EntityManager em =
    emf.createEntityManager();
EntityTransaction tx =
    em.getTransaction();
tx.begin();
Member park = new Member(3L,
    "park-the-third-member",
    "박", Grade.BASIC);
try {
  em.persist(park);
  em.flush();
} catch (PersistenceException e) {
  // tx.getRollbackOnly()는 true
}
tx.rollback();
em.close();
```

`Persistence.generateSchema`는 영속성 유닛의 이름과 설정을 받아 스키마 생성을 실행하는 메서드다. **영속성 유닛**은 한 데이터베이스에 저장하는 엔티티 클래스의 묶음과 그 데이터베이스에 연결하는 설정이고, `"shop"`은 이 예의 영속성 유닛에 붙인 이름이다. 설정의 이름은 길어서 문자열 셋을 이어 적었다. 값 `drop-and-create`는 있던 테이블을 지우고 매핑에서 새로 만들라는 뜻이다. 그 밖의 값은 만들기만 하는 `create`, 지우기만 하는 `drop`, 아무것도 하지 않는 `none`이다. 같은 설정을 엔티티 매니저 팩토리를 만들 때 주면 팩토리를 만들면서 스키마 생성이 일어난다. 조각은 스키마 생성을 마친 뒤에 엔티티 매니저를 만들고 트랜잭션을 시작한다.

앞의 예와 같은 회원을 등록하는데 결과가 다르다. 매핑에서 만든 `MEMBER` 테이블에는 `LOGIN_ID`의 길이 10이 들어 있다. 예의 구현체는 플러시할 때 INSERT를 보내고, 데이터베이스가 스물한 자인 값을 받지 않아 `PersistenceException`이 난다. 명세는 몇 가지를 뺀 `PersistenceException`이 나면 영속성 컨텍스트가 참여한 트랜잭션을 롤백으로만 끝날 수 있는 상태로 표시하게 한다. `getRollbackOnly()`가 `true`라는 것이 그 뜻이고, 예외를 잡아도 이 상태는 풀리지 않는다. 값을 막은 것은 매핑이 아니라 매핑에서 만든 테이블이다. 셋째 원리다.

### `@Column`의 요소가 쓰이는 곳

| 요소 | 기본값 | 명세가 정한 쓰임 | 왜 |
|:----|:----|:----|:---|
| `name` | 필드의 이름 | SQL을 만들 때와 테이블을 만들 때 | 컬럼을 가리키는 이름이다 |
| `insertable`, `updatable` | `true` | SQL을 만들 때 | 구현체가 만드는 INSERT와 UPDATE에 그 컬럼을 넣을지를 정한다 |
| `nullable` | `true` | 테이블을 만들 때 | 컬럼이 NULL을 받는지는 테이블의 제약이다 |
| `unique` | `false` | 테이블을 만들 때 | 값이 겹치지 않게 하는 것은 테이블의 제약이다 |
| `length` | 255 | 테이블을 만들 때. 문자열 컬럼에 쓴다 | 컬럼의 길이는 테이블의 정의에 든다 |
| `precision`, `scale` | 둘 다 0 | 테이블을 만들 때. 정확한 십진수를 담는 컬럼에 쓴다 | `precision`은 전체 자릿수이고 `scale`은 소수점 아래 자릿수다. 테이블에 넣을 전체 자릿수는 직접 적어야 한다 |
| `columnDefinition` | 구현체가 만든 것 | 테이블을 만들 때 | 컬럼을 정의하는 DDL의 조각이다 |

`@Table`의 `uniqueConstraints`와 `indexes`도 테이블을 만들 때에만 쓰인다. 명세는 `nullable`과 `unique`와 `length`를 스키마 생성에 쓰는 요소로 든다. 실행 중에 값을 이 요소에 비추어 검사하라고 정하지는 않는다. 예의 구현체는 `nullable = false`로 적은 필드가 `null`이면 SQL을 보내기 전에 예외를 던지고, `length`와 `unique`는 검사하지 않는다.

`updatable`은 SQL을 만들 때 쓰이는 요소다.

```java
Member kim = new Member(
    1L, "kim", "김", Grade.VIP);
em.persist(kim);
em.flush();
// SQL: INSERT MEMBER
kim.setLoginId("kim2");
tx.commit();
// SQL: 없음
em.clear();
Member again =
    em.find(Member.class, 1L);
// SQL: SELECT MEMBER
// again.getLoginId()는 kim
```

`updatable = false`로 적은 컬럼은 구현체가 만드는 UPDATE의 변경 대상에서 빠진다. 예의 구현체는 바꾼 필드가 이것뿐이면 UPDATE를 보내지 않는다. 객체의 `loginId`는 `kim2`로 바뀌지만 데이터베이스에는 `kim`이 남는다. 예외는 나지 않는다.

### 테이블을 만드는 두 길

| 테이블을 만드는 길 | 매핑에 적은 길이와 제약 | 테이블의 정의를 정하는 것 | 왜 |
|:----|:----|:----|:---|
| 매핑을 바탕으로 한 스키마 생성 | 테이블에 들어간다 | 매핑과 그 기본값, 구현체가 고른 타입 | 구현체가 매핑을 읽어 DDL을 만든다 |
| 직접 적어 실행한 DDL | DDL에 적은 것만 테이블에 있다 | DDL | 매핑은 테이블을 만들지도 고치지도 않는다 |

매핑을 바탕으로 한 스키마 생성으로 만든 테이블은 매핑에 적은 것과, 적지 않은 것의 기본값을 따른다. 길이를 적지 않은 문자열 컬럼의 길이는 255다. 명세가 정하지 않은 것도 있다. 자바의 타입이 데이터베이스의 어느 타입이 되는지와 컬럼의 순서다. 그래서 같은 매핑에서 만든 테이블이 구현체와 데이터베이스에 따라 다를 수 있다. 테이블의 정의를 하나로 정해 두려면 DDL을 직접 적는다. 그때 매핑과 DDL은 따로 적은 두 정보여서, 한쪽을 고쳐도 다른 쪽은 그대로다.

---

## 6. 회원 하나를 따라가기

기본 키를 데이터베이스가 만들고, 등급을 이름으로 저장하도록 회원의 매핑을 고친다. 테이블도 그에 맞추어 DDL을 다시 적는다.

```sql
CREATE TABLE MEMBER (
  ID BIGINT GENERATED BY DEFAULT
    AS IDENTITY PRIMARY KEY,
  LOGIN_ID VARCHAR(10),
  NAME VARCHAR(100),
  GRADE VARCHAR(10)
);
```

```java
@Entity
class Member {
  @Id
  @GeneratedValue(strategy =
      GenerationType.IDENTITY)
  private Long id;
  @Column(name = "LOGIN_ID",
      length = 10)
  private String loginId;
  private String name;
  @Enumerated(EnumType.STRING)
  private Grade grade;

  protected Member() {
  }

  Member(String loginId,
      String name, Grade grade) {
    this.loginId = loginId;
    this.name = name;
    this.grade = grade;
  }

  Long getId() {
    return id;
  }
}
```

```java
Member kim = new Member(
    "kim", "김", Grade.VIP);
// kim.getId()는 null
em.persist(kim);
// SQL: INSERT MEMBER
// kim.getId()는 1
Object stored = em
    .createNativeQuery(
        "SELECT GRADE FROM MEMBER")
    .getSingleResult();
// SQL: SELECT MEMBER
// stored는 VIP
tx.commit();
// SQL: 없음
```

```java
Member park = new Member(
    "park-the-third-member",
    "박", Grade.BASIC);
try {
  em.persist(park);
  em.flush();
} catch (PersistenceException e) {
  // tx.getRollbackOnly()는 true
}
tx.rollback();
```

두 조각은 서로 다른 트랜잭션이다. 첫 조각은 등록을 커밋하고, 둘째 조각은 등록이 실패해 롤백한다.

| 줄 | 일어나는 일 | 예에서 나가는 SQL | 왜 |
|:----|:----|:----|:---|
| `new Member(...)` | 기본 키가 `null`인 객체가 생긴다 | 없음 | 기본 키의 값을 코드가 넣지 않는다 |
| `em.persist(kim)` | 행이 들어가고, 데이터베이스가 채운 기본 키 1이 객체에 들어온다 | INSERT | `IDENTITY`에서는 행을 넣어야 기본 키의 값을 얻는다. 예의 구현체는 `persist`가 끝나기 전에 그 값을 객체에 넣는다 |
| `getSingleResult()` | `GRADE` 컬럼에 든 값을 그대로 읽는다. `VIP`다 | SELECT | `@Enumerated(EnumType.STRING)`이 저장 형식의 기본값을 바꾼다 |
| `tx.commit()` | 보낼 변경이 없다. 넣은 행이 확정된다 | 없음 | 예에서 등록의 INSERT는 `persist`에서 나간다 |
| `em.persist(park)` | 스물한 자인 `loginId`를 데이터베이스가 받지 않아 예외가 난다 | 실패하는 INSERT | 예의 구현체는 `persist`에서 INSERT를 보내므로 이 자리에서 예외가 난다. 테이블의 `LOGIN_ID`는 열 자다 |
| `tx.rollback()` | 둘째 조각의 트랜잭션을 되돌린다 | 없음 | 예외가 난 트랜잭션은 롤백으로만 끝날 수 있다 |

`name`은 애노테이션 없이 저장되고, `grade`는 `@Enumerated`로 기본값을 바꾸어 이름으로 저장된다. 첫째 원리다. `kim`의 기본 키는 행을 넣어야 얻는 값이다. 예의 구현체는 `persist`가 끝나기 전에 그 값을 객체에 넣으므로, INSERT가 커밋이 아니라 `persist`에서 나간다. 둘째 원리다. 긴 `loginId`를 막은 것은 매핑의 `length = 10`이 아니라 테이블의 `VARCHAR(10)`이다. 5절의 첫 예에서는 테이블에 그 길이가 없어서 같은 값이 저장된다. 셋째 원리다.

---

## 핵심 정리

| 항목 | 핵심 | 왜 |
|:----|:----|:---|
| 매핑 | 클래스와 테이블이 어떻게 대응하는지를 적은 정보다. 구현체가 읽어 SQL을 만든다 | 클래스는 테이블에, 필드는 컬럼에, 객체는 행에 대응한다 |
| 기본값 | 필드 접근에서 엔티티의 인스턴스 필드는 빼겠다고 적지 않으면 저장 대상이다. 테이블 이름의 기본값은 엔티티의 이름이고 컬럼 이름의 기본값은 필드의 이름이다 | 적지 않은 것은 기본값으로 정해진다 |
| 엔티티마다 적어야 하는 것 | `@Entity`와 기본 키 | 기본값이 없다 |
| 엔티티 클래스의 조건 | 인자 없는 `public`이나 `protected` 생성자가 있어야 하고, 클래스와 메서드와 저장하는 필드가 `final`이 아니어야 한다 | 구현체가 객체를 만들고 값을 채우며, 엔티티 클래스를 물려받은 클래스를 만들어 쓸 수 있다 |
| 접근 방식 | 매핑 애노테이션을 필드에 붙이면 필드 접근, 게터에 붙이면 프로퍼티 접근이다 | 붙인 자리가 구현체가 값을 읽고 쓰는 길을 정한다 |
| `@Transient` | 필드를 저장 대상에서 뺀다 | 빼겠다고 적지 않은 인스턴스 필드는 저장 대상이다 |
| enum | 적지 않으면 순서 번호로 저장한다. `@Enumerated(EnumType.STRING)`은 이름으로 저장한다 | 저장 형식의 기본값이 `EnumType.ORDINAL`이다. 번호의 뜻은 상수를 적은 순서가 정한다 |
| 기본 키 | 엔티티마다 있어야 하고, 한 번 정한 값을 바꾸어서는 안 된다. 코드가 넣거나 `@GeneratedValue`로 만든 값을 받는다 | 엔티티는 종류와 기본 키의 값으로 구별한다 |
| `IDENTITY` | 행을 넣어야 값을 얻는다. 예의 구현체는 `persist`에서 INSERT를 보낸다 | 예의 구현체는 `persist`가 끝나기 전에 기본 키의 값을 객체에 넣는다 |
| `SEQUENCE` | 행을 넣기 전에 시퀀스에서 값을 얻을 수 있다. 예의 구현체는 `persist`에서 값을 정하고 INSERT는 미룬다 | 값을 먼저 얻을 수 있으니 등록의 SQL을 미룰 수 있다 |
| `allocationSize` | 시퀀스에서 번호를 할당할 때 한 번에 올리는 크기다. 기본값은 50이다. 예의 구현체에서는 시퀀스의 증가 폭과 같아야 한다 | 번호를 한 번에 여럿 확보하면 등록할 때마다 시퀀스를 부르지 않아도 된다 |
| 매핑과 테이블 | 매핑을 적는다고 테이블이 만들어지거나 바뀌지 않는다 | 스키마 생성은 설정으로 켜는 일이고, 설정하지 않으면 일어나지 않는다 |
| 스키마 생성 | 데이터베이스의 객체를 구현체가 만들거나 지우는 일이다. 매핑을 바탕으로 테이블을 만들면 매핑에 적은 길이와 제약이 테이블에 들어간다 | 구현체가 매핑을 읽어 DDL을 만든다 |
| `@Column`의 요소 | `name`, `insertable`, `updatable`은 SQL을 만들 때 쓰인다. `nullable`, `unique`, `length`는 테이블을 만들 때 쓰인다 | 앞의 것은 SQL에 넣을 컬럼을 정하고, 뒤의 것은 테이블의 정의와 제약이다 |

{{< callout type="info" >}}
**용어 정리**
- **구현체**: JPA 명세대로 일하는 라이브러리
- **엔티티**: JPA가 테이블의 행으로 저장하도록 지정한 클래스, 또는 그 객체
- **매핑**: 클래스와 테이블이 어떻게 대응하는지를 적은 정보
- **엔티티의 이름**: 쿼리에서 엔티티를 가리키는 이름. 적지 않으면 패키지를 뺀 클래스의 이름
- **필드 접근과 프로퍼티 접근**: 구현체가 엔티티의 값을 읽고 쓰는 두 길. 필드를 바로 읽고 쓰는 것과 게터와 세터를 부르는 것
- **자연 키와 대리 키**: 업무에서 뜻을 가진 값으로 삼은 기본 키와, 뜻 없이 구별만 하려고 만든 값으로 삼은 기본 키
- **식별 컬럼**: 행을 넣을 때 데이터베이스가 값을 채우는 컬럼
- **시퀀스**: 부를 때마다 다음 번호를 주는 데이터베이스의 객체
- **스키마 생성**: 테이블과 시퀀스 같은 데이터베이스의 객체를 구현체가 만들거나 지우는 일. 이 장에서는 매핑을 바탕으로 테이블을 만드는 경우를 다룬다
- **영속성 유닛**: 한 데이터베이스에 저장하는 엔티티 클래스의 묶음과 그 데이터베이스에 연결하는 설정
- **엔티티 매니저**: 엔티티를 저장하고 찾는 창구. `EntityManager`
- **영속성 컨텍스트**: 엔티티 매니저가 맡아 둔 엔티티 객체의 모음
- **플러시**: 등록과 수정과 삭제를 데이터베이스에 보내는 일
{{< /callout >}}
