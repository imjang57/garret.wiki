# Generate Executable Jar

JAR 는 Java Archive 를 의미한다. Java class file(`.class` 파일), 클래스들이 이용하는 관련 Resource(Text, Image, etc), Metadata 를 저장한 파일들을 하나의 파일로 모아서 패키지한 파일이다. 보통 `.jar` 확장자(extension)를 사용하며, ZIP 파일 포맷으로 된 압축 파일이다. ZIP 압축을 해제하는 프로그램을 사용하거나 자바에서 제공하는 `jar -xf <filename>.jar` 명령을 실행하여 압축해제 할 수 있다.

다음과 같이 명령을 실행하면 jar 파일 안에 포함된 클래스들 중 `main` 메서드를 가진 클래스를 실행할 수 있다.

```bash
$ java -classpath /path/to/jar/file/<filename>.jar org.imjang.MyMainClass
```

위의 방법 외에 executable jar 파일을 만들면 간단하게 `java -jar <filename>.jar` 명령으로 프로그램을 실행할 수 있다. 이렇게 실행가능한 jar 파일을 executable jar 파일이라고 한다.

JAR 파일을 실행가능한 JAR 파일로 만들기 위해서 Manifest 파일에 Main Class 이름이 있어야 한다. Manifest 파일은 Metadata 정보를 포함한 파일로 `MANIFEST.MF` 라는 파일명을 갖고 섹션이 나누어진 Key-Value 형태의 문자열 모음이다. Main Class 이름은 `MANIFEST.MF` 파일의 첫번째 라인에 위치해야 한다.

`org/imjang/MyMainClass.java` :

```java
package org.imjang;

public class MyMainClass
{
    public static void main(String[] args)
    {
        System.out.println("Hello world");
    }
}
```

`MANIFEST.MF` :

```
Manifest-version: 1.0
Main-Class: org.imjang.MyMainClass
```

Generate jar file :

```bash
$ javac org.imjang.MyMainClass.java
$ jar cvfm myjar.jar manifest.md org
Manifest를 추가함
추가하는 중: org/(입력 = 0) (출력 = 0)(0%를 저장함)
추가하는 중: org/imjang/(입력 = 0) (출력 = 0)(0%를 저장함)
추가하는 중: org/imjang/MyMainClass.class(입력 = 438) (출력 = 299)(31%를 감소함)
추가하는 중: org/imjang/MyMainClass.java(입력 = 148) (출력 = 122)(17%를 감소함)
```

Execute jar :

```bash
$ java -jar myjar.jar
```