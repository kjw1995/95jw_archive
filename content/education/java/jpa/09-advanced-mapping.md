---
title: "Chapter 09. 고급 매핑"
description: "클래스의 상속은 테이블에 그대로 옮겨지지 않아서 상속한 클래스들의 필드를 어느 테이블의 컬럼으로 둘지 정해야 한다는 것, 엔티티 매니저가 받는 기본 키는 객체 하나라는 것, 값을 테이블 하나에 모으면 행에 따라 쓰이지 않는 컬럼이 NULL로 남고 여러 테이블에 나누면 나뉜 값을 함께 읽거나 저장하는 데 테이블이 여럿 쓰인다는 것을 바탕으로 상속 매핑의 세 전략, 매핑만 물려주는 부모 클래스, 복합 키와 기본 키 클래스, 기본 키에 외래 키가 든 관계, 조인 테이블과 보조 테이블을 정리한다"
summary: "상속 매핑의 세 전략, 매핑만 물려주는 부모 클래스, 복합 키, 식별 관계, 조인 테이블과 보조 테이블"
date: 2025-12-25
weight: 9
---

상품에는 앨범과 책이 있다. 둘 다 이름이 있고, 앨범에는 가수가, 책에는 저자가 있다. 클래스로는 `Item`을 상속한 `Album`과 `Book`으로 나타낸다. 이 상속은 테이블에 그대로 옮겨지지 않는다. 장바구니에 담긴 줄은 장바구니의 번호와 줄의 번호 둘을 합쳐야 하나로 정해진다. 그런데 엔티티를 찾는 `find`가 받는 키는 객체 하나다. 이 장의 예에서는 이런 일이 일어난다. 상품을 테이블 하나에 모으면 책의 행에서 가수 컬럼이 비고, 부모와 자식의 테이블을 나누어 기본 키로 이으면 앨범 하나를 저장하는 데 INSERT가 둘 나간다. 줄 하나를 찾으려면 두 번호를 묶은 객체를 만들어 넘긴다. 줄의 기본 키 가운데 장바구니의 번호를 장바구니와의 관계로 매핑하면, 그 번호는 줄이 가리키는 장바구니에서 나온다. 세 일을 이해하려면 클래스의 필드가 어느 테이블의 컬럼이 되는지, 엔티티 매니저가 엔티티를 무엇으로 가려내는지 알아야 한다. JPA는 객체와 테이블 사이의 매핑을 적어 두면 그에 따라 객체를 테이블에 저장하고 꺼내 주는 자바의 표준이고, 명세대로 일하는 라이브러리를 구현체라 한다. 엔티티는 JPA가 테이블의 행으로 저장하도록 지정한 클래스와 그 객체다. 엔티티 사이의 관계는 객체에서는 참조로, 테이블에서는 다른 행의 기본 키를 담은 외래 키 컬럼으로 나타낸다. 이 장은 상속한 클래스를 테이블에 매핑하는 방법, 컬럼 여럿으로 된 기본 키, 기본 키에 외래 키가 든 관계, 관계나 값을 다른 테이블에 두는 매핑을 다룬다. 기본 키의 값을 만들어 내는 방법, 관계의 대상을 언제 읽어 오는지, 쿼리 언어, 컬럼 여럿으로 된 외래 키는 다루지 않는다. 자바 예는 `import`를 줄였다. 원리는 셋이다.

첫째, **클래스의 상속은 테이블에 그대로 옮겨지지 않아서, 상속한 클래스들의 필드를 어느 테이블의 컬럼으로 둘지 정해야 한다.** 모두를 테이블 하나에 둘 수도 있고, 객체를 만들 수 있는 클래스마다 테이블을 둘 수도 있고, 부모의 필드와 자식의 필드를 다른 테이블에 두고 기본 키로 이을 수도 있다. 부모를 엔티티로 삼지 않고 필드와 매핑만 자식에게 물려주게 할 수도 있다.

둘째, **엔티티 매니저가 받는 기본 키는 객체 하나다.** `find`는 엔티티 클래스와 이 객체를 받아 엔티티를 찾는다. 기본 키가 컬럼 여럿이면 그 값들을 묶은 클래스가 있어야 하고, 그 클래스의 두 객체는 담은 값이 같으면 같은 키여야 한다. 기본 키의 일부를 다른 엔티티와의 관계로 매핑하면, 그 부분의 값은 관계가 가리키는 엔티티의 기본 키에서 나온다.

셋째, **값을 테이블 하나에 모으면 행에 따라 쓰이지 않는 컬럼이 NULL로 남고, 여러 테이블에 나누면 나뉜 값을 함께 읽거나 저장하는 데 테이블이 여럿 쓰인다.** 상속한 클래스들을 한 테이블에 둘지 나눌지, 관계를 외래 키 컬럼에 둘지 다른 테이블에 둘지가 이 둘 사이의 선택이다.

---

## 1. 상속한 클래스와 테이블

```text
┌─────────── 상품의 클래스 ────────────┐
│ Item             id, name            │
│ Album  (Item을 상속)  artist         │
│ Book   (Item을 상속)  author         │
└──────────────────────────────────────┘
```

`Album`과 `Book`은 `Item`을 상속한다. `id`와 `name`은 `Item`에 있고, `artist`는 `Album`에, `author`는 `Book`에 있다. 이 상속은 테이블에 그대로 옮겨지지 않으므로 이 필드들을 어느 테이블의 컬럼으로 둘지 정해야 한다. 첫째 원리다. 명세는 그 방법을 **상속 매핑 전략** 셋으로 정해 둔다.

| 전략 | `InheritanceType` | 테이블 | 왜 |
|:----|:----|:----|:---|
| 단일 테이블 | `SINGLE_TABLE` | 계층 전체에 하나. 모든 클래스의 컬럼을 담는다 | 행 하나가 객체 하나이고, 어느 클래스의 행인지는 컬럼 하나에 적는다 |
| 클래스마다 테이블 | `TABLE_PER_CLASS` | 객체를 만들 수 있는 클래스마다 하나. 물려받은 필드의 컬럼도 담는다 | 테이블 하나가 클래스 하나의 객체를 통째로 담는다 |
| 조인 | `JOINED` | 부모 클래스에 하나, 자식 클래스마다 하나. 자식의 테이블은 자기 필드의 컬럼과 기본 키만 담는다 | 함께 가진 값은 한 곳에 두고, 자식의 행을 기본 키로 부모의 행에 잇는다 |

세 전략 모두에서 부모 클래스 `Item`은 엔티티다. 그래서 `Item` 타입으로 찾을 수 있고, 찾은 결과는 `Album`이나 `Book`의 객체다. 다른 엔티티가 `Item` 타입의 필드로 앨범이나 책을 가리킬 수도 있다. 전략은 계층의 맨 위 엔티티 클래스에 `@Inheritance`로 적는다. 적지 않으면 단일 테이블 전략이다. 한 계층 안에서 전략을 섞어 쓰는 것은 명세가 구현체에 요구하지 않는다.

엔티티를 저장하고 찾는 창구가 **엔티티 매니저**이고, 엔티티 매니저는 **엔티티 매니저 팩토리**에서 만든다. 엔티티 매니저가 맡아 둔 엔티티 객체의 모음을 **영속성 컨텍스트**라 한다. `persist`는 넘긴 새 엔티티를 영속성 컨텍스트에 등록하고, `find`는 엔티티 클래스와 기본 키로 엔티티를 찾는다. 등록과 수정과 삭제를 데이터베이스에 보내는 일을 **플러시**라 한다. 플러시는 커밋할 때와 `flush()`를 부를 때 일어나고, 구현체는 그 밖의 때에도 변경을 보낼 수 있다. 영속성 컨텍스트에 있는 엔티티의 이름 같은 값을 바꾸면 `persist`를 다시 부르지 않아도 플러시할 때 그 변경이 데이터베이스에 반영된다. 이 장의 예는 애플리케이션이 엔티티 매니저를 직접 만들고, 엔티티 매니저에서 얻은 `EntityTransaction`으로 트랜잭션도 직접 시작하고 끝내는 방식이다. 이 방식에서는 커밋한 뒤에도 영속성 컨텍스트가 유지된다. 영속성 컨텍스트에는 같은 엔티티를 나타내는 객체가 하나만 있다. 찾는 엔티티가 영속성 컨텍스트에 있으면 `find`는 그 객체를 돌려준다. `clear()`는 영속성 컨텍스트를 비운다. 예는 저장한 엔티티를 다시 찾기 전에 `clear()`를 부른다. 이 장의 조각에서 `emf`는 엔티티 매니저 팩토리이고, `em`은 `emf.createEntityManager()`로 새로 만든 엔티티 매니저이며, `tx`는 `em.getTransaction()`으로 얻은 `EntityTransaction`이다. `em`과 `tx`를 쓰는 조각은 `tx.begin()`을 불러 둔 데서 시작한다. 조각이 예외 없이 끝났는데 트랜잭션이 진행 중이면 조각 뒤에 커밋한다고 본다. 조각마다 테이블을 새로 만들고, 새 엔티티 매니저 팩토리와 새 엔티티 매니저로 시작한다. 앞에서 정의한 클래스와 테이블은 뒤의 예에서도 이어 쓰고, 같은 이름으로 다시 정의하면 그 뒤부터는 새 정의를 쓴다. 예의 엔티티는 기본 키의 값을 코드가 넣고, 새로 만든 엔티티는 저마다 `persist`로 등록한다.

`// SQL:` 주석은 바로 위 문장을 실행하는 동안 데이터베이스로 나가는 SQL의 종류와 테이블을 적은 것이다. 쉼표로 이은 것은 그 차례로 나가는 SQL이고, `없음`은 나가는 SQL이 없다는 뜻이다. SELECT 하나가 테이블 여럿을 읽으면 테이블 이름을 `JOIN`이나 `UNION`으로 이어 적는다. 주석의 `JOIN`은 테이블을 조인한다는 뜻으로만 쓰고, 조인의 종류는 나타내지 않는다. 이 주석은 한 구현체가 보내는 SQL을 적은 것이다. SQL의 수와 모양, 나가는 때와 순서는 구현체에 따라 다를 수 있다. 트랜잭션을 커밋하거나 롤백하는 일 자체는 이 주석에 적지 않는다.

### 테이블 하나에 모을 때

```sql
CREATE TABLE ITEM (
  ID BIGINT PRIMARY KEY,
  DTYPE VARCHAR(31) NOT NULL,
  NAME VARCHAR(100),
  ARTIST VARCHAR(100),
  AUTHOR VARCHAR(100)
);
```

```java
@Entity
@Inheritance(strategy =
    InheritanceType.SINGLE_TABLE)
@DiscriminatorColumn(name = "DTYPE")
public abstract class Item {
  @Id
  private Long id;

  private String name;

  protected Item() {}

  protected Item(Long id, String name) {
    this.id = id;
    this.name = name;
  }

  public String getName() {
    return name;
  }

  public void setName(String name) {
    this.name = name;
  }
}
```

```java
@Entity
public class Album extends Item {
  private String artist;

  protected Album() {}

  public Album(Long id, String name,
      String artist) {
    super(id, name);
    this.artist = artist;
  }

  public String getArtist() {
    return artist;
  }
}
```

```java
@Entity
public class Book extends Item {
  private String author;

  protected Book() {}

  public Book(Long id, String name,
      String author) {
    super(id, name);
    this.author = author;
  }

  public String getAuthor() {
    return author;
  }
}
```

```java
em.persist(
    new Album(1L, "여름", "김가수"));
em.persist(
    new Book(2L, "자바", "이저자"));
tx.commit();
// SQL: INSERT ITEM, INSERT ITEM

tx.begin();
em.clear();
Item found = em.find(Item.class, 1L);
// SQL: SELECT ITEM
Album album = (Album) found;
// album.getArtist()는 "김가수"
Album again = em.find(Album.class, 1L);
// SQL: 없음
boolean same = again == found;
// same은 true
Album none = em.find(Album.class, 2L);
// SQL: SELECT ITEM
// none은 null
```

`@Entity`는 이 클래스를 엔티티로 지정하고, `@Id`는 기본 키가 되는 필드를 표시한다. 이 장의 예는 매핑을 필드에 적는다. 엔티티의 이름을 따로 적지 않으면 패키지 이름을 뺀 클래스 이름이 쓰인다. 테이블의 이름을 따로 적지 않으면 엔티티의 이름이, 컬럼의 이름을 따로 적지 않으면 필드의 이름이 쓰이고, 다른 이름은 `@Table`과 `@Column`의 `name`에 적는다. SQL 표준에서 따옴표로 감싸지 않은 이름은 대소문자를 가리지 않으므로, 이 규칙을 따르는 데이터베이스에서는 `Item`과 `ITEM`, `name`과 `NAME`이 저마다 같은 이름이다.

`Item`은 추상 클래스다. 추상 클래스도 엔티티가 될 수 있고, 추상 클래스인 엔티티로 찾으면 그 자식 클래스의 객체가 나온다. 부모 엔티티가 추상 클래스가 아니면 부모 클래스의 객체도 저장할 수 있다. 기본 키는 엔티티의 상속 계층에서 한 번만 정의한다. 예에서는 맨 위 엔티티인 `Item`에 적고, `Album`과 `Book`은 그 `id`를 물려받는다. 그래서 앨범 1번은 `Item`으로 찾든 `Album`으로 찾든 같은 엔티티이고, 예에서 `Album`으로 다시 찾는 `find`는 SQL 없이 앞에서 찾은 객체를 돌려준다. 단일 테이블 전략에서 `Album`과 `Book`은 자기 테이블이 없고 `Item`의 테이블인 `ITEM`에 저장된다. 그래서 두 INSERT가 모두 `ITEM`으로 나간다.

한 테이블에 두 클래스의 행이 섞여 있으므로, 행마다 어느 클래스의 것인지 적어 두는 컬럼이 있어야 한다. 이 컬럼이 **구분 컬럼**이다. `@DiscriminatorColumn`은 구분 컬럼의 이름을 정한다. 적지 않아도 단일 테이블 전략은 `DTYPE`이라는 이름의 문자열 컬럼을 구분 컬럼으로 쓴다. 구분 컬럼에 들어가는 값은 클래스마다 `@DiscriminatorValue`로 정한다. 적지 않으면 구현체가 정하는데, 구분 컬럼이 문자열이면 그 값은 엔티티의 이름이다. 예에서 앨범의 행에는 `Album`이, 책의 행에는 `Book`이 들어간다. `find(Item.class, 1L)`은 `ITEM`의 행 하나를 읽고, 구현체는 구분 컬럼의 값을 보고 `Album`의 객체를 만든다. 2번 행은 책의 행이므로 `find(Album.class, 2L)`은 `null`을 돌려준다.

저장도 찾기도 테이블 하나로 끝난다. 대신 책의 행에서 `ARTIST`는 NULL이고, 앨범의 행에서 `AUTHOR`는 NULL이다. 자식 클래스의 필드에 대응하는 컬럼은 다른 클래스의 행에서 쓰이지 않으므로 NULL을 받아야 한다. 앨범에는 가수가 있어야 한다는 규칙을 `ARTIST`의 NOT NULL 제약으로는 걸 수 없다. 자식 클래스가 늘면 행마다 비는 컬럼도 는다. 셋째 원리다.

### 클래스마다 테이블을 둘 때

```sql
CREATE TABLE ALBUM (
  ID BIGINT PRIMARY KEY,
  NAME VARCHAR(100),
  ARTIST VARCHAR(100) NOT NULL
);
CREATE TABLE BOOK (
  ID BIGINT PRIMARY KEY,
  NAME VARCHAR(100),
  AUTHOR VARCHAR(100) NOT NULL
);
```

```java
@Entity
@Inheritance(strategy =
    InheritanceType.TABLE_PER_CLASS)
public abstract class Item {
  @Id
  private Long id;

  private String name;

  protected Item() {}

  protected Item(Long id, String name) {
    this.id = id;
    this.name = name;
  }

  public String getName() {
    return name;
  }

  public void setName(String name) {
    this.name = name;
  }
}
```

```java
em.persist(
    new Album(1L, "여름", "김가수"));
em.persist(
    new Book(2L, "자바", "이저자"));
tx.commit();
// SQL: INSERT ALBUM, INSERT BOOK

tx.begin();
em.clear();
Album album = em.find(Album.class, 1L);
// SQL: SELECT ALBUM
em.clear();
Item found = em.find(Item.class, 2L);
// SQL: SELECT ALBUM UNION BOOK
Book book = (Book) found;
// book.getAuthor()는 "이저자"
```

`Album`과 `Book`의 정의는 그대로이고 `Item`의 전략만 다르다. 테이블은 객체를 만들 수 있는 클래스마다 하나다. `Item`은 추상 클래스여서 이 매핑은 `ITEM` 테이블을 쓰지 않고, 물려받은 `name`의 컬럼이 `ALBUM`에도 `BOOK`에도 있다. 앨범 하나는 `ALBUM`의 행 하나여서 저장도, `Album`으로 찾는 일도 테이블 하나로 끝난다. 테이블마다 한 클래스의 행만 있으므로 `ARTIST`에 NOT NULL을 걸 수 있고, 구분 컬럼도 없다. 행이 놓인 테이블이 그 행의 클래스다.

부모 타입으로 찾을 때가 다르다. 2번 상품이 어느 테이블에 있는지는 기본 키만으로는 알 수 없다. 예의 구현체는 `find(Item.class, 2L)`에서 두 테이블을 UNION으로 묶은 SELECT 하나를 보낸다. 자식 클래스가 늘면 찾을 곳이 되는 테이블도 는다. 상품들의 값이 테이블 여럿에 나뉘어 있어서, 상품으로 찾는 일에 테이블이 여럿 쓰이는 것이다. 셋째 원리다.

상품의 기본 키가 테이블 둘에 나뉘어 있다는 점도 다르다. 앨범 1번과 책 1번이 함께 있으면 `Item` 1번이 둘이 되는데, 테이블마다 따로 있는 기본 키 제약은 이것을 막지 못한다. 키가 테이블 사이에서도 겹치지 않게 하는 일은 키를 만드는 쪽의 몫이다. 외래 키 제약은 테이블 하나를 가리키므로, 다른 테이블에서 상품을 가리키는 컬럼에는 외래 키 제약을 걸 수도 없다. 명세가 모든 구현체에 요구하는 전략은 단일 테이블과 조인 둘이고, 이 전략을 지원할지는 구현체의 선택이다.

### 부모와 자식의 테이블을 나눌 때

```sql
CREATE TABLE ITEM (
  ID BIGINT PRIMARY KEY,
  DTYPE VARCHAR(31) NOT NULL,
  NAME VARCHAR(100)
);
CREATE TABLE ALBUM (
  ID BIGINT PRIMARY KEY,
  ARTIST VARCHAR(100) NOT NULL,
  FOREIGN KEY (ID)
    REFERENCES ITEM (ID)
);
CREATE TABLE BOOK (
  ID BIGINT PRIMARY KEY,
  AUTHOR VARCHAR(100) NOT NULL,
  FOREIGN KEY (ID)
    REFERENCES ITEM (ID)
);
```

```java
@Entity
@Inheritance(strategy =
    InheritanceType.JOINED)
@DiscriminatorColumn(name = "DTYPE")
public abstract class Item {
  @Id
  private Long id;

  private String name;

  protected Item() {}

  protected Item(Long id, String name) {
    this.id = id;
    this.name = name;
  }

  public String getName() {
    return name;
  }

  public void setName(String name) {
    this.name = name;
  }
}
```

```java
em.persist(
    new Album(1L, "여름", "김가수"));
tx.commit();
// SQL: INSERT ITEM, INSERT ALBUM

tx.begin();
em.clear();
Album album = em.find(Album.class, 1L);
// SQL: SELECT ALBUM JOIN ITEM
album.setName("가을");
tx.commit();
// SQL: UPDATE ITEM

tx.begin();
em.clear();
Item found = em.find(Item.class, 1L);
// SQL: SELECT ITEM JOIN ALBUM JOIN BOOK
// found.getName()은 "가을"
```

`name`의 컬럼은 부모의 테이블 `ITEM`에, `artist`의 컬럼은 자식의 테이블 `ALBUM`에 있다. 자식 테이블의 기본 키는 부모 테이블의 기본 키를 가리키는 외래 키이기도 하다. 같은 기본 키를 가진 `ITEM`의 행 하나와 `ALBUM`의 행 하나가 합쳐져 앨범 하나가 된다. 자식 테이블의 기본 키 컬럼은 이름을 적지 않으면 부모 테이블의 기본 키 컬럼과 같은 이름이고, 다른 이름은 자식 클래스에 `@PrimaryKeyJoinColumn`으로 적는다.

앨범 하나의 값이 두 테이블에 나뉘어 있으므로, 앨범 하나를 저장하려면 두 테이블에 행을 하나씩 넣는다. 예에서 INSERT가 둘 나가고, 예의 구현체는 `Album`으로 찾을 때 두 테이블을 조인해서 읽는다. `name`을 바꾸면 그 값이 저장되는 `ITEM`에 변경이 반영된다. 예의 구현체는 이름만 바꾸었을 때 `ITEM`으로만 UPDATE를 보낸다. `Item`으로 찾으면 찾는 상품이 앨범인지 책인지는 행을 읽어야 알 수 있다. 예의 구현체는 어느 쪽이든 그 값을 읽을 수 있도록 자식 테이블을 모두 조인한 SELECT 하나를 보낸다. 나뉜 값을 함께 읽고 저장하는 데 테이블이 여럿 쓰이는 대신, 어느 테이블에도 쓰이지 않는 컬럼이 없고 `ARTIST`에 NOT NULL을 걸 수 있다. 셋째 원리다.

조인 전략에서는 어느 자식 테이블에 행이 있는지로도 클래스를 알 수 있다. `@DiscriminatorColumn`을 적지 않았을 때 구분 컬럼을 쓰는지는 구현체에 따라 다르다. 예는 `@DiscriminatorColumn`을 적어 `ITEM`에 구분 컬럼을 둔다.

| 전략 | 앨범 하나의 값이 놓이는 곳 | 예에서 `Item`으로 찾을 때 읽는 테이블 | 자식의 컬럼에 NOT NULL | 왜 |
|:----|:----|:----|:----|:---|
| 단일 테이블 | `ITEM`의 행 하나 | `ITEM` | 걸 수 없다 | 모든 클래스의 행이 한 테이블에 있어, 다른 클래스의 행에서는 그 컬럼이 빈다 |
| 클래스마다 테이블 | `ALBUM`의 행 하나 | `ALBUM`과 `BOOK` | 걸 수 있다 | 테이블마다 한 클래스의 행만 있고, 부모 타입의 행은 여러 테이블에 흩어져 있다 |
| 조인 | `ITEM`의 행 하나와 `ALBUM`의 행 하나 | `ITEM`, `ALBUM`, `BOOK` | 걸 수 있다 | 함께 가진 값과 클래스마다 다른 값이 다른 테이블에 있다 |

---

## 2. 테이블 없이 매핑만 물려줄 때

회원과 판매자는 번호와 이름을 똑같이 가진다. 두 필드를 부모 클래스 하나에 모으고 싶지만, 회원과 판매자를 한 타입으로 묶어 찾거나 가리킬 일은 없다. 1절의 상속 매핑에서는 부모도 엔티티여서 부모 타입으로 찾거나 가리킬 수 있다. `@MappedSuperclass`는 부모를 엔티티로 삼지 않고, 부모에 적은 필드와 매핑만 자식 엔티티에 물려준다.

```sql
CREATE TABLE MEMBER (
  ID BIGINT PRIMARY KEY,
  NAME VARCHAR(100),
  EMAIL VARCHAR(100)
);
CREATE TABLE SELLER (
  ID BIGINT PRIMARY KEY,
  SHOP_NAME VARCHAR(100),
  PHONE VARCHAR(100)
);
```

```java
@MappedSuperclass
public abstract class Base {
  @Id
  private Long id;

  private String name;

  protected Base() {}

  protected Base(Long id, String name) {
    this.id = id;
    this.name = name;
  }

  public Long getId() {
    return id;
  }

  public String getName() {
    return name;
  }
}
```

```java
@Entity
public class Member extends Base {
  private String email;

  protected Member() {}

  public Member(Long id, String name,
      String email) {
    super(id, name);
    this.email = email;
  }
}
```

```java
@Entity
@AttributeOverride(
    name = "name",
    column =
        @Column(name = "SHOP_NAME"))
public class Seller extends Base {
  private String phone;

  protected Seller() {}

  public Seller(Long id, String name,
      String phone) {
    super(id, name);
    this.phone = phone;
  }
}
```

```java
em.persist(new Member(
    1L, "kim", "kim@a.test"));
em.persist(new Seller(
    1L, "책방", "02-000-0000"));
tx.commit();
// SQL: INSERT MEMBER, INSERT SELLER

tx.begin();
em.clear();
Seller found =
    em.find(Seller.class, 1L);
// SQL: SELECT SELLER
// found.getName()은 "책방"
```

`Base`에 대응하는 테이블은 없다. `Base`에 적은 `id`와 `name`은 `Member`의 테이블에도 `Seller`의 테이블에도 컬럼으로 들어간다. 기본 키도 이렇게 물려줄 수 있다. 물려받은 `name`처럼 값 하나를 담는 필드나 기본 키 필드의 컬럼을 자식에서 다르게 하려면 `@AttributeOverride`에 필드의 이름과 새 컬럼을 적는다. 예에서 `Seller`의 `name`은 `SHOP_NAME` 컬럼에 저장된다. 회원 1번과 판매자 1번은 서로 다른 엔티티의 1번이어서 부딪치지 않는다.

`Base`는 엔티티가 아니다. `find`의 첫 인자는 엔티티 클래스여야 하므로 `em.find(Base.class, 1L)`은 `IllegalArgumentException`을 던진다. 명세는 이런 클래스를 쿼리의 대상으로 삼거나 엔티티 매니저의 인자로 넘기지 못하게 한다. 관계의 대상은 엔티티이므로, 다른 엔티티가 `Base` 타입의 필드로 관계를 맺을 수도 없다. 부모를 엔티티로 두는 1절의 매핑과 갈리는 점이 이것이다.

| 부모 클래스 | 부모의 필드가 저장되는 곳 | 부모 타입으로 찾기 | 왜 |
|:----|:----|:----|:---|
| 엔티티 (`@Entity`) | 상속 매핑 전략이 정한 테이블 | 된다 | 부모도 엔티티여서, 구현체가 행마다 클래스를 가려 객체를 만든다 |
| 매핑만 물려주는 클래스 (`@MappedSuperclass`) | 자식 엔티티의 테이블 | 안 된다 | 엔티티가 아니고 대응하는 테이블이 없다 |
| 두 애노테이션이 모두 없는 클래스 | 저장되지 않는다 | 안 된다 | 엔티티로도, 매핑만 물려주는 클래스로도 지정하지 않은 부모의 필드는 저장할 상태로 치지 않는다 |

부모를 엔티티로 삼지 않아도 물려받은 필드를 어느 테이블의 컬럼으로 둘지는 정해진다. 자식 엔티티의 테이블이다. 첫째 원리다. 이것은 1절의 상속 매핑 전략과는 별개여서, 전략을 적은 엔티티 계층의 위에 이런 클래스를 둘 수도 있다.

---

## 3. 기본 키가 컬럼 여럿일 때

```sql
CREATE TABLE CART_LINE (
  CART_ID BIGINT NOT NULL,
  LINE_NO INT NOT NULL,
  QUANTITY INT NOT NULL,
  PRIMARY KEY (CART_ID, LINE_NO)
);
```

장바구니의 줄은 장바구니의 번호 `CART_ID`와 그 안에서의 줄 번호 `LINE_NO`를 합쳐야 행 하나가 정해진다. 컬럼 여럿으로 된 기본 키를 **복합 키**라 한다.

`find`는 엔티티 클래스와 기본 키 둘을 받고, 기본 키는 객체 하나다. 영속성 컨텍스트에는 같은 엔티티를 나타내는 객체가 하나만 있다. 같은 엔티티 클래스 안에서는 기본 키로 객체를 가려내고, 상속한 엔티티들은 계층 전체에서 기본 키를 함께 쓴다. 둘째 원리다. 컬럼 하나로 된 기본 키는 `Long` 같은 값 하나가 그 객체다. 복합 키는 값들을 묶은 객체가 있어야 하고, 그 객체의 클래스를 **기본 키 클래스**라 한다. 명세는 기본 키 클래스에 다음을 요구한다.

| 조건 | 왜 |
|:----|:---|
| `public` 클래스이고 인자 없는 `public` 생성자가 있다 | 구현체가 키 객체를 만들 수 있어야 한다 |
| `Serializable`을 구현한다 | 명세가 정한 조건이다. 직렬화할 수 있는 객체는 그 상태를 바이트로 옮겨 보내거나 보관할 수 있다 |
| `equals`와 `hashCode`를 담은 값으로 정의한다 | `find`에 서로 다른 키 객체를 넘겨도 담은 값이 같으면 같은 키를 나타내야 한다 |

`equals`가 두 키를 같다고 하는 것은 데이터베이스가 그 컬럼들의 값을 같다고 하는 것과 맞아야 한다. 복합 키를 매핑하는 방법은 둘이다.

| 방법 | 기본 키 클래스 | 엔티티 클래스 | 왜 |
|:----|:----|:----|:---|
| `@IdClass` | 매핑을 적지 않은 클래스. 필드의 이름이 엔티티의 `@Id` 필드와 같다 | `@Id` 필드가 여럿이고, 컬럼은 엔티티에 적는다 | 키의 값이 엔티티의 필드로 하나씩 드러난다 |
| `@EmbeddedId` | `@Embeddable`을 붙인 클래스. 컬럼을 여기에 적는다 | `@EmbeddedId` 필드 하나 | 키가 엔티티 안에서도 객체 하나다 |

### 키의 값을 엔티티의 필드로 둘 때

```java
public class CartLineId
    implements java.io.Serializable {
  private Long cartId;
  private int lineNo;

  public CartLineId() {}

  public CartLineId(
      Long cartId, int lineNo) {
    this.cartId = cartId;
    this.lineNo = lineNo;
  }

  @Override
  public boolean equals(Object o) {
    return o instanceof CartLineId k
        && lineNo == k.lineNo
        && Objects.equals(
            cartId, k.cartId);
  }

  @Override
  public int hashCode() {
    return Objects.hash(cartId, lineNo);
  }
}
```

```java
@Entity
@Table(name = "CART_LINE")
@IdClass(CartLineId.class)
public class CartLine {
  @Id
  @Column(name = "CART_ID")
  private Long cartId;

  @Id
  @Column(name = "LINE_NO")
  private int lineNo;

  private int quantity;

  protected CartLine() {}

  public CartLine(Long cartId,
      int lineNo, int quantity) {
    this.cartId = cartId;
    this.lineNo = lineNo;
    this.quantity = quantity;
  }

  public int getQuantity() {
    return quantity;
  }
}
```

```java
em.persist(new CartLine(1L, 1, 3));
tx.commit();
// SQL: INSERT CART_LINE

tx.begin();
em.clear();
CartLine found = em.find(
    CartLine.class,
    new CartLineId(1L, 1));
// SQL: SELECT CART_LINE
// found.getQuantity()는 3
CartLine again = em.find(
    CartLine.class,
    new CartLineId(1L, 1));
// SQL: 없음
boolean same = again == found;
// same은 true
```

`@IdClass`는 엔티티 클래스에 붙이고 기본 키 클래스를 적는다. 엔티티에는 키의 컬럼마다 `@Id` 필드가 있고, 기본 키 클래스에는 같은 이름의 필드가 있다. 이 예처럼 `@Id` 필드가 값을 담는 필드이면 타입도 같다. 엔티티를 만들 때는 키의 값을 필드에 하나씩 넣고, 찾을 때는 두 값을 묶은 `CartLineId` 객체를 만들어 넘긴다.

두 `find`에 넘긴 키는 서로 다른 객체이고 담은 값이 같다. 둘째 `find`는 SQL을 보내지 않고 첫째와 같은 엔티티 객체를 돌려준다. 영속성 컨텍스트에 그 키의 엔티티가 들어 있기 때문이다. 담은 값이 같은 두 키 객체는 같은 키를 나타낸다. 명세는 기본 키 클래스가 이 같음을 `equals`와 `hashCode`로 나타내도록 한다.

### 키를 객체 하나로 둘 때

```java
@Embeddable
public class CartLineId
    implements java.io.Serializable {
  @Column(name = "CART_ID")
  private Long cartId;

  @Column(name = "LINE_NO")
  private int lineNo;

  public CartLineId() {}

  public CartLineId(
      Long cartId, int lineNo) {
    this.cartId = cartId;
    this.lineNo = lineNo;
  }

  public Long getCartId() {
    return cartId;
  }

  @Override
  public boolean equals(Object o) {
    return o instanceof CartLineId k
        && lineNo == k.lineNo
        && Objects.equals(
            cartId, k.cartId);
  }

  @Override
  public int hashCode() {
    return Objects.hash(cartId, lineNo);
  }
}
```

```java
@Entity
@Table(name = "CART_LINE")
public class CartLine {
  @EmbeddedId
  private CartLineId id;

  private int quantity;

  protected CartLine() {}

  public CartLine(
      CartLineId id, int quantity) {
    this.id = id;
    this.quantity = quantity;
  }

  public CartLineId getId() {
    return id;
  }
}
```

```java
CartLineId key = new CartLineId(1L, 1);
em.persist(new CartLine(key, 3));
tx.commit();
// SQL: INSERT CART_LINE

tx.begin();
em.clear();
CartLine found = em.find(
    CartLine.class,
    new CartLineId(1L, 1));
// SQL: SELECT CART_LINE
// found.getId().getCartId()는 1
```

`@Embeddable`은 이 클래스의 객체가 엔티티의 한 부분으로 그 엔티티의 테이블에 저장된다는 표시다. 컬럼은 기본 키 클래스의 필드에 적고, 엔티티에는 `@EmbeddedId`를 붙인 필드 하나를 둔다. 테이블도, `find`에 넘기는 키도 앞의 매핑과 같다. 다른 것은 엔티티 안에서 키가 놓인 모양이다. 앞의 매핑에서는 키의 값이 엔티티의 필드 둘이고, 이 매핑에서는 키 객체 하나가 엔티티의 필드다.

{{< callout type="warning" >}}
엔티티의 기본 키 값은 바꾸지 않는다. 명세는 애플리케이션이 기본 키의 값을 바꾸는 것을 허용하지 않고, 바꾸었을 때의 동작도 정하지 않는다. 기본 키 클래스의 객체에 든 값도 마찬가지다.
{{< /callout >}}

---

## 4. 기본 키에 외래 키가 들어 있을 때

```text
┌─────── 줄의 기본 키와 외래 키 ───────┐
│ 식별 관계                            │
│ 기본 키  (CART_ID, LINE_NO)          │
│ 외래 키  CART_ID ──▶ CART.ID         │
├──────────────────────────────────────┤
│ 비식별 관계                          │
│ 기본 키  (ID)                        │
│ 외래 키  CART_ID ──▶ CART.ID         │
└──────────────────────────────────────┘
```

줄은 장바구니에 속한다. `CART_LINE.CART_ID`는 줄의 기본 키의 한 부분이면서 장바구니의 기본 키를 가리키는 외래 키다. 기본 키에 다른 테이블을 가리키는 외래 키가 들어 있는 관계를 **식별 관계**라 하고, 외래 키가 기본 키 밖에 있는 관계를 **비식별 관계**라 한다.

```sql
CREATE TABLE CART (
  ID BIGINT PRIMARY KEY,
  OWNER VARCHAR(100)
);
CREATE TABLE CART_LINE (
  CART_ID BIGINT NOT NULL,
  LINE_NO INT NOT NULL,
  QUANTITY INT NOT NULL,
  PRIMARY KEY (CART_ID, LINE_NO),
  FOREIGN KEY (CART_ID)
    REFERENCES CART (ID)
);
```

```java
@Entity
public class Cart {
  @Id
  private Long id;

  private String owner;

  protected Cart() {}

  public Cart(Long id, String owner) {
    this.id = id;
    this.owner = owner;
  }

  public String getOwner() {
    return owner;
  }
}
```

3절의 `@EmbeddedId` 매핑에 장바구니를 가리키는 참조 `cart`를 더하면, `CART_ID`가 키 객체의 `cartId`에도 대응하고 `cart`의 외래 키 컬럼이기도 하다. 두 값을 따로 넣으면 서로 어긋날 수 있다. `@MapsId`는 관계 필드에 붙여서, 이 관계의 외래 키가 기본 키의 어느 속성에 해당하는지를 적는다. 그러면 그 컬럼은 관계가 매핑하고, 기본 키의 그 속성은 관계에서 값을 얻는다. 둘째 원리다.

```java
@Entity
@Table(name = "CART_LINE")
public class CartLine {
  @EmbeddedId
  private CartLineId id;

  @MapsId("cartId")
  @ManyToOne
  @JoinColumn(name = "CART_ID")
  private Cart cart;

  private int quantity;

  protected CartLine() {}

  public CartLine(Cart cart, int lineNo,
      int quantity) {
    this.id =
        new CartLineId(null, lineNo);
    this.cart = cart;
    this.quantity = quantity;
  }

  public CartLineId getId() {
    return id;
  }

  public Cart getCart() {
    return cart;
  }
}
```

```java
Cart cart = new Cart(1L, "kim");
CartLine line =
    new CartLine(cart, 1, 3);
em.persist(cart);
em.persist(line);
tx.commit();
// SQL: INSERT CART, INSERT CART_LINE
// line.getId().getCartId()는 1

tx.begin();
em.clear();
CartLine found = em.find(
    CartLine.class,
    new CartLineId(1L, 1));
// SQL: SELECT CART_LINE JOIN CART
// found.getCart().getOwner()는 "kim"
```

`@ManyToOne`은 이 필드가 다른 엔티티 하나를 가리키고, 그 하나를 이쪽 엔티티 여럿이 가리킬 수 있다는 표시다. `@JoinColumn`의 `name`은 외래 키 컬럼의 이름이다. `@MapsId("cartId")`는 이 관계의 외래 키가 기본 키 클래스의 `cartId` 속성에 해당한다는 표시다. `@MapsId`에는 키 객체의 필드 이름 `cartId`를 적고, `@JoinColumn`에는 테이블의 컬럼 이름 `CART_ID`를 적는다. `cartId`의 타입은 장바구니의 기본 키와 같은 `Long`이다. 기본 키 클래스는 3절의 `@Embeddable` 클래스 그대로다. 이 매핑에서 `CART_ID` 컬럼을 정하는 것은 관계의 `@JoinColumn`이다.

생성자는 키 객체의 `cartId`를 비워 두고 줄 번호만 넣는다. `CART_ID` 컬럼에 들어가는 값은 `cart` 참조가 가리키는 장바구니의 기본 키다. 예의 구현체에서는 커밋한 뒤 키 객체의 `cartId`에도 그 값이 들어 있다. 명세는 그 값이 키 객체에 채워지는 때를 정하지 않는다. 예의 구현체는 줄을 찾을 때 줄이 가리키는 장바구니도 조인해서 함께 읽는다. 명세는 애플리케이션이 키 객체의 그 속성에 넣은 값이 데이터베이스에 반영되지 않는다고 정한다. 컬럼의 값은 관계에서만 나온다. 기본 키의 한 부분이 관계에서 나오므로, 관계에 엔티티를 넣지 않은 줄은 저장할 수 없다. 기본 키 클래스를 `@IdClass`로 쓸 때는 `@MapsId` 대신 관계 필드에 `@Id`를 붙이고, 기본 키 클래스에 있는 같은 이름의 필드는 가리키는 엔티티의 기본 키 타입으로 둔다. 엔티티의 관계 필드가 `Cart cart`이면 기본 키 클래스의 필드는 `Long cart`다.

식별 관계와 비식별 관계는 테이블을 설계할 때 갈린다. 다음은 그림의 두 설계, 곧 장바구니의 번호와 줄 번호를 묶어 기본 키로 삼은 설계와 줄에 번호 하나를 따로 두어 기본 키로 삼은 설계를 견준 것이다.

| 견줄 것 | 식별 관계 | 비식별 관계 | 왜 |
|:----|:----|:----|:---|
| 줄의 기본 키 | 장바구니의 번호와 줄 번호 | 줄에 따로 둔 번호 | 식별 관계에서는 장바구니를 가리키는 외래 키가 줄의 기본 키에 들어간다 |
| 이 설계의 매핑 | `@EmbeddedId`와 `@MapsId`, 또는 `@IdClass`와 관계 필드의 `@Id` | `@Id` 필드 하나와 `@ManyToOne` | 앞의 설계에서는 관계가 복합 키의 한 부분을 정하고, 뒤의 설계에서는 기본 키와 관계가 따로 있다 |
| 줄을 다른 장바구니로 옮기기 | 같은 줄의 관계만 바꿀 수 없다. 옮긴 줄은 다른 기본 키를 가진 다른 엔티티다 | 줄의 기본 키를 그대로 두고 관계를 바꾼다 | 명세는 기본 키의 값을 바꾸는 것을 허용하지 않는다 |
| 장바구니 없는 줄 | 있을 수 없다 | 외래 키가 NULL을 받으면 있을 수 있다 | 기본 키의 컬럼은 NULL일 수 없다 |

---

## 5. 관계나 값을 다른 테이블에 둘 때

### 관계를 조인 테이블에 둘 때

사물함 하나는 회원 하나가 쓰고, 회원 하나는 사물함 여럿을 쓸 수 있다. 쓰는 회원이 없는 사물함도 있다. 회원은 2절의 `Member`다. 이 관계를 사물함 테이블의 외래 키 컬럼 `MEMBER_ID`로 나타내면, 쓰는 회원이 없는 사물함의 행에서 그 컬럼은 NULL이다. 관계를 담는 테이블을 따로 두면 쓰는 회원이 있는 사물함만 그 테이블에 행을 가진다. 두 테이블의 기본 키를 가리키는 외래 키 둘을 한 행에 담아 관계를 나타내는 테이블을 **조인 테이블**이라 한다.

```sql
CREATE TABLE LOCKER (
  ID BIGINT PRIMARY KEY
);
CREATE TABLE LOCKER_MEMBER (
  LOCKER_ID BIGINT PRIMARY KEY,
  MEMBER_ID BIGINT NOT NULL,
  FOREIGN KEY (LOCKER_ID)
    REFERENCES LOCKER (ID),
  FOREIGN KEY (MEMBER_ID)
    REFERENCES MEMBER (ID)
);
```

```java
@Entity
public class Locker {
  @Id
  private Long id;

  @ManyToOne
  @JoinTable(name = "LOCKER_MEMBER",
    joinColumns =
      @JoinColumn(name = "LOCKER_ID"),
    inverseJoinColumns =
      @JoinColumn(name = "MEMBER_ID"))
  private Member member;

  protected Locker() {}

  public Locker(
      Long id, Member member) {
    this.id = id;
    this.member = member;
  }

  public Member getMember() {
    return member;
  }
}
```

```java
Member kim = new Member(
    1L, "kim", "kim@a.test");
Locker used = new Locker(1L, kim);
Locker free = new Locker(2L, null);
em.persist(kim);
em.persist(used);
em.persist(free);
tx.commit();
// SQL: INSERT MEMBER, INSERT LOCKER,
//      INSERT LOCKER_MEMBER,
//      INSERT LOCKER

tx.begin();
em.clear();
Locker found =
    em.find(Locker.class, 2L);
// SQL: SELECT LOCKER JOIN LOCKER_MEMBER
//      JOIN MEMBER
// found.getMember()는 null
```

`@JoinColumn` 자리에 `@JoinTable`을 적으면 관계가 조인 테이블에 저장된다. `name`은 조인 테이블의 이름이고, `joinColumns`는 이 엔티티의 테이블을 가리키는 외래 키 컬럼, `inverseJoinColumns`는 상대 엔티티의 테이블을 가리키는 외래 키 컬럼이다. 예의 `LOCKER_MEMBER`는 `LOCKER_ID`가 기본 키여서 사물함 하나에 행이 하나까지만 들어간다.

회원이 쓰는 사물함은 `LOCKER`의 행 하나와 `LOCKER_MEMBER`의 행 하나로 저장되고, 쓰는 회원이 없는 사물함은 `LOCKER`의 행 하나뿐이다. 관계가 없어서 NULL이 되는 컬럼은 없다. 대신 사물함과 그 회원을 함께 읽는 데 테이블 셋이 쓰인다. 예의 구현체는 사물함을 찾을 때 세 테이블을 조인한 SELECT 하나를 보낸다. 셋째 원리다.

| 관계를 두는 곳 | 쓰는 회원이 없는 사물함 | 사물함과 회원을 함께 읽을 때 쓰이는 테이블 | 왜 |
|:----|:----|:----|:---|
| 외래 키 컬럼 `LOCKER.MEMBER_ID` | 컬럼이 NULL이다 | `LOCKER`, `MEMBER` | 관계가 사물함의 행 안에 있다 |
| 조인 테이블 `LOCKER_MEMBER` | 조인 테이블에 행이 없다 | `LOCKER`, `LOCKER_MEMBER`, `MEMBER` | 관계가 사물함의 행 밖에 행 하나로 있다 |

### 엔티티 하나를 테이블 둘에 둘 때

```sql
CREATE TABLE POST (
  ID BIGINT PRIMARY KEY,
  TITLE VARCHAR(100)
);
CREATE TABLE POST_BODY (
  POST_ID BIGINT PRIMARY KEY,
  BODY VARCHAR(1000),
  FOREIGN KEY (POST_ID)
    REFERENCES POST (ID)
);
```

```java
@Entity
@SecondaryTable(name = "POST_BODY",
    pkJoinColumns =
        @PrimaryKeyJoinColumn(
            name = "POST_ID"))
public class Post {
  @Id
  private Long id;

  private String title;

  @Column(table = "POST_BODY")
  private String body;

  protected Post() {}

  public Post(Long id, String title,
      String body) {
    this.id = id;
    this.title = title;
    this.body = body;
  }

  public String getBody() {
    return body;
  }
}
```

```java
em.persist(new Post(
    1L, "인사", "반갑습니다"));
tx.commit();
// SQL: INSERT POST, INSERT POST_BODY

tx.begin();
em.clear();
Post found = em.find(Post.class, 1L);
// SQL: SELECT POST JOIN POST_BODY
// found.getBody()는 "반갑습니다"
```

글의 제목은 `POST`에, 본문은 `POST_BODY`에 있고, 두 테이블은 기본 키로 이어진다. `@SecondaryTable`은 엔티티가 저장되는 테이블을 하나 더 적는다. 이 테이블을 **보조 테이블**이라 한다. 보조 테이블은 여럿 둘 수도 있다. `pkJoinColumns`는 보조 테이블에서 엔티티의 테이블의 기본 키를 가리키는 컬럼이다. 보조 테이블에 둘 필드에는 `@Column`의 `table`에 그 테이블의 이름을 적는다.

예의 글은 엔티티 하나이고, 제목과 본문이 테이블 둘에 한 행씩 저장된다. 예에서 글 하나를 저장하는 데 INSERT가 둘 나가고, 글을 찾으면 예의 구현체는 두 테이블을 조인해서 읽는다. 셋째 원리다. 같은 두 테이블을 엔티티 둘로 매핑하고, 글 하나와 본문 하나를 잇는 관계로 이을 수도 있다. 그러면 글과 본문이 저마다 찾고 저장하는 객체가 된다.

---

## 6. 장바구니의 줄 하나를 따라가기

장바구니의 줄이 상품 하나를 가리키게 한다. 상품은 1절의 조인 전략으로 매핑한 `Item`, `Album`, `Book`이고, 장바구니는 4절의 `Cart`이고, 기본 키 클래스는 3절에서 `@Embeddable`을 붙인 `CartLineId`다.

```sql
CREATE TABLE CART_LINE (
  CART_ID BIGINT NOT NULL,
  LINE_NO INT NOT NULL,
  ITEM_ID BIGINT NOT NULL,
  QUANTITY INT NOT NULL,
  PRIMARY KEY (CART_ID, LINE_NO),
  FOREIGN KEY (CART_ID)
    REFERENCES CART (ID),
  FOREIGN KEY (ITEM_ID)
    REFERENCES ITEM (ID)
);
```

```java
@Entity
@Table(name = "CART_LINE")
public class CartLine {
  @EmbeddedId
  private CartLineId id;

  @MapsId("cartId")
  @ManyToOne
  @JoinColumn(name = "CART_ID")
  private Cart cart;

  @ManyToOne
  @JoinColumn(name = "ITEM_ID")
  private Item item;

  private int quantity;

  protected CartLine() {}

  public CartLine(Cart cart, int lineNo,
      Item item, int quantity) {
    this.id =
        new CartLineId(null, lineNo);
    this.cart = cart;
    this.item = item;
    this.quantity = quantity;
  }

  public Item getItem() {
    return item;
  }
}
```

```java
Album album =
    new Album(1L, "여름", "김가수");
Cart cart = new Cart(1L, "kim");
CartLine line =
    new CartLine(cart, 1, album, 2);
em.persist(album);
em.persist(cart);
em.persist(line);
tx.commit();
// SQL: INSERT ITEM, INSERT ALBUM,
//      INSERT CART, INSERT CART_LINE

tx.begin();
em.clear();
CartLine found = em.find(
    CartLine.class,
    new CartLineId(1L, 1));
// SQL: SELECT CART_LINE JOIN CART
//      JOIN ITEM JOIN ALBUM JOIN BOOK
Album bought = (Album) found.getItem();
// bought.getArtist()는 "김가수"
```

| 줄 | 일어나는 일 | 예에서 나가는 SQL | 왜 |
|:----|:----|:----|:---|
| `new CartLine(...)` | 줄이 장바구니와 앨범을 가리킨다. 키 객체에는 줄 번호만 들어 있다 | 없음 | 생성자는 새 객체의 필드에 값을 넣는 일만 한다 |
| `em.persist(...)` 세 줄 | 세 엔티티가 영속성 컨텍스트에 들어간다 | 없음 | 예의 구현체는 이 엔티티들의 INSERT를 플러시할 때 보낸다 |
| `tx.commit()` | 앨범의 값이 `ITEM`과 `ALBUM`에 나뉘어 들어가고, 장바구니의 행과 줄의 행이 들어간다 | INSERT 넷 | 조인 전략에서 앨범 하나의 값은 테이블 둘에 놓인다. 줄의 `CART_ID`는 `cart` 참조에서, `ITEM_ID`는 `item` 참조에서 나온다 |
| `em.find(CartLine.class, ...)` | 두 번호를 묶은 키 객체로 줄을 찾는다 | SELECT 하나. 테이블 다섯을 읽는다 | 엔티티 매니저가 받는 키는 객체 하나다. 예의 구현체는 줄이 가리키는 장바구니와 상품을 SELECT 하나로 함께 읽고, 상품이 어느 자식 클래스이든 그 값을 읽을 수 있도록 두 자식 테이블을 모두 조인한다 |
| `(Album) found.getItem()` | `Item` 타입의 참조가 `Album`의 객체를 가리킨다 | 없음 | 구현체는 읽은 행이 어느 클래스의 것인지 가려 그 클래스의 객체를 만든다 |

앨범의 필드는 `ITEM`과 `ALBUM` 두 테이블의 컬럼이고, 줄은 `Item` 타입의 참조로 앨범을 가리킨다. 첫째 원리다. 줄을 찾는 키는 두 번호를 묶은 `CartLineId` 객체 하나이고, 그 가운데 장바구니의 번호는 `cart` 참조에서 나온다. 둘째 원리다. 앨범 하나의 값은 `ITEM`과 `ALBUM`에 나뉘어 있다. 그래서 예에서 앨범을 저장하는 INSERT가 둘이고, 예의 구현체는 줄과 상품을 함께 찾을 때 자식 테이블까지 조인한다. 그 대신 `ITEM`에도 `ALBUM`에도 쓰이지 않는 컬럼이 없다. 셋째 원리다.

---

## 핵심 정리

| 항목 | 핵심 | 왜 |
|:----|:----|:---|
| 상속 매핑 | 상속한 클래스들의 필드를 어느 테이블에 둘지 정한다. 전략은 계층의 맨 위 엔티티에 `@Inheritance`로 적는다 | 클래스의 상속은 테이블에 그대로 옮겨지지 않는다 |
| 단일 테이블 | 계층 전체가 테이블 하나다. 구분 컬럼이 행의 클래스를 적는다. 자식의 컬럼은 NULL을 받아야 한다 | 모든 클래스의 행이 한 테이블에 섞여 있다 |
| 클래스마다 테이블 | 객체를 만들 수 있는 클래스마다 물려받은 컬럼까지 담은 테이블을 둔다. 부모 타입으로 찾을 때는 그 테이블들이 모두 찾을 곳이 된다 | 부모 타입의 행이 여러 테이블에 흩어져 있다 |
| 조인 | 부모의 테이블과 자식의 테이블을 기본 키로 잇는다. 자식 객체 하나의 값이 조상의 테이블과 자기 테이블에 나뉘어 놓인다 | 함께 가진 값과 클래스마다 다른 값을 다른 테이블에 둔다 |
| 부모 타입으로 찾기 | 부모가 엔티티이면 부모 타입으로 찾고 가리킬 수 있다. 결과는 저장된 엔티티의 클래스의 객체이고, 부모가 추상 클래스이면 자식 클래스의 객체다 | 구현체가 행마다 클래스를 가려 객체를 만든다 |
| `@MappedSuperclass` | 필드와 매핑만 자식 엔티티에 물려준다. 테이블이 없고, 찾거나 가리킬 수 없다 | 엔티티가 아니다 |
| 복합 키 | 기본 키 클래스의 객체 하나가 키다. `@IdClass`나 `@EmbeddedId`로 매핑한다 | 엔티티 매니저가 받는 기본 키는 객체 하나다 |
| 기본 키 클래스 | `public` 클래스, 인자 없는 `public` 생성자, `Serializable`, 값으로 정의한 `equals`와 `hashCode` | 같은 값을 담은 두 객체가 같은 키여야 한다 |
| 식별 관계 | 기본 키에 외래 키가 들어 있다. `@EmbeddedId`를 쓰면 `@MapsId`로, `@IdClass`를 쓰면 관계 필드의 `@Id`로 관계와 키를 잇는다 | 기본 키의 한 부분이 관계가 가리키는 엔티티의 기본 키에서 나온다 |
| 기본 키의 값 | 바꾸지 않는다 | 명세가 허용하지 않고, 바꾸었을 때의 동작을 정하지 않는다 |
| 조인 테이블 | 관계를 외래 키 컬럼 대신 다른 테이블의 행으로 둔다. `@JoinTable`로 적는다 | 관계가 없는 행에 NULL인 컬럼이 없다. 대신 읽을 때 테이블이 하나 더 쓰인다 |
| 보조 테이블 | 엔티티 하나의 필드를 엔티티의 테이블과 보조 테이블에 나누어 둔다. 그 값을 함께 읽거나 저장할 때 테이블이 여럿 쓰인다. `@SecondaryTable`로 적는다 | 엔티티 하나의 값이 기본 키로 이어진 여러 테이블에 나뉘어 있다 |

{{< callout type="info" >}}
**용어 정리**
- **구현체**: JPA 명세대로 일하는 라이브러리
- **엔티티**: JPA가 테이블의 행으로 저장하도록 지정한 클래스, 또는 그 객체
- **상속 매핑 전략**: 상속한 엔티티 클래스들을 테이블에 대응시키는 방법. 단일 테이블, 클래스마다 테이블, 조인
- **구분 컬럼**: 행이 어느 클래스의 것인지 적어 두는 컬럼
- **매핑만 물려주는 부모 클래스**: `@MappedSuperclass`를 붙인 클래스. 엔티티가 아니고, 필드와 매핑을 자식 엔티티에 물려준다
- **복합 키**: 컬럼 여럿으로 된 기본 키
- **기본 키 클래스**: 복합 키의 값들을 묶은 객체의 클래스
- **식별 관계와 비식별 관계**: 기본 키에 외래 키가 들어 있는 관계와 외래 키가 기본 키 밖에 있는 관계
- **조인 테이블**: 두 테이블의 기본 키를 가리키는 외래 키 둘을 한 행에 담아 관계를 나타내는 테이블
- **보조 테이블**: 엔티티의 필드 가운데 일부를 담는 또 하나의 테이블
- **엔티티 매니저**: 엔티티를 저장하고 찾는 창구. `EntityManager`
- **영속성 컨텍스트**: 엔티티 매니저가 맡아 둔 엔티티 객체의 모음
- **플러시**: 등록과 수정과 삭제를 데이터베이스에 보내는 일
{{< /callout >}}
