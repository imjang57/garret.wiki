syntax :

```
CREATE [TEMPORARY] [EXTERNAL] TABLE [IF NOT EXISTS] [db_name.]table_name
[(col_name data_type [COMMENT col_comment], ...)]
[COMMENT table_comment]
[ROW FORMAT row_format]
[STORED AS file_format];
```

Basic Example :

```hive
CREATE TABLE IF NOT EXISTS mydb.employee (
    eid int,
    name String,
    salary String,
    destination String
)
COMMENT 'Employee details'
PARTITIONED BY (destination String)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY '\t'
LINES TERMINATED BY '\n'
STORED AS TEXTFILE;
LOCATION '/user/myhome/mytables/employee';
```