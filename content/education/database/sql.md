---
title: "데이터베이스 언어 SQL"
date: 2025-12-25
weight: 7
---

[관계 데이터 연산](../relational-operation)에서 질의를 관계 대수의 식과 관계 해석의 조건으로 적어 봤다. 그 질의를 실제 DBMS에 건네는 언어가 SQL이다. 이 장은 테이블을 만드는 데이터 정의어(DDL)에서 시작해, 데이터를 검색하고 바꾸는 데이터 조작어(DML), 질의에 이름을 붙이는 뷰, 검색을 빠르게 하는 인덱스, 행을 합치지 않고 계산하는 윈도 함수, 프로그램 안에서 SQL을 쓰는 삽입 SQL까지 본다. 원리는 셋이다. 첫째, **SQL은 무엇을 원하는지만 적는다.** 어느 인덱스를 탈지, 어느 테이블부터 이을지는 적지 않는다. 그것은 DBMS의 옵티마이저가 정한다. 그래서 같은 결과를 내는 질의를 여러 모양으로 쓸 수 있고, 인덱스를 더해도 질의는 그대로다. 대신 옵티마이저가 인덱스를 쓸 수 있는 모양으로 적어야 빠르다. 둘째, **`SELECT` 문의 절은 쓰는 순서가 아니라 정해진 순서로 계산되고, 각 절은 앞 절이 넘긴 결과만 본다.** `FROM`이 테이블을 모으고, `WHERE`가 행을 고르고, `GROUP BY`가 묶고, `HAVING`이 그룹을 고른 뒤에야 `SELECT`가 열을 계산한다. 별칭을 `WHERE`에서 못 쓰는 이유, 집계 함수를 `WHERE`에 못 쓰는 이유, 윈도 함수의 결과로 행을 고르려면 질의를 한 겹 감싸야 하는 이유가 모두 이 순서에서 나온다. 셋째, **SQL의 테이블은 멀티셋이고 값에는 `NULL`이 있다.** 관계 대수에서 비켜난 이 두 지점이 앞 장에서는 연산자의 결과를 바꿨고, 이 장에서는 집계 함수, 부속 질의, 수정 문의 결과를 바꾼다. 절마다 `NULL`이 닿는 자리를 짚는다.

## 1. SQL의 개념

SQL(Structured Query Language)은 관계 데이터베이스의 표준 질의 언어다. 1974년 IBM의 System R 프로젝트에서 SEQUEL이라는 이름으로 나왔고, 1986년 ANSI, 1987년 ISO 표준이 됐다. 이름에 질의(query)가 들어 있지만 검색만 하는 언어는 아니다. 테이블을 만들고, 데이터를 바꾸고, 권한을 주는 일까지 모두 SQL 문장으로 한다. [데이터베이스 시스템](../db-system)에서 본 네 분류 가운데 이 장은 DDL과 DML을 다룬다.

| 분류 | 하는 일 | 대표 명령 | 다루는 곳 |
|:---|:---|:---|:---|
| DDL (데이터 정의어) | 테이블, 뷰, 인덱스를 만들고 바꾸고 지운다 | `CREATE`, `ALTER`, `DROP` | 2절, 7절, 8절 |
| DML (데이터 조작어) | 행을 검색, 삽입, 수정, 삭제한다 | `SELECT`, `INSERT`, `UPDATE`, `DELETE` | 3절부터 6절, 9절 |
| DCL (데이터 제어어) | 권한을 주고 회수한다 | `GRANT`, `REVOKE` | [보안과 권한 관리](../security-authorization) |
| TCL (트랜잭션 제어어) | 여러 문장을 한 작업으로 확정하거나 취소한다 | `COMMIT`, `ROLLBACK` | [회복과 병행 제어](../recovery-concurrency) |

### 표준과 방언

표준은 몇 년마다 개정되며 기능을 더해 왔다. 이 장에서 쓰는 문법이 언제 들어왔는지 보면 제품마다 지원이 다른 이유도 짐작이 간다.

| 표준 | 더해진 것 | 이 장에서 |
|:---|:---|:---|
| SQL-86, SQL-89 | 첫 표준. 질의와 테이블 정의, 외래 키 같은 무결성 제약(89) | 전체 |
| SQL-92 | `JOIN ... ON`과 외부 조인, `CASE`, `CAST` | 3.2, 4절 |
| SQL:1999 | 재귀 질의(`WITH RECURSIVE`), 트리거, `BOOLEAN` | 5.4 |
| SQL:2003 | 윈도 함수, `MERGE` | 6.4, 9절 |
| SQL:2008 | `TRUNCATE`, `FETCH FIRST` | 2.3, 3.4 |
| SQL:2016 이후 | JSON, 속성 그래프 질의(2023) | - |

제품은 표준을 다 따르지 않고 자기 문법을 더한다. 이를 방언(dialect)이라 한다. Oracle은 12c에서야 `FETCH FIRST`로 상위 n행을 자를 수 있게 됐고, MySQL에는 지금도 `FULL OUTER JOIN`이 없으며, SQLite는 `ALTER TABLE`로 제약조건을 더할 수 없다. 이 장은 표준 문법으로 쓰고, 제품마다 다른 곳은 그때그때 짚는다.

### 무엇을 원하는지만 적는다

첫째 원리다. [데이터베이스 시스템](../db-system)에서 SQL을 비절차적 언어라 했다. "DB101을 들은 학생의 이름"을 SQL로 적을 때 학생부터 읽을지 수강부터 읽을지, 인덱스를 탈지는 적지 않는다. 같은 질의를 `JOIN`으로도, `IN`으로도, `EXISTS`로도 쓸 수 있고, 옵티마이저는 그것들을 관계 대수 식으로 바꾼 뒤 결과가 같은 식 가운데 가장 싼 것을 고른다([관계 데이터 연산](../relational-operation)의 8절). 그렇다고 모양이 아무래도 좋은 것은 아니다. 열에 함수를 씌운 조건처럼 옵티마이저가 인덱스를 쓸 수 없는 모양이 있고(8.3), 결과 자체가 달라지는 모양도 있다. 이 장의 함정 대부분이 후자다.

## 2. 데이터 정의: DDL

### 2.1 CREATE TABLE

```sql
CREATE TABLE 테이블 (
  열 타입 [DEFAULT 값]
         [열 제약조건 ...],
  ...
  [CONSTRAINT 이름]
    테이블 제약조건,
  ...
);
```

이 장의 예제 테이블 넷을 만들면서 문법을 본다. [관계 데이터 모델](../relational-model)의 학과·학생·과목·수강과 같고, 수강에는 성적 대신 점수를 둔다. SQL 문은 세미콜론(;)으로 끝을 표시하고, `CREATE TABLE`, `NOT NULL` 같은 키워드는 대소문자를 가리지 않는다. 작은따옴표 안의 값은 다르다. `'CS'`와 `'cs'`가 같은지는 정렬 규칙(collation)이 정하는데, H2, SQLite, PostgreSQL, Oracle은 다르게 보고 MySQL과 SQL Server의 기본 설정은 같게 본다.

```sql
CREATE TABLE 학과 (
    학과코드 CHAR(2)     PRIMARY KEY,
    학과명   VARCHAR(50) NOT NULL
);

CREATE TABLE 학생 (
    학번     CHAR(5)     PRIMARY KEY,
    이름     VARCHAR(50) NOT NULL,
    학년     INT         DEFAULT 1
                         NOT NULL,
    학과코드 CHAR(2),
    CONSTRAINT chk_학생_학년
      CHECK (학년 BETWEEN 1 AND 4),
    CONSTRAINT fk_학생_학과
      FOREIGN KEY (학과코드)
      REFERENCES 학과 (학과코드)
      ON DELETE SET NULL
);

CREATE TABLE 과목 (
    과목번호 CHAR(5)     PRIMARY KEY,
    과목명   VARCHAR(50) NOT NULL
                         UNIQUE,
    학점     INT         NOT NULL
      CHECK (학점 > 0)
);

CREATE TABLE 수강 (
    학번     CHAR(5),
    과목번호 CHAR(5),
    점수     INT
      CHECK (점수 BETWEEN 0 AND 100),
    CONSTRAINT pk_수강
      PRIMARY KEY (학번, 과목번호),
    CONSTRAINT fk_수강_학생
      FOREIGN KEY (학번)
      REFERENCES 학생 (학번),
    CONSTRAINT fk_수강_과목
      FOREIGN KEY (과목번호)
      REFERENCES 과목 (과목번호)
);
```

제약조건은 두 자리에 쓸 수 있다. 열 정의 바로 뒤에 붙이면 열 제약, 열 정의들 아래에 따로 적으면 테이블 제약이다. 열 하나에 걸리는 규칙은 어느 쪽이든 되지만, 여러 열에 걸리는 규칙은 테이블 제약으로만 쓸 수 있다. 수강의 기본키 `(학번, 과목번호)`가 그렇다. 학번 옆에 `PRIMARY KEY`를 붙이고 과목번호 옆에 또 붙이면 기본키가 둘이라는 뜻이 되어 거부된다.

수강의 점수에 `NOT NULL`이 없는 것은 일부러다. 수강 신청을 했지만 아직 점수가 나오지 않은 행을 `NULL`로 둔다. 이 `NULL` 하나가 3절의 집계와 9절의 순위에서 결과를 바꾼다.

### 데이터 타입

| 타입 | 담는 값 | 예 | 주의 |
|:---|:---|:---|:---|
| `INT`, `INTEGER` | 정수 | 학년, 점수 | 약 ±21억까지. 더 크면 `BIGINT` |
| `SMALLINT` | 작은 정수 | 학년 | 약 ±3만 2천까지 |
| `CHAR(n)`, `CHARACTER(n)` | 고정 길이 문자열 | 학과코드 `CHAR(2)` | 짧은 값은 공백으로 채워 n자로 저장한다. 길이가 늘 같은 코드에 쓴다 |
| `VARCHAR(n)`, `CHARACTER VARYING(n)` | 가변 길이 문자열 | 이름 `VARCHAR(50)` | n이 글자 수인지 바이트 수인지 제품마다 다르다 |
| `NUMERIC(p, s)`, `DECIMAL(p, s)` | 정확한 십진 소수 (전체 p자리, 소수 s자리) | 금액 `NUMERIC(12, 2)` | 십진 계산이 그대로 맞는다 |
| `REAL`, `DOUBLE PRECISION` | 근사 실수 (이진 부동소수점) | 측정값 | 0.1 + 0.2가 0.3이 아니다. 돈에 쓰지 않는다 |
| `FLOAT(n)` | 근사 실수. n은 이진 정밀도(비트 수) | 측정값 | PostgreSQL과 MySQL은 n이 24 이하면 `REAL`, 25 이상이면 `DOUBLE PRECISION`으로 만든다 |
| `DATE`, `TIME`, `TIMESTAMP` | 날짜, 시각, 날짜와 시각 | 수강 신청일 | MySQL과 SQL Server는 `DATETIME`이라는 이름도 쓴다 |
| `BOOLEAN` | 참, 거짓, `NULL` | 휴학 여부 | Oracle은 23ai 전까지 열 타입으로 없었고, SQL Server는 `BIT`를 쓴다 |

근사 실수와 정확한 소수의 차이는 한 줄로 드러난다.

```sql
-- 0.30000000000000004 | 0.3
SELECT CAST(0.1 AS DOUBLE PRECISION)
     + CAST(0.2 AS DOUBLE PRECISION),
       CAST(0.1 AS DECIMAL(3, 1))
     + CAST(0.2 AS DECIMAL(3, 1));
```

0.1은 이진수로 정확히 나타낼 수 없어서 `DOUBLE PRECISION`의 합은 0.3에서 조금 어긋나고, `= 0.3` 비교는 거짓이 된다. `DECIMAL`은 십진수 그대로 계산해서 0.3이다. 단, SQLite는 `DECIMAL`로 선언한 열도 실수로 저장하므로 둘 다 앞의 값이 나온다. 돈을 다룬다면 SQLite에서는 원 단위 정수로 저장하는 편이 안전하다.

{{< callout type="warning" >}}
`VARCHAR(n)`의 n은 MySQL과 PostgreSQL에서는 글자 수지만, Oracle의 `VARCHAR2(n)`은 기본이 바이트 수다. UTF-8에서 한글 한 글자는 3바이트라서 `VARCHAR2(10)`에는 한글이 세 글자까지만 들어간다. 이름 열을 옮겨 왔더니 긴 이름이 잘려 오류가 난다면 이것부터 본다. Oracle에서는 `VARCHAR2(10 CHAR)`처럼 단위를 적어 준다. Oracle은 정수와 소수를 모두 `NUMBER(p, s)`로 저장하고, `NUMERIC`이나 `DECIMAL`로 선언해도 `NUMBER`로 바꾼다. Oracle의 `DATE`는 시각까지 담으므로 3.3의 `BETWEEN` 함정이 `DATE` 열에서도 그대로 일어난다.
{{< /callout >}}

### 제약조건

제약조건이 지키는 규칙과 삭제·수정 옵션의 동작은 [관계 데이터 모델](../relational-model)의 6절, 7절에서 봤다. 여기서는 문법만 모은다.

| 제약 | 예 | 지키는 규칙 | 쓸 때 볼 것 |
|:---|:---|:---|:---|
| `NOT NULL` | `이름 VARCHAR(50) NOT NULL` | 값이 반드시 있다 | 열 제약으로만 쓴다 |
| `UNIQUE` | `과목명 ... UNIQUE` | 값이 겹치지 않는다 (대체키) | `NULL`은 여럿 허용하는 제품이 많다 |
| `PRIMARY KEY` | `PRIMARY KEY (학번, 과목번호)` | `NOT NULL`이면서 `UNIQUE`, 테이블에 하나 | 여러 열이면 테이블 제약으로 쓴다 |
| `FOREIGN KEY` | `FOREIGN KEY (학번) REFERENCES 학생 (학번)` | 가리키는 값이 실제로 있다 | `ON DELETE`, `ON UPDATE`로 삭제·수정 규칙을 함께 정한다 |
| `CHECK` | `CHECK (점수 BETWEEN 0 AND 100)` | 조건이 거짓이 아니다 | `NULL`이면 UNKNOWN이라 통과한다 |
| `DEFAULT` | `학년 INT DEFAULT 1` | 값을 주지 않으면 기본값 | 제약은 아니지만 함께 쓴다. 표준과 Oracle은 `NOT NULL`보다 앞에 둔다 |

`NOT NULL`을 적지 않은 열은 `NULL`을 받는다. 기본키는 테이블에 하나뿐이지만 `UNIQUE`, `FOREIGN KEY`, `CHECK`는 여럿 둘 수 있다. 기본키 없이도 테이블은 만들어지지만 똑같은 행이 두 번 들어가도 막을 수 없으니([관계 데이터 모델](../relational-model) 4절) 기본키는 되도록 둔다. 표준에서 `PRIMARY KEY`는 `NOT NULL`을 품고 있지만 SQLite는 예외라, 위의 수강을 SQLite에서 만들면 학번이나 과목번호가 `NULL`인 행이 들어간다. SQLite에서는 기본키 열에도 `NOT NULL`을 적는다.

`CONSTRAINT 이름`은 빼도 된다. 그러면 DBMS가 이름을 지어 붙이는데, 그 이름은 아무 뜻이 없다. 위 정의에서 학년의 `CHECK`에는 이름을 붙였고 점수의 `CHECK`에는 붙이지 않았다. 둘을 어기는 문장(6절)을 H2에서 실행하면 오류가 이렇게 나온다.

```text
학년을 5로 (이름 있음)
 Check constraint violation:
 "CHK_학생_학년: "

점수를 105로 (이름 없음)
 Check constraint violation:
 "CONSTRAINT_18: "
```

앞의 것은 메시지만 보고 무엇을 어겼는지 안다. 뒤의 것은 데이터 사전을 뒤져야 안다. 제약조건을 지우거나 잠시 끌 때도 이름으로 가리키므로(2.2), 이름은 처음부터 붙이는 편이 낫다. `pk_테이블`, `fk_테이블_참조테이블`, `chk_테이블_열`처럼 규칙을 정해 두면 이름만으로 어디에 걸린 무엇인지 보인다.

### 2.2 ALTER TABLE

이미 있는 테이블의 구조를 바꾼다.

```sql
-- 열 추가
ALTER TABLE 학생
  ADD 입학년도 INT
      DEFAULT 2023 NOT NULL;

-- 열 삭제
ALTER TABLE 학생
  DROP COLUMN 입학년도;

-- 제약조건 추가
ALTER TABLE 과목
  ADD CONSTRAINT chk_과목_학점
      CHECK (학점 BETWEEN 1 AND 4);

-- 제약조건 삭제
ALTER TABLE 과목
  DROP CONSTRAINT chk_과목_학점;
```

`CREATE TABLE`과 다른 점은 테이블에 이미 행이 있다는 것이다. 새 규칙은 기존 행에도 적용되므로, 기존 행이 어기는 변경은 거부된다.

```sql
-- 실패: 기존 4행의 연락처가 NULL
ALTER TABLE 학생
  ADD 연락처 VARCHAR(20) NOT NULL;

-- 실패: 이철수의 DB101이 70점
ALTER TABLE 수강
  ADD CONSTRAINT chk_수강_80
      CHECK (점수 >= 80);
```

`NOT NULL` 열을 더하려면 위의 입학년도처럼 `DEFAULT`를 함께 주어 기존 행을 채우거나, `NULL` 허용으로 더한 뒤 값을 채우고 `NOT NULL`을 건다. 제품마다 다른 점이 있다. SQLite는 테이블이 비어 있어도 `DEFAULT` 없는 `NOT NULL` 열 추가를 거부하고, 제약조건 추가(`ADD CONSTRAINT`)는 문법부터 없다. MySQL은 `DEFAULT` 없는 `NOT NULL` 열을 더하면 오류 대신 기존 행에 빈 문자열이나 0을 채운다. 오류가 나지 않았다고 의도대로 된 것은 아니다.

열 타입을 바꾸는 문법은 제품마다 다르다.

| 제품 | 이름을 `VARCHAR(100)`으로 늘리기 | 주의 |
|:---|:---|:---|
| 표준, PostgreSQL | `ALTER COLUMN 이름 SET DATA TYPE VARCHAR(100)` | 타입만 바뀐다 |
| MySQL | `MODIFY 이름 VARCHAR(100) NOT NULL` | 열 정의 전체를 다시 쓴다. `NOT NULL`을 빼면 `NULL` 허용이 된다 |
| Oracle | `MODIFY (이름 VARCHAR2(100))` | 적지 않은 속성은 그대로 둔다 |
| SQL Server | `ALTER COLUMN 이름 VARCHAR(100) NOT NULL` | `NOT NULL`을 빼면 `NULL` 허용이 된다 |

열을 지울 때(`DROP COLUMN`)는 그 열에 기대는 것이 있는지가 문제다. 학생의 학번은 기본키이고 수강의 외래 키가 가리킨다. 이 열을 지우는 문장에 세 DBMS가 모두 다르게 반응했다.

```sql
ALTER TABLE 학생
  DROP COLUMN 학번;
```

| DBMS | 결과 |
|:---|:---|
| PostgreSQL 18 | 거부. 수강의 외래 키가 이 열에 기댄다. `CASCADE`를 붙이면 그 외래 키도 함께 지운다 |
| SQLite 3.47 | 거부. 기본키 열은 지울 수 없다 |
| H2 2.3 | 실행된다. 수강의 외래 키도 경고 없이 사라져, 그 뒤로는 없는 학생의 수강이 들어간다 |

열을 지우기 전에는 그 열을 쓰는 제약조건, 뷰, 다른 테이블의 외래 키를 먼저 확인한다.

{{< callout type="warning" >}}
행이 많은 테이블에서 `ALTER TABLE`은 테이블 전체를 다시 쓰고, 그동안 다른 트랜잭션의 쓰기를 막을 수 있다. 어떤 변경이 곧바로 끝나고 어떤 변경이 테이블을 다시 쓰는지는 제품과 버전마다 다르다. 상수 `DEFAULT`로 열을 더하는 것은 PostgreSQL 11부터, MySQL 8.0부터 대개 곧바로 끝나지만, 열 타입을 바꾸는 것은 보통 다시 쓴다. 운영 중인 테이블이라면 문서를 확인하고 사용량이 적은 시간에 한다.
{{< /callout >}}

### 2.3 DROP TABLE과 TRUNCATE

`DROP TABLE`은 테이블 정의와 데이터를 함께 지운다. 다른 테이블이 외래 키로 가리키고 있으면 거부되므로 참조하는 쪽부터 지운다.

```sql
-- 거부: 학생이 학과를 참조한다
DROP TABLE 학과;

-- 참조하는 쪽부터
DROP TABLE 수강;
DROP TABLE 학생;
DROP TABLE 과목;
DROP TABLE 학과;
```

H2는 첫 문장에 `Cannot drop "학과" because "FK_학생_학과" depends on it`을 낸다. 막고 있는 것이 테이블 학생이 아니라 제약조건 `fk_학생_학과`라는 점을 보자. PostgreSQL의 `DROP TABLE 학과 CASCADE`, Oracle의 `DROP TABLE 학과 CASCADE CONSTRAINTS`는 그 제약조건을 함께 지운다. 학생의 행은 지우지 않는다. H2에서 `DROP TABLE 학과 CASCADE`를 실행하면 학과는 사라지고 학생의 학과코드에는 CS, BA가 그대로 남는다. 이제 아무것도 가리키지 않는 값이다.

| 문장 | 지우는 것 | 분류 | 되돌리기 | 왜 |
|:---|:---|:---|:---|:---|
| `DELETE FROM 수강` | 행 (`WHERE`로 고를 수 있다) | DML | `ROLLBACK`으로 된다 | 행마다 지우고 로그를 남긴다. 느리지만 트리거와 외래 키 규칙이 행마다 동작한다 |
| `TRUNCATE TABLE 수강` | 모든 행 | DDL | MySQL, Oracle은 자동 커밋이라 안 된다 | 저장 공간을 통째로 비워 빠르다. 행마다 하는 일이 없으니 다른 테이블이 참조하는 테이블에는 거부된다 |
| `DROP TABLE 수강` | 행과 테이블 정의 | DDL | MySQL, Oracle은 자동 커밋이라 안 된다 | 데이터 사전에서 테이블이 사라진다 |

PostgreSQL과 SQL Server는 트랜잭션 안에서 실행했다면 `TRUNCATE`와 `DROP`도 되돌릴 수 있다. SQLite에는 `TRUNCATE`가 없고, `WHERE` 없는 `DELETE`를 같은 방식으로 빠르게 처리한다. `TRUNCATE`가 DDL로 분류되는 이유는 [데이터베이스 시스템](../db-system)에서 봤다.

{{< callout type="warning" >}}
`CASCADE`는 문장마다 뜻이 다르다. `DROP TABLE 학과 CASCADE`는 학과를 가리키던 제약조건을 지울 뿐이지만, PostgreSQL의 `TRUNCATE 학과 CASCADE`는 학과를 참조하는 테이블까지 모두 비운다. 학생이 비워지고, 학생을 참조하는 수강도 비워진다. SQLite에도 함정이 있다. 외래 키 검사를 켠 SQLite는 `DROP TABLE` 전에 행을 모두 지우는 것처럼 처리해서, `ON DELETE SET NULL`이 걸린 예제에서 `DROP TABLE 학과`는 거부되지 않고 학생 네 명의 학과코드를 모두 `NULL`로 바꾼 뒤 학과를 지운다.
{{< /callout >}}

## 3. 데이터 검색: SELECT

### 예제 데이터

이 장의 질의는 모두 다음 데이터 위에서 실행한다. [관계 데이터 연산](../relational-operation)과 같은 학생 넷에, 수강에는 점수를 넣었다. 빈자리는 셋이다. 박민수는 학과가 `NULL`이고 수강 기록이 없다. 전자공학과(EE)에는 학생이 없다. 이철수의 OS201은 아직 점수가 없다(`NULL`).

```text
학과
┌──────────┬────────────┐
│ 학과코드 │ 학과명     │
├──────────┼────────────┤
│ CS       │ 컴퓨터공학 │
│ BA       │ 경영학     │
│ EE       │ 전자공학   │
└──────────┴────────────┘

학생
┌───────┬────────┬──────┬──────────┐
│ 학번  │ 이름   │ 학년 │ 학과코드 │
├───────┼────────┼──────┼──────────┤
│ 23001 │ 홍길동 │ 2    │ CS       │
│ 23002 │ 김영희 │ 1    │ BA       │
│ 23003 │ 이철수 │ 3    │ CS       │
│ 23004 │ 박민수 │ 1    │ NULL     │
└───────┴────────┴──────┴──────────┘
```

```text
과목
┌──────────┬──────────────┬──────┐
│ 과목번호 │ 과목명       │ 학점 │
├──────────┼──────────────┼──────┤
│ DB101    │ 데이터베이스 │ 3    │
│ OS201    │ 운영체제     │ 3    │
│ NW301    │ 네트워크     │ 2    │
└──────────┴──────────────┴──────┘

수강
┌───────┬──────────┬──────┐
│ 학번  │ 과목번호 │ 점수 │
├───────┼──────────┼──────┤
│ 23001 │ DB101    │ 95   │
│ 23001 │ OS201    │ 85   │
│ 23001 │ NW301    │ 85   │
│ 23002 │ OS201    │ 90   │
│ 23003 │ DB101    │ 70   │
│ 23003 │ OS201    │ NULL │
└───────┴──────────┴──────┘
```

2.1의 `CREATE TABLE` 뒤에 다음을 실행하면 같은 데이터가 된다. `INSERT` 문법은 6.1에서 본다.

```sql
INSERT INTO 학과 (학과코드, 학과명)
VALUES ('CS', '컴퓨터공학'),
       ('BA', '경영학'),
       ('EE', '전자공학');
INSERT INTO 학생
  (학번, 이름, 학년, 학과코드)
VALUES ('23001', '홍길동', 2, 'CS'),
       ('23002', '김영희', 1, 'BA'),
       ('23003', '이철수', 3, 'CS'),
       ('23004', '박민수', 1, NULL);
INSERT INTO 과목
  (과목번호, 과목명, 학점)
VALUES ('DB101', '데이터베이스', 3),
       ('OS201', '운영체제', 3),
       ('NW301', '네트워크', 2);
INSERT INTO 수강 (학번, 과목번호, 점수)
VALUES ('23001', 'DB101', 95),
       ('23001', 'OS201', 85),
       ('23001', 'NW301', 85),
       ('23002', 'OS201', 90),
       ('23003', 'DB101', 70),
       ('23003', 'OS201', NULL);
```

### 3.1 SELECT 문의 구조와 처리 순서

```sql
SELECT [DISTINCT] 열이나 식
  FROM 테이블
[WHERE 행 조건]
[GROUP BY 묶을 열]
[HAVING 그룹 조건]
[ORDER BY 정렬 열 [ASC | DESC]]
[FETCH FIRST n ROWS ONLY];
```

둘째 원리다. 쓰는 순서는 `SELECT`가 맨 앞이지만, 결과는 다음 순서로 만들어진다. 각 단계는 앞 단계가 넘긴 결과(중간 테이블)만 본다.

```text
① FROM, JOIN  테이블을 모으고 잇는다
      │        (×, ⋈)
② WHERE       행을 고른다 (σ)
      │
③ GROUP BY    행을 묶는다 (γ)
      │
④ HAVING      그룹을 고른다
      │
⑤ SELECT      열과 식을 계산한다 (π)
      │        윈도 함수도 여기서
⑥ DISTINCT    중복을 지운다
      │
⑦ ORDER BY    정렬한다
      │
⑧ FETCH FIRST 앞의 n행만 남긴다
   (LIMIT)
```

| 단계 | 받는 것 | 넘기는 것 | 그래서 |
|:---|:---|:---|:---|
| ① `FROM` | 테이블 | 이어 붙인 행들 | 이후 모든 절은 여기 있는 열만 쓸 수 있다 |
| ② `WHERE` | 행들 | 조건이 참인 행들 | 그룹도 별칭도 아직 없다. 집계 함수와 `SELECT`의 별칭을 쓸 수 없다 |
| ③ `GROUP BY` | 행들 | 그룹마다 한 행 | 이후에는 그룹 키와 집계 값만 남는다 |
| ④ `HAVING` | 그룹들 | 조건이 참인 그룹들 | 집계 함수로 조건을 건다 |
| ⑤ `SELECT` | 행이나 그룹들 | 계산한 열들 | 별칭이 여기서 생긴다. 윈도 함수도 여기서 계산된다 |
| ⑥ `DISTINCT` | 계산한 열들 | 중복 없는 행들 | `SELECT`에 없는 열은 이제 없다 |
| ⑦ `ORDER BY` | 결과 행들 | 정렬된 목록 | `SELECT`의 별칭을 쓸 수 있다 |
| ⑧ `FETCH FIRST` | 정렬된 목록 | 앞의 n행 | 정렬이 끝나야 앞의 n행이 정해진다 |

이 표 하나로 자주 헷갈리는 규칙이 풀린다.

```sql
-- 오류: WHERE는 ⑤보다 먼저
SELECT 학번, 점수 + 5 AS 보정
  FROM 수강
 WHERE 보정 >= 90;

-- 된다: ORDER BY는 ⑤보다 나중
SELECT 학번, 점수 + 5 AS 보정
  FROM 수강
 ORDER BY 보정 DESC;

-- 오류: 집계는 ③ 이후에 생긴다
SELECT 학번
  FROM 수강
 WHERE 점수 > AVG(점수);
```

H2는 첫 질의에 `Column "보정" not found`를, 셋째 질의에 `Invalid use of aggregate function`을 낸다. 첫 질의의 조건은 `WHERE 점수 + 5 >= 90`처럼 식을 다시 쓰거나, 질의를 한 겹 감싸서 바깥에서 별칭으로 고른다. 셋째는 5절의 부속 질의로 푼다.

`DISTINCT`가 `ORDER BY`보다 먼저라는 것도 결과를 정한다. `SELECT DISTINCT 학년 FROM 학생 ORDER BY 이름`은 1학년 한 행을 김영희 기준으로 놓을지 박민수 기준으로 놓을지 정할 수 없다. ⑥에서 이름은 이미 사라졌다. PostgreSQL과 H2는 이 질의를 거부한다.

{{< callout type="info" >}}
제품마다 별칭을 받아 주는 범위가 다르다. 표준은 `ORDER BY`에서만 허용한다. MySQL과 PostgreSQL은 `GROUP BY`에서도 받고, MySQL은 `HAVING`에서도 받는다. SQLite는 `WHERE`에서도 받는다. 위의 첫 질의가 SQLite에서는 실행된다는 뜻인데, 다른 제품으로 옮기는 순간 오류가 나니 기대지 않는 편이 좋다.
{{< /callout >}}

{{< callout type="info" >}}
이 순서는 결과를 정의하는 논리적 순서다. 실제 실행 순서는 아니다. 옵티마이저는 결과가 같다면 `WHERE` 조건을 조인 전에 먼저 걸고, 인덱스가 이미 정렬된 순서로 행을 주면 정렬을 건너뛰고, 앞의 n행만 필요하면 그만큼 찾고 멈춘다. 결과가 이 순서로 계산한 것과 같기만 하면 된다. 첫째 원리와 둘째 원리가 만나는 자리다.
{{< /callout >}}

### 3.2 열 고르기와 계산: SELECT 절

```sql
-- 모든 열
SELECT * FROM 학생;

-- 고른 열
SELECT 이름, 학년 FROM 학생;
```

`*`는 대화형으로 테이블을 훑어볼 때 쓰고, 프로그램 안의 질의에서는 열을 적는다. 테이블에 열이 더해지면 `*`의 결과도 바뀌어 열 위치에 기대던 코드가 깨지고, 필요 없는 열까지 읽어 보내며, 인덱스만 읽고 끝낼 수 있는 질의(8절)도 테이블을 읽게 된다.

#### DISTINCT는 행 전체에 걸린다

[관계 데이터 연산](../relational-operation)에서 본 대로 `SELECT`는 중복을 지우지 않고, `DISTINCT`를 붙여야 지운다. 이때 `DISTINCT`는 열 하나가 아니라 결과 행 전체를 비교한다.

```sql
-- 1, 2, 3: 3건
SELECT DISTINCT 학년 FROM 학생;

-- 4건: (학년, 이름) 쌍이 다 다르다
SELECT DISTINCT(학년), 이름
  FROM 학생;
```

둘째 질의는 학년만 중복 없이 뽑고 이름을 곁들이려는 의도로 쓰기 쉽다. 하지만 `DISTINCT(학년)`의 괄호는 아무 일도 하지 않는다. `DISTINCT 학년, 이름`과 같고, 쌍이 모두 달라 네 명이 다 나온다. 학년마다 한 명씩 고르고 싶다면 어느 학생을 고를지부터 정해야 하고, 그 방법은 9.2에서 본다. `DISTINCT`의 반대는 `ALL`이고 기본값이라 보통 생략한다. `SELECT ALL 학년 FROM 학생`은 `SELECT 학년 FROM 학생`과 같다.

#### 식, 별칭, NULL

`SELECT`에는 열뿐 아니라 식을 쓸 수 있고, `AS`로 결과 열에 이름을 붙인다.

```sql
-- 이철수: 75, NULL
SELECT 학번, 과목번호,
       점수 + 5 AS 보정점수
  FROM 수강
 WHERE 학번 = '23003';
```

`NULL`이 들어간 산술식은 `NULL`이다. 모르는 값에 5를 더해도 모르는 값이다. 문자열은 표준 연산자 `||`로 잇는다(`학번 || '-' || 이름`). MySQL은 `||`를 논리합으로 읽으니 `CONCAT()`을, SQL Server는 `+`나 `CONCAT()`을 쓴다.

`NULL`을 다른 값으로 바꿔 보여 줄 때는 `COALESCE(점수, 0)`처럼 쓴다. 인자를 왼쪽부터 보며 처음으로 `NULL`이 아닌 값을 돌려준다. 다만 바꿔 넣은 0이 "0점"이라는 뜻이 되어 버리니, 계산에 쓰기 전에 그 뜻이 맞는지 따져야 한다(3.5).

#### CASE

값에 따라 다른 결과를 내야 할 때는 `CASE`를 쓴다. 조건을 위에서부터 보며 처음 참이 되는 `THEN`을 돌려주고, 어느 것도 참이 아니면 `ELSE`를 돌려준다.

```sql
SELECT 학번, 과목번호, 점수,
       CASE
         WHEN 점수 >= 90 THEN 'A'
         WHEN 점수 >= 80 THEN 'B'
         ELSE 'C'
       END AS 등급
  FROM 수강;
```

이철수의 OS201은 `C`가 된다. `NULL >= 90`도 `NULL >= 80`도 UNKNOWN이라 참이 아니니 `ELSE`로 떨어진 것이다. 아직 채점하지 않은 과목에 C를 매긴 셈이다. `NULL`을 따로 다루려면 맨 앞에 `WHEN 점수 IS NULL THEN '미채점'`을 둔다. `CASE`의 `ELSE`는 "나머지 전부"이고, 그 나머지에는 `NULL`이 들어 있다.

### 3.3 행 고르기: WHERE

숫자는 그대로 쓰고, 문자열과 날짜는 열 이름과 구별되도록 작은따옴표로 묶는다(`'CS'`, `'2024-01-01'`). 큰따옴표는 표준에서 열이나 테이블 이름을 감싸는 기호다. H2에서 `이름 = "홍길동"`이라고 쓰면 홍길동이라는 열을 찾다가 오류가 난다. SQLite는 그런 열이 없으면 문자열로 바꿔 주어 오류 없이 1건을 찾는데, 이 너그러움이 다른 DBMS로 옮길 때 문제를 숨기니 문자열에는 늘 작은따옴표를 쓴다.

| 연산자 | 예 | 뜻 | 주의 |
|:---|:---|:---|:---|
| `=`, `<>`, `<`, `<=`, `>`, `>=` | `학년 >= 2` | 비교 | `NULL`과 비교하면 UNKNOWN |
| `AND`, `OR`, `NOT` | `학년 >= 2 AND 학과코드 = 'CS'` | 논리 결합 | `AND`가 `OR`보다 먼저 묶인다 |
| `BETWEEN a AND b` | `점수 BETWEEN 85 AND 90` | a 이상 b 이하 | 양 끝을 포함한다. 시각 열에는 함정이 있다 |
| `IN (목록)` | `학과코드 IN ('CS', 'EE')` | 목록의 값 가운데 하나와 같다 | `NOT IN` 목록에 `NULL`이 있으면 0건 |
| `LIKE` | `이름 LIKE '김%'` | 문자열 패턴 | 앞이 `%`이면 인덱스를 못 쓴다 |
| `IS NULL`, `IS NOT NULL` | `점수 IS NULL` | 값이 없다, 있다 | `= NULL`은 늘 UNKNOWN |

#### AND가 OR보다 먼저다

"CS나 BA 학생 가운데 3학년 이상"을 괄호 없이 쓰면 결과가 틀린다.

```sql
-- 홍길동, 이철수
SELECT 이름 FROM 학생
 WHERE 학과코드 = 'CS'
    OR 학과코드 = 'BA'
   AND 학년 >= 3;

-- 이철수
SELECT 이름 FROM 학생
 WHERE (학과코드 = 'CS'
     OR 학과코드 = 'BA')
   AND 학년 >= 3;
```

첫 질의는 `CS OR (BA AND 3학년 이상)`으로 묶인다. 곱셈이 덧셈보다 먼저인 것과 같다. 그래서 2학년인 홍길동이 CS라는 이유만으로 들어왔다. `OR`과 `AND`를 섞을 때는 괄호를 쓴다. 이 경우는 `학과코드 IN ('CS', 'BA') AND 학년 >= 3`으로 쓰면 괄호 걱정이 없다.

#### BETWEEN과 IN

```sql
-- 85, 85, 90: 양 끝 포함
SELECT 학번, 과목번호, 점수
  FROM 수강
 WHERE 점수 BETWEEN 85 AND 90;

-- 홍길동, 이철수
SELECT 이름 FROM 학생
 WHERE 학과코드 IN ('CS', 'EE');
```

`BETWEEN a AND b`는 `>= a AND <= b`다. 시각까지 담는 `TIMESTAMP` 열에 `BETWEEN '2024-01-01' AND '2024-01-31'`을 쓰면 끝 값이 1월 31일 0시 0분으로 읽혀 31일 낮에 생긴 행이 빠진다. 기간은 `>= '2024-01-01' AND < '2024-02-01'`처럼 끝을 열어 두고 쓰는 편이 안전하다.

#### LIKE

| 기호 | 뜻 | 예 | 맞는 값 |
|:---|:---|:---|:---|
| `%` | 0개 이상의 아무 문자 | `'%수'` | 이철수, 박민수 |
| `_` | 정확히 1개의 아무 문자 | `'_철%'` | 이철수 |

```sql
-- 김영희
SELECT 이름 FROM 학생
 WHERE 이름 LIKE '김%';

-- 이철수, 박민수
SELECT 이름 FROM 학생
 WHERE 이름 LIKE '%수';

-- 이철수
SELECT 이름 FROM 학생
 WHERE 이름 LIKE '_철%';
```

`%`나 `_` 자체를 찾으려면 `ESCAPE`로 탈출 문자를 정한다. `LIKE 'A\_B' ESCAPE '\'`는 `A_B`에만 맞고 `AxB`에는 맞지 않는다. 대소문자 구분은 제품과 정렬 규칙(collation)에 따라 다르다. MySQL의 기본 정렬 규칙과 SQLite는 영문 대소문자를 구분하지 않고, PostgreSQL과 Oracle은 구분한다. PostgreSQL에서 구분 없이 찾으려면 `ILIKE`를 쓴다.

#### NULL과 WHERE

[관계 데이터 모델](../relational-model)에서 본 3값 논리가 `WHERE`에서 그대로 작동한다. `WHERE`는 조건이 **참**인 행만 남기고, 거짓과 UNKNOWN은 함께 버린다.

```sql
-- 0건: = NULL은 늘 UNKNOWN
SELECT 학번, 과목번호 FROM 수강
 WHERE 점수 = NULL;

-- 23003 OS201
SELECT 학번, 과목번호 FROM 수강
 WHERE 점수 IS NULL;

-- 23003 DB101 한 건
SELECT 학번, 과목번호 FROM 수강
 WHERE NOT (점수 >= 80);
```

셋째 질의는 "80점 이상이 아닌 수강"인데 미채점인 23003 OS201이 빠진다. `NULL >= 80`이 UNKNOWN이고, `NOT UNKNOWN`도 UNKNOWN이기 때문이다. `NOT`을 씌워도 `NULL` 행은 돌아오지 않는다. 같은 이유로 `학과코드 NOT IN ('CS')`는 김영희만 돌려주고 학과가 `NULL`인 박민수를 빠뜨린다. "아니다"를 묻는 조건에서는 `NULL`인 행을 넣을지 따로 정하고, 넣을 거라면 `OR 점수 IS NULL`을 붙인다. 부속 질의의 `NOT IN`이 0건이 되는 경우는 [관계 데이터 연산](../relational-operation)의 6.2에서 봤다.

### 3.4 정렬: ORDER BY

```sql
-- 점수 내림차순
SELECT 학번, 과목번호, 점수
  FROM 수강
 ORDER BY 점수 DESC;

-- 학번 오름차순, 같으면 점수 내림차순
SELECT 학번, 과목번호, 점수
  FROM 수강
 ORDER BY 학번, 점수 DESC;
```

`ASC`(오름차순)가 기본이다. 정렬 열마다 방향을 따로 정하고, 앞 열이 같을 때만 뒤 열을 본다. `ORDER BY 3`처럼 열 번호로 쓸 수도 있지만 `SELECT`의 열 순서가 바뀌면 조용히 다른 열로 정렬되니 이름을 쓴다.

#### NULL은 어디로 가나

표준은 `NULL`을 다른 값보다 크게 볼지 작게 볼지 제품에 맡겼다.

| 제품 | `NULL`을 | 오름차순에서 | 내림차순에서 |
|:---|:---|:---|:---|
| MySQL, SQL Server, SQLite, H2 | 가장 작게 | 맨 앞 | 맨 뒤 |
| PostgreSQL, Oracle | 가장 크게 | 맨 뒤 | 맨 앞 |

점수 내림차순으로 줄을 세우면 SQLite에서는 미채점이 맨 뒤에, PostgreSQL에서는 맨 앞에 온다. 위치를 정해 두려면 `ORDER BY 점수 DESC NULLS LAST`처럼 적는다. PostgreSQL, Oracle, SQLite(3.30부터), H2가 지원하고 MySQL과 SQL Server는 지원하지 않는다. 그 둘에서는 `NULL`인지를 먼저 정렬 키로 쓴다.

```sql
-- 어디서나: NULL을 맨 뒤로
SELECT 학번, 과목번호, 점수
  FROM 수강
 ORDER BY CASE WHEN 점수 IS NULL
               THEN 1 ELSE 0 END,
          점수 DESC;
```

#### 정렬 키가 같은 행의 순서

정렬 키가 같은 행끼리의 순서는 정해져 있지 않다. 점수로 정렬한 뒤 앞의 3행만 자르면 85점 두 행 가운데 하나만 들어가는데, 어느 것이 들어갈지는 DBMS 마음이다.

```sql
SELECT 학번, 과목번호, 점수
  FROM 수강
 ORDER BY 점수 DESC
 FETCH FIRST 3 ROWS ONLY;
```

```text
SQLite (LIMIT 3)     H2
23001 DB101  95      23001 DB101  95
23002 OS201  90      23002 OS201  90
23001 OS201  85      23001 NW301  85
```

같은 데이터, 같은 질의인데 셋째 행이 다르다. 둘 다 틀리지 않았다. 게시판처럼 `OFFSET`으로 페이지를 넘기는 질의라면 한 행이 1쪽과 2쪽에 모두 나오거나 어느 쪽에도 나오지 않을 수 있다. 정렬 키 끝에 기본키를 더해 `ORDER BY 점수 DESC, 학번, 과목번호`처럼 순서를 유일하게 만든다.

동점을 모두 넣고 싶다면 `FETCH FIRST 3 ROWS WITH TIES`를 쓴다. 셋째 행과 정렬 키가 같은 행까지 내서 85점 둘이 모두 나와 4행이 된다. PostgreSQL(13부터), Oracle, H2가 지원하고 SQL Server는 `TOP 3 WITH TIES`로 쓴다.

{{< callout type="info" >}}
상위 n행을 자르는 문법은 방언이 가장 심한 곳이다. 표준은 `OFFSET m ROWS FETCH FIRST n ROWS ONLY`이고 PostgreSQL, Oracle(12c부터), SQL Server(2012부터, `ORDER BY` 필수)가 지원한다. MySQL, PostgreSQL, SQLite, H2는 `LIMIT n OFFSET m`을, SQL Server는 `SELECT TOP n`을 쓴다. 어느 문법이든 `ORDER BY` 없이 자르면 "아무 n행"이다.
{{< /callout >}}

### 3.5 집계 함수

| 함수 | 계산 | `NULL` | 행이 하나도 없으면 |
|:---|:---|:---|:---|
| `COUNT(*)` | 행 수 | 센다 | 0 |
| `COUNT(열)` | 열 값이 있는 행 수 | 빼고 센다 | 0 |
| `COUNT(DISTINCT 열)` | 서로 다른 값의 수 | 빼고 센다 | 0 |
| `SUM(열)` | 합 | 빼고 더한다 | `NULL` |
| `AVG(열)` | 평균 | 빼고, 분모에서도 뺀다 | `NULL` |
| `MAX(열)`, `MIN(열)` | 최댓값, 최솟값 | 뺀다 | `NULL` |

집계 함수는 열 하나의 값을 모아 계산한다고 해서 열 함수(column function)라고도 한다. `SUM`과 `AVG`는 숫자 열에만 쓰고, `COUNT`, `MAX`, `MIN`은 문자와 날짜 열에도 쓴다. `COUNT(*)`를 뺀 집계 함수는 모두 `NULL`을 건너뛴다.

```sql
-- 6, 5, 3, 425, 85.0, 95, 70
SELECT COUNT(*),
       COUNT(점수),
       COUNT(DISTINCT 학번),
       SUM(점수),
       AVG(점수),
       MAX(점수),
       MIN(점수)
  FROM 수강;
```

수강은 여섯 행인데 점수가 있는 행은 다섯이다. `AVG(점수)`는 425 / 5 = 85.0이고, 미채점 행은 분자에서도 분모에서도 빠졌다. 미채점을 0점으로 치면 답이 달라진다.

```sql
-- 70.83...: 425 / 6
SELECT AVG(COALESCE(점수, 0))
  FROM 수강;
```

어느 쪽이 맞는지는 `NULL`의 뜻이 정한다. 아직 채점하지 않은 것이라면 모르는 값이니 빼는 85.0이 맞고, 시험에 오지 않아 0점 처리할 것이라면 70.83이 맞다. SQL은 `NULL`을 "모름"으로 보고 빼는 쪽을 골랐을 뿐이다. 같은 이유로 `SUM(점수) / COUNT(*)`와 `AVG(점수)`는 `NULL`이 있으면 다르다.

#### 빈 집합의 SUM은 0이 아니다

```sql
-- NULL, 0, NULL
SELECT SUM(점수), COUNT(*), AVG(점수)
  FROM 수강
 WHERE 학번 = '23004';
```

박민수는 수강 기록이 없다. 더할 값이 하나도 없으니 합은 0이 아니라 `NULL`이다. 개수만 0이다. 학생별 합계를 외부 조인으로 구하면 박민수의 합계가 `NULL`로 나오니, 0으로 보여 주려면 `COALESCE(SUM(e.점수), 0)`으로 감싼다. `NULL`을 0으로 바꾸는 일은 집계가 끝난 바깥에서 하는 것이다.

{{< callout type="warning" >}}
정수 열의 `AVG`가 무슨 타입을 돌려주는지는 제품마다 다르다. PostgreSQL은 `NUMERIC`, MySQL은 `DECIMAL`, SQLite와 H2는 실수를 돌려줘서 홍길동의 평균이 88.33이지만, SQL Server는 정수를 돌려줘서 88이 된다. 소수점이 필요하면 `AVG(점수 * 1.0)`이나 `AVG(CAST(점수 AS DECIMAL(5, 2)))`처럼 인자를 먼저 바꾼다.
{{< /callout >}}

### 3.6 그룹별 검색: GROUP BY와 HAVING

`GROUP BY`는 같은 값을 가진 행을 한 그룹으로 묶고, 그룹마다 한 행을 만든다. 집계 함수는 그룹 안에서 계산된다.

```text
수강               GROUP BY 학번
23001 DB101 95   ┐
23001 OS201 85   ├→ 23001
23001 NW301 85   ┘  3과목, 평균 88.33
23002 OS201 90   ─→ 23002
                    1과목, 평균 90
23003 DB101 70   ┐
23003 OS201 NULL ┘→ 23003
                    2과목, 평균 70
```

```sql
SELECT 학번,
       COUNT(*)    AS 수강수,
       COUNT(점수) AS 채점수,
       AVG(점수)   AS 평균
  FROM 수강
 GROUP BY 학번
 ORDER BY 학번;
```

```text
학번   수강수  채점수  평균
23001  3       3       88.33
23002  1       1       90
23003  2       1       70
```

이철수는 두 과목을 들었지만 평균은 70점 한 과목으로 계산됐다. 박민수는 수강 행이 없어 그룹도 없다. 박민수까지 0과목으로 내려면 학생을 왼쪽에 두고 외부 조인한 뒤 묶는다. 7.1의 뷰가 그렇게 한다.

#### SELECT에는 그룹 키와 집계만

`GROUP BY` 뒤에는 그룹마다 한 행만 남는다. 그래서 `SELECT`에 쓸 수 있는 것은 그룹마다 값이 하나로 정해지는 것, 즉 묶은 열과 집계 함수뿐이다. "과목별 최고 점수와 그 점수를 받은 학생"을 이렇게 쓰면 안 된다. `GROUP BY` 없이 집계 함수를 쓰면 테이블 전체가 한 그룹이 되어 결과가 한 행이 되고, 묶지 않은 열을 함께 쓸 수 없다는 규칙도 그대로다. `SELECT 이름, COUNT(*) FROM 학생`도 H2는 거부하고, SQLite는 이름 하나를 골라 붙여 낸다.

```sql
-- 학번은 그룹마다 여럿이다
SELECT 과목번호, 학번, MAX(점수)
  FROM 수강
 GROUP BY 과목번호;
```

OS201 그룹에는 학번이 셋(23001, 23002, 23003)이 있다. `MAX(점수)`는 90 하나로 정해지지만 학번은 어느 것을 낼지 정할 수 없다. H2는 `Column "학번" must be in the GROUP BY list`라는 오류를 낸다. 표준과 Oracle, SQL Server, PostgreSQL도 거부한다.

SQLite는 오류 없이 결과를 낸다. `MAX`나 `MIN`과 함께 쓴 그 밖의 열은 최댓값을 가진 행에서 가져온다는 SQLite만의 규칙 덕에 이 질의는 우연히 맞는 학번을 내지만, 최고 점수가 둘이면 그중 하나만 나온다. MySQL은 `ONLY_FULL_GROUP_BY` 모드를 끄면 그룹 안의 아무 행의 값이나 낸다. 5.7부터는 이 모드가 기본으로 켜져 있다. 이 질의가 원하는 것은 집계가 아니라 "그룹 안에서 1등인 행"이고, 그것은 9.2의 윈도 함수로 푼다.

{{< callout type="info" >}}
그룹 키가 기본키라면 그 행의 다른 열도 그룹마다 하나로 정해진다. 학번이 같으면 이름도 같기 때문이다. 그래서 학생과 수강을 조인한 뒤 `GROUP BY s.학번`으로 묶고 `SELECT s.이름`을 쓰는 것을 PostgreSQL, MySQL(5.7부터), H2는 허용한다. 학번이 이름을 결정하는 함수 종속을 DBMS가 알아보는 것이다. Oracle과 SQL Server는 알아보지 않으니 `GROUP BY s.학번, s.이름`처럼 함께 적는다. 함수 종속은 [정규화](../normalization)의 핵심 개념이다.
{{< /callout >}}

#### WHERE와 HAVING

| 구분 | 거르는 대상 | 처리 시점 | 집계 함수 | 왜 |
|:---|:---|:---|:---|:---|
| `WHERE` | 행 | 묶기 전 (②) | 못 쓴다 | 아직 그룹이 없다 |
| `HAVING` | 그룹 | 묶은 뒤 (④) | 쓴다 | 그룹마다 집계 값이 있다 |

```sql
-- 23001(3), 23003(2)
SELECT 학번, COUNT(*)
  FROM 수강
 GROUP BY 학번
HAVING COUNT(*) >= 2;

-- 23001(3)
SELECT 학번, COUNT(*)
  FROM 수강
 WHERE 점수 >= 80
 GROUP BY 학번
HAVING COUNT(*) >= 2;
```

첫째는 "두 과목 이상 들은 학생", 둘째는 "80점 이상인 과목이 둘 이상인 학생"이다. 둘째에서 `WHERE`는 묶기 전에 80점 미만과 미채점 행을 버리고, `HAVING`은 남은 행을 묶어 센 값으로 그룹을 고른다. 이철수는 `WHERE`에서 두 행이 모두 버려져 그룹이 생기지 않았다.

집계와 상관없는 조건은 `HAVING`에도 쓸 수 있지만 `WHERE`에 둔다. 결과가 같다면 묶기 전에 행을 줄이는 쪽이 싸다. `GROUP BY` 결과의 순서는 보장되지 않는다는 점도 기억하자. MySQL은 5.7까지 `GROUP BY`가 결과를 정렬했지만 8.0부터는 그러지 않는다. 순서가 필요하면 `ORDER BY`를 쓴다. 그룹 키가 `NULL`인 행끼리는 한 그룹으로 묶인다는 점은 [관계 데이터 연산](../relational-operation)의 6.4에서 봤다.

## 4. 여러 테이블 검색: 조인

조인의 종류와 뜻은 [관계 데이터 연산](../relational-operation)의 5.3과 6절에서 봤다. 여기서는 SQL로 쓸 때 생기는 일을 본다.

| 조인 | SQL | 관계 대수 | 자세히 |
|:---|:---|:---|:---|
| 내부 조인 | `JOIN ... ON 조건` | ⋈(조건) | 5.3 |
| 자연 조인 | `NATURAL JOIN`, `JOIN ... USING (열)` | ⋈ | 5.3 |
| 외부 조인 | `LEFT`, `RIGHT`, `FULL [OUTER] JOIN` | ⟕ ⟖ ⟗ | 6.3 |
| 교차 조인 | `CROSS JOIN`, `FROM A, B` | × | 4.4 |
| 셀프 조인 | 같은 테이블에 별칭 둘 | ρ와 ⋈ | 5.3 |

### 4.1 세 테이블 잇기

학생 이름, 과목명, 점수를 한 줄에 보려면 학생, 수강, 과목을 잇는다. 수강이 가운데서 학번으로 학생과, 과목번호로 과목과 이어진다. 이렇게 테이블을 잇는 열을 조인 속성이라 한다. 이름은 달라도 되지만 같은 종류의 값을 담아야 짝이 맞는다. `JOIN`은 `INNER JOIN`을 줄여 쓴 것이다.

```text
학생 ──── 수강 ──── 과목
   학번=학번   과목번호=과목번호
```

```sql
SELECT s.이름, c.과목명, e.점수
  FROM 학생 s
  JOIN 수강 e
    ON e.학번 = s.학번
  JOIN 과목 c
    ON c.과목번호 = e.과목번호
 ORDER BY s.학번, c.과목번호;
```

```text
이름    과목명        점수
홍길동  데이터베이스  95
홍길동  네트워크      85
홍길동  운영체제      85
김영희  운영체제      90
이철수  데이터베이스  70
이철수  운영체제      NULL
```

테이블에 붙인 `s`, `e`, `c`가 별칭이고, 관계 대수의 ρ다. 두 테이블에 같은 이름의 열이 있으면 반드시 어느 테이블의 열인지 적어야 한다. `SELECT 학번 ...`처럼 쓰면 학생의 학번인지 수강의 학번인지 알 수 없어 `ambiguous column name: 학번` 오류가 난다. 이름이 겹치지 않는 열도 별칭을 붙여 두면 읽는 사람이 어느 테이블의 열인지 찾지 않아도 된다.

조인 조건을 `WHERE`에 적는 옛 방식(`FROM 학생 s, 수강 e WHERE e.학번 = s.학번`)도 결과는 같다. 다만 테이블이 늘면 조인 조건과 거르는 조건이 한 `WHERE`에 섞여, 조건 하나를 빠뜨려 카티션 프로덕트가 되어도 눈에 띄지 않는다. `JOIN ... ON`은 조건이 테이블 옆에 붙는다.

### 4.2 외부 조인 뒤의 내부 조인

모든 학생과, 들었다면 그 과목명을 보려고 학생에서 외부 조인을 시작했다고 하자.

```sql
-- 6건: 박민수가 없다
SELECT s.이름, c.과목명
  FROM 학생 s
  LEFT JOIN 수강 e
    ON e.학번 = s.학번
  JOIN 과목 c
    ON c.과목번호 = e.과목번호;

-- 7건: 박민수, NULL
SELECT s.이름, c.과목명
  FROM 학생 s
  LEFT JOIN 수강 e
    ON e.학번 = s.학번
  LEFT JOIN 과목 c
    ON c.과목번호 = e.과목번호;
```

첫 질의에서 박민수는 첫 `LEFT JOIN`으로 살아남는다. 수강 쪽 열이 모두 `NULL`인 한 행이다. 그런데 다음 `JOIN`의 조건 `c.과목번호 = e.과목번호`가 `NULL`과의 비교라 UNKNOWN이 되고, 내부 조인은 짝 없는 행을 버린다. 외부 조인으로 살린 행을 뒤의 내부 조인이 다시 지운 것이다. [관계 데이터 연산](../relational-operation)에서 오른쪽 테이블의 조건을 `WHERE`에 두면 외부 조인이 사라진다고 했는데, 같은 일이 조인 사슬에서도 일어난다. 외부 조인으로 살린 쪽에서 이어지는 조인은 끝까지 외부 조인으로 쓴다.

### 4.3 조인이 행을 불린다

학과별로 "수강 기록이 있는 학생 수"를 세려고 학과, 학생, 수강을 이었다.

```sql
-- 경영학 1, 컴퓨터공학 5
SELECT d.학과명, COUNT(*)
  FROM 학과 d
  JOIN 학생 s
    ON s.학과코드 = d.학과코드
  JOIN 수강 e
    ON e.학번 = s.학번
 GROUP BY d.학과명;
```

컴퓨터공학 학생은 홍길동과 이철수 둘인데 5가 나왔다. 학생 하나에 수강이 여럿이니(1:N) 조인하면 학생 행이 수강 수만큼 불어난다. 홍길동 3행, 이철수 2행이다. `COUNT(*)`는 불어난 행을 센다. 셀 대상이 학생이라면 `COUNT(DISTINCT s.학번)`으로 세거나, 수강은 짝이 있는지만 보는 세미 조인(`EXISTS`)으로 바꾼다.

```sql
-- 경영학 1, 컴퓨터공학 2
SELECT d.학과명, COUNT(*)
  FROM 학과 d
  JOIN 학생 s
    ON s.학과코드 = d.학과코드
 WHERE EXISTS (
       SELECT 1
         FROM 수강 e
        WHERE e.학번 = s.학번)
 GROUP BY d.학과명;
```

`SUM`이면 더 위험하다. 학생마다 장학금 열이 있다고 하자. 학과별 장학금 합계를 수강과 조인한 뒤 구하면 학생마다 수강 수만큼 곱해진 합이 나온다. `SUM(DISTINCT 장학금)`으로도 고칠 수 없다. 금액이 같은 두 학생이 하나로 합쳐지기 때문이다. 집계할 테이블에 1:N으로 이어지는 테이블을 조인했다면 행이 불어나지 않았는지 먼저 의심하고, 불어나는 쪽은 `EXISTS`로 바꾸거나 따로 집계한 뒤 조인한다.

## 5. 부속 질의

부속 질의(subquery)는 다른 SQL 문 안에 괄호로 넣은 `SELECT` 문이다. 들어가는 자리에 따라 돌려줘야 하는 모양이 다르다. 부속 질의를 품은 바깥 문장은 상위 질의 또는 주 질의(main query)라 한다. 교재는 한 행을 돌려주는 부속 질의를 단일 행 부속 질의, 여러 행을 돌려주는 것을 다중 행 부속 질의라 부르고, 5.1의 스칼라 부속 질의는 단일 행이면서 열도 하나인 경우다. 부속 질의 안의 `ORDER BY`는 바깥 결과의 순서를 정하지 않는다. 교재는 부속 질의와 뷰 정의에 `ORDER BY`를 쓸 수 없다고 하는데, SQL Server는 `TOP`이나 `OFFSET` 없이 쓰면 실제로 거부하고, 받아 주는 제품에서도 순서는 보장되지 않는다. 순서가 필요하면 가장 바깥 질의에 `ORDER BY`를 쓴다.

| 자리 | 이름 | 돌려줘야 하는 것 | 예 |
|:---|:---|:---|:---|
| `WHERE`, `HAVING`, `SELECT` | 스칼라 부속 질의 | 한 행 한 열 (값 하나) | `점수 > (SELECT AVG(점수) ...)` |
| `WHERE`, `HAVING` | 다중 행 부속 질의 | 한 열 여러 행 (값의 목록) | `학번 IN (SELECT 학번 ...)` |
| `FROM` | 인라인 뷰 (파생 테이블) | 테이블 | `FROM (SELECT ...) a` |
| `WITH` | 공통 테이블 식 (CTE) | 테이블 | `WITH a AS (SELECT ...)` |

### 5.1 스칼라 부속 질의

```sql
-- 95, 90: 평균 85보다 높은 수강
SELECT 학번, 과목번호, 점수
  FROM 수강
 WHERE 점수 > (SELECT AVG(점수)
                 FROM 수강);
```

3.1에서 `WHERE 점수 > AVG(점수)`가 오류였던 질의다. 부속 질의는 자기 안에서 `FROM`부터 다시 시작하니, 바깥의 ② 단계에서도 집계된 값 하나를 쓸 수 있다.

스칼라 부속 질의는 값이 하나라고 약속한 것이라, 약속이 깨지면 문제가 된다.

```sql
-- 오류: CS 학생이 둘이다
SELECT 이름 FROM 학생
 WHERE 학년 = (SELECT 학년
                 FROM 학생
                WHERE 학과코드 = 'CS');

-- 0건: EE 학생이 없어 NULL
SELECT 이름 FROM 학생
 WHERE 학년 = (SELECT 학년
                 FROM 학생
                WHERE 학과코드 = 'EE');
```

여러 행이 나오면 H2는 `Scalar subquery contains more than one row` 오류를 낸다. 그런데 SQLite는 오류 없이 첫 행의 값만 쓴다. 홍길동의 2학년만 보고 홍길동 한 명을 돌려준다. 테스트 데이터에 CS 학생이 한 명뿐일 때는 맞게 돌다가 운영에서 둘이 되는 순간 오류가 나거나(대부분의 제품) 조용히 틀린다(SQLite). 결과가 없으면 부속 질의는 `NULL`이 되고, `NULL`과의 비교는 UNKNOWN이라 0건이다. 여러 행이 나올 수 있다면 다음 절의 다중 행 연산자를 쓴다.

### 5.2 다중 행 부속 질의: IN, ANY, ALL, EXISTS

| 연산자 | 참이 되는 때 | 같은 뜻 | 목록에 `NULL`이 있으면 | 목록이 비면 |
|:---|:---|:---|:---|:---|
| `IN` | 목록의 값 하나와 같다 | `= ANY` | 같은 값이 있으면 참, 없으면 UNKNOWN | 거짓 |
| `NOT IN` | 목록의 모든 값과 다르다 | `<> ALL` | 참이 될 수 없다 | 참 |
| `> ANY` | 목록의 값 하나보다 크다 | 최솟값보다 크다 | 큰 값이 있으면 참 | 거짓 |
| `> ALL` | 목록의 모든 값보다 크다 | 최댓값보다 크다 | 참이 될 수 없다 | 참 |
| `EXISTS` | 부속 질의 결과가 한 행이라도 있다 | - | 상관없다 | 거짓 |
| `NOT EXISTS` | 부속 질의 결과가 한 행도 없다 | - | 상관없다 | 참 |

`SOME`은 `ANY`와 같다. "OS201의 모든 점수보다 높은 점수"를 `ALL`로 구해 보자. OS201의 점수는 90, 85, 그리고 미채점 `NULL`이다.

```sql
-- 0건
SELECT 학번, 과목번호, 점수
  FROM 수강
 WHERE 점수 > ALL (
       SELECT 점수 FROM 수강
        WHERE 과목번호 = 'OS201');

-- 23001 DB101 95
SELECT 학번, 과목번호, 점수
  FROM 수강
 WHERE 점수 > (
       SELECT MAX(점수) FROM 수강
        WHERE 과목번호 = 'OS201');
```

`ALL`이 0건인 이유는 `NOT IN`과 같다. 95 `> ALL (90, 85, NULL)`은 `95 > 90 AND 95 > 85 AND 95 > NULL`이고, 마지막이 UNKNOWN이라 전체가 참이 될 수 없다. 미채점 점수가 95보다 클지도 모른다는 것이다. `MAX`는 `NULL`을 건너뛰고 90을 돌려주니 95가 나온다. 둘 다 SQL의 규칙대로 계산했지만 답이 다르다.

목록이 비면 반대 방향으로 갈린다. 없는 과목 XX999로 바꾸면 `> ALL`은 확인할 값이 하나도 없어 참이 되고(공허한 참), 점수가 `NULL`인 행까지 여섯 행이 모두 나온다. `> (SELECT MAX ...)`는 `MAX`가 `NULL`이라 0건이다. [관계 데이터 연산](../relational-operation)에서 나누는 쪽이 비면 디비전의 두 SQL이 갈렸던 것과 같은 일이다.

그래서 `ALL`과 `NOT IN`을 쓸 때는 부속 질의에 `WHERE 점수 IS NOT NULL`을 붙이고, 목록이 빌 때의 답이 업무 규칙과 맞는지 확인한다. `ANY`와 `ALL`은 SQLite에 없고, MySQL, PostgreSQL, Oracle, SQL Server, H2에 있다.

### 5.3 상관 부속 질의

부속 질의가 바깥 질의의 열을 쓰면 상관 부속 질의(correlated subquery)다. 바깥 행마다 그 행의 값을 넣어 다시 계산하는 것으로 정의된다.

```sql
-- 자기 과목 평균보다 높은 수강
-- 23001 DB101 95, 23002 OS201 90
SELECT e.학번, e.과목번호, e.점수
  FROM 수강 e
 WHERE e.점수 > (
       SELECT AVG(x.점수)
         FROM 수강 x
        WHERE x.과목번호 = e.과목번호);
```

```text
바깥 행          과목 평균  비교
23001 DB101 95   82.5       참
23001 OS201 85   87.5       거짓
23001 NW301 85   85         거짓
23002 OS201 90   87.5       참
23003 DB101 70   82.5       거짓
23003 OS201 NULL 87.5       UNKNOWN
```

같은 테이블을 두 번 쓰므로 별칭 `e`, `x`로 구별한다. 안쪽의 `e.과목번호`가 바깥 행을 가리킨다. 별칭을 빼고 `WHERE 과목번호 = 과목번호`라고 쓰면 두 열 모두 가까운 안쪽 테이블의 열로 해석된다. 조건은 늘 참이 되고, 부속 질의는 전체 평균 85를 돌려준다. 오류는 나지 않는다. 게다가 이 데이터에서는 85보다 높은 점수도 95와 90이라 결과까지 같아서, 테스트로는 잡히지 않는다. 상관 부속 질의에서는 바깥 열에 반드시 바깥 별칭을 붙인다.

정의는 행마다 다시 계산하는 것이지만, 실제로 그렇게 실행하는 것은 아니다. 옵티마이저는 이 질의를 과목별 평균을 한 번 구해 조인하는 모양으로 바꾸기도 한다. 다음 절의 질의가 그 모양이다. `EXISTS`는 상관 부속 질의로 쓰는 것이 보통이고, 세미 조인과 안티 조인으로 [관계 데이터 연산](../relational-operation)의 6.1, 6.2에서 봤다.

### 5.4 FROM의 부속 질의와 WITH

폐쇄 특성 덕분에 질의 결과를 테이블 자리에 넣을 수 있다. 위의 상관 부속 질의를 "과목별 평균 테이블"을 만들어 조인하는 모양으로 바꿔 보자.

```sql
SELECT e.학번, e.과목번호,
       e.점수, a.평균
  FROM 수강 e
  JOIN (SELECT 과목번호,
               AVG(점수) AS 평균
          FROM 수강
         GROUP BY 과목번호) a
    ON a.과목번호 = e.과목번호
 WHERE e.점수 > a.평균;
```

`FROM` 안의 부속 질의를 인라인 뷰라 한다. 바깥 질의가 이름으로 가리킬 수 있도록 별칭(`a`)을 붙인다. MySQL과 PostgreSQL(16 전)은 별칭이 없으면 오류를 낸다. 같은 질의를 `WITH`로 쓰면 부속 질의에 이름을 붙여 앞으로 뺄 수 있다.

```sql
WITH 과목평균 AS (
  SELECT 과목번호,
         AVG(점수) AS 평균
    FROM 수강
   GROUP BY 과목번호
)
SELECT e.학번, e.과목번호,
       e.점수, a.평균
  FROM 수강 e
  JOIN 과목평균 a
    ON a.과목번호 = e.과목번호
 WHERE e.점수 > a.평균;
```

```text
학번   과목번호  점수  평균
23001  DB101     95    82.5
23002  OS201     90    87.5
```

`WITH`로 정의한 이름을 공통 테이블 식(CTE, Common Table Expression)이라 한다. 그 문장 안에서만 쓰는 이름 붙은 질의이고, 문장이 끝나면 사라진다. 질의를 위에서 아래로 읽히게 만들고, 같은 부속 질의를 한 문장에서 여러 번 쓸 때 한 번만 적게 해 준다. 데이터 사전에 저장해 두고 여러 문장이 함께 쓰는 이름 붙은 질의가 7절의 뷰다.

#### 재귀 질의: WITH RECURSIVE

[관계 데이터 모델](../relational-model)의 사원 테이블에서 최대리의 상사를 끝까지 따라 올라가는 조회는 재귀 질의로 한다고 했다. 관계 대수에는 없는 반복이다.

```sql
CREATE TABLE 사원 (
    번호     CHAR(2) PRIMARY KEY,
    이름     VARCHAR(20) NOT NULL,
    상사번호 CHAR(2)
      REFERENCES 사원 (번호)
);
INSERT INTO 사원 (번호, 이름, 상사번호)
VALUES ('E1', '김사장', NULL),
       ('E2', '이부장', 'E1'),
       ('E3', '박과장', 'E2'),
       ('E4', '최대리', 'E3');
```

```sql
WITH RECURSIVE 상사줄
    (번호, 이름, 상사번호, 단계) AS (
  -- ① 시작 행
  SELECT 번호, 이름, 상사번호, 0
    FROM 사원
   WHERE 이름 = '최대리'
  UNION ALL
  -- ② 앞 단계 결과에서 한 칸 위로
  SELECT p.번호, p.이름,
         p.상사번호, c.단계 + 1
    FROM 사원 p
    JOIN 상사줄 c
      ON p.번호 = c.상사번호
)
SELECT 단계, 이름
  FROM 상사줄;
```

```text
단계  이름
0     최대리
1     박과장
2     이부장
3     김사장
```

①이 시작 행을 만들고, ②가 직전 단계에서 새로 생긴 행만 입력으로 받아 한 칸 위의 상사를 찾는다. 김사장의 상사번호는 `NULL`이라 ②가 더 찾을 행이 없을 때 반복이 끝난다. Oracle과 SQL Server는 `RECURSIVE`라는 낱말 없이 `WITH`만 쓴다.

{{< callout type="warning" >}}
[관계 데이터 모델](../relational-model)에서 외래 키는 고리를 막지 못한다고 했다. 김사장의 상사번호를 E4로 바꾸면 위 질의는 끝나지 않는다. 최대리, 박과장, 이부장, 김사장, 다시 최대리로 돈다. PostgreSQL과 SQLite는 메모리나 시간이 바닥날 때까지 돌고, MySQL은 1000단계(`cte_max_recursion_depth`), SQL Server는 100단계(`MAXRECURSION`)에서 오류를 낸다. ②의 `JOIN` 아래에 `WHERE c.단계 < 10`처럼 깊이 제한을 두거나, 지나온 번호를 문자열로 쌓아 다시 나오면 멈춘다. PostgreSQL 14부터는 표준의 `CYCLE` 절로 고리를 찾아 준다.
{{< /callout >}}

## 6. 데이터 변경: INSERT, UPDATE, DELETE

이 절의 문장은 데이터를 바꾼다. 결과는 문장마다 3절의 원래 데이터에서 실행한 것이고, 다른 절의 결과도 바꾸기 전 데이터 기준이다.

### 6.1 INSERT

```sql
-- 열을 적고 넣는다
INSERT INTO 학생
  (학번, 이름, 학년, 학과코드)
VALUES ('23005', '최민준', 2, 'CS');

-- 적지 않은 열은 DEFAULT나 NULL
INSERT INTO 학생 (학번, 이름)
VALUES ('23006', '정서연');
-- 23006 정서연 1 NULL
```

둘째 문장에서 학년은 `DEFAULT 1`로, 학과코드는 `NULL`로 채워졌다. 열 이름을 빼고 `VALUES`만 적으면 테이블에 정의된 열 순서대로 넣는데, 열이 더해지거나 순서가 바뀌면 문장이 깨지거나 엉뚱한 열에 값이 들어가니 열은 적는다. `VALUES` 뒤에 괄호를 여럿 이어 한 문장에 여러 행을 넣는 것은 MySQL, PostgreSQL, SQLite, SQL Server가 지원하고, Oracle은 23ai부터 지원한다.

질의 결과를 그대로 넣을 수도 있다.

```sql
CREATE TABLE 우수학생 (
    학번 CHAR(5) PRIMARY KEY,
    평균 DECIMAL(5, 2)
);

-- 23001 88.33, 23002 90.00
INSERT INTO 우수학생 (학번, 평균)
SELECT 학번, AVG(점수)
  FROM 수강
 GROUP BY 학번
HAVING AVG(점수) >= 85;
```

#### 문장은 전부 되거나 전부 안 된다

```sql
-- 둘 다 들어가지 않는다
INSERT INTO 학생
  (학번, 이름, 학년, 학과코드)
VALUES ('23005', '최민준', 2, 'CS'),
       ('23006', '정서연', 5, 'BA');
```

둘째 행이 학년 `CHECK`를 어긴다. 첫째 행은 문제가 없지만 들어가지 않는다. SQL 문장 하나는 원자적이다. 문장이 처리하는 행 가운데 하나라도 제약을 어기면 그 문장이 바꾼 것이 모두 취소된다. 2.1에서 본 `"CHK_학생_학년: "` 오류가 이 문장에서 나왔다. 여러 문장을 묶어 전부 되거나 전부 안 되게 하는 것은 트랜잭션의 일이고, [회복과 병행 제어](../recovery-concurrency)에서 본다.

### 6.2 UPDATE

```sql
-- DB101 점수에 5점: 100, 75
UPDATE 수강
   SET 점수 = 점수 + 5
 WHERE 과목번호 = 'DB101';
```

`SET`의 오른쪽 식은 바꾸기 전 값으로 계산된다. 점수가 `NULL`인 행이 있었다면 `NULL + 5`라 그대로 `NULL`이다. 문장 원자성은 `UPDATE`에도 그대로다.

```sql
-- 거부: 95 + 10 = 105
UPDATE 수강
   SET 점수 = 점수 + 10;
```

85점이 95점이 되는 행은 문제가 없지만, 95점이 105점이 되는 행이 점수의 `CHECK`를 어겨 모든 행이 그대로 남는다. 이름 없는 `CHECK`라 오류는 `"CONSTRAINT_18: "`이었다.

#### 부속 질의는 바꾸기 전에 계산된다

"평균보다 낮은 점수에 5점을 더한다"를 같은 테이블의 부속 질의로 써 보자.

```sql
-- 70 → 75 한 행만 바뀐다
UPDATE 수강
   SET 점수 = 점수 + 5
 WHERE 점수 < (SELECT AVG(점수)
                 FROM 수강);
```

평균은 85이고, 85보다 낮은 점수는 70 하나다. 그 행을 75로 바꾸면 평균이 86으로 오르고 85점 두 행도 평균보다 낮아지지만, 그 행들은 바뀌지 않는다. 표준은 부속 질의를 문장이 시작할 때의 데이터로 한 번 계산한 것처럼 처리한다. 한 행을 바꿀 때마다 조건이 다시 계산된다면 결과가 행을 처리하는 순서에 따라 달라질 것이다. 같은 이유로 `SET a = b, b = a`는 표준에서 두 값을 맞바꾼다. H2와 SQLite에서 그렇게 된다.

{{< callout type="warning" >}}
MySQL은 여기서 둘 다 다르다. 바꾸는 테이블을 `WHERE`의 부속 질의에서 다시 읽으면 `You can't specify target table '수강' for update in FROM clause`(오류 1093)로 거부한다. 부속 질의를 한 겹 더 감싸 파생 테이블로 만들거나 평균을 먼저 구해 변수에 담는다. 또 MySQL의 단일 테이블 `UPDATE`는 `SET`을 왼쪽부터 차례로 적용해서, `SET a = b, b = a`는 a에 b를 넣은 뒤 그 새 a를 b에 넣어 둘 다 b가 된다.
{{< /callout >}}

### 6.3 DELETE

```sql
-- 미채점 수강 삭제
DELETE FROM 수강
 WHERE 점수 IS NULL;

-- 거부: 수강이 홍길동을 참조한다
DELETE FROM 학생
 WHERE 학번 = '23001';
```

`DELETE`도 외래 키의 규칙을 따른다. 수강의 외래 키에 삭제 규칙을 적지 않았으니(`NO ACTION`) 수강이 남아 있는 학생은 지울 수 없다. 반대로 학생의 외래 키는 `ON DELETE SET NULL`이라 학과 BA를 지우면 거부되지 않고 김영희의 학과코드가 `NULL`이 된다. 규칙별 동작은 [관계 데이터 모델](../relational-model)의 7절에 있다. 부속 질의의 `NOT IN`으로 지울 행을 고르다가 `NULL` 때문에 아무것도 지워지지 않는 일은 [관계 데이터 연산](../relational-operation)의 6.2에서 본 그대로다.

{{< callout type="warning" >}}
`UPDATE`와 `DELETE`에서 `WHERE`를 빠뜨리면 모든 행이 바뀐다. 오류도 경고도 없다. 실행 전에 같은 `WHERE`로 `SELECT COUNT(*)`를 먼저 돌려 바뀔 행 수를 확인하고, 대화형으로 고칠 때는 트랜잭션을 열고 실행한 뒤 결과를 보고 `COMMIT`이나 `ROLLBACK`을 한다. MySQL 클라이언트는 `SET sql_safe_updates = 1`로 키 조건 없는 `UPDATE`와 `DELETE`를 거부하게 할 수 있다.
{{< /callout >}}

### 6.4 있으면 고치고 없으면 넣기

점수를 올릴 때 수강 행이 있으면 점수를 고치고, 없으면 새로 넣어야 하는 경우가 흔하다. `SELECT`로 있는지 본 뒤 `INSERT`나 `UPDATE`를 하면, 두 세션이 동시에 "없음"을 보고 둘 다 `INSERT`해 하나가 기본키 위반으로 실패할 수 있다. 한 문장으로 하는 방법이 제품마다 있다.

```sql
-- PostgreSQL, SQLite (3.24부터)
INSERT INTO 수강
  (학번, 과목번호, 점수)
VALUES ('23002', 'OS201', 93)
ON CONFLICT (학번, 과목번호)
DO UPDATE SET 점수 = excluded.점수;
```

김영희의 OS201이 이미 있으니 점수가 90에서 93으로 바뀐다. 같은 문장을 `('23002', 'DB101', 88)`로 실행하면 없는 행이라 새로 들어간다. `excluded`는 넣으려다 충돌한 행을 가리킨다.

| 제품 | 문법 |
|:---|:---|
| 표준, Oracle, SQL Server, PostgreSQL(15부터), H2 | `MERGE INTO ... USING ... WHEN MATCHED THEN UPDATE ... WHEN NOT MATCHED THEN INSERT ...` |
| PostgreSQL, SQLite | `INSERT ... ON CONFLICT (키) DO UPDATE SET ...` |
| MySQL | `INSERT ... ON DUPLICATE KEY UPDATE ...` |

## 7. 뷰

뷰는 `SELECT` 문에 이름을 붙여 데이터 사전에 저장한 것이다. 데이터를 따로 저장하지 않고 정의만 저장하므로 가상 테이블이라고도 한다. [데이터베이스 시스템](../db-system)에서 외부 스키마를 만드는 수단으로 봤고, 뷰를 조회하면 DBMS가 뷰 이름을 정의로 펼친 뒤 실행한다는 것도 봤다. 뷰가 기대는 실제 테이블을 기본 테이블(base table)이라 하고, 뷰는 다른 뷰 위에도 만들 수 있다.

```sql
CREATE VIEW 뷰 [(열, ...)]
AS SELECT 문
[WITH CHECK OPTION];
```

### 7.1 뷰 만들고 쓰기

학생마다 수강 수와 평균 점수를 보는 뷰를 만든다. 뷰 이름 뒤의 열 목록을 빼면 `SELECT` 절의 열 이름이 뷰의 열 이름이 된다. 그래서 `COUNT(...)` 같은 식에는 `AS 수강수`처럼 별칭을 붙인다. Oracle과 SQL Server는 이름 없는 식이 든 뷰를 거부한다.

```sql
CREATE VIEW 학생성적 AS
SELECT s.학번, s.이름,
       COUNT(e.과목번호) AS 수강수,
       AVG(e.점수)       AS 평균
  FROM 학생 s
  LEFT JOIN 수강 e
    ON e.학번 = s.학번
 GROUP BY s.학번, s.이름;
```

```sql
SELECT * FROM 학생성적;

SELECT 이름, 평균
  FROM 학생성적
 WHERE 평균 >= 80;
```

```text
학번   이름    수강수  평균
23001  홍길동  3       88.33
23002  김영희  1       90
23003  이철수  2       70
23004  박민수  0       NULL
```

외부 조인과 `GROUP BY`가 뷰 정의 안에 숨었다. 쓰는 쪽은 테이블 하나를 조회하듯 `WHERE`만 붙이면 되고, 둘째 질의는 홍길동과 김영희를 돌려준다. 이 질의를 받은 DBMS는 뷰를 정의로 펼쳐 `학생성적` 자리에 위의 `SELECT`를 넣고, `WHERE 평균 >= 80`을 `HAVING AVG(e.점수) >= 80`처럼 그 안에 녹여 넣을 수 있다. 뷰는 결과를 저장해 두는 것이 아니라 매번 정의를 다시 실행한다. 그래서 수강에 행이 더해지면 다음 조회부터 뷰의 결과에도 곧바로 반영된다.

| 장점 | 왜 |
|:---|:---|
| 복잡한 질의를 숨긴다 | 조인과 집계를 한 번 정의해 두면 쓰는 쪽은 테이블처럼 조회한다 |
| 보안 | 민감한 열이나 행을 뺀 뷰만 조회하게 하면 원래 테이블을 보여 주지 않아도 된다 ([보안과 권한 관리](../security-authorization)) |
| 논리적 데이터 독립성 | 테이블 구조가 바뀌어도 뷰 정의만 고치면 뷰를 쓰는 질의는 그대로다 ([데이터베이스 시스템](../db-system)) |

| 단점 | 왜 |
|:---|:---|
| 바꿀 수 없는 뷰가 많다 | 뷰의 행이 원래 테이블의 어느 행인지 정해지지 않으면 바꿀 곳이 없다 (7.2) |
| 성능이 숨는다 | 뷰 위에 뷰를 쌓으면 짧은 질의가 실제로는 큰 조인과 집계가 된다 |
| 정의가 테이블에 묶인다 | 뷰가 쓰는 테이블이나 열을 지우려 하면 거부되거나 뷰가 깨진다 |

마지막 줄은 H2에서 그대로 보인다. 뷰 `학생성적`을 만든 뒤 `DROP TABLE 학생`을 실행하면 `Cannot drop "학생" because "학생성적, FK_수강_학생" depends on it`이 나온다. 뷰는 `DROP VIEW 학생성적`으로 지운다. 뷰를 지우는 것은 `DROP VIEW`다. 정의만 지우고 기본 테이블의 행은 그대로 둔다. 그 뷰 위에 만든 다른 뷰가 있으면 PostgreSQL은 거부하고(`CASCADE`를 붙이면 함께 지운다), Oracle은 지우되 기대던 뷰를 쓸 수 없는 상태로 남긴다.

{{< callout type="info" >}}
결과를 실제로 저장해 두는 뷰도 있다. 구체화된 뷰(materialized view)다. PostgreSQL과 Oracle이 지원하고, 무거운 집계를 미리 계산해 두고 빠르게 읽을 때 쓴다. 대신 원래 테이블이 바뀌어도 저절로 따라가지 않아서, PostgreSQL은 `REFRESH MATERIALIZED VIEW`로 다시 계산해야 한다. 지금 읽는 값이 언제 계산된 것인지를 늘 알고 써야 한다.
{{< /callout >}}

### 7.2 뷰를 통한 변경

뷰에도 `INSERT`, `UPDATE`, `DELETE`를 할 수 있다. 실제로 바뀌는 것은 원래 테이블이다. 그래서 뷰의 행 하나가 원래 테이블의 행 하나에 정확히 대응할 때만 바꿀 수 있다.

| 이런 뷰는 바꿀 수 없다 | 왜 |
|:---|:---|
| `GROUP BY`나 집계 함수가 있다 | `학생성적`의 평균을 100으로 바꾸라는 것은 어느 수강의 점수를 얼마로 바꾸라는 것인지 정해지지 않는다 |
| `DISTINCT`가 있다 | 뷰의 한 행이 원래 테이블의 여러 행이 합쳐진 것이다 |
| 식으로 계산한 열 (`점수 + 5`) | 계산 결과를 바꾸려면 원래 값을 거꾸로 구해야 한다 |
| 여러 테이블의 조인 | 어느 테이블을 바꿀지 모호하다. 제품에 따라 한 테이블의 열만 바꾸는 것은 허용한다 |
| `NOT NULL`이고 기본값 없는 열이 빠졌다 | `INSERT`할 때 그 열에 넣을 값이 없다 (`UPDATE`, `DELETE`는 된다) |

한 테이블에서 행과 열을 고르기만 한 뷰는 바꿀 수 있다. MySQL, PostgreSQL(9.3부터), Oracle, SQL Server가 그렇다. SQLite와 H2의 뷰는 읽기만 되고, 바꾸려면 `INSTEAD OF` 트리거를 따로 만든다. 교재는 기본 테이블의 기본키가 빠진 뷰는 바꿀 수 없다고 하지만, 실제 제품에서 막히는 것은 `INSERT`다. 뷰로 행을 넣으면 뷰에 없는 열은 기본값이나 `NULL`로 채워지는데, 기본값이 없는 기본키 열은 `NULL`이 될 수 없어 거부된다. `UPDATE`와 `DELETE`는 된다.

```sql
CREATE VIEW CS학생 AS
SELECT 학번, 이름, 학년, 학과코드
  FROM 학생
 WHERE 학과코드 = 'CS';

-- 이철수가 뷰에서 사라진다
UPDATE CS학생
   SET 학과코드 = 'BA'
 WHERE 학번 = '23003';
```

CS 학생만 보이는 뷰로 이철수를 BA로 옮겼다. 학생 테이블에는 정상적으로 반영되지만, 이제 이철수는 CS가 아니니 `CS학생`을 조회하면 보이지 않는다. 같은 뷰로 BA 학생을 `INSERT`해도 들어가기는 하지만 뷰에서는 보이지 않는다. 뷰로 넣은 행을 그 뷰로 다시 볼 수 없는 것이다. 뷰를 보안 경계로 쓰는 경우라면 CS 담당자가 다른 학과의 데이터를 만들 수 있다는 뜻이기도 하다.

`WITH CHECK OPTION`을 붙이면 뷰의 조건을 벗어나는 변경을 거부한다.

```sql
CREATE VIEW CS학생 AS
SELECT 학번, 이름, 학년, 학과코드
  FROM 학생
 WHERE 학과코드 = 'CS'
WITH CHECK OPTION;
```

이제 위의 `UPDATE`와 BA 학생 `INSERT`는 모두 거부되고, CS 학생의 학년을 바꾸는 것처럼 바뀐 뒤에도 뷰에 남는 변경만 된다. 뷰로 바꾸기를 허용한다면 `WITH CHECK OPTION`을 기본으로 붙인다.

## 8. 인덱스

### 8.1 만들기

인덱스는 열 값으로 행의 위치를 빨리 찾는 보조 구조다. B+Tree의 구조와 쓰기 비용은 [DBMS 개요](../dbms-overview)에서 봤다. [데이터베이스 시스템](../db-system)에서 말한 대로 인덱스는 SQL 표준에 없는 내부 스키마의 일이라 문법이 제품마다 조금씩 다르지만, 기본형은 거의 같다.

```sql
-- 단일 열 인덱스
CREATE INDEX idx_학생_이름
    ON 학생 (이름);

-- 복합 인덱스: 열 순서가 중요하다
CREATE INDEX idx_수강_과목_점수
    ON 수강 (과목번호, 점수);

-- 유일 인덱스: 값이 겹치면 거부
CREATE UNIQUE INDEX idx_과목_과목명
    ON 과목 (과목명);

-- 삭제 (MySQL은 ON 테이블을 붙인다)
DROP INDEX idx_학생_이름;
```

`PRIMARY KEY`와 `UNIQUE` 제약을 걸면 DBMS가 유일 인덱스를 저절로 만든다. 값이 겹치는지 검사하려면 같은 값을 빨리 찾아야 하기 때문이다. 외래 키는 제품마다 다르다. MySQL과 H2는 외래 키 열에 인덱스를 저절로 만들고, PostgreSQL, Oracle, SQLite는 만들지 않는다.

### 8.2 복합 인덱스는 왼쪽 열부터

복합 인덱스는 첫 열로 정렬하고, 첫 열이 같으면 둘째 열로 정렬한 구조다. 전화번호부가 성으로 정렬되고 성이 같으면 이름으로 정렬된 것과 같다. 이름만 알아서는 전화번호부를 처음부터 끝까지 넘겨야 한다.

수강의 기본키 `(학번, 과목번호)`에 만들어진 인덱스로 확인해 보자. SQLite에서 `EXPLAIN QUERY PLAN`을 붙이면 실행 계획이 나온다.

```text
① WHERE 학번 = '23001'
SEARCH 수강 USING INDEX
  sqlite_autoindex_수강_1 (학번=?)

② WHERE 과목번호 = 'DB101'
SCAN 수강

③ 과목번호 인덱스를 만든 뒤의 ②
SEARCH 수강 USING INDEX
  idx_수강_과목 (과목번호=?)
```

`SEARCH`는 인덱스로 찾아 들어간 것이고 `SCAN`은 테이블을 처음부터 끝까지 읽은 것이다. ①은 인덱스의 첫 열로 찾으니 인덱스를 쓴다. ②는 둘째 열만으로 찾으니 쓰지 못한다. ③은 `CREATE INDEX idx_수강_과목 ON 수강 (과목번호)`를 실행한 뒤의 ②다. 수강의 외래 키 `과목번호`로 과목별 수강을 찾거나, 과목을 지울 때 참조하는 수강을 찾는 일이 모두 ②의 모양이다. 외래 키 열에 인덱스를 따로 두라는 [관계 데이터 모델](../relational-model)의 조언이 이것이다. 8.1의 `idx_수강_과목_점수`도 첫 열이 과목번호라 ②에 쓰인다.

### 8.3 인덱스를 못 쓰는 조건

첫째 원리의 다른 면이다. SQL은 무엇을만 적지만, 조건을 어떤 모양으로 적느냐에 따라 옵티마이저가 인덱스를 쓸 수 있는지가 갈린다. 인덱스에는 열 값이 그대로 정렬되어 있으니, 열을 가공한 결과로는 그 정렬을 따라갈 수 없다. 학생의 기본키와 이름 인덱스, 수강의 점수 인덱스(`CREATE INDEX idx_수강_점수 ON 수강 (점수)`)를 둔 SQLite에서 계획을 보면 다음과 같다.

| 인덱스를 못 쓰는 조건 | SQLite 계획 | 고쳐 쓴 조건 | SQLite 계획 |
|:---|:---|:---|:---|
| `SUBSTR(학번, 1, 2) = '23'` | `SCAN` | `학번 >= '23' AND 학번 < '24'` | `SEARCH` |
| `점수 + 5 > 90` | `SCAN` | `점수 > 85` | `SEARCH` |
| `이름 LIKE '%수'` | `SCAN` | 앞이 고정된 패턴(`'김%'`)으로 바꿀 수 없다면 전문 검색 | - |

열에 함수나 연산을 씌우지 말고, 상수 쪽으로 옮긴다. `YEAR(신청일) = 2024` 같은 조건도 같은 이유로 `신청일 >= '2024-01-01' AND 신청일 < '2025-01-01'`로 쓴다. 가공한 값으로 자주 찾는다면 PostgreSQL, Oracle, MySQL(8.0.13부터)이 지원하는 함수 기반 인덱스(`CREATE INDEX ... ON 학생 (SUBSTR(학번, 1, 2))`)를 만드는 방법도 있다.

{{< callout type="warning" >}}
타입이 다른 값과 비교하면 DBMS가 몰래 열을 가공한다. 학번은 `CHAR(5)`인데 `WHERE 학번 = 23001`처럼 숫자로 비교하면, MySQL은 모든 행의 학번을 숫자로 바꿔 비교하므로 학번 인덱스를 쓰지 못한다. Oracle도 열 쪽에 `TO_NUMBER`를 씌운다. 결과도 달라질 수 있다. 숫자로 바꾸면 `'023001'`과 `'23001'`이 같아진다. SQLite는 상수 쪽을 문자열로 바꿔 인덱스를 쓴다. H2는 홍길동을 맞게 돌려주지만 실행 계획을 보면 학생 테이블을 통째로 읽는다(`tableScan`). PostgreSQL은 타입이 맞지 않는다며 거부한다. 열 타입과 같은 타입의 값으로 비교하는 것이 어디서나 안전하다. 프로그램에서 `PreparedStatement`에 값을 넣을 때도 `setInt`가 아니라 `setString`을 쓴다.
{{< /callout >}}

실행 계획은 MySQL과 PostgreSQL에서 `EXPLAIN`, Oracle에서 `EXPLAIN PLAN FOR`, SQLite에서 `EXPLAIN QUERY PLAN`으로 본다. 출력 모양은 제품마다 다르지만 읽는 요령은 같다. 큰 테이블을 처음부터 끝까지 읽는 단계(`SCAN`, `Seq Scan`, `TABLE ACCESS FULL`, MySQL의 `type: ALL`)가 있는지 먼저 찾는다.

### 8.4 인덱스 설계 기준

| 상황 | 인덱스 | 왜 |
|:---|:---|:---|
| `WHERE`, `JOIN`, `ORDER BY`에 자주 쓰는 열 | 유리 | 찾기, 짝 맞추기, 정렬을 인덱스의 정렬 순서로 대신한다 |
| 값이 다양한 열 (학번, 이름) | 유리 | 한 값으로 찾으면 몇 행만 남는다 |
| 값의 종류가 적은 열 (성별, 휴학 여부) | 불리 | 한 값이 전체의 절반이면 인덱스를 거쳐 행을 하나씩 찾는 것보다 테이블을 통째로 읽는 편이 빠르다 |
| 작은 테이블 | 불리 | 테이블 전체가 몇 페이지라 인덱스를 거치는 비용이 더 크다 |
| 쓰기가 아주 잦은 열 | 불리 | `INSERT`, `UPDATE`, `DELETE`마다 인덱스도 고쳐야 한다 |

`SELECT`에 필요한 열이 모두 인덱스 안에 있으면 테이블을 읽지 않고 인덱스만으로 답을 낼 수 있다. 이런 인덱스를 커버링 인덱스라 한다. 8.1의 `idx_수강_과목_점수 (과목번호, 점수)`로 SQLite의 계획을 보면 차이가 드러난다.

```text
SELECT 점수 ... WHERE 과목번호 = ?
SEARCH 수강 USING COVERING INDEX
  idx_수강_과목_점수 (과목번호=?)

SELECT 학번, 점수 ... (조건 같음)
SEARCH 수강 USING INDEX
  idx_수강_과목_점수 (과목번호=?)
```

점수만 고르면 인덱스 안에서 끝난다(`COVERING`). 인덱스에 없는 학번을 더하면 인덱스로 찾은 뒤 행마다 테이블을 한 번씩 더 읽는다. 3.2에서 `SELECT *`를 피하라고 한 이유 하나가 이것이다. 어느 열에 어떤 인덱스를 둘지 정하는 일은 [데이터베이스 설계](../database-design)의 물리적 설계에서 다시 본다.

## 9. 윈도 함수

### 9.1 행을 합치지 않는 집계

`GROUP BY`는 그룹마다 한 행으로 합친다. 그래서 "각 수강 점수와 그 과목의 평균"처럼 원래 행과 그룹의 계산 결과를 한 줄에 놓으려면 5.4처럼 집계 결과를 다시 조인해야 했다. 윈도 함수는 행을 합치지 않고, 각 행 옆에 그 행이 속한 범위(윈도)의 계산 결과를 붙인다.

```sql
함수(인자) OVER (
  [PARTITION BY 나눌 열]
  [ORDER BY 정렬 열]
  [ROWS | RANGE 틀]
)
```

```sql
SELECT 학번, 과목번호, 점수,
       AVG(점수) OVER (
         PARTITION BY 과목번호)
         AS 과목평균
  FROM 수강
 ORDER BY 과목번호, 학번;
```

```text
학번   과목번호  점수  과목평균
23001  DB101     95    82.5
23003  DB101     70    82.5
23001  NW301     85    85
23001  OS201     85    87.5
23002  OS201     90    87.5
23003  OS201     NULL  87.5
```

여섯 행이 그대로 나오고, 각 행에 자기 과목의 평균이 붙었다. `PARTITION BY`는 `GROUP BY`처럼 행을 나누지만 합치지는 않는다. 집계 함수 대부분을 `OVER`와 함께 윈도 함수로 쓸 수 있다. 윈도 함수는 3.1의 ⑤ 단계, `SELECT`에서 계산된다. `WHERE`, `GROUP BY`, `HAVING`이 끝난 뒤의 행을 본다는 뜻이다.

MySQL은 8.0부터, SQLite는 3.25부터 윈도 함수를 지원한다.

### 9.2 순위 함수

| 함수 | 동점 처리 | 95, 90, 85, 85, 70에 매기면 |
|:---|:---|:---|
| `ROW_NUMBER()` | 동점도 서로 다른 번호 | 1, 2, 3, 4, 5 |
| `RANK()` | 같은 순위, 다음 순위는 건너뛴다 | 1, 2, 3, 3, 5 |
| `DENSE_RANK()` | 같은 순위, 다음 순위는 이어진다 | 1, 2, 3, 3, 4 |

```sql
SELECT 학번, 과목번호, 점수,
       ROW_NUMBER() OVER (
         ORDER BY 점수 DESC) AS 순번,
       RANK() OVER (
         ORDER BY 점수 DESC) AS 순위,
       DENSE_RANK() OVER (
         ORDER BY 점수 DESC) AS 밀집
  FROM 수강
 ORDER BY 점수 DESC;
```

```text
학번   과목   점수  순번  순위  밀집
23001  DB101  95    1     1     1
23002  OS201  90    2     2     2
23001  OS201  85    3     3     3
23001  NW301  85    4     3     3
23003  DB101  70    5     5     4
23003  OS201  NULL  6     6     5
```

85점 두 행의 `ROW_NUMBER`는 3과 4인데, 어느 쪽이 3인지는 정해져 있지 않다. 3.4에서 본 동점 행의 순서 문제가 여기서도 그대로다. 번호가 매번 같아야 한다면 `ORDER BY 점수 DESC, 학번, 과목번호`처럼 키를 더한다. 미채점 행은 SQLite와 H2에서 `NULL`을 가장 작게 보니 꼴찌가 됐다. PostgreSQL과 Oracle에서는 가장 크게 보니 1등이 된다. 순위에서는 `NULLS LAST`를 붙이거나 `WHERE 점수 IS NOT NULL`로 미리 거른다.

#### 그룹마다 1등 고르기

3.6에서 `GROUP BY`로 풀지 못한 "과목별 최고 점수와 그 학생"이 여기서 풀린다. 과목마다 순위를 매긴 뒤 1등만 고른다.

```sql
-- 오류: 윈도 함수는 ⑤에서 계산된다
SELECT 과목번호, 학번, 점수
  FROM 수강
 WHERE RANK() OVER (
         PARTITION BY 과목번호
         ORDER BY 점수 DESC) = 1;
```

`WHERE`는 ② 단계라 순위가 아직 없다. SQLite는 `misuse of window function RANK()`를 낸다. 순위를 매기는 질의를 한 겹 감싸고, 바깥에서 고른다.

```sql
SELECT 과목번호, 학번, 점수
  FROM (SELECT 과목번호, 학번, 점수,
               RANK() OVER (
                 PARTITION BY 과목번호
                 ORDER BY 점수 DESC)
                 AS 순위
          FROM 수강) r
 WHERE 순위 = 1
 ORDER BY 과목번호;
```

```text
과목번호  학번   점수
DB101     23001  95
NW301     23001  85
OS201     23002  90
```

`RANK`를 쓴 것은 동점 1등을 모두 내려는 것이다. 한 과목에 95점이 둘이면 둘 다 나온다. 한 명만 필요하면 `ROW_NUMBER`를 쓰되, 동점일 때 누구를 고를지 정렬 키를 더해 정한다. "학년마다 한 명씩"을 원했던 3.2의 질의도 이 모양으로 푼다.

### 9.3 누계와 틀

`OVER`에 `ORDER BY`를 넣으면 집계가 윈도의 처음부터 현재 행까지로 계산된다. 누계가 이것이다.

```sql
SELECT 학번, 과목번호, 점수,
       SUM(점수) OVER (
         ORDER BY 점수 DESC) AS 누계
  FROM 수강
 WHERE 점수 IS NOT NULL
 ORDER BY 점수 DESC;
```

```text
점수  누계 (기본 틀)  누계 (ROWS)
95    95              95
90    185             185
85    355             270
85    355             355
70    425             425
```

가운데 열이 위 질의의 결과다. 85점 첫 행의 누계가 270이 아니라 355다. `ORDER BY`만 쓰면 틀(frame)의 기본값이 `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`이기 때문이다. `RANGE`는 정렬 키가 같은 행을 한 덩어리로 보아서, 현재 행과 점수가 같은 85점 행까지 모두 더한다. 행 하나씩 쌓으려면 틀을 `ROWS`로 적는다.

```sql
SUM(점수) OVER (
  ORDER BY 점수 DESC
  ROWS BETWEEN UNBOUNDED PRECEDING
           AND CURRENT ROW)
```

이것이 오른쪽 열이다. 다만 85점 두 행 가운데 어느 쪽이 270을 받을지는 여전히 정해지지 않으니, 정렬 키를 유일하게 만드는 것까지 해야 결과가 고정된다. 정렬 키가 유일하면 `RANGE`와 `ROWS`의 결과는 같다.

### 9.4 앞뒤 행 참조: LAG, LEAD

`LAG(열)`은 정렬 순서에서 바로 앞 행의 값을, `LEAD(열)`은 바로 뒤 행의 값을 가져온다. 앞 행이 없으면 `NULL`이다.

```sql
SELECT 학번, 과목번호, 점수,
       LAG(점수) OVER (
         ORDER BY 점수 DESC,
                  학번, 과목번호)
         AS 앞점수
  FROM 수강
 WHERE 점수 IS NOT NULL
 ORDER BY 점수 DESC, 학번, 과목번호;
```

```text
학번   과목번호  점수  앞점수
23001  DB101     95    NULL
23002  OS201     90    95
23001  NW301     85    90
23001  OS201     85    85
23003  DB101     70    85
```

`점수 - LAG(점수) OVER (...)`로 바로 위 사람과의 점수 차를 구하고, 날짜로 정렬하면 전날 대비 증감을 구한다. 셀프 조인으로 "바로 앞 행"을 찾으려면 조건이 복잡해지는 일을 함수 하나로 한다.

| 분류 | 함수 | 하는 일 |
|:---|:---|:---|
| 순위 | `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE(n)` | 순번, 순위, n개 구간 나누기 |
| 집계 | `SUM`, `AVG`, `COUNT`, `MAX`, `MIN` + `OVER` | 파티션 전체나 틀 안의 집계 |
| 값 참조 | `LAG`, `LEAD`, `FIRST_VALUE`, `LAST_VALUE` | 앞뒤 행, 틀의 첫 행과 끝 행의 값 |

`LAST_VALUE`도 기본 틀에 걸린다. 기본 틀은 현재 행에서 끝나므로, `ORDER BY`를 쓴 `LAST_VALUE`는 파티션의 마지막 행이 아니라 현재 행(과 동점 행)의 값을 돌려준다. 파티션의 마지막 값을 원하면 틀을 `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`으로 넓힌다.

## 10. 삽입 SQL

지금까지는 사람이 SQL을 직접 입력했다. 실제 업무에서는 응용 프로그램이 SQL을 실행하고 결과를 받아 처리한다. 프로그래밍 언어(호스트 언어) 안에 SQL 문을 넣어 쓰는 것을 삽입 SQL(embedded SQL)이라 한다. 표준은 C, COBOL 같은 언어에 `EXEC SQL`로 시작하는 문장을 넣는 방식을 정했고, [데이터베이스 시스템](../db-system)에서 본 DML 프리컴파일러가 이 문장을 뽑아 DBMS 호출로 바꾼다.

### 10.1 두 언어 사이의 틈

SQL과 호스트 언어는 다루는 단위가 다르다. SQL은 한 번에 행의 집합을 돌려주지만, C의 변수는 한 번에 값 하나만 담는다. 또 SQL에는 `NULL`이 있지만 C의 `int`에는 없다. 삽입 SQL의 문법은 이 두 틈을 메우는 장치들이다.

| 장치 | 메우는 틈 | 역할 |
|:---|:---|:---|
| 호스트 변수 (`:name`) | 값 주고받기 | SQL 문 안에서 프로그램 변수를 쓴다. 앞에 `:`를 붙여 열 이름과 구별한다 |
| `SELECT ... INTO` | 결과가 한 행일 때 | 결과 행의 열 값을 호스트 변수에 바로 담는다 |
| 커서 (`DECLARE`, `OPEN`, `FETCH`, `CLOSE`) | 결과가 여러 행일 때 | 결과 집합을 가리키며 한 행씩 꺼낸다 |
| 지시 변수 (`:score :score_ind`) | `NULL` | 값이 `NULL`이면 음수가 들어가 호스트 변수의 값을 믿지 말라고 알린다 |
| `SQLCODE`, `SQLSTATE` | 결과 상태 | 0이면 성공, 100(`SQLSTATE '02000'`)이면 더 읽을 행이 없음, 음수면 오류 |

```c
EXEC SQL BEGIN DECLARE SECTION;
  char  sno[6];
  char  name[51];
  char  cno[6];
  int   score;
  short score_ind;
EXEC SQL END DECLARE SECTION;

/* 결과가 한 행: INTO로 받는다 */
EXEC SQL SELECT 이름
           INTO :name
           FROM 학생
          WHERE 학번 = :sno;
```

학번이 기본키라 결과는 많아야 한 행이다. 결과가 여러 행일 수 있는 질의에 `INTO`를 쓰면 실행 중에 오류가 난다. 5.1의 스칼라 부속 질의와 같은 약속이다. 여러 행은 커서로 받는다. 호스트 변수는 `BEGIN DECLARE SECTION`과 `END DECLARE SECTION` 사이에 열에 맞는 타입으로 선언하고, `INTO`의 변수 수는 `SELECT`의 열 수와 같아야 한다.

```c
/* 결과가 여러 행: 커서로 하나씩 */
EXEC SQL DECLARE c CURSOR FOR
  SELECT 과목번호, 점수
    FROM 수강
   WHERE 학번 = :sno;

EXEC SQL OPEN c;
for (;;) {
  EXEC SQL FETCH c
    INTO :cno, :score :score_ind;
  if (SQLCODE == 100) break;
  if (score_ind < 0)
    printf("%s 미채점\n", cno);
  else
    printf("%s %d\n", cno, score);
}
EXEC SQL CLOSE c;
```

`OPEN`이 질의를 실행해 결과 집합을 만들고, `FETCH`가 한 행씩 꺼내 호스트 변수에 담으며, `SQLCODE`가 100이 되면 다 읽은 것이다. 23003으로 실행하면 `DB101 70`과 `OS201 미채점`이 찍힌다. C의 `int`에는 `NULL`을 담을 자리가 없으니, 지시 변수 없이 `NULL`을 받으려 하면 표준은 오류(`SQLSTATE '22002'`)로 처리한다. `DECLARE CURSOR`는 질의에 이름을 붙일 뿐 실행하지 않는다. `OPEN`이 실행하면 커서는 첫 행의 바로 앞에 놓이고 `FETCH`마다 한 행씩 내려간다. JDBC에서 `rs.next()`를 먼저 불러야 첫 행을 읽는 것도 이 때문이다. 결과 집합이 없는 `INSERT`, `UPDATE`, `DELETE`, `CREATE TABLE`은 커서 없이 실행한다.

### 10.2 오늘의 모습: JDBC

요즘 응용 프로그램은 대부분 프리컴파일 없이, 실행 중에 SQL 문자열을 드라이버를 통해 DBMS로 보낸다. 자바의 JDBC가 그렇다. 모양은 달라도 같은 틈을 같은 방식으로 메운다.

```java
String sql = "SELECT 과목번호, 점수"
    + "  FROM 수강 WHERE 학번 = ?";
try (PreparedStatement ps =
         conn.prepareStatement(sql)) {
  ps.setString(1, sno);
  try (ResultSet rs =
           ps.executeQuery()) {
    while (rs.next()) {
      String cno = rs.getString(1);
      Integer score = rs.getObject(
          2, Integer.class);
      // 미채점이면 score == null
    }
  }
}
```

| 삽입 SQL | JDBC | 주의 |
|:---|:---|:---|
| 호스트 변수 `:sno` | 자리 표시자 `?`와 `setString` | 값을 SQL 문자열에 이어 붙이지 않는다. SQL 인젝션을 막는 핵심이다 ([보안과 권한 관리](../security-authorization)) |
| `DECLARE CURSOR`, `OPEN` | `executeQuery()`가 돌려주는 `ResultSet` | `ResultSet`이 커서다 |
| `FETCH` | `rs.next()` | 다음 행이 없으면 `false` (`SQLCODE` 100) |
| `CLOSE` | `close()`, try-with-resources | 닫지 않으면 DBMS 쪽 커서와 연결 자원이 남는다 |
| 지시 변수 | `getObject(.., Integer.class)`, `wasNull()` | `getInt`는 `NULL`을 0으로 돌려준다 |

마지막 줄이 실무에서 자주 걸린다. `rs.getInt("점수")`는 미채점 행에서 0을 돌려준다. 그 값으로 평균을 내면 3.5에서 본 70.83이 85.0 대신 나온다. SQL의 `NULL`이 호스트 언어로 넘어오는 순간 0이 되지 않게 하려면 `null`을 담을 수 있는 `Integer`로 받는다. 집합을 다루는 SQL과 객체를 다루는 언어 사이의 틈은 ORM에서 더 커지는데, [JPA](../../java/jpa/01-jpa-intro)가 그 틈을 패러다임 불일치라는 이름으로 다룬다.

이 장의 문법은 [데이터베이스 설계](../database-design)에서 E-R 다이어그램을 테이블로 옮길 때, [정규화](../normalization)에서 테이블을 나누고 다시 조인할 때 그대로 쓰인다. 여러 문장을 한 작업으로 묶는 `COMMIT`과 `ROLLBACK`은 [회복과 병행 제어](../recovery-concurrency)에서, 권한을 주는 `GRANT`와 뷰를 이용한 접근 제어는 [보안과 권한 관리](../security-authorization)에서 본다.

## 핵심 정리

| 항목 | 핵심 | 왜 |
|:---|:---|:---|
| 선언적 언어 | 무엇을만 적고 방법은 옵티마이저가 정한다 | 인덱스를 더해도 질의는 그대로지만, 인덱스를 쓸 수 있는 모양으로 적어야 빠르다 |
| 논리적 처리 순서 | `FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `DISTINCT` → `ORDER BY` → `FETCH` | 별칭, 집계, 윈도 함수를 어느 절에서 쓸 수 있는지가 여기서 정해진다 |
| 제약조건 이름 | `CONSTRAINT 이름`을 붙인다 | 오류 메시지와 `DROP CONSTRAINT`가 이름으로 가리킨다 |
| `ALTER TABLE` | 기존 행도 새 규칙을 지켜야 한다 | `DEFAULT` 없는 `NOT NULL` 열, 기존 값이 어기는 `CHECK`는 거부된다 |
| `DELETE` / `TRUNCATE` / `DROP` | 행 / 모든 행 / 정의까지 | 뒤의 둘은 DDL이라 MySQL, Oracle에서는 되돌릴 수 없다 |
| `WHERE`와 `NULL` | 참인 행만 남는다 | `= NULL`, `NOT`, `NOT IN`, `CASE`의 `ELSE`가 `NULL` 행을 엉뚱한 쪽으로 보낸다 |
| `ORDER BY` | 정렬 키가 같은 행의 순서는 정해지지 않는다 | 페이지를 나눌 때는 기본키를 더해 순서를 유일하게 만든다 |
| 집계 함수 | `COUNT(*)` 말고는 `NULL`을 뺀다. 빈 집합의 `SUM`은 `NULL` | `AVG`의 분모가 달라지고, 0이 필요하면 집계 바깥에서 `COALESCE`한다 |
| `GROUP BY` | `SELECT`에는 그룹 키와 집계만 | 그룹마다 값이 하나로 정해지는 것만 낼 수 있다 |
| `WHERE` / `HAVING` | 묶기 전의 행 / 묶은 뒤의 그룹 | 집계 조건은 `HAVING`, 나머지는 `WHERE`에서 먼저 줄인다 |
| 조인과 집계 | 1:N 조인은 행을 불린다 | 셀 대상이 한쪽이면 `COUNT(DISTINCT)`나 `EXISTS`로 센다 |
| 스칼라 부속 질의 | 한 행 한 열을 약속한다 | 여러 행이면 오류(SQLite는 첫 행), 0행이면 `NULL` |
| `ALL` / `NOT IN` | 목록 전체와 비교한다 | 목록에 `NULL`이 있으면 참이 될 수 없고, 목록이 비면 늘 참이다 |
| 수정 문의 원자성 | 문장 하나는 전부 되거나 전부 안 된다 | 한 행이 제약을 어기면 문장 전체가 취소되고, 부속 질의는 바꾸기 전 값으로 계산된다 |
| 뷰 | 이름 붙여 저장한 질의 | 행이 원래 테이블의 한 행에 대응할 때만 바꿀 수 있고, `WITH CHECK OPTION`이 조건 밖으로 나가는 변경을 막는다 |
| 인덱스 | 복합 인덱스는 왼쪽 열부터, 열은 가공하지 않는다 | 인덱스에는 열 값 그대로의 정렬만 있다 |
| 윈도 함수 | 행을 합치지 않고 범위를 계산한다 | `WHERE`에서 못 쓰니 감싸서 고르고, 누계의 기본 틀은 동점을 한 덩어리로 본다 |
| 삽입 SQL | 호스트 변수, 커서, 지시 변수 | 집합과 `NULL`이 있는 SQL과 한 값씩 다루는 언어 사이의 틈을 메운다 |

{{< callout type="info" >}}
**용어 정리**
- **SQL (Structured Query Language)**: 관계 데이터베이스의 표준 질의 언어. 정의, 조작, 제어를 모두 한다
- **방언 (Dialect)**: 제품마다 표준에 더하거나 다르게 구현한 문법
- **열 제약 / 테이블 제약**: 열 정의 바로 뒤에 붙인 제약 / 열 정의들 아래에 따로 적은 제약. 여러 열에 걸리면 테이블 제약
- **논리적 처리 순서**: `SELECT` 문의 결과를 정의하는 절의 계산 순서. 실제 실행 순서와는 다를 수 있다
- **집계 함수 (Aggregate Function)**: 여러 행으로 값 하나를 계산하는 함수. `COUNT(*)` 말고는 `NULL`을 뺀다
- **부속 질의 (Subquery)**: 다른 SQL 문 안에 괄호로 넣은 `SELECT` 문
- **스칼라 부속 질의**: 한 행 한 열, 즉 값 하나를 돌려주는 부속 질의
- **상관 부속 질의 (Correlated Subquery)**: 바깥 질의의 열을 쓰는 부속 질의
- **인라인 뷰 (Inline View)**: `FROM` 절에 넣은 부속 질의
- **공통 테이블 식 (CTE)**: `WITH`로 이름을 붙인, 그 문장 안에서만 쓰는 질의. `WITH RECURSIVE`는 재귀 질의
- **뷰 (View)**: 이름을 붙여 데이터 사전에 저장한 질의. 가상 테이블
- **WITH CHECK OPTION**: 뷰의 조건을 벗어나는 변경을 거부하는 옵션
- **구체화된 뷰 (Materialized View)**: 질의 결과를 실제로 저장해 두는 뷰
- **복합 인덱스**: 여러 열로 만든 인덱스. 왼쪽 열부터 정렬된다
- **커버링 인덱스 (Covering Index)**: 질의에 필요한 열을 모두 담아 테이블을 읽지 않게 하는 인덱스
- **실행 계획 (Execution Plan)**: 옵티마이저가 고른 질의 처리 방법. `EXPLAIN`으로 본다
- **윈도 함수 (Window Function)**: 행을 합치지 않고 각 행에 범위의 계산 결과를 붙이는 함수
- **틀 (Frame)**: 윈도 함수가 계산에 쓰는 행의 범위. `ROWS`는 행 단위, `RANGE`는 정렬 키 값 단위
- **삽입 SQL (Embedded SQL)**: 호스트 언어 안에 넣어 쓰는 SQL
- **호스트 변수 / 지시 변수**: SQL 문 안에서 쓰는 프로그램 변수 / 그 값이 `NULL`인지 알려 주는 변수
- **커서 (Cursor)**: 여러 행의 결과 집합을 가리키며 한 행씩 꺼내게 하는 장치
{{< /callout >}}
