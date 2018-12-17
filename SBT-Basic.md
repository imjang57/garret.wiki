# SBT : Scala Build Tool

Links :

* Home : https://www.scala-sbt.org/index.html
* Documentation : https://www.scala-sbt.org/1.x/docs/index.html

Brief :

* Build Definition file : `${PROJECT_ROOT}/build.sbt`
* SBT Properties file : `${PROJECT_ROOT}/build.properties

Read [Build Definition](https://www.scala-sbt.org/1.x/docs/Basic-Def.html) for more details.

## SBT searches source files in

* Sources in the base directory
* Sources in `src/main/scala` or `src/main/java`
* Tests in `src/test/scala` or `src/test/java`
* Data files in `src/main/resources` or `src/test/resources`
* jars in `lib`

Read [Directory Structure](https://www.scala-sbt.org/1.x/docs/Directories.html) for more details.

## Running SBT

Run SBT in Interactive Mode :

* Run Interactive Mode : `sbt`
* Exit Interactive Mode : `Ctrl + D` for Unix or `Ctrl + Z` for Windows

Run SBT in Batch Mode :

* Run clean task and compile task in Batch Mode : `sbt clean compile`

Common Comamnds for SBT Tasks :

* `clean` : Deletes all generated files (in the target directory).
* `compile` : Compiles the main sources (in src/main/scala and src/main/java directories).
* `test` : Compiles and runs all tests.
* `console` : Starts the Scala interpreter with a classpath including the compiled sources and all dependencies. To return to sbt, type `:quit`, `Ctrl+D` (Unix), or `Ctrl+Z` (Windows).
* `run <arguments>` : Runs the main class for the project in the same virtual machine as sbt.
* `package` : Creates a jar file containing the files in `src/main/resources` and the classes compiled from `src/main/scala` and `src/main/java`.

Useful commands :

* `help` : Displays this help message or prints detailed help on requested commands (run 'help <command>').
* `projects` : Lists the names of available projects or temporarily adds/removes extra builds to the session.
* `project` : Displays the current project or changes to the provided `project`.
* `tasks` : Lists the tasks defined for the current project.
* `reload` : Reloads the build definition (`build.sbt`, `project/*.scala`, `project/*.sbt` files). Needed if you change the build definition.
* `!` : Show history command help.
* `!!` : Execute the previous command again.
* `!:` : Show all previous commands.
* `!:n` : Show the last n commands.
* `!n` : Execute the command with index n, as shown by the !: command.
* `!-n` : Execute the nth command before this one.
* `!string` : Execute the most recent command starting with 'string'.
* `!?string` : Execute the most recent command containing 'string'.

Read [Running](https://www.scala-sbt.org/1.x/docs/Running.html) for more details.

## SBT Example :

```scala
name := "flo-rcmmd-2a"

version := "0.1"

scalaVersion := "2.11.8"

//libraryDependencies += groupID % artifactID % revision
libraryDependencies ++= Seq(
  "org.apache.logging.log4j" %% "log4j-core" % "2.11.0" % Provided,
  "org.apache.logging.log4j" %% "log4j-api" % "2.11.0" % Provided,
  "org.apache.logging.log4j" %% "log4j" % "1.2.14" % Provided,
  "com.google.guava" %% "guava" % "27.0.1-jre" % Compile,
  "org.scalatest" %% "scalatest_2.11" % "3.0.5" % Test,
  "org.apache.derby" %% "derby" % "10.4.1.3" % Test
)

//resolvers += Resolver.mavenLocal
resolvers += "Sonatype OSS Snapshots" at "https://oss.sonatype.org/content/repositories/snapshots"
resolvers += "Local Maven Repository" at "file://"+Path.userHome.absolutePath+"/.m2/repository"
```

`build.properties` :

```
sbt.version=1.2.7
```

## ETC

* [Resolvers](https://www.scala-sbt.org/1.x/docs/Resolvers.html)
* [Publishing](https://www.scala-sbt.org/1.x/docs/Publishing.html)