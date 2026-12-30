---
title: "Chapter 10. 날짜와 시간 & 형식화"
description: "시점과 달력과 시계로 적은 날짜와 시각이 다른 것이라는 것, java.time의 날짜와 시간 값은 바꿀 수 없고 무엇을 담는지는 타입이 정한다는 것, 값과 그 값을 적은 글이 다른 것이라는 것을 바탕으로 LocalDate와 LocalDateTime, Instant와 시간대, Period와 Duration, DateTimeFormatter, DecimalFormat과 MessageFormat, Date와 Calendar를 살펴본다"
summary: "두 도시의 회의 약속, 날짜와 시각을 담는 타입, 바꿀 수 없는 값, 시점과 시간대, Period와 Duration, DateTimeFormatter, DecimalFormat과 MessageFormat, Date와 Calendar"
date: 2026-01-06
weight: 10
---

날짜와 시간을 다루는 코드에서는 이상해 보이는 일을 몇 가지 만난다. `date.plusDays(1);`을 실행해도 `date`가 담은 날짜는 그대로다. 1월 31일에 한 달을 두 번 더한 날짜와 두 달을 한 번 더한 날짜가 다르다. 2024년 1월 15일 14시 30분에 서울의 시간대와 뉴욕의 시간대를 붙이면 14시간 떨어진 두 시점이 된다. 하루를 더한 결과와 24시간을 더한 결과가 다른 날이 있다. 1234.5를 소수 자리 없이 적은 글이 `1,235`가 아니라 `1,234`가 되기도 하고, 연도 2024를 문장에 채운 글이 `2,024`가 되기도 한다. 이 장은 이 일들을 세 원리로 설명한다.

첫째, **시점과, 달력과 시계로 적은 날짜와 시각은 다른 것이다.** 시점은 시간의 흐름 위의 한 점이고 어느 곳에서나 같다. 날짜와 시각은 그 시점을 한 지역의 달력과 시계로 읽은 것이어서 지역마다 다르다. 둘 사이를 잇는 규칙이 시간대다. 날짜와 시각만으로는 시점이 정해지지 않는다. 간격도 둘로 나뉜다. 하루와 한 달은 달력으로 센 간격이고, 24시간은 흐른 시간의 길이다.

둘째, **`java.time`의 날짜와 시간 값은 바꿀 수 없고, 무엇을 담는지는 타입이 정한다.** `java.time` 패키지에는 날짜만 담는 타입, 시각만 담는 타입, 둘을 다 담는 타입, 시간대까지 담는 타입, 시점을 담는 타입이 따로 있다. 타입마다 답할 수 있는 물음과 할 수 있는 계산이 다르고, 달력에 없는 날짜로는 객체가 만들어지지 않는다. 만든 객체는 내용을 바꿀 수 없어서, 더하고 고치는 메서드는 원래 객체를 그대로 두고 결과를 담은 객체를 돌려준다.

셋째, **값과 그 값을 적은 글은 다른 것이다.** 한 날짜를 적는 글은 여럿이고, 한 수를 적는 글도 여럿이다. 값을 글로 적는 일과 글을 읽어 값을 만드는 일은 포매터라는 객체가 맡는다. 포매터는 값과 글 사이를 오가는 규칙을 담는다. 글의 모양은 패턴으로 정하고, 요일의 이름이나 소수점의 기호는 로케일에 따라 달라진다. 글에서 값을 읽으려면 그 글을 적은 형식을 알아야 한다.

---

## 1. 두 도시의 회의 약속

서울 사무실과 뉴욕 사무실이 전화로 회의를 한다. 두 사무실의 벽에 걸린 달력은 2024년의 달력이다. 회의가 시작되는 때는 하나다. 두 사무실의 전화가 같이 울린다. 그런데 그때 두 사무실의 벽에 걸린 달력과 시계가 가리키는 것은 다르다.

```text
┌─ 서울 사무실의 달력과 시계 ──┐
│ 1월 15일 14시 30분           │
└──────────────────────────────┘
```

```text
┌─ 뉴욕 사무실의 달력과 시계 ──┐
│ 1월 15일 0시 30분            │
└──────────────────────────────┘
```

회의가 시작되는 때처럼 시간의 흐름 위에 있는 한 점을 시점이라 하자. 시점은 하나인데, 그것을 달력과 시계로 읽은 날짜와 시각은 곳에 따라 다르다.

서울 사무실이 뉴욕 사무실에 쪽지를 보낸다. 쪽지에는 "1월 15일 14시 30분에 회의"라고만 적혀 있다. 이 쪽지로는 회의가 시작되는 시점이 정해지지 않는다. 서울의 14시 30분이라면 뉴욕 사무실은 0시 30분에 전화를 받아야 한다. 뉴욕의 14시 30분이라면 서울 사무실은 이튿날 4시 30분에 전화를 걸어야 한다. 두 시점은 14시간 떨어져 있다. "서울의 시각으로"라는 말이 같이 적혀야 시점이 하나로 정해진다.

어느 곳의 것인지를 적지 않아도 되는 값도 있다. 직원이 태어난 날인 2000년 5월 15일은 날짜일 뿐이고 시각이 없다. 출근 시각 9시는 시각일 뿐이고 날짜가 없다. 날짜에 몇 시인지를 묻거나 시각에 몇 월인지를 묻는 것은 뜻이 없는 물음이다.

두 도시의 시계가 몇 시간 차이 나는지도 정해진 수 하나가 아니다. 뉴욕은 봄에 시계를 한 시간 앞으로 돌리고 가을에 한 시간 뒤로 돌린다. 그래서 서울과 뉴욕의 차이는 1월에는 14시간이고 7월에는 13시간이다. 이 해에 뉴욕이 시계를 앞으로 돌리는 날은 3월 10일이다. 그날의 뉴욕은 이렇다.

```text
┌──────── 뉴욕의 3월 10일 ─────────┐
│ 1시 59분 다음이 3시 0분이다      │
│ 2시 30분이라는 시각은 없다       │
│ 하루의 길이는 23시간이다         │
└──────────────────────────────────┘
```

3월 9일 12시에 뉴욕 사무실이 "하루 뒤에 다시 회의"라고 하면 다음 회의는 3월 10일 12시다. "24시간 뒤에 다시 회의"라고 하면 3월 10일 13시다. 하루는 달력의 날짜를 한 칸 넘기는 간격이고, 24시간은 흐른 시간의 길이다. 한 달은 더 그렇다. 한 달 뒤는 달력을 한 장 넘겨 같은 날을 찾은 것이고, 그 사이의 날수는 달마다 다르다. 넘긴 달에 그 날이 없으면 어느 날로 할지도 정해야 한다.

서울 사무실의 게시판에는 약속을 적은 쪽지가 한 장 붙어 있고, 여러 사람이 그 쪽지를 보고 움직인다. 한 사람이 제 일정을 하루 미루려고 쪽지의 날짜를 고쳐 적으면, 쪽지를 보던 모든 사람의 약속이 바뀐다. 그래서 이 사무실은 쪽지를 고쳐 적지 않는다. 하루 뒤의 날짜가 필요한 사람은 새 쪽지에 그 날짜를 적어 가진다. 게시판의 쪽지는 그대로다.

날짜 하나를 종이에 적는 방법은 여럿이다.

```text
┌────── 같은 날짜를 적은 글 ───────┐
│ 2024-01-15                       │
│ 2024년 1월 15일 월요일           │
│ Jan 15, 2024                     │
│ 01/15/2024                       │
└──────────────────────────────────┘
```

날짜는 하나이고 글이 넷이다. 글에서 날짜를 알아내려면 그 글을 어떤 방법으로 적었는지를 알아야 한다. `01/02/2024`는 월을 먼저 적는 곳에서는 1월 2일이고, 일을 먼저 적는 곳에서는 2월 1일이다. 수도 같다. 1234567.89를 `1,234,567.89`로 적는 곳이 있고 `1.234.567,89`로 적는 곳이 있다. 그래서 두 사무실은 적는 방법을 정해 두고, 그 방법으로 적고 그 방법으로 읽는다.

이 종이에서 세 가지를 알 수 있다. 시점은 하나이고 날짜와 시각은 곳마다 다르며, 하루와 24시간은 다른 간격이다. 날짜와 시각에는 저마다 담긴 것과 담기지 않은 것이 있고, 적어 둔 값은 고치지 않고 새로 적는다. 그리고 값과 그것을 적은 글은 다른 것이어서, 둘 사이를 오가려면 적는 방법이 정해져 있어야 한다.

종이의 것들은 자바의 다음 것들에 해당한다.

| 종이의 것 | 자바의 것 | 왜 |
|:----|:----|:---|
| 회의가 시작되는 시점 | `Instant` | 시간의 흐름 위의 한 점이고 어느 곳에서나 같다 |
| 태어난 날 같은 날짜 | `LocalDate` | 연, 월, 일만 담는다 |
| 출근 시각 같은 시각 | `LocalTime` | 날짜 없이 시각만 담는다 |
| 쪽지에 적힌 날짜와 시각 | `LocalDateTime` | 어느 곳의 것인지는 담지 않는다 |
| 서울과 뉴욕의 시계가 따르는 규칙 | `ZoneId` | 시점을 그 지역의 날짜와 시각으로 읽는 방법을 정한다 |
| 어느 곳의 것인지까지 적은 날짜와 시각 | `ZonedDateTime` | 그 지역의 날짜와 시각을 시점에 잇는다 |
| 하루 뒤, 한 달 뒤 | `Period` | 달력으로 센 간격이다 |
| 24시간 뒤 | `Duration` | 흐른 시간의 길이다 |
| 새 쪽지에 적은 날짜 | `plusDays` 같은 메서드가 돌려주는 객체 | 원래 객체의 내용은 바꿀 수 없어서 결과를 따로 돌려준다 |
| 적는 방법 | `DateTimeFormatter`, `DecimalFormat` 같은 포매터 | 값과 글 사이를 오가는 규칙을 담는다 |

---

## 2. 날짜와 시각을 담는 타입

### 이 장에서 쓰는 패키지

날짜와 시간의 타입은 `java.time` 패키지에 있고, 포매터와 단위는 그 아래의 패키지에 나뉘어 있다.

| 패키지 | 이 장에서 쓰는 주요 타입 | 왜 |
|:----|:----|:---|
| `java.time` | `LocalDate`, `LocalTime`, `LocalDateTime`, `Instant`, `ZoneId`, `ZoneOffset`, `ZonedDateTime`, `Period`, `Duration`, `DayOfWeek` | 날짜와 시간의 값을 담는다 |
| `java.time.format` | `DateTimeFormatter`, `ResolverStyle` | 날짜와 시간의 값과 글 사이를 오간다 |
| `java.time.temporal` | `ChronoUnit`, `TemporalAdjusters` | 단위와 조정 방법을 나타낸다 |
| `java.text` | `DecimalFormat`, `DecimalFormatSymbols`, `MessageFormat`, `ChoiceFormat`, `SimpleDateFormat` | 수와 문장, `Date`의 값과 글 사이를 오간다 |
| `java.util` | `Locale`, `Date`, `Calendar`, `GregorianCalendar`, `TimeZone` | 로케일과, 8절에서 견줄 날짜 클래스가 있다 |

이 장의 조각 코드는 소스 파일의 맨 위에 다음 다섯 줄이 적혀 있다고 본다.

```java
import java.time.*;
import java.time.format.*;
import java.time.temporal.*;
import java.text.*;
import java.util.*;
```

### 날짜, 시각, 날짜와 시각

```java
LocalDate date =
    LocalDate.of(2024, 1, 15);
// date는 2024-01-15
int year = date.getYear();
// year는 2024
int month = date.getMonthValue();
// month는 1
int day = date.getDayOfMonth();
// day는 15
DayOfWeek dow = date.getDayOfWeek();
// dow는 MONDAY
int length = date.lengthOfMonth();
// length는 31
boolean leap = date.isLeapYear();
// leap은 true
```

`LocalDate`는 연, 월, 일을 담는다. 객체는 `new`가 아니라 클래스 메서드 `of`로 얻는다. `LocalDate`에는 밖에서 부를 수 있는 생성자가 없어서 `new LocalDate(2024, 1, 15)`는 컴파일되지 않는다. 월은 1부터 12까지의 수로 적는다. 주석의 `2024-01-15`는 그 객체의 `toString()`이 돌려주는 글이다. 이 장의 주석은 날짜와 시간의 객체를 이 글로 적는다.

`getDayOfWeek()`가 돌려주는 `DayOfWeek`는 요일 일곱 개만을 값으로 가지는 타입이고, 값은 `DayOfWeek.MONDAY`처럼 적는다. 요일을 수로 나타내면 1이 월요일인지 일요일인지를 따로 알아야 하는데, 이 타입의 값은 이름이 뜻을 말한다.

```java
LocalTime time = LocalTime.of(14, 30);
// time은 14:30
int hour = time.getHour();
// hour는 14
int minute = time.getMinute();
// minute는 30
LocalDate date =
    LocalDate.of(2024, 1, 15);
LocalDateTime both =
    LocalDateTime.of(date, time);
// both는 2024-01-15T14:30
LocalDate d = both.toLocalDate();
// d는 2024-01-15
LocalTime t = both.toLocalTime();
// t는 14:30
```

`LocalTime`은 시, 분, 초와, 초보다 작은 나노초를 담는다. 1초는 10억 나노초다. 시는 0부터 23까지다. 초와 나노초가 0이면 `toString()`은 그 부분을 적지 않는다. `LocalDateTime`은 날짜와 시각을 같이 담고, 글로 적으면 날짜와 시각 사이에 `T`가 들어간다. `LocalDate`와 `LocalTime`을 합쳐 만들 수 있고, 다시 둘로 나눌 수 있다.

세 타입의 이름에 붙은 `Local`은 한 지역의 달력과 시계에 적힌 그대로라는 뜻이다. 어느 지역인지는 객체에 들어 있지 않다. 1절의 쪽지에 적힌 날짜와 시각이다.

### 타입이 답할 수 있는 것

| 타입 | 담는 것 | 글로 적은 모습 | 왜 |
|:----|:----|:----|:---|
| `LocalDate` | 연, 월, 일 | `2024-01-15` | 태어난 날처럼 시각이 없는 값이 있다 |
| `LocalTime` | 시, 분, 초, 나노초 | `14:30` | 출근 시각처럼 날짜가 없는 값이 있다 |
| `LocalDateTime` | 날짜와 시각 | `2024-01-15T14:30` | 달력과 시계에 적힌 그대로다. 어느 지역의 것인지는 담지 않는다 |
| `ZonedDateTime` | 날짜와 시각, 시간대, 그리고 4절에서 볼 오프셋 | `2024-01-15T14:30+09:00[Asia/Seoul]` | 그 지역의 날짜와 시각을 시점에 잇는다 |
| `Instant` | 시점 | `2024-01-15T05:30:00Z` | 어느 곳에서나 같은 한 점이다(4절) |

```java
LocalDate date =
    LocalDate.of(2024, 1, 15);
int hour = date.getHour();
// 오류
```

`LocalDate`에는 `getHour`가 없다. 날짜에 몇 시인지를 묻는 이 코드는 컴파일되지 않는다. 변수의 타입을 보면 그 값에 무엇이 담겨 있는지를 알 수 있고, 타입에 없는 메서드를 부르거나 인자의 타입이 맞지 않는 실수는 컴파일할 때 드러난다. 인자의 타입이 맞아도 넘긴 값으로 하려는 계산을 그 타입이 하지 못하면 실행할 때 예외가 난다. 5절과 6절에서 그런 예를 본다. 둘째 원리다.

```java
LocalDate none =
    LocalDate.of(2023, 2, 29);
// 실행하면 DateTimeException이 난다
```

2023년은 윤년이 아니어서 2월 29일이 없다. `of`는 받은 수가 달력에 있는 날짜인지를 확인하고, 없는 날짜이면 객체를 만들지 않고 `DateTimeException`을 던진다. 월에 13을 넘기거나 일에 32를 넘겨도 같다. 그래서 `LocalDate` 객체가 담은 날짜는 달력에 있는 날짜다. `DateTimeException`은 `RuntimeException`의 자손이다.

---

## 3. 바꿀 수 없는 값

### 계산은 결과를 돌려준다

```java
LocalDate date =
    LocalDate.of(2024, 1, 15);
date.plusDays(1);
// date는 2024-01-15
LocalDate next = date.plusDays(1);
// next는 2024-01-16
// date는 2024-01-15
```

`plusDays(1)`은 `date`가 가리키는 객체를 고치지 않는다. 하루 뒤의 날짜를 담은 객체의 참조를 돌려준다. `date.plusDays(1);`처럼 호출만 하고 문장을 끝내면 돌려받은 결과는 버려진다. `java.time`의 날짜와 시간 클래스에는 객체의 내용을 바꾸는 메서드가 없다. 1절의 게시판 쪽지이고, 둘째 원리다.

정해져 있는 것은 원래 객체가 바뀌지 않는다는 것이다. 돌려받은 참조가 새로 만든 객체를 가리키는지는 정해져 있지 않다.

다음 표에서 더하고 빼는 양 `n`은 양수라고 하자. 더하고 빼는 메서드에 음수를 넘기면 방향이 반대가 된다. `with`로 시작하는 메서드의 `n`은 그 자리에 넣을 값이다.

| 메서드 | 돌려주는 것 | 왜 |
|:----|:----|:---|
| `plusDays(n)`, `plusWeeks(n)`, `plusMonths(n)`, `plusYears(n)` | 그만큼 뒤의 날짜를 담은 객체 | 객체의 내용을 바꿀 수 없으므로 결과를 따로 돌려준다 |
| `minusDays(n)`, `minusMonths(n)` | 그만큼 앞의 날짜를 담은 객체 | 더할 때와 같다 |
| `withYear(n)`, `withMonth(n)` | 연도나 월을 `n`으로 바꾼 날짜를 담은 객체. 바꾼 달에 그 일이 없으면 그 달의 마지막 날로 맞춘다 | 1월 31일의 월을 2로 바꾼 2월 31일은 달력에 없다 |
| `withDayOfMonth(n)` | 일을 `n`으로 바꾼 날짜를 담은 객체. 그 달에 없는 일이면 `DateTimeException`을 던진다 | 일을 직접 적었으므로 다른 날로 맞추지 않는다 |
| `LocalTime`의 `plusHours(n)`, `plusMinutes(n)`, `withHour(n)` | 같은 방법으로 구한 시각을 담은 객체 | 시각을 담은 객체도 내용을 바꿀 수 없다 |

```java
LocalDate date =
    LocalDate.of(2024, 1, 15);
LocalDate first =
    date.withDayOfMonth(1);
// first는 2024-01-01
LocalDate next = date
    .withDayOfMonth(1).plusMonths(1);
// next는 2024-02-01
```

메서드가 객체의 참조를 돌려주므로 호출을 이어 적을 수 있다. 이어 적은 호출마다 결과를 담은 객체가 나오고, `date`가 가리키는 객체는 그대로다.

### 한 객체를 두 변수가 가리킬 때

```java
LocalDate due =
    LocalDate.of(2024, 1, 31);
LocalDate mine = due;
mine = mine.plusDays(1);
// mine은 2024-02-01
// due는 2024-01-31
```

`due`와 `mine`은 처음에 한 객체를 가리킨다. `mine.plusDays(1)`은 그 객체를 고치지 않고 2월 1일을 담은 다른 객체의 참조를 돌려주고, 대입은 변수 `mine`에 든 참조만 바꾼다. `due`가 가리키는 객체의 날짜는 그대로다. 내용을 바꿀 수 없는 객체는 여러 곳에서 같이 가리켜도 한쪽에서 한 일이 다른 쪽에 보이지 않는다. 8절에서 내용을 바꿀 수 있는 `Calendar`와 견준다.

### 달력에 없는 날짜가 될 때

```java
LocalDate end =
    LocalDate.of(2024, 1, 31);
LocalDate a = end.plusMonths(1);
// a는 2024-02-29
LocalDate b = a.plusMonths(1);
// b는 2024-03-29
LocalDate c = end.plusMonths(2);
// c는 2024-03-31
```

1월 31일의 한 달 뒤는 월을 2월로 바꾼 2월 31일인데, 2024년 2월은 29일까지다. `plusMonths`는 이럴 때 그 달의 마지막 날을 담은 객체를 돌려준다. 달력에 없는 날짜를 담은 객체는 계산에서도 만들어지지 않는다. 그 결과로 한 달을 두 번 더한 날짜와 두 달을 한 번 더한 날짜가 다르다. 한 달의 길이가 달마다 달라서 생기는 일이다.

```java
LocalTime late = LocalTime.of(23, 0);
LocalTime next = late.plusHours(2);
// next는 01:00
```

`LocalTime`에는 날짜가 없다. 23시에 두 시간을 더하면 자정을 지나 1시가 되고, 날짜가 하루 넘어갔다는 것은 어디에도 담기지 않는다. 날짜가 넘어가는 것까지 담는 타입은 `LocalDateTime`이다. 무엇을 담는지를 타입이 정한다는 둘째 원리다.

### 견주기

```java
LocalDate a = LocalDate.of(2024, 1, 15);
LocalDate b = LocalDate.of(2024, 1, 15);
LocalDate c = LocalDate.of(2024, 6, 20);
boolean same = a.equals(b);
// same은 true
boolean before = a.isBefore(c);
// before는 true
boolean after = a.isAfter(c);
// after는 false
boolean first = a.compareTo(c) < 0;
// first는 true
```

| 식 | 묻는 것 | 왜 |
|:----|:----|:---|
| `a.equals(b)` | 같은 날짜를 담았는가 | `LocalDate`는 담은 날짜가 같으면 같다고 답하도록 `equals`를 오버라이딩했다 |
| `a.isBefore(c)`, `a.isAfter(c)` | 달력에서 앞인가, 뒤인가 | `<`와 `>`는 수에 쓰는 연산자라서 `a < c`는 컴파일되지 않는다 |
| `a.compareTo(c)` | 앞이면 음수, 같으면 0, 뒤이면 양수 | 순서를 수 하나로 답한다 |
| `a == b` | 두 변수가 같은 객체를 가리키는가 | 같은 날짜를 담은 두 참조가 같은 객체를 가리키는지는 정해져 있지 않다. 날짜가 같은지는 `equals`로 묻는다 |

### 이름이 붙은 조정

```java
LocalDate date =
    LocalDate.of(2024, 1, 15);
LocalDate last = date.with(
    TemporalAdjusters.lastDayOfMonth());
// last는 2024-01-31
LocalDate friday = date.with(
    TemporalAdjusters.next(
        DayOfWeek.FRIDAY));
// friday는 2024-01-19
```

`with`는 날짜를 조정하는 방법을 담은 객체를 받아, 조정한 날짜를 담은 객체를 돌려준다. `TemporalAdjusters` 클래스의 클래스 메서드들이 그 객체를 만들어 준다.

| 메서드 | 조정한 날짜 | 왜 |
|:----|:----|:---|
| `lastDayOfMonth()` | 그 달의 마지막 날 | 마지막 날은 달마다 다르고 2월은 해마다 다르다 |
| `firstDayOfNextMonth()` | 다음 달의 1일 | 12월이면 해가 넘어간다 |
| `next(요일)` | 그 날짜 뒤에 처음 오는 그 요일 | 그 날짜가 그 요일이어도 다음 주의 날짜를 고른다 |
| `nextOrSame(요일)` | 그 날짜가 그 요일이면 그 날짜, 아니면 뒤에 처음 오는 그 요일 | 그 날짜를 넣을지 뺄지를 메서드의 이름으로 가른다 |

---

## 4. 시점과 시간대

### Instant: 시간의 흐름 위의 한 점

```java
Instant start = Instant
    .parse("2024-01-15T05:30:00Z");
// start는 2024-01-15T05:30:00Z
long seconds = start.getEpochSecond();
// seconds는 1705296600
Instant later = start.plusSeconds(3600);
// later는 2024-01-15T06:30:00Z
```

`Instant`는 시점을 담는다. 객체 안에 든 것은 기준으로 삼은 시점에서 흐른 초와 나노초다. 기준은 UTC의 1970년 1월 1일 0시이고, 이 시점을 에포크라 한다. UTC는 세계의 여러 지역이 시각을 정할 때 기준으로 삼는 시간이다. `Instant`를 글로 적으면 그 시점을 UTC의 날짜와 시각으로 읽은 것이 나오고, 끝의 `Z`가 UTC라는 표시다.

`Instant`에는 `getYear`도 `getHour`도 없다. 그 시점이 몇 년 몇 시인지는 어느 지역의 달력과 시계로 읽을지를 정해야 나오기 때문이다. 첫째 원리다.

### 시점을 시간대로 읽기

```java
ZoneId seoul = ZoneId.of("Asia/Seoul");
ZoneId newYork =
    ZoneId.of("America/New_York");
Instant start = Instant
    .parse("2024-01-15T05:30:00Z");
ZonedDateTime here =
    start.atZone(seoul);
LocalDateTime a =
    here.toLocalDateTime();
// a는 2024-01-15T14:30
ZoneOffset plus = here.getOffset();
// plus는 +09:00
ZonedDateTime there =
    start.atZone(newYork);
LocalDateTime b =
    there.toLocalDateTime();
// b는 2024-01-15T00:30
ZoneOffset minus = there.getOffset();
// minus는 -05:00
```

```text
            Instant
     2024-01-15T05:30:00Z
               │
      ┌────────┴────────┐
 Asia/Seoul     America/New_York
      ▼                 ▼
 1월 15일 14:30    1월 15일 00:30
```

`ZoneId`는 시간대를 가리킨다. `Asia/Seoul`처럼 지역의 이름으로 얻을 수 있고, 없는 이름을 넘기면 예외가 난다. 시간대는 시점을 날짜와 시각으로 읽는 규칙이다. `atZone`은 시점을 그 규칙으로 읽어 `ZonedDateTime`을 돌려준다.

한 시점이 서울에서는 1월 15일 14시 30분이고 뉴욕에서는 1월 15일 0시 30분이다. `getOffset()`이 돌려주는 `ZoneOffset`은 그 날짜와 시각이 UTC보다 얼마나 앞서거나 뒤서는지를 담는다. 이 차이를 오프셋이라 한다. 날짜와 시각에 오프셋이 정해지면 시점이 하나로 정해진다. `ZonedDateTime`은 날짜와 시각, 그때의 오프셋, 시간대를 함께 담는다.

### 날짜와 시각에 시간대를 붙이기

```java
ZoneId seoul = ZoneId.of("Asia/Seoul");
ZoneId newYork =
    ZoneId.of("America/New_York");
LocalDateTime note = LocalDate
    .of(2024, 1, 15).atTime(14, 30);
Instant a =
    note.atZone(seoul).toInstant();
// a는 2024-01-15T05:30:00Z
Instant b =
    note.atZone(newYork).toInstant();
// b는 2024-01-15T19:30:00Z
```

`note`는 날짜와 시각만 담은 값이다. 서울의 시간대를 붙이면 UTC로 5시 30분인 시점이 되고, 뉴욕의 시간대를 붙이면 UTC로 19시 30분인 시점이 된다. 두 시점은 14시간 떨어져 있다. 1절에서 "서울의 시각으로"라는 말이 빠진 쪽지가 이 `LocalDateTime`이다. `LocalDateTime`에는 시간대나 오프셋을 받지 않고 시점을 돌려주는 메서드가 없다.

### 시간대를 바꾸기

```java
ZoneId seoul = ZoneId.of("Asia/Seoul");
ZoneId newYork =
    ZoneId.of("America/New_York");
ZonedDateTime here = LocalDate
    .of(2024, 1, 15).atTime(14, 30)
    .atZone(seoul);
ZonedDateTime same =
    here.withZoneSameInstant(newYork);
LocalDateTime a =
    same.toLocalDateTime();
// a는 2024-01-15T00:30
ZonedDateTime copy =
    here.withZoneSameLocal(newYork);
LocalDateTime b =
    copy.toLocalDateTime();
// b는 2024-01-15T14:30
boolean one = here.isEqual(same);
// one은 true
boolean two = here.isEqual(copy);
// two는 false
boolean eq = here.equals(same);
// eq는 false
```

| 메서드 | 그대로 두는 것 | 달라질 수 있는 것 | 왜 |
|:----|:----|:----|:---|
| `withZoneSameInstant(zone)` | 시점 | 날짜와 시각 | 같은 시점을 다른 지역의 달력과 시계로 읽는다 |
| `withZoneSameLocal(zone)` | 날짜와 시각. 그 지역에 그 시각이 있을 때다 | 시점 | 같은 날짜와 시각을 다른 지역의 것으로 본다 |

`ZonedDateTime`에는 같은지를 묻는 메서드가 둘 있다. `isEqual`은 두 값이 같은 시점인지를 묻는다. `equals`는 날짜와 시각, 오프셋, 시간대가 모두 같은지를 묻는다. `here`와 `same`은 같은 시점이지만 날짜와 시각과 시간대가 달라서 `equals`는 거짓이다. 무엇을 같다고 볼지에 물음이 둘 있어서 메서드도 둘이다.

### 오프셋이 달라지는 시간대

```java
ZoneId newYork =
    ZoneId.of("America/New_York");
LocalDateTime jan = LocalDate
    .of(2024, 1, 15).atTime(12, 0);
LocalDateTime jul = jan.withMonth(7);
ZoneOffset a =
    jan.atZone(newYork).getOffset();
// a는 -05:00
ZoneOffset b =
    jul.atZone(newYork).getOffset();
// b는 -04:00
```

2024년의 뉴욕은 3월 10일에 시계를 한 시간 앞으로 돌리고 11월 3일에 한 시간 뒤로 돌린다. 그 사이에는 오프셋이 `-04:00`이고 그 앞과 뒤에는 `-05:00`이다. 뉴욕의 시간대는 오프셋 하나가 아니라, 어느 시점에 어느 오프셋을 쓰는지를 적은 규칙이다. 오프셋이 달라지지 않는 시간대도 있다. `ZoneId`는 시간대를 가리키고, `ZoneOffset`은 UTC와의 차이 하나를 담는다.

시계를 앞으로 돌리는 날에는 그 지역의 시계에 없는 시각이 생기고, 뒤로 돌리는 날에는 두 번 있는 시각이 생긴다.

```java
ZoneId newYork =
    ZoneId.of("America/New_York");
LocalDateTime none = LocalDate
    .of(2024, 3, 10).atTime(2, 30);
ZonedDateTime moved =
    none.atZone(newYork);
LocalDateTime t =
    moved.toLocalDateTime();
// t는 2024-03-10T03:30
```

| 날짜와 시각 | 뉴욕의 시계에서 | `atZone`이 돌려주는 값 | 왜 |
|:----|:----|:----|:---|
| 3월 10일 2시 30분 | 없는 시각이다 | 3월 10일 3시 30분 | 2시가 되면 시계를 3시로 돌려 한 시간을 건너뛴다. 건너뛴 길이만큼 뒤의 시각으로 맞춘다 |
| 11월 3일 1시 30분 | 두 번 있는 시각이다 | 먼저 오는 1시 30분. 오프셋은 `-04:00`이다 | 2시가 되면 시계를 1시로 돌려 한 시간이 되풀이된다. 둘 가운데 앞의 것을 고른다 |

`atZone`은 여기에서도 그 지역의 달력과 시계에 없는 값을 담은 객체를 만들지 않는다. 두 번 있는 1시 30분은 날짜와 시각과 시간대가 같고 오프셋만 다르다. `ZonedDateTime`이 오프셋을 같이 담으므로 두 시점이 서로 다른 값으로 갈린다.

### 현재 시점

```java
Instant now = Instant.now();
LocalDate today = LocalDate.now();
ZoneId base = ZoneId.systemDefault();
ZoneId seoul = ZoneId.of("Asia/Seoul");
LocalDate there = LocalDate.now(seoul);
```

`Instant.now()`는 부를 때의 시점을 컴퓨터의 시계에서 읽는다. `LocalDate.now()`도 부를 때 시계를 읽고, 그 시점을 JVM의 기본 시간대로 읽은 날짜를 돌려준다. 기본 시간대는 `ZoneId.systemDefault()`가 알려 주고, 프로그램이 따로 정하지 않으면 JVM이 실행되는 환경의 설정에서 온다. 같은 시점에 실행해도 기본 시간대가 서울인 JVM과 뉴욕인 JVM은 다른 날짜를 얻을 수 있다. `LocalDate.now(seoul)`처럼 시간대를 넘기면 그 시간대로 읽는다.

시점에서 날짜를 얻는 데에는 시간대가 든다. 인자가 없는 `LocalDate.now()`에서는 그 시간대가 코드에 보이지 않을 뿐이다.

---

## 5. 간격: Period와 Duration

### Period: 달력으로 센 간격

```java
LocalDate from =
    LocalDate.of(2024, 1, 1);
LocalDate to =
    LocalDate.of(2025, 3, 15);
Period gap = Period.between(from, to);
// gap은 P1Y2M14D
int years = gap.getYears();
// years는 1
int months = gap.getMonths();
// months는 2
int days = gap.getDays();
// days는 14
long total =
    ChronoUnit.DAYS.between(from, to);
// total은 439
```

`Period`는 년의 수, 월의 수, 일의 수를 담는다. `Period.between(from, to)`는 `from`에서 `to`까지 온전히 지난 달을 먼저 세고, 남은 날을 센다. 센 달은 열두 달을 1년으로 묶어 년과 월로 나눈다. 글로 적은 `P1Y2M14D`는 1년 2개월 14일이라는 뜻이다. `getDays()`는 `Period`에 담긴 일의 수 14를 돌려주고, 두 날짜 사이의 날수를 돌려주지 않는다.

`ChronoUnit`은 날짜와 시간을 세는 단위를 값으로 가지는 타입이고, `ChronoUnit.DAYS`는 일이라는 단위다. 이 값의 `between`을 부르면 두 날짜 사이의 날수를 `long` 값으로 돌려준다. 1년 2개월 14일과 439일은 같은 두 날짜 사이를 다른 단위로 센 것이다.

```java
Period month = Period.ofMonths(1);
LocalDate end =
    LocalDate.of(2024, 1, 31);
LocalDate a = end.plus(month);
// a는 2024-02-29
LocalDate start =
    LocalDate.of(2024, 3, 1);
LocalDate b = start.plus(month);
// b는 2024-04-01
```

한 달이라는 간격은 어느 날짜에 더하느냐에 따라 길이가 다르다. 1월 31일에 더하면 29일 뒤이고 3월 1일에 더하면 31일 뒤다. `Period`가 담는 것은 날수가 아니라 달력을 몇 년, 몇 달, 며칠 넘기는지다. 더할 때와 셀 때의 규칙도 다르다. `Period.between`으로 1월 31일에서 2월 29일까지를 세면 한 달이 아니라 29일이다. 2월에는 31일이 없어서 한 달이 온전히 지나지 않았다고 센다.

### Duration: 초로 잰 시간의 길이

```java
LocalTime open = LocalTime.of(9, 0);
LocalTime close = LocalTime.of(17, 30);
Duration work =
    Duration.between(open, close);
// work는 PT8H30M
long hours = work.toHours();
// hours는 8
long minutes = work.toMinutes();
// minutes는 510
```

`Duration`은 초와 나노초로 잰 시간의 길이를 담는다. 글로 적은 `PT8H30M`은 8시간 30분이라는 뜻이다. 길이가 양수인 이 예에서 `toHours()`는 그 길이에 온전히 들어 있는 시간의 수를, `toMinutes()`는 온전히 들어 있는 분의 수를 돌려준다.

`LocalTime` 둘을 넘긴 `between`은 둘을 같은 날의 두 시각으로 보고 잰다. `LocalTime`에는 날짜가 없어서 자정을 넘겼는지를 알 수 없다. 23시와 1시를 차례로 넘기면 2시간이 아니라 22시간을 거슬러 간 음수의 길이가 나온다. `Instant` 둘이나 `ZonedDateTime` 둘을 넘기면 두 시점 사이에 흐른 시간이 나온다.

### 둘을 가르는 까닭

| 견줄 것 | `Period` | `Duration` | 왜 |
|:----|:----|:----|:---|
| 담는 것 | 년, 월, 일의 수 | 초와 나노초 | 달력으로 센 간격과 흐른 시간의 길이는 다른 것이다 |
| `between`으로 잴 수 있는 값의 예 | `LocalDate` 둘 | `LocalTime` 둘, `LocalDateTime` 둘, `ZonedDateTime` 둘, `Instant` 둘 | 날짜만 담은 값 사이에서는 초를 잴 수 없다 |
| 길이 | 더하는 날짜에 따라 다르다 | 정해져 있다 | 한 달의 날수는 달마다 다르고, 하루의 길이도 시계를 돌리는 날에는 다르다 |
| 글로 적은 모습 | `P1Y2M14D` | `PT8H30M` | `P` 뒤에 년, 월, 일을 적고 `T` 뒤에 시, 분, 초를 적는다 |

```java
ZoneId newYork =
    ZoneId.of("America/New_York");
ZonedDateTime noon = LocalDate
    .of(2024, 3, 9).atTime(12, 0)
    .atZone(newYork);
LocalDateTime a = noon
    .plus(Period.ofDays(1))
    .toLocalDateTime();
// a는 2024-03-10T12:00
LocalDateTime b = noon
    .plus(Duration.ofHours(24))
    .toLocalDateTime();
// b는 2024-03-10T13:00
```

뉴욕의 3월 9일 12시에서 3월 10일 12시까지는 23시간이다. 그 사이에 시계를 한 시간 앞으로 돌렸기 때문이다. `Period.ofDays(1)`을 더하면 달력의 날짜가 하루 넘어가고 시각은 12시 그대로다. `Duration.ofHours(24)`를 더하면 시점이 24시간 뒤로 가고, 그 시점을 뉴욕의 시계로 읽으면 13시다. `plusDays(1)`과 `plusHours(24)`의 차이도 같다. 1절의 "하루 뒤"와 "24시간 뒤"이고, 첫째 원리다.

`Duration.ofDays(1)`은 24시간의 길이를 담은 `Duration`이고 달력의 하루가 아니다. 시간대가 없는 `LocalDateTime`에서는 하루를 더한 결과와 24시간을 더한 결과가 같다. `LocalDateTime`은 시계를 돌리는 규칙을 모른다.

```java
LocalDate date =
    LocalDate.of(2024, 1, 15);
LocalDate wrong =
    date.plus(Duration.ofHours(1));
// 실행하면 아래 예외가 난다
// UnsupportedTemporalTypeException
```

`LocalDate`에는 시각이 없어서 초로 잰 길이를 더할 수 없다. 이 `plus`의 매개변수 타입은 `TemporalAmount`라는 인터페이스이고, `Period`와 `Duration`이 둘 다 이 인터페이스를 구현한다. 그래서 이 코드는 컴파일되고, 그 간격을 더할 수 있는지는 실행할 때 `LocalDate`가 정한다. `Duration.between`에 `LocalDate` 둘을 넘기는 코드도 같다. 컴파일되고, 날짜만으로는 초를 셀 수 없어서 실행할 때 예외가 난다. 할 수 있는 계산을 타입이 정한다는 둘째 원리가 여기에서는 실행할 때 지켜진다.

---

## 6. DateTimeFormatter: 날짜와 시간을 글로 적기

### 값과 글

```java
LocalDate date =
    LocalDate.of(2024, 1, 15);
String text = date.toString();
// text는 "2024-01-15"
LocalDate back = LocalDate.parse(text);
boolean same = back.equals(date);
// same은 true
```

`date`가 가리키는 것은 날짜를 담은 객체이고, `text`가 가리키는 것은 글자 열 개를 담은 문자열이다. `date`에는 하루를 더할 수 있고 요일을 물을 수 있다. `text`에는 그럴 수 없다. 값과 글은 다른 것이라는 셋째 원리다.

값을 글로 적는 일을 형식화라 하고, 글을 읽어 값을 만드는 일을 파싱이라 한다. `toString()`이 글을 적는 규칙은 타입마다 정해져 있다. `LocalDate`, `LocalTime`, `LocalDateTime`, `Instant`는 날짜와 시간을 적는 국제 표준인 ISO 8601을 따라 적고, 인자가 하나인 `parse`는 그렇게 적은 글을 읽는다. 다른 형식으로 적거나 읽으려면 포매터를 쓴다.

### 패턴으로 만든 포매터

```java
DateTimeFormatter f = DateTimeFormatter
    .ofPattern("yyyy년 M월 d일");
LocalDate date =
    LocalDate.of(2024, 1, 5);
String text = date.format(f);
// text는 "2024년 1월 5일"
LocalDate back =
    LocalDate.parse(text, f);
// back은 2024-01-05
```

`DateTimeFormatter.ofPattern`은 패턴을 받아 포매터를 만든다. 패턴은 글의 모양을 적은 문자열이다. 패턴의 영문자는 값의 어느 부분을 적을지를 뜻하고, 같은 글자를 몇 번 적느냐에 따라 자릿수나 이름을 적는 방법이 달라진다. `년`이나 `-`나 빈칸 같은 글자는 글에 그대로 적힌다. 영문자를 글에 그대로 적으려면 `'T'`처럼 작은따옴표로 감싼다. `date.format(f)`는 값을 패턴대로 적은 글을 돌려주고, `LocalDate.parse(text, f)`는 글을 패턴대로 읽어 값을 만든다. 적을 때와 읽을 때 같은 포매터를 쓴다.

```java
DateTimeFormatter f = DateTimeFormatter
    .ofPattern("yyyy-MM-dd HH:mm");
LocalDateTime both = LocalDate
    .of(2024, 1, 5).atTime(9, 5);
String text = both.format(f);
// text는 "2024-01-05 09:05"
```

| 글자 | 적는 것 | 예 | 왜 |
|:----|:----|:----|:---|
| `y` | 기원전과 기원후로 나눈 연대 안에서 센 연도 | `yyyy`는 `2024`, `yy`는 `24` | 네 글자이면 네 자리에 못 미칠 때 앞에 0을 채우고, 두 글자이면 끝의 두 자리를 적는다 |
| `u` | 연대를 나누지 않고 이어 센 연도 | `uuuu`는 `2024` | 연대가 적혀 있지 않은 글을 엄격하게 읽을 때 쓴다 |
| `M` | 월 | `M`은 `1`, `MM`은 `01` | 대문자다. 소문자 `m`은 분이다 |
| `d` | 일 | `d`는 `5`, `dd`는 `05` | 두 글자이면 한 자리 수의 앞에 0을 채운다 |
| `H` | 0부터 23까지의 시 | `HH`는 `09`, `14` | 하루를 24시간으로 센다 |
| `h` | 1부터 12까지의 시 | `h`는 `2` | 오전과 오후를 적는 `a`와 같이 쓴다 |
| `m` | 분 | `mm`은 `05` | 소문자다 |
| `s` | 초 | `ss`는 `45` | 소문자다 |
| `E` | 요일의 이름 | `월`, `Mon` | 이름은 로케일에 따라 다르다 |
| `a` | 오전과 오후 | `오후`, `PM` | 이름이라서 로케일에 따라 다르다 |

### 값에 없는 것은 적을 수 없다

```java
DateTimeFormatter clock =
    DateTimeFormatter
        .ofPattern("HH:mm");
LocalDate date =
    LocalDate.of(2024, 1, 15);
String text = date.format(clock);
// 실행하면 아래 예외가 난다
// UnsupportedTemporalTypeException
```

`LocalDate`에는 시와 분이 없다. 패턴이 시와 분을 적으라고 하면 `format`은 예외를 던진다. 월을 적으려고 `yyyy-mm-dd`라고 적은 패턴으로 `LocalDate`를 적어도 같은 예외가 난다. 소문자 `m`은 분이기 때문이다. 무엇을 담는지를 타입이 정한다는 둘째 원리가 포매터에서도 지켜진다.

### 이름을 적는 글자와 로케일

```java
String p = "M월 d일 EEEE";
DateTimeFormatter ko = DateTimeFormatter
    .ofPattern(p, Locale.KOREAN);
DateTimeFormatter en = DateTimeFormatter
    .ofPattern(p, Locale.ENGLISH);
LocalDate date =
    LocalDate.of(2024, 1, 15);
String a = date.format(ko);
// a는 "1월 15일 월요일"
String b = date.format(en);
// b는 "1월 15일 Monday"
```

`Locale`은 언어와 지역을 나타내는 객체이고, 이것을 로케일이라 한다. 요일의 이름은 언어마다 다르므로, 이름을 적는 글자가 든 패턴은 로케일에 따라 다른 글을 낸다. `E`를 네 번 적으면 줄이지 않은 이름을 적는다. 로케일을 넘기지 않은 `ofPattern(p)`는 JVM의 기본 로케일을 쓴다. JVM에는 글의 형식을 정할 때 쓰는 기본 로케일이 따로 있고, 이 장에서 기본 로케일이라 하면 그것을 가리킨다.

### 글을 읽어 값을 만들기

```java
DateTimeFormatter f = DateTimeFormatter
    .ofPattern("yyyy-MM-dd");
LocalDate a =
    LocalDate.parse("2024-01-05", f);
// a는 2024-01-05
LocalDate b =
    LocalDate.parse("2024-1-5", f);
// 실행하면 DateTimeParseException 예외
```

`LocalDate.parse(text, f)`는 글이 처음부터 끝까지 패턴과 맞을 때에만 값을 돌려준다. 맞지 않으면 `DateTimeParseException`을 던진다. 이 예외도 `RuntimeException`의 자손이다.

| 읽을 글 | 패턴 `yyyy-MM-dd`로 읽은 결과 | 왜 |
|:----|:----|:---|
| `2024-01-05` | 1월 5일 | 글이 패턴과 맞는다 |
| `2024-1-5` | `DateTimeParseException` | `MM`과 `dd`는 두 자리 수를 읽는다 |
| `2024-01-05 09:00` | `DateTimeParseException` | 패턴에 없는 글자가 뒤에 남는다 |
| `2024-13-01` | `DateTimeParseException` | 13월은 없다 |
| `2024-02-30` | 2월 29일 | 그 달의 날수를 넘는 31까지의 날은 그 달의 마지막 날로 맞춘다 |

`LocalDate.parse(text, f)`는 글에서 연도와 월과 일의 수를 읽고, 읽은 수로 날짜를 정한다. 마지막 줄은 날짜를 정할 때 달력에 없는 날짜를 거절하지 않고 맞춘 것이다. `ofPattern`으로 만든 포매터는 일이 1부터 31까지이면서 그 달의 마지막 날을 넘으면 마지막 날로 맞추도록 정해져 있다. 없는 날짜를 거절하게 하려면 읽는 방식을 엄격하게 정한 포매터를 만든다.

```java
DateTimeFormatter f = DateTimeFormatter
    .ofPattern("uuuu-MM-dd")
    .withResolverStyle(
        ResolverStyle.STRICT);
LocalDate a =
    LocalDate.parse("2024-02-29", f);
// a는 2024-02-29
LocalDate b =
    LocalDate.parse("2024-02-30", f);
// 실행하면 DateTimeParseException 예외
```

이 포매터의 패턴은 연도를 `uuuu`로 적었다. `y`는 기원전과 기원후로 나눈 연대 안에서 센 연도다. 엄격하게 읽을 때에는 `y`로 읽은 수에 더해 연대까지 글에 있어야 연도가 정해지는데, 이 글에는 연대가 없다. `u`는 연대를 나누지 않고 이어 센 연도라서 연대가 적혀 있지 않아도 연도가 정해진다. 그 연도와 월과 일로 날짜를 정한다. 인자가 하나인 `LocalDate.parse("2024-02-30")`도 없는 날짜를 거절한다.

### 포매터도 바꿀 수 없는 값이다

```java
DateTimeFormatter en = DateTimeFormatter
    .ofPattern("E", Locale.ENGLISH);
DateTimeFormatter ko =
    en.withLocale(Locale.KOREAN);
LocalDate date =
    LocalDate.of(2024, 1, 15);
String a = date.format(en);
// a는 "Mon"
String b = date.format(ko);
// b는 "월"
```

`DateTimeFormatter` 객체도 만든 뒤에 내용을 바꿀 수 없다. `withLocale`은 `en`이 가리키는 포매터를 고치지 않고, 로케일이 한국어인 포매터를 돌려준다. 그래서 포매터 하나를 여러 곳에서 같이 써도 한쪽에서 한 일이 다른 쪽에 보이지 않는다. 둘째 원리가 값을 적는 객체에도 쓰였다.

---

## 7. 수와 문장을 글로 적기

`java.text` 패키지에는 수와 문장을 글로 적는 포매터가 있다. 값과 글을 나눈다는 셋째 원리가 수와 문장에도 그대로 쓰인다.

### DecimalFormat: 수를 적는 패턴

```java
DecimalFormatSymbols us =
    new DecimalFormatSymbols(Locale.US);
DecimalFormat f =
    new DecimalFormat("#,##0.00", us);
String a = f.format(1234567.891);
// a는 "1,234,567.89"
DecimalFormatSymbols de =
    new DecimalFormatSymbols(
        Locale.GERMANY);
DecimalFormat g =
    new DecimalFormat("#,##0.00", de);
String b = g.format(1234567.891);
// b는 "1.234.567,89"
```

`DecimalFormat`은 패턴과 기호를 받아 수를 글로 적는다. 패턴의 `,`와 `.`은 글에 적힐 글자가 아니라 자리의 이름이다. `,`는 정수 부분을 묶어 나누는 자리이고 `.`은 소수점의 자리다. 그 자리에 어떤 글자를 적을지는 `DecimalFormatSymbols`가 정하고, 이 객체는 로케일에서 만든다. 값 1234567.891은 하나인데 미국의 기호로 적은 글과 독일의 기호로 적은 글이 다르다. 기호를 넘기지 않은 `new DecimalFormat("#,##0.00")`은 JVM의 기본 로케일의 기호를 쓴다.

미국의 기호로 1234.5를 적으면 패턴에 따라 이렇게 된다.

| 기호 | 뜻 | 패턴 | 적은 글 | 왜 |
|:----|:----|:----|:----|:---|
| `0` | 숫자 하나의 자리. 그 자리에 숫자가 없으면 0을 적는다 | `00000.00` | `01234.50` | 자릿수를 맞추어 적는다 |
| `#` | 숫자 하나의 자리. 그 자리에 숫자가 없으면 적지 않는다 | `#####.##` | `1234.5` | 있는 숫자만 적는다 |
| `.` | 소수점의 자리 | `#.#` | `1234.5` | 정수 부분은 패턴의 자리보다 길어도 모두 적는다 |
| `,` | 정수 부분을 묶어 나누는 자리 | `#,###.#` | `1,234.5` | `,` 뒤에 적은 정수 자리의 수가 몇 자리씩 묶을지를 정한다 |
| `%` | 수에 100을 곱하고 `%`를 붙인다 | `#.#%` | `123450%` | 값은 비율로 두고 글만 백분율로 적는다 |

앞의 코드에서 쓴 `#,##0.00`은 일의 자리를 `0`으로 적은 패턴이다. 0.5를 `#,###.00`으로 적으면 `.50`이 되고 `#,##0.00`으로 적으면 `0.50`이 된다.

### 반올림

```java
DecimalFormatSymbols us =
    new DecimalFormatSymbols(Locale.US);
DecimalFormat whole =
    new DecimalFormat("#,###", us);
String a = whole.format(1234.5);
// a는 "1,234"
String b = whole.format(1235.5);
// b는 "1,236"
long c = Math.round(1234.5);
// c는 1235
```

패턴에 적은 자리보다 아래의 숫자는 반올림해서 적는다. 반올림하는 방식을 따로 정하지 않은 `DecimalFormat`은 버릴 부분이 딱 절반일 때 남는 끝자리가 짝수가 되는 쪽을 고른다. 1234.5는 `1,234`가 되고 1235.5는 `1,236`이 된다. 절반을 올리기만 하면 여러 수를 적어 더했을 때 합이 큰 쪽으로 치우치는데, 이 방법은 올리는 경우와 버리는 경우가 섞인다. `Math.round`는 절반이면 큰 쪽을 고른다. `whole.format(1234.5)`는 문자열 `"1,234"`를 돌려주고 `Math.round(1234.5)`는 `long` 값 1235를 돌려준다. 값 1234.5는 그대로이고, 절반을 어느 쪽으로 보낼지를 정한 규칙이 둘인 것이다.

반올림하는 방식은 `setRoundingMode`로 바꿀 수 있다. 이 메서드는 포매터의 내용을 바꾼다. `DecimalFormat`은 `DateTimeFormatter`와 달리 내용을 바꿀 수 있는 객체다.

### 글에서 수를 읽기

```java
DecimalFormatSymbols us =
    new DecimalFormatSymbols(Locale.US);
DecimalFormat f =
    new DecimalFormat("#,##0.00", us);
try {
  Number a = f.parse("1,234.50");
  double x = a.doubleValue();
  // x는 1234.5
  Number b = f.parse("1,234원");
  long y = b.longValue();
  // y는 1234
} catch (ParseException e) {
  throw new IllegalStateException(e);
}
```

`parse`는 글을 읽어 `Number` 타입으로 값을 돌려준다. `Number`는 `Long`과 `Double` 같은 수의 래퍼 클래스가 상속하는 추상 클래스이고, `doubleValue()`와 `longValue()`는 그 수를 `double`과 `long`으로 바꾸어 돌려준다. `parse`는 글의 앞에서부터 읽을 수 있는 데까지 읽고, 뒤에 남은 글자가 있어도 읽은 값을 돌려준다. `"1,234원"`에서는 1234를 읽고 `원`을 남긴다. 글의 첫머리부터 읽을 수 없을 때에는 `ParseException`을 던진다. `ParseException`은 `Exception`을 바로 상속한 checked 예외라서, 잡거나 `throws`에 적어야 컴파일된다.

| 견줄 것 | `LocalDate.parse(text, f)` | `DecimalFormat`의 `parse(text)` | 왜 |
|:----|:----|:----|:---|
| 글의 뒤에 남는 글자 | 예외를 던진다 | 읽은 데까지의 값을 돌려준다 | 글 전체가 패턴과 맞아야 하는지를 클래스마다 다르게 정했다 |
| 읽지 못했을 때 | `DateTimeParseException` | `ParseException` | 앞의 것은 `RuntimeException`의 자손이고 뒤의 것은 checked 예외다 |
| 돌려주는 타입 | `LocalDate` | `Number` | 수를 적은 글은 정수일 수도 실수일 수도 있다 |

### MessageFormat: 문장의 틀에 값을 채우기

```java
String p = "{0} 회의는 {1}에서 엽니다";
String a = MessageFormat.format(
    p, "월요일", "서울");
// a는 "월요일 회의는 서울에서 엽니다"
String q = "{1}에서 {0}에 만납니다";
String b = MessageFormat.format(
    q, "월요일", "서울");
// b는 "서울에서 월요일에 만납니다"
```

`MessageFormat`은 문장의 틀에 값을 채워 글을 만든다. 틀의 `{0}`과 `{1}`은 채울 값의 번호이고 0부터 센다. 틀을 바꾸면 값이 놓이는 차례와 문장이 같이 바뀌고, 값을 넘기는 코드는 그대로다. 문장의 모양과 거기에 채울 값을 나눈 것이다.

```java
String p = "{0}년 {1}월";
MessageFormat mf =
    new MessageFormat(p, Locale.KOREA);
Object[] values = {2024, 1};
String a = mf.format(values);
// a는 "2,024년 1월"
String q = "{0,number,#}년 {1}월";
MessageFormat plain =
    new MessageFormat(q, Locale.KOREA);
String b = plain.format(values);
// b는 "2024년 1월"
```

`mf.format(values)`에서는 문장에 채울 값들을 `Object` 배열에 담아 넘긴다. `{0}`처럼 번호만 적은 자리에 수를 넘기면 `MessageFormat`은 그 로케일에서 수를 적는 포매터로 글을 만든다. 이 예의 로케일에서는 그 포매터가 정수 부분을 세 자리씩 묶으므로 2024가 `2,024`로 적힌다. `MessageFormat`은 그 수가 금액인지 연도인지를 모른다. `{0,number,#}`처럼 번호 뒤에 `number`와 `DecimalFormat`의 패턴을 적으면 그 패턴으로 적는다. 클래스 메서드 `MessageFormat.format`에는 값을 쉼표로 늘어놓아 넘길 수 있고, 이 메서드는 JVM의 기본 로케일을 쓴다.

### ChoiceFormat: 수가 드는 범위로 글을 고르기

```java
double[] limits = {0, 60, 70, 80, 90};
String[] grades =
    {"F", "D", "C", "B", "A"};
ChoiceFormat cf =
    new ChoiceFormat(limits, grades);
String a = cf.format(95);
// a는 "A"
String b = cf.format(60);
// b는 "D"
String c = cf.format(59.9);
// c는 "F"
```

`ChoiceFormat`은 경계를 적은 배열과 글을 적은 배열을 받는다. 경계는 작은 것부터 적는다. `format`은 받은 수보다 크지 않은 경계 가운데 가장 큰 것을 찾아, 같은 자리의 글을 돌려준다. 60은 경계 60에 들어 `D`이고 59.9는 경계 0에 들어 `F`다. 첫 경계보다 작은 수에는 첫 글을 돌려준다.

| 포매터 | 값 | 글 | 왜 |
|:----|:----|:----|:---|
| `DecimalFormat` | 수 | `1,234.50`, `75.6%` | 자릿수는 패턴이, 기호는 로케일이 정한다 |
| `MessageFormat` | 값 여러 개 | 틀에 값을 채운 문장 | 문장의 모양과 채울 값을 나눈다 |
| `ChoiceFormat` | 수 | 범위마다 정해 둔 글 | 수에 따라 적을 낱말이 다르다 |

{{< callout type="warning" >}}
`LocalDate.now()`, 로케일을 넘기지 않은 `DateTimeFormatter.ofPattern(p)`, 기호를 넘기지 않은 `new DecimalFormat(p)`, 클래스 메서드 `MessageFormat.format`은 JVM의 기본 시간대나 기본 로케일을 쓴다. 기본값은 그 코드에 적혀 있지 않다. 프로그램이 따로 정하지 않으면 JVM이 실행되는 환경의 설정에서 온다. 그래서 같은 코드가 환경에 따라 다른 날짜나 다른 글을 낼 수 있다. 이 차이는 컴파일 오류나 예외 없이도 생긴다.
{{< /callout >}}

---

## 8. Date와 Calendar: 바꿀 수 있는 객체

표준 라이브러리에는 날짜와 시간을 다루는 클래스가 `java.util` 패키지에도 있다. `Date`와 `Calendar`다. 두 클래스의 객체는 내용을 바꿀 수 있고, 날짜와 시각과 시점이 타입으로 나뉘어 있지도 않다. 둘째 원리에 비추어 보면 `java.time`과 무엇이 다른지가 드러난다.

### Date: 시점 하나

```java
Instant start = Instant
    .parse("2024-01-15T05:30:00Z");
Date date = Date.from(start);
long millis = date.getTime();
// millis는 1705296600000
Instant back = date.toInstant();
// back은 2024-01-15T05:30:00Z
```

`Date`는 이름이 날짜이지만 나타내는 것은 시점이다. 시점을 밀리초까지 나타내고, `getTime()`은 에포크에서 그 시점까지의 밀리초 수를 `long` 값으로 돌려준다. 1초는 1,000밀리초이고 1밀리초는 100만 나노초다. `Date`가 나타낼 수 있는 범위 안에서는 `Instant`와 서로 바꿀 수 있고, `Instant`에 담긴 나노초 가운데 밀리초보다 작은 부분은 `Date`로 바꿀 때 버려진다.

`Date`에는 시간대가 없다. `date.toString()`이 돌려주는 글은 그 시점을 JVM의 기본 시간대로 읽은 날짜와 시각이다. 한 `Date` 객체가 기본 시간대에 따라 다른 글이 된다. 첫째 원리에 비추면 `Date`는 시점을 나타내면서 이름과 글은 날짜와 시각처럼 보이는 타입이다.

```java
Date a = new Date(0L);
Date b = a;
b.setTime(1000L);
long t = a.getTime();
// t는 1000
```

`new Date(0L)`은 에포크를 나타내는 객체를 만든다. `setTime`은 그 객체가 나타내는 시점을 바꾼다. `a`와 `b`가 한 객체를 가리키므로 `b`로 바꾼 것이 `a`로도 보인다. 3절의 `LocalDate`와 반대다.

### Calendar: 시점을 필드로 읽고 고치기

```java
Calendar cal =
    new GregorianCalendar(2024, 0, 15);
int year = cal.get(Calendar.YEAR);
// year는 2024
int month = cal.get(Calendar.MONTH);
// month는 0
int dow = cal.get(Calendar.DAY_OF_WEEK);
// dow는 2
```

`Calendar`는 시점 하나와 시간대를 가지고, 그 시점을 연, 월, 일, 시 같은 필드로 읽고 고치는 클래스다. 추상 클래스라서 `new Calendar()`로는 만들 수 없고, 자손인 `GregorianCalendar`의 객체를 만들어 쓴다. 시간대를 넘기지 않으면 JVM의 기본 시간대를 쓴다. 필드는 `Calendar.MONTH` 같은 `int` 상수로 가리키고 값도 `int`로 받는다. `GregorianCalendar`의 월은 0부터 센다. 1월이 0이고 12월이 11이다. 요일은 일요일이 1이고 월요일이 2다. 수가 무엇을 뜻하는지는 타입에 드러나 있지 않다.

```java
Calendar cal =
    new GregorianCalendar(2024, 0, 32);
int month = cal.get(Calendar.MONTH);
// month는 1
int day = cal.get(Calendar.DATE);
// day는 1
```

`Calendar.DATE`는 그 달의 며칠인지를 가리키는 필드다. 1월 32일을 넘기면 예외가 나지 않고 2월 1일이 된다. `Calendar`는 따로 설정하지 않으면 범위를 벗어난 값을 받아들이고, 넘치거나 모자라는 만큼을 이웃한 필드로 넘겨 날짜와 시각을 맞춘다. 13번째 달은 다음 해의 1월이 되고 25시는 다음 날의 1시가 된다. `LocalDate.of(2024, 1, 32)`가 `DateTimeException`을 던지는 것과 반대다.

```java
Calendar due =
    new GregorianCalendar(2024, 0, 31);
Calendar mine = due;
mine.add(Calendar.DATE, 1);
int month = due.get(Calendar.MONTH);
// month는 1
int day = due.get(Calendar.DATE);
// day는 1
```

`add`는 `Calendar` 객체의 내용을 바꾼다. `due`와 `mine`이 한 객체를 가리키므로, `mine`으로 하루를 더하면 `due`로 읽는 날짜도 2월 1일이 된다. 1절에서 게시판의 쪽지를 고쳐 적은 것이다. 3절의 같은 코드에서는 `due`가 1월 31일 그대로였다.

| 견줄 것 | `java.time`의 타입 | `Date`와 `Calendar` | 왜 |
|:----|:----|:----|:---|
| 객체의 내용 | 바꿀 수 없다. 계산은 결과를 담은 객체를 돌려준다 | `setTime`, `set`, `add`가 객체의 내용을 바꾼다 | 바꿀 수 있는 객체를 같이 가리키면 한쪽에서 바꾼 것이 다른 쪽에 보인다 |
| 담는 것 | 날짜, 시각, 시점마다 타입이 따로 있다 | `Date`는 시점을 나타내고, `Calendar`는 시점과 시간대를 가지고 달력의 필드를 다룬다. 날짜만 담거나 시각만 담는 타입은 없다 | 타입이 나뉘어 있지 않으면 담지 않은 것을 묻는 코드를 컴파일러가 가려내지 못한다 |
| 월을 적는 수 | 1부터 12까지 | `GregorianCalendar`는 0부터 11까지 | 수가 뜻하는 것이 타입에 드러나지 않으면 따로 알아 두어야 한다 |
| 1월 32일로 만들기 | `LocalDate.of`는 예외를 던진다 | 따로 설정하지 않은 `GregorianCalendar`는 2월 1일로 맞춘다 | 맞추어 버리면 틀린 값이 들어온 자리를 알 수 없다 |

### SimpleDateFormat: Date를 적는 포매터

```java
Instant start = Instant
    .parse("2024-01-15T05:30:00Z");
Date date = Date.from(start);
SimpleDateFormat f =
    new SimpleDateFormat(
        "MM-dd HH:mm", Locale.US);
f.setTimeZone(
    TimeZone.getTimeZone("Asia/Seoul"));
String a = f.format(date);
// a는 "01-15 14:30"
f.setTimeZone(TimeZone.getTimeZone(
    "America/New_York"));
String b = f.format(date);
// b는 "01-15 00:30"
```

`SimpleDateFormat`은 `Date`를 글로 적는 `java.text`의 포매터이고, `TimeZone`은 `java.util`에서 시간대를 나타내는 클래스다. `Date`는 시점이므로 날짜와 시각으로 적으려면 시간대가 있어야 하고, 그 시간대를 포매터가 가진다. 정하지 않으면 JVM의 기본 시간대다. 로케일도 포매터가 가지고, 넘기지 않으면 JVM의 기본 로케일이다. 한 `Date`가 포매터의 시간대에 따라 다른 글이 된다. 첫째 원리다.

`setTimeZone`은 포매터의 내용을 바꾼다. `SimpleDateFormat`도 내용을 바꿀 수 있는 객체라서, 한 객체를 여러 곳에서 같이 쓰면 한 곳에서 바꾼 시간대가 다른 곳의 글에 나타난다.

### 두 벌 사이를 오가기

| 바꿀 것 | 식 | 왜 |
|:----|:----|:---|
| `Instant`를 `Date`로 | `Date.from(instant)` | 둘 다 시점을 나타낸다. `Date`가 나타낼 수 있는 범위 밖의 시점이면 예외를 던진다 |
| `Date`를 `Instant`로 | `date.toInstant()` | 둘 다 시점을 나타낸다 |
| `Date`를 `LocalDate`로 | `date.toInstant().atZone(zone).toLocalDate()` | 시점에서 날짜를 얻으려면 시간대가 든다 |

---

## 9. 실행을 따라가기

뉴욕 사무실이 적어 보낸 글에서 회의의 날짜와 시각을 읽고, 하루 뒤의 회의가 서울에서는 몇 시인지를 글로 적는 프로그램이다.

```java
// Meeting.java
import java.time.*;
import java.time.format.*;

public class Meeting {
  public static void main(
      String[] args) {
    DateTimeFormatter input =
        DateTimeFormatter.ofPattern(
            "yyyy-MM-dd HH:mm");
    LocalDateTime note =
        LocalDateTime.parse(
            "2024-03-09 12:00", input);
    ZoneId newYork =
        ZoneId.of("America/New_York");
    ZoneId seoul =
        ZoneId.of("Asia/Seoul");
    ZonedDateTime first =
        note.atZone(newYork);
    ZonedDateTime second =
        first.plus(Period.ofDays(1));
    Duration gap =
        Duration.between(first, second);
    ZonedDateTime here = second
        .withZoneSameInstant(seoul);
    DateTimeFormatter output =
        DateTimeFormatter.ofPattern(
            "M월 d일 HH:mm");
    String text = here.format(output);
    String line =
        text + " " + gap.toHours();
    System.out.println(line);
  }
}
```

`main`이 하는 일을 차례대로 따라가면 이렇다.

| 차례 | 식 | 하는 일 | 그 뒤의 모습 | 왜 |
|:----|:----|:----|:----|:---|
| 1 | `LocalDateTime.parse(...)` | 글 `"2024-03-09 12:00"`을 패턴대로 읽는다 | `note`는 3월 9일 12시를 담는다. 어느 지역의 것인지는 담겨 있지 않다 | 글과 값은 다른 것이고 포매터가 둘을 잇는다 |
| 2 | `note.atZone(newYork)` | 뉴욕의 시간대를 붙인다 | `first`의 시점은 UTC로 3월 9일 17시다 | 3월 9일의 뉴욕은 오프셋이 `-05:00`이다 |
| 3 | `first.plus(Period.ofDays(1))` | 달력의 날짜를 하루 넘긴다 | `second`는 뉴욕의 3월 10일 12시이고, 시점은 UTC로 3월 10일 16시다 | 3월 10일에 시계를 돌린 뒤의 오프셋은 `-04:00`이다. `first`가 가리키는 객체는 그대로다 |
| 4 | `Duration.between(first, second)` | 두 시점 사이의 길이를 잰다 | `gap`은 23시간이다 | 달력으로는 하루이고 흐른 시간은 23시간이다 |
| 5 | `second.withZoneSameInstant(seoul)` | 같은 시점을 서울의 달력과 시계로 읽는다 | `here`는 서울의 3월 11일 1시다 | 서울의 오프셋은 `+09:00`이다 |
| 6 | `here.format(output)` | 값을 패턴대로 적는다 | `text`는 `"3월 11일 01:00"`이다 | 값을 어떤 글로 적을지는 포매터가 정한다 |
| 7 | `text + " " + gap.toHours()` | `text`와, `gap.toHours()`가 돌려준 23을 빈칸으로 잇는다 | `line`은 `"3월 11일 01:00 23"`이다 | `toHours()`는 그 길이에 온전히 들어 있는 시간의 수를 돌려준다 |

세 원리가 이 프로그램에 모두 들어 있다. 1번에서 글은 값이 되고 6번에서 값은 다시 글이 된다. 그 사이의 계산은 모두 값으로 한다. 셋째 원리다. 2번에서 시간대를 붙이기 전의 `note`로는 시점을 알 수 없고, 3번과 4번에서는 달력의 하루와 흐른 23시간이 갈린다. 첫째 원리다. 2번부터 5번까지의 메서드는 저마다 결과를 담은 객체를 돌려주고, 앞의 객체는 하나도 바뀌지 않는다. 둘째 원리다.

---

## 핵심 정리

| 항목 | 핵심 | 왜 |
|:----|:----|:---|
| 시점과 날짜와 시각 | 시점은 하나이고 날짜와 시각은 지역마다 다르다 | 한 시점을 지역마다 다른 달력과 시계로 읽는다 |
| `LocalDate`, `LocalTime`, `LocalDateTime` | 날짜, 시각, 날짜와 시각을 담는다. 어느 지역의 것인지는 담지 않는다 | 시간대도 오프셋도 없어서 시점이 정해지지 않는다 |
| 타입이 정하는 것 | 타입에 없는 메서드를 부르면 컴파일되지 않는다. 인자의 타입이 맞아도 그 타입이 더하지 못하는 간격이나 적지 못하는 패턴이면 실행할 때 예외가 난다 | 답할 수 있는 물음과 할 수 있는 계산을 타입이 정한다 |
| 없는 날짜 | `LocalDate.of(2023, 2, 29)`는 `DateTimeException`을 던진다 | 달력에 없는 날짜를 담은 객체는 만들어지지 않는다 |
| 계산 | `plusDays`, `withMonth` 같은 메서드는 원래 객체를 그대로 두고 결과를 담은 객체를 돌려준다 | 객체의 내용을 바꿀 수 없다 |
| 달을 더하기 | 없는 날짜가 되면 그 달의 마지막 날이 된다 | 한 달의 길이가 달마다 다르다 |
| 견주기 | `equals`, `isBefore`, `isAfter`, `compareTo`로 견준다 | 두 `LocalDate`는 `<`로 견줄 수 없고, 두 참조의 `==`는 같은 객체인지를 묻는다 |
| `Instant` | 에포크에서 흐른 초와 나노초로 시점을 담는다 | 시점에는 지역이 없다 |
| `ZoneId` | 시점을 날짜와 시각으로 읽는 규칙인 시간대를 가리킨다 | 오프셋이 시점에 따라 달라지는 시간대가 있다 |
| `ZonedDateTime` | 날짜와 시각, 오프셋, 시간대를 같이 담는다 | 날짜와 시각에 오프셋이 정해지면 시점이 하나로 정해진다 |
| `withZoneSameInstant` | 시점을 그대로 두고 다른 시간대의 날짜와 시각으로 바꾼다 | 같은 시점을 다른 달력과 시계로 읽는다 |
| 시계를 돌리는 날 | `atZone`은 없는 시각을 건너뛴 길이만큼 뒤의 시각으로 맞추고, 두 번 있는 시각은 앞의 것을 고른다 | 그 지역의 시계에 없는 값은 담지 않는다 |
| `LocalDate.now()` | 컴퓨터의 시계를 읽고 JVM의 기본 시간대로 날짜를 구한다 | 시점에서 날짜를 얻으려면 시간대가 든다 |
| `Period` | 년, 월, 일의 수로 달력의 간격을 담는다 | 한 달의 날수는 달마다 다르다 |
| `Duration` | 초와 나노초로 시간의 길이를 담는다 | 시간의 길이는 달력과 상관없이 초로 잰다 |
| 하루와 24시간 | 더하는 사이에 오프셋이 바뀌면 두 결과가 달라질 수 있다 | 하루는 달력의 간격이고 24시간은 시간의 길이다 |
| 형식화와 파싱 | 값을 글로 적고, 글을 읽어 값을 만든다 | 값과 글은 다른 것이다 |
| `DateTimeFormatter` | 글을 적고 읽는 규칙과 로케일을 담고, 내용을 바꿀 수 없다 | 적을 때와 읽을 때 같은 형식을 쓴다 |
| 날짜의 파싱 | `LocalDate.parse(text, f)`는 글 전체가 패턴과 맞아야 한다. 그 달의 날수를 넘는 31까지의 일은 마지막 날로 맞추고, 엄격하게 읽는 포매터는 거절한다 | 읽는 방식을 포매터가 정한다 |
| `DecimalFormat` | `0`과 `#`으로 자리를 적고, 기호는 로케일이 정한다. 따로 정하지 않으면 절반을 짝수 쪽으로 반올림한다 | 한 수를 적는 글이 지역마다 다르다 |
| `MessageFormat` | 틀의 `{0}`에 값을 채운다. 번호만 적은 자리의 수는 그 로케일에서 수를 적는 포매터로 적는다 | 문장의 모양과 채울 값을 나눈다 |
| `ChoiceFormat` | 수가 드는 범위의 글을 고른다 | 수에 따라 적을 낱말이 다르다 |
| 기본 시간대와 기본 로케일 | 넘기지 않으면 JVM의 기본값을 쓴다 | 같은 코드가 환경에 따라 다른 결과를 낼 수 있다 |
| `Date` | 에포크에서 흐른 밀리초로 시점을 나타낸다. 내용을 바꿀 수 있다 | 이름과 달리 날짜를 담지 않는다 |
| `Calendar` | `GregorianCalendar`는 월을 0부터 세고, 따로 설정하지 않으면 범위를 벗어난 값을 이웃한 필드로 넘겨 맞춘다. 내용을 바꿀 수 있다 | 한 객체를 같이 가리키면 한쪽에서 바꾼 것이 다른 쪽에 보인다 |

{{< callout type="info" >}}
**용어 정리**
- **시점**: 시간의 흐름 위의 한 점. 어느 곳에서나 같다
- **UTC**: 세계의 여러 지역이 시각을 정할 때 기준으로 삼는 시간
- **에포크**: UTC의 1970년 1월 1일 0시. `Instant`와 `Date`가 시점을 세는 기준이다
- **시간대**: 시점을 날짜와 시각으로 읽는 규칙. 어느 시점에 어느 오프셋을 쓰는지를 정한다. `ZoneId`가 가리킨다
- **오프셋**: 한 지역의 날짜와 시각이 UTC보다 앞서거나 뒤서는 차이. `ZoneOffset`이 담는다
- **`LocalDate`, `LocalTime`, `LocalDateTime`**: 날짜, 시각, 날짜와 시각을 담는 타입. 시간대를 담지 않는다
- **`ZonedDateTime`**: 날짜와 시각, 오프셋, 시간대를 같이 담는 타입
- **`Instant`**: 시점을 담는 타입
- **`Period`**: 년, 월, 일의 수로 달력의 간격을 담는 타입
- **`Duration`**: 초와 나노초로 시간의 길이를 담는 타입
- **`ChronoUnit`**: `DAYS`, `HOURS` 같은 단위를 값으로 가지는 타입
- **`TemporalAdjusters`**: 그 달의 마지막 날처럼 이름이 붙은 조정 방법을 만들어 주는 클래스
- **형식화**: 값을 글로 적는 일
- **파싱**: 글을 읽어 값을 만드는 일
- **포매터**: 형식화와 파싱을 맡는 객체. `DateTimeFormatter`, `DecimalFormat`, `MessageFormat`, `ChoiceFormat`, `SimpleDateFormat`이 있다
- **패턴**: 글의 모양을 적은 문자열
- **로케일**: 언어와 지역. `Locale` 객체로 나타낸다
- **ISO 8601**: 날짜와 시간을 적는 국제 표준. `LocalDate` 같은 타입의 `toString()`과 인자가 하나인 `parse`가 따른다
- **`Date`**: 에포크에서 흐른 밀리초로 시점을 나타내는 `java.util`의 클래스
- **`Calendar`**: 시점을 연, 월, 일 같은 필드로 읽고 고치는 `java.util`의 클래스
{{< /callout >}}
