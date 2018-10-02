Rank function 을 사용해서 row 들의 순위를 계산하고, 순위를 조회 조건으로 사용할 수 있다.

전체 Row 들의 Rank 를 계산하여 컬럼 추가 :

```
select
    country_id,
    product_id,
    count,
    rank() over (order by count) as count_rank
from
    mydb.product
```

country_id 별로 구분하여 Row 들의 Rank 를 계산하여 컬럼 추가 :

```
select
    country_id,
    product_id,
    count,
    rank() over (partition by country_id order by count) as rank_in_country
from
    mydb.product
```

위의 결과를 바탕으로 country_id 별 상위 10개 product 데이터만 조회 :

```
select
    *
from (
    select
        country_id,
        product_id,
        count,
        rank() over (partition by country_id order by count) as rank_in_country
    from
        mydb.product
    ) as ranked_table
where
    cast(ranked_table.rank_in_country as bigint) <= 10
```
