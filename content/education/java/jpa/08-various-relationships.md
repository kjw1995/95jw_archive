---
title: "Chapter 08. 다양한 연관관계 매핑"
description: "관계의 다중성에 따라 두 테이블 가운데 외래 키를 둘 수 있는 쪽이 달라진다는 것, 참조는 가진 쪽에서 가리키는 쪽으로만 따라갈 수 있고 외래 키 하나는 두 방향의 조회에 모두 쓰인다는 것, 구현체는 주인 쪽의 참조를 보고 데이터베이스에 관계를 쓰고 메모리에 있는 두 참조를 맞추는 일은 코드의 몫이라는 것을 바탕으로 다대일과 일대다, 단방향과 양방향, 관계의 주인, 일대일, 다대다와 조인 테이블을 정리한다"
summary: "참조와 외래 키, 단방향과 양방향, 관계의 주인, 다대일과 일대다, 일대일, 다대다와 조인 테이블"
date: 2025-12-22
weight: 8
---

회원은 팀에 속하고, 팀에는 회원이 여럿 있다. 객체에서는 회원이 팀을 가리킬 수도 있고, 팀이 회원의 목록을 가질 수도 있고, 둘 다일 수도 있다. 이 장의 예에서는 이런 일이 일어난다. 팀의 목록에 회원을 넣고 둘을 등록했는데 회원의 행에 팀의 번호가 비어 있다. 회원에 팀을 넣고 등록하면 팀의 번호는 들어가는데 그 팀 객체의 목록은 비어 있다. 팀에만 목록을 두면 회원을 넣는 INSERT 뒤에 UPDATE가 따라 나간다. 세 일을 이해하려면 객체의 참조와 테이블의 외래 키가 어떻게 대응하고, 구현체가 어느 참조를 보고 관계를 쓰는지 알아야 한다. 객체는 관계를 참조로 나타내고 테이블은 관계를 외래 키로 나타낸다. 엔티티 사이의 관계를 **연관관계**라 하고, 참조와 외래 키가 어떻게 대응하는지를 적는 것이 연관관계 매핑이다. JPA는 객체와 테이블 사이의 매핑을 적어 두면 그에 따라 객체를 테이블에 저장하고 꺼내 주는 자바의 표준이고, 명세대로 일하는 라이브러리를 구현체라 한다. 엔티티는 JPA가 테이블의 행으로 저장하도록 지정한 클래스와 그 객체다. 이 장은 참조를 어느 쪽에 두는가와 외래 키가 어느 테이블에 놓이는가에 따라 매핑이 어떻게 달라지는지를 다룬다. 관계의 대상을 언제 읽어 오는지, 등록과 삭제를 관계를 따라 함께 하게 하는 설정, 컬럼 여럿으로 된 외래 키는 다루지 않는다. 자바 예는 `import`와 접근 제어자를 줄였다. 원리는 셋이다.

첫째, **관계의 다중성에 따라 두 테이블 가운데 외래 키를 둘 수 있는 쪽이 달라진다.** 회원 여럿이 팀 하나에 속하면 외래 키를 둘 수 있는 곳은 여럿 쪽인 회원의 테이블이다. 하나와 하나의 관계이면 두 테이블 가운데 어느 쪽에도 둘 수 있다. 여럿과 여럿의 관계이면 두 테이블 어느 쪽에도 둘 수 없어, 외래 키 둘을 담는 테이블이 하나 더 필요하다.

둘째, **참조는 가진 쪽에서 가리키는 쪽으로만 따라갈 수 있고, 외래 키 하나는 두 방향의 조회에 모두 쓰인다.** 객체에서 양쪽으로 따라가려면 참조가 둘 필요하다. 두 참조는 같은 관계 하나를 나타내므로, 그 가운데 어느 쪽의 참조를 보고 데이터베이스에 관계를 쓸지 정해야 한다. 그쪽을 관계의 주인이라 한다.

셋째, **구현체는 주인 쪽의 참조를 보고 데이터베이스에 관계를 쓴다. 메모리에 있는 두 참조를 서로 맞추는 일은 코드의 몫이다.** 주인이 아닌 쪽만 바꾸면 그 변경은 데이터베이스에 반영되지 않는다. 주인 쪽만 바꾸면 데이터베이스에는 반영되지만, 반대쪽 참조까지 함께 바뀐다는 보장은 없다.

---

## 1. 참조와 외래 키

```text
┌───────────── 회원과 팀 ──────────────┐
│ 객체의 참조                          │
│ Member ──team──▶ Team                │
│ Member ◀──members── Team             │
├──────────────────────────────────────┤
│ 테이블의 외래 키                     │
│ MEMBER.TEAM_ID ──▶ TEAM.ID           │
└──────────────────────────────────────┘
```

객체는 다른 객체를 참조로 가리킨다. `Member`에 `Team` 타입의 필드 `team`이 있으면 회원에서 팀으로 갈 수 있다. 팀에서 회원으로 가려면 `Team`에 회원의 목록인 필드 `members`가 따로 있어야 한다. 참조는 가진 쪽에서 가리키는 쪽으로만 따라갈 수 있기 때문이다.

테이블은 행이 다른 행의 키 값을 컬럼에 담아 그 행을 가리킨다. 이 컬럼이 **외래 키**다. 이 장의 외래 키는 모두 상대 테이블의 기본 키를 가리키는 컬럼 하나이고, 예의 DDL은 그 컬럼에 외래 키 제약을 둔다. `MEMBER.TEAM_ID`에 팀의 기본 키가 들어 있으면, 회원의 행에서 그 회원의 팀을 찾는 조인도, 팀의 행에서 그 팀의 회원들을 찾는 조인도 이 컬럼 하나로 한다. 둘째 원리다.

```sql
CREATE TABLE TEAM (
  ID BIGINT PRIMARY KEY,
  NAME VARCHAR(100)
);
CREATE TABLE MEMBER (
  ID BIGINT PRIMARY KEY,
  NAME VARCHAR(100),
  TEAM_ID BIGINT,
  FOREIGN KEY (TEAM_ID)
    REFERENCES TEAM (ID)
);
```

연관관계를 매핑할 때 정할 것은 셋이다.

| 정할 것 | 뜻 | 고르는 것 | 왜 |
|:----|:----|:----|:---|
| 다중성 | 한쪽의 하나에 다른 쪽이 몇인가 | 다대일, 일대다, 일대일, 다대다 | 두 테이블 가운데 외래 키를 둘 수 있는 쪽이 여기서 달라진다 |
| 방향 | 참조를 어느 쪽에 두는가 | 한쪽에 두는 단방향, 양쪽에 두는 양방향 | 참조는 가진 쪽에서만 따라갈 수 있다 |
| 주인 | 어느 참조를 보고 데이터베이스에 관계를 쓰는가 | 양방향일 때 두 참조 가운데 하나. 다대일과 일대다의 양방향에서는 여럿 쪽, 일대일에서는 외래 키가 있는 쪽이고, 다대다에서는 어느 쪽이든 된다 | 두 참조가 같은 관계 하나를 나타낸다 |

다중성은 업무에서 나온다. 회원 여럿이 팀 하나에 속한다는 것은 회원 쪽에서 보면 다대일이고 팀 쪽에서 보면 일대다다. 다중성마다 애노테이션이 하나씩 있고, 외래 키를 둘 수 있는 자리가 다르다.

| 다중성 | 애노테이션 | 이 장의 매핑에서 외래 키가 놓이는 곳 | 왜 |
|:----|:----|:----|:---|
| 다대일 | `@ManyToOne` | 여럿 쪽의 테이블 | 컬럼 하나에는 값이 하나 들어간다. 회원의 행은 팀 하나의 키를 담을 수 있고, 팀의 행은 회원 여럿의 키를 담지 못한다 |
| 일대다 | `@OneToMany` | 여럿 쪽의 테이블 | 다대일과 같은 관계를 하나 쪽에서 본 것이다 |
| 일대일 | `@OneToOne` | 두 테이블 가운데 하나 | 어느 쪽 행도 상대 하나의 키를 담을 수 있다 |
| 다대다 | `@ManyToMany` | 두 테이블 밖의 테이블 | 어느 쪽 행도 상대 여럿의 키를 담지 못한다 |

두 테이블 가운데 외래 키를 둘 수 있는 쪽은 다중성에서 정해진다. 첫째 원리다. 두 테이블 밖에 두는 테이블을 **조인 테이블**이라 한다. 조인 테이블은 두 테이블의 기본 키를 가리키는 외래 키 둘을 한 행에 담는다. 다대다가 아닌 관계도 조인 테이블로 매핑할 수 있는데, 이 장은 다대다가 아닌 관계를 외래 키 컬럼 하나로 매핑한다.

엔티티를 저장하고 찾는 창구가 **엔티티 매니저**이고, 엔티티 매니저는 **엔티티 매니저 팩토리**에서 만든다. 엔티티 매니저가 맡아 둔 엔티티 객체의 모음을 **영속성 컨텍스트**라 한다. 등록과 수정과 삭제를 데이터베이스에 보내는 일을 **플러시**라 한다. 플러시는 커밋할 때와 `flush()`를 부를 때 일어나고, 구현체는 그 밖의 때에도 변경을 보낼 수 있다. 이 장의 예는 애플리케이션이 엔티티 매니저를 직접 만들고, 엔티티 매니저에서 얻은 `EntityTransaction`으로 트랜잭션도 직접 시작하고 끝내는 방식이다. 이 방식에서는 커밋한 뒤에도 영속성 컨텍스트가 유지된다. 같은 영속성 컨텍스트에 같은 엔티티의 같은 기본 키를 가진 객체가 있으면 `find`는 그 객체를 돌려준다. 영속성 컨텍스트에 있는 엔티티의 이름 같은 값을 바꾸면 `persist`를 다시 부르지 않아도 플러시할 때 그 변경이 데이터베이스에 반영된다. 관계의 변경은 주인 쪽의 참조를 기준으로 반영된다. 이 장의 조각에서 `emf`는 엔티티 매니저 팩토리이고, `em`은 `emf.createEntityManager()`로 새로 만든 엔티티 매니저이며, `tx`는 `em.getTransaction()`으로 얻은 `EntityTransaction`이다. `em`과 `tx`를 쓰는 조각은 `tx.begin()`을 불러 둔 데서 시작한다. 조각이 예외 없이 끝났는데 트랜잭션이 진행 중이면 조각 뒤에 커밋한다고 본다. 조각마다 테이블을 새로 만들고, 새 엔티티 매니저 팩토리와 새 엔티티 매니저로 시작한다. 예의 엔티티는 기본 키의 값을 코드가 넣는다.

이 장의 매핑에서 `persist`는 넘긴 새 엔티티를 영속성 컨텍스트에 등록한다. 그 엔티티가 가리키는 다른 새 엔티티는 함께 등록되지 않는다. 명세는 등록한 엔티티가 새로 만들어 등록하지 않은 엔티티를 관계로 가리킨 채로 있으면 플러시나 커밋이 실패한다고 정한다. 그래서 예는 새로 만든 엔티티를 저마다 `persist`한다. 가리키는 엔티티를 함께 등록하게 하는 설정은 이 장에서 다루지 않는다.

`// SQL:` 주석은 바로 위 문장을 실행하는 동안 데이터베이스로 나가는 SQL의 종류와 테이블을 적은 것이다. 쉼표로 이은 것은 그 차례로 나가는 SQL이고, `없음`은 나가는 SQL이 없다는 뜻이다. 이 주석은 한 구현체가 보내는 SQL을 적은 것이다. SQL의 수와 모양, 나가는 때와 순서는 구현체에 따라 다를 수 있다. 트랜잭션을 커밋하거나 롤백하는 일 자체는 이 주석에 적지 않는다.

---

## 2. 한쪽에만 참조를 둘 때

### 회원이 팀을 가리킬 때

```java
@Entity
class Team {
  @Id
  Long id;
  String name;

  protected Team() {}

  Team(Long id, String name) {
    this.id = id;
    this.name = name;
  }

  String getName() { return name; }
}
```

```java
@Entity
class Member {
  @Id
  Long id;
  String name;
  @ManyToOne
  @JoinColumn(name = "TEAM_ID")
  Team team;

  protected Member() {}

  Member(Long id, String name) {
    this.id = id;
    this.name = name;
  }

  Team getTeam() { return team; }

  void setTeam(Team team) {
    this.team = team;
  }
}
```

`@ManyToOne`은 이 필드가 다른 엔티티 하나를 가리키고, 그 하나를 이쪽 엔티티 여럿이 가리킬 수 있다는 표시다. `@JoinColumn`의 `name`은 외래 키 컬럼의 이름이다. 다대일에서 이 컬럼은 참조를 가진 엔티티의 테이블에 있다. `@JoinColumn`을 적지 않으면 외래 키 컬럼의 이름은 필드의 이름, 밑줄, 대상 테이블의 기본 키 컬럼의 이름을 이은 것이다. 예에서는 `team`과 `id`를 밑줄로 이은 `team_id`다. SQL 표준에서 따옴표로 감싸지 않은 이름은 대소문자를 가리지 않으므로, 이 규칙을 따르는 데이터베이스에서는 예의 `TEAM_ID`와 같은 컬럼이다.

```java
Team dev = new Team(1L, "개발");
Team ops = new Team(2L, "운영");
Member kim = new Member(1L, "김");
kim.setTeam(dev);
em.persist(dev);
em.persist(ops);
em.persist(kim);
tx.commit();
// SQL: INSERT TEAM, INSERT TEAM,
//      INSERT MEMBER

tx.begin();
kim.setTeam(ops);
tx.commit();
// SQL: UPDATE MEMBER
Object teamId = em.createNativeQuery(
    "SELECT TEAM_ID FROM MEMBER")
    .getSingleResult();
// SQL: SELECT MEMBER
// teamId는 2
```

회원의 INSERT는 `team` 참조가 가리키는 팀의 기본 키를 `TEAM_ID`에 넣는다. 외래 키가 회원의 테이블에 있고 관계를 아는 참조도 회원에 있어, 예에서 회원의 행을 넣는 SQL 하나에 관계가 함께 들어간다. 회원의 행은 팀의 행을 가리키므로 예는 팀을 먼저 `persist`하고, 예의 구현체는 `persist`한 차례로 INSERT를 보낸다. 커밋한 뒤에도 `kim`은 영속성 컨텍스트에 있다. 참조를 다른 팀으로 바꾸고 커밋하면 `TEAM_ID`를 바꾸는 UPDATE가 나간다. 참조를 `null`로 바꾸고 커밋하면 `TEAM_ID`는 NULL이 된다. `createNativeQuery`는 직접 적은 SQL을 실행할 쿼리 객체를 만들고, `getSingleResult()`는 그 SQL을 실행해 결과 하나를 돌려준다. 여기서는 컬럼에 든 값을 그대로 보려고 쓴다. 외래 키는 둘째 팀의 기본 키인 2다. 외래 키의 값을 정하는 것은 참조다.

```java
Team dev = new Team(1L, "개발");
Member kim = new Member(1L, "김");
kim.setTeam(dev);
em.persist(dev);
em.persist(kim);
tx.commit();

em.clear();
Member found =
    em.find(Member.class, 1L);
// found.getTeam().getName()은 "개발"
```

`clear()`는 영속성 컨텍스트를 비운다. 그 뒤에 `find`로 회원을 다시 찾는다. 찾은 회원의 `team`은 `TEAM_ID`가 가리키는 팀의 객체다. 저장할 때 참조를 외래 키로 바꾼 구현체가 읽을 때는 외래 키를 참조로 바꾼다. 팀에서 회원으로는 갈 수 없다. `Team`에 회원을 가리키는 필드가 없다. 한쪽에만 참조를 둔 관계를 **단방향**이라 한다. 참조가 없는 방향으로는 객체를 따라갈 수 없고, 팀의 회원들이 필요하면 `TEAM_ID`로 회원을 찾는 쿼리를 쓴다.

### 팀이 회원들을 가리킬 때

참조를 반대쪽에 둘 수도 있다. 회원에서는 참조를 없애고, 팀에 회원의 목록을 둔다. 테이블은 그대로다.

```java
@Entity
class Member {
  @Id
  Long id;
  String name;

  protected Member() {}

  Member(Long id, String name) {
    this.id = id;
    this.name = name;
  }
}
```

```java
@Entity
class Team {
  @Id
  Long id;
  String name;
  @OneToMany
  @JoinColumn(name = "TEAM_ID")
  List<Member> members =
      new ArrayList<>();

  protected Team() {}

  Team(Long id, String name) {
    this.id = id;
    this.name = name;
  }

  List<Member> getMembers() {
    return members;
  }
}
```

`@OneToMany`는 이 필드가 다른 엔티티 여럿을 담는 컬렉션이고, 그 엔티티 하나는 이쪽 엔티티 하나의 컬렉션에만 든다는 표시다. 관계를 담는 컬렉션 필드는 `Collection`, `Set`, `List`, `Map` 가운데 하나로 선언한다. 여기서 `@JoinColumn`이 적은 `TEAM_ID`는 `Team`의 테이블이 아니라 대상인 `Member`의 테이블에 있다. 참조를 팀으로 옮겨도 외래 키의 자리는 옮겨지지 않는다. 첫째 원리다.

```java
Member kim = new Member(1L, "김");
Member lee = new Member(2L, "이");
Team dev = new Team(1L, "개발");
dev.getMembers().add(kim);
dev.getMembers().add(lee);
em.persist(dev);
em.persist(kim);
em.persist(lee);
tx.commit();
// SQL: INSERT TEAM, INSERT MEMBER,
//      INSERT MEMBER, UPDATE MEMBER,
//      UPDATE MEMBER
```

회원의 INSERT 뒤에 회원의 UPDATE가 둘 따라 나간다. `Member`에는 팀을 가리키는 필드가 없고, 관계를 아는 것은 `Team`의 컬렉션이다. 예의 구현체는 회원의 행을 넣는 일과 팀의 컬렉션을 보고 관계를 쓰는 일을 나누어 처리한다. 그래서 회원의 INSERT에는 외래 키가 없고, 컬렉션에 든 회원마다 `TEAM_ID`를 채우는 UPDATE가 따라 나간다. 컬렉션에서 회원을 빼면 예의 구현체는 그 회원의 `TEAM_ID`를 NULL로 만드는 UPDATE를 보낸다.

| 참조를 둔 쪽 | 매핑 | 예에서 외래 키를 쓰는 SQL | 왜 |
|:----|:----|:----|:---|
| 회원 (`Member.team`) | `@ManyToOne`, `@JoinColumn` | 회원의 INSERT | 외래 키가 회원의 테이블에 있고, 관계를 아는 참조도 회원에 있다 |
| 팀 (`Team.members`) | `@OneToMany`, `@JoinColumn` | 회원의 INSERT 뒤의 UPDATE | 예의 구현체는 회원의 행을 넣은 뒤에 팀의 컬렉션을 보고 외래 키를 채운다 |

컬렉션에는 같은 회원을 두 팀에 넣는 것을 막는 장치가 없다. 회원 하나가 팀 하나에만 속하게 지키는 일은 코드의 몫이다.

`@OneToMany`에 `@JoinColumn`을 적지 않으면 매핑이 달라진다. 명세가 정한 단방향 일대다의 기본 매핑은 외래 키 컬럼이 아니라 조인 테이블이다. 조인 테이블의 이름은 참조를 가진 쪽 테이블의 이름을 앞에 두고 두 테이블의 이름을 밑줄로 이은 것이고, 예라면 `TEAM_MEMBER`다. 명세의 기본 매핑에서 이 조인 테이블의 회원을 가리키는 외래 키에는 유일 제약이 있다. 회원 하나가 두 팀의 행에 함께 나타나지 못하게 하는 제약이고, 이 제약이 일대다의 조인 테이블을 다대다의 조인 테이블과 가른다. 외래 키 컬럼으로 매핑하려면 `@JoinColumn`을 적어야 한다.

---

## 3. 양쪽에 참조를 둘 때

### 관계의 주인

회원에서 팀으로도, 팀에서 회원들로도 가려면 참조를 양쪽에 둔다. 이런 관계를 **양방향**이라 한다. 참조는 둘이 되고, 테이블에서 이 관계를 담는 자리는 `MEMBER.TEAM_ID` 하나 그대로다. 회원은 개발 팀을 가리키는데 회원을 담은 것은 운영 팀의 목록이라면, 외래 키에 넣을 값을 정할 수 없다. 그래서 양방향 관계에서는 두 참조 가운데 하나가 **주인**이다. 데이터베이스의 관계를 바꾸는 것은 주인 쪽의 참조다. 둘째 원리다. 단방향 관계에는 참조가 하나뿐이고 그 참조가 주인이다.

```java
@Entity
class Team {
  @Id
  Long id;
  String name;
  @OneToMany(mappedBy = "team")
  List<Member> members =
      new ArrayList<>();

  protected Team() {}

  Team(Long id, String name) {
    this.id = id;
    this.name = name;
  }

  String getName() { return name; }

  List<Member> getMembers() {
    return members;
  }
}
```

```java
@Entity
class Member {
  @Id
  Long id;
  String name;
  @ManyToOne
  @JoinColumn(name = "TEAM_ID")
  Team team;

  protected Member() {}

  Member(Long id, String name) {
    this.id = id;
    this.name = name;
  }

  Team getTeam() { return team; }

  void setTeam(Team team) {
    this.team = team;
  }

  void changeTeam(Team next) {
    if (team != null) {
      team.getMembers().remove(this);
    }
    team = next;
    if (next != null) {
      next.getMembers().add(this);
    }
  }
}
```

`mappedBy`는 이 필드가 주인이 아니라는 표시이고, 값은 주인인 필드의 이름이다. `Team.members`는 `Member`의 `team` 필드가 주인인 관계의 반대쪽이다. 외래 키 컬럼은 주인 쪽에 적는다. 다대일과 일대다로 이루어진 양방향 관계에서는 여럿 쪽이 주인이어야 한다고 명세가 정하고, 그래서 `@ManyToOne`에는 `mappedBy`가 없다. 외래 키가 있는 테이블의 엔티티가 주인이 되는 것이다. 양방향으로 바꾸어도 테이블은 달라지지 않는다. 달라지는 것은 객체에서 따라갈 수 있는 방향과 코드가 맞추어야 할 참조의 수다. `setTeam`은 회원의 참조 하나만 바꾼다. `changeTeam`은 이 절의 끝에서 다룬다.

| 구분 | 주인 | 주인이 아닌 쪽 | 왜 |
|:----|:----|:----|:---|
| 예에서 | `Member.team` | `Team.members` | 외래 키 `TEAM_ID`가 `MEMBER` 테이블에 있다 |
| 적는 것 | `@JoinColumn` | `mappedBy` | 주인은 외래 키 컬럼을, 반대쪽은 주인인 필드를 가리킨다 |
| 참조를 바꾸면 | 외래 키가 바뀐다 | 외래 키는 그대로다 | 구현체는 주인 쪽의 참조를 보고 관계를 쓴다 |
| 읽은 엔티티에는 | 외래 키가 가리키는 엔티티가 들어 있다 | 외래 키로 이 엔티티를 가리키는 엔티티들이 들어 있다 | 읽을 때는 두 참조 모두 같은 외래 키에서 만들어진다 |

### 주인이 아닌 쪽만 바꾸면

```java
Team dev = new Team(1L, "개발");
Member kim = new Member(1L, "김");
dev.getMembers().add(kim);
em.persist(dev);
em.persist(kim);
tx.commit();
// SQL: INSERT TEAM, INSERT MEMBER

Object teamId = em.createNativeQuery(
    "SELECT TEAM_ID FROM MEMBER")
    .getSingleResult();
// SQL: SELECT MEMBER
// teamId는 null
```

팀의 목록에 회원을 넣고 두 엔티티를 모두 등록해 커밋한다. 예에서 예외는 나지 않고, 회원의 행에서 `TEAM_ID`는 NULL이다. `Team.members`는 주인이 아니어서, 구현체는 이 컬렉션의 내용으로 외래 키를 쓰지 않는다. 주인인 `kim`의 `team`이 `null`이므로 외래 키도 NULL이다. 셋째 원리다. 주인이 아닌 쪽의 컬렉션에서 회원을 빼는 것도 마찬가지여서, 외래 키는 그대로다.

{{< callout type="warning" >}}
주인이 아닌 쪽의 참조만 바꾸면 그 변경은 외래 키에 반영되지 않는다. 외래 키를 바꾸려면 주인 쪽의 참조를 바꾼다.
{{< /callout >}}

### 주인 쪽만 바꾸면

```java
Team dev = new Team(1L, "개발");
Member kim = new Member(1L, "김");
kim.setTeam(dev);
em.persist(dev);
em.persist(kim);
tx.commit();
// dev.getMembers().size()는 0

em.clear();
Team found = em.find(Team.class, 1L);
// found.getMembers().size()는 1
```

이번에는 외래 키가 들어간다. 그런데 예에서는 커밋한 뒤에도 `dev`의 목록이 비어 있다. `dev`는 코드가 만든 객체 그대로이고, 그 목록에 회원을 넣는 코드가 없다. 구현체가 하는 일은 주인 쪽의 참조를 보고 외래 키를 쓰는 것이다. 데이터베이스에 쓰는 일에는 영속성 컨텍스트에 있는 엔티티를 다시 읽는 일이 들어 있지 않고, 반대쪽 참조까지 함께 바뀐다는 보장도 없다. 영속성 컨텍스트를 비우고 팀을 다시 찾으면 목록에 회원이 있다. 이 목록은 구현체가 외래 키에서 만든 것이다. 두 참조가 어긋난 동안에는 객체를 따라가 얻은 답과 데이터베이스의 내용이 다르다. 명세는 메모리에 있는 두 참조를 맞추는 일을 애플리케이션에 맡긴다. 셋째 원리다.

### 두 참조를 함께 바꾸는 메서드

```java
Team dev = new Team(1L, "개발");
Team ops = new Team(2L, "운영");
Member kim = new Member(1L, "김");
kim.changeTeam(dev);
// dev.getMembers().size()는 1
kim.changeTeam(ops);
// dev.getMembers().size()는 0
// ops.getMembers().size()는 1
// kim.getTeam().getName()은 "운영"
```

`changeTeam`은 주인 쪽의 참조를 바꾸면서, 앞의 팀의 목록에서 회원을 빼고 새 팀의 목록에 회원을 넣는다. 호출 하나로 두 참조가 함께 바뀐다. 이런 메서드를 **연관관계 편의 메서드**라 한다. 앞의 팀의 목록에서 빼는 줄이 없으면 팀을 옮긴 회원이 앞의 팀의 목록에 남는다. 이 조각에는 엔티티 매니저가 없다. 두 참조를 맞추는 일은 객체만으로 하는 일이고, 그 가운데 주인 쪽의 참조가 플러시할 때 외래 키가 된다.

---

## 4. 일대일

회원 하나가 쓸 수 있는 사물함은 하나까지이고, 사물함 하나를 쓸 수 있는 회원도 하나까지다. 회원의 행이 사물함 하나의 키를 담을 수도 있고, 사물함의 행이 회원 하나의 키를 담을 수도 있다. 일대일에서는 외래 키를 두 테이블 가운데 어느 쪽에도 둘 수 있다. 첫째 원리다. 예는 사물함의 테이블에 둔다.

```sql
CREATE TABLE LOCKER (
  ID BIGINT PRIMARY KEY,
  NAME VARCHAR(100),
  MEMBER_ID BIGINT UNIQUE,
  FOREIGN KEY (MEMBER_ID)
    REFERENCES MEMBER (ID)
);
```

```java
@Entity
class Locker {
  @Id
  Long id;
  String name;
  @OneToOne
  @JoinColumn(name = "MEMBER_ID")
  Member member;

  protected Locker() {}

  Locker(Long id, String name,
      Member member) {
    this.id = id;
    this.name = name;
    this.member = member;
  }

  Member getMember() { return member; }
}
```

```java
Member kim = new Member(1L, "김");
Locker first =
    new Locker(1L, "A-1", kim);
em.persist(kim);
em.persist(first);
tx.commit();
// SQL: INSERT MEMBER, INSERT LOCKER
```

`@OneToOne`은 이 필드가 다른 엔티티 하나를 가리키고, 그 하나를 가리키는 이쪽 엔티티도 하나까지라는 표시다. 매핑의 모양은 다대일과 같다. 참조를 가진 엔티티의 테이블에 외래 키 컬럼이 있고, 예에서 그 엔티티의 INSERT에 외래 키가 들어간다. 다대일과 다른 점은 테이블에 있다. `MEMBER_ID`의 `UNIQUE`는 같은 값이 두 행에 들어가지 못하게 하는 유일 제약이다. 이 제약이 없으면 사물함 여럿이 같은 회원을 가리킬 수 있어 테이블의 관계는 다대일이다. 테이블에서 관계를 일대일로 지키는 것은 외래 키 컬럼의 유일 제약이다. 예의 `MEMBER_ID`는 NULL을 받으므로 쓰는 회원이 없는 사물함도 있을 수 있다.

```java
Member kim = new Member(1L, "김");
em.persist(kim);
em.persist(
    new Locker(1L, "A-1", kim));
em.persist(
    new Locker(2L, "A-2", kim));
try {
  tx.commit();
} catch (RollbackException e) {
  // tx.isActive()는 false
}
```

`@OneToOne`을 붙여도 사물함 객체 둘을 만들어 같은 회원을 가리키게 할 수 있다. 예의 테이블에서는 `MEMBER_ID`의 유일 제약이 두 행이 같은 회원을 가리키는 것을 막는다. 예의 구현체는 커밋할 때 회원의 INSERT와 사물함의 INSERT 둘을 보낸다. 데이터베이스가 둘째 사물함의 INSERT를 유일 제약으로 거절해 `commit()`이 `RollbackException`으로 끝나고, 예에서 트랜잭션은 롤백되어 끝난다. INSERT를 더 일찍 보내는 구현체에서는 커밋 전에 제약 위반이 드러날 수 있다. 유일 제약이 없는 테이블이라면 예의 구현체는 두 행을 그대로 넣는다.

| 외래 키를 둔 테이블 | 주인 | 행 하나로 알 수 있는 것 | 왜 |
|:----|:----|:----|:---|
| `LOCKER` (`MEMBER_ID`) | `Locker.member` | 사물함을 쓰는 회원 | 사물함의 행에 회원의 키가 있다. 회원에게 사물함이 있는지는 `LOCKER`에서 찾아야 안다 |
| `MEMBER` (`LOCKER_ID`) | `Member.locker` | 회원이 쓰는 사물함 | 회원의 행에 사물함의 키가 있다. 사물함을 쓰는 회원이 있는지는 `MEMBER`에서 찾아야 안다 |

일대일 양방향에서 주인은 외래 키가 있는 쪽이다. 예에서 회원에서 사물함으로도 가려면 `Member`에 `Locker` 타입의 필드를 두고 `@OneToOne(mappedBy = "member")`를 붙인다. 그 필드는 주인이 아니므로 3절에서 본 것이 그대로 적용된다. 그 필드만 바꾸면 외래 키는 바뀌지 않고, 두 참조를 맞추는 일은 코드의 몫이다.

---

## 5. 다대다

### 조인 테이블

회원은 여러 상품을 사고, 상품은 여러 회원이 산다. 회원의 행은 상품 여럿의 키를 담지 못하고, 상품의 행도 회원 여럿의 키를 담지 못한다. 그래서 두 테이블 밖에 조인 테이블을 둔다. 조인 테이블의 행 하나는 회원 하나의 키와 상품 하나의 키를 담는다. 회원과 상품의 다대다는 회원과 조인 테이블의 일대다, 상품과 조인 테이블의 일대다로 나뉜다. 첫째 원리다.

```text
┌──────────── 조인 테이블 ─────────────┐
│ MEMBER    MEMBER_PRODUCT    PRODUCT  │
│ ID ◀───── MEMBER_ID                  │
│           PRODUCT_ID ─────▶ ID       │
└──────────────────────────────────────┘
```

```sql
CREATE TABLE PRODUCT (
  ID BIGINT PRIMARY KEY,
  NAME VARCHAR(100)
);
CREATE TABLE MEMBER_PRODUCT (
  MEMBER_ID BIGINT NOT NULL,
  PRODUCT_ID BIGINT NOT NULL,
  FOREIGN KEY (MEMBER_ID)
    REFERENCES MEMBER (ID),
  FOREIGN KEY (PRODUCT_ID)
    REFERENCES PRODUCT (ID)
);
```

```java
@Entity
class Product {
  @Id
  Long id;
  String name;
  @ManyToMany
  @JoinTable(
      name = "MEMBER_PRODUCT",
      joinColumns = @JoinColumn(
          name = "PRODUCT_ID"),
      inverseJoinColumns = @JoinColumn(
          name = "MEMBER_ID"))
  List<Member> buyers =
      new ArrayList<>();

  protected Product() {}

  Product(Long id, String name) {
    this.id = id;
    this.name = name;
  }

  List<Member> getBuyers() {
    return buyers;
  }
}
```

`@ManyToMany`는 이 컬렉션이 다른 엔티티 여럿을 담고, 그 엔티티마다 이쪽 엔티티 여럿과 관계를 맺을 수 있다는 표시다. `@JoinTable`은 조인 테이블을 적는다. `name`은 조인 테이블의 이름이고, `joinColumns`는 주인 쪽 엔티티의 테이블을 가리키는 외래 키 컬럼이고, `inverseJoinColumns`는 반대쪽 엔티티의 테이블을 가리키는 외래 키 컬럼이다. `@JoinTable`을 적지 않으면 조인 테이블의 이름은 주인 쪽 테이블의 이름과 반대쪽 테이블의 이름을 밑줄로 이은 것이다. 예는 상품에만 참조를 둔 단방향이고, `buyers`는 이 상품을 산 회원들이다.

```java
Member kim = new Member(1L, "김");
Member lee = new Member(2L, "이");
Product book = new Product(1L, "책");
book.getBuyers().add(kim);
book.getBuyers().add(lee);
em.persist(kim);
em.persist(lee);
em.persist(book);
tx.commit();
// SQL: INSERT MEMBER, INSERT MEMBER,
//      INSERT PRODUCT,
//      INSERT MEMBER_PRODUCT,
//      INSERT MEMBER_PRODUCT
```

컬렉션에 든 회원마다 조인 테이블에 행이 하나 들어간다. 외래 키가 회원의 테이블에도 상품의 테이블에도 없으므로, 관계는 두 엔티티의 행과 따로 조인 테이블의 행으로 들어간다. 컬렉션에서 회원을 빼면 그 상품과 그 회원을 잇는 행이 조인 테이블에서 없어진다. 조인 테이블에 대응하는 클래스는 없다. 컬렉션의 원소 하나가 조인 테이블의 행 하나다. 양쪽에 컬렉션을 두는 다대다 양방향에서는 어느 쪽이든 주인이 될 수 있고, 반대쪽은 `mappedBy`로 주인인 필드를 가리킨다. 구현체는 주인 쪽의 컬렉션을 보고 조인 테이블의 행을 쓴다. 셋째 원리다.

### 관계에 값이 붙을 때

회원이 상품을 몇 개 샀는지는 회원의 값도 상품의 값도 아니고, 둘 사이의 관계에 붙는 값이다. 이 값을 담을 자리는 조인 테이블의 행이다. 그런데 `@ManyToMany`로 매핑한 조인 테이블의 행은 컬렉션의 원소 하나로만 나타난다. 조인 테이블에 수량 컬럼을 두어도, 조인 테이블에 대응하는 클래스가 없어서 그 값을 담을 필드를 둘 곳이 없다. 이때는 조인 테이블을 엔티티로 매핑한다. 회원과 상품의 다대다는, 구매라는 엔티티가 회원을 가리키는 다대일과 상품을 가리키는 다대일로 바뀐다.

| 매핑 | 조인 테이블의 행에 대응하는 것 | 관계에 붙는 값 | 왜 |
|:----|:----|:----|:---|
| `@ManyToMany`와 `@JoinTable` | 컬렉션의 원소 하나 | 둘 곳이 없다 | 조인 테이블에 대응하는 클래스가 없다 |
| 엔티티와 `@ManyToOne` 둘 | 엔티티 하나 | 엔티티의 필드로 둔다 | 테이블에 대응하는 클래스가 있다 |

---

## 6. 구매 하나를 따라가기

회원과 상품 사이에 구매를 둔다. 구매는 회원 하나와 상품 하나를 가리키고 수량을 가진다. 회원과 팀은 3절의 양방향 매핑 그대로다. 상품에서는 `buyers`를 없앤다.

```sql
CREATE TABLE PURCHASE (
  ID BIGINT PRIMARY KEY,
  MEMBER_ID BIGINT NOT NULL,
  PRODUCT_ID BIGINT NOT NULL,
  QUANTITY INT NOT NULL,
  FOREIGN KEY (MEMBER_ID)
    REFERENCES MEMBER (ID),
  FOREIGN KEY (PRODUCT_ID)
    REFERENCES PRODUCT (ID)
);
```

```java
@Entity
class Product {
  @Id
  Long id;
  String name;

  protected Product() {}

  Product(Long id, String name) {
    this.id = id;
    this.name = name;
  }
}
```

```java
@Entity
class Purchase {
  @Id
  Long id;
  @ManyToOne
  @JoinColumn(name = "MEMBER_ID")
  Member member;
  @ManyToOne
  @JoinColumn(name = "PRODUCT_ID")
  Product product;
  int quantity;

  protected Purchase() {}

  Purchase(Long id, Member member,
      Product product, int quantity) {
    this.id = id;
    this.member = member;
    this.product = product;
    this.quantity = quantity;
  }
}
```

```java
Team dev = new Team(1L, "개발");
Member kim = new Member(1L, "김");
kim.changeTeam(dev);
Product book = new Product(1L, "책");
Purchase first =
    new Purchase(1L, kim, book, 2);
Purchase again =
    new Purchase(2L, kim, book, 1);

em.persist(dev);
em.persist(kim);
em.persist(book);
em.persist(first);
em.persist(again);
tx.commit();
// SQL: INSERT TEAM, INSERT MEMBER,
//      INSERT PRODUCT,
//      INSERT PURCHASE,
//      INSERT PURCHASE
// dev.getMembers().size()는 1

Object count = em.createNativeQuery(
    "SELECT COUNT(*) FROM PURCHASE "
    + "WHERE MEMBER_ID = 1")
    .getSingleResult();
// SQL: SELECT PURCHASE
// count는 2
```

| 줄 | 일어나는 일 | 예에서 나가는 SQL | 왜 |
|:----|:----|:----|:---|
| `kim.changeTeam(dev)` | 회원의 `team`과 팀의 `members`가 함께 바뀐다 | 없음 | 메모리에 있는 두 참조를 맞추는 것은 코드다 |
| `new Purchase(...)` | 구매가 회원과 상품을 가리킨다 | 없음 | 생성자는 새 구매 객체의 필드에 회원과 상품과 수량을 넣는 일만 한다 |
| `em.persist(...)` 다섯 줄 | 다섯 엔티티가 영속성 컨텍스트에 들어간다 | 없음 | 예의 구현체는 이 엔티티들의 INSERT를 플러시할 때 보낸다 |
| `tx.commit()` | 행 다섯이 들어간다. 회원의 행에는 `TEAM_ID`가, 구매의 행에는 `MEMBER_ID`와 `PRODUCT_ID`가 들어간다 | INSERT 다섯 | 외래 키의 값은 주인 쪽의 참조가 가리키는 엔티티의 기본 키다. 구매의 두 참조는 저마다 단방향 관계의 주인이다 |
| `dev.getMembers().size()` | 1이다 | 없음 | `changeTeam`이 팀의 목록에 회원을 넣어 두었다 |
| `getSingleResult()` | 회원의 구매 행을 센다. 2다 | SELECT | 구매마다 행이 하나이고 기본 키가 따로 있다 |

외래 키는 셋이다. `MEMBER.TEAM_ID`는 여럿 쪽인 회원의 테이블에, `PURCHASE.MEMBER_ID`와 `PURCHASE.PRODUCT_ID`는 여럿 쪽인 구매의 테이블에 있다. 첫째 원리다. 회원과 팀 사이에는 참조가 둘이고 관계를 담는 외래 키는 하나이며, 주인은 `Member.team`이다. 둘째 원리다. 커밋할 때 `TEAM_ID`에 들어가는 값은 `kim`의 `team`에서 나오고, `dev`의 목록에 회원이 들어 있는 것은 `changeTeam`이 넣었기 때문이다. 셋째 원리다. 구매는 엔티티여서 수량을 필드로 가진다. 구매마다 기본 키가 따로 있어, 같은 회원이 같은 상품을 두 번 산 경우에도 두 구매를 구별하고 저마다 수량을 담는다.

---

## 핵심 정리

| 항목 | 핵심 | 왜 |
|:----|:----|:---|
| 연관관계 매핑 | 객체의 참조와 테이블의 외래 키가 어떻게 대응하는지를 적는다 | 객체는 참조로, 테이블은 외래 키로 관계를 나타낸다 |
| 다중성 | 다대일, 일대다, 일대일, 다대다. 두 테이블 가운데 외래 키를 둘 수 있는 쪽이 다중성에 따라 달라진다 | 컬럼 하나에는 값이 하나 들어간다 |
| 방향 | 참조를 한쪽에 두면 단방향, 양쪽에 두면 양방향이다 | 참조는 가진 쪽에서만 따라갈 수 있다 |
| 주인 | 데이터베이스에 관계를 쓸 때 기준이 되는 참조다. 양방향에서 반대쪽은 `mappedBy`로 주인인 필드를 가리킨다 | 두 참조가 같은 관계 하나를 나타낸다 |
| 다대일 | `@ManyToOne`과 `@JoinColumn`. 외래 키는 참조를 가진 엔티티의 테이블에 있다 | 여럿 쪽의 행이 하나 쪽의 키를 담는다 |
| 단방향 일대다 | `@OneToMany`와 `@JoinColumn`. 외래 키는 대상 엔티티의 테이블에 있고, 예의 구현체는 INSERT 뒤에 UPDATE로 채운다. `@JoinColumn`이 없으면 조인 테이블이 기본 매핑이다 | 관계를 아는 참조가 외래 키가 있는 테이블의 엔티티에 없다 |
| 다대일 양방향 | 여럿 쪽이 주인이고, 하나 쪽은 `@OneToMany(mappedBy = ...)`다 | 외래 키가 여럿 쪽의 테이블에 있다 |
| 주인이 아닌 쪽의 변경 | 외래 키에 반영되지 않는다 | 구현체는 주인 쪽의 참조를 보고 관계를 쓴다 |
| 메모리의 두 참조 | 코드가 함께 바꾼다. 편의 메서드에 모아 둔다 | 명세가 그 일을 애플리케이션에 맡긴다 |
| 일대일 | 외래 키를 두 테이블 가운데 어느 쪽에도 둘 수 있다. 외래 키가 있는 쪽이 주인이고, 테이블에서는 유일 제약이 일대일을 지킨다 | 어느 쪽 행도 상대 하나의 키를 담을 수 있다 |
| 다대다 | 조인 테이블에 담는다. `@ManyToMany`와 `@JoinTable`로 적는다 | 어느 쪽 행도 상대 여럿의 키를 담지 못한다 |
| 관계에 붙는 값 | 조인 테이블을 엔티티로 매핑하고 다대일 둘로 잇는다 | `@ManyToMany`로 매핑한 조인 테이블에는 대응하는 클래스가 없어 값을 담을 필드를 둘 곳이 없다 |

{{< callout type="info" >}}
**용어 정리**
- **구현체**: JPA 명세대로 일하는 라이브러리
- **엔티티**: JPA가 테이블의 행으로 저장하도록 지정한 클래스, 또는 그 객체
- **연관관계**: 엔티티 사이의 관계. 객체에서는 참조로, 테이블에서는 외래 키로 나타낸다
- **외래 키**: 다른 행의 키 값을 담아 그 행을 가리키는 컬럼. 이 장에서는 상대 테이블의 기본 키를 가리키는 컬럼 하나로 둔다
- **다중성**: 한쪽의 하나에 다른 쪽이 몇인가. 다대일, 일대다, 일대일, 다대다
- **단방향과 양방향**: 참조를 한쪽에만 둔 관계와 양쪽에 둔 관계
- **관계의 주인**: 데이터베이스에 관계를 쓸 때 기준이 되는 참조. 반대쪽은 `mappedBy`로 주인인 필드를 가리킨다
- **조인 테이블**: 두 테이블의 기본 키를 가리키는 외래 키 둘을 한 행에 담아 관계를 나타내는 테이블
- **연관관계 편의 메서드**: 관계의 두 참조를 호출 하나로 함께 바꾸는 메서드
- **엔티티 매니저**: 엔티티를 저장하고 찾는 창구. `EntityManager`
- **영속성 컨텍스트**: 엔티티 매니저가 맡아 둔 엔티티 객체의 모음
- **플러시**: 등록과 수정과 삭제를 데이터베이스에 보내는 일
{{< /callout >}}
