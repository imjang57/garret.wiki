# Build Spark Application

directory structure:

```bash
<project home>
├── build.sbt
├── project
├── src
    ├── main
    │   └── scala
    └── test
        └── scala
```

`build.sbt`:

```scala
name := "drowsy-streaming"

version := "0.1"

scalaVersion := "2.11.12"

libraryDependencies += "org.apache.spark" %% "spark-core" % "2.1.0"
```

build:

```bash
$ sbt package
```

submit:

```bash
$ /path/to/spark/home/bin/spark-submit \
  --class <main-class> \
  --master spark://<master-host>:<master-port> \
  --executor-memory 1G \
  --driver-memory 1G \
  --total-executor-cores 4 \
  --conf <key>=<value> \
  <application-jar> \
  [application-arguments]
```

# References

- http://www.scala-sbt.org
- https://spark.apache.org/docs/latest/submitting-applications.html