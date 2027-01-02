---
title: "JPA"
date: 2025-12-17
weight: 5
sidebar:
  open: false
---

ORM과 영속성 컨텍스트를 다룹니다.

---

| 주제 | 설명 |
|:-----|:-----|
| [JPA 소개](01-jpa-intro) | 옮겨 적는 코드, 매핑, 영속성 컨텍스트 |
| [JPA 시작](02-jpa-start) | 엔티티 매핑, 엔티티 매니저, 트랜잭션, JPQL |
| [영속성 컨텍스트](03-persistence-context) | 같은 엔티티에 같은 객체, 변경 감지, 플러시, 범위 |
| [엔티티 생명주기](04-entity-lifecycle) | 비영속, 영속, 준영속, 삭제와 persist, merge, remove, detach |
| [영속성 특징](05-persistence-features) | find와 쿼리가 돌려주는 객체, 쓰기 지연, SQL의 순서, 변경 감지 |
| [플러시](06-flush-and-detached) | 플러시가 하는 일과 일어나는 때, 플러시 모드, 떼어 내기, 병합 |
| [엔티티 매핑](07-entity-mapping) | 매핑의 기본값, 엔티티 클래스의 조건, 필드와 컬럼, 기본 키 전략, 스키마 생성 |
| [연관관계](08-various-relationships) | 참조와 외래 키, 단방향과 양방향, 관계의 주인, 일대일, 다대다와 조인 테이블 |
| [고급 매핑](09-advanced-mapping) | 상속 매핑의 세 전략, 매핑만 물려주는 부모 클래스, 복합 키, 식별 관계, 조인 테이블과 보조 테이블 |
| [프록시](10-proxy-loading) | 읽지 않은 상태와 프록시, 즉시 로딩과 지연 로딩, 떼어 낸 뒤에 쓸 수 있는 상태, 영속성 전이, 고아 객체 제거 |
| [값 타입](11-value-types) | 엔티티와 값, 임베디드 클래스, 불변 객체, 값의 비교, 값 타입 컬렉션 |
| [객체지향 쿼리](12-object-oriented-query) | JPQL, 페치 조인, QueryDSL |
| [웹 애플리케이션 제작](13-web-application) | 스프링 + JPA 프로젝트 구성 |
| [스프링 데이터 JPA](14-spring-data-jpa) | 공통 인터페이스, 쿼리 메서드 |
