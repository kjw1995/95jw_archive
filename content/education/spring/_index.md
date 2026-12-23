---
title: Spring
date: 2025-12-14
weight: 3
sidebar:
  open: false
---

스프링 프레임워크의 핵심 원리와 배치·시큐리티를 다룹니다.

---

## 핵심 원리

| 주제 | 설명 |
|:-----|:-----|
| [SOLID 원칙](01-spring-core-solid) | 역할과 구현의 분리, SOLID, 제어의 역전과 주입 |
| [컨테이너와 빈](02-spring-container-bean) | 설정이 빈이 되는 과정, 이름과 타입으로 찾기 |
| [싱글톤](03-spring-singleton-container) | 하나를 함께 쓰는 까닭, 무상태, @Configuration의 프록시 |
| [컴포넌트 스캔](04-spring-component-scan) | 표시를 찾아 등록하기, 범위와 필터, 이름 충돌 |
| [의존관계 주입](05-spring-dependency-injection) | 받는 자리, 하나로 좁히기, 순환 의존 |
| [빈 생명주기](06-spring-bean-lifecycle) | 준비와 정리의 때, 콜백을 적는 세 방법과 차례 |
| [빈 스코프](07-spring-bean-scope) | 같은 객체를 돌려주는 범위, 쓸 때 찾기, 스코프 프록시 |
| [SpEL](08-spring-spel) | 문자열로 적은 식, 문맥, 치환과 표현식 |

---

## Spring Batch

| 주제 | 설명 |
|:-----|:-----|
| [배치 소개](batch/spring-batch-intro) | 배치 처리 개념과 아키텍처 |
| [핵심 개념](batch/spring-batch-core) | Job, Step, 실행 메커니즘 |

---

## Spring Security

| 주제 | 설명 |
|:-----|:-----|
| [오늘날의 보안](security/01-security-today) | 보안 개념, 취약성, 아키텍처별 보안 설계 |
| [안녕! 스프링 시큐리티](security/02-hello-spring-security) | 기본 구성, UserDetailsService, PasswordEncoder |
