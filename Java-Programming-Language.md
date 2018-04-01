# Java Programming Language

- Java technology is both a programming language and a platform.
- The Java platform has two components: The Java Virtual Machine, The Java Application Programming Interface (API)
- 자바(Java) 프로그램은 자바가상머신(JVM : Java Virtual Machine) 위에서 동작한다.
- Java Philosophy : Write Once, Run everywhere.
- 객체지향언어(Object-Oriented Programming Language)이다.
- 자바는 무조건 Class 단위로 작성된다.
- 자바에는 전역 변수나 전역 함수가 없다. 대신 static 변수와 static 메서드가 있다.
- 자바 소스 파일(Java source file)은 `.java` 확장자(extension)를 사용하는 text file 이다.
- 자바 소스 파일을 컴파일(compile)하면 `.class` 확장자를 사용하는 클래스 파일(class file)이 만들어 진다.
- 자바 클래스 파일은 자바 바이트코드(Java Bytecode)가 저장된 파일이다.
- 자바 클래스 파일을 실행하면 새로운 JVM 프로세스(Process)가 생성되고 클래스 파일에 저장된 바이트코드가 실행된다.
- 자바 프로그램 실행은 `main` 메서드가 시작점이다.
- 메서드는 제어자(modifier), 리턴 타입(return type), 메서드 이름(method name), 매개 변수 목록(parameter list), 예외 목록(exception list), 메서드 내용(method body)으로 구성된다.
- 제어자 : `public`, `private`, `protected`, `static`

# Java keywords

- Primitive Data Type : `boolean`, `byte`, `char`, `short`, `int`, `long`, `float`, `double`, `void`
- Reference Data Type : `class`, `abstract`, `enum`, `interface`
- Return value : `return`
- Control Flow and Loop : `for`, `while`, `do`, `if`, `else`, `switch`, `case`, `default`, `break`, `continue`
- Error Handling : `try`, `catch`, `finally`, `throw`, `throws`
- Modifier : `public`, `private`, `protected`, `static`
- Instance : `this`, `super`, `new`, `instanceof`
- Inheritance : `extends`, `final`, `implements`
- Package : `package`, `import`
- JNI (Java Native Interface) : `native`
- Thread and Mutex Lock : `synchronized`, `volatile`
- Serialization : `transient`
- Reserved words for literal values : `true`, `false`, `null`
- Assert : `assert`

# Java Articles

- [[Java Compile and Run]]
- [[Generate Executable Jar]]
- [[Javadoc]]
- [[Apache Maven Basic]]
- [[Apache Maven POM file example and plugins]]
- [[Apache Maven Multi-project POM file example]]
- [[Apache Maven Spark Scala POM file example]]
- [[Apache Maven Tips]]
- [[Gradle]]
- [[Java useful libraries]]