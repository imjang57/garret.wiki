Hive 0.14 introduces support for temporary tables.

A temporary table is a convenient way for an application to automatically manage intermediate data generated during a complex query. Rather than manually deleting tables needed only as temporary data in a complex query, Hive automatically deletes all temporary tables at the end of the Hive session in which they are created.
The data in these tables is stored in the user's scratch directory rather than in the Hive warehouse directory. The scratch directory effectively acts as the user data sandbox, located by default in `/tmp/hive-<username>`.

Hive users create temporary tables using the TEMPORARY keyword :

```
CREATE TEMPORARY TABLE tmp1(c1 string);
CREATE TEMPORARY TABLE tmp2 AS..
CREATE TEMPORARY TABLE tmp3 LIKE..
```

Multiple Hive users can create multiple Hive temporary tables with the same name because each table resides in a separate session.

Temporary tables support most table options, but not all. The following features are not supported:

- Partition columns
- Indexes

A temporary table with the same name as a permanent table will cause all references to that table name to resolve to the temporary table. The user cannot access the permanent table during that session without dropping or renaming the temporary table.

Summary :

- Temporary Table 은 서버의 연결이 끊어질 때 (Session 이 삭제될 때) 자동으로 사라진다.
- Temporary Table 은 테이블을 생성한 클라이언트(Session 이 유지되는 클라이언트)만 사용이 가능하다.
- 다른 클라이언트(다른 Session 이 생성된 클라이언트)는 동일한 이름을 가지고 있는 Temporary Table 을 생성할 수 있고, 각자 자기가 생성한 Temporary Table 만 볼 수 있기 때문에 충돌이 발생하지 않는다.
- Temporary Table 은 기존의 Persistent Table 의 이름과 같아도 된다. Temporary Table 이 존재하는 동안 Persistent Table 은 숨겨지게 된다. 서버의 연결이 끊어지거나 DROP TEMPORARY TABLE을 통해서 Temporary Table 을 삭제하면 다시 Persistent Table 이 나타나게 된다.
- 동일한 이름의 두 개의 Temporary Table 을 만들 수 없다
- Connection Pool 이나 Persistent Connection 을 사용한다면 애플리케이션이 종료해도 Session 이 유지되므로 Temporary Table 이 삭제되지 않고 있을 수 있다. (Zeppelin 에서 Hive Interpreter 사용하는 경우 주의)
