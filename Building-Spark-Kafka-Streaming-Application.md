`build.sbt`:

```scala
name := "drowsy-streaming"

version := "0.1"

scalaVersion := "2.11.12"

val sparkVersion = "2.1.0"
val kafkaVersion = "0.10.0.1"

libraryDependencies += "org.apache.spark" %% "spark-core" % sparkVersion % "provided"
libraryDependencies += "org.apache.spark" %% "spark-streaming" % sparkVersion % "provided"
libraryDependencies += "org.apache.spark" %% "spark-streaming-kafka-0-8" % sparkVersion % "provided"
libraryDependencies += "org.apache.kafka" % "kafka-clients" % kafkaVersion
```