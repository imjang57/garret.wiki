Hive Export to HDFS :

```
export table my_database.my_table  to 'hdfs://my_namenode:9000/tmp/exported/my_database.my_table'
```

Hive Export to HDFS using hive client :

```
hive -e "export table my_database.my_table  to 'hdfs://my_namenode:9000/tmp/exported/my_database.my_table';"
```

Hive Import :

```
import table my_database.my_table FROM '/tmp/exported/my_database.my_table';
```