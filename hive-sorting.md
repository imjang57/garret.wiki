# Sorting in Hive

* `ORDER BY (ASC|DESC)`: RDMBS 의 `ORDER BY` 와 비슷하다.
* `SORT BY (ASC|DESC)`: `SORT BY` 문은 전역으로 정렬을 수행하지 않고, 각 Reducer 에서 내부적으로 정렬한다.
* `DISTRIBUTE BY`: 특정 Column 을 기준으로 동일한 값을 갖는 Row 들을 동일한 Reducer 로 파티션 된다. `SORT BY` 사용 시 `DISTRIBUTE BY` 를 같이 사용해야 전체 데이터가 정렬된다. 분배하기 위해 사용된 컬럼은 `SELECT` 뒤에 Column Name 이 나타나야 한다.
* `CLUSTER BY`: 특정 Column 에 대해 `DISTRIBUTE BY` 와 `SORT BY` 명령을 동시에 수행한다. `CLUSTER BY` 문은 아직 `ASC` 또는 `DESC` 를 지원하지 않는다. 전역으로 정렬되는 `ORDER BY` 와 비교해, `CLUSTER BY` 명령은 각 분배된 그룹에서 정렬이 이루어진다. 전체 데이터에 대한 정렬을 실행할 때 사용할 수 있는 모든 Reducer 를 작동시키려면, `CLUSTER BY` 를 먼저 사용하고 뒤에 `ORDER BY` 를 사용한다. 

`SORT BY` 사용 시 2 개의 Reducer 를 사용하면 Reducer 마다 정렬(sorting)하기 때문에 정렬 결과가 다르다.

```hive
SET mapred.reduce.tasks = 2;
SELECT name FROM employee SORT BY NAME DESC;
```

`SORT BY` 사용 시 Reducer 한 개만 사용하면 `ORDER BY` 와 동일한 효과를 제공한다.

```hive
SET mapred.reduce.tasks = 1;
SELECT name FROM employee SORT BY NAME DESC;
```

`DISTRIBUTE BY` 사용 시 `SELECT` 뒤에 기준이 되는 Column Name 이 없으면 에러가 발생한다.

```
hive> SELECT name FROM employee_hr DISTRIBUTE BY employee_id; 

Error: Error while compiling statement: FAILED: SemanticException [Error 10004]: Line 1:44 Invalid table alias or column reference 'employee_id': (possible column names are: name) (state=42000,code=10004)

hive> SELECT name, employee_id FROM employee_hr DISTRIBUTE BY employee_id; 
```

`SORT BY` with `DISTRIBUTE BY`:

hive> SELECT name, employee_id FROM employee_hr DISTRIBUTE BY employee_id SORT BY name; 

`CLUSTER BY` 사용 예:

```
hive> SELECT name, employee_id FROM employee_hr CLUSTER BY name;  
```
