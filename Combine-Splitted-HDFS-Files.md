Using Spark :

```scala
sc.textFile("hdfs://<namenode>/<path-to-input-directory>/part*)
    .coalesce(1)
    .saveAsTextFile("hdfs://<namenode>/<path-to-output-directory>")
```


Hadoop MapReduce :

```
$ hadoop jar /usr/hdp/2.5.3.0-37/hadoop-mapreduce/hadoop-streaming-2.7.3.2.5.3.0-37.jar \
                    -Dmapred.reduce.tasks=1 \
                    -input "<path-to-input-directory>" \
                    -output "<path-to-output-directory>" \
                    -mapper cat \
                    -reducer cat
```

```
$ hdfs dfs -ls "<path-to-output-directory>"
Found 2 items 
-rw-r--r--   3 hdfs hdfs          0 2017-10-09 16:00 /user/yashu/folder1/_SUCCESS 
-rw-r--r--   3 hdfs hdfs        174 2017-10-09 16:00 /user/yashu/folder1/part-00000
```