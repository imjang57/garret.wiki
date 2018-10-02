Random BIGINT data 조회 :

```
select cast(rand() * 100000 as bigint)
select cast(rand() * 100 as bigint)
select cast(rand() * 21 as bigint)
```

`rand()` function  은 `0` 과 `1` 사이의 임의의 수를 생성한다.

`cast(rand() * 100 as bigint)` 와 같이 사용하면 `0` 과 `20` 까지의 수 중 임의의 수를 생성한다.