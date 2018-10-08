# partitioned table 생성

Syntax :

```
create [external] table [if not exists] [database_name.]table_name
[(column_name data_type [ COMMENT column_comment], ...)]
[PARTITIONED BY (column_name data_type [COMMENT column_comment], ...)];
```

Example :

```
create table product (
    id string,
    name string,
    type string,
    status string,
    manufacturer string,
    create_dtime string
)
partitioned by (country string);
```

Directory structure :

```
/usr/hive/warehouse/test.db/product/country={COUNTRY_CODE}
```

Example :

```
create table product (
    id string,
    name string,
    type string,
    status string,
    manufacturer string,
    create_dtime string
)
partitioned by (country string, yyyy string);
```

Directory Structure :

```
/usr/hive/warehouse/test.db/product/country={COUNTRY_CODE}/yyyy={yyyy}
```

# partition 정보 조회

```
show partitions product;
describe product;
```

# partition 추가

```
alter table product add if not exists partition(country string, yyyy string, mm string) location /tmp/test/KR/2018/09
```

# partition 삭제

```
alter table product drop if exists partition(country="KR", yyyy="2018", mm="09")
```
