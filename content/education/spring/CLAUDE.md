source: "스프링 핵심 원리 기본편 (김영한)"
naming: {nn}-spring-kebab-case.md (01부터, weight와 같은 번호)
title_format: "{NN}. 제목" (예: "01. 스프링 핵심 개념과 SOLID 원칙")
style_ref: 02-spring-container-bean.md

# 참고사항
- 파일명은 번호와 spring- 접두사 사용. 번호를 붙이기 전 주소는 frontmatter의 aliases로 넘긴다
- 08-spring-spel.md 는 SpEL 관련
- weight는 _index 순서대로 1부터 순차 (SOLID=1 … SpEL=8)
- batch/ 서브디렉토리는 Spring Batch 관련 (해당 CLAUDE.md 참고)
- security/ 서브디렉토리는 별도 소스 (해당 CLAUDE.md 참고)

# 스타일 컨벤션 (8개 핵심 챕터 공통)
- frontmatter: title·description·summary·date·weight·draft·toc 포함
- 테이블: 좌측 정렬 `|:--|` (단일 기호 컬럼만 가운데)
- 다이어그램: 코드 블록, 폭 40자 이내 (한글 2칸), 거대 박스 지양
- 개념 설명에 "왜 필요한가" + Hextra callout(info/warning) 적극 사용
- 문서 말미에 정리 표 + 체크리스트 + 참고 자료 섹션
