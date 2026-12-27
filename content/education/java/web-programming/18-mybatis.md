---
title: "18. 마이바티스 프레임워크"
description: "SQL에 이름을 붙여 따로 두고 인터페이스로 부르는 방법. 값을 건네는 두 방법, 결과를 객체로 옮기기, 동적 SQL, 세션"
summary: "매퍼 인터페이스와 매퍼 XML, #{}와 ${}, resultMap과 조인, where와 foreach, 세션과 확정과 캐시, 스프링과 함께 쓰기"
date: 2026-03-14
weight: 18
aliases:
  - /education/java/web-programming/19-mybatis/
---

SQL을 자바 문자열로 적으면 조회가 복잡해질수록 코드에서 SQL을 알아보기 어렵다. 조건이 있을 때만 붙는 구절이 생기면 문자열을 잇는 `if`가 SQL 사이에 끼어든다. 마이바티스는 SQL을 자바 밖에 두고, 값을 넣는 일과 결과를 객체로 옮기는 일을 맡는다. SQL을 대신 지어 주지는 않는다. 무엇을 어떻게 조회할지는 그대로 개발자가 적는다. 자바 예의 클래스는 `com.example` 패키지에 둔다. `package`와 `import`는 줄인다. 원리는 셋이다.

첫째, **SQL에 이름을 붙여 따로 두고, 자바는 그 이름으로 부른다.** 이름은 인터페이스의 메서드가 된다.

둘째, **문장의 모양은 미리 적어 둔 구절에서 고르고, 값은 자리로 건넨다.** 바깥에서 받은 글자를 문장에 이어 붙이지 않는다.

셋째, **SQL은 세션 안에서 실행한다.** 연결과 읽어 둔 결과를 세션이 쥐고, 확정과 되돌리기도 세션에 시킨다.

---

## 1. SQL에 이름 붙이기

예에서 쓰는 `stock` 테이블에는 상품마다 한 행이 있다. `item`이 기본 키이고, 남은 수량 `remain`은 비어 있을 수 없는 정수다. 선반 번호 `shelf_no`는 비어 있을 수 있는 정수다. `take`로 가져갈 수량 `n`은 1 이상인 수만 온다고 본다. 자바 쪽에는 행을 담을 레코드와, 할 일을 적은 인터페이스를 둔다.

```java
record Stock(String item, int remain,
    Integer shelfNo) {}

interface StockMapper {
  List<Stock> few(int limit);

  Optional<Stock> find(String item);

  int take(@Param("item") String item,
    @Param("n") int n);
}
```

이런 인터페이스를 매퍼라 한다. 구현 클래스는 만들지 않는다. SQL은 매퍼 XML에 적는다. 다음은 `com/example/StockMapper.xml`의 내용이다.

```xml
<mapper
  namespace="com.example.StockMapper">

  <sql id="cols">
    item, remain, shelf_no
  </sql>

  <select id="few"
    resultType="com.example.Stock">
    select <include refid="cols"/>
    from stock
    where remain &lt; #{limit}
  </select>

  <select id="find"
    resultType="com.example.Stock">
    select <include refid="cols"/>
    from stock
    where item = #{item}
  </select>

  <update id="take">
    update stock
    set remain = remain - #{n}
    where item = #{item}
      and remain >= #{n}
  </update>
</mapper>
```

첫째 원리다. `namespace`와 `id`를 이은 `com.example.StockMapper.few`가 이 문장의 이름이다. `namespace`를 인터페이스의 이름과 같게, `id`를 메서드의 이름과 같게 적으면 둘이 이어진다.

| 적는 것 | 뜻 | 왜 |
|:----|:----|:---|
| `namespace` | 문장의 이름 앞에 붙는 말 | 다른 매퍼에도 `find`가 있을 수 있다 |
| `id` | 그 안에서 문장을 가리키는 이름 | 메서드의 이름과 맞춘다 |
| `resultType` | 행 하나를 담을 타입 | 목록을 받더라도 목록이 아니라 그 안에 든 것의 타입을 적는다 |
| `#{이름}` | 값이 들어갈 자리 | 값은 문장과 따로 건넨다 |
| `<sql>`과 `<include>` | 여러 문장이 함께 쓰는 조각 | 칼럼의 목록을 한 번만 적는다 |

파일의 앞에는 어떤 태그를 어디에 쓸 수 있는지를 정한 문서를 가리키는 `DOCTYPE`이 있어야 한다. 마이바티스는 읽을 때 이것으로 틀린 태그를 가려낸다. 위의 예에서는 줄였다.

SQL을 따로 두는 데는 얻는 것과 잃는 것이 있다.

| 달라지는 것 | 자바 문자열 | 매퍼 XML | 왜 |
|:----|:----|:----|:---|
| SQL을 읽고 고치기 | 코드 사이에 끼어 있다 | SQL끼리 모여 있다 | 문장이 길수록 차이가 커진다 |
| 부르는 자리에서 SQL 보기 | 바로 보인다 | 파일을 옮겨 가야 한다 | 이름만 보고 부른다 |
| 이름이 어긋난 것을 아는 때 | 이름이 없다 | 실행할 때 | 컴파일러는 XML을 읽지 않는다 |

짧은 SQL은 `@Select` 같은 애노테이션으로 메서드 위에 바로 적을 수도 있다. 조건에 따라 달라지는 문장도 적을 수 있지만, 태그까지 자바 문자열 안에 들어간다.

{{< callout type="warning" >}}
XML에서 `<`는 태그의 시작이다. SQL의 `<`는 `&lt;`로 적거나 `<![CDATA[`와 `]]>` 사이에 둔다. `>`는 그대로 적어도 된다. `CDATA` 안에서는 모두 글자로 읽히므로, 그 안에 둔 `<if>`는 태그로 일하지 않고 SQL에 그대로 남는다. 부등호가 있는 줄만 감싸는 까닭이다.
{{< /callout >}}

---

## 2. 메서드에서 문장으로

구현이 없는 인터페이스를 어떻게 부를까. 마이바티스에는 이름으로 문장을 찾아 실행하는 `SqlSession`이 있다. 메서드를 부르면 이름을 이어서 `SqlSession`에 넘기는 프록시를 만들면 된다. 인자 하나를 받아 목록을 돌려주는 조회만 다룬다면 이 정도다.

```java
class MiniMapper {
  static <T> T of(Class<T> type,
      SqlSession session) {
    InvocationHandler h =
      (proxy, method, args) ->
        session.selectList(
          type.getName() + "."
            + method.getName(),
          args[0]);
    return type.cast(
      Proxy.newProxyInstance(
        type.getClassLoader(),
        new Class<?>[] {type}, h));
  }
}
```

`MiniMapper.of(StockMapper.class, session).few(5)`는 `session.selectList("com.example.StockMapper.few", 5)`와 같은 일을 한다. 문자열로 이름을 적으면 오타도 틀린 인자도 컴파일러가 모른다. 인터페이스로 부르면 자바 쪽의 이름과 타입은 컴파일러가 살핀다.

마이바티스의 `getMapper`가 돌려주는 것도 이런 프록시다. XML의 태그로 조회인지 변경인지를 알고, 조회라면 메서드의 반환 타입을 보고 결과를 어떻게 돌려줄지 정한다. 목록이 아니라 하나를 받는 조회에서, 객체로 옮긴 결과가 둘 이상이면 `TooManyResultsException`이 난다.

| 반환 타입 | 결과 | 왜 |
|:----|:----|:---|
| `List<Stock>` | 행마다 하나씩 담은 목록. 없으면 빈 목록 | 몇이든 받을 수 있다 |
| `Stock` | 그 객체. 없으면 `null` | 하나를 돌려주기로 한 메서드다 |
| `Optional<Stock>` | 없으면 빈 `Optional` | 없을 수 있다는 것이 타입에 드러난다 |
| 조회의 `int` | 칸 하나의 값. 행이 없거나 칸이 비면 `BindingException` | `null`을 `int`로 돌려줄 수 없다 |
| 변경의 `int` | 데이터베이스가 알려 준 처리한 행의 수 | `boolean`으로 받으면 그 수가 0보다 큰지를 돌려준다 |

문장은 이름만으로 찾는다. 그래서 매개변수만 다른 같은 이름의 메서드를 두면 둘 다 같은 문장으로 간다. 메서드에 맞는 문장이 없으면 그 메서드를 부를 때 `BindingException`이 난다. 한 매퍼에 `id`가 같은 문장을 둘 적거나 없는 타입을 적은 것은 더 일찍, 매퍼 XML을 읽을 때 드러난다. SQL 자체의 잘못은 데이터베이스에 보내야 드러난다.

---

## 3. 값을 건네는 두 방법

값이 들어갈 자리는 두 가지로 적을 수 있고, 하는 일이 전혀 다르다.

| 적는 법 | 하는 일 | 쓰는 자리 | 왜 |
|:----|:----|:----|:---|
| `#{item}` | 그 자리를 `?`로 바꾸고 값을 따로 넣는다 | 값 | 무엇이 와도 값으로만 쓰인다 |
| `${item}` | 값을 글자로 문장에 이어 붙인다 | 코드가 정한 테이블이나 칼럼의 이름 | 이름의 자리에는 `?`를 쓸 수 없다 |

둘째 원리다. `where item = '${item}'`에 `x' or '1'='1`이 들어오면 조건의 모양이 바뀌어 모든 행이 나온다. `#{item}`이면 그런 이름의 상품을 찾을 뿐이다.

칼럼의 이름을 바깥에서 받아 정렬할 때가 어렵다. `order by #{sort}`는 칼럼이 아니라 값 하나를 건네는 것이라 뜻대로 정렬되지 않는다. 그렇다고 받은 글자를 `${sort}`에 넣으면 SQL 주입이 된다. 바깥에서는 무엇으로 정렬할지만 받고, 칼럼의 이름은 미리 적어 둔 것에서 고른다. 5절의 `<choose>`가 그 일을 한다.

XML에서 값을 부르는 이름은 매개변수의 모양에 따라 정해진다.

| 매개변수 | XML에서 부르는 이름 | 왜 |
|:----|:----|:---|
| 수나 문자열 하나 | 매개변수와 같은 이름을 적는다. `#{}`에서는 무엇을 적어도 그 값이다 | 고를 것이 없다 |
| 객체 하나 | 객체의 속성 | 객체에서 꺼낸다 |
| `Map` 하나 | 키 | 키로 꺼낸다 |
| 목록 하나 | `list`나 `collection` | `#{}`에 바로 넣지 못한다. 5절의 `<foreach>`에서 돌 때 부른다 |
| 둘 이상 | `@Param`에 적은 이름 | 어느 값인지 가려야 한다 |

앞의 넷은 `@Param`을 적지 않았을 때다. 하나뿐이어도 `@Param`을 적으면 그 이름으로 부른다. 둘 이상인데 적지 않으면 자바의 매개변수 이름으로 부른다. 다만 컴파일할 때 이름을 클래스 파일에 남기지 않으면 그 이름을 알 수 없어 `arg0`, `arg1`이 된다. `@Param`을 적으면 컴파일 설정에 기대지 않는다.

자바의 값을 `?`에 넣는 일과 칼럼을 자바의 값으로 읽는 일은 타입마다 정해진 타입 처리기가 맡는다. 수나 문자열이나 날짜처럼 처리기가 있는 타입은 그대로 건네고 받을 수 있다.

데이터베이스가 매긴 키는 건넨 객체에 받을 수 있다. `orders` 테이블의 `id`를 데이터베이스가 매긴다면 이렇게 적는다.

```java
class NewOrder {
  private Long id;
  private final String item;
  private final int count;

  NewOrder(String item, int count) {
    this.item = item;
    this.count = count;
  }

  Long getId() {
    return id;
  }
}

interface OrderMapper {
  int add(NewOrder order);
}
```

```xml
<mapper
  namespace="com.example.OrderMapper">
  <insert id="add"
    useGeneratedKeys="true"
    keyProperty="id">
    insert into orders (item, cnt)
    values (#{item}, #{count})
  </insert>
</mapper>
```

`useGeneratedKeys`는 드라이버에 만들어진 키를 달라고 하는 표시고, `keyProperty`는 그 키를 써 넣을 속성이다. `id`에 `final`이 없으므로 세터가 없어도 필드에 바로 쓴다. `add`가 돌려주는 것은 처리한 행의 수고, 키는 `order.getId()`로 읽는다. 객체를 고쳐서 알려 주는 방식이라, 만든 뒤에 고칠 수 없는 레코드로는 받지 못한다. 이 예는 드라이버가 만들어진 키를 돌려준다고 본 것이다.

---

## 4. 행을 객체로 옮기기

`resultType`만 적으면 마이바티스가 칼럼을 객체에 맞춘다. 맞추는 방법은 클래스의 모양에 따라 다르다. 인자 없는 생성자가 있으면 객체를 먼저 만들고 이름이 같은 속성을 채운다. 레코드처럼 생성자에 값을 모두 건네야 하면, 따로 정하지 않는 한 **칼럼의 차례**를 생성자의 매개변수 차례에 맞춘다.

| 어긋난 것 | 속성을 채울 때 | 생성자에 건넬 때 | 왜 |
|:----|:----|:----|:---|
| 결과의 칼럼이 모자란다 | 그 속성을 건드리지 않는다 | 예외를 던진다 | 생성자는 인자가 모두 있어야 부를 수 있다 |
| `select`에 적은 차례가 다르다 | 상관없다 | 값이 뒤바뀌거나 예외가 난다 | 앞은 이름으로, 뒤는 차례로 맞춘다 |
| `null`을 `int`에 넣을 때 | 건드리지 않아 처음 값이 남는다. 따로 정하지 않은 필드라면 0이다 | 예외를 던진다 | `int`는 없음을 담지 못한다 |

`remain`과 `shelf_no`는 둘 다 정수라서, 차례를 바꿔 적어도 선반 번호가 있는 행이면 예외 없이 뒤바뀐다. 1절에서 칼럼의 목록을 `<sql>` 하나에 둔 것은 이 때문이기도 하다. 생성자도 이름으로 맞추려면 `argNameBasedConstructorAutoMapping` 설정을 켠다. 레코드가 아니면 매개변수의 이름이 클래스 파일에 남아 있거나 `@Param`이 있어야 한다. 이름으로 맞출 때 `shelf_no`와 `shelfNo`를 같은 것으로 보려면 `mapUnderscoreToCamelCase`도 켠다. 켜지 않으면 `select`에서 별칭을 붙여 이름을 맞춘다.

조인한 여러 행을 객체 하나와 그 안의 목록으로 묶으려면 이름만으로는 모자란다. 선반마다 놓인 상품을 함께 읽으면, 선반 하나가 상품의 수만큼 여러 행으로 나온다. 어떤 행이 같은 선반이고 어느 칼럼이 목록에 들어갈지를 `<resultMap>`에 적는다. `shelf` 테이블에는 번호 `no`와 이름 `name`이 있다.

```java
class Shelf {
  private int no;
  private String name;
  private List<String> items;
}

interface ShelfMapper {
  List<Shelf> all();
}
```

```xml
<mapper
  namespace="com.example.ShelfMapper">
  <resultMap id="shelf"
    type="com.example.Shelf">
    <id property="no" column="no"/>
    <result property="name"
      column="name"/>
    <collection property="items"
      ofType="string">
      <result column="item"/>
    </collection>
  </resultMap>

  <select id="all" resultMap="shelf">
    select h.no, h.name, s.item
    from shelf h
    left join stock s
      on s.shelf_no = h.no
  </select>
</mapper>
```

| 적는 것 | 뜻 | 왜 |
|:----|:----|:---|
| `<id>` | 여러 행을 묶을 때 같은 객체를 가려내는 칼럼 | 이것이 같은 행이 선반 하나로 모인다 |
| `<result>` | 칼럼 하나를 속성 하나에 넣는다 | 이름이 달라도 이을 수 있다 |
| `<collection>` | 여러 행에서 모은 목록 | 선반 하나에 상품이 여럿이다 |
| `<association>` | 안에 든 객체 하나 | 상품에서 선반을 보면 하나다 |

값을 읽는 메서드는 예에서 줄였다. 필드에 `final`이 없으면 세터가 없어도 마이바티스가 채운다. 상품이 없는 선반은 `item`이 비어 있는 한 행으로 나오고, 목록은 빈 채로 남는다. 바깥의 선반은 `no`로 가리고, 같은 선반 안에서는 `item`으로 목록의 원소를 가린다. 그래서 한 선반에서 `item`이 같은 행이 둘 나오면 하나만 담긴다. 여기서는 `item`이 `stock`의 기본 키라 그런 일이 없다. 두 테이블에 이름이 같은 칼럼이 있으면 `select`에서 별칭을 붙여 가른다.

{{< callout type="warning" >}}
조인한 결과를 `limit` 같은 것으로 자르면 선반이 아니라 행을 센다. 선반 열을 달라고 했는데 셋만 나오거나, 선반에 딸린 상품의 일부가 빠질 수 있다. 선반을 먼저 골라 자른 다음 조인한다. `<collection>`에 다른 조회를 적어 따로 읽게 할 수도 있지만, 그러면 선반의 수만큼 조회가 늘어난다.
{{< /callout >}}

---

## 5. 조건으로 문장을 짜기

검색 화면에서는 채운 칸만 조건이 된다. 수량의 위쪽 끝과 상품의 목록과 정렬을 받는 조회를 `StockMapper`에 더한다.

```java
record StockQuery(Integer max,
    List<String> items, String sort) {}
```

```java
List<Stock> search(StockQuery query);
```

```xml
<select id="search"
  resultType="com.example.Stock">
  select <include refid="cols"/>
  from stock
  <where>
    <if test="max != null">
      remain &lt;= #{max}
    </if>
    <if test="items != null
        and !items.isEmpty()">
      and item in
      <foreach collection="items"
        item="it" open="("
        separator="," close=")">
        #{it}
      </foreach>
    </if>
  </where>
  order by
  <choose>
    <when test="sort == 'remain'">
      remain, item
    </when>
    <otherwise>item</otherwise>
  </choose>
</select>
```

부를 때마다 조건을 살펴 문장을 새로 짠다. 이렇게 값에 따라 모양이 달라지는 문장을 동적 SQL이라 한다.

| `max` | `items` | 짜인 조건 | 왜 |
|:----|:----|:----|:---|
| 5 | `null` | `WHERE remain <= ?` | 첫 조건만 참이다 |
| `null` | 둘 | `WHERE item in (?, ?)` | `<where>`가 앞에 남은 `and`를 뗀다 |
| 5 | 둘 | `WHERE remain <= ? and item in (?, ?)` | 둘 다 참이다 |
| `null` | 빈 목록 | 없음 | 안이 비면 `<where>`는 아무것도 적지 않는다 |

둘째 원리가 그대로다. 조건은 적어 둔 구절을 넣을지 말지를 고르고, 견줄 값은 `?`로 간다. `sort`에 무엇이 들어와도 문장에 들어가는 것은 XML에 적어 둔 둘 가운데 하나다.

| 태그 | 하는 일 | 왜 |
|:----|:----|:---|
| `<if>` | `test`가 참이면 안의 글자를 넣는다 | 없는 조건은 문장에 없어야 한다 |
| `<choose>` | 위에서부터 처음 참인 `<when>` 하나만 넣는다 | 여럿 가운데 하나를 고른다. 없으면 `<otherwise>`다 |
| `<where>` | 안에 무엇이 있으면 `WHERE`를 붙이고, 맨 앞의 `and`나 `or`를 뗀다 | 어느 조건이 첫 번째가 될지 모른다 |
| `<set>` | 안에 무엇이 있으면 `SET`을 붙이고, 끝의 쉼표를 뗀다 | 고칠 칼럼만 적을 때 어느 것이 마지막일지 모른다 |
| `<foreach>` | 목록을 돌며 되풀이한다 | `?` 하나에는 값 하나만 들어간다 |

`<foreach>`는 목록이 비면 `open`과 `close`도 적지 않는다. `item in` 뒤가 비어 SQL이 틀리므로 미리 살핀다. 이때 무엇을 돌려줄지도 정해야 한다. 이 예는 빈 목록을 상품으로 거르지 않겠다는 뜻으로 보아, 수량 조건도 없으면 모든 상품을 찾는다. 고른 상품이 없으니 결과도 없어야 하는 일이라면, 부르기 전에 자바에서 빈 목록을 돌려준다.

`test`에 적는 것은 자바가 아니라 OGNL이라는 표현식이다. 닮았지만 다른 데가 있다.

| 적은 것 | 되는 일 | 왜 |
|:----|:----|:---|
| `max != ''` | `max`가 0이면 거짓이 되어 조건이 빠진다 | 수와 견줄 때 빈 문자열을 0으로 본다. 수에는 `!= null`만 적는다 |
| `sort == 'Y'` | `sort`가 문자열 `"Y"`여도 참이 되지 않고 예외가 난다 | 작은따옴표 안의 한 글자는 `char`고, `char`와 문자열은 둘 다 수로 바꾸어 견준다. `test='sort == "Y"'`로 적는다 |

{{< callout type="warning" >}}
`<where>`는 조건이 모두 빠지면 `WHERE`까지 없앤다. 조회라면 모든 행을 읽고, `delete`나 `update`라면 모든 행을 지우거나 고친다. 변경하는 문장에서 꼭 있어야 하는 조건은 `<if>`로 감싸지 않는다. 값이 `null`이면 `item = NULL`을 견주는 셈이라 아무 행도 맞지 않는다.
{{< /callout >}}

---

## 6. 세션 안에서 실행하기

매퍼를 쓰려면 `SqlSession`이 있어야 하고, 그것은 `SqlSessionFactory`가 연다. 팩토리는 설정 파일을 읽어 만든다. 다음은 `mybatis.xml`이다. 여기에도 `DOCTYPE`을 적어야 한다.

```xml
<configuration>
  <environments default="shop">
    <environment id="shop">
      <transactionManager
        type="JDBC"/>
      <dataSource type="JNDI">
        <property name="data_source"
          value=
           "java:comp/env/jdbc/shop"/>
      </dataSource>
    </environment>
  </environments>
  <mappers>
    <mapper class=
      "com.example.StockMapper"/>
  </mappers>
</configuration>
```

연결은 컨테이너가 만들어 둔 풀에서 얻는다. 매퍼는 인터페이스로 등록했다. 그러면 클래스패스에서 이름과 경로가 같은 XML을 함께 읽는다. 4절의 두 설정은 `<environments>` 앞에 `<settings>`를 두고 적는다.

```java
class StockApp {
  private final
    SqlSessionFactory factory;

  StockApp() throws IOException {
    try (InputStream in = Resources
        .getResourceAsStream(
          "mybatis.xml")) {
      factory =
        new SqlSessionFactoryBuilder()
          .build(in);
    }
  }

  boolean take(String item, int n) {
    try (SqlSession session =
        factory.openSession()) {
      StockMapper mapper =
        session.getMapper(
          StockMapper.class);
      int rows =
        mapper.take(item, n);
      session.commit();
      return rows == 1;
    }
  }
}
```

셋째 원리다. 세션은 처음 SQL을 보낼 때 연결을 얻어, 닫을 때까지 쥔다. `openSession()`으로 연 세션은 자동 커밋을 끄고 일하므로, 그 사이에 보낸 문장은 `commit()`에서 함께 확정된다. 변경한 다음 `commit()` 없이 닫으면 되돌린다. 예외가 나서 `commit()`에 이르지 못해도 그렇다. 이렇게 함께 확정하거나 되돌리는 범위가 트랜잭션이다. 세션과 트랜잭션이 꼭 겹치는 것은 아니다. 변경을 `commit()`으로 확정해도 세션은 닫히지 않으므로, 이어서 다음 일을 할 수 있다.

| 객체 | 사는 동안 | 왜 |
|:----|:----|:---|
| `SqlSessionFactory` | 애플리케이션과 같다. 하나를 함께 쓴다 | 설정과 문장은 모두가 함께 써도 된다. 따로 있어야 하는 것은 세션에 둔다 |
| `SqlSession` | 이어서 하는 일 하나. 여러 스레드가 함께 쓰지 않는다 | 연결과 읽어 둔 결과를 쥐고 있다 |
| 매퍼 | 그것을 꺼낸 세션까지 | 세션에 일을 넘기는 프록시다. 닫힌 세션의 매퍼는 쓸 수 없다 |

따로 설정하지 않으면 세션은 읽은 결과도 기억한다. 같은 세션에서 같은 문장을 같은 값으로 다시 조회하면, 데이터베이스에 묻지 않고 먼저 만든 객체를 그대로 돌려준다. 이것을 로컬 캐시라 한다. 그 세션으로 변경하거나 확정하거나 되돌리면 비운다.

{{< callout type="warning" >}}
로컬 캐시가 아는 것은 그 세션이 한 일뿐이다. 다른 쪽에서 행을 고쳐도 같은 세션에서는 먼저 읽은 것이 다시 나온다. 돌려받은 목록에서 하나를 지우면, 다음 조회에서도 지워진 목록을 받는다. 새 목록에 옮겨서 지우면 기억해 둔 목록은 그대로다. 원소는 같은 객체라서, 원소를 고친 것은 양쪽에 보인다. `flushCache="true"`를 적은 조회는 기억한 것을 비우고 데이터베이스에 다시 묻는다. 그때 다른 쪽의 변경까지 보이는지는 트랜잭션의 격리 수준에 달렸다.
{{< /callout >}}

---

## 7. 스프링이 세션을 맡을 때

세션을 열고 확정하고 닫는 일은 무엇을 하든 같다. 스프링과 함께 쓰면 이 일이 업무 코드에서 빠진다.

```java
@Configuration
@ComponentScan
@MapperScan
class MyBatisConfig {
  @Bean
  SqlSessionFactory sessions(
      DataSource source)
      throws Exception {
    SqlSessionFactoryBean bean =
      new SqlSessionFactoryBean();
    bean.setDataSource(source);
    return bean.getObject();
  }
}
```

```java
@Service
class StockService {
  private final StockMapper stocks;

  StockService(StockMapper stocks) {
    this.stocks = stocks;
  }

  boolean take(String item, int n) {
    return stocks.take(item, n) == 1;
  }
}
```

`DataSource` 빈은 따로 있다고 본다. `@MapperScan`은 매퍼를 찾아 프록시를 빈으로 등록한다. 따로 정하지 않으면 설정 클래스가 있는 패키지와 그 아래에서 인터페이스를 찾고, **매퍼라는 표시가 없는 것도 매퍼로 등록한다.** 다른 인터페이스와 섞여 있으면 매퍼만 모은 패키지를 적거나, `annotationClass`로 표시가 붙은 것만 고른다.

6절에서는 매퍼가 세션보다 오래 살 수 없었다. 여기서는 매퍼 하나를 여러 스레드가 함께 쓴다. 주입된 매퍼는 세션 하나에 묶인 것이 아니라 `SqlSessionTemplate`에 묶여 있고, 이것이 부를 때마다 쓸 세션을 정한다.

| 부르는 자리 | 세션과 연결 | 확정 | 왜 |
|:----|:----|:----|:---|
| 트랜잭션 밖 | 매퍼의 메서드마다 세션을 열고 닫는다. 로컬 캐시도 그때마다 새것이다 | 매퍼를 부를 때마다 변경이 따로 확정된다 | 다음 호출과 묶여 있다는 것을 알 길이 없다 |
| 같은 `DataSource`로 연 스프링의 트랜잭션 안 | 같은 팩토리의 매퍼는 세션 하나를 끝까지 함께 쓴다 | 끝날 때 함께 확정하거나 함께 되돌린다 | 스프링이 연결과 세션을 스레드에 묶어 둔다 |

셋째 원리는 그대로고, 세션을 열고 닫고 확정하는 쪽이 스프링으로 바뀐 것이다. 그래서 `SqlSessionTemplate`의 `commit()`이나 `close()`를 직접 부르면 예외가 난다. 설정이 필요하면 6절의 설정 파일을 함께 건넬 수 있는데, 거기에 적은 `<environments>`는 쓰이지 않는다. 연결은 건넨 `DataSource`에서 얻고, 확정은 스프링의 트랜잭션이 정한다.

`SqlSessionTemplate`은 세션에 시킨 일에서 난 마이바티스의 예외를 스프링의 예외로 바꾼다. 데이터베이스가 알린 실패는 겹치는 키의 `DuplicateKeyException`처럼 `DataAccessException`의 하위 클래스가 된다. 결과가 둘 이상이라는 `TooManyResultsException`은 마이바티스가 알린 실패라서 `MyBatisSystemException`에 담겨 나온다. 이것도 `DataAccessException`의 하위 클래스다.

{{< callout type="info" >}}
같은 트랜잭션에서 매퍼와 `JdbcTemplate`이 같은 `DataSource`를 쓰면 연결도 함께 쓰므로, 함께 확정되거나 함께 되돌려진다. 그러나 `JdbcTemplate`으로 고친 것을 로컬 캐시는 모른다. 매퍼로 읽고 `JdbcTemplate`으로 고친 다음 같은 조회를 다시 하면 고치기 전의 객체가 나온다.
{{< /callout >}}

---

## 8. 조회 하나를 따라가기

스프링의 트랜잭션 밖에서 `search(new StockQuery(5, null, "remain"))`을 부른다. 남은 수량이 5 이하인 상품은 `cup`과 `pen` 둘이다.

| 때 | 하는 일 | 왜 |
|:--|:-------|:---|
| 부르기 | 프록시가 인터페이스와 메서드의 이름을 이어 문장을 찾는다 | 이름이 열쇠다 |
| 열기 | `SqlSessionTemplate`이 묶인 세션을 찾고, 없어서 새로 연다 | 트랜잭션 밖이다 |
| 짜기 | `items`가 없으므로 `max`의 조건만 넣고, `sort`를 보고 `remain, item`을 고른다 | 모양은 적어 둔 구절에서 고른다 |
| 실행 | 연결을 얻어 문장을 준비하고, `#{max}`의 자리인 `?`에 5를 넣어 보낸다 | 값은 자리로 간다. 연결은 SQL을 보낼 때 필요하다 |
| 옮기기 | 행마다 칼럼 셋을 차례대로 `Stock`의 생성자에 건넨다 | `Stock`에는 인자 없는 생성자가 없고, 차례로 맞추는 설정 그대로다 |
| 닫기 | 세션에 확정을 시키고 닫아 연결을 돌려준다 | 묶인 트랜잭션이 없어 이 메서드로 일이 끝난다 |
| 돌려주기 | `Stock` 둘이 든 목록을 건넨다 | 반환 타입이 `List`다 |

XML의 `id`를 `serach`로 잘못 적었다면 첫 칸에서 `BindingException`이 난다. 세션에 일을 시키기 전이라 스프링의 예외로 바뀌지 않는다. 칼럼의 이름을 잘못 적었다면 문장을 보낸 다음 데이터베이스가 알리고, 스프링의 예외로 바뀌어 나온다.

자바가 적은 것은 이름과 값뿐이고(첫째 원리), `"remain"`이라는 글자는 문장에 들어가지 않고 미리 적어 둔 구절을 골랐으며(둘째 원리), 연결은 세션이 SQL을 보낼 때 얻어 세션을 닫을 때 돌려주었다(셋째 원리).

## 핵심 정리

| 개념 | 핵심 | 왜 |
|:-----|:-----|:---|
| 매퍼 | 구현이 없는 인터페이스. 프록시가 이름으로 문장을 찾는다 | 문자열이 아니라 메서드로 부른다 |
| 매퍼 XML | 이름이 붙은 SQL을 모아 둔 곳 | 메서드에 맞는 문장이 없으면 부를 때 드러난다 |
| `#{}`와 `${}` | 앞은 값을 자리로 건네고, 뒤는 글자로 이어 붙인다 | 바깥에서 받은 글자는 문장에 이어 붙이지 않는다 |
| 행을 객체로 | 속성은 이름으로, 생성자는 설정이 없으면 차례로 맞춘다 | 차례가 어긋나면 조용히 뒤바뀔 수 있다 |
| `<resultMap>` | 칼럼과 속성을 직접 잇고, 여러 행을 객체 하나로 모은다 | `<id>`로 어느 행끼리 묶을지 가려낸다 |
| 동적 SQL | 조건에 따라 문장의 모양을 짠다 | 조건이 모두 빠지면 모든 행이 대상이 된다 |
| `SqlSession` | 연결과 로컬 캐시를 쥐고 SQL을 실행하는 객체 | 확정하지 않고 닫으면 변경을 되돌린다 |
| 스프링과 함께 | 세션을 열고 닫고 확정하는 일을 스프링이 맡는다 | 매퍼를 주입받아 부르기만 한다 |

{{< callout type="info" >}}
**용어 정리**
- **매퍼**: SQL을 부르는 메서드를 모은 인터페이스. 구현은 마이바티스가 만든다
- **네임스페이스**: 문장의 이름 앞에 붙어 매퍼끼리 이름이 겹치지 않게 하는 말
- **동적 SQL**: 받은 값에 따라 모양이 달라지는 SQL
- **OGNL**: `test`에 적는 표현식의 언어. 객체의 속성을 읽고 견준다
- **세션**: SQL을 이어서 실행하는 동안 연결과 읽어 둔 결과를 쥐는 객체
- **트랜잭션**: 함께 확정하거나 함께 되돌리는 범위
- **타입 처리기**: 자바의 값을 문장의 자리에 넣고, 칼럼을 자바의 값으로 읽는 부품
- **로컬 캐시**: 세션이 먼저 읽은 결과를 기억해 두는 곳
{{< /callout >}}
