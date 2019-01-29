Spark Submit jar :

```
spark-submit \
--master yarn \
--deploy-mode cluster \
--name MySparkApp \
--conf spark.serializer=org.apache.spark.serializer.KryoSerializer \
--conf hive.metastore.uris=jdbc:hive2://master:10000/default \
--conf spark.driver.extraJavaOptions='-XX:MaxPermSize=1024m -XX:PermSize=256m' \
--conf spark.ui.port=0 \
--class com.imjang.AppMain \
my-app-all-1.0-SNAPSHOT.jar \
argument01 \
argument02
```

Spark Submit SQL :

```
spark-sql \
--master yarn \
--deploy-mode cluster \
--name MySparkSqlApp \
--conf spark.executor.cores=1 \
--conf spark.yarn.maxAppAttempts=1 \
-f s3://my-bucket/artifacts/my-query.sql \
--hivevar YYYYMMDD=20180506
--hiveconf hive.metastore.uris=thrift://master:9083
```

Query file (`s3://my-bucket/artifacts/my-query.sql`) :

```
SELECT * FROM my_log_table WHERE yyyymmdd=${hivevar:YYYYMMDD}
```
