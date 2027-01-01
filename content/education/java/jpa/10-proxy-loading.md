---
title: "Chapter 10. 프록시와 연관관계 관리"
description: "엔티티 매니저가 돌려주는 엔티티 객체에는 읽지 않은 상태가 있을 수 있고 그 상태는 영속성 컨텍스트가 객체를 맡고 있는 동안에 읽어 올 수 있다는 것, 관계의 대상을 언제 읽을지는 매핑에 적고 EAGER는 요구이고 LAZY는 힌트라는 것, 엔티티 매니저의 연산은 넘긴 엔티티에 적용되고 관계의 cascade에 그 연산을 적으면 관계가 가리키는 엔티티에도 적용된다는 것을 바탕으로 프록시, 즉시 로딩과 지연 로딩, 떼어 낸 엔티티의 읽지 않은 상태, 영속성 전이, 고아 객체 제거를 정리한다"
summary: "getReference와 프록시, 즉시 로딩과 지연 로딩, 떼어 낸 뒤의 읽지 않은 상태, 영속성 전이, 고아 객체 제거"
date: 2025-12-25
weight: 10
---

회원을 찾을 때 회원이 속한 팀도 함께 읽어 와야 하는가. 팀을 쓰지 않는 코드에는 필요 없는 SQL이고, 그렇다고 읽지 않은 팀의 자리에 `null`을 두면 팀이 없는 회원과 구별할 수 없다. 게시글을 저장할 때 게시글에 붙인 사진을 하나씩 따로 저장해야 하는가. 이 장의 예에서는 이런 일이 일어난다. 회원을 찾은 뒤 팀의 이름을 처음 물을 때 팀을 읽는 SELECT가 나간다. 회원 셋을 찾는 쿼리 하나에 팀을 읽는 SELECT가 둘 따라 나간다. 게시글 하나만 `persist`하는데 사진의 INSERT도 나간다. 세 일을 이해하려면 엔티티 매니저가 읽지 않은 엔티티를 무엇으로 나타내는지, 관계의 대상을 읽는 때를 어디에 적는지, 엔티티 매니저의 연산이 어느 엔티티에까지 적용되는지 알아야 한다. JPA는 객체와 테이블 사이의 매핑을 적어 두면 그에 따라 객체를 테이블에 저장하고 꺼내 주는 자바의 표준이고, 명세대로 일하는 라이브러리를 구현체라 한다. 엔티티는 JPA가 테이블의 행으로 저장하도록 지정한 클래스와 그 객체다. 엔티티 사이의 관계는 객체에서는 참조로, 테이블에서는 다른 행의 기본 키를 담은 외래 키 컬럼으로 나타낸다. 이 장은 상태를 읽지 않은 엔티티 객체, 관계의 대상을 읽는 때, 영속성 컨텍스트에서 떼어 낸 뒤의 읽지 않은 상태, 엔티티 매니저의 연산을 관계를 따라 퍼뜨리는 설정을 다룬다. 쿼리 언어의 문법, `find`나 쿼리마다 함께 읽을 관계를 따로 지정하는 방법, 떼어 낸 엔티티를 영속성 컨텍스트에 다시 합치는 일은 다루지 않는다. 자바 예는 `import`를 줄였다. 원리는 셋이다.

첫째, **엔티티 매니저가 돌려주는 엔티티 객체에는 읽지 않은 상태가 있을 수 있다. 영속성 컨텍스트가 그 객체를 맡고 있는 동안에는 읽지 않은 상태를 처음 쓸 때 읽어 올 수 있다.** 상태를 뒤에 읽을 수 있도록 엔티티의 자리를 대신하는 객체를 프록시라 부른다. 영속성 컨텍스트에서 떼어 낸 뒤에는 읽지 않은 상태를 쓸 수 있다는 보장이 없다.

둘째, **관계의 대상을 언제 읽을지는 매핑에 적는다. `EAGER`는 엔티티를 읽을 때 대상도 읽어 두라는 요구이고, `LAZY`는 대상을 처음 쓸 때 읽어도 된다는 힌트다.** 매핑에 적은 설정은 엔티티를 `find`로 찾을 때도 쿼리로 찾을 때도 쓰인다.

셋째, **`persist`나 `remove` 같은 엔티티 매니저의 연산은 넘긴 엔티티에 적용되고, 관계의 `cascade`에 그 연산을 적으면 그 관계가 가리키는 엔티티에도 적용된다.** 관계에서 빠진 엔티티를 지우게 하는 `orphanRemoval`도 관계에 적는 설정이다.

---

## 1. 상태를 읽지 않은 엔티티 객체

```text
┌────── 엔티티를 얻는 두 메서드 ───────┐
│ find         엔티티를 찾아 돌려준다  │
│              없으면 null이다         │
├──────────────────────────────────────┤
│ getReference 상태를 읽지 않은 객체를 │
│              돌려줄 수 있다          │
│              상태는 뒤에 읽어도 된다 │
└──────────────────────────────────────┘
```

엔티티를 저장하고 찾는 창구가 **엔티티 매니저**다. 엔티티 매니저의 `find`는 엔티티 클래스와 기본 키를 받아 엔티티를 찾아 돌려준다. `getReference`도 같은 둘을 받지만, 명세는 이 메서드가 돌려주는 객체의 상태를 뒤에 읽어도 된다고 정한다. 첫째 원리다. 돌려받은 객체는 그 엔티티의 클래스로 다룰 수 있다. 상태를 뒤에 읽을 수 있도록 엔티티의 자리를 대신하는 객체를 **프록시**라 부른다. 상태를 어느 때에 어디에서 읽는지는 구현체가 정하고, `getReference`에서 곧바로 읽어도 된다. 예의 구현체는 상태를 처음 쓸 때 데이터베이스에서 읽는다.

엔티티 매니저는 **엔티티 매니저 팩토리**에서 만든다. 엔티티 매니저가 맡아 둔 엔티티 객체의 모음을 **영속성 컨텍스트**라 한다. 영속성 컨텍스트에는 같은 엔티티를 나타내는 객체가 하나만 있고, 찾는 엔티티가 영속성 컨텍스트에 있으면 `find`는 그 객체를 돌려준다. `persist`는 넘긴 새 엔티티를 영속성 컨텍스트에 등록하고, `remove`는 넘긴 엔티티를 지울 것으로 표시한다. 영속성 컨텍스트에 든 엔티티 가운데 지울 것으로 표시하지 않은 것을 **관리되는 엔티티**라 한다. 등록과 수정과 삭제를 데이터베이스에 보내는 일을 **플러시**라 한다. 플러시는 커밋할 때와 `flush()`를 부를 때 일어나고, 구현체는 그 밖의 때에도 변경을 보낼 수 있다. 관리되는 엔티티의 이름 같은 값을 바꾸면 `persist`를 다시 부르지 않아도 플러시할 때 그 변경이 데이터베이스에 반영된다. `clear()`는 영속성 컨텍스트를 비운다. 이 장의 예는 애플리케이션이 엔티티 매니저를 직접 만들고, 엔티티 매니저에서 얻은 `EntityTransaction`으로 트랜잭션도 직접 시작하고 끝내는 방식이다. 이 방식에서는 커밋한 뒤에도 영속성 컨텍스트가 유지된다. 이 장의 조각에서 `emf`는 엔티티 매니저 팩토리이고, `em`은 `emf.createEntityManager()`로 새로 만든 엔티티 매니저이며, `tx`는 `em.getTransaction()`으로 얻은 `EntityTransaction`이다. `em`과 `tx`를 쓰는 조각은 `tx.begin()`을 불러 둔 데서 시작한다. 조각이 예외 없이 끝났는데 트랜잭션이 진행 중이면 조각 뒤에 커밋한다고 본다. 조각마다 테이블을 새로 만들어 본문의 INSERT가 넣는 행을 채우고, 새 엔티티 매니저 팩토리와 새 엔티티 매니저로 시작한다. 앞에서 정의한 클래스와 테이블과 행은 뒤의 예에서도 이어 쓰고, 같은 이름의 클래스를 다시 정의하면 그 뒤부터는 새 정의를 쓴다. 예의 엔티티는 기본 키의 값을 코드가 넣는다.

`// SQL:` 주석은 바로 위 문장을 실행하는 동안 데이터베이스로 나가는 SQL의 종류와 테이블을 적은 것이다. 쉼표로 이은 것은 그 차례로 나가는 SQL이고, `없음`은 나가는 SQL이 없다는 뜻이다. SELECT 하나가 테이블 여럿을 읽으면 테이블 이름을 `JOIN`으로 이어 적는다. 주석의 `JOIN`은 테이블을 조인한다는 뜻으로만 쓰고, 조인의 종류는 나타내지 않는다. 이 주석은 한 구현체가 보내는 SQL을 적은 것이다. SQL의 수와 모양, 나가는 때와 순서는 구현체에 따라 다를 수 있다. 트랜잭션을 커밋하거나 롤백하는 일 자체는 이 주석에 적지 않는다.

```sql
CREATE TABLE TEAM (
  ID BIGINT PRIMARY KEY,
  NAME VARCHAR(100)
);
```

```sql
INSERT INTO TEAM VALUES (1, '개발');
INSERT INTO TEAM VALUES (2, '운영');
```

```java
@Entity
public class Team {
  @Id
  private Long id;
  private String name;

  protected Team() {}

  public Long getId() {
    return id;
  }

  public String getName() {
    return name;
  }
}
```

`@Entity`는 이 클래스를 엔티티로 지정하고, `@Id`는 기본 키가 되는 필드를 표시한다. 이 장의 예는 매핑을 필드에 적는다. 엔티티의 이름을 따로 적지 않으면 패키지 이름을 뺀 클래스 이름이 쓰인다. 테이블의 이름을 따로 적지 않으면 엔티티의 이름이, 컬럼의 이름을 따로 적지 않으면 필드의 이름이 쓰이고, 다른 이름은 `@Table`과 `@Column`의 `name`에 적는다. SQL 표준에서 따옴표로 감싸지 않은 이름은 대소문자를 가리지 않으므로, 이 규칙을 따르는 데이터베이스에서는 `Team`과 `TEAM`, `name`과 `NAME`이 저마다 같은 이름이다. 명세는 엔티티 클래스에 인자 없는 생성자를 두게 하고, 그 생성자가 `public`이나 `protected`여야 한다고 정한다. `Team`의 `protected Team() {}`이 그 생성자다.

```java
Team ref =
    em.getReference(Team.class, 1L);
// SQL: 없음
String name = ref.getName();
// SQL: SELECT TEAM
// name은 "개발"
String again = ref.getName();
// SQL: 없음
Team found = em.find(Team.class, 1L);
// SQL: 없음
boolean same = found == ref;
// same은 true
```

예의 구현체는 `getReference`에서 SQL을 보내지 않고 프록시를 돌려준다. `getName()`을 처음 부를 때 팀을 읽는 SELECT가 나가고, 읽은 상태는 그 객체에 남아서 둘째 호출에는 SQL이 없다. `getReference`가 돌려준 프록시도 관리되는 엔티티다. 영속성 컨텍스트에는 같은 엔티티를 나타내는 객체가 하나만 있으므로, 같은 기본 키로 `find`를 부르면 그 프록시가 나온다. 차례가 반대여도 같은 객체가 나온다.

```java
Team found = em.find(Team.class, 1L);
// SQL: SELECT TEAM
Team ref =
    em.getReference(Team.class, 1L);
// SQL: 없음
boolean same = ref == found;
// same은 true
```

`find`로 읽은 팀이 영속성 컨텍스트에 있으므로 `getReference`는 그 객체를 돌려준다. 예의 구현체에서 이 객체의 클래스는 `Team`이다.

### 프록시의 클래스

명세는 프록시를 어떻게 만드는지 정하지 않는다. 예의 구현체는 실행 중에 엔티티 클래스를 상속한 클래스를 만들고, 그 클래스의 객체를 프록시로 돌려준다.

```java
Team ref =
    em.getReference(Team.class, 1L);
boolean isTeam = ref instanceof Team;
// isTeam은 true
boolean exact =
    ref.getClass() == Team.class;
// exact는 false
Long id = ref.getId();
// SQL: 없음
// id는 1
ref.getName();
// SQL: SELECT TEAM
boolean still =
    ref.getClass() == Team.class;
// still은 false
```

예의 프록시는 `Team`을 상속한 클래스의 객체다. 그래서 `Team` 타입의 변수에 담기고 `instanceof Team`이 참이지만, `getClass()`는 `Team.class`가 아니다. 상태를 읽은 뒤에도 객체는 그대로 프록시다. 이 클래스는 `Team`의 메서드를 다시 정의해서, 메서드가 불렸을 때 상태를 읽지 않았으면 영속성 컨텍스트를 거쳐 읽는다. 예의 구현체는 기본 키를 돌려주는 `getId()`에는 SQL 없이 답한다. `getReference`에 넘긴 기본 키를 프록시가 가지고 있기 때문이다.

명세가 엔티티 클래스에 두는 조건 가운데 다음 셋이 이 방식과 이어진다.

| 명세의 조건 | 왜 |
|:----|:---|
| 엔티티 클래스는 `final`이 아니다 | 구현체가 엔티티 클래스를 상속한 클래스를 만들 수 있어야 한다 |
| 엔티티의 메서드는 `final`이 아니다 | 상속한 클래스가 메서드를 다시 정의해, 메서드가 불릴 때 상태를 읽을 수 있어야 한다 |
| 엔티티 밖의 코드는 엔티티의 필드에 직접 접근하지 않고 메서드로 상태를 다룬다 | 필드에 직접 접근하는 코드는 메서드를 거치지 않아서, 상태를 읽는 일이 시작되지 않는다 |

셋째 조건은 같은 클래스의 다른 객체에도 해당한다. 명세는 엔티티의 필드를 그 엔티티 객체 자신의 메서드 안에서만 직접 쓰게 한다.

### 없는 엔티티

```java
Team none = em.find(Team.class, 99L);
// none은 null
Team ref =
    em.getReference(Team.class, 99L);
ref.getName();
// 실행하면 EntityNotFoundException
```

기본 키가 99인 팀은 없다. `find`는 `null`을 돌려준다. `getReference`는 엔티티가 있는지 확인하는 일도 뒤로 미룰 수 있다. 명세는 없는 엔티티의 상태에 처음 접근할 때 `EntityNotFoundException`을 던진다고 정하고, 구현체가 `getReference`를 부를 때 던지는 것도 허용한다. 예의 구현체는 `getName()`에서 던진다.

---

## 2. 관계의 대상을 언제 읽는가

회원 하나가 속할 수 있는 팀은 많아야 하나다. 회원을 읽을 때 팀도 읽어 둘지, 팀을 처음 쓸 때 읽을지는 관계의 매핑에 `fetch`로 적는다. 둘째 원리다. 엔티티를 읽을 때 관계의 대상도 읽어 두는 것을 **즉시 로딩**, 대상을 처음 쓸 때까지 읽기를 미루는 것을 **지연 로딩**이라 한다.

| `fetch` | 뜻 | 구현체가 할 일 | 왜 |
|:----|:----|:----|:---|
| `FetchType.EAGER` | 엔티티를 읽을 때 대상도 읽어 둔다 | 지켜야 하는 요구다 | 엔티티를 받은 코드가 대상이 읽혀 있다고 보고 쓸 수 있어야 한다 |
| `FetchType.LAZY` | 대상을 처음 쓸 때 읽어도 된다 | 힌트다. 구현체는 곧바로 읽어도 된다 | 미루면 대상을 쓰지 않는 코드에서 읽는 양이 준다. 명세는 구현체가 대상을 미리 읽는 것도 허용한다 |

`fetch`를 적지 않았을 때의 값은 관계의 종류에 따라 다르다.

| 관계 | `fetch`를 적지 않았을 때 | 왜 |
|:----|:----|:---|
| `@ManyToOne`, `@OneToOne` | `EAGER` | 이 관계가 직접 가리키는 엔티티는 많아야 하나다 |
| `@OneToMany`, `@ManyToMany` | `LAZY` | 이 관계가 가리키는 엔티티의 수에는 정해진 한도가 없다 |

명세는 기본값을 이렇게 둔 이유를 적지 않는다. 표의 이유는 두 종류의 관계가 가리키는 엔티티의 수에서 읽어 낸 풀이다.

```sql
CREATE TABLE MEMBER (
  ID BIGINT PRIMARY KEY,
  NAME VARCHAR(100),
  TEAM_ID BIGINT,
  FOREIGN KEY (TEAM_ID)
    REFERENCES TEAM (ID)
);
```

```sql
INSERT INTO MEMBER VALUES (1, 'kim', 1);
INSERT INTO MEMBER VALUES (2, 'lee', 1);
INSERT INTO MEMBER VALUES (3, 'han', 2);
```

회원 1번과 2번은 개발 팀에, 3번은 운영 팀에 속한다.

### 엔티티를 읽을 때 함께 읽기

```java
@Entity
public class Member {
  @Id
  private Long id;
  private String name;
  @ManyToOne
  @JoinColumn(name = "TEAM_ID")
  private Team team;

  protected Member() {}

  public String getName() {
    return name;
  }

  public Team getTeam() {
    return team;
  }

  public void setTeam(Team team) {
    this.team = team;
  }
}
```

`@ManyToOne`은 이 필드가 다른 엔티티 하나를 가리키고, 그 하나를 이쪽 엔티티 여럿이 가리킬 수 있다는 표시다. `@JoinColumn`의 `name`은 외래 키 컬럼의 이름이다. `fetch`를 적지 않았으므로 이 관계는 `EAGER`다.

```java
Member kim = em.find(Member.class, 1L);
// SQL: SELECT MEMBER JOIN TEAM
String name = kim.getTeam().getName();
// SQL: 없음
// name은 "개발"
```

예의 구현체는 회원과 팀을 조인한 SELECT 하나로 둘을 함께 읽는다. `find`가 끝났을 때 팀은 읽혀 있고, 팀의 이름을 쓸 때 나가는 SQL은 없다.

```java
List<Member> all = em.createQuery(
    "select m from Member m"
        + " order by m.id",
    Member.class).getResultList();
// SQL: SELECT MEMBER, SELECT TEAM,
//      SELECT TEAM
String name =
    all.get(2).getTeam().getName();
// SQL: 없음
// name은 "운영"
```

`createQuery`에 넘긴 문자열은 엔티티를 대상으로 적은 쿼리이고, 예의 쿼리는 모든 회원을 기본 키의 차례로 찾는다. 예의 구현체는 이 쿼리를 회원의 테이블만 읽는 SELECT 하나로 옮긴다. `EAGER`는 쿼리가 돌려주는 회원에도 적용되므로, 구현체는 결과를 돌려주기 전에 회원들이 가리키는 팀을 읽어 두어야 한다. 예에서는 팀마다 SELECT가 하나씩 따라 나간다. 한 번의 조회로 얻은 엔티티들이 가리키는 대상을 읽으려고 대상마다 SELECT가 따라 나가는 이 일을 **N+1 문제**라 부른다. 회원마다 팀이 다르면 회원 N명을 찾는 SELECT 하나에 팀의 SELECT N개가 따라 나간다. 예에서는 회원 셋이 팀 둘에 속해 있어 팀의 SELECT가 둘이다.

### 처음 쓸 때 읽기

```java
@Entity
public class Member {
  @Id
  private Long id;
  private String name;
  @ManyToOne(fetch = FetchType.LAZY)
  @JoinColumn(name = "TEAM_ID")
  private Team team;

  protected Member() {}

  public String getName() {
    return name;
  }

  public Team getTeam() {
    return team;
  }

  public void setTeam(Team team) {
    this.team = team;
  }
}
```

앞의 정의와 다른 곳은 `fetch = FetchType.LAZY` 하나다.

```java
Member kim = em.find(Member.class, 1L);
// SQL: SELECT MEMBER
Team team = kim.getTeam();
// SQL: 없음
boolean exact =
    team.getClass() == Team.class;
// exact는 false
String name = team.getName();
// SQL: SELECT TEAM
// name은 "개발"
Member lee = em.find(Member.class, 2L);
// SQL: SELECT MEMBER
boolean same = lee.getTeam() == team;
// same은 true
```

예의 구현체는 회원만 읽고, `team` 필드에는 팀의 프록시를 넣어 둔다. 회원의 행에 있는 `TEAM_ID`의 값이 그 프록시의 기본 키다. 팀의 이름을 처음 쓸 때 팀을 읽는 SELECT가 나간다. 첫째 원리다. 같은 팀에 속한 둘째 회원의 `team`은 같은 프록시를 가리킨다. 영속성 컨텍스트에 같은 엔티티를 나타내는 객체는 하나이기 때문이다. `TEAM_ID`가 NULL인 회원은 가리키는 팀이 없으므로, 그 회원의 `team`은 프록시가 아니라 `null`이다.

```java
List<Member> all = em.createQuery(
    "select m from Member m"
        + " order by m.id",
    Member.class).getResultList();
// SQL: SELECT MEMBER
String first =
    all.get(0).getTeam().getName();
// SQL: SELECT TEAM
String second =
    all.get(1).getTeam().getName();
// SQL: 없음
String third =
    all.get(2).getTeam().getName();
// SQL: SELECT TEAM
// third는 "운영"
```

쿼리가 끝났을 때 회원 셋의 `team`에는 프록시가 들어 있다. 첫째 회원의 팀 이름을 쓸 때 팀 하나를 읽고, 같은 팀에 속한 둘째 회원에서는 SQL이 없고, 셋째 회원에서 다른 팀을 읽는다. 팀을 읽는 SELECT의 수는 `EAGER`일 때와 같다. 회원들의 팀을 모두 쓰는 코드에서는 `LAZY`로 바꾸어도 N+1 문제가 남는다. 다른 것은 SELECT가 나가는 때다. 팀의 이름을 쓰지 않는 코드에서는 이 SELECT들이 나가지 않는다.

| 하는 일 | `EAGER` | `LAZY` | 왜 |
|:----|:----|:----|:---|
| `find`로 회원 하나를 찾는다 | 예에서 회원과 팀을 조인한 SELECT 하나 | 예에서 회원의 SELECT 하나 | `EAGER`에서는 `find`가 끝났을 때 팀도 읽혀 있어야 한다 |
| 쿼리로 회원 셋을 찾는다 | 예에서 회원의 SELECT 하나에 팀의 SELECT 둘이 따라 나간다 | 예에서 회원의 SELECT 하나 | `EAGER`는 쿼리가 돌려주는 회원에도 적용된다 |
| 팀의 이름을 처음 쓴다 | 예에서 SQL이 없다 | 예에서 그 팀의 SELECT 하나 | 예의 구현체는 `LAZY`인 관계의 읽지 않은 팀을 프록시로 나타낸다 |
| 팀을 쓰지 않는다 | 예에서 팀을 읽는 SQL이 나간다 | 예에서 팀을 읽는 SQL이 없다 | `EAGER`는 팀을 읽어 둘 것을 요구하고, `LAZY`는 팀을 쓸 때까지 미루는 것을 허용한다 |

### 기본 키만 필요할 때

```java
Member kim = em.find(Member.class, 1L);
// SQL: SELECT MEMBER
Team ops =
    em.getReference(Team.class, 2L);
// SQL: 없음
kim.setTeam(ops);
tx.commit();
// SQL: UPDATE MEMBER
```

회원의 팀을 바꿀 때 회원의 행에 들어가는 것은 팀의 기본 키뿐이다. `getReference`로 얻은 프록시는 기본 키를 가지고 있으므로, 예에서 팀을 읽는 SELECT 없이 회원의 UPDATE만 나간다. 예의 테이블은 `TEAM_ID`에 외래 키 제약이 있어서, 그 기본 키의 팀이 없으면 데이터베이스가 이 UPDATE를 받지 않는다.

### 컬렉션인 관계

게시글 하나에 사진이 여럿 붙을 수 있다. 사진 하나가 딸릴 수 있는 게시글은 많아야 하나다.

```sql
CREATE TABLE POST (
  ID BIGINT PRIMARY KEY,
  TITLE VARCHAR(100)
);
CREATE TABLE PHOTO (
  ID BIGINT PRIMARY KEY,
  FILE_NAME VARCHAR(100),
  POST_ID BIGINT,
  FOREIGN KEY (POST_ID)
    REFERENCES POST (ID)
);
```

```sql
INSERT INTO POST VALUES (1, '안내');
INSERT INTO PHOTO
  VALUES (1, 'a.png', 1);
INSERT INTO PHOTO
  VALUES (2, 'b.png', 1);
```

```java
@Entity
public class Photo {
  @Id
  private Long id;
  @Column(name = "FILE_NAME")
  private String fileName;
  @ManyToOne(fetch = FetchType.LAZY)
  @JoinColumn(name = "POST_ID")
  private Post post;

  protected Photo() {}

  public Photo(
      Long id, String fileName) {
    this.id = id;
    this.fileName = fileName;
  }

  public Long getId() {
    return id;
  }

  public void setPost(Post post) {
    this.post = post;
  }
}
```

```java
@Entity
public class Post {
  @Id
  private Long id;
  private String title;
  @OneToMany(mappedBy = "post")
  private List<Photo> photos =
      new ArrayList<>();

  protected Post() {}

  public List<Photo> getPhotos() {
    return photos;
  }
}
```

외래 키 `POST_ID`는 사진의 테이블에 있고, `Photo`의 `post` 참조가 그 컬럼에 대응한다. `Post`의 `photos`는 같은 관계를 게시글 쪽에서 본 컬렉션이다. `@OneToMany`는 이 엔티티 하나가 상대 엔티티 여럿을 가리킨다는 표시이고, `mappedBy = "post"`는 이 컬렉션이 `Photo`의 `post`와 같은 관계를 나타낸다는 표시다. 데이터베이스에 관계를 쓸 때 구현체가 보는 것은 `Photo`의 `post`다. `@OneToMany`에 `fetch`를 적지 않았으므로 이 컬렉션은 `LAZY`다.

```java
Post post = em.find(Post.class, 1L);
// SQL: SELECT POST
List<Photo> photos = post.getPhotos();
// SQL: 없음
boolean plain =
    photos instanceof ArrayList;
// plain은 false
int count = photos.size();
// SQL: SELECT PHOTO
// count는 2
```

예의 구현체는 게시글만 읽고, `photos` 필드에는 자기가 만든 컬렉션 객체를 넣어 둔다. 필드를 `ArrayList`로 초기화해 두었어도 찾은 게시글의 컬렉션은 `ArrayList`가 아니다. 이 객체는 `List`이고, 원소가 필요한 메서드가 처음 불릴 때 사진을 읽는다. 엔티티 하나의 자리를 프록시가 대신하듯, 컬렉션의 자리는 이 컬렉션 객체가 대신한다. 첫째 원리다. 명세는 컬렉션인 필드를 `Collection`, `List`, `Set`, `Map` 가운데 하나의 인터페이스 타입으로 선언하게 하고, 엔티티가 관리되는 엔티티가 된 뒤에는 그 인터페이스 타입으로만 다루게 한다.

---

## 3. 영속성 컨텍스트에서 떼어 낸 뒤

영속성 컨텍스트가 객체를 맡고 있는 동안에는 읽지 않은 상태를 처음 쓸 때 읽어 올 수 있다. 첫째 원리다. 그래서 엔티티가 영속성 컨텍스트 밖으로 나간 뒤에는 읽지 않은 상태를 쓸 수 있는지가 문제가 된다. `clear()`로 영속성 컨텍스트를 비우거나 엔티티 매니저를 닫으면 그 안에 있던 엔티티는 모두 영속성 컨텍스트에서 떼어 낸 엔티티가 된다. `detach`는 넘긴 엔티티를 떼어 내고, `cascade`에 `DETACH`를 적은 관계가 있으면 그 관계가 가리키는 엔티티도 떼어 낸다(4절). 명세는 떼어 낸 뒤에 쓸 수 있는 것을 둘로 나누어 정한다. 어느 엔티티를 쓸 수 있는지가 하나이고, 그 엔티티의 어느 상태를 쓸 수 있는지가 다른 하나다. 다음이 거기에 든다.

| 구분 | 떼어 낸 뒤에 쓸 수 있는 것 | 왜 |
|:----|:----|:---|
| 엔티티 | `find`나 쿼리로 얻은 엔티티 | 엔티티를 찾을 때 그 상태를 읽는다 |
| 엔티티 | 떼어 내기 전에 코드가 기본 키가 아닌 상태에 접근한 엔티티 | 그 상태에 접근할 때 엔티티의 상태가 읽힌다 |
| 엔티티 | 위의 엔티티에서 `EAGER`인 관계를 따라 닿는 엔티티 | 출발점인 엔티티를 읽을 때 그 관계의 대상도 읽혀 있다 |
| 상태 | 쓸 수 있는 엔티티의 필드 가운데 `fetch`가 `EAGER`인 것과, 떼어 내기 전에 코드가 접근한 것 | 엔티티를 읽을 때나 필드에 접근할 때 읽혀 있다 |

`fetch`를 적지 않은 필드는 기본값을 따르므로, `fetch`를 적지 않은 컬렉션은 `LAZY`다. `fetch`가 `LAZY`이고 접근한 적이 없는 상태는 떼어 낸 뒤에 쓸 수 있다는 보장이 없다. 그런 상태에 접근했을 때 일어나는 일은 명세가 정하지 않는다. 관계의 참조를 얻은 것만으로는 그 대상의 상태를 읽은 것이 아니다. 참조가 가리키는 엔티티도 표의 엔티티에 들어야 그 상태를 쓸 수 있다.

```java
Member kim = em.find(Member.class, 1L);
Team team = kim.getTeam();
em.clear();
boolean failed = false;
try {
  team.getName();
} catch (RuntimeException e) {
  failed = true;
}
// failed는 true
```

`kim.getTeam()`은 팀의 참조를 얻을 뿐이고 팀의 상태를 읽지 않는다. 그래서 `clear()` 뒤의 `team`은 상태를 읽지 않은 채 떼어 낸 프록시이고, 표의 어느 엔티티에도 들지 않는다. 예의 구현체는 `getName()`에서 예외를 던진다. 이 조각의 `clear()`는 회원과 팀을 모두 떼어 낸다. `detach(kim)`으로 회원만 떼어 내면, 이 매핑의 `team`에는 `cascade`가 없으므로 팀은 영속성 컨텍스트에 남는다. 컬렉션도 같다. 원소를 읽지 않은 컬렉션을 가진 게시글을 떼어 낸 뒤 그 컬렉션의 `size()`를 부르면 예의 구현체는 예외를 던진다.

```java
PersistenceUnitUtil util =
    emf.getPersistenceUnitUtil();
Member kim = em.find(Member.class, 1L);
// SQL: SELECT MEMBER
boolean before =
    util.isLoaded(kim, "team");
// before는 false
String name = kim.getTeam().getName();
// SQL: SELECT TEAM
boolean after =
    util.isLoaded(kim, "team");
// after는 true
em.clear();
String again = kim.getTeam().getName();
// SQL: 없음
// again은 "개발"
```

떼어 내기 전에 팀의 이름을 읽어 두면 `clear()` 뒤에도 팀의 이름을 쓸 수 있다. 팀이 기본 키가 아닌 상태에 접근한 엔티티가 되기 때문이다. `PersistenceUnitUtil`의 `isLoaded(kim, "team")`은 회원의 `team`이 읽혀 있는지를 알려 준다. 명세는 엔티티 하나를 가리키는 관계가 읽혀 있다고 하려면 그 대상 엔티티의 상태도 읽혀 있어야 한다고 정한다. 예에서 필드에는 프록시가 들어 있지만, 팀의 상태를 읽기 전이어서 `false`이고 읽은 뒤에는 `true`다. `isLoaded`는 읽혀 있는지를 묻는 메서드이고, 읽어 오라는 요청이 아니다. 예에서 이 호출은 SQL을 보내지 않는다.

---

## 4. 연산을 관계 따라 퍼뜨리기

```text
┌──── persist(post)가 닿는 엔티티 ─────┐
│ PERSIST가 없을 때    Post            │
├──────────────────────────────────────┤
│ PERSIST가 있을 때    Post            │
│                      ├ Photo         │
│                      └ Photo         │
└──────────────────────────────────────┘
```

`persist`, `remove` 같은 엔티티 매니저의 연산은 넘긴 엔티티에 적용된다. 관계의 매핑에 있는 `cascade`에 연산을 적으면, 엔티티에 적용한 그 연산이 그 관계가 가리키는 엔티티에도 적용된다. 이것을 **영속성 전이**라 한다. 셋째 원리다. `cascade`에 `PERSIST`가 없는 관계에서는 게시글을 `persist`해도 게시글이 가리키는 새 사진이 함께 등록되지 않는다. 명세는 플러시할 때 관리되는 엔티티가 이런 관계로 등록하지 않은 새 엔티티를 가리키고 있으면 플러시나 커밋이 실패한다고 정한다.

| `CascadeType` | 퍼지는 연산과 그 연산이 하는 일 | 왜 |
|:----|:----|:---|
| `PERSIST` | `persist`. 새 엔티티를 영속성 컨텍스트에 등록한다 | 새 엔티티가 가리키는 새 엔티티도 함께 저장되게 한다 |
| `REMOVE` | `remove`. 엔티티를 지울 것으로 표시한다 | 엔티티를 지울 때 그것에 딸린 엔티티도 함께 지워지게 한다 |
| `MERGE` | `merge`. 떼어 낸 엔티티의 상태를 관리되는 엔티티에 옮긴다 | 떼어 낸 엔티티가 가리키는 엔티티의 상태도 함께 옮겨지게 한다 |
| `DETACH` | `detach`. 엔티티를 영속성 컨텍스트에서 떼어 낸다 | 엔티티가 가리키는 엔티티도 함께 떼어 내게 한다 |
| `REFRESH` | `refresh`. 엔티티의 상태를 데이터베이스에서 다시 읽어 덮어쓴다 | 엔티티가 가리키는 엔티티도 함께 다시 읽히게 한다 |
| `ALL` | 위의 다섯 연산 | 다섯을 모두 적은 것과 같다 |

```java
@Entity
public class Post {
  @Id
  private Long id;
  private String title;
  @OneToMany(
      mappedBy = "post",
      cascade = {
          CascadeType.PERSIST,
          CascadeType.REMOVE})
  private List<Photo> photos =
      new ArrayList<>();

  protected Post() {}

  public Post(Long id, String title) {
    this.id = id;
    this.title = title;
  }

  public void addPhoto(Photo photo) {
    photos.add(photo);
    photo.setPost(this);
  }

  public void removePhoto(Photo photo) {
    if (photos.remove(photo)) {
      photo.setPost(null);
    }
  }
}
```

`cascade`는 관계의 어느 쪽에 적었느냐가 퍼지는 방향을 정한다. 게시글의 `photos`에 적으면 게시글에 적용한 연산이 사진으로 퍼진다. 데이터베이스에 관계를 쓸 때 어느 쪽 참조를 보는지와는 별개의 설정이다. `addPhoto`는 컬렉션에 사진을 넣고 사진의 `post`도 맞춘다. 컬렉션에 넣어야 게시글에 적용한 연산이 그 사진에 퍼지고, `post`를 맞추어야 사진의 행에 `POST_ID`가 들어간다. `removePhoto`는 반대로 컬렉션에서 사진을 빼고, 뺀 사진의 `post`를 `null`로 바꾼다. 그 컬렉션에 없는 사진을 넘기면 아무것도 바꾸지 않는다. 명세는 관계의 양쪽 참조가 서로 맞도록 하는 일을 애플리케이션의 몫으로 둔다.

### 등록을 퍼뜨릴 때

```java
Post post = new Post(2L, "공지");
Photo c = new Photo(3L, "c.png");
post.addPhoto(c);
post.addPhoto(new Photo(4L, "d.png"));
em.persist(post);
// SQL: 없음
boolean managed = em.contains(c);
// managed는 true
tx.commit();
// SQL: INSERT POST, INSERT PHOTO,
//      INSERT PHOTO
```

조각은 `persist`를 게시글에만 부른다. `cascade`에 `PERSIST`가 있으므로 컬렉션에 든 사진 둘에도 `persist`가 적용된다. `contains`는 넘긴 엔티티가 이 영속성 컨텍스트의 관리되는 엔티티인지를 알려 주는데, `persist`가 끝났을 때 사진도 관리되는 엔티티다. 커밋할 때 게시글의 INSERT와 사진 둘의 INSERT가 나간다. 연산이 퍼지는 때와 SQL이 나가는 때는 다를 수 있다. 명세는 `persist`나 `remove`가 퍼진 결과가 곧바로 `contains`에 드러난다고 정하고, SQL은 플러시할 때까지 나가지 않아도 된다.

```java
Post post = em.find(Post.class, 1L);
// SQL: SELECT POST
post.addPhoto(new Photo(5L, "e.png"));
// SQL: 없음
tx.commit();
// SQL: INSERT PHOTO
```

조각은 관리되는 게시글에 새 사진을 넣을 뿐이고, `persist`를 부르는 곳은 없다. 명세는 플러시할 때 관리되는 엔티티가 `cascade`에 `PERSIST`를 적은 관계로 가리키는 엔티티에 `persist`를 적용한다고 정한다. 그래서 커밋할 때 새 사진의 INSERT가 나간다. `persist`는 부를 때에도, 플러시할 때에도 퍼지는 것이다.

### 삭제를 퍼뜨릴 때

```java
Post post = em.find(Post.class, 1L);
// SQL: SELECT POST
em.remove(post);
// SQL: SELECT PHOTO
tx.commit();
// SQL: DELETE PHOTO, DELETE PHOTO,
//      DELETE POST
```

`cascade`에 `REMOVE`가 있으므로 게시글에 적용한 `remove`가 사진 둘에도 적용된다. 예의 구현체는 어느 사진에 적용할지 알아내려고 `remove`에서 컬렉션을 읽는다. `remove`가 적용된 사진은 DELETE가 나가기 전에도 관리되는 엔티티가 아니어서 `contains`가 `false`다. DELETE는 플러시할 때 나가고, 예에서는 사진의 DELETE가 게시글의 DELETE보다 먼저다. 사진의 `POST_ID`가 게시글을 가리키고 있어서, 게시글의 행을 먼저 지우면 외래 키 제약에 걸린다. 2절의 `Post`처럼 `cascade`도 `orphanRemoval`도 적지 않은 매핑에서 사진이 달린 게시글을 `remove`하면 예에서는 게시글의 DELETE만 나가고, 외래 키 제약이 그 DELETE를 받지 않아 커밋이 실패한다.

외래 키 제약에 적는 `ON DELETE CASCADE`는 참조되는 행을 지울 때 그 행을 가리키는 행도 데이터베이스가 함께 지우게 하는 설정이다. `cascade`의 `REMOVE`는 엔티티 매니저가 엔티티마다 `remove`를 적용하는 설정이다. 뒤의 것은 지워지는 엔티티를 영속성 컨텍스트가 알고, 예에서 엔티티마다 DELETE가 하나씩 나간다.

{{< callout type="warning" >}}
다른 엔티티도 가리키는 대상에 `REMOVE`가 퍼지면 그 대상까지 지우려 하게 된다. 명세는 `cascade`의 `REMOVE`를 `@OneToOne`과 `@OneToMany`에만 적용해야 한다고 하고, 다른 관계에 적용한 애플리케이션은 이식성이 없다고 정한다. 예의 구현체에서 회원에서 팀으로 가는 `@ManyToOne`에 `REMOVE`를 적으면 회원 하나를 `remove`할 때 팀에도 `remove`가 적용된다. 그 팀을 가리키는 다른 회원이 남아 있으면 예의 테이블에서는 외래 키 제약이 팀의 DELETE를 받지 않는다.
{{< /callout >}}

---

## 5. 관계에서 빠진 엔티티 지우기

한 사진이 여러 게시글에 함께 딸리는 일은 없다. 게시글과의 관계가 끊어진 사진은 어느 게시글에도 딸려 있지 않게 된다. 먼저 4절의 매핑에서 관계를 끊어 본다.

```java
Post post = em.find(Post.class, 1L);
// SQL: SELECT POST
Photo a = em.find(Photo.class, 1L);
// SQL: SELECT PHOTO
post.removePhoto(a);
// SQL: SELECT PHOTO
tx.commit();
// SQL: UPDATE PHOTO
```

`removePhoto`는 컬렉션에서 사진을 빼고 뺀 사진의 `post`를 `null`로 바꾼다. 예의 구현체는 컬렉션에서 원소를 뺄 때 컬렉션의 사진을 읽는다. 커밋할 때 나가는 것은 사진의 `POST_ID`를 NULL로 바꾸는 UPDATE다. 사진에 `remove`를 적용한 곳이 없으므로 사진의 행은 남는다. 어느 게시글에도 딸려 있지 않은 채 남은 이런 엔티티를 고아라 부른다.

관계의 매핑에 `orphanRemoval = true`를 적으면 관리되는 엔티티가 관계에서 빠질 때 그 엔티티에 `remove`가 적용된다. 이것을 **고아 객체 제거**라 한다. 셋째 원리다. 명세는 이 설정을 `@OneToOne`과 `@OneToMany`에 두고, 부모 엔티티 하나가 소유한 엔티티를 위한 것이라고 적는다.

```java
@Entity
public class Post {
  @Id
  private Long id;
  private String title;
  @OneToMany(
      mappedBy = "post",
      cascade = CascadeType.ALL,
      orphanRemoval = true)
  private List<Photo> photos =
      new ArrayList<>();

  protected Post() {}

  public Post(Long id, String title) {
    this.id = id;
    this.title = title;
  }

  public void addPhoto(Photo photo) {
    photos.add(photo);
    photo.setPost(this);
  }

  public void removePhoto(Photo photo) {
    if (photos.remove(photo)) {
      photo.setPost(null);
    }
  }
}
```

4절의 정의와 다른 곳은 `cascade`의 값과 `orphanRemoval`이다.

```java
Post post = em.find(Post.class, 1L);
// SQL: SELECT POST
Photo a = em.find(Photo.class, 1L);
// SQL: SELECT PHOTO
post.removePhoto(a);
// SQL: SELECT PHOTO
tx.commit();
// SQL: DELETE PHOTO
```

조각은 앞의 것과 같고, `remove`를 부르는 곳은 없다. 명세는 관리되는 엔티티가 관계에서 빠지면 플러시할 때 그 엔티티에 `remove`를 적용한다고 정한다. 그래서 커밋할 때 사진의 UPDATE가 아니라 DELETE가 나간다. 명세가 관계에서 빠지는 일로 드는 것은 컬렉션에서 엔티티를 빼는 것과, 엔티티 하나를 가리키는 관계를 `null`로 바꾸는 것이다. 새로 만들어 등록하지 않은 엔티티나 떼어 낸 엔티티가 관계에서 빠질 때에는 이 설정이 적용되지 않는다.

| 설정 | 사진에 `remove`가 적용되는 때 | 왜 |
|:----|:----|:---|
| `cascade`의 `REMOVE` | 게시글에 `remove`를 적용할 때 | 게시글에 적용한 `remove`가 사진으로 퍼진다 |
| `orphanRemoval = true` | 관리되는 사진을 관계에서 뺀 뒤 플러시할 때와, 게시글에 `remove`를 적용할 때 | 관계에서 빠진 사진에 `remove`가 적용된다. 명세는 이 설정이 있으면 게시글에 적용한 `remove`도 사진으로 퍼진다고 정한다 |

두 설정이 `remove`를 적용하는 곳은 관계의 대상이다. 다른 엔티티도 가리키는 대상에 적으면 그 엔티티가 쓰는 대상에까지 삭제가 적용된다. 명세는 `orphanRemoval`이 적용되어 고아가 된 엔티티를 다른 관계에 다시 넣거나 `persist`하려는 애플리케이션은 이식성이 없다고 정한다.

---

## 6. 게시글 하나의 처음부터 끝까지

5절의 `Post`는 `cascade`에 `ALL`을, `orphanRemoval`에 `true`를 적은 매핑이다. 이 매핑으로 게시글 하나를 만들고, 사진을 바꾸고, 지우는 일을 따라간다.

```java
Post post = new Post(2L, "공지");
post.addPhoto(new Photo(3L, "c.png"));
post.addPhoto(new Photo(4L, "d.png"));
em.persist(post);
tx.commit();
// SQL: INSERT POST, INSERT PHOTO,
//      INSERT PHOTO

tx.begin();
em.clear();
Post found = em.find(Post.class, 2L);
// SQL: SELECT POST
Photo c = em.find(Photo.class, 3L);
// SQL: SELECT PHOTO
found.removePhoto(c);
// SQL: SELECT PHOTO
found.addPhoto(new Photo(5L, "e.png"));
tx.commit();
// SQL: INSERT PHOTO, DELETE PHOTO

tx.begin();
em.remove(found);
tx.commit();
// SQL: DELETE PHOTO, DELETE PHOTO,
//      DELETE POST
```

| 줄 | 일어나는 일 | 예에서 나가는 SQL | 왜 |
|:----|:----|:----|:---|
| `em.persist(post)` | 게시글과 사진 둘이 관리되는 엔티티가 된다 | 없음 | `cascade`가 `ALL`이어서 `persist`가 `photos`를 따라 사진에도 적용된다. 예의 구현체는 INSERT를 플러시할 때 보낸다 |
| 첫째 `tx.commit()` | 게시글의 행과 사진 둘의 행이 들어간다 | INSERT 셋 | 커밋할 때 플러시가 일어난다. 사진의 `POST_ID`는 `addPhoto`가 맞춘 `post` 참조에서 나온다 |
| `em.find(Post.class, 2L)` | 게시글을 찾는다. 예에서 `photos`에는 사진을 읽지 않은 컬렉션 객체가 있다 | 게시글의 SELECT 하나 | `@OneToMany`에 `fetch`를 적지 않아 `LAZY`이고, 예의 구현체는 사진을 읽는 일을 미룬다 |
| `em.find(Photo.class, 3L)` | 3번 사진을 찾는다 | 사진의 SELECT 하나 | `clear()` 뒤여서 영속성 컨텍스트에 그 사진이 없다 |
| `found.removePhoto(c)` | 컬렉션이 사진을 읽고, 3번 사진과 게시글의 관계가 양쪽에서 끊어진다 | 사진의 SELECT 하나 | 예의 구현체는 원소가 필요한 메서드가 처음 불릴 때 컬렉션의 사진을 읽는다 |
| `found.addPhoto(...)` | 새 사진이 컬렉션에 들어간다 | 없음 | 컬렉션은 앞 줄에서 읽혀 있고, 예의 구현체는 새 사진의 INSERT를 플러시할 때 보낸다 |
| 둘째 `tx.commit()` | 새 사진의 행이 들어가고 3번 사진의 행이 지워진다 | INSERT 하나, DELETE 하나 | 플러시할 때 컬렉션에 든 새 사진에 `persist`가, 관계에서 빠진 사진에 `remove`가 적용된다 |
| `em.remove(found)` | 게시글과 남은 사진 둘이 지울 것으로 표시된다 | 없음 | `remove`가 `photos`를 따라 사진에도 적용된다. 컬렉션은 읽혀 있다 |
| 셋째 `tx.commit()` | 사진 둘의 행과 게시글의 행이 지워진다 | DELETE 셋 | 예의 구현체는 게시글을 가리키는 사진의 행을 먼저 지운다 |

찾은 게시글의 `photos`에는 읽지 않은 상태가 있고, 예에서는 원소를 처음 쓸 때 사진이 읽힌다. 첫째 원리다. 예의 구현체가 사진을 읽는 일을 미룰 수 있는 것은 `@OneToMany`의 `fetch`가 `LAZY`이기 때문이다. 둘째 원리다. `persist`와 `remove`를 게시글에만 부르는데 사진의 INSERT와 DELETE가 나가는 것은 `cascade`에 그 연산을 적고 `orphanRemoval`을 적었기 때문이다. 셋째 원리다.

---

## 핵심 정리

| 항목 | 핵심 | 왜 |
|:----|:----|:---|
| `getReference` | 상태를 읽지 않은 엔티티 객체를 돌려줄 수 있다. 예의 구현체는 상태를 처음 쓸 때 읽는다 | 명세가 상태를 뒤에 읽는 것을 허용한다 |
| 프록시 | 상태를 뒤에 읽을 수 있도록 엔티티의 자리를 대신하는 객체. 예의 구현체는 엔티티 클래스를 상속한 클래스로 만든다 | 명세는 상태를 뒤에 읽는 방법을 정하지 않는다. 프록시는 그 방법 가운데 하나다 |
| 프록시와 같은 객체 | 같은 엔티티에 대해 `find`와 `getReference`는 같은 객체를 돌려준다 | 영속성 컨텍스트에는 같은 엔티티를 나타내는 객체가 하나만 있다 |
| 없는 엔티티 | `find`는 `null`을 돌려준다. `getReference`로 얻은 객체는 상태에 처음 접근할 때 `EntityNotFoundException`을 던지고, 구현체는 `getReference`를 부를 때 던져도 된다 | `getReference`는 엔티티가 있는지 확인하는 일도 뒤로 미룰 수 있다 |
| `fetch` | `EAGER`는 요구이고 `LAZY`는 힌트다 | `EAGER`는 읽어 두어야 할 것을 정하고, `LAZY`는 읽기를 미룰 여지를 둔다 |
| `fetch`의 기본값 | 대상이 엔티티 하나인 관계는 `EAGER`, 컬렉션인 관계는 `LAZY` | 엔티티 하나인 관계가 직접 가리키는 엔티티는 많아야 하나이고, 컬렉션에는 정해진 한도가 없다 |
| 쿼리와 `EAGER` | 예에서 쿼리의 SELECT 뒤에 대상을 읽는 SELECT가 따라 나간다 | `EAGER`는 쿼리가 돌려주는 엔티티에도 적용된다 |
| 컬렉션 | 예의 구현체는 컬렉션 필드에 자기 컬렉션 객체를 넣고, 원소를 처음 쓸 때 읽는다 | 컬렉션의 메서드가 불릴 때 원소를 읽도록 구현체가 그 메서드를 구현한 것이다 |
| 떼어 낸 뒤 | 떼어 내기 전에 읽은 상태는 떼어 낸 뒤에도 쓸 수 있다. 읽지 않은 상태는 쓸 수 있다는 보장이 없다 | 명세는 떼어 낸 뒤에 쓸 수 있는 상태의 범위를 정해 두고, 읽지 않은 상태는 그 범위에 들지 않는다 |
| 영속성 전이 | 관계의 `cascade`에 적은 연산이 그 관계를 따라 퍼진다. `PERSIST`는 플러시할 때도 적용된다 | 연산은 넘긴 엔티티에 적용된다 |
| `REMOVE` | 명세는 `@OneToOne`과 `@OneToMany`가 아닌 관계에 적용한 애플리케이션은 이식성이 없다고 정한다 | 다른 엔티티도 가리키는 대상에 삭제가 퍼지면 그 대상까지 지우려 하게 된다 |
| 고아 객체 제거 | 관리되는 엔티티가 관계에서 빠지면 플러시할 때 그 엔티티에 `remove`가 적용된다 | 부모 하나에만 딸린 엔티티는 관계에서 빠지면 어디에도 딸려 있지 않다 |

{{< callout type="info" >}}
**용어 정리**
- **구현체**: JPA 명세대로 일하는 라이브러리
- **엔티티**: JPA가 테이블의 행으로 저장하도록 지정한 클래스, 또는 그 객체
- **엔티티 매니저**: 엔티티를 저장하고 찾는 창구. `EntityManager`
- **엔티티 매니저 팩토리**: 엔티티 매니저를 만드는 객체. `EntityManagerFactory`
- **영속성 컨텍스트**: 엔티티 매니저가 맡아 둔 엔티티 객체의 모음
- **관리되는 엔티티**: 영속성 컨텍스트에 든 엔티티 가운데 지울 것으로 표시하지 않은 것
- **플러시**: 등록과 수정과 삭제를 데이터베이스에 보내는 일
- **프록시**: 상태를 뒤에 읽을 수 있도록 엔티티의 자리를 대신하는 객체
- **즉시 로딩과 지연 로딩**: 엔티티를 읽을 때 관계의 대상도 읽어 두는 것과, 대상을 처음 쓸 때까지 읽기를 미루는 것
- **N+1 문제**: 한 번의 조회로 얻은 엔티티들이 가리키는 대상을 읽으려고 대상마다 SELECT가 따라 나가는 일
- **떼어 낸 엔티티**: 영속성 컨텍스트 밖으로 나간 엔티티
- **영속성 전이**: 엔티티에 적용한 연산이, `cascade`에 그 연산을 적은 관계를 따라 다른 엔티티에도 적용되는 것
- **고아 객체 제거**: 관리되는 엔티티가 관계에서 빠질 때 그 엔티티에 `remove`가 적용되게 하는 설정. `orphanRemoval`
{{< /callout >}}
