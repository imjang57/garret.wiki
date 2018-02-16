# java Compile and Run

자바 프로그램을 실행하기 위해서는 컴파일과정을 거쳐야 한다. 자바 소스 파일(`.java` 파일)를 컴파일하면 클래스 파일(`.class` 파일)이 생성된다. `.class` 파일은 자바 바이트코드로 번역된 것으로 JVM 은 이 바이트코드를 읽어서 프로그램을 실행한다.

HelloWorld 예제(`HelloWorld.java`):

```java
public class HelloWorld {
    public static void main(String[] args) {
        // Print hello world
        System.out.println("Hello World.");
    }
}
```

HelloWorld 예제 실행:

1. 컴파일 : `javac HelloWorld.java`
2. 실행 : `java HelloWorld`

`javac` 명령어로 컴파일을 실행하면 `HelloWorld.class` 파일이 생성된다. `java` 명령어로 실행할 때는 `main` 메서드가 있는 클래스의 이름을 전달하면 된다.

## 패키지 지정하기

자바는 패키지라는 개념을 지원한다. 서로 연관있는 클래스들을 묶어서 각각의 패키지에 위치시키고, 패키지를 이용한 이름으로 각 클래스에 접근할 수 있다. 패키지는 디렉터리 이름 기반으로 구분된다.

다른 패키지의 클래스를 사용하고 싶으면 2가지 방법이 있다.

- `import` 를 사용하여 패키지를 사용할 수 있도록 패키지를 선언하고 해당 패키지의 클래스 이름을 사용
- 패키지 이름과 클래스 이름을 포함하는 고유한 이름으로 사용

패키지를 지정한 HelloWorld 예제(`imjang/test/HelloWorld.java`):

```java
package imjang.test;

import java.lang.Math;

public class HelloWorld {
    public static void main(String[] args) {
        // Print hello world
        System.out.println("Hello World.");
        System.out.println(Math.round(5.6));
        System.out.println(java.time.LocalDate.now());
    }
}
```

예제 실행:

1. 컴파일 : `javac imjang/test/HelloWorld.java`
2. 실행 : `java imjang.test.HelloWorld`

## Argument 전달하기

자바 프로그램에 인자(Argument)를 전달하면 `main` 메서드에서 받아서 사용할 수 있다.

인자를 받는 HelloWorld 예제(`imjang/test/HelloWorld.java`):

```java
package imjang.test;

import java.lang.Math;

public class HelloWorld {
    public static void main(String[] args) {
        // Print hello world
        System.out.println("Hello World.");
        System.out.println(Math.round(5.6));
        System.out.println(java.time.LocalDate.now());

        for( String s : args ) {
            System.out.println(s);
        }
    }
}
```

예제 실행:

1. 컴파일 : `javac imjang/test/HelloWorld.java`
2. 실행 : `java imjang.test.HelloWorld str01 str02`

예제 실행 결과:

```
Hello World.
6
2017-08-24
str01
str02
```
