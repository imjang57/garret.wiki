jar 파일 확인 (Hadoop Version 에 따라 다른 파일명을 사용) :

```
ls /usr/hdp/2.6.1.0-129/hadoop-mapreduce/hadoop-streaming-2.7.3.2.6.1.0-129.jar
```

Hadoop MapReduce 로 HDFS 의 파일들을 합치기 위한 명령 :

```
hadoop jar /usr/hdp/2.6.1.0-129/hadoop-mapreduce/hadoop-streaming-2.7.3.2.6.1.0-129.jar \
                   -Dmapred.reduce.tasks=1 \
                   -input "/user/p002127/like_logs" \
                   -output "/user/p002127/like_logs_one" \
                   -mapper cat \
                   -reducer cat
```
