Lateral view with `explode` example :

```
select tmp_lateral_view.number as num
from (select "1,2,3,4,5,6,7,8,9,10" as list) as tmp
lateral view explode(split(tmp.list, ",")) tmp_lateral_view as number
```

Another example :

```
select 
  name,
  object,
  objects
from (
  select 'kim' as name, 'camera,noodle,meat' as objects
  UNION ALL
  select 'jang' as name, 'meat,notebook' as objects
) as log 
LATERAL VIEW explode(split(objects, ",")) tmpLateralViewTable AS object
```

----------------------------

`posexplode` udtf 는 `ROWNUM` 을 알 수 있다.

`lateral view` with `posexplode` example :

```
select 
  name,
  idx,
  object,
  objects
from (
  select 'kim' as name, 'camera,noodle,meat' as objects
  UNION ALL
  select 'jang' as name, 'meat,notebook' as objects
) as log 
LATERAL VIEW posexplode(split(objects, ",")) tmpLateralViewTable AS idx, object
```

----------------------------

Multiple `lateral view` example :

```
select 
  name,
  object
from (
  select 'kim,lee' as names, 'camera,noodle,meat' as objects
  UNION ALL
  select 'jang,park,choi' as names, 'meat,notebook' as objects
) as log 
LATERAL VIEW explode(split(objects, ",")) tmpLateralViewObjects AS object
LATERAL VIEW explode(split(names, ",")) tmpLateralViewNames as name
```

----------------------------

`lateral view` with with `null` :

```
select 
  name,
  object
from (
  select 'kim' as name, 'camera,noodle,meat' as objects
  UNION ALL
  select 'jang' as name, null as objects
) as log 
LATERAL VIEW explode(split(objects, ",")) tmpLateralViewObjects AS object
```

Above does not generate rows including `jang`. But below `OUTER LATERAL VIEW` generate rows including column `jang` and `null`  :

```
select 
  name,
  object
from (
  select 'kim' as name, 'camera,noodle,meat' as objects
  UNION ALL
  select 'jang' as name, '' as objects
) as log 
LATERAL VIEW OUTER explode(split(objects, ",")) tmpLateralViewObjects AS object
```

References :

* https://cwiki.apache.org/confluence/display/Hive/LanguageManual+LateralView
