Hive 에서는 `array`, `map`, `struct`, `union` 등의 복합 데이터 타입(Complex Data Type)을 지원한다.

Array 생성 :

```
select array(1, 2, 3, 4, 5)
```

Column 들로 Array 생성 :

```
select array(a, b, c, d)
from (
    select 1 as a, 2 as b, 3 as c, 4 as d, 5 as e
) as A
```

Map 생성 :

```
select map("a", 1, "b", 2, "c", 3, "d", 4)
```

Struct 생성 :

```
select named_struct(1, 2, 3)
select named_struct("a", 1, "b", 3)
```

`group by` clause 사용 시 값들을 모아서 Array 로 만들 수 있다. `collect_set` 과 `collect_list` 가 사용된다.

- `collect_set` 은 중복을 제거하여 Array 를 만들어 준다.
- `collect_list` 는 중복을 제거하지 않고 Array 를 만들어 준다.

`collect_set` 으로 중복 제거하여 값들을 모은 후 이어서 하나의 문자열로 생성 :

```
select
    a,
    collect_list(a) a_list,
    concat_ws('##', collect_set(cast(a as string))) as a_set_str
from (
    select 1 as a, 12 as b
    union all
    select 1 as a, 14 as b
    union all
    select 1 as a, 13 as b
    union all
    select 1 as a, 16 as b
    union all
    select 1 as a, 15 as b
    union all
    select 2 as a, 25 as b
    union all
    select 2 as a, 27 as b
    union all
    select 2 as a, 21 as b
    union all
    select 2 as a, 29 as b
) as TestTable
group by a
```

References :

- UDF : https://cwiki.apache.org/confluence/display/Hive/LanguageManual+UDF#LanguageManualUDF-Built-inAggregateFunctions(UDAF)
- Hive Data Types : https://cwiki.apache.org/confluence/display/Hive/LanguageManual+Types