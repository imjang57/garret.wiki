현재 Date Time 정보 조회 :

```
select
    CURRENT_DATE(),
    YEAR(CURRENT_DATE()), MONTH(CURRENT_DATE()), DAY(CURRENT_DATE()),
    HOUR(CURRENT_DATE()), MINUTE(CURRENT_DATE()), SECOND(CURRENT_DATE());
```

Timestamp 와 Datetime 간 변환 :

```
select
    unix_timestamp('2018-08-30', 'yyyy-MM-dd’),
    from_unixtime(unix_timestamp("2018-07-23 23:01:53.567"))
    from_unixtime(unix_timestamp(current_date())),
    from_unixtime(unix_timestamp());
```

Datetime String 의 포맷을 지정하여 사용 :

```
select from_unixtime(unix_timestamp("2018-07-23T23:01:53.567", "yyyy-MM-dd'T'hh:mm:ss.SSS"))
```

두 날짜 간 차이를 계산 :

```
select DATEDIFF('2018-05-30', '2018-06-05'), DATEDIFF('2018-06-05', '2018-05-30')
```

Time Zone 을 변경하여 Timestamp 와 Datetime 간 변환 :

```
select from_utc_timestamp(unix_timestamp(), "KST"), to_utc_timestamp(unix_timestamp(), "KST")
```

Datetime 에서 Date 정보만 남겨서 조회 :

```
select TO_DATE('2000-01-01 10:20:30')
```

timestamp 값이 milliseconds 단위인 경우 :

```
select DATEDIFF(current_date(), from_unixtime(cast(time_millis/1000 as BIGINT)) from tb_listen_log
```

DateTime 날짜 더하기 :

```
SELECT DATE_ADD('2000-03-01', 5);
SELECT DATE_ADD(current_date, 5);
```

DateTime 날짜 빼기 :

```
SELECT DATE_SUB('2000-03-01', 5), DATE_SUB(current_date, 5);
```

현재 일시와 같은 시간을 같은 전날 Datetime 계산 :

```
select dtime, split(dtime, " ")[1] as time, concat(date_sub(dtime, 1), " ", split(dtime, " ")[1]) as prev_dtime
from (SELECT from_unixtime(unix_timestamp()) as dtime) as tb_dtime
```

요일 계산 :

```
select from_unixtime(unix_timestamp(current_date()),'u')
```

- Monday : 1
- Tuesday : 2
- Wednesday : 3
- Thursday : 4
- Friday : 5
- Saturday : 6
- Sunday : 7

References :

- https://cwiki.apache.org/confluence/display/Hive/LanguageManual+Types#LanguageManualTypes-date
- http://hadooptutorial.info/hive-date-functions/