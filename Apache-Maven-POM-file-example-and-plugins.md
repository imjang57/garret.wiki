# Apache Maven POM file example and plugins

- POM : Project Object Model
- http://maven.apache.org/pom.html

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
    <java.version>1.8</java.version>
    <maven.compiler.source>$java.version</maven.compiler.source>
    <maven.compiler.target>$java.version</maven.compiler.target>
    <encoding>UTF-8</encoding>
    <junit.version>4.12</junit.version>
    <lib.dir>lib</lib.dir>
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
          <fileName>${jar.name}</fileName>
          <!-- directory where jar files will be copied -->
          <outputDirectory>${project.build.directory}</outputDirectory>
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
              <outputDirectory>${project.build.directory}/${lib.dir}</outputDirectory>
            </configuration>
          </execution>
        </executions>
      </plugin>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-assembly-plugin</artifactId>
        <version>3.1.0</version>
        <configuration>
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
    </plugins>
  </build>
</project>
```