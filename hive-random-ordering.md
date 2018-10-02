Hive 에서 SQL Select 시 같은 값이 있을 경우 Random Ordering :

```
select
    *
from (
    select 10 as a, 10 as b, 100 as c
    union all
    select 10 as a, 10 as b, 200 as c
    union all
    select 10 as a, 10 as b, 300 as c
    union all
    select 10 as a, 20 as b, 400 as c
    union all
    select 10 as a, 20 as b, 500 as c
) as TMP
order by
    a, b, rand()
```