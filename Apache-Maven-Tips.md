# Apache Maven Tips

Apache Maven 사용에 도움이 되는 정보들의 모음이다.

## Apache Maven 에서 제공하는 Dependency Scope

- `compile` : 기본값(Default)이다. 컴파일, 테스트, 실행 등을 위해 필요한 의존성에 대해서 compile 로 Dependency Scope 지정한다.
- `provided` : JDK 또는 Container(Tomcat 등)가 해당 라이브러리를 제공할 때 지정되는 Scope. 웹 애플리케이션의 경우 JSP 와 Servlet API 등은 이 Scope 로 의존성 추가한다.
- `runtime` : 실행과 테스트 시에는 필요할 때 설정한다. 일반적으로 JDBC 드라이버가 이 Scope 로 지정된다.
- `test` : 테스트를 위해 필요한 의존성은 이 Scope 로 지정하여 사용한다. easymock, junit 등이 있다.
- `system` : `provided` Scope 와 비슷하지만, 사용자가 jar 파일의 위치를 지정한다. `<systemPath></systemPath>` 를 이용하여 jar 파일의 위치를 지정해야 한다.

## Version Requirement

의존성 정보에서 버전 정보를 범위로 지정할 수 있다.

```xml
<dependency> 
    <groupId>com.google.code.gson</groupId> 
    <artifactId>gson</artifactId> 
    <version>[2.8,]</version> 
    <scope>compile</scope>
</dependency>
```

`(` 는 exclusive, `[` 는 inclusive 를 의미한다. 위와 같이 `[2.8,]` 로 버전 정보를 추가하면 2.8 버전 이상이어야 한다는 것을 의미한다. 아래는 [Apache Maven POM Reference 문서](http://maven.apache.org/pom.html#Dependency_Version_Requirement_Specification)의 설명이다.

- `1.0` : "Soft" requirement on 1.0 (just a recommendation, if it matches all other ranges for the dependency)
- `[1.0]` : "Hard" requirement on 1.0
- `(,1.0]` : x <= 1.0
- `[1.2,1.3]` : 1.2 <= x <= 1.3
- `[1.0,2.0)` : 1.0 <= x < 2.0
- `[1.5,)` : x >= 1.5
- `(,1.0],[1.2,)` : x <= 1.0 or x >= 1.2; multiple sets are comma-separated
- `(,1.1),(1.1,)` : this excludes 1.1 (for example if it is known not to work in combination with this library)

## Transitive Dependency

Apache Maven 에서는 Transitive Dependency 라는 개념을 사용한다. 이를 통하여 Dependency Tree 를 생성하고 의존성을 관리한다.

A 라는 모듈이 B 를 참조하고, B 라는 모듈이 C 를 참조하면, A 는 C 를 Transitive Dependency 로 인식한다. 직접적인 Dependency 는 없지만 간접적으로 Dependency 를 갖는 모듈들이다. C 가 또 다른 모듈들에 Dependency 를 가지면 A 는 그 모듈들도 Transitive Dependency 로 인식한다.

Apache Maven 은 Transitive Dependency 로 인해 특정 모듈(groupId, artifactId 가 같은 모듈)에 대한 의존성이 겹치면 그 중 가장 최신 버전을 사용한다.

직접 모듈 간의 Dependency 충돌을 수정하려면 `pom.xml` 파일에 `exclusions` element 를 사용한다.

```xml
<dependencies>
    <dependency>
        <groupId>org.apache.maven</groupId>
        <artifactId>maven-embedder</artifactId>
        <version>2.0</version>
        <exclusions>
            <exclusion>
                <groupId>org.apache.maven</groupId>
                <artifactId>maven-core</artifactId>
            </exclusion>
        </exclusions>
    </dependency>
    ...
</dependencies>
```

Apache Maven 의 플러그인 중 dependency 플러그인을 사용하면 다음과 같이 실행하여 의존성 트리(Dependency Tree)를 확인할 수 있다.

```
$ `mvn dependency:tree`
```

이를 통해 중복되는 모듈들을 찾고 필요 없거나 API 가 맞지 않는 모듈을 `exclusions` 를 사용하여 제외시킬 수 있다.

의존성 충돌을 해결하는 또 다른 방법은 `pom.xml` 파일에 직접 의존성을 명시하는 것이다. `pom.xml` 에 버전 정보를 직접 명시하면 해당 버전이 의존성 트리에서 가장 높은 우선순위를 갖게 된다.


## Resource filtering

[Apache Maven Resources Plugin](http://maven.apache.org/plugins/maven-resources-plugin) 사용하면 리소스의 특정 파일을 jar 에 포함시키고, 설정 파일 등은 필요한 파일들은 외부에 복하할 수 있다.

Assembly jar 가 생성되는 위치를 `${project.build.directory}/${assembly.dir}` 라고 하면, 아래와 같이 플러그인을 사용하면 jar 가 생성된 위치에 `src/main/resources/script` 내부의 파일들은 jar 에 포함되지 않고 jar 와 같은 위치에 복사되고, `src/main/resources` 에 있는 나머지 파일들이 `${project.build.directory}/${assembly.dir}/conf` 에 복사된다.

```xml
<build>
    <plugins>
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
                    <id>copy scripts</id>
                    <!-- here the phase you need -->
                    <phase>package</phase>
                    <goals>
                        <goal>copy-resources</goal>
                    </goals>
                    <configuration>
                        <outputDirectory>${project.build.directory}/${assembly.dir}</outputDirectory>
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
                        <outputDirectory>${project.build.directory}/${assembly.dir}/conf</outputDirectory>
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
```


## References

- [Apache Maven POM Reference](http://maven.apache.org/pom.html)