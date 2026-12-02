---
title: "Chapter 14. 스프링 데이터 JPA"
date: 2026-12-01
weight: 14
---

[Chapter 13](../13-web-application)의 리포지토리는 `save`, `findOne`, `findByName`을 엔티티 매니저로 하나씩 구현했다. 엔티티가 늘어나면 이 코드도 엔티티 수만큼 복사된다. [Chapter 01](../01-jpa-intro)에서 JPA가 JDBC의 반복을 없앴다면, 이 장에서는 그 위에 남은 리포지토리의 반복을 스프링 데이터 JPA가 어떻게 없애는지 본다. 인터페이스만 선언했는데 왜 동작하는지, `save()` 하나가 왜 어떤 때는 SELECT를 먼저 내보내는지, 메서드 이름이 어떻게 쿼리가 되는지, 그리고 앞 장들의 규칙이 이 편리함 아래에서 어떻게 그대로 살아 있는지가 이 장의 내용이다. 원리는 셋이다. 첫째, **리포지토리 인터페이스는 선언일 뿐이고, 구현은 애플리케이션이 시작할 때 만들어지는 프록시다.** 공통 메서드는 `SimpleJpaRepository`가, 선언한 쿼리 메서드는 시작할 때 미리 만들어 둔 쿼리가, 직접 구현한 메서드는 그 구현 클래스가 처리한다. 메서드 이름의 오타가 실행 전에 드러나는 것도, 구현 클래스가 없는데 트랜잭션과 예외 변환이 걸리는 것도 이 구조 덕분이다. 둘째, **그 밑에는 똑같은 엔티티 매니저가 있다.** `save()`는 `persist()` 아니면 `merge()`이고, `findById()`는 `find()`, `getReferenceById()`는 `getReference()`, 쿼리 메서드는 JPQL이다. 그래서 변경 감지, 병합의 SELECT, 프록시의 지연 로딩, 벌크 연산 뒤에 낡아 버린 컨텍스트가 모두 그대로 따라온다. 셋째, **메서드 시그니처가 곧 쿼리 명세다.** 이름은 WHERE와 ORDER BY를 정하고, 파라미터의 `Pageable`과 `Sort`는 페이징과 정렬을 정한다. 반환 타입은 몇 건을 어떤 모양으로 받을지와 count 쿼리를 낼지까지 정한다.

---

## 1. 반복되는 리포지토리

13장의 회원 리포지토리 옆에 팀 리포지토리를 만들면 이렇게 된다.

```java
// 회원 리포지토리와 타입만 다르다
public void save(Team team) {
    em.persist(team);
}

public Team findOne(Long id) {
    return em.find(Team.class, id);
}
```

엔티티가 열 개면 같은 코드가 열 벌이다. JPA가 SQL의 반복은 없앴지만([Chapter 01](../01-jpa-intro) 1.1절) 리포지토리 수준의 반복은 남아 있다. 흔히 쓰던 해법은 제네릭과 상속으로 공통 부분을 부모 클래스에 모으는 것이었고, 이것을 **GenericDAO**라 불렀다.

```java
public abstract class
        GenericDao<T, ID> {

    @PersistenceContext
    protected EntityManager em;
    private final Class<T> type;

    protected GenericDao(Class<T> t) {
        this.type = t;
    }

    public void save(T entity) {
        em.persist(entity);
    }

    public T findOne(ID id) {
        return em.find(type, id);
    }
}

public class MemberDao extends
        GenericDao<Member, Long> {
    public MemberDao() {
        super(Member.class);
    }
}
```

반복은 줄었지만 문제가 둘 남는다.

| 문제 | 무슨 일이 생기나 | 왜 |
|:-----|:-----------------|:---|
| 구현을 상속한다 | 모든 DAO가 부모 클래스의 구현에 묶인다. 부모를 고치면 전부 영향을 받고, 다른 클래스를 상속할 수도 없다 | 자바는 단일 상속이고, 구현 상속은 부모와 자식을 가장 강하게 결합한다 |
| 엔티티마다 다른 조회는 그대로다 | `findByUsername`, `findByTeamName`은 여전히 JPQL을 손으로 쓴다 | 공통 부모는 "모든 엔티티에 같은 것"만 담을 수 있다 |

스프링 데이터 JPA로 같은 리포지토리를 만들면 이렇게 된다.

```java
public interface MemberRepository
  extends JpaRepository<Member, Long> {

    List<Member> findByUsername(
        String username);
}
```

구현 클래스가 없다. 공통 CRUD는 `JpaRepository`가 맡고, `findByUsername`은 메서드 이름을 분석해 `select m from Member m where m.username = ?1`에 해당하는 쿼리를 만든다. 상속하는 것이 구현이 아니라 **인터페이스**라는 점이 GenericDAO와 다르다. 계약만 물려받고 구현은 스프링 데이터가 만들어 넣는다. 두 문제가 함께 풀린다.

```
Spring Data Commons
 (Repository, Pageable, Sort)
 ├── Spring Data JPA
 ├── Spring Data MongoDB
 ├── Spring Data Redis
 └── ...
```

스프링 데이터 JPA는 **스프링 데이터** 프로젝트의 한 모듈이다. 스프링 데이터는 JPA, MongoDB, Redis 같은 저장소마다 데이터 접근 방식을 같은 모양으로 추상화한다. `Repository`, `CrudRepository`, `Pageable`, `Sort`는 공통 모듈(Commons)에 있어서 저장소가 달라도 쓰는 법이 같고, `JpaRepository`처럼 JPA에 특화된 기능만 JPA 모듈에 있다.

---

## 2. 인터페이스만 있는데 어떻게 동작하는가

### 2.1 설정

스프링 부트에서는 따로 설정할 것이 없다. [Chapter 13](../13-web-application) 4절의 `spring-boot-starter-data-jpa`에 스프링 데이터 JPA가 들어 있고, 자동 설정이 `@SpringBootApplication`이 있는 패키지 아래에서 리포지토리를 찾는다. 부트 없이 쓸 때는 `spring-data-jpa` 라이브러리를 넣으면 의존하는 `spring-data-commons`가 함께 오고, 리포지토리를 찾을 패키지를 알려 준다.

```java
@Configuration
@EnableJpaRepositories(
    basePackages = "jpabook.repository")
public class AppConfig {
}
```

```xml
<jpa:repositories
    base-package="jpabook.repository"/>
```

애플리케이션이 시작할 때 일어나는 일은 이렇다.

```
애플리케이션 시작
  │
  ▼
basePackages에서 Repository를
상속한 인터페이스를 찾는다
  │
  ▼
메서드마다 쿼리를 미리 만든다
(이름 분석, @Query 검증)
  │
  ▼
인터페이스를 구현한 프록시를
스프링 빈으로 등록한다
```

### 2.2 프록시를 열어 보면

```java
memberRepository.getClass();
// jdk.proxy2.$Proxy89

((Advised) memberRepository)
    .getTargetSource().getTarget()
    .getClass();
// SimpleJpaRepository
```

주입받은 `memberRepository`는 JDK 동적 프록시다. `MemberRepository` 인터페이스를 구현한 클래스를 실행 중에 만든 것이고, 프록시 안쪽의 실제 대상은 `SimpleJpaRepository`다. 프록시는 호출된 메서드에 따라 일을 나눠 맡긴다.

```
MemberRepository 프록시
 │  트랜잭션·예외 변환 어드바이스
 ├─ save, findById, delete ...
 │    ▶ SimpleJpaRepository
 ├─ findByUsername, @Query ...
 │    ▶ 시작 때 만들어 둔 쿼리
 └─ search (직접 구현한 메서드)
      ▶ MemberRepositoryCustomImpl
```

공통 메서드는 `SimpleJpaRepository`로, 이름이나 `@Query`로 선언한 쿼리 메서드는 시작할 때 만들어 둔 쿼리 객체로, 직접 구현한 메서드는 그 구현 클래스(6절)로 간다. 첫째 원리다. 쿼리를 시작할 때 미리 만들기 때문에 메서드 이름에 오타가 있으면 첫 호출이 아니라 **애플리케이션 시작**에서 실패한다. 그리고 모든 호출이 프록시를 지나가므로 구현 클래스를 쓰지 않아도 트랜잭션과 예외 변환이 걸린다.

### 2.3 SimpleJpaRepository: 구현체에 붙어 있는 것

```java
// 간추린 코드
@Repository
@Transactional(readOnly = true)
public class SimpleJpaRepository<T, ID>
    implements
    JpaRepositoryImplementation<T, ID> {

    @Transactional
    public <S extends T> S save(S e) {
        if (entityInformation
                .isNew(e)) {
            em.persist(e);
            return e;
        }
        return em.merge(e);
    }

    public Optional<T> findById(ID id) {
        return Optional.ofNullable(
            em.find(domainClass, id));
    }
}
```

공통 인터페이스의 구현은 평범한 클래스다. 안을 보면 [Chapter 13](../13-web-application)의 리포지토리가 하던 일, 즉 엔티티 매니저 호출이 그대로 있다. 둘째 원리다. 클래스에 붙은 어노테이션이 동작을 정한다.

| 붙은 것 | 효과 | 왜 |
|:--------|:-----|:---|
| `@Repository` | JPA 예외를 스프링의 `DataAccessException`으로 바꾼다 | 13장 3.4절의 예외 변환이 구현 클래스 없이도 걸린다 |
| 클래스의 `@Transactional(readOnly = true)` | 조회 메서드는 읽기 전용 트랜잭션에서 돈다 | 플러시와 스냅샷을 생략해 조회가 가벼워진다 |
| 쓰기 메서드의 `@Transactional` | `save`, `delete` 등은 쓰기 트랜잭션에서 돈다 | JPA의 변경은 트랜잭션 안에서만 일어난다([Chapter 02](../02-jpa-start) 5절) |

트랜잭션 전파의 기본값 때문에, 서비스에서 이미 트랜잭션을 시작했다면 리포지토리는 그 트랜잭션에 참여하고, 없다면 리포지토리가 직접 트랜잭션을 시작한다. 편리하지만 함정이 있다.

```java
// 서비스 트랜잭션 없음, OSIV 꺼짐
Member m = memberRepository
    .findById(1L).orElseThrow();
// findById가 끝나며 트랜잭션과
// 영속성 컨텍스트도 끝났다

m.getTeam().getName();
// LazyInitializationException

m.setUsername("변경");
// 아무 일도 없다 (준영속)
```

리포지토리 메서드 하나가 트랜잭션 하나이니, 돌아온 엔티티는 이미 준영속이다([Chapter 03](../03-persistence-context) 5.2절). 지연 로딩은 예외를 내고 수정은 조용히 사라진다. 부트 웹 애플리케이션의 기본값처럼 OSIV가 켜져 있으면 영속성 컨텍스트가 요청 끝까지 살아 있어 지연 로딩은 된다. 하지만 트랜잭션이 없으니 수정은 그 자리에서 반영되지 않고, 7.2절에서 볼 것처럼 같은 요청에서 뒤이은 트랜잭션이 커밋될 때 뜻하지 않게 반영된다. 이쪽이 더 고약하다. 리포지토리가 트랜잭션을 시작해 주는 것은 편의 기능일 뿐 작업 단위를 대신해 주지 않는다. 13장의 결론대로 트랜잭션 경계는 서비스에 둔다.

읽기 전용 트랜잭션도 확인해 둘 것이 있다. 스프링은 `readOnly = true`인 트랜잭션에서 Hibernate 세션을 읽기 전용으로 바꾸고 플러시 모드를 `MANUAL`로 둔다. 스냅샷을 만들지 않고 플러시도 하지 않으니 [Chapter 05](../05-persistence-features) 4.4절의 변경 감지 비용이 사라진다. 대신 읽기 전용 트랜잭션에서 바꾼 값은 예외 없이 버려진다. `@Transactional(readOnly = true)` 서비스 안에서 이름을 바꾸면 UPDATE가 나가지 않는다.

여기에도 OSIV라는 예외가 있다. 세션을 읽기 전용으로 바꾸는 것은 트랜잭션이 엔티티 매니저를 **새로 열 때**만이다. OSIV가 미리 열어 둔 엔티티 매니저를 이어 쓰면 플러시 모드만 `MANUAL`이 되고, 엔티티는 평소처럼 스냅샷을 가진 채 관리된다. 트랜잭션이 끝나면 플러시 모드는 원래대로 돌아온다. 그래서 같은 요청 안에서 뒤이어 쓰기 트랜잭션이 커밋되면, 읽기 전용 트랜잭션에서 바꾼 값까지 함께 UPDATE된다.

{{< callout type="warning" >}}
클래스에 붙은 `@Transactional(readOnly = true)`는 `SimpleJpaRepository`가 구현한 공통 메서드에만 적용된다. 인터페이스에 **직접 선언한 쿼리 메서드에는 트랜잭션이 걸리지 않는다.** 조회는 트랜잭션 없이도 돌지만 `deleteBy...`, `@Modifying`, `@Lock`은 트랜잭션 없이 부르면 `TransactionRequiredException`(스프링 예외로는 `InvalidDataAccessApiUsageException`)이 난다. 서비스의 트랜잭션 안에서 부르거나, 그 메서드에 `@Transactional`을 붙인다.
{{< /callout >}}

---

## 3. 공통 인터페이스

### 3.1 계층

```
Repository (표식)
 ├─ CrudRepository
 │   └─ ListCrudRepository
 └─ PagingAndSortingRepository
     └─ ListPagingAndSortingRepository

JpaRepository
 = ListCrudRepository
 + ListPagingAndSortingRepository
 + QueryByExampleExecutor
 + JPA 전용 (flush, 배치 삭제 ...)
```

맨 위의 `Repository`는 메서드가 하나도 없는 **표식 인터페이스**다. 이 타입을 상속한 인터페이스를 찾아 프록시를 만든다는 표시일 뿐이다. 그래서 `Repository`만 상속하고 필요한 메서드만 선언할 수도 있다.

```java
public interface MemberReadRepository
    extends Repository<Member, Long> {

    Optional<Member> findById(Long id);
}
```

이 리포지토리에는 `delete`가 없다. 선언한 `findById`는 `CrudRepository`의 것과 시그니처가 같아 `SimpleJpaRepository`의 구현으로 연결된다. 삭제를 허용하면 안 되는 엔티티라면 공통 인터페이스를 통째로 물려받는 대신 이렇게 필요한 것만 연다. `Repository`를 상속하는 대신 인터페이스에 `@RepositoryDefinition(domainClass = Member.class, idClass = Long.class)`를 붙여도 같다.

### 3.2 주요 메서드와 엔티티 매니저

| 메서드 | 내부에서 하는 일 | 왜 알아야 하나 |
|:-------|:-----------------|:---------------|
| `save(S)` | 새 엔티티면 `persist()`, 아니면 `merge()` | 3.4절. 경우에 따라 SELECT가 먼저 나간다 |
| `findById(ID)` | `find()`를 `Optional`로 감싼다 | 없을 수 있다는 사실을 타입으로 드러낸다 |
| `getReferenceById(ID)` | `getReference()`. 프록시를 돌려준다 | [Chapter 10](../10-proxy-loading) 1절. 트랜잭션 밖에서 초기화하면 `LazyInitializationException`, 없는 식별자면 초기화할 때 `EntityNotFoundException` |
| `findAll(Sort)`, `findAll(Pageable)` | JPQL에 정렬과 페이징을 붙인다 | 4.7절 |
| `count()`, `existsById(ID)` | count 쿼리. `existsById`는 식별자 조건을 건 count | 엔티티를 읽지 않고 건수만 센다 |
| `delete(T)`, `deleteById(ID)` | `find()`로 찾은 뒤 `remove()`. 이미 영속인 엔티티를 넘기면 찾는 단계 없이 지운다 | 대개 한 건마다 SELECT 후 DELETE. 없는 식별자는 예외 없이 넘어간다 |
| `deleteAll()` | 전부 조회한 뒤 하나씩 `remove()` | 행 수만큼 DELETE가 나간다. 대신 영속성 전이와 콜백이 동작한다 |
| `deleteAllInBatch()` | JPQL `delete` 한 문장 | 벌크 연산이다. 컨텍스트를 거치지 않는다([Chapter 12](../12-object-oriented-query) 8절) |
| `flush()`, `saveAndFlush(S)` | `em.flush()` | 쓰기 지연된 SQL을 바로 내보낸다 |

표의 오른쪽 열이 둘째 원리다. 이름은 새로워도 하는 일은 앞 장에서 본 엔티티 매니저의 일이고, 그 특성이 그대로 따라온다. `deleteAll()`과 `deleteAllInBatch()`는 이름이 비슷하지만 하나는 엔티티를 하나씩 지우고 하나는 SQL 한 문장으로 지운다. 지울 행이 만 개라면 앞의 것은 SELECT 1개와 DELETE 만 개다.

### 3.3 원서와 달라진 이름

원서는 스프링 데이터 JPA 1.x 시절의 API로 쓰였다. 이 장의 코드는 스프링 데이터 JPA 3.x(스프링 부트 3) 기준이다.

| 원서 | 지금 | 왜 바뀌었나 |
|:-----|:-----|:------------|
| `findOne(ID)` | `findById(ID)`, 반환은 `Optional<T>` | `null` 대신 "없음"을 타입으로 드러낸다 |
| `getOne(ID)` | `getReferenceById(ID)` | 조회처럼 보이던 이름을 `getReference()`와 맞췄다. 중간에 `getById`를 거쳤고 옛 이름들은 deprecated다 |
| `JpaRepository<T, ID extends Serializable>` | `JpaRepository<T, ID>` | 식별자 타입에 `Serializable` 제약이 사라졌다 |
| `new PageRequest(page, size)` | `PageRequest.of(page, size)` | 생성자 대신 정적 팩토리 |
| `QueryDslPredicateExecutor` | `QuerydslPredicateExecutor` | 이름의 대소문자 정리 |
| `PagingAndSortingRepository`가 `CrudRepository`를 상속 | 상속하지 않는다 | 페이징만 필요한 리포지토리가 CRUD까지 떠안지 않게 나눴다 |
| `deleteById`에 없는 식별자를 주면 `EmptyResultDataAccessException` | 예외 없이 넘어간다 | 지우려던 것이 이미 없으면 목적은 이룬 셈이다 |
| `javax.persistence` | `jakarta.persistence` | Java EE가 Jakarta EE로 옮겨 갔다(스프링 부트 3부터) |

### 3.4 save()는 persist일까 merge일까

```
save(entity)
   │
   ▼
 새 엔티티인가? (isNew)
   ├─ 예 → em.persist(entity)
   │       넘긴 객체를 그대로 반환
   └─ 아니오 → em.merge(entity)
             영속 복사본을 반환
```

`save()`는 저장과 수정을 한 메서드로 처리하므로 먼저 새 엔티티인지 판단해야 한다. 판단 기준은 셋이고, 표의 위에 있는 것부터 차례로 본다.

| 엔티티 | 새 엔티티로 보는 조건 | 왜 |
|:-------|:----------------------|:---|
| `Persistable` 구현 | `isNew()`가 돌려준 값 | 판단을 엔티티가 직접 한다 |
| `@Version` 필드가 래퍼 타입 | 버전이 `null` | 버전은 JPA가 채우므로, 식별자를 직접 넣는 엔티티에서도 판단 근거가 된다 |
| 그 밖의 엔티티 | 식별자가 래퍼 타입이면 `null`, 기본 타입이면 `0` | `@GeneratedValue` 식별자는 `persist()`할 때 채워지므로 저장 전에는 비어 있다 |

문제는 식별자를 **직접 할당**하는 엔티티다([Chapter 07](../07-entity-mapping) 3.2절).

```java
@Entity
public class Item {
    @Id
    private String id;  // 직접 할당
    private String name;
    // 생성자 생략
}

itemRepository.save(
    new Item("A1", "펜"));
```

```sql
-- 식별자가 있으니 merge()
select i.id, i.name from item i
 where i.id = ?
insert into item (name, id)
values (?, ?)
```

식별자가 이미 채워져 있으니 `save()`는 이 엔티티를 기존 엔티티로 보고 `merge()`를 부른다. `merge()`는 [Chapter 06](../06-flush-and-detached) 3.2절에서 본 대로 DB에 그 행이 있는지 먼저 확인한다. 결과는 맞지만 저장할 때마다 SELECT가 하나씩 더 나간다. 판단 기준을 바꾸면 해결된다.

```java
@Entity
public class Item
        implements Persistable<String> {
    @Id
    private String id;
    private String name;

    @Transient
    private boolean isNew = true;
    // 생성자 생략

    @Override
    public String getId() {
        return id;
    }

    @Override
    public boolean isNew() {
        return isNew;
    }

    @PostPersist @PostLoad
    void markNotNew() { isNew = false; }
}
```

`isNew`는 매핑하지 않는 플래그다. 새로 만든 객체는 `true`로 시작하고, 저장된 뒤(`@PostPersist`)나 DB에서 읽혔을 때(`@PostLoad`) `false`가 된다. 이제 `save()`는 SELECT 없이 INSERT만 한다. 래퍼 타입 `@Version` 필드를 두는 것도 같은 효과가 있다. 생성일 같은 감사 필드가 있다면 그 값이 `null`인지로 판단하는 방법도 흔히 쓴다.

{{< callout type="warning" >}}
반대로 `@GeneratedValue` 엔티티에 식별자를 **손으로 넣고** `save()`하면 어떻게 될까. `Persistable`도 래퍼 타입 `@Version`도 없는 평범한 엔티티라면 식별자가 채워져 있으니 `merge()`로 가고, `merge()`는 그 행을 찾는다. 행이 없을 때 Hibernate 6.5까지는 조용히 INSERT했는데, 넣어 준 식별자는 버리고 새로 생성한 식별자로 저장했다. 6.6(스프링 부트 3.4)부터는 "식별자를 생성하는 엔티티인데 식별자가 있다면 이미 저장됐던 것이고, 그런데 행이 없다면 누군가 지운 것"으로 보고 `ObjectOptimisticLockingFailureException`을 던진다(Hibernate의 `StaleObjectStateException`을 스프링이 바꾼 것). 어느 쪽이든 의도한 결과가 아니다. 생성 전략을 쓰는 엔티티에는 식별자를 넣지 않는다. 외부 시스템의 키를 그대로 써야 한다면 그 키를 직접 할당하는 식별자로 매핑한다.
{{< /callout >}}

`merge()`가 불렸다면 **반환값**을 써야 한다. `save(item)`이 돌려준 객체와 넘긴 `item`은 서로 다른 인스턴스이고, 넘긴 쪽은 여전히 영속이 아니다. 6장 3.1절의 규칙이 이름만 바뀐 채 적용된다. 그래서 `save()`의 반환값을 받아 쓰는 습관을 들여 두면 어느 쪽 경로를 탔든 안전하다.

그리고 **수정할 때는 `save()`가 필요 없다.**

```java
@Transactional
public void rename(Long id,
                   String name) {
    Member m = memberRepository
        .findById(id).orElseThrow();
    m.setUsername(name);
    // save() 없이 커밋 때 UPDATE
}
```

트랜잭션 안에서 조회한 엔티티는 영속 상태이고, 값을 바꾸면 커밋할 때 변경 감지가 UPDATE를 만든다([Chapter 05](../05-persistence-features) 4절). 영속 엔티티에 `save()`를 불러도 `merge()`가 같은 인스턴스를 돌려줄 뿐 해는 없다. 하지만 수정을 `save()`에 의존하는 습관은 결국 준영속 엔티티를 `merge()`로 통째로 덮어쓰는 6장 3.4절의 함정으로 이어진다.

---

## 4. 쿼리 메서드

공통 인터페이스에 없는 조회는 리포지토리에 메서드를 선언해서 만든다. 스프링 데이터 JPA는 선언된 메서드에 맞는 쿼리를 이 순서로 찾는다.

```
쿼리 메서드
  1. @Query가 있으면 그 쿼리
  2. 없으면 Named 쿼리
     "Member.findByUsername"
  3. 그것도 없으면
     메서드 이름을 분석해 생성
```

### 4.1 메서드 이름으로 쿼리 만들기

메서드 이름은 네 부분으로 읽힌다.

| 부분 | 예 | 뜻 |
|:-----|:---|:---|
| 동작 | `find`, `read`, `get`, `query`, `count`, `exists`, `delete` | 무엇을 할지. `find`와 `read`, `get`, `query`는 같은 조회다 |
| 결과 제한 | `First3`, `Top10`, `Distinct` | 몇 건을 받을지, 중복을 없앨지 |
| `By` 뒤의 조건 | `UsernameAndAgeGreaterThan` | WHERE 절. 속성 이름과 키워드를 `And`, `Or`로 잇는다 |
| 정렬 | `OrderByAgeDesc` | ORDER BY 절 |

```java
List<Member>
    findByUsernameAndAgeGreaterThan(
        String username, int age);
```

```sql
select m.* from member m
 where m.username = ?
   and m.age > ?
```

자주 쓰는 키워드는 다음과 같다.

| 키워드 | 메서드 예 | 만들어지는 조건 | 왜 알아야 하나 |
|:-------|:----------|:----------------|:---------------|
| (없음), `Is`, `Equals` | `findByUsername` | `m.username = ?1` | 키워드가 없으면 같음 비교다. 인자로 `null`을 넘기면 `is null`로 바뀐다 |
| `Not` | `findByUsernameNot` | `m.username <> ?1` | 값이 `null`인 행은 결과에 없다. SQL에서 `null <> 값`은 참이 아니다. 인자가 `null`이면 `is not null`로 바뀐다 |
| `LessThan`, `LessThanEqual` | `findByAgeLessThan` | `m.age < ?1`, `<= ?1` | 경계값을 넣으려면 `Equal`이 붙은 쪽을 쓴다 |
| `GreaterThan`, `GreaterThanEqual` | `findByAgeGreaterThan` | `m.age > ?1`, `>= ?1` | 위와 같다 |
| `Between` | `findByAgeBetween` | `m.age between ?1 and ?2` | 파라미터 두 개를 쓴다 |
| `After`, `Before` | `findByCreatedAtAfter` | `> ?1`, `< ?1` | 날짜에 쓰는 `GreaterThan`, `LessThan` |
| `IsNull`, `IsNotNull` | `findByTeamIsNull` | `m.team is null` | 파라미터가 없다 |
| `Like`, `NotLike` | `findByUsernameLike` | `m.username like ?1` | `%`는 호출하는 쪽이 붙인다 |
| `StartingWith`, `EndingWith`, `Containing` | `findByUsernameContaining` | `like ?1`에 `%`를 붙여 바인딩 | 값 안의 `%`와 `_`는 이스케이프되어 글자 그대로 찾는다 |
| `In`, `NotIn` | `findByAgeIn(Collection<Integer>)` | `m.age in ?1` | 컬렉션을 받는다 |
| `True`, `False` | `findByActiveTrue()` | `m.active = true` | 파라미터가 없다 |
| `IgnoreCase` | `findByUsernameIgnoreCase` | `upper(m.username) = upper(?1)` | 함수가 씌워져 컬럼 인덱스를 못 탈 수 있다 |
| `OrderBy` | `findByAgeOrderByUsernameDesc` | `order by m.username desc` | 정렬이 고정이면 이름에, 바뀌면 `Sort` 파라미터로 |

동작과 결과 제한을 바꾸면 SQL 모양이 달라진다.

```java
List<Member>
    findFirst3ByOrderByAgeDesc();
long countByAge(int age);
boolean existsByUsername(String name);
```

```sql
-- findFirst3...
select m.* from member m
 order by m.age desc
 fetch first ? rows only
-- countBy...
select count(m.id) from member m
 where m.age = ?
-- existsBy...: 한 건만 찾고 멈춘다
select m.id from member m
 where m.username = ?
 fetch first ? rows only
```

`existsBy`는 count를 세지 않고 한 건을 찾으면 멈춘다. 있는지만 알면 되는 곳에서 `countBy...() > 0`보다 낫다. 페이징 SQL의 모양은 방언이 정한다. 위는 H2의 표준 SQL 문법이고, MySQL이라면 `limit ?`이 된다.

**연관 엔티티의 속성**으로도 찾을 수 있다.

```java
List<Member> findByTeamName(
    String teamName);
```

```sql
select m.* from member m
  left join team t
    on t.id = m.team_id
 where t.name = ?
```

`TeamName`을 보면 스프링 데이터는 먼저 `Member`에 `teamName`이라는 속성이 있는지 보고, 없으면 `team.name`으로 쪼갠다. 헷갈릴 여지를 없애려면 `findByTeam_Name`처럼 밑줄로 경계를 직접 표시한다. 만들어진 SQL은 경로마다 조인을 하나씩 만드는데, `team`이 선택적 연관(`optional = true`, 기본값)이라 **left join**이다. [Chapter 12](../12-object-oriented-query) 3.2절에서 본 JPQL의 묵시적 조인이 언제나 내부 조인이었던 것과 다르다. 연관을 `@ManyToOne(optional = false)`로 매핑했다면 내부 조인이 된다. 어느 쪽이든 조건이 팀 이름에 걸려 있어 결과는 같지만, 실행 계획을 볼 때 알아 두면 덜 헷갈린다.

이름에 없는 속성을 쓰면 애플리케이션이 뜨지 않는다.

```
No property 'usernam' found for type
'Member'; Did you mean 'username'
```

첫째 원리가 주는 이점이다. 쿼리를 시작할 때 만들기 때문에 엔티티 필드 이름을 바꾸고 리포지토리 메서드 이름을 그대로 두면 배포 전에 알 수 있다. 대신 조건이 셋을 넘으면 이름이 감당하기 어려울 만큼 길어지고, "입력된 조건만 붙이는" 동적 쿼리는 이름으로 표현할 수 없다. 그때는 `@Query`(4.3절)나 명세(5절), QueryDSL(8절)로 넘어간다.

{{< callout type="info" >}}
`deleteByUsername`처럼 이름으로 만든 삭제는 **벌크 삭제가 아니다.** 조건에 맞는 엔티티를 SELECT로 읽은 뒤 하나씩 `remove()`한다. 영속성 전이와 생명주기 콜백이 동작하는 대신 N건이면 DELETE도 N개다. 그리고 2.3절의 경고대로 트랜잭션이 없으면 SELECT까지만 하고 `remove()`에서 실패한다. 한 문장으로 지워야 한다면 4.5절의 `@Modifying` 쿼리를 쓴다.
{{< /callout >}}

### 4.2 Named 쿼리

```java
@Entity
@NamedQuery(
    name = "Member.findByUsername",
    query = "select m from Member m"
      + " where m.username = :username")
public class Member { ... }
```

```java
public interface MemberRepository
  extends JpaRepository<Member, Long> {

    // Member.findByUsername을 찾아 실행
    List<Member> findByUsername(
        @Param("username")
        String username);
}
```

[Chapter 12](../12-object-oriented-query)의 Named 쿼리는 `em.createNamedQuery("Member.findByUsername", Member.class)`로 이름을 문자열로 넘겨 불렀다. 스프링 데이터 JPA는 **도메인 클래스 이름 + `.` + 메서드 이름**으로 Named 쿼리를 찾으므로 메서드만 선언하면 된다. 이름이 같은 Named 쿼리가 있으면 메서드 이름 분석보다 먼저 쓰인다. 시작할 때 문법을 검증한다는 장점이 있지만 쿼리가 엔티티 클래스에 쌓인다는 단점이 크다. 같은 장점을 리포지토리 쪽에서 누리는 `@Query`가 나오면서 지금은 잘 쓰지 않는다. Named 쿼리는 어노테이션 대신 `orm.xml` 같은 XML 매핑 파일에도 정의할 수 있고, `@NamedNativeQuery`로 정의한 Named 네이티브 쿼리도 같은 이름 규칙으로 찾는다.

### 4.3 @Query: 메서드에 쿼리를 직접 적는다

```java
@Query("select m from Member m"
    + " where m.username = :username"
    + " and m.age = :age")
List<Member> findUser(
    @Param("username") String username,
    @Param("age") int age);
```

`@Query`는 **이름 없는 Named 쿼리**라 할 수 있다. 쿼리는 리포지토리 메서드 바로 위에 있고, Named 쿼리처럼 시작 시점에 검증된다. JPQL에 없는 필드를 쓰면 애플리케이션이 `Query '...' validation failed for method ...`와 함께 뜨지 않는다. 메서드 이름 쿼리로는 표현하기 어려운 조회는 대부분 이쪽으로 온다.

```java
// 페치 조인 (12장 4절)
@Query("select m from Member m"
    + " join fetch m.team")
List<Member> findAllWithTeam();

// 값 하나
@Query("select m.username"
    + " from Member m")
List<String> findUsernames();

// DTO로 바로 받기
@Query("select new jpabook.MemberDto("
    + "m.id, m.username, t.name)"
    + " from Member m join m.team t")
List<MemberDto> findMemberDtos();
```

네이티브 SQL은 `nativeQuery = true`를 준다.

```java
@Query(value = "select * from member"
        + " where username = ?1",
       nativeQuery = true)
List<Member> findNative(String name);
```

시작 시점의 검증은 JPQL에만 해당한다. 네이티브 SQL은 Hibernate가 해석하지 않고 DB에 넘기므로 없는 컬럼을 써도 애플리케이션은 뜨고, 그 메서드를 처음 부를 때에야 DB가 거부한다(스프링 예외로는 `InvalidDataAccessResourceUsageException`).

{{< callout type="info" >}}
원서에는 "JPQL의 위치 기반 파라미터는 1부터, 네이티브 SQL은 0부터 시작한다"고 되어 있다. 지금은 둘 다 **1부터**다. 네이티브 쿼리에 `?0`을 쓰면 `Index position must be greater zero`로 애플리케이션이 뜨지 않는다.
{{< /callout >}}

페치 조인을 JPQL 없이 거는 방법도 있다. **엔티티 그래프**다.

```java
@Override
@EntityGraph(attributePaths = {"team"})
List<Member> findAll();

@EntityGraph(attributePaths = {"team"})
List<Member> findByAge(int age);
```

```sql
-- findAll()
select m.*, t.* from member m
  left join team t
    on t.id = m.team_id
```

`@EntityGraph`는 JPA 표준의 엔티티 그래프를 어노테이션으로 거는 것이다. 공통 메서드인 `findAll()`이나 이름으로 만든 쿼리처럼 JPQL을 직접 쓰지 않는 메서드에도 페치 조인을 더할 수 있다. 연관된 팀이 프록시가 아니라 실제 객체로 채워진다. JPQL의 `join fetch`는 쓴 그대로 내부 조인이지만, 엔티티 그래프는 조인 방식을 Hibernate가 매핑을 보고 고른다. 이 예의 `team`은 선택적 연관이니 left join이 되어 팀이 없는 회원도 결과에 남는다. `team`을 `optional = false`로 매핑하면 내부 조인이 된다. [Chapter 12](../12-object-oriented-query) 4.5절의 원칙 그대로, 전역은 지연 로딩으로 두고 함께 써야 하는 메서드에서만 그래프를 채운다.

### 4.4 파라미터 바인딩

```java
// 위치 기반
where m.username = ?1
// 이름 기반
where m.username = :username
```

둘 다 쓸 수 있지만 이름 기반을 쓴다. 위치 기반은 파라미터 순서를 바꾸는 순간 조용히 다른 값이 바인딩된다. 이름 기반에서 쿼리의 `:username`과 메서드 파라미터를 잇는 것이 `@Param("username")`이다.

`@Param`을 생략할 수도 있다. 컴파일러가 `-parameters` 옵션으로 파라미터 이름을 클래스 파일에 남기면 스프링 데이터가 그 이름을 쓴다. 스프링 부트의 Gradle 플러그인과 Maven 부모 POM은 이 옵션을 켜 두지만, 옵션 없이 컴파일된 코드에서는 이 쿼리가 **호출되는 순간** 실패한다.

```
For queries with named parameters you
need to provide names for method
parameters; Use @Param for query
method parameters, or when on Java 8+
use the javac flag -parameters
```

애플리케이션은 멀쩡히 뜨기 때문에 테스트가 그 메서드를 지나가지 않으면 운영에서야 드러난다. 빌드 설정에 기대지 않으려면 `@Param`을 붙여 둔다. 컬렉션을 넘기면 `in :names`에 그대로 바인딩된다.

### 4.5 벌크성 수정 쿼리

```java
@Modifying(clearAutomatically = true)
@Query("update Member m"
    + " set m.age = m.age + 1"
    + " where m.age >= :age")
int bulkAgePlus(@Param("age") int age);
```

[Chapter 12](../12-object-oriented-query) 8절의 벌크 연산을 리포지토리 메서드로 만든 것이다. 반환값은 영향받은 행 수다. 세 가지를 빠뜨리기 쉽다.

| 빠뜨린 것 | 결과 | 왜 |
|:----------|:-----|:---|
| `@Modifying` | `InvalidDataAccessApiUsageException`(`must be a 'select' query`) | 스프링 데이터는 기본적으로 쿼리를 조회로 보고 `getResultList()`나 `getSingleResult()`로 실행한다. `@Modifying`이 `executeUpdate()`로 바꾼다 |
| 트랜잭션 | `InvalidDataAccessApiUsageException`(원인은 `TransactionRequiredException`: `Executing an update/delete query`) | 선언한 쿼리 메서드에는 트랜잭션이 걸리지 않는다(2.3절) |
| `clearAutomatically` | 조회해 둔 엔티티가 옛 값을 그대로 보여 준다 | 벌크 연산은 영속성 컨텍스트를 거치지 않는다 |

세 번째가 가장 조용한 문제다.

```java
// 한 트랜잭션 안
Member m = memberRepository
    .findById(1L).get(); // age 10
memberRepository.bulkAgePlus(0);
// DB는 11

memberRepository.findById(1L).get()
    .getAge();
// clearAutomatically = false → 10
// clearAutomatically = true  → 11
```

옵션이 없으면 `findById()`는 1차 캐시의 그 인스턴스를 돌려주고, 나이는 10이다. JPQL로 다시 조회해도 10이다. 쿼리는 DB로 가지만 결과는 컨텍스트에 이미 있는 인스턴스가 이기기 때문이다([Chapter 12](../12-object-oriented-query) 9절). `clearAutomatically = true`면 벌크 연산 직후 `em.clear()`가 불려 다음 조회가 DB를 본다. 기본값은 `false`다.

컨텍스트를 비우면 아직 플러시하지 않은 변경은 어떻게 될까. JPQL을 실행하기 직전의 자동 플러시([Chapter 06](../06-flush-and-detached) 1.4절)를 Hibernate는 기본 플러시 모드(`AUTO`)에서 조건부로 한다. 그 쿼리가 건드리는 테이블에 대기 중인 변경이 있을 때만 플러시하고, 그때는 컨텍스트 전체를 내보낸다. 회원 나이를 일괄 수정하기 전에 **팀 이름만** 바꿔 두었다면, 회원 테이블에는 대기 중인 변경이 없으니 플러시가 일어나지 않는다. 이어서 `clearAutomatically`가 컨텍스트를 비우면 팀의 변경은 UPDATE 한 번 나가지 못하고 사라진다. 회원 이름도 함께 바꿔 두었다면 플러시가 일어나 팀의 변경까지 나간다. 같은 코드가 다른 엔티티를 건드렸느냐에 따라 되기도 하고 안 되기도 하는 것이다. `flushAutomatically = true`를 함께 주면 벌크 연산 전에 늘 컨텍스트 전체를 플러시하므로 이런 일이 없다. 비울 거라면 먼저 내보낸다.

```java
@Modifying(flushAutomatically = true,
           clearAutomatically = true)
```

### 4.6 반환 타입

| 반환 타입 | 결과가 없으면 | 2건 이상이면 | 왜 |
|:----------|:--------------|:-------------|:---|
| `List<T>` | 빈 리스트 | 전부 | 컬렉션은 "없음"을 빈 것으로 표현한다 |
| `T` | `null` | `IncorrectResultSizeDataAccessException` | JPA의 `getSingleResult()`는 결과가 없으면 `NoResultException`을 던진다. 다루기 불편해서 스프링 데이터가 잡아 `null`로 바꾼다 |
| `Optional<T>` | `Optional.empty()` | 위와 같은 예외 | `null` 대신 없음을 타입으로 드러낸다. 단건 조회의 기본으로 쓴다 |
| `Page<T>`, `Slice<T>` | 빈 페이지 | 페이지 크기만큼 | 4.7절 |

2건 이상일 때 JPA가 던지는 것은 `NonUniqueResultException`이지만, 리포지토리 밖으로 나오는 것은 스프링의 `IncorrectResultSizeDataAccessException`이다. 2.3절의 예외 변환이 여기서도 일한다. 그리고 리포지토리 패키지에 `@NonNullApi`를 붙여 `null`을 돌려주지 않겠다고 선언했다면, `T` 반환의 0건은 `null` 대신 `EmptyResultDataAccessException`(`Result must not be null`)이 된다. 없을 수 있는 한 건이라면 처음부터 `Optional<T>`로 선언하는 편이 어느 쪽에서든 안전하다.

반환 타입이 엔티티가 아니어도 된다. 필요한 속성만 가진 인터페이스를 반환 타입으로 쓰면 **프로젝션**이 된다.

```java
public interface UsernameOnly {
    String getUsername();
}

List<UsernameOnly> findProjectionByAge(
    int age);
```

```sql
select m.username from member m
 where m.age = ?
```

반환 타입만 바꿨는데 SELECT 절이 바뀌었다. 셋째 원리다. 스프링 데이터는 인터페이스의 getter를 보고 필요한 컬럼만 조회한 뒤, 그 인터페이스를 구현한 프록시에 담아 돌려준다. 엔티티가 아니므로 영속성 컨텍스트가 관리하지 않고, 조회 전용 화면에 알맞다. 단, getter가 엔티티 속성과 하나씩 대응하는 이런 **닫힌 프로젝션**일 때 이야기다. `@Value("#{...}")`로 값을 계산하는 열린 프로젝션은 어떤 속성이 필요할지 미리 알 수 없어 엔티티 전체를 읽는다. 같은 메서드를 여러 모양으로 받고 싶으면 `<T> List<T> findByAge(int age, Class<T> type)`처럼 타입을 파라미터로 받는다.

### 4.7 페이징과 정렬

```java
Page<Member> findByAge(
    int age, Pageable pageable);

PageRequest req = PageRequest.of(
    0, 10,
    Sort.by(Sort.Direction.DESC,
            "username"));
Page<Member> page = memberRepository
    .findByAge(20, req);
```

```sql
select m.* from member m
 where m.age = ?
 order by m.username desc
 fetch first ? rows only
select count(m.id) from member m
 where m.age = ?
```

파라미터에 `Pageable`(내부에 `Sort` 포함)이나 `Sort`를 두면 페이징과 정렬이 붙는다. `Pageable`은 인터페이스이고 보통 `PageRequest.of(페이지, 크기, 정렬)`로 만든다. **페이지는 0부터** 센다. [Chapter 12](../12-object-oriented-query) 2.4절의 `setFirstResult`, `setMaxResults`를 페이지 단위로 감싼 것이다.

반환 타입으로 무엇을 고르느냐에 따라 나가는 SQL이 달라진다.

| 반환 타입 | count 쿼리 | 읽는 행 수 | 쓰는 곳 | 왜 |
|:----------|:-----------|:-----------|:--------|:---|
| `Page<T>` | 나간다 | 페이지 크기 | 페이지 번호가 있는 목록 | 전체 페이지 수를 보여 주려면 전체 건수가 필요하다 |
| `Slice<T>` | 없다 | 페이지 크기 + 1 | "더 보기", 무한 스크롤 | 한 건을 더 읽어서 다음 페이지가 있는지만 안다 |
| `List<T>` | 없다 | 페이지 크기 | 건수가 필요 없는 상위 N개 | 페이징 SQL만 적용한다 |

`Page`라도 count가 생략되는 경우가 있다. 결과가 페이지 크기보다 적게 오면, 예를 들어 첫 페이지에 10건을 요청했는데 2건이 왔다면 전체가 2건이라는 것을 이미 알기 때문이다. 마지막 페이지도 비어 있지만 않다면 같은 원리로 계산한다. count는 전체 행을 세는 쿼리라 목록 쿼리보다 비쌀 수 있고, 그래서 이 생략이 의미가 있다.

`Page`가 주는 정보는 다음과 같다.

```java
page.getContent();       // 이번 페이지
page.getTotalElements(); // 전체 건수
page.getTotalPages();    // 전체 페이지
page.getNumber();        // 0부터
page.hasNext();
page.isFirst();

// 엔티티를 DTO로 바꿔 내보낸다
Page<MemberDto> dtos = page.map(
    m -> new MemberDto(m.getId(),
        m.getUsername(), null));
```

`map()`으로 내용을 DTO로 바꿔도 페이지 정보는 유지된다. 13장의 결론대로 엔티티는 서비스 밖으로 내보내지 않는다.

`@Query`에 `Pageable`을 주면 스프링 데이터가 그 쿼리를 고쳐 count 쿼리를 만든다. JPQL의 페치 조인은 `fetch`만 떼고 조인은 남긴다. 내부 조인은 행을 걸러 낼 수 있으니 함부로 지울 수 없어서다. 다만 실제로 나가는 count SQL을 보면 행 수를 바꾸지 않는 조인, 즉 `@ManyToOne` 같은 단일 연관의 left join과 `optional = false`인 단일 연관의 내부 조인은 빠져 있다. Hibernate 6이 결과에 영향을 주지 않는 조인을 SQL에서 지우기 때문이다. 네이티브 쿼리는 SQL 문자열을 고쳐 만든다. 예를 들어 `select * from member where ...`는 `select count(1) from member where ...`가 된다. 그래서 단순한 쿼리에는 따로 손댈 것이 없다. 서브쿼리나 집계, 여러 조인이 얽혀 자동 변환이 실패하거나 필요 이상으로 무거워질 때 `countQuery`로 직접 준다.

```java
@Query(value = "select * from member"
        + " where age >= ?1",
       countQuery = "select count(*)"
        + " from member"
        + " where age >= ?1",
       nativeQuery = true)
Page<Member> findNativePage(
    int age, Pageable pageable);
```

두 쿼리가 세는 행의 집합이 같아야 전체 건수가 맞는다. 그리고 [Chapter 12](../12-object-oriented-query) 4.4절에서 본 대로 **컬렉션** 페치 조인에 페이징을 걸면 Hibernate가 전부 읽어 메모리에서 자르므로, `Page`를 돌려줘도 문제는 그대로다. 배치 사이즈로 푼다.

### 4.8 힌트와 락

```java
@QueryHints(value = @QueryHint(
        name = "org.hibernate.readOnly",
        value = "true"),
    forCounting = true)
Page<Member> findByUsername(
    String name, Pageable pageable);
```

`@QueryHints`는 JPA 구현체에 주는 **쿼리 힌트**다. DB에 보내는 SQL 힌트가 아니다. `org.hibernate.readOnly`를 주면 Hibernate는 이 쿼리로 읽은 엔티티의 스냅샷을 만들지 않는다. 값을 바꿔도 변경 감지가 일어나지 않고 UPDATE도 나가지 않는다. 메모리를 아끼는 대신 그 엔티티로는 수정할 수 없다. 2.3절의 읽기 전용 트랜잭션과 비슷하지만 범위가 좁다. 플러시 모드는 그대로이고, 이 쿼리가 **새로 읽어 들인** 엔티티에만 적용된다. 이미 컨텍스트에 있던 엔티티가 결과에 섞여 있으면 그 엔티티는 평소대로 변경 감지 대상이다. `forCounting`은 `Page`를 위해 추가로 나가는 count 쿼리에도 힌트를 적용할지 정하고, 기본값은 `true`다.

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
List<Member> findLockByUsername(
    String username);
```

```sql
select m.* from member m
 where m.username = ?
 for update
```

`@Lock`은 쿼리에 JPA 락 모드를 건다. `PESSIMISTIC_WRITE`는 H2, MySQL, PostgreSQL, Oracle에서 `SELECT ... FOR UPDATE`가 되어(SQL Server처럼 문법이 다른 DB는 방언이 그에 맞게 바꾼다), 트랜잭션이 끝날 때까지 다른 트랜잭션이 그 행을 수정하지 못하게 막는다. 락은 트랜잭션이 있어야 의미가 있으므로, 트랜잭션 없이 부르면 실행되기 전에 `TransactionRequiredException`이 난다.

---

## 5. 명세

메서드 이름으로는 동적 조건을 표현할 수 없다. 스프링 데이터 JPA는 도메인 주도 설계(DDD)의 **명세(Specification)** 개념을 JPA Criteria로 구현해 이 문제를 푼다. 명세를 이해하는 열쇠는 **술어**(predicate)다. 술어는 참이나 거짓으로 평가되는 조건이고, `and`, `or` 같은 연산자로 조합할 수 있다.

```java
public interface MemberRepository
  extends JpaRepository<Member, Long>,
    JpaSpecificationExecutor<Member> {
}
```

`JpaSpecificationExecutor`를 상속하면 `findAll(Specification)`, `findAll(Specification, Pageable)`, `count(Specification)` 같은 메서드가 생긴다. 명세는 `toPredicate()` 하나만 구현하는 함수형 인터페이스이고, Criteria의 `Root`, `CriteriaQuery`, `CriteriaBuilder`를 받아 조건 하나를 돌려준다.

```java
// MemberSpec 클래스의 정적 메서드
static Specification<Member>
        usernameEq(String name) {
    return (root, query, cb) ->
        name == null ? null
            : cb.equal(
                root.get("username"),
                name);
}

static Specification<Member>
        teamNameEq(String name) {
    return (root, query, cb) -> {
        if (name == null) return null;
        Join<Member, Team> t =
            root.join("team");
        return cb.equal(
            t.get("name"), name);
    };
}
```

```java
List<Member> result = memberRepository
    .findAll(usernameEq(username)
        .and(teamNameEq(teamName)));
```

```sql
-- 둘 다 값이 있을 때
select m.* from member m
  join team t on t.id = m.team_id
 where m.username = ?
   and t.name = ?
-- username이 null일 때
select m.* from member m
  join team t on t.id = m.team_id
 where t.name = ?
```

```
usernameEq(..)    teamNameEq(..)
      │                 │
      └────── and ──────┘
               │
               ▼
      새 Specification
   (null 조건은 건너뛴다)
```

명세는 **컴포지트 패턴**이다. `and()`, `or()`는 두 명세를 받아 새 명세를 돌려주므로, 작은 조건을 조립해 큰 조건을 만든다. `toPredicate()`가 `null`을 돌려주면 "조건 없음"으로 취급되어 조합에서 빠진다. 입력값이 비어 있으면 `null`을 돌려주는 명세를 만들어 두면, 화면의 검색 조건을 문자열 조립 없이 조합할 수 있다. [Chapter 12](../12-object-oriented-query) 6.1절의 문자열 조립 문제가 이렇게 풀린다.

대가는 Criteria 그 자체다. 12장 6.2절에서 본 장황함이 그대로 있고 `root.get("username")`의 문자열은 컴파일러가 검사하지 못한다. 조건 몇 개를 재사용하는 정도라면 명세가 쓸 만하지만, 조인과 프로젝션이 섞인 동적 쿼리라면 실무에서는 QueryDSL(8절)을 고른다.

---

## 6. 사용자 정의 리포지토리 구현

메서드 이름으로도 `@Query`로도 만들기 어려운 쿼리가 있다. 엔티티 매니저나 QueryDSL을 직접 써야 하는 경우다. 그렇다고 리포지토리 인터페이스를 직접 구현하면 `JpaRepository`의 공통 메서드까지 전부 구현해야 한다. 스프링 데이터 JPA는 **필요한 메서드만** 직접 구현해 끼워 넣는 길을 열어 둔다.

```java
// 1. 직접 구현할 메서드의 인터페이스
public interface
        MemberRepositoryCustom {
    List<Member> search(String username,
                        Integer minAge);
}
```

```java
// 2. 구현: 인터페이스 이름 + Impl
public class MemberRepositoryCustomImpl
    implements MemberRepositoryCustom {

    @PersistenceContext
    private EntityManager em;

    @Override
    public List<Member> search(
            String username,
            Integer minAge) {
        // 엔티티 매니저든 QueryDSL이든
        // 쓴다. 구현 예는 8.2절
    }
}
```

```java
// 3. 리포지토리가 함께 상속한다
public interface MemberRepository
  extends JpaRepository<Member, Long>,
    MemberRepositoryCustom {
}

memberRepository.search("kim", 20);
```

스프링 데이터는 리포지토리가 상속한 인터페이스 가운데 `MemberRepositoryCustom`처럼 구현이 필요한 것을 보면, 같은 이름에 `Impl`을 붙인 클래스를 찾아 빈으로 등록한다. 그리고 2.2절의 프록시가 `search()` 호출을 그 구현 클래스로 보낸다. 공통 메서드는 여전히 `SimpleJpaRepository`가, 쿼리 메서드는 만들어 둔 쿼리가 맡는다. 이렇게 리포지토리 하나를 여러 구현 조각으로 조립하는 것을 **프래그먼트**라 한다. 사용자 정의 인터페이스를 여러 개 상속해 조각을 더 붙일 수도 있다.

원서는 리포지토리 인터페이스 이름에 `Impl`을 붙이는 방식(`MemberRepositoryImpl`)을 소개하는데, 기존 코드와의 호환을 위해 지금도 동작한다. 새로 만든다면 위처럼 사용자 정의 인터페이스 이름에 `Impl`을 붙이는 프래그먼트 방식을 쓴다. 접미사는 `@EnableJpaRepositories(repositoryImplementationPostfix = ...)`로 바꿀 수 있지만 관례를 따르는 편이 낫다.

{{< callout type="info" >}}
사용자 정의 구현이 늘어나 화면마다 다른 복잡한 조회가 리포지토리에 쌓이기 시작하면, 그런 조회는 `MemberQueryRepository` 같은 별도 클래스로 떼어 내는 편이 낫다. 엔티티를 저장하고 찾는 핵심 리포지토리와 특정 화면을 위한 조회 쿼리는 바뀌는 이유가 다르다. 평범한 `@Repository` 클래스에 엔티티 매니저나 `JPAQueryFactory`를 주입받아 쓰면 된다.
{{< /callout >}}

---

## 7. Web 확장

스프링 데이터는 스프링 MVC 컨트롤러에서 바로 쓸 수 있는 기능 두 가지를 준다. 식별자를 엔티티로 바꿔 주는 **도메인 클래스 컨버터**와, 요청 파라미터를 `Pageable`로 바꿔 주는 **페이징·정렬 인자 해석기**다.

### 7.1 설정

스프링 부트는 자동 설정이 둘 다 등록한다. 부트 없이 쓴다면 설정 클래스에 `@EnableSpringDataWebSupport`를 붙인다.

```java
@Configuration
@EnableWebMvc
@EnableSpringDataWebSupport
public class WebAppConfig {
}
```

그러면 `DomainClassConverter`와 `PageableHandlerMethodArgumentResolver`, `SortHandlerMethodArgumentResolver`가 등록된다.

### 7.2 도메인 클래스 컨버터

```java
@GetMapping("/members/{id}")
public String detail(
    @PathVariable("id") Member member,
    Model model) {
    model.addAttribute("member",
        member);
    return "members/detail";
}
```

`/members/1`로 요청하면 컨버터가 그 엔티티의 리포지토리를 찾아 `findById(1)`을 호출하고, 결과를 `member` 파라미터에 넣는다. 컨트롤러에서 리포지토리를 부르는 한 줄이 사라진다.

편리하지만 이렇게 받은 엔티티는 **조회 용도로만** 쓴다. 컨트롤러에는 트랜잭션이 없다. OSIV를 끄면 이 엔티티는 준영속이라 지연 로딩이 실패하고 수정은 사라진다. OSIV가 켜져 있으면([Chapter 03](../03-persistence-context) 5.2절) 컨텍스트는 살아 있지만 트랜잭션이 없어 플러시되지 않는다. 문제는 그 뒤다. 같은 요청 안에서 다른 서비스의 트랜잭션이 커밋되면 **그때 함께 플러시된다.** OSIV의 영속성 컨텍스트를 그 트랜잭션도 같이 쓰기 때문이다. 컨트롤러에서 화면 표시용으로 이름을 잠깐 바꿨을 뿐인데, 뒤이어 호출한 서비스가 커밋되면서 그 이름이 DB에 저장된다. 수정은 언제나 서비스에서 식별자로 다시 조회해서 한다.

### 7.3 페이징과 정렬 파라미터

```java
@GetMapping("/members")
public String list(Pageable pageable,
                   Model model) {
    Page<MemberDto> page = memberService
        .findMembers(pageable);
    model.addAttribute("members",
        page.getContent());
    return "members/memberList";
}
```

```
/members?page=1&size=5
        &sort=username,desc&sort=age
→ 1번 페이지(두 번째), 5건씩
  username 내림차순, age 오름차순
```

컨트롤러 파라미터에 `Pageable`을 두면 요청 파라미터로 `PageRequest`가 만들어진다.

| 파라미터 | 뜻 | 기본값 | 왜 알아야 하나 |
|:---------|:---|:-------|:---------------|
| `page` | 현재 페이지 | `0` | 0부터 센다. 음수는 0으로 바뀐다 |
| `size` | 한 페이지 건수 | `20` | 최대 2000이다. 더 크게 요청해도 2000으로 잘린다. 요청 하나로 테이블 전체를 읽지 못하게 막는다 |
| `sort` | `속성,방향` | 정렬 없음 | 여러 번 줄 수 있다. 방향을 생략하면 오름차순이다 |

기본값은 파라미터에 `@PageableDefault`를 붙여 바꾼다. 요청 파라미터가 있으면 그것이 우선한다.

```java
public String list(
    @PageableDefault(size = 12,
        sort = "username",
        direction = Sort.Direction.DESC)
    Pageable pageable) { ... }
```

한 화면에 페이징이 둘이면 `@Qualifier`로 접두사를 붙여 구분한다. 요청 파라미터는 `{접두사}_page`, `{접두사}_size` 모양이 된다.

```java
public String list(
    @Qualifier("member") Pageable mp,
    @Qualifier("order") Pageable op) {
    ...
}
// ?member_page=2&order_page=7
```

페이지를 1부터 받고 싶으면 부트에서는 `spring.data.web.pageable.one-indexed-parameters=true`를 준다. 부트 없이 쓴다면 `PageableHandlerMethodArgumentResolverCustomizer` 빈을 등록하고 그 안에서 `setOneIndexedParameters(true)`를 호출한다. 해석기를 따로 빈으로 등록하는 것만으로는 `@EnableSpringDataWebSupport`가 만든 해석기가 바뀌지 않는다. 이 설정은 **요청 파라미터의 해석만** 바꾼다. `page=1`이 0번 페이지가 될 뿐, 응답에 담기는 `Page.getNumber()`는 여전히 0부터라서 화면에 내보낼 때 1을 더해야 한다.

{{< callout type="warning" >}}
`Page`를 REST API 응답으로 그대로 JSON 직렬화하면, 스프링 데이터 3.3부터는 `PageImpl`의 JSON 구조가 보장되지 않는다는 경고 로그가 찍힌다. 내부 구현 클래스의 필드가 그대로 노출되기 때문이다. `@EnableSpringDataWebSupport(pageSerializationMode = VIA_DTO)`(부트에서는 `spring.data.web.pageable.serialization-mode=via-dto`)로 안정된 형태로 바꾸거나, 필요한 페이지 정보를 직접 DTO에 담아 내보낸다.
{{< /callout >}}

---

## 8. 스프링 데이터 JPA와 QueryDSL

[Chapter 12](../12-object-oriented-query) 6.3절에서 동적 쿼리의 실무 선택은 QueryDSL이라고 했다. 스프링 데이터 JPA는 QueryDSL과 함께 쓰는 방법을 두 가지 준다.

### 8.1 QuerydslPredicateExecutor

```java
public interface MemberRepository
  extends JpaRepository<Member, Long>,
    QuerydslPredicateExecutor<Member> {
}

QMember member = QMember.member;
Iterable<Member> result =
    memberRepository.findAll(
        member.username.contains("kim")
            .and(member.age
                .between(20, 30)));
```

리포지토리가 `QuerydslPredicateExecutor`를 상속하면 QueryDSL의 조건식(`Predicate`)을 받는 `findAll`, `count`, `exists`가 생기고, 스프링 데이터의 페이징과 정렬도 함께 쓸 수 있다. 명세의 Criteria 자리를 QueryDSL이 대신하는 셈이다.

한계가 분명하다. 조건만 넘기므로 **조인과 페치 조인을 걸 수 없다.** 경로 표현식에 따른 묵시적 조인만 가능하다. 그리고 QueryDSL의 `Predicate`가 서비스 계층까지 올라와, 서비스가 쿼리 기술에 묶인다. 단순한 조회에는 편하지만 실무의 복잡한 조회에는 부족하다.

### 8.2 사용자 정의 리포지토리에서 JPAQueryFactory 쓰기

QueryDSL의 기능을 전부 쓰려면 `JPAQueryFactory`를 직접 쓴다. 원서는 이때 스프링 데이터의 `QuerydslRepositorySupport`를 상속하는 방법을 소개한다. 엔티티 매니저 주입과 `getQuerydsl().applyPagination()` 같은 도움을 주지만, QueryDSL 4 이전에 만들어진 클래스라 쿼리를 `from()`으로 시작하게 되어 있다. `select`부터 쓰는 지금의 `JPAQueryFactory`와는 결이 다르고, 부모 클래스를 상속하고 생성자에서 엔티티 클래스를 넘겨야 한다는 제약도 붙는다. 그래서 지금은 6절의 사용자 정의 리포지토리에서 `JPAQueryFactory`를 직접 쓰는 방식이 일반적이다.

```java
public class MemberRepositoryCustomImpl
    implements MemberRepositoryCustom {

    private final JPAQueryFactory query;

    public MemberRepositoryCustomImpl(
            EntityManager em) {
        this.query =
            new JPAQueryFactory(em);
    }

    @Override
    public List<Member> search(
            String username,
            Integer minAge) {
        return query
            .selectFrom(member)
            .join(member.team, team)
            .fetchJoin()
            .where(usernameEq(username),
                   ageGoe(minAge))
            .fetch();
    }

    private BooleanExpression
            usernameEq(String name) {
        return name == null ? null
            : member.username.eq(name);
    }

    private BooleanExpression
            ageGoe(Integer age) {
        return age == null ? null
            : member.age.goe(age);
    }
}
```

`member`, `team`은 `QMember.member`, `QTeam.team`을 정적 임포트한 것이다. `where()`에 여러 조건을 쉼표로 넘기면 `and`로 묶이고, `null`인 조건은 무시된다. 5절의 명세가 `null`을 돌려 조건을 빼던 것과 같은 아이디어를, 훨씬 짧고 타입 안전하게 쓸 수 있다. 페치 조인과 DTO 프로젝션도 마음대로 쓴다. 바깥에서는 여전히 `memberRepository.search(...)` 한 줄이다.

페이징이 필요하면 내용 쿼리에 `offset(pageable.getOffset())`과 `limit(pageable.getPageSize())`를 걸고 count 쿼리는 따로 만든 뒤, 스프링 데이터의 `PageableExecutionUtils.getPage(content, pageable, countQuery::fetchOne)`로 `Page`를 만든다. count를 함수로 넘기면 4.7절에서 본 것처럼 첫 페이지가 덜 찼거나 비어 있지 않은 마지막 페이지일 때 count 쿼리를 건너뛴다.

{{< callout type="info" >}}
QueryDSL의 의존성과 Q타입 생성 설정은 [Chapter 12](../12-object-oriented-query) 6.3절의 주의 사항을 따른다. 스프링 부트 3 이상에서는 `jakarta.persistence`용으로 빌드된 QueryDSL이 필요하다. OpenFeign이 유지하는 포크(`io.github.openfeign.querydsl`)든 원조 QueryDSL 5의 `jakarta` 분류자든 패키지 이름은 `com.querydsl`이라, 이 절의 코드는 바뀌지 않는다.
{{< /callout >}}

---

## 핵심 정리

| 항목 | 핵심 | 왜 |
|:-----|:-----|:---|
| 리포지토리 인터페이스 | 선언만 하면 시작할 때 프록시가 구현한다 | 공통 메서드, 쿼리 메서드, 직접 구현을 프록시가 나눠 맡긴다 |
| `SimpleJpaRepository` | 공통 메서드의 구현. 안은 엔티티 매니저 호출 | 앞 장의 규칙이 이름만 바뀐 채 그대로 적용된다 |
| 트랜잭션 | 공통 메서드에는 걸려 있고, 선언한 쿼리 메서드에는 없다 | 삭제·벌크·락 쿼리는 서비스의 트랜잭션 안에서 부른다 |
| `save()` | 새 엔티티면 `persist`, 아니면 `merge` | 직접 할당 식별자는 SELECT가 붙는다. `Persistable`이나 `@Version`으로 판단을 바꾼다 |
| 수정 | `save()` 없이 변경 감지 | 영속 엔티티는 커밋 때 UPDATE된다 |
| 메서드 이름 쿼리 | 이름이 WHERE와 ORDER BY가 된다 | 시작할 때 검증된다. 조건이 많거나 동적이면 다른 방법으로 |
| `@Query` | 이름 없는 Named 쿼리 | JPQL이면 시작할 때 검증된다. 네이티브 SQL의 오류는 실행할 때 드러난다 |
| `@EntityGraph` | JPQL 없이 페치 조인 | 공통 메서드와 이름 쿼리에도 그래프를 채운다. 조인 방식은 매핑에 따라 Hibernate가 고른다 |
| `@Modifying` | 벌크 연산. `clearAutomatically`, `flushAutomatically` | 컨텍스트를 거치지 않으니 비우고, 비우기 전에 내보낸다 |
| 반환 타입 | `Optional`, `Page`, `Slice`, 프로젝션 | 반환 타입이 결과 처리와 SELECT 절, count 여부를 정한다 |
| `Page`와 `Slice` | count 쿼리를 낸다 / 한 건을 더 읽는다 | 전체 페이지 수가 필요한지가 기준이다 |
| 명세 | Criteria 조건을 조립한다 | `null` 조건은 빠진다. 복잡해지면 QueryDSL |
| 사용자 정의 구현 | 인터페이스 + `Impl` 클래스를 리포지토리에 끼운다 | 필요한 메서드만 직접 구현한다 |
| 도메인 클래스 컨버터 | 식별자를 엔티티로 바꿔 준다 | 트랜잭션 밖의 엔티티이니 조회에만 쓴다 |
| QueryDSL | 사용자 정의 구현에서 `JPAQueryFactory` | 조인과 페치 조인까지 쓰면서 리포지토리 하나로 노출한다 |

{{< callout type="info" >}}
**용어 정리**
- **스프링 데이터 / 스프링 데이터 JPA**: 저장소마다 데이터 접근을 같은 모양으로 추상화하는 프로젝트 / 그중 JPA 모듈
- **리포지토리 프록시**: 리포지토리 인터페이스를 실행 중에 구현한 객체. 호출을 구현체, 쿼리, 사용자 정의 구현으로 나눠 보낸다
- **`SimpleJpaRepository`**: 공통 인터페이스의 기본 구현. `@Repository`, `@Transactional(readOnly = true)`가 붙어 있다
- **쿼리 메서드**: 이름, Named 쿼리, `@Query`로 쿼리를 정하는 리포지토리 메서드
- **`isNew` 판단**: `save()`가 `persist`와 `merge` 중 하나를 고르는 기준. `Persistable`이면 `isNew()`, 아니면 래퍼 타입 `@Version`, 그것도 없으면 식별자를 본다
- **`Persistable`**: 새 엔티티인지를 엔티티가 직접 알려 주는 인터페이스
- **엔티티 그래프(`@EntityGraph`)**: 쿼리와 함께 읽을 연관을 지정하는 JPA 표준 기능. JPQL 없는 페치 조인
- **`@Modifying`**: 쿼리를 `executeUpdate()`로 실행하게 하는 표시. 벌크 수정·삭제에 쓴다
- **프로젝션**: 엔티티 대신 필요한 속성만 담은 인터페이스나 DTO로 받는 조회
- **`Pageable` / `Page` / `Slice`**: 페이지 요청 / 전체 건수를 포함한 결과 / 다음 페이지 유무만 아는 결과
- **명세(Specification)**: 조합할 수 있는 조건(술어)을 Criteria로 표현한 객체
- **프래그먼트**: 리포지토리에 끼워 넣는 사용자 정의 구현 조각. 인터페이스 이름 + `Impl` 클래스
- **도메인 클래스 컨버터**: 요청의 식별자로 리포지토리를 조회해 엔티티를 넣어 주는 MVC 변환기
{{< /callout >}}
