Row Number 포함하여 조회 :

```
select
    ROW_NUMBER() over () as row_num,
    person.name, person.age
from (
    select 'jang' as name, 34 as age
    union all
    select 'jang' as name, 24 as age
    union all
    select 'kim' as name, 37 as age
    union all
    select 'choi' as name, 16 as age
    union all
    select 'jang' as name, 21 as age
    union all
    select 'choi' as name, 45 as age
    union all
    select 'kim' as name, 55 as age
    union all
    select 'kim' as name, 32 as age
    union all
    select 'jang' as name, 34 as age
    union all
    select 'choi' as name, 37 as age
    union all
    select 'lee' as name, 23 as age
) as person
```

name column 기준으로 나누어 Row Number 부여하여 조회 :

```
select
    ROW_NUMBER() over (partition by name) as row_num,
    person.name, person.age
from (
    select 'jang' as name, 34 as age
    union all
    select 'jang' as name, 24 as age
    union all
    select 'kim' as name, 37 as age
    union all
    select 'choi' as name, 16 as age
    union all
    select 'jang' as name, 21 as age
    union all
    select 'choi' as name, 45 as age
    union all
    select 'kim' as name, 55 as age
    union all
    select 'kim' as name, 32 as age
    union all
    select 'jang' as name, 34 as age
    union all
    select 'choi' as name, 37 as age
    union all
    select 'lee' as name, 23 as age
) as person
```

name column 기준으로 나누어 age 기준으로 정렬한 후 Row Number 부여하여 조회 :

```
select
    ROW_NUMBER() over (partition by name order by age) as row_num,
    person.name, person.age
from (
    select 'jang' as name, 34 as age
    union all
    select 'jang' as name, 24 as age
    union all
    select 'kim' as name, 37 as age
    union all
    select 'choi' as name, 16 as age
    union all
    select 'jang' as name, 21 as age
    union all
    select 'choi' as name, 45 as age
    union all
    select 'kim' as name, 55 as age
    union all
    select 'kim' as name, 32 as age
    union all
    select 'jang' as name, 34 as age
    union all
    select 'choi' as name, 37 as age
    union all
    select 'lee' as name, 23 as age
) as person
```

name column 기준으로 나누어 각 age 평균 값을 추가하여 조회 :

```
select
    avg(age) over (partition by name) as avg_age,
    person.name, person.age
from (
    select 'jang' as name, 34 as age
    union all
    select 'jang' as name, 24 as age
    union all
    select 'kim' as name, 37 as age
    union all
    select 'choi' as name, 16 as age
    union all
    select 'jang' as name, 21 as age
    union all
    select 'choi' as name, 45 as age
    union all
    select 'kim' as name, 55 as age
    union all
    select 'kim' as name, 32 as age
    union all
    select 'jang' as name, 34 as age
    union all
    select 'choi' as name, 37 as age
    union all
    select 'lee' as name, 23 as age
) as person
```

partion by 적용 후 partition 내에서 order 수행 시 같은 값이 있을 경우 Random 하게 ordering :

```
select
    *,
    row_number() over (partition by a order by b, rand()) as row_num
from (
    select 10 as a, 10 as b, 100 as c
    union all
    select 10 as a, 10 as b, 200 as c
    union all
    select 10 as a, 10 as b, 300 as c
    union all
    select 10 as a, 10 as b, 400 as c
    union all
    select 10 as a, 10 as b, 500 as c
) as TMP
```
