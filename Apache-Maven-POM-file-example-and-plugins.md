# Apache Maven POM file example and plugins

POM 은 Project Object Model 을 의미한다. Apache Maven 에서 Java Project 를 관리하기 위해 프로젝트 정보, 의존성 정보, Maven 플러그인 정보, 기타 속성 값 등의 정보들을 모두 `pom.xml` 파일에 저장한다. `pom.xml` 파일은 Project Root 에 위치해야 한다.

## POM file

- POM Reference : http://maven.apache.org/pom.html

`pom.xml` :

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">

  <modelVersion>4.0.0</modelVersion>

  <artifactId>mywonderfulapp</artifactId>
  <groupId>com.imjang57</groupId>
  <version>0.0.1</version>
  <name>${project.artifactId}</name>
  <description>My wonderful app</description>

  <properties>
    <mainClassName>com.imjang57.application.App</mainClassName>
    <encoding>UTF-8</encoding>
    <junit.version>4.12</junit.version>
    <output.dir>output</output.dir>
    <conf.dir>config</conf.dir>
    <lib.dir>lib</lib.dir>
    <bin.dir>bin</bin.dir>
    <assembly.dir>assembly</assembly.dir>
  </properties>

  <dependencies>
    <dependency>
      <groupId>junit</groupId>
      <artifactId>junit</artifactId>
      <version>${junit.version}</version>
      <scope>test</scope>
    </dependency>
  </dependencies>

  <build>
    <sourceDirectory>src/main/java</sourceDirectory>
    <testSourceDirectory>src/test/java</testSourceDirectory>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-jar-plugin</artifactId>
        <version>3.0.2</version>
        <configuration>
          <!-- directory where jar files will be copied -->
          <outputDirectory>${project.build.directory}/${output.dir}</outputDirectory>
          <archive>
            <manifest>
              <!-- class which has public static void main() -->
              <mainClass>${mainClassName}</mainClass>
              <!-- add classpath to jar file's META-INF/MANIFEST.MF --> 
              <addClasspath>true</addClasspath>
              <!-- prefix for added classpath
                    ex) log4j-1.2.16.jar will be added as lib/log4j-1.2.16.jar -->
              <classpathPrefix>${lib.dir}/</classpathPrefix>
            </manifest>
          </archive>
        </configuration>
      </plugin>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-dependency-plugin</artifactId>
        <version>3.0.2</version>
        <executions>
          <execution>
            <id>copy</id>
            <phase>package</phase>
            <goals>
              <goal>copy-dependencies</goal>
            </goals>
            <configuration>
              <outputDirectory>${project.build.directory}/${output.dir}/${lib.dir}</outputDirectory>
            </configuration>
          </execution>
        </executions>
      </plugin>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-assembly-plugin</artifactId>
        <version>3.1.0</version>
        <configuration>
          <outputDirectory>${project.build.directory}/${output.dir}/${assembly.dir}</outputDirectory>
          <descriptorRefs>
            <descriptorRef>jar-with-dependencies</descriptorRef>
          </descriptorRefs>
          <archive>
            <manifest>
                <addClasspath>true</addClasspath>
                <mainClass>${mainClassName}</mainClass>
            </manifest>
          </archive>
        </configuration>
        <executions>
          <execution>
            <id>make-assembly</id> <!-- this is used for inheritance merges -->
            <phase>package</phase> <!-- bind to the packaging phase -->
            <goals>
              <goal>single</goal>
            </goals>
          </execution>
        </executions>
      </plugin>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>3.7.0</version>
        <configuration>
          <source>1.8</source>
          <target>1.8</target>
          <verbose>true</verbose>
        </configuration>
      </plugin>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-resources-plugin</artifactId>
        <version>3.0.2</version>
        <configuration>
          <encoding>UTF-8</encoding>
          <resources>
            <resource>
              <directory>src/main/resources</directory>
              <!--<filtering>true</filtering>-->
              <excludes>
                <exclude>script/*</exclude>
              </excludes>
            </resource>
          </resources>
        </configuration>
        <executions>
          <execution>
            <id>copy-resources</id>
            <!-- here the phase you need -->
            <phase>package</phase>
            <goals>
              <goal>copy scripts</goal>
            </goals>
            <configuration>
              <outputDirectory>${project.build.directory}/${output.dir}/${bin.dir}</outputDirectory>
              <resources>
                <resource>
                  <directory>src/main/resources/script</directory>
                </resource>
              </resources>
            </configuration>
          </execution>
          <execution>
            <id>copy configuration files</id>
            <!-- here the phase you need -->
            <phase>package</phase>
            <goals>
              <goal>copy-resources</goal>
            </goals>
            <configuration>
              <outputDirectory>${project.build.directory}/${output.dir}/${conf.dir}/</outputDirectory>
              <resources>
                <resource>
                  <directory>src/main/resources</directory>
                </resource>
              </resources>
            </configuration>
          </execution>
        </executions>
      </plugin>
    </plugins>
  </build>
</project>
```

## Apache Maven Plugins

- `maven-jar-plugin` : http://maven.apache.org/plugins/maven-jar-plugin
- `maven-dependency-plugin` : http://maven.apache.org/plugins/maven-dependency-plugin
- `maven-assembly-plugin` : http://maven.apache.org/plugins/maven-assembly-plugin
- `maven-compiler-plugin` : http://maven.apache.org/plugins/maven-compiler-plugin
- `maven-javadoc-plugin` : https://maven.apache.org/plugins/maven-javadoc-plugin
- `maven-resources-plugin` : http://maven.apache.org/plugins/maven-resources-plugin

참고로, `maven-dependency-plugin` 을 사용할 경우 `mvn dependency:tree` 명령을 실행하여 프로젝트의 종속성을 확인할 수 있다. 이를 통해 중복되는 종속성을 exclude 처리할 수 있다.

## JavaDoc plugin

Plugin Configuration :

```xml
<build>
  <plugins>
    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-javadoc-plugin</artifactId>
      <version>2.9.1</version>
      <configuration>
        <outputDirectory>${project.build.directory}/apidocs</outputDirectory>
        <show>private</show>
        <nohelp>true</nohelp>
        <excludePackageNames>com.mycompany.myapp.package1.*:com.mycompany.myapp.package2:*.util.*</excludePackageNames>
      </configuration>
    </plugin>
  </plugins>
</build>
```

Plugin execute command :

- `mvn javadoc:javadoc`
- `mvn javadoc:jar`
- `mvn javadoc:aggregate`
- `mvn javadoc:aggregate-jar`
- `mvn javadoc:test-javadoc`
- `mvn javadoc:test-jar`
- `mvn javadoc:test-aggregate`
- `mvn javadoc:test-aggregate-jar`

# References

- [POM Reference](http://maven.apache.org/pom.html)
- [Maven Plugins](http://maven.apache.org/plugins)
