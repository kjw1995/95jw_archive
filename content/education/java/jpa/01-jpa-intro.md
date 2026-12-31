---
title: "Chapter 01. JPA 소개"
description: "객체와 테이블은 같은 데이터를 다르게 나타내고 그 사이를 옮겨 적는 일이 코드가 된다는 것, JPA는 SQL을 없애지 않고 적어 둔 매핑 정보에서 만든다는 것, JPA는 건넨 객체를 맡아 둔다는 것을 바탕으로 SQL을 직접 쓸 때 생기는 일, 객체와 테이블이 어긋나는 네 자리, ORM과 JPA, 상속과 연관관계의 매핑, 영속성 컨텍스트, JPA가 맡지 않는 것을 정리한다"
summary: "옮겨 적는 코드, 어긋나는 네 자리, 매핑 정보에서 SQL 만들기, 상속과 연관관계의 매핑, 영속성 컨텍스트, JPA가 맡지 않는 것"
date: 2025-12-17
weight: 1
---

객체를 데이터베이스에 넣고 꺼내는 코드를 JDBC로 쓰면 이상해 보이는 일을 몇 가지 만난다. 클래스에 필드 하나를 더했는데 SQL 여러 곳을 고쳐야 한다. 조회한 회원에서 팀을 꺼냈더니 `null`이 나오면, 팀이 없는 것인지 읽어 오지 않은 것인지를 조회한 SQL을 열어 보아야 안다. 같은 행을 두 번 조회해 그때마다 새 객체에 옮겨 담으면, 두 객체를 `==`로 견준 결과는 `false`다. JPA는 객체를 관계형 데이터베이스에 저장하고 꺼내는 일을 맡는 자바의 표준이다. 이 장은 JDBC와 SQL을 아는 독자를 기준으로 쓴다. 자바 예는 `import`와 접근 제어자를 줄였고, 게터와 세터는 쓰는 것만 적었다. 원리는 셋이다.

첫째, **객체와 테이블은 같은 데이터를 다르게 나타낸다. 그 사이를 옮겨 적는 일이 코드가 된다.** 객체는 참조로 다른 객체를 가리키고, 상속으로 종류를 나누고, 메모리의 어느 객체인지로 구별된다. 테이블의 행은 외래 키 값으로 다른 행을 가리키고, 상속이 없고, 기본 키로 구별된다. SQL을 직접 쓰면 이 차이를 메우는 코드를 사람이 적는다.

둘째, **JPA는 SQL을 없애지 않는다. 적어 둔 매핑 정보에서 SQL을 만든다.** 어느 클래스가 어느 테이블에 해당하고 어느 필드가 어느 컬럼에 해당하는지를 한 번 적어 두면, 저장하고 조회하는 SQL이 그 정보에서 나온다. 이 장에서는 그 정보를 클래스에 적는다. 데이터베이스로 가는 것은 SQL이다.

셋째, **JPA는 건넨 객체를 맡아 둔다.** 조회해서 건넨 객체와 저장하라고 받은 객체를, 무엇의 어느 기본 키인지와 함께 기억한다. 그래서 같은 것을 다시 찾으면 같은 객체를 주고, 객체의 값이 바뀐 것을 찾아 데이터베이스에 반영하고, 가리키는 객체를 쓸 때 읽어 올 수 있다.

---

## 1. 옮겨 적는 코드

### 객체를 SQL로, 결과를 객체로

회원 테이블과 회원 클래스가 있다.

```sql
CREATE TABLE MEMBER (
  ID   BIGINT PRIMARY KEY,
  NAME VARCHAR(255)
);
```

```java
class Member {
  Long id;
  String name;
}
```

회원 하나를 저장하고 다시 읽는 JDBC 코드다. `conn`은 이 데이터베이스에 연결한 `Connection`이다.

```java
Member member = new Member();
member.id = 1L;
member.name = "김";

String insert = "INSERT INTO MEMBER"
    + " (ID, NAME) VALUES (?, ?)";
try (PreparedStatement ps =
    conn.prepareStatement(insert)) {
  ps.setLong(1, member.id);
  ps.setString(2, member.name);
  ps.executeUpdate();
}

String select = "SELECT ID, NAME"
    + " FROM MEMBER WHERE ID = ?";
Member found = new Member();
try (PreparedStatement ps =
    conn.prepareStatement(select)) {
  ps.setLong(1, 1L);
  try (ResultSet rs =
      ps.executeQuery()) {
    rs.next();
    found.id = rs.getLong("ID");
    found.name = rs.getString("NAME");
  }
}
// found.name은 "김"
```

저장할 때에는 객체의 필드를 하나씩 꺼내 SQL의 `?` 자리에 넣는다. 읽을 때에는 결과의 컬럼을 하나씩 꺼내 객체의 필드에 넣는다. 객체를 자바 컬렉션에 넣을 때에는 `list.add(member)` 한 줄이면 되던 일이다. 이 옮겨 적기를 테이블마다, 그리고 등록과 조회와 수정과 삭제마다 따로 적는다. 첫째 원리가 말하는 코드가 이것이다.

### 필드 하나를 더하면

회원에 전화번호를 더한다. 테이블에는 `TEL` 컬럼이, 클래스에는 필드 하나가 늘어난다.

```java
class Member {
  Long id;
  String name;
  String tel;
}
```

필드는 한 줄 늘었다. 전화번호까지 저장하고 읽고 고치려면 다음 곳을 손본다.

| 고칠 곳 | 고칠 것 | 왜 |
|:----|:----|:---|
| INSERT 문 | `TEL` 컬럼과 `?` 하나 | 예의 INSERT는 넣을 컬럼을 하나씩 적었다 |
| SELECT 문 | 조회 목록의 `TEL` | 예의 SELECT는 꺼낼 컬럼을 하나씩 적었다 |
| UPDATE 문 | `TEL = ?` | UPDATE는 바꿀 컬럼을 하나씩 적는다 |
| 값을 넣는 코드 | `ps.setString(3, member.tel)` | `?` 자리마다 값을 넣는 줄이 있다 |
| 결과를 옮기는 코드 | `found.tel = rs.getString("TEL")` | 컬럼마다 필드에 옮기는 줄이 있다 |

이 가운데 한 곳을 빠뜨려도 컴파일은 된다. 자바 컴파일러는 SQL 문자열과 `?`에 값을 넣는 코드, 결과를 필드에 옮기는 코드가 서로 맞는지 검사하지 않는다. 객체에 필드를 더하면 그 필드를 다루는 SQL과 옮겨 적는 코드도 함께 고쳐야 하고, 그 일을 사람이 한다. 뒤의 예제는 전화번호를 더하기 전의 회원으로 돌아가 이어 간다.

---

## 2. 어긋나는 네 자리

옮겨 적는 코드가 필드를 컬럼에 하나씩 대는 일로 끝나지 않는 까닭은, 객체와 테이블이 데이터를 나타내는 방식이 다르기 때문이다. 어긋나는 자리는 넷이다.

| 자리 | 객체 | 테이블 | 왜 어긋나는가 |
|:----|:----|:----|:---|
| 상속 | 클래스가 다른 클래스를 물려받는다 | 물려받는 관계가 없다 | 테이블은 컬럼이 정해진 행의 모음이고, 관계형 모델에는 한 테이블이 다른 테이블의 컬럼을 물려받는 관계가 없다 |
| 연관관계 | 참조로 다른 객체를 가리킨다. 참조 하나는 한 방향이다 | 외래 키 값으로 다른 행을 가리킨다. 어느 쪽에서든 조인한다 | 참조는 한 객체가 가진 필드이고, 외래 키는 두 테이블이 함께 견줄 수 있는 값이다 |
| 탐색 | 참조를 따라간다 | SQL이 읽어 온 데까지만 간다 | 조회한 결과에서 객체로 옮겨 둔 값과 참조만 따라갈 수 있다 |
| 식별 | 메모리의 어느 객체인지(`==`) | 기본 키 | 객체는 만들 때마다 다른 객체이고, 행은 기본 키가 같으면 같은 행이다 |

### 상속

상품에는 이름과 값이 있고, 상품의 한 종류인 앨범에는 가수가 더 있다.

```java
class Item {
  Long id;
  String name;
  int price;
}

class Album extends Item {
  String artist;
}
```

테이블에는 물려받는 관계가 없으므로 다른 구조로 옮긴다. 방법 가운데 하나는 공통 컬럼을 `ITEM`에, 앨범만의 컬럼을 `ALBUM`에 두고 두 테이블의 행이 같은 기본 키를 쓰게 하는 것이다. 데이터 모델에서는 상품처럼 여러 종류를 아우르는 타입을 슈퍼타입, 앨범처럼 그 가운데 한 종류를 나타내는 타입을 서브타입이라 한다.

```sql
CREATE TABLE ITEM (
  ID    BIGINT PRIMARY KEY,
  NAME  VARCHAR(255),
  PRICE INTEGER
);
CREATE TABLE ALBUM (
  ID     BIGINT PRIMARY KEY
         REFERENCES ITEM (ID),
  ARTIST VARCHAR(255)
);
```

이 구조에서 앨범 객체 하나는 행 둘이 된다. 저장하려면 INSERT를 두 번 실행한다.

```sql
INSERT INTO ITEM (ID, NAME, PRICE)
VALUES (1, '봄', 9000);
INSERT INTO ALBUM (ID, ARTIST)
VALUES (1, '김');
```

읽을 때에는 두 테이블을 조인하고, 결과의 컬럼을 `Album` 객체 하나의 필드에 옮긴다.

```sql
SELECT I.ID, I.NAME, I.PRICE, A.ARTIST
FROM ITEM I
JOIN ALBUM A ON A.ID = I.ID
WHERE I.ID = 1;
```

상품의 종류가 늘면 종류마다 같은 일을 적는다. 자바 컬렉션에서는 `list.add(album)` 한 줄이던 일이다.

### 연관관계

회원이 팀에 속한다. 1절의 회원 테이블에 `TEAM_ID` 컬럼을 더하고 팀 테이블을 둔다. 회원의 행은 팀의 기본 키 값을 `TEAM_ID`에 담는다. `TEAM_ID`는 `TEAM`의 기본 키를 참조하는 외래 키다.

```sql
CREATE TABLE TEAM (
  ID   BIGINT PRIMARY KEY,
  NAME VARCHAR(255)
);
CREATE TABLE MEMBER (
  ID      BIGINT PRIMARY KEY,
  NAME    VARCHAR(255),
  TEAM_ID BIGINT REFERENCES TEAM (ID)
);
```

팀 하나와 회원 하나를 넣어 둔다. 이 뒤의 조각은 모두 데이터베이스에 앞의 앨범과 이 두 행이 든 상태에서 시작한다.

```sql
INSERT INTO TEAM (ID, NAME)
VALUES (10, '개발');
INSERT INTO MEMBER (ID, NAME, TEAM_ID)
VALUES (1, '김', 10);
```

객체에서는 회원이 팀 객체를 참조로 가리킨다.

```java
class Team {
  Long id;
  String name;
}

class Member {
  Long id;
  String name;
  Team team;
}
```

참조와 외래 키는 둘 다 다른 것을 가리키지만 성질이 다르다.

```text
┌─────────── 참조와 외래 키 ───────────┐
│ 객체    member.team ──▶ team         │
│         team에서 member로는 못 간다  │
│ 테이블  MEMBER.TEAM_ID = TEAM.ID     │
│         어느 쪽에서 출발해도 조인한다│
└──────────────────────────────────────┘
```

| | 객체의 참조 | 테이블의 외래 키 | 왜 |
|:----|:----|:----|:---|
| 가리키는 수단 | `team` 필드에 든 참조 | `TEAM_ID` 컬럼에 든 기본 키 값 | 참조는 메모리의 객체를 가리키고, 외래 키는 값으로 행을 가리킨다 |
| 회원에서 팀으로 | `member.team` | `MEMBER`에 `TEAM`을 조인한다 | 가리키는 쪽에서 출발한다 |
| 팀에서 회원으로 | `Team`에 필드를 따로 두어야 간다 | 같은 조인으로 간다 | 참조는 그 필드를 가진 객체에서만 따라갈 수 있고, 조인은 두 컬럼의 값을 견주는 일이라 출발하는 쪽을 가리지 않는다 |

클래스를 테이블에 맞추어 `Long teamId` 필드를 두면 옮겨 적기는 쉽다. 대신 `member.team.name`처럼 참조를 따라갈 수 없다. 팀 객체가 필요하면 `teamId`로 그 객체를 따로 찾아야 한다. 참조를 두면 객체는 객체답게 쓸 수 있지만 옮겨 적는 일이 늘어난다. 저장할 때에는 `member.team.id`를 꺼내 `TEAM_ID`에 넣고, 읽을 때에는 조인한 결과에서 `Team` 객체를 따로 만들어 `member.team`에 넣는다.

### 탐색

객체에서는 참조가 이어지는 데까지 따라갈 수 있다. 그런데 SQL로 읽어 만든 객체에서는 그 SQL이 읽어 온 데까지만 갈 수 있다. 옮겨 적는 코드를 모아 둔 클래스에 조회 메서드가 둘 있다고 하자. 데이터베이스에 접근하는 코드를 모아 둔 이런 객체를 DAO라 한다. 예제는 회원과 그 회원이 속한 팀이 모두 있다고 보고, 조회 결과가 없을 때의 처리는 줄였다.

```java
class MemberDao {
  private final Connection conn;

  MemberDao(Connection conn) {
    this.conn = conn;
  }

  Member find(long id)
      throws SQLException {
    String sql = "SELECT ID, NAME"
        + " FROM MEMBER WHERE ID = ?";
    try (PreparedStatement ps =
        conn.prepareStatement(sql)) {
      ps.setLong(1, id);
      try (ResultSet rs =
          ps.executeQuery()) {
        rs.next();
        Member m = new Member();
        m.id = rs.getLong("ID");
        m.name = rs.getString("NAME");
        return m;
      }
    }
  }

  Member findWithTeam(long id)
      throws SQLException {
    String sql = "SELECT M.ID, M.NAME,"
        + " T.ID AS TID,"
        + " T.NAME AS TNAME"
        + " FROM MEMBER M"
        + " JOIN TEAM T"
        + " ON M.TEAM_ID = T.ID"
        + " WHERE M.ID = ?";
    try (PreparedStatement ps =
        conn.prepareStatement(sql)) {
      ps.setLong(1, id);
      try (ResultSet rs =
          ps.executeQuery()) {
        rs.next();
        Team t = new Team();
        t.id = rs.getLong("TID");
        t.name = rs.getString("TNAME");
        Member m = new Member();
        m.id = rs.getLong("ID");
        m.name = rs.getString("NAME");
        m.team = t;
        return m;
      }
    }
  }
}
```

```java
MemberDao dao = new MemberDao(conn);
Member a = dao.find(1L);
// a.team은 null
Member b = dao.findWithTeam(1L);
// b.team.name은 "개발"
```

1번 회원의 팀은 데이터베이스에 있다. `a.team`이 `null`인 것은 `find`의 SQL이 `TEAM`을 읽지 않았기 때문이다. 객체를 받은 쪽은 이 `null`이 팀이 없다는 뜻인지 읽어 오지 않았다는 뜻인지를 객체만 보고는 알 수 없다. DAO를 열어 SQL을 보아야 안다. 코드를 계층으로 나누어도, 객체를 쓰는 쪽이 그 객체를 만든 SQL에 묶인다.

이렇게 조회할 범위마다 메서드를 따로 두면, 필요한 범위가 느는 만큼 메서드도 는다. 팀까지 읽는 메서드, 주문까지 읽는 메서드, 주문의 상품까지 읽는 메서드가 따로 생긴다. 한 번의 조회로 만든 객체에는 그때 옮겨 둔 값과 참조만 있기 때문이다.

### 식별

같은 행을 두 번 조회한다.

```java
MemberDao dao = new MemberDao(conn);
Member m1 = dao.find(1L);
Member m2 = dao.find(1L);
boolean same = m1 == m2;
// same은 false
```

데이터베이스에서 두 번의 조회가 읽은 것은 기본 키가 1인 같은 행이다. 그런데 `find`는 부를 때마다 `new Member()`로 객체를 새로 만들므로 `m1`과 `m2`는 다른 객체다. 컬렉션에서는 `list.get(0) == list.get(0)`이 `true`다.

객체가 둘이면 변경도 따로 논다. `m1`의 이름을 바꾸어도 `m2`의 이름은 그대로다. 같은 행을 나타내는 두 객체가 서로 다른 값을 갖게 된다.

상속, 연관관계, 탐색, 식별에서 생기는 일은 모두 객체로 나타낸 것을 테이블로, 테이블로 나타낸 것을 객체로 사람이 옮겨 적는 데에서 나온다. 첫째 원리다.

---

## 3. 매핑 정보에서 SQL을 만든다

### ORM과 JPA

옮겨 적는 규칙은 정해져 있다. 이 클래스는 이 테이블에, 이 필드는 이 컬럼에, 이 참조는 이 외래 키에 해당한다는 것이다. 이 대응을 **매핑**이라 한다. 매핑을 한 번 적어 두고, SQL을 만들고 실행하고 결과를 객체로 옮기는 일을 라이브러리에 맡기는 기술을 **ORM**(Object-Relational Mapping)이라 한다.

**JPA**는 자바의 ORM 표준이다. 자카르타 퍼시스턴스(Jakarta Persistence)라는 명세를 이렇게 부른다. 명세는 인터페이스와 애노테이션, 그리고 그것들이 어떻게 동작해야 하는지를 정한다. 타입은 `jakarta.persistence` 패키지에 있다. 명세대로 SQL을 만들고 실행하는 라이브러리를 **구현체**라 한다. 애플리케이션은 명세의 타입으로 코드를 쓰고, 실행할 때에는 구현체가 그 타입 뒤에서 일한다.

```text
┌───────── SQL이 지나가는 길 ──────────┐
│ 애플리케이션   em.persist(team)      │
│      ▼         jakarta.persistence   │
│ JPA 구현체     매핑에서 SQL을 만든다 │
│      ▼         JDBC                  │
│ 데이터베이스   INSERT INTO TEAM ...  │
└──────────────────────────────────────┘
```

JPA는 JDBC를 대신하지 않는다. 구현체가 만든 SQL은 JDBC를 거쳐 데이터베이스로 간다. 사람이 적던 SQL과 옮겨 적는 코드를 구현체가 맡을 뿐이다. 둘째 원리다.

### 매핑을 적는다

2절의 팀과 회원에 매핑을 적으면 이렇게 된다. 필드를 `private`으로 두고 메서드로만 다루게 했다. JPA가 맡는 클래스에서는 바깥 코드가 필드를 바로 읽고 쓰지 않는다.

```java
@Entity
class Team {
  @Id
  private Long id;
  private String name;

  protected Team() {
  }

  Team(Long id, String name) {
    this.id = id;
    this.name = name;
  }

  String getName() {
    return name;
  }
}

@Entity
class Member {
  @Id
  private Long id;
  private String name;

  @ManyToOne(fetch = FetchType.LAZY)
  @JoinColumn(name = "TEAM_ID")
  private Team team;

  protected Member() {
  }

  Member(Long id, String name) {
    this.id = id;
    this.name = name;
  }

  String getName() {
    return name;
  }

  void setName(String name) {
    this.name = name;
  }

  Team getTeam() {
    return team;
  }

  void setTeam(Team team) {
    this.team = team;
  }
}
```

| 적은 것 | 뜻 | 왜 |
|:----|:----|:---|
| `@Entity` | 이 클래스가 JPA가 테이블의 행으로 저장할 클래스임을 표시한다 | JPA는 그렇게 지정한 클래스만 맡는다. 이런 클래스를 **엔티티**라 한다 |
| `@Id` | 이 필드가 기본 키다 | 행을 기본 키로 구별하듯, JPA도 엔티티를 기본 키로 구별한다 |
| 인자 없는 생성자 | JPA가 객체를 만들 때 쓴다. `public`이나 `protected`로 둔다 | 조회한 행을 객체로 옮기려면 JPA가 객체를 만들 수 있어야 한다 |
| `team` 필드의 두 애노테이션 | 이 참조가 `TEAM_ID` 외래 키에 해당한다 | 참조를 외래 키 값으로, 외래 키 값을 참조로 옮기려면 둘의 대응을 알아야 한다 |

이 예에서는 `@Id`를 비롯한 매핑 애노테이션을 필드에 붙였다. 그래서 JPA는 필드를 바로 읽고 쓴다. `name`처럼 아무 표시가 없는 필드도 저장하는 대상이다.

이름을 따로 적은 것은 외래 키 컬럼뿐이다. 따로 적지 않으면 테이블의 이름은 엔티티의 이름이고, `id`와 `name`처럼 값을 담는 필드의 컬럼 이름은 그 필드의 이름이다. 엔티티의 이름은 따로 정하지 않으면 클래스의 이름이다. `team` 필드의 두 애노테이션은 4절과 5절에서 본다.

### SQL이 없는 코드

이 뒤의 조각에서 `em`은 `EntityManager` 타입의 객체다. JPA에 일을 시키는 창구이고, 만드는 방법은 이 장에서 다루지 않는다. `tx`는 `em`에서 얻어 시작해 둔 트랜잭션이다. 조각이 `tx.commit()`을 부르지 않으면 조각이 끝난 뒤에 커밋한다고 본다. 조각마다 새 `em`으로 시작한다. `// SQL:` 주석은 바로 위 문장을 실행하는 동안 데이터베이스로 나가는 SQL의 종류와 테이블을 적은 것이고, `없음`은 나가는 SQL이 없다는 뜻이다. 이 주석은 한 구현체가 보내는 SQL을 적은 것이다. SQL의 수와 모양, 나가는 때는 구현체에 따라 다를 수 있다.

```java
Team team = new Team(20L, "기획");
em.persist(team);
// SQL: 없음
tx.commit();
// SQL: INSERT TEAM
```

```java
Team found = em.find(Team.class, 10L);
// SQL: SELECT TEAM
// found.getName()은 "개발"
```

`persist`는 객체를 저장하라고 JPA에 넘기는 메서드이고, `find`는 기본 키로 엔티티를 찾는 메서드다. 코드에 INSERT 문도 SELECT 문도 없다. `?` 자리에 값을 넣는 줄도, 결과를 필드에 옮기는 줄도 없다. 구현체가 `Team`의 매핑에서 SQL을 만들어 실행하고, 결과를 `Team` 객체로 옮긴다. INSERT가 `persist`를 부를 때가 아니라 커밋할 때 나가는 까닭은 5절에서 본다.

1절에서 전화번호를 더할 때 손볼 곳은 다섯이었다. 엔티티에서는 `tel` 필드 한 줄을 더하면 그 필드도 `tel` 컬럼에 매핑된다. 전화번호를 저장하고 읽고 고치는 SQL과 옮겨 적는 코드는 구현체가 맡는다. SQL이 매핑에서 나오므로, 매핑이 바뀌면 SQL이 따라 바뀐다. 테이블에 컬럼을 더하는 일은 그대로 남는다.

### 엔티티에게 묻는 쿼리

기본 키가 아닌 조건으로 찾을 때에는 쿼리를 쓴다. JPA의 쿼리 언어인 **JPQL**은 테이블과 컬럼이 아니라 엔티티와 그 필드의 이름으로 적는다.

```java
List<Member> page = em.createQuery(
        "select m from Member m"
        + " order by m.id",
        Member.class)
    .setFirstResult(0)
    .setMaxResults(10)
    .getResultList();
// SQL: SELECT MEMBER
// page.size()는 1
```

`Member`는 엔티티의 이름이고 `m.id`의 `id`는 필드의 이름이다. 매핑을 필드에 적은 이 장의 엔티티에서는 필드의 이름이 쿼리에서 쓰는 이름이다. 구현체는 매핑을 거쳐 이 문장을 SQL로 바꾼다.

`setFirstResult(0)`은 첫 결과부터, `setMaxResults(10)`은 많아야 열 개를 달라는 뜻이다. 이 범위를 어떻게 적용할지는 구현체가 정한다. 결과의 한 부분만 가져오는 SQL의 문법은 데이터베이스마다 다르다. SQL에서 범위를 줄인다면, 연결한 데이터베이스의 문법에 맞추는 일도 SQL을 만드는 구현체가 한다.

---

## 4. 상속과 연관관계의 매핑

2절의 네 자리 가운데 상속과 연관관계는 매핑을 적는 것으로 메워진다. 둘째 원리다.

### 상속

```java
@Entity
@Inheritance(
    strategy = InheritanceType.JOINED)
class Item {
  @Id
  private Long id;
  private String name;
  private int price;

  protected Item() {
  }

  Item(Long id, String name,
      int price) {
    this.id = id;
    this.name = name;
    this.price = price;
  }

  String getName() {
    return name;
  }
}

@Entity
class Album extends Item {
  private String artist;

  protected Album() {
  }

  Album(Long id, String name,
      int price, String artist) {
    super(id, name, price);
    this.artist = artist;
  }

  String getArtist() {
    return artist;
  }
}
```

`@Inheritance`는 상속을 테이블로 옮기는 방법을 정한다. `JOINED`는 2절의 구조다. 물려주는 클래스와 물려받는 클래스에 테이블을 하나씩 두고, 같은 기본 키로 잇는다. 어느 종류의 행인지를 적어 두는 컬럼을 `ITEM`에 더 두게 하는 구현체도 있다.

```java
Album album =
    new Album(2L, "여름", 8000, "이");
em.persist(album);
tx.commit();
// SQL: INSERT ITEM, INSERT ALBUM
```

```java
Album found = em.find(Album.class, 1L);
// SQL: SELECT ALBUM JOIN ITEM
// found.getName()은 "봄"
// found.getArtist()는 "김"
```

객체 하나를 넘겼는데 INSERT가 둘 나가고, 객체 하나를 찾았는데 두 테이블을 조인한다. 2절에서 사람이 적던 SQL이다. 객체를 다루는 코드는 테이블이 하나일 때와 같다.

### 연관관계

`Member`의 `team` 필드에 붙인 `@ManyToOne`은 여러 회원이 한 팀을 가리킨다는 뜻이고, `@JoinColumn(name = "TEAM_ID")`는 이 참조에 해당하는 외래 키 컬럼의 이름이다. `fetch`는 5절에서 본다.

```java
Team team = em.find(Team.class, 10L);
// SQL: SELECT TEAM
Member lee = new Member(2L, "이");
lee.setTeam(team);
em.persist(lee);
tx.commit();
// SQL: INSERT MEMBER
```

코드는 참조를 넣었을 뿐이다. INSERT의 `TEAM_ID` 자리에는 `team`의 기본 키인 10이 들어간다. 읽을 때에는 반대로, `team` 필드가 `TEAM_ID`의 값이 가리키는 팀을 가리키게 된다. 참조와 외래 키 사이를 옮겨 적는 일을 매핑이 맡는다.

---

## 5. 맡아 둔 객체

탐색과 식별은 SQL을 대신 만들어 주는 것만으로는 메워지지 않는다. 같은 회원에 같은 객체를 주려면 앞서 건넨 객체를 기억하고 있어야 하고, 참조를 따라갈 때 읽어 오려면 그 객체가 어디에서 왔는지를 알고 있어야 한다. 셋째 원리다.

### 영속성 컨텍스트

엔티티 매니저는 `find`나 쿼리로 건넨 엔티티와 `persist`로 받은 엔티티를, 엔티티의 종류와 기본 키로 구별해 기억한다. 회원 1번과 상품 1번은 기본 키 값이 같아도 다른 엔티티다. 엔티티를 맡아 두는 이 자리를 **영속성 컨텍스트**라 하고, 거기에 든 엔티티를 관리되는 엔티티라 한다.

새 엔티티를 `persist`로 넘기면 그 객체가 영속성 컨텍스트에 들어간다. 그 뒤에 같은 기본 키로 `find`하면 넘긴 그 객체를 돌려받는다. 3절의 예에서는 INSERT가 나가기 전에도 그렇다.

```text
┌────────── 영속성 컨텍스트 ───────────┐
│ 엔티티와 기본 키     맡아 둔 객체    │
│ Member, 1      ──▶   m1              │
│ Team, 10       ──▶   team            │
└──────────────────────────────────────┘
```

### 같은 엔티티에는 같은 객체

```java
Member m1 = em.find(Member.class, 1L);
// SQL: SELECT MEMBER
Member m2 = em.find(Member.class, 1L);
// SQL: 없음
boolean same = m1 == m2;
// same은 true
```

두 번째 `find`는 영속성 컨텍스트에 있는 회원 객체를 돌려준다. 예에서는 회원을 다시 읽는 SELECT가 나가지 않는다. 2절에서 `false`이던 비교가 `true`가 된다. 한 영속성 컨텍스트 안에서 같은 엔티티를 나타내는 객체는 하나다.

이 약속은 영속성 컨텍스트 하나 안에서만 선다. 영속성 컨텍스트가 다르면 같은 회원을 찾아도 같은 객체를 받는다는 약속이 없다.

### 바뀐 것을 찾아 반영한다

```java
Member m = em.find(Member.class, 1L);
// SQL: SELECT MEMBER
m.setName("박");
// SQL: 없음
tx.commit();
// SQL: UPDATE MEMBER
```

수정하라고 알리는 메서드가 없다. JPA는 관리되는 엔티티의 값이 바뀐 것을 알아내 데이터베이스에 반영한다. 바뀐 것을 알아내는 이 일을 **변경 감지**라 한다. 예에서는 커밋할 때 UPDATE가 나간다. 컬렉션에서 꺼낸 객체의 값을 바꾸면 컬렉션에 든 객체가 바뀌어 있듯이, 관리되는 엔티티의 값을 바꾸는 것으로 데이터베이스의 행을 고친다.

### SQL이 나가는 때

앞의 조각들에서는 `persist`를 부를 때에도, 세터를 부를 때에도 SQL이 나가지 않는다. 엔티티 매니저는 변경을 기억해 두었다가 데이터베이스에 보낸다. 영속성 컨텍스트의 변경을 데이터베이스에 보내는 일을 **플러시**라 한다. 트랜잭션을 커밋하면 커밋하기 전에 플러시가 일어난다.

명세가 정하는 것은 변경이 늦어도 커밋할 때까지 데이터베이스에 보내진다는 것이다. 영속성 컨텍스트가 진행 중인 트랜잭션에 참여하고 있으면 구현체는 커밋하기 전에도 플러시할 수 있다. 이 장의 `em`과 `tx`가 그런 사이다. 기본 설정에서, 트랜잭션 안에서 쿼리를 실행할 때에는 쿼리의 결과를 바꿀 수 있는 변경이 쿼리에 보여야 한다. 그래서 쿼리 앞에서 플러시가 일어날 수 있다. 이 장의 주석은 변경을 커밋할 때까지 미루는 구현체의 것이다. 미루어 두면 한 엔티티를 여러 번 고쳐도 마지막 값으로 한 번만 UPDATE할 수 있고, 커밋하지 않고 되돌리면 보내지 않은 SQL은 보낼 일이 없다.

플러시는 진행 중인 트랜잭션 안에서만 할 수 있다. 그래서 변경을 데이터베이스에 보내려면 트랜잭션이 있어야 한다. 플러시는 변경을 데이터베이스에 보내는 일이고, 커밋은 트랜잭션을 확정하는 일이다. 플러시한 변경도 커밋하기 전이면 되돌릴 수 있다.

### 쓸 때 읽어 온다

`Member`의 `team`에 적은 `fetch = FetchType.LAZY`는 가리키는 엔티티를 처음 쓸 때 읽어 오라는 뜻이다. 이것을 **지연 로딩**이라 한다.

```java
Member m = em.find(Member.class, 1L);
// SQL: SELECT MEMBER
Team team = m.getTeam();
// SQL: 없음
String name = team.getName();
// SQL: SELECT TEAM
// name은 "개발"
```

예에서 `find`는 `MEMBER`만 읽는다. 팀을 읽는 SELECT는 팀의 이름을 물을 때 나간다.

지연 로딩을 어떻게 이루는지는 명세가 정하지 않는다. 주석의 구현체는 `Team`을 물려받은 클래스를 만들어, 팀의 값을 읽어 오지 않은 그 클래스의 객체를 `team` 필드에 넣어 둔다. `Team`을 물려받았으므로 `Team`으로 다룰 수 있다. 값을 읽어 오기 전에 엔티티의 자리를 대신하는 이런 객체를 **프록시**라 한다. 값이 필요한 메서드가 처음 불릴 때 프록시가 SELECT를 실행해 팀의 값을 읽어 온다.

2절에서는 `null`이 팀이 없다는 뜻인지 읽지 않았다는 뜻인지를 SQL을 열어 보아야 알았다. 관리되는 회원에서는 팀을 미리 읽어 두지 않았어도, 팀의 값이 필요할 때 구현체가 읽어 올 수 있다. 그래서 객체를 쓰는 쪽은 팀을 어느 SQL이 읽었는지 몰라도 참조를 따라갈 수 있다.

명세에서 `LAZY`는 가리키는 엔티티를 쓸 때까지 읽기를 미루어도 된다는 힌트다. 구현체는 미루지 않아도 된다. `EAGER`는 회원을 읽을 때 팀도 읽어 두어야 한다는 요구다. 조인으로 읽을지 SELECT를 따로 보낼지는 구현체가 정한다. `@ManyToOne`에 `fetch`를 적지 않으면 `EAGER`다.

---

## 6. JPA가 맡지 않는 것

JPA가 맡는 것은 SQL을 적는 일과 옮겨 적는 일이다. SQL을 실행하는 일은 없어지지 않는다. 둘째 원리의 다른 면이다. 셋째 원리에도 범위가 있다. 같은 객체를 주고 변경을 알아내 반영하는 약속은 영속성 컨텍스트 안에서 선다.

{{< callout type="warning" >}}
**SQL을 적지 않는다고 SQL이 나가지 않는 것은 아니다.** 지연 로딩으로 읽어 오는 SELECT는 코드에 보이지 않는다. 회원 여럿을 쿼리 하나로 읽은 뒤 회원마다 팀의 이름을 쓰면, 읽어 오지 않은 팀마다 SELECT가 하나씩 더 나갈 수 있다. 팀이 모두 다르고 구현체가 팀을 하나씩 읽어 오면 회원 수만큼 더 나간다. 참조를 따라가는 코드에도 SQL을 실행하는 비용이 들 수 있다.
{{< /callout >}}

| JPA가 맡지 않는 것 | 뜻 | 왜 |
|:----|:----|:---|
| 나가는 SQL을 원하는 수와 모양으로 맞추는 일 | 같은 코드도 매핑과 쓰는 방식, 구현체에 따라 다른 SQL이 된다 | 명세는 호출의 결과를 정하고, 어떤 SQL로 이룰지는 구현체에 맡긴다 |
| 영속성 컨텍스트 밖의 객체 | 같은 객체라는 약속, 변경 감지, 지연 로딩은 엔티티 매니저가 맡아 둔 엔티티에만 선다 | 맡아 두지 않은 객체는 JPA가 기억하지 못한다 |
| 무엇을 조회할지 정하는 일 | 팀마다 회원이 몇인지처럼 어떤 결과가 필요한지는 사람이 쿼리로 적는다 | 매핑만으로는 어떤 결과가 필요한지 알 수 없다 |
| 테이블의 설계 | 어떤 테이블과 컬럼과 인덱스를 둘지는 그대로 사람이 정한다 | 매핑은 있는 구조를 잇는 정보다 |

JPA는 SQL을 직접 실행하는 길도 열어 둔다. JPQL로 적기 어려운 조회는 SQL로 적고, 객체를 저장하고 고치는 일은 매핑에 맡길 수 있다.

---

## 7. 수정 하나를 따라가기

5절의 이름을 바꾸는 조각을 처음부터 끝까지 따라간다.

| 차례 | 일어나는 일 | 왜 |
|:----|:----|:---|
| 1 | `em.find(Member.class, 1L)`을 부른다. 영속성 컨텍스트에 기본 키 1의 회원이 없다 | 맡아 둔 객체가 있으면 그것을 준다. 셋째 원리 |
| 2 | 구현체가 `Member`의 매핑에서 SELECT를 만들어 JDBC로 실행한다 | SQL은 매핑에서 나온다. 둘째 원리 |
| 3 | 결과의 컬럼을 `Member` 객체의 필드에 옮긴다. `TEAM_ID`의 값은 `team` 필드가 가리킬 팀을 정한다. 5절의 구현체는 그 자리에 프록시를 둔다 | 옮겨 적는 일을 구현체가 한다. 첫째 원리 |
| 4 | 그 객체를 영속성 컨텍스트에 두고 돌려준다 | 건넨 객체를 맡아 둔다. 셋째 원리 |
| 5 | `m.setName("박")`이 필드의 값을 바꾼다. SQL은 나가지 않는다 | 이 구현체는 바뀐 값을 데이터베이스에 보내는 일을 플러시까지 미룬다 |
| 6 | `tx.commit()`을 부르면 플러시가 일어난다. 이름이 바뀐 회원이 보낼 대상이 된다 | 맡아 둔 객체이므로 바뀐 것을 알아낼 수 있다. 셋째 원리 |
| 7 | 구현체가 UPDATE를 만들어 실행하고, 트랜잭션을 커밋한다 | 데이터베이스로 가는 것은 SQL이다. 둘째 원리 |

---

## 핵심 정리

| 항목 | 핵심 | 왜 |
|:----|:----|:---|
| 옮겨 적는 코드 | 필드를 `?` 자리에, 결과의 컬럼을 필드에 옮긴다 | 객체와 테이블이 데이터를 다르게 나타낸다 |
| 필드 추가 | 그 필드를 다루는 SQL과 옮겨 적는 코드를 함께 고친다 | 예에서는 SQL과 옮겨 적는 코드에 컬럼을 하나씩 적는다 |
| 상속 | 테이블에는 물려받는 관계가 없어 다른 구조로 옮긴다. `JOINED`는 클래스마다 테이블을 두고 같은 기본 키로 잇는다 | 관계형 모델에는 테이블이 컬럼을 물려받는 관계가 없다 |
| 연관관계 | 참조 하나는 한 방향이고, 외래 키는 어느 쪽에서든 조인한다 | 참조는 한 객체의 필드이고 외래 키는 두 테이블이 견주는 값이다 |
| 탐색 | SQL로 만든 객체는 그 SQL이 읽어 온 데까지만 갈 수 있다 | 조회한 결과에서 객체로 옮겨 둔 값과 참조만 따라갈 수 있다 |
| 식별 | 같은 행을 두 번 읽어 그때마다 새 객체에 옮기면 객체가 둘이다 | 객체는 만들 때마다 다른 객체이고, 행은 기본 키가 같으면 같은 행이다 |
| ORM | 매핑을 적어 두고 SQL 만들기와 옮겨 적기를 맡긴다 | 옮겨 적는 규칙은 정해져 있다 |
| JPA | 자바의 ORM 표준. 명세이고, 구현체가 SQL을 만든다 | 애플리케이션은 명세의 타입으로 코드를 쓴다 |
| 매핑 | `@Entity`, `@Id`, `@Inheritance`, `@ManyToOne`, `@JoinColumn` | SQL이 여기에서 나온다 |
| JPQL | 엔티티와 필드의 이름으로 적는 쿼리 | 매핑을 거쳐 SQL이 된다 |
| 영속성 컨텍스트 | 엔티티 매니저가 엔티티를 종류와 기본 키로 구별해 맡아 두는 자리. 같은 엔티티에는 같은 객체를 준다 | 같은 객체, 변경 감지, 지연 로딩이 여기에서 나온다 |
| 변경 감지 | 관리되는 엔티티의 값이 바뀐 것을 알아낸다. 있던 회원의 이름을 바꾼 예에서는 UPDATE로 반영된다 | 맡아 둔 객체이므로 알아낼 수 있다 |
| 플러시 | 변경을 데이터베이스에 보낸다. 늦어도 커밋하기 전에 일어나고, 트랜잭션 안에서만 할 수 있다 | 플러시는 보내는 일이고 커밋은 확정하는 일이다 |
| 지연 로딩 | 가리키는 엔티티를 읽는 일을 쓸 때까지 미룬다. `LAZY`는 힌트이고 `EAGER`는 요구다 | 객체를 쓰는 쪽이 어느 SQL이 읽었는지 몰라도 참조를 따라갈 수 있다 |
| 남는 일 | SQL은 실행된다. 매핑과 객체를 쓰는 방식에 따라 SQL의 수와 나가는 때가 달라진다 | JPA는 SQL을 없애지 않는다 |

{{< callout type="info" >}}
**용어 정리**
- **매핑**: 클래스와 테이블, 필드와 컬럼, 참조와 외래 키의 대응
- **ORM**: 매핑을 적어 두고 SQL을 만들고 실행하고 결과를 객체로 옮기는 일을 라이브러리에 맡기는 기술
- **JPA**: 자바의 ORM 표준. 자카르타 퍼시스턴스 명세를 부르는 이름
- **구현체**: 명세대로 SQL을 만들고 실행하는 라이브러리
- **엔티티**: JPA가 테이블의 행으로 저장하도록 지정한 클래스, 또는 그 객체. 이 장에서는 `@Entity`로 지정한다
- **DAO**: 데이터베이스에 접근하는 코드를 모아 둔 객체
- **슈퍼타입과 서브타입**: 데이터 모델에서 여러 종류를 아우르는 타입과 그 가운데 한 종류를 나타내는 타입
- **외래 키**: 한 테이블의 키를 참조하도록 제약을 둔 컬럼 또는 컬럼의 묶음
- **엔티티 매니저**: 엔티티를 저장하고 찾는 JPA의 창구. `EntityManager`
- **JPQL**: 엔티티와 필드의 이름으로 적는 JPA의 쿼리 언어
- **영속성 컨텍스트**: 엔티티 매니저가 엔티티를 종류와 기본 키로 구별해 맡아 두는 자리
- **변경 감지**: 관리되는 엔티티 가운데 값이 바뀐 것을 알아내는 일
- **플러시**: 영속성 컨텍스트의 변경을 데이터베이스에 보내는 일
- **지연 로딩**: 가리키는 엔티티를 읽는 일을 그 엔티티를 쓸 때까지 미루는 것
- **프록시**: 값을 읽어 오기 전에 엔티티의 자리를 대신하는 객체. 지연 로딩을 이루는 한 방법이다
{{< /callout >}}
