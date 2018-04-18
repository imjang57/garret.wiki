# 2 Ways to run Java program packaged into jar archive

보통 자바 프로그램을 만들고 패키징할 때 Apache Maven 으로 jar 또는 assembly jar 를 만들고, 설정 파일을 복사하고, 실행 스크립트를 생성한다.

`MyApp-assembly.jar` 라는 자바 프로그램을 만들었고, Main Class 이름이 `org.mytest.App`  이라고 해보자. 이 프로그램을 실행하려면 2가지 방법이 있다.

1. `java -jar MyApp-assembly.jar`
2. `java -classpath MyApp-assembly.jar org.mytest.App` 또는 `java -cp MyApp-assembly.jar org.mytest.App`

1번 방법은 jar 파일에 `Manifest.mf` 파일을 만들고 여기에 1개의 Main Class 를 지정해주었을 때 사용가능한 방법이다. 2번은 Main Class 이름을 직접 지정해주어야 해서 불편하지만 여러 Main Class 중 원하는 Class 를 실행할 수 있다.

단순히 프로그램 실행만 필용하다면 두 방법 모두 문제가 없다. 하지만 별도의 설정 파일을 사용하게 될 경우 문제가 발생한다. 설정 파일을 Classpath 에 추가해주어야 하는데, `-jar` 옵션은 `-classpath` 옵션과 동시에 사용할 수 없다. `java -jar` 를 사용할 때 외부의 리소스를 Classpath 에 추가하려면 그 위치가 jar 파일 내 `Manifest.mf` 파일에 등록되어 있어야 한다. 그래서 미리 지정된 위치를 사용할 수 밖에 없다. `java -cp` 옵션을 사용하면 Main Class 이름을 지정해주어야 하지만 원하는 위치를 Classpath 에 자유롭게 추가할 수 있다.

그래서 보통 설정 파일 등 별도의 리소스가 외부에 있어서 추가되어야 하는 프로그램들은 `java -classpath` 옵션을 많이 사용한다. 실행 스크립트를 아래와 같은 형태로 만든다.

```bash
APP_HOME=$(pwd)
MAIN_CLASS="org.mytest.App"
CLASSPATH=".:${APP_HOME}:${APP_HOME}/config:${APP_HOME}/MyApp-assembly.jar"

# Find the java binary
if [ -n "${JAVA_HOME}" ]; then
  JAVA_CMD="${JAVA_HOME}/bin/java"
else
  if [ "$(command -v java)" ]; then
    JAVA_CMD="java"
  else
    echo "JAVA_HOME is not set" >&2
    exit 1
  fi
fi

exec ${JAVA_CMD} -classpath ${CLASSPATH} ${MAIN_CLASS} "$@"
```
