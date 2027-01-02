---
title: "Chapter 11. 값 타입"
description: "값에는 자기 식별자가 없고 자기가 속한 엔티티의 상태의 일부로 저장되고 지워진다는 것, 임베디드 객체는 엔티티 하나의 것이고 여러 엔티티가 객체 하나를 함께 가리킬 때의 동작은 명세가 정의하지 않는다는 것, 값 타입 컬렉션의 원소는 다른 테이블의 행으로 저장되어도 엔티티가 아니라 값이고 바뀐 컬렉션을 어느 행에 어떻게 쓸지는 구현체가 정한다는 것을 바탕으로 기본 타입, 임베디드 클래스, 불변 객체, 값의 비교, 값 타입 컬렉션을 정리한다"
summary: "엔티티와 값, 임베디드 클래스와 @AttributeOverride, 함께 가리키는 참조와 불변 객체, equals와 hashCode, 값 타입 컬렉션"
date: 2025-12-25
weight: 11
---

회원의 집 주소는 시와 도로와 우편번호다. 셋을 `Member`의 필드 셋으로 두면 주소라는 말은 코드 어디에도 없고, 주소를 쓰는 다른 엔티티는 같은 세 필드를 다시 적는다. 셋을 `Address`라는 클래스로 묶으면 다른 물음이 생긴다. `Address`의 객체는 회원처럼 기본 키를 가지고 자기 테이블의 행으로 저장되는가. 주소 객체 하나를 두 회원에 넣어도 되는가. 좋아하는 음식처럼 값이 여럿이면 어디에 저장되는가. 이 장의 예에서는 이런 일이 일어난다. 주소 객체 하나를 두 회원이 함께 가리키게 두고 그 객체의 시를 고치면 회원의 UPDATE가 둘 나간다. 주소 목록에서 주소 하나를 빼면 그 회원의 주소 행을 모두 지우는 DELETE와 남은 주소의 INSERT가 나간다. 두 일을 이해하려면 엔티티와 값이 어떻게 다른지, 값을 담은 객체가 누구의 것인지, 값의 컬렉션이 테이블에 어떻게 놓이는지 알아야 한다. JPA는 객체와 테이블 사이의 매핑을 적어 두면 그에 따라 객체를 테이블에 저장하고 꺼내 주는 자바의 표준이고, 명세대로 일하는 라이브러리를 구현체라 한다. 엔티티는 JPA가 테이블의 행으로 저장하도록 지정한 클래스와 그 객체이고, 엔티티에는 기본 키가 있다. 이 장은 엔티티의 상태를 이루는 것 가운데 엔티티도 아니고 엔티티에 대한 관계도 아닌 것의 타입을 **값 타입**이라 부른다. 이 장은 엔티티와 값의 차이, 값 여럿을 클래스 하나로 묶는 임베디드 클래스, 임베디드 객체 하나를 두 엔티티가 함께 가리킬 때의 일과 불변 객체, 값이 같은지 견주는 기준, 값 타입 컬렉션을 다룬다. 값을 담는 `Map`, 값을 컬럼에 넣을 때 다른 타입으로 바꾸는 변환기, 쿼리 언어에서 값을 다루는 문법은 다루지 않는다. 자바 예는 `import`를 줄였다. 원리는 셋이다.

첫째, **값에는 자기 식별자가 없다. 값은 자기가 속한 엔티티의 상태의 일부이고, 그 엔티티가 저장될 때 저장되고 지워질 때 지워진다.** 값만 따로 등록하거나 기본 키로 찾는 방법은 없다.

둘째, **임베디드 객체는 자기가 속한 엔티티 하나의 것이고, 여러 엔티티가 객체 하나를 함께 가리킬 때의 동작은 명세가 정의하지 않는다.** 자바에서 객체를 대입하면 참조가 넘어가므로, 객체 하나를 두 엔티티가 함께 가리키지 않게 하는 것은 코드의 일이다.

셋째, **값 타입 컬렉션의 원소는 엔티티의 테이블과 다른 테이블의 행으로 저장되지만, 그래도 엔티티가 아니라 값이다. 원소 하나를 `find`로 찾을 수 없고, 바뀐 컬렉션을 어느 행에 어떻게 쓸지는 구현체가 정한다.** 원소 하나하나를 기본 키로 찾고 고치려면 원소를 엔티티로 매핑한다.

---

## 1. 엔티티와 값

```text
Member            엔티티, 기본 키가 있다
 ├ name           기본 타입의 값
 ├ homeAddress    임베디드 객체
 │  ├ city
 │  ├ street
 │  └ zipcode
 ├ favoriteFoods  기본 타입의 컬렉션
 └ addressHistory 임베디드 객체의 컬렉션
```

엔티티에는 기본 키가 있다. 이름과 주소가 모두 바뀌어도 기본 키가 1인 회원은 같은 회원이다. 회원의 이름인 `"김"`에는 그런 것이 없다. 이름은 어느 회원의 이름인지로만 가려지고, 회원의 행 안에 컬럼의 값으로 저장된다. 첫째 원리다. 이 장은 값 타입을 세 갈래로 나누어 본다. 명세가 말하는 기본 타입(basic type)과 임베디드 클래스(embeddable class), 그리고 이 둘을 원소로 담는 값 타입 컬렉션(element collection)이다. **기본 타입**은 `int` 같은 기본형과 그 래퍼 클래스, `String`, `BigDecimal`, 날짜와 시간을 나타내는 클래스, `enum` 같은 것이다. **임베디드 클래스**는 값을 묶어 개발자가 정의하는 클래스이고, 그 객체를 **임베디드 객체**라 한다. **값 타입 컬렉션**은 기본 타입의 값이나 임베디드 객체를 여럿 담는 컬렉션이다. 위 그림의 `Member`는 5절에서 만들 모양이고, 1절은 기본 타입의 필드만 가진 `Member`에서 시작한다.

엔티티를 저장하고 찾는 창구가 **엔티티 매니저**다. 엔티티 매니저는 **엔티티 매니저 팩토리**에서 만든다. 엔티티 매니저가 맡아 둔 엔티티 객체의 모음을 **영속성 컨텍스트**라 한다. 영속성 컨텍스트에 든 엔티티 가운데 지울 것으로 표시하지 않은 것을 **관리되는 엔티티**라 한다. 엔티티 매니저의 `find`는 엔티티 클래스와 기본 키를 받아 엔티티를 찾아 돌려준다. 영속성 컨텍스트에는 같은 엔티티를 나타내는 객체가 하나만 있고, 찾는 엔티티가 관리되고 있으면 `find`는 그 객체를 돌려준다. `persist`는 넘긴 새 엔티티를 등록해 관리되는 엔티티로 만들고, `remove`는 넘긴 관리되는 엔티티를 지울 것으로 표시한다. 등록과 수정과 삭제를 데이터베이스에 보내는 일을 **플러시**라 한다. 플러시는 커밋할 때와 `flush()`를 부를 때 일어나고, 구현체는 그 밖의 때에도 변경을 보낼 수 있다. 관리되는 엔티티의 상태를 바꾸면 `persist`를 다시 부르지 않아도 플러시할 때 그 변경이 데이터베이스에 반영된다. `clear()`는 영속성 컨텍스트를 비운다. 이 장의 예는 애플리케이션이 엔티티 매니저를 직접 만들고, 엔티티 매니저에서 얻은 `EntityTransaction`으로 트랜잭션도 직접 시작하고 끝내는 방식이다. 이 방식에서는 커밋한 뒤에도 영속성 컨텍스트가 유지된다. 이 장의 조각에서 `em`은 새로 만든 엔티티 매니저이고, `tx`는 `em.getTransaction()`으로 얻은 `EntityTransaction`이다. `em`과 `tx`를 쓰는 조각은 `tx.begin()`을 불러 둔 데서 시작한다. 조각이 예외 없이 끝났는데 트랜잭션이 진행 중이면 조각 뒤에 커밋한다고 본다. 조각마다 테이블을 새로 만들어 본문의 INSERT가 넣는 행을 채우고, 새 엔티티 매니저 팩토리와 새 엔티티 매니저로 시작한다. 앞에서 정의한 클래스와 테이블과 행은 뒤의 예에서도 이어 쓰고, 같은 이름의 클래스를 다시 정의하면 그 뒤부터는 새 정의를 쓴다. 예의 엔티티는 기본 키의 값을 코드가 넣는다.

`// SQL:` 주석은 바로 위 문장을 실행하는 동안 데이터베이스로 나가는 SQL의 종류와 테이블을 적은 것이다. 쉼표로 이은 것은 그 차례로 나가는 SQL이고, `없음`은 나가는 SQL이 없다는 뜻이다. SELECT 하나가 테이블 여럿을 읽으면 테이블 이름을 `JOIN`으로 이어 적는다. 주석의 `JOIN`은 테이블을 조인한다는 뜻으로만 쓰고, 조인의 종류는 나타내지 않는다. 이 주석은 한 구현체가 보내는 SQL을 적은 것이다. SQL의 수와 모양, 나가는 때와 순서는 구현체에 따라 다를 수 있다. 트랜잭션을 커밋하거나 롤백하는 일 자체는 이 주석에 적지 않는다.

```sql
CREATE TABLE MEMBER (
  ID BIGINT PRIMARY KEY,
  NAME VARCHAR(100),
  CITY VARCHAR(100),
  STREET VARCHAR(100),
  ZIPCODE VARCHAR(10)
);
```

```sql
INSERT INTO MEMBER VALUES
  (1, '김', '서울', '종로', '11111');
INSERT INTO MEMBER VALUES
  (2, '이', '부산', '해운대', '22222');
INSERT INTO MEMBER VALUES
  (3, '박', NULL, NULL, NULL);
```

```java
@Entity
public class Member {
  @Id
  private Long id;
  private String name;
  private String city;
  private String street;
  private String zipcode;

  protected Member() {}

  public String getCity() {
    return city;
  }

  public void setCity(String city) {
    this.city = city;
  }
}
```

`@Entity`는 이 클래스를 엔티티로 지정하고, `@Id`는 기본 키가 되는 필드를 표시한다. 이 장의 예는 매핑을 필드에 적는다. 엔티티의 이름을 따로 적지 않으면 패키지 이름을 뺀 클래스 이름이 쓰인다. 테이블의 이름을 따로 적지 않으면 엔티티의 이름이, 컬럼의 이름을 따로 적지 않으면 필드의 이름이 쓰이고, 다른 이름은 `@Table`과 `@Column`의 `name`에 적는다. SQL 표준에서 따옴표로 감싸지 않은 이름은 대소문자를 가리지 않으므로, 이 규칙을 따르는 데이터베이스에서는 `Member`와 `MEMBER`, `city`와 `CITY`가 저마다 같은 이름이다. 명세는 엔티티 클래스에 인자 없는 생성자를 두게 하고, 그 생성자가 `public`이나 `protected`여야 한다고 정한다.

```java
Member kim = em.find(Member.class, 1L);
// SQL: SELECT MEMBER
// kim.getCity()는 "서울"
kim.setCity("대전");
Member same = em.find(Member.class, 1L);
// SQL: 없음
boolean sameObject = same == kim;
// sameObject는 true
tx.commit();
// SQL: UPDATE MEMBER
```

시를 바꾸어도 기본 키가 1인 회원은 같은 회원이고, 영속성 컨텍스트에서 그 회원을 나타내는 객체도 그대로다. 바뀐 것은 회원의 상태이고, 예에서 커밋할 때 회원의 행을 고치는 UPDATE가 나간다. 값인 `"서울"`을 따로 찾거나 지우는 문장은 없다. `find`와 `persist`와 `remove`는 엔티티를 다루는 메서드이고, 명세는 `persist`와 `remove`가 엔티티가 아닌 객체를 받으면 `IllegalArgumentException`을 던진다고 정한다.

| 구분 | 엔티티 | 값 | 왜 |
|:-----|:-------|:---|:---|
| 식별자 | 기본 키 | 없다 | 값은 어느 엔티티의 어느 자리에 있는지로만 가려진다 |
| 엔티티 매니저의 연산 | `find`, `persist`, `remove`로 다룬다 | 속한 엔티티를 거쳐서만 닿는다 | 이 메서드들은 엔티티를 다룬다 |
| 저장되는 곳 | 엔티티에 매핑된 테이블의 행 | 속한 엔티티의 행의 컬럼, 또는 그 엔티티의 기본 키를 가리키는 다른 테이블의 행(5절) | 값은 속한 엔티티의 상태의 일부다 |
| 저장과 삭제를 정하는 것 | 그 엔티티에 적용되는 `persist`와 `remove` | 속한 엔티티의 저장과 삭제, 그리고 엔티티 안에서 그 값을 바꾸는 일 | 값에만 적용할 연산이 없다 |

---

## 2. 값 여럿을 클래스 하나로 묶기

1절의 `Member`에서 `city`와 `street`와 `zipcode`는 함께 주소 하나를 이루지만, 그 사실은 코드에 적혀 있지 않다. 필드 다섯이 나란히 있을 뿐이다. 주소를 다루는 메서드를 둘 클래스가 따로 없고, 주소를 가진 다른 엔티티는 같은 세 필드를 다시 적는다.

### 임베디드 클래스와 임베디드 객체

```text
Member                MEMBER
 id          ───────▶ ID
 name        ───────▶ NAME
 homeAddress
  ├ city     ───────▶ CITY
  ├ street   ───────▶ STREET
  └ zipcode  ───────▶ ZIPCODE
```

임베디드 클래스는 `@Embeddable`을 붙인 클래스다. 이 절의 예는 임베디드 객체를 회원의 필드 하나에 두고, 주소를 이루는 필드 셋을 회원의 테이블의 컬럼 셋에 매핑한다. 명세는 임베디드 클래스의 객체가 엔티티의 객체와 달리 자기 식별자를 갖지 않고, 자기가 속한 엔티티의 상태의 일부로만 있다고 적는다. 첫째 원리다.

```java
@Embeddable
public class Address {
  private String city;
  private String street;
  private String zipcode;

  protected Address() {}

  public Address(String city,
      String street, String zipcode) {
    this.city = city;
    this.street = street;
    this.zipcode = zipcode;
  }

  public String getCity() {
    return city;
  }

  public void setCity(String city) {
    this.city = city;
  }
}
```

```java
@Entity
public class Member {
  @Id
  private Long id;
  private String name;

  @Embedded
  private Address homeAddress;

  protected Member() {}

  public Member(Long id, String name) {
    this.id = id;
    this.name = name;
  }

  public Address getHomeAddress() {
    return homeAddress;
  }

  public void setHomeAddress(
      Address homeAddress) {
    this.homeAddress = homeAddress;
  }
}
```

`@Embeddable`은 이 클래스의 객체가 자기가 속한 엔티티의 일부로 저장된다는 표시다. `Address`에는 `@Entity`도 `@Id`도 없다. `@Embedded`는 이 필드의 값이 임베디드 객체라는 표시다. `Address`의 `city`, `street`, `zipcode`는 `Member`의 테이블인 `MEMBER`의 컬럼 `CITY`, `STREET`, `ZIPCODE`에 매핑된다. 컬럼의 이름을 따로 적지 않으면 임베디드 클래스의 필드의 이름이 쓰인다. 테이블은 1절의 것 그대로다. 필드 셋을 클래스 하나로 묶은 것은 객체 쪽의 일이고, 테이블의 컬럼은 하나도 달라지지 않는다.

```java
Member kim = em.find(Member.class, 1L);
// SQL: SELECT MEMBER
Address home = kim.getHomeAddress();
// SQL: 없음
// home.getCity()는 "서울"
```

```java
Member choi = new Member(4L, "최");
choi.setHomeAddress(new Address(
    "인천", "부평", "44444"));
em.persist(choi);
// SQL: 없음
tx.commit();
// SQL: INSERT MEMBER
```

예에서 회원을 찾는 SELECT 하나가 주소의 컬럼도 읽고, 회원을 등록하는 INSERT 하나가 주소의 컬럼도 채운다. 주소만 따로 찾거나 등록하는 문장은 없다. 주소는 회원이 저장될 때 회원의 행에 함께 저장된다.

| 항목 | 내용 | 왜 |
|:-----|:-----|:---|
| `@Embeddable` | 임베디드 클래스에 붙인다 | 이 클래스의 객체가 엔티티의 일부로 저장된다는 표시다 |
| `@Embedded` | 임베디드 객체를 담는 필드에 붙인다. 필드의 타입이 `@Embeddable`을 붙인 클래스이면 이 애노테이션이 없어도 같게 매핑된다 | 필드의 타입으로 임베디드 객체임을 알 수 있다 |
| 인자 없는 생성자 | `public`이나 `protected`로 둔다 | 명세는 임베디드 클래스에 엔티티 클래스와 같은 조건을 요구한다 |
| `final` | 클래스에도, 메서드에도, 저장되는 필드에도 쓰지 않는다 | 이것도 엔티티 클래스와 같은 조건이다 |
| 필드에 둘 수 있는 것 | 기본 타입, 다른 임베디드 클래스, 이 둘의 컬렉션, 엔티티에 대한 관계 | 임베디드 클래스는 엔티티의 상태를 나누어 적는 자리다 |

### 임베디드 객체가 null일 때

```java
Member park = em.find(Member.class, 3L);
// SQL: SELECT MEMBER
// park.getHomeAddress()는 null
```

`MEMBER`에는 주소의 컬럼 셋이 있을 뿐이고, 주소 객체가 있는지를 적는 컬럼은 없다. 예에서 주소 객체가 없는 회원도, 필드가 모두 `null`인 주소 객체를 가진 회원도 주소의 컬럼 셋이 NULL인 행으로 저장된다. 테이블에서는 둘을 가를 수 없다. 컬럼이 모두 NULL인 행을 읽을 때 임베디드 객체를 어떻게 둘지는 명세가 정하지 않는다. 예에서 그런 행인 행 3을 읽은 회원의 `homeAddress`는 `null`이다.

### 같은 클래스를 두 번 쓸 때

임베디드 클래스는 여러 엔티티에서 쓸 수 있고, 한 엔티티에서 두 번 쓸 수도 있다. 배송에는 받는 곳과 보내는 곳이 있고 둘 다 주소다.

```sql
CREATE TABLE DELIVERY (
  ID BIGINT PRIMARY KEY,
  CITY VARCHAR(100),
  STREET VARCHAR(100),
  ZIPCODE VARCHAR(10),
  FROM_CITY VARCHAR(100),
  FROM_STREET VARCHAR(100),
  FROM_ZIPCODE VARCHAR(10)
);
```

```java
@Entity
public class Delivery {
  @Id
  private Long id;

  @Embedded
  private Address destination;

  @Embedded
  @AttributeOverride(name = "city",
    column = @Column(
      name = "FROM_CITY"))
  @AttributeOverride(name = "street",
    column = @Column(
      name = "FROM_STREET"))
  @AttributeOverride(name = "zipcode",
    column = @Column(
      name = "FROM_ZIPCODE"))
  private Address origin;

  protected Delivery() {}

  public Delivery(Long id,
      Address destination,
      Address origin) {
    this.id = id;
    this.destination = destination;
    this.origin = origin;
  }
}
```

```java
Address to = new Address(
    "서울", "종로", "11111");
Address from = new Address(
    "부산", "해운대", "22222");
em.persist(new Delivery(1L, to, from));
// SQL: 없음
tx.commit();
// SQL: INSERT DELIVERY
```

`@AttributeOverride`는 임베디드 클래스에서 정해진 매핑을 그 클래스를 쓰는 자리에서 바꾼다. `name`은 임베디드 클래스의 필드 이름이고, `column`은 그 필드를 매핑할 컬럼이다. `destination`의 시는 `CITY`에, `origin`의 시는 `FROM_CITY`에 저장된다. `Address` 클래스는 그대로다. 임베디드 클래스에서 정해진 컬럼 이름은 그 클래스를 쓰는 모든 자리에 똑같이 적용되므로, 한 자리에서만 다르게 할 것은 그 자리에 적는다. 바꾸지 않고 `Address` 필드 둘을 두면 두 주소의 시와 도로와 우편번호가 같은 컬럼 셋에 매핑되어, 받는 곳과 보내는 곳의 값을 따로 저장할 수 없다. 임베디드 클래스 안에 다른 임베디드 클래스를 둔 매핑에서 안쪽 클래스의 필드를 가리킬 때는 `name`에 필드 이름을 점으로 이어 적는다.

---

## 3. 임베디드 객체를 함께 가리킬 때

### 참조가 넘어간다

```java
Member kim = em.find(Member.class, 1L);
// SQL: SELECT MEMBER
Member lee = em.find(Member.class, 2L);
// SQL: SELECT MEMBER
Address kimHome = kim.getHomeAddress();
lee.setHomeAddress(kimHome);
lee.getHomeAddress().setCity("대전");
// kimHome.getCity()는 "대전"
tx.commit();
// SQL: UPDATE MEMBER, UPDATE MEMBER
```

```text
kim.homeAddress ──┐
                  ├──▶ Address 객체 하나
lee.homeAddress ──┘
```

자바에서 객체를 대입하면 객체가 복사되지 않고 참조가 넘어간다. `lee.setHomeAddress(kimHome)` 뒤에 두 회원의 `homeAddress`는 같은 객체를 가리킨다. 그 객체의 시를 고치면 두 회원의 주소가 함께 달라지고, 예에서 커밋할 때 두 회원의 UPDATE가 나간다. 조각에 적힌 것은 이 회원의 주소를 고치는 문장인데 김 회원의 행도 바뀐다. 컴파일러도 예의 구현체도 이 코드를 막지 않는다.

{{< callout type="warning" >}}
명세는 임베디드 객체가 자기가 속한 엔티티 하나의 것이고 여러 엔티티가 나누어 가질 수 없다고 적는다. 임베디드 객체 하나를 여러 엔티티가 함께 가리키게 할 때의 동작은 명세가 정의하지 않는다. 위 조각의 UPDATE 둘은 예의 구현체가 한 일이고, 다른 구현체에서도 같다는 보장이 없다.
{{< /callout >}}

둘째 원리다. 함께 가리키는 일을 피하는 한 가지 방법은 객체를 넘길 때마다 값이 같은 새 객체를 만들어 넘기는 것이다. 그러면 두 회원은 저마다 자기 객체를 가리키고, 한쪽의 시를 고쳐도 다른 쪽은 그대로다. 다만 이것은 대입하는 자리마다 코드가 지켜야 하는 약속이고, `Address` 클래스가 그 약속을 지키게 해 주지는 않는다.

### 바꿀 수 없는 값 객체

객체 하나를 함께 가리키는 것과 그 객체의 상태를 고칠 수 있는 것은 서로 다른 문제다. 만든 뒤에 상태를 바꿀 방법을 두지 않은 클래스의 객체를 **불변 객체**라 한다. 자바에서는 필드를 `final`로 두어 불변 클래스를 만들기도 하지만, 2절의 표대로 임베디드 클래스의 저장되는 필드에는 `final`을 쓰지 않는다. 아래의 `Address`는 필드를 `private`으로 두고 값을 바꾸는 메서드를 두지 않는다. 필드 셋이 가리키는 `String`도 불변이어서, 애플리케이션의 코드는 만들어 둔 주소의 상태를 고칠 수 없다.

```java
@Embeddable
public class Address {
  private String city;
  private String street;
  private String zipcode;

  protected Address() {}

  public Address(String city,
      String street, String zipcode) {
    this.city = city;
    this.street = street;
    this.zipcode = zipcode;
  }

  public String getCity() {
    return city;
  }

  public Address withCity(String city) {
    return new Address(
        city, street, zipcode);
  }
}
```

2절의 정의와 다른 곳은 `setCity`가 없고 `withCity`가 있다는 것이다. `withCity`는 객체를 고치지 않고, 시만 다른 새 객체를 만들어 돌려준다.

```java
Member kim = em.find(Member.class, 1L);
// SQL: SELECT MEMBER
Member lee = em.find(Member.class, 2L);
// SQL: SELECT MEMBER
Address kimHome = kim.getHomeAddress();
lee.setHomeAddress(
    kimHome.withCity("대전"));
Address leeHome = lee.getHomeAddress();
// kimHome.getCity()는 "서울"
// leeHome.getCity()는 "대전"
tx.commit();
// SQL: UPDATE MEMBER
```

값을 고치는 메서드가 없으므로, 주소를 바꾸는 일은 새 객체를 만들어 필드에 갈아 끼우는 일이 된다. 새 객체를 가리키는 것은 이 회원뿐이고, 김 회원의 주소 객체는 그대로다. 예에서 커밋할 때 나가는 UPDATE는 이 회원의 것 하나다. 불변으로 만든 뒤에도 객체 하나를 두 회원의 필드에 넣을 수는 있다. 그때 한쪽에서 고친 값이 다른 쪽에 나타나는 일은 없지만, 명세가 동작을 정의하지 않은 것은 함께 가리키는 일이다. 이 절의 첫 조각을 빼면 이 장의 예는 엔티티마다 주소 객체를 따로 둔다.

기본 타입에서도 같은 것을 볼 수 있다. `int` 같은 기본형은 대입할 때 값이 복사되고, `String`과 래퍼 클래스와 `LocalDate`는 불변 클래스다. 1절에서 `setCity("대전")`은 문자열을 고친 것이 아니라 필드가 다른 문자열을 가리키게 한 것이다. 기본 타입 가운데 `java.util.Date`나 배열처럼 내용을 바꿀 수 있는 것은 그렇지 않다. 그런 객체 하나를 두 엔티티의 필드가 함께 가리키면 한쪽에서 고친 내용이 다른 쪽에서도 보인다.

---

## 4. 값이 같은지 견주기

```java
Address a = new Address(
    "서울", "종로", "11111");
Address b = new Address(
    "서울", "종로", "11111");
boolean sameObject = a == b;
// sameObject는 false
// a.equals(b)는 false
```

`==`는 두 참조가 같은 객체를 가리키는지를 보고, 다시 정의하지 않은 `equals`도 같은 것을 본다. 값에는 엔티티의 기본 키처럼 자기를 가려낼 식별자가 없다. 첫째 원리다. 그래서 두 값이 같은지는 무엇을 견줄지를 정해야 답할 수 있고, 그것은 값의 타입이 정한다. 이 장에서 두 주소가 같다는 것은 시와 도로와 우편번호가 모두 같다는 뜻이다. 그 뜻을 코드에 적는 자리가 `equals`다. `equals`가 같다고 답하는 두 객체는 해시 코드도 같아야 한다는 것이 `Object`의 규약이므로, `hashCode`도 함께 다시 정의한다.

```java
@Embeddable
public class Address {
  private String city;
  private String street;
  private String zipcode;

  protected Address() {}

  public Address(String city,
      String street, String zipcode) {
    this.city = city;
    this.street = street;
    this.zipcode = zipcode;
  }

  public String getCity() {
    return city;
  }

  public Address withCity(String city) {
    return new Address(
        city, street, zipcode);
  }

  @Override
  public boolean equals(Object o) {
    if (this == o) {
      return true;
    }
    if (!(o instanceof Address a)) {
      return false;
    }
    return Objects.equals(
            city, a.city)
        && Objects.equals(
            street, a.street)
        && Objects.equals(
            zipcode, a.zipcode);
  }

  @Override
  public int hashCode() {
    return Objects.hash(
        city, street, zipcode);
  }
}
```

```java
Address a = new Address(
    "서울", "종로", "11111");
Address b = new Address(
    "서울", "종로", "11111");
boolean sameObject = a == b;
// sameObject는 false
// a.equals(b)는 true
Set<Address> set = new HashSet<>();
set.add(a);
// set.contains(b)는 true
```

`List`의 `contains`와 `remove(Object)`는 넘긴 객체와 `equals`로 같은 원소를 찾고, `HashSet`은 원소를 찾을 때 해시 코드도 쓴다. 5절에서 새로 만든 주소를 넘겨 목록에 든 주소를 빼는 코드는 주소의 `equals`에 기댄다. 명세는 복합 기본 키를 나타내는 기본 키 클래스와 `Map`의 키로 쓰는 임베디드 클래스에 `equals`와 `hashCode`를 정의하고, 같다는 기준을 매핑된 컬럼의 값이 데이터베이스에서 같다는 기준과 맞추라고 요구한다.

```java
Member kim = em.find(Member.class, 1L);
// SQL: SELECT MEMBER
Address before = kim.getHomeAddress();
Address same = new Address(
    "서울", "종로", "11111");
boolean sameObject = before == same;
// sameObject는 false
// before.equals(same)은 true
kim.setHomeAddress(same);
tx.commit();
// SQL: 없음
```

값이 같은 새 객체로 갈아 끼우면 예에서 커밋할 때 나가는 SQL이 없다. 데이터베이스에 저장되는 것은 객체가 아니라 컬럼의 값이고, 컬럼의 값은 달라지지 않는다. `equals`를 다시 정의해서 이렇게 되는 것은 아니다. 명세는 구현체가 바뀐 값을 가려낼 때 `equals`를 쓰라고 정하지 않고, 예에서 이 결과는 `equals`를 다시 정의하지 않은 3절의 `Address`로도 같다. 값에서 어느 객체인지는 의미가 없고 내용만 의미가 있다는 것이 여기서도 드러난다.

---

## 5. 값 타입 컬렉션

### 컬렉션 테이블

```text
MEMBER           FAVORITE_FOOD
┌─────────┐      ┌────────────────┐
│ ID      │◀──┬──│ MEMBER_ID (FK) │
│ NAME    │   │  │ FOOD_NAME      │
│ CITY    │   │  └────────────────┘
│ STREET  │   │  ADDRESS_HISTORY
│ ZIPCODE │   │  ┌────────────────┐
└─────────┘   └──│ MEMBER_ID (FK) │
                 │ CITY           │
                 │ STREET         │
                 │ ZIPCODE        │
                 └────────────────┘
```

회원이 좋아하는 음식은 여럿이고 수가 정해져 있지 않다. 명세는 기본 타입의 값이나 임베디드 객체를 담은 컬렉션을 **컬렉션 테이블**이라는 다른 테이블에 매핑한다고 정한다. 컬렉션 테이블의 행 하나가 원소 하나이고, 행마다 그 원소가 속한 엔티티의 기본 키를 가리키는 외래 키 컬럼이 있다.

```sql
CREATE TABLE FAVORITE_FOOD (
  MEMBER_ID BIGINT NOT NULL,
  FOOD_NAME VARCHAR(100) NOT NULL,
  PRIMARY KEY (MEMBER_ID, FOOD_NAME),
  FOREIGN KEY (MEMBER_ID)
    REFERENCES MEMBER (ID)
);
```

```sql
CREATE TABLE ADDRESS_HISTORY (
  MEMBER_ID BIGINT NOT NULL,
  CITY VARCHAR(100),
  STREET VARCHAR(100),
  ZIPCODE VARCHAR(10),
  FOREIGN KEY (MEMBER_ID)
    REFERENCES MEMBER (ID)
);
```

```sql
INSERT INTO FAVORITE_FOOD VALUES
  (1, '치킨');
INSERT INTO FAVORITE_FOOD VALUES
  (1, '피자');
INSERT INTO ADDRESS_HISTORY VALUES
  (1, '대구', '동성로', '33333');
INSERT INTO ADDRESS_HISTORY VALUES
  (1, '광주', '충장로', '55555');
INSERT INTO ADDRESS_HISTORY VALUES
  (1, '울산', '삼산로', '66666');
```

`FAVORITE_FOOD`의 행은 회원의 키와 음식의 이름으로 가려지고, 이 테이블은 그 둘을 묶어 기본 키로 삼는다. 한 회원에게 같은 음식이 두 번 들어가지 못하는 것은 중복을 두지 않는 `Set`과 맞는다. `ADDRESS_HISTORY`에는 기본 키가 없다. 목록에는 같은 주소가 두 번 들어갈 수 있어서, 컬럼을 모두 묶어도 행 하나가 가려진다는 보장이 없다. 컬렉션 테이블에 기본 키가 있든 없든 원소가 엔티티가 되는 것은 아니다. 원소에는 `find`에 넘길 엔티티 클래스도 기본 키도 없고, 원소는 속한 회원의 상태의 일부로만 다루어진다. 셋째 원리다. `List`는 자바에서 원소의 순서를 가지지만 `ADDRESS_HISTORY`에는 순서를 담는 컬럼이 없다. 명세는 `@OrderColumn` 같은 순서의 매핑이 없는 리스트에 대해, 영속성 컨텍스트가 달라져도 순서가 유지된다고 기대하지 말라고 적는다. `@OrderColumn`은 리스트의 순서를 컬럼에 저장하고 구현체가 그 순서를 맞추게 하는 매핑이다.

```java
@Entity
public class Member {
  @Id
  private Long id;
  private String name;

  @Embedded
  private Address homeAddress;

  @ElementCollection
  @CollectionTable(
    name = "FAVORITE_FOOD",
    joinColumns =
      @JoinColumn(name = "MEMBER_ID"))
  @Column(name = "FOOD_NAME")
  private Set<String> favoriteFoods =
      new HashSet<>();

  @ElementCollection
  @CollectionTable(
    name = "ADDRESS_HISTORY",
    joinColumns =
      @JoinColumn(name = "MEMBER_ID"))
  private List<Address> addressHistory =
      new ArrayList<>();

  protected Member() {}

  public Member(Long id, String name) {
    this.id = id;
    this.name = name;
  }

  public Address getHomeAddress() {
    return homeAddress;
  }

  public void setHomeAddress(
      Address homeAddress) {
    this.homeAddress = homeAddress;
  }

  public Set<String>
      getFavoriteFoods() {
    return favoriteFoods;
  }

  public List<Address>
      getAddressHistory() {
    return addressHistory;
  }
}
```

`@ElementCollection`은 이 컬렉션의 원소가 엔티티가 아니라 기본 타입의 값이나 임베디드 객체라는 표시다. `@CollectionTable`은 원소를 저장할 컬렉션 테이블을 정한다. `name`은 테이블의 이름이고, `joinColumns`의 `@JoinColumn`은 회원의 기본 키를 가리키는 외래 키 컬럼이다. `@CollectionTable`을 적지 않으면 컬렉션 테이블의 이름은 엔티티의 이름과 필드의 이름을 밑줄로 이은 것이 된다. 원소가 기본 타입이면 값을 담는 컬럼을 `@Column`으로 적고, 적지 않으면 컬렉션 필드의 이름이 컬럼의 이름으로 쓰인다. 원소가 임베디드 객체이면 임베디드 클래스의 필드가 컬렉션 테이블의 컬럼에 매핑되고, 컬럼의 이름을 바꿀 때는 2절의 `@AttributeOverride`를 쓴다. 명세는 컬렉션인 필드의 타입을 `Collection`, `Set`, `List`, `Map` 가운데 하나로 선언하게 한다. 새 엔티티의 필드에 `HashSet`이나 `ArrayList` 같은 구현 클래스의 객체를 넣어 두는 것은 되지만, 엔티티가 관리되는 엔티티가 된 뒤에는 그 인터페이스 타입으로 다루어야 한다. 명세는 값 타입 컬렉션에 담기는 임베디드 클래스가 다시 값 타입 컬렉션을 갖지 못하게 한다.

### 속한 엔티티를 따라 저장되고 지워진다

```java
Member choi = new Member(4L, "최");
choi.getFavoriteFoods().add("치킨");
choi.getFavoriteFoods().add("피자");
Address first = new Address(
    "인천", "부평", "44444");
choi.getAddressHistory().add(first);
em.persist(choi);
// SQL: 없음
tx.commit();
// SQL: INSERT MEMBER,
//      INSERT ADDRESS_HISTORY,
//      INSERT FAVORITE_FOOD,
//      INSERT FAVORITE_FOOD
```

```java
Member kim = em.find(Member.class, 1L);
// SQL: SELECT MEMBER
em.remove(kim);
// SQL: 없음
tx.commit();
// SQL: DELETE ADDRESS_HISTORY,
//      DELETE FAVORITE_FOOD,
//      DELETE MEMBER
```

`persist`에 넘긴 것은 회원 하나인데 음식 둘과 주소 하나의 INSERT가 함께 나가고, `remove`에 넘긴 것도 회원 하나인데 컬렉션 테이블의 행이 함께 지워진다. 컬렉션에 든 값도 회원의 상태의 일부이기 때문이다. 첫째 원리다. 예에서 컬렉션 테이블의 DELETE는 회원의 키로 그 회원의 행을 모두 지우는 문장 하나씩이다.

```java
Member kim = em.find(Member.class, 1L);
// SQL: SELECT MEMBER
int foods =
    kim.getFavoriteFoods().size();
// SQL: SELECT FAVORITE_FOOD
// foods는 2
int addresses =
    kim.getAddressHistory().size();
// SQL: SELECT ADDRESS_HISTORY
// addresses는 3
```

`@ElementCollection`에는 원소를 언제 읽을지를 적는 `fetch`가 있다. `EAGER`는 엔티티를 읽을 때 원소도 읽어 두라는 요구이고, `LAZY`는 원소를 처음 쓸 때 읽어도 된다는 힌트다. 기본값은 `LAZY`다. 예의 구현체는 회원을 찾을 때 회원의 행만 읽고, 컬렉션을 처음 쓸 때 컬렉션 테이블을 읽는다.

### 컬렉션을 바꿀 때

```java
Member kim = em.find(Member.class, 1L);
// SQL: SELECT MEMBER
Set<String> foods =
    kim.getFavoriteFoods();
foods.remove("피자");
// SQL: SELECT FAVORITE_FOOD
foods.add("라면");
tx.commit();
// SQL: DELETE FAVORITE_FOOD,
//      INSERT FAVORITE_FOOD
```

문자열은 고칠 수 없으므로 피자를 라면으로 바꾸는 일은 하나를 빼고 하나를 넣는 일이다. 예에서 커밋할 때 DELETE 하나가 피자의 행을 지우고 INSERT 하나가 라면의 행을 넣는다. 치킨의 행은 그대로다.

```java
Member kim = em.find(Member.class, 1L);
// SQL: SELECT MEMBER
List<Address> history =
    kim.getAddressHistory();
history.remove(new Address(
    "광주", "충장로", "55555"));
// SQL: SELECT ADDRESS_HISTORY
tx.commit();
// SQL: DELETE ADDRESS_HISTORY,
//      INSERT ADDRESS_HISTORY,
//      INSERT ADDRESS_HISTORY
```

주소 셋 가운데 하나를 뺐는데 예에서 나가는 것은 그 회원의 주소 행을 모두 지우는 DELETE 하나와, 남은 주소 둘을 다시 넣는 INSERT 둘이다. `remove`에 넘긴 객체는 새로 만든 것이고, 4절의 `equals`가 내용이 같은 원소를 찾아 준다. 바뀐 컬렉션을 어느 행에 어떻게 쓸지는 구현체가 정한다. 이 장의 매핑에서 구현체가 행을 가려내는 데 쓸 수 있는 것은 회원의 키와 행에 든 값, 그리고 매핑에 순서를 저장하는 컬럼을 두었으면 그 순서다.

| 매핑 | 원소 하나를 뺄 때 예에서 나가는 SQL | 왜 |
|:-----|:------------------------------------|:---|
| 기본 타입의 `Set` (`favoriteFoods`) | 그 원소의 행을 지우는 DELETE 하나 | 회원의 키와 값으로 행 하나가 가려진다 |
| 임베디드 객체의 `List` (`addressHistory`) | 그 회원의 행을 모두 지우는 DELETE 하나와 남은 원소마다 INSERT 하나 | 같은 값이 둘 있을 수 있어 값으로는 행 하나를 가려낼 수 없다 |
| `@OrderColumn`으로 순서를 컬럼에 저장하는 `List` | 서로 다른 원소 셋 가운데 마지막 원소를 빼면 DELETE 하나, 첫 원소를 빼면 DELETE 하나와 UPDATE 둘 | 회원의 키와 순서로 행 하나가 가려지고, 명세는 구현체가 순서를 0부터 빈틈없이 맞추게 한다 |

표의 SQL은 예의 구현체가 보내는 것이다. 값의 컬럼에 NULL이 들어 있으면 그 컬럼의 값을 `=`로 견주어서는 그 행을 찾을 수 없다. 그 컬럼이 NULL인 행은 `IS NULL`로 찾을 수 있다. `@Column`의 `nullable = false`는 그 컬럼에 NULL이 들어가지 않는다는 매핑이다. 임베디드 객체의 `Set`에서 예의 구현체는 값의 컬럼이 모두 NULL을 허용하는 매핑이면 둘째 줄처럼 모두 지우고 다시 넣고, 값의 컬럼을 모두 `nullable = false`로 매핑하면 첫째 줄처럼 그 행만 지운다.

### 원소를 엔티티로 매핑하면

지난 주소 하나하나를 기본 키로 찾고 고치려면 주소를 담은 엔티티를 둔다.

```sql
CREATE TABLE PAST_ADDRESS (
  ID BIGINT PRIMARY KEY,
  MEMBER_ID BIGINT,
  CITY VARCHAR(100),
  STREET VARCHAR(100),
  ZIPCODE VARCHAR(10),
  FOREIGN KEY (MEMBER_ID)
    REFERENCES MEMBER (ID)
);
```

```sql
INSERT INTO PAST_ADDRESS VALUES
  (1, 1, '대구', '동성로', '33333');
INSERT INTO PAST_ADDRESS VALUES
  (2, 1, '광주', '충장로', '55555');
INSERT INTO PAST_ADDRESS VALUES
  (3, 1, '울산', '삼산로', '66666');
```

```java
@Entity
@Table(name = "PAST_ADDRESS")
public class PastAddress {
  @Id
  private Long id;

  @ManyToOne
  @JoinColumn(name = "MEMBER_ID")
  private Member member;

  @Embedded
  private Address address;

  protected PastAddress() {}

  public Address getAddress() {
    return address;
  }

  public void setAddress(
      Address address) {
    this.address = address;
  }
}
```

`PastAddress`는 기본 키를 가진 엔티티이고, 주소의 값은 임베디드 객체로 가진다. `@ManyToOne`은 이 필드가 다른 엔티티 하나를 가리키고, 그 하나를 이쪽 엔티티 여럿이 가리킬 수 있다는 표시다. `@JoinColumn`의 `name`은 가리키는 엔티티의 기본 키를 담는 외래 키 컬럼의 이름이다.

```java
PastAddress past =
    em.find(PastAddress.class, 2L);
// SQL: SELECT PAST_ADDRESS JOIN MEMBER
Address now = past.getAddress();
past.setAddress(now.withCity("전주"));
tx.commit();
// SQL: UPDATE PAST_ADDRESS
```

```java
PastAddress past =
    em.find(PastAddress.class, 2L);
// SQL: SELECT PAST_ADDRESS JOIN MEMBER
em.remove(past);
// SQL: 없음
tx.commit();
// SQL: DELETE PAST_ADDRESS
```

기본 키가 있으므로 지난 주소 하나를 `find`로 찾을 수 있고, 예에서 고칠 때도 지울 때도 그 행 하나의 UPDATE나 DELETE가 나간다. `@ManyToOne`은 `fetch`의 기본값이 `EAGER`여서 가리키는 회원도 읽어 두어야 하고, 예의 구현체는 두 테이블을 조인한 SELECT 하나로 읽는다. 이 매핑에서는 회원에 적용한 `persist`와 `remove`가 지난 주소에 적용되지 않는다. 지난 주소는 자기에게 `persist`와 `remove`가 적용될 때 저장되고 지워진다. 예의 테이블에서는 지난 주소의 행이 가리키는 회원의 행을 지우려는 DELETE가 외래 키 제약을 어겨서 실패한다. 회원에서 지난 주소로 가는 일대다 관계를 매핑하면, 회원에 적용한 연산 가운데 그 관계의 `cascade`에 적은 것이 지난 주소에도 적용된다. 그 관계에 `orphanRemoval = true`를 적으면 관계에서 빠진 관리되는 지난 주소에 `remove`가 적용된다.

| 구분 | 값 타입 컬렉션의 원소 | 엔티티 | 왜 |
|:-----|:----------------------|:-------|:---|
| `find`에 넘길 기본 키 | 없다 | 있다 | 원소는 엔티티가 아니라 값이다 |
| 하나를 찾는 방법 | 속한 엔티티의 컬렉션을 거친다 | `find`에 기본 키를 넘긴다 | `find`는 엔티티 클래스와 기본 키를 받는다 |
| 하나를 고치는 방법 | 속한 엔티티의 컬렉션을 바꾼다. 어느 행에 어떻게 쓸지는 구현체가 정한다 | 그 엔티티의 상태를 바꾼다. 예에서 그 행의 UPDATE 하나가 나간다 | 엔티티는 자기 기본 키로 다루어지고, 값 타입 컬렉션은 속한 엔티티의 상태의 일부로 다루어진다 |
| 저장과 삭제를 정하는 것 | 속한 엔티티의 저장과 삭제, 그리고 컬렉션을 바꾸는 일 | 자기에게 적용되는 `persist`와 `remove`. 직접 부른 것도, 관계의 `cascade`를 따라온 것도 든다 | 값은 엔티티의 상태의 일부이고, 엔티티는 저마다 연산을 받는다 |

---

## 6. 회원 하나의 처음부터 끝까지

5절의 `Member`로 회원 하나를 등록하고, 이사시키고, 지운다. 조각은 트랜잭션 셋을 차례로 쓴다. 첫 커밋 뒤에는 `clear()`로 영속성 컨텍스트를 비워 회원을 다시 읽고, 둘째 커밋 뒤에는 비우지 않아서 같은 회원 객체를 셋째 트랜잭션에서 지운다.

```java
Member han = new Member(5L, "한");
han.setHomeAddress(new Address(
    "서울", "마포", "77777"));
Address past = new Address(
    "수원", "팔달", "99999");
han.getAddressHistory().add(past);
han.getFavoriteFoods().add("냉면");
em.persist(han);
tx.commit();
// SQL: INSERT MEMBER,
//      INSERT ADDRESS_HISTORY,
//      INSERT FAVORITE_FOOD

em.clear();
tx.begin();
han = em.find(Member.class, 5L);
// SQL: SELECT MEMBER
Address old = han.getHomeAddress();
han.setHomeAddress(new Address(
    "제주", "노형", "88888"));
han.getAddressHistory().add(old);
// SQL: SELECT ADDRESS_HISTORY
han.getFavoriteFoods().add("국수");
// SQL: SELECT FAVORITE_FOOD
tx.commit();
// SQL: UPDATE MEMBER,
//      DELETE ADDRESS_HISTORY,
//      INSERT ADDRESS_HISTORY,
//      INSERT ADDRESS_HISTORY,
//      INSERT FAVORITE_FOOD

tx.begin();
em.remove(han);
tx.commit();
// SQL: DELETE ADDRESS_HISTORY,
//      DELETE FAVORITE_FOOD,
//      DELETE MEMBER
```

| 차례 | 문장 | 예에서 나가는 SQL | 왜 |
|:-----|:-----|:------------------|:---|
| 1 | `persist(han)`과 커밋 | `MEMBER`의 INSERT, 두 컬렉션 테이블의 INSERT | 집 주소는 회원의 행의 컬럼에, 이력과 음식은 회원의 키를 가리키는 행에 저장된다. 값만 등록하는 문장은 없다 |
| 2 | `find` | `MEMBER`의 SELECT | 주소의 컬럼은 회원의 행에 있다. 컬렉션은 읽지 않은 채다 |
| 3 | 집 주소를 새 객체로 갈아 끼운다 | 커밋할 때 `MEMBER`의 UPDATE | 갈아 끼운 주소의 시와 도로와 우편번호가 회원의 행에 저장된 값과 다르다. 살던 주소 객체는 고치지 않는다 |
| 4 | 살던 주소를 이력에 넣는다 | 넣을 때 `ADDRESS_HISTORY`의 SELECT, 커밋할 때 DELETE 하나와 INSERT 둘 | 이 목록은 같은 주소를 여럿 담을 수 있고 순서를 저장하지 않는다. 예의 구현체는 원소 하나를 넣을 때도 그 회원의 이력 행을 모두 지우고 원소 둘을 다시 넣는다 |
| 5 | 음식을 넣는다 | 넣을 때 `FAVORITE_FOOD`의 SELECT, 커밋할 때 INSERT | 회원의 키와 값으로 가려지는 행 하나가 늘어난다 |
| 6 | `remove(han)`과 커밋 | 두 컬렉션 테이블의 DELETE, `MEMBER`의 DELETE | 값은 속한 엔티티가 지워질 때 지워진다 |

등록하고 지우는 문장은 회원에만 적용했는데 주소와 음식과 이력이 함께 저장되고 지워진다. 값에는 자기 식별자가 없고, 값은 속한 엔티티의 상태의 일부이기 때문이다. 이사할 때 살던 주소 객체는 `homeAddress`에서 빠진 뒤에 이력으로 들어가고 새 집 주소는 새 객체여서, 객체 하나를 두 자리가 함께 가리키는 일이 없다. 이력과 음식은 컬렉션 테이블의 행으로 저장된다. 음식의 행에는 회원의 키와 음식의 이름을 묶은 기본 키가 있고 이력의 행에는 기본 키가 없지만, 어느 쪽의 원소도 `find`로 찾을 수 없는 값이다. 바뀐 컬렉션을 테이블에 쓰는 방법은 구현체가 정한다. 예의 구현체는 이력에 주소 하나를 넣을 때 그 회원의 이력 행을 모두 지우고 다시 넣고, 회원을 지울 때는 회원의 키로 두 컬렉션 테이블에서 그 회원의 행을 모두 지운다.

---

## 핵심 정리

| 항목 | 핵심 | 왜 |
|:-----|:-----|:---|
| 엔티티와 값 | 엔티티에는 기본 키가 있고 값에는 자기 식별자가 없다 | 값은 속한 엔티티의 상태의 일부다 |
| 값 타입 | 기본 타입, 임베디드 클래스, 이 둘의 컬렉션 | 엔티티도 엔티티에 대한 관계도 아니면서 엔티티의 상태를 이루는 것이다 |
| 값의 저장과 삭제 | 속한 엔티티가 저장될 때 저장되고 지워질 때 지워진다 | 값에만 적용할 연산이 없다 |
| 임베디드 클래스 | `@Embeddable`을 붙인 클래스. 예의 `Address`는 회원의 필드에 두면 회원의 테이블의 컬럼에, 값 타입 컬렉션의 원소로 두면 컬렉션 테이블의 컬럼에 매핑된다 | 주소를 묶는 것은 객체 쪽의 일이고, 시와 도로와 우편번호는 저마다 컬럼에 저장된다 |
| 임베디드 클래스의 조건 | 인자 없는 `public`이나 `protected` 생성자를 두고 `final`을 쓰지 않는다 | 명세가 엔티티 클래스와 같은 조건을 요구한다 |
| `@AttributeOverride` | 임베디드 클래스에서 정해진 컬럼을 쓰는 자리에서 바꾼다 | 컬럼의 이름은 그 값을 쓰는 자리에 딸린 것이다 |
| `null`인 임베디드 객체 | 예에서 주소의 컬럼이 모두 NULL인 행으로 저장되고, 그런 행을 읽은 회원의 주소는 `null`이다. 모두 NULL인 행을 어떻게 읽을지는 명세가 정하지 않는다 | 테이블에 객체가 있는지를 적는 컬럼이 없다 |
| 함께 가리키기 | 임베디드 객체 하나를 여러 엔티티가 함께 가리킬 때의 동작은 명세가 정의하지 않는다 | 임베디드 객체는 자기가 속한 엔티티 하나의 것이다 |
| 불변 객체 | 값을 바꾸는 메서드를 두지 않고, 값을 바꿀 때 새 객체로 갈아 끼운다 | 객체를 고칠 수 없으면 한쪽에서 고친 값이 다른 쪽에 나타나지 않는다 |
| `equals`와 `hashCode` | 값이 같다는 뜻을 `equals`에 적고, 같은 값의 해시 코드가 같도록 `hashCode`를 함께 다시 정의한다. 예의 `Address`는 시와 도로와 우편번호를 견준다 | 값에는 자기를 가려낼 식별자가 없다. `List`의 `remove(Object)`는 `equals`로 같은 원소를 찾고, `HashSet`은 해시 코드도 쓴다 |
| 값 타입 컬렉션 | `@ElementCollection`으로 표시한다. 원소 하나가 컬렉션 테이블의 행 하나로 저장된다 | 행마다 있는 외래 키 컬럼이 그 원소가 어느 엔티티의 것인지를 나타낸다 |
| 컬렉션을 읽는 때 | `fetch`의 기본값은 `LAZY`다. 예의 구현체는 컬렉션을 처음 쓸 때 컬렉션 테이블을 읽는다 | `LAZY`는 원소를 처음 쓸 때 읽어도 된다는 힌트다 |
| 컬렉션의 변경 | 어느 행에 어떻게 쓸지는 구현체가 정한다. 원소 하나를 뺄 때 예의 구현체는 `favoriteFoods`에서는 그 행만 지우고, 순서 컬럼이 없는 `addressHistory`에서는 그 회원의 행을 모두 지우고 남은 원소를 다시 넣는다 | 명세는 컬렉션의 매핑을 정하고, 테이블에 쓰는 SQL은 정하지 않는다 |
| 리스트의 순서 | 순서의 매핑이 없으면 영속성 컨텍스트가 달라져도 순서가 유지된다고 기대할 수 없다. `@OrderColumn`이 순서를 컬럼에 저장한다 | 컬렉션 테이블에 순서를 담는 컬럼이 없으면 순서는 자바의 리스트에만 있다 |
| 원소를 엔티티로 | 기본 키가 생겨 하나씩 `find`로 찾고 고칠 수 있다. 속한 엔티티의 저장과 삭제가 전해지는지는 관계의 매핑에 달렸다 | 엔티티는 저마다 연산을 받는다 |

{{< callout type="info" >}}
**용어 정리**
- **값 타입**: 엔티티의 상태를 이루는 것 가운데 엔티티도 아니고 엔티티에 대한 관계도 아닌 것의 타입. 이 장에서는 기본 타입, 임베디드 클래스, 이 둘의 컬렉션을 가리킨다
- **기본 타입**: 기본형과 래퍼 클래스, `String`, 날짜와 시간의 클래스, `enum`처럼 컬럼 하나에 매핑되는 타입
- **임베디드 클래스**: `@Embeddable`을 붙인 클래스. 값 여럿을 묶어 엔티티의 상태의 일부로 매핑하는 데 쓴다
- **임베디드 객체**: 임베디드 클래스의 객체. 자기 식별자가 없고 자기가 속한 엔티티의 상태의 일부다
- **`@Embedded`**: 필드의 값이 임베디드 객체라는 표시
- **`@AttributeOverride`**: 임베디드 클래스에서 정해진 매핑을 그 클래스를 쓰는 자리에서 바꾸는 애노테이션
- **불변 객체**: 만든 뒤에 상태를 바꿀 방법을 두지 않은 클래스의 객체. 값을 바꿀 때는 새 객체를 만들어 갈아 끼운다
- **값 타입 컬렉션**: 기본 타입의 값이나 임베디드 객체를 담는 컬렉션. `@ElementCollection`으로 표시한다
- **컬렉션 테이블**: 값 타입 컬렉션의 원소를 저장하는 테이블. 행마다 원소가 속한 엔티티의 기본 키를 가리키는 외래 키 컬럼이 있다. `@CollectionTable`로 정한다
- **`@OrderColumn`**: 리스트의 순서를 컬럼에 저장하고 구현체가 그 순서를 맞추게 하는 애노테이션
{{< /callout >}}
