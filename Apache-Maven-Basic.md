# Apache Maven Basic

Apache Maven 은 프로젝트 관리도구(Project Management Tool)이다. 컴파일, 빌드, 패키징, 테스트, 리포트, 기타 작업들을 `phase` 로 나누어 자동화하여 프로젝트 관리에 대한 부담을 매우 줄여준다. POM (Project Object Model) 이라는 개념을 정의하여 프로젝트를 관리하며, POM 은 `pom.xml` 파일에 저장된다.

Apache Maven 의 철학은 Convention Over Configuration 이다. 관례를 따르면 편한 점은 관례를 알고 있다면 세세한 설정을 다시 할 필요가 없으므로 설정이 거의 없거나 매우 단순해 진다는 점이다. 하지만 관례를 모르면 사용이 불가능하다는 단점이 있지만 java build 는 몇가지 관례만 알면 간단하게 maven 으로 build 환경을 구성할 수 있다.

1. java 소스는 `${basedir}/src/main/java` 에 저장
2. xml 이나 property 등은 `${basedir}/src/main/resources` 에 저장
3. 테스트 코드는 `${basedir}/src/main/test` 에 저장
4. 빌드 결과물은 기본적으로 `jar` 로 생성

## Usage

Apache Maven 으로 프로젝트를 관리하기 위해 다음과 같은 `pom.xml` 파일이 프로젝트 루트 경로에 있어야 한다.

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
 
  <groupId>com.mycompany.app</groupId>
  <artifactId>my-app</artifactId>
  <version>1.0-SNAPSHOT</version>
  <packaging>jar</packaging>
 
  <name>Maven Quick Start Archetype</name>
  <url>http://maven.apache.org</url>
 
  <dependencies>
    <dependency>
      <groupId>junit</groupId>
      <artifactId>junit</artifactId>
      <version>4.8.2</version>
      <scope>test</scope>
    </dependency>
  </dependencies>
</project>
```

`pom.xml` 파일이 있는 경로에서 다음과 같이 Maven 을 실행하면 컴파일, 테스트, 빌드, 패키징 과정이 차례대로 실행되며 최종 결과물인 `jar` 파일이 생성된다.

```bash
$ mvn package
```

위 명령이 정상적으로 종료되면 생성된 `jar` 파일을 실행할 수 있다.

```bash
$ java -cp target/my-app-1.0-SNAPSHOT.jar com.mycompany.app.App
```

만약 아래와 같이 실행한다면 생성된 `jar` 파일이 Maven Local Repository 에 설치되어 다른 프로젝트에서 POM file 에 dependency 를 추가하여 라이브러리로 사용할 수 있다.

```bash
$ mvn install
```

## Maven Phases

Apache Maven 에는 `phase` 단위로 실행되어야 하는 작업이 정의되어 있다. Apache Maven 은 몇 개의 라이프사이클(Lifecycle) `phase` 들을 기본적으로 제공한다.

Maven default lifecycle phases :

- `validate` : validate the project is correct and all necessary information is available
- `compile` : compile the source code of the project
- `test` : test the compiled source code using a suitable unit testing framework. These tests should not require the code be packaged or deployed
- `package` : take the compiled code and package it in its distributable format, such as a JAR.
- `integration-test` : process and deploy the package if necessary into an environment where integration tests can be run
- `verify` : run any checks to verify the package is valid and meets quality criteria
- `install` : install the package into the local repository, for use as a dependency in other projects locally
- `deploy` : done in an integration or release environment, copies the final package to the remote repository for sharing with other developers and projects.

Two other Maven lifecycles :

- `clean` : cleans up artifacts created by prior builds
- `site` : generates site documentation for this project

`phase` 는 project type 에 따라서 내부적으로 적절한 `goal` 을 실행한다. `package` phase 의 경우 project type 이 JAR 인 경우 `jar:jar` 라는 `goal` 을 실행하고, project type 이 `WAR` 인 경우 `war:war` 라는 `goal` 을 실행한다.

## Maven Goals

Maven 에서 `goal` 은 실제 수행되는 작업의 단위이다. Maven 은 `phase` 를 사용하여 실행될 수도 있고 `goal` 을 사용하여 실행될 수도 있다.

아래와 같이 실행하면 순서대로 `clean` phase, `dependency:copy-dependencies` goal, `package` phase 를 실행한다.

```bash
$ mvn clean dependency:copy-dependencies package
```

내부적으로 `phase` 를 여러 `goal` 들의 모음이다. `jar` 를 패키징하는 경우 각 `phase` 들의 Lifecycle Bindings 는 다음과 같다.

- `clean` : `clean:clean`
- `process-resources` : `resources:resources`
- `compile` : `compiler:compile`
- `process-test-resources` : `resources:testResources`
- `test-compile` : `compiler:testCompile`
- `test` : `surefire:test`
- `package` : `jar:jar`
- `install` : `install:install`
- `deploy` : `deploy:deploy`

# References

- [Apache Maven](http://maven.apache.org)
- [Maven in 5 Minutes](http://maven.apache.org/guides/getting-started/maven-in-five-minutes.html)
- [Maven Getting Started Guide](http://maven.apache.org/guides/getting-started/index.html)
- [Introduction to the Build Lifecycle](http://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html)


