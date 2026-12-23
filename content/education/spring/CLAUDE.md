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
- frontmatter: title, description, summary, date, weight, aliases, draft, toc 포함
- 개념과 원리만 쓴다. 콘솔 출력, 예외 메시지, 버전과 연혁, 다른 장 참조, 권장 사항, 체크리스트, 참고 자료 목록은 넣지 않는다
- 도입에 이 장의 원리 셋을 굵게 세우고, 각 절에서 되짚는다
- 표에는 모두 "왜" 열을 둔다. 좌측 정렬 `|:--|`
- 코드 블록: 폭 40칸 이내(한글 2칸). 자바는 2칸 들여쓰기, import와 접근 제어자는 줄이되 뜻이 있는 public은 남긴다
- 다이어그램: `text` 태그, `│ ▼ ▶`와 박스 문자만 사용
- callout은 info와 warning만 사용
- 문서 끝은 "핵심 정리" 표와 "용어 정리" info callout
