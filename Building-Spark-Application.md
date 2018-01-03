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

`org.imjang57.spark.Application.scala`:

```scala
package org.imjang57.spark

import org.apache.spark.{SparkConf, SparkContext}

object Application {
  def main(args: Array[String]): Unit = {
    val conf = new SparkConf().setAppName("drowsy streaming").setMaster("local[1]")
    val sc = new SparkContext(conf)

    val rdd = sc.parallelize(1 to 100)
    val cnt = rdd.count()

    println("Result : " + cnt)

    sc.stop()
  }
}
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

run example code:

```bash
$ bin/spark-submit --class org.imjang57.spark.Application --master "local[1]" example_2.11-0.1.jar
```

# References

- http://www.scala-sbt.org
- https://spark.apache.org/docs/latest/submitting-applications.html