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

