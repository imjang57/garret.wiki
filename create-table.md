Create Table Syntax :

```
CREATE [TEMPORARY] [EXTERNAL] TABLE [IF NOT EXISTS] [db_name.]table_name
[(col_name data_type [COMMENT col_comment], ...)]
[COMMENT table_comment]
[ROW FORMAT row_format]
[STORED AS file_format];
```

Example :

```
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

----------------------------------------------------

Load Data Syntax :

```
LOAD DATA [LOCAL] INPATH 'filepath' [OVERWRITE] INTO TABLE [db_name.]tablename 
[PARTITION (partcol1=val1, partcol2=val2 ...)];
```

Example :

```
LOAD DATA LOCAL INPATH '/home/user/sample.txt'
OVERWRITE INTO TABLE mydb.employee;
```

----------------------------------------------------

Create Table using external csv file example :

```
CREATE EXTERNAL TABLE IF NOT EXISTS mydb.employee (
    eid int,
    name String,
    salary String,
    destination String
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n'
STORED AS TEXTFILE
LOCATION '/user/myhome/mytables/employee'
TBLPROPERTIES ("skip.header.line.count"="1");
```