# 직렬화 (Serialization)

- 직렬화(Serialization) : 객체 또는 데이터를 바이트(byte) 형태로 변환하는 것
- 역직렬화(Deserialization) : 바이트로 변환된 데이터를 다시 객체로 변환하는 기술(역직렬화)

직렬화와 역직렬화는 항상 쌍으로 동작해야 하며, 두 개를 묶어서 보통 __SerDe__ 라고 표현한다.

네트웍 프로그래밍을 하다보면 프로토콜을 정한 후, 네트웍 패킷을 프로토콜에 따라 인코딩하여 byte 들의 나열로 변환하여 전송하고, 이를 받아서 다시 프로토콜에 따라 패킷을 디코딩하는데 이런 작업과 같은 것이라고 보면된다.

네트웍, 암호, 시스템 분야에서는 옛날부터 인코딩/디코딩과 같이 표현하였는데, 서비스 백엔드나 요즘 많이 사용되는 자바, 파이썬, Golang 등에서는 직렬화/역직렬화라는 표현을 많이 사용한다. 백엔드에서는 주로 어플리케이션 서버의 세션 저장 또는 세션 클러스터링, 캐시(Cache), 기타 다양한 용도로 사용된다. 요즘은 Apache Spark 등과 같은 병렬 프로세싱 엔진에서 데이터 및 태스크(task) 전달을 위해 직렬화/역직렬화가 사용된다.

# 자바에서 직렬화

- 기본 타입(Primitive Type) 데이터는 기본적으로 직렬화/역직렬화 가능하다.
- `java.io.Serializable` 인터페이스를 구현(`implements`)한 객체는 직렬화/역직렬화 가능하다.

직렬화 가능한 클래스 선언 :

```java
import java.io.Serializable

public class Person implements Serializable {
    private static final long serialVersionUID = 1L;

    private String name;
    private int age;

    public Member(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public String getName() {
        return this.name
    }

    public int getAge() {
        return this.age
    }

    @Override
    public String toString() {
        return String.format("Person{name='$s', age=%d}", name, age)
    }
}
```

자바에서 기본적으로 제공하는 직렬화 방법 :

```java
Person person = new Person("Jang", 30);
byte[] serializedPerson;

try (ByteArrayOutputStream baos = new ByteArrayOutputStream()) {
    try (ObjectOutputStream oos = new ObjectOutputStream(baos)) {
        oos.writeObject(person);
        serializedPerson = baos.toByteArray();
    }

    System.out.println(Base64.getEncoder().encodeToString(serializedPerson));
}
```

자바에서 기본적으로 제공하는 역직렬화 방법 :

```java
String base64Person = ".....";
byte[] serializedPerson = Base64.getDecoder().decode(base64Person);

try (ByteArrayInputStream bais = new ByteArrayInputStream(serializedPerson)) {
    try (ObjectInputStream ois = new ObjectInputStream(bais)) {
        Person person = (Person) ois.readObject();
        System.out.println(Person);
    }
}
```

- 역직렬화를 수행할 때 직렬화 대상이 되는 객체의 클래스는 `Classpath` 에 반드시 존재하고 `import` 되어 있어야 한다.
- 역직렬화를 수행할 때는 대상 객체의 클래스가 직렬화 된 객체의 클래스와 (변수, 데이터 타입 등이) 같아야 한다.
- 자바에서 직렬화를 수행할 때 `serialVersionUID` 상수를 통해 동일한 객체로 역직렬화하는지를 판단한다.
    * `serialVersionUID` 상수 선언은 필수가 아니라 선택사항이다.
    * `serialVersionUID` 상수를 선언하지 않으면 클래스의 기본 해시값을 사용한다 :  The stream-unique identifier is a 64-bit hash of the class name, interface class names, methods, and fields
    * 참고 : https://docs.oracle.com/javase/6/docs/platform/serialization/spec/class.html#4100

다른 직렬화/역직렬화 방법 :

- 직렬화 되는 포맷을 정의하여 직접 String 으로 직렬화/역직렬화
- CSV, JSON 등의 구조적인 데이터를 표현하는 포맷을 사용하고, 이를 위한 라이브러리를 사용하여 변환
- Protocol Buffer, Apache Avro 등 전송 속도를 위한 직렬화 라이브러리 사용
- 직접 직렬화/역직렬화하는 메서드를 구현

직렬화/역직렬화는 매우 조심해서 사용해야 한다. 개발하다보면 클래스의 내용이 바뀌는 것은 어떤 경우에 빈번하게 발생할 수 있기 때문이다. 자주 변경되는 클래스는 직렬화/역직렬화를 사용하지 않아야 한다. 오랫동안 데이터베이스나 파일 등에 저장되는 객체도 직렬화를 피하는 것이 좋다. 저장되어 있는 사이에 언젠가 변경이 발생할 수 있기 때문이다.

자바의 기본 직렬화를 사용할 경우 비효율적인 저장 공간 용량을 사용하게 된다. 자바 클래스의 메타 정보 등이 포함되어 있기 때문이다. 자바 기본 직렬화를 사용하면 JSON 을 사용하여 데이터만 직렬화한 경우보다 2배 이상 더 많은 저장 공간을 차지한다. 데이터 크기가 크면 전송 시간도 오래 걸릴 수 있기 때문에 Apache Avro 나 Protocol Buffer 등과 같은 효율적인 직렬화 라이브러리들이 사용된다.

자바 직렬화는 바로 사용할 수 있고, 편하게 사용할 수 있는 장점이 있지만, 변경에 대해 취약하고 비효율적이라는 문제가 있다. 테스트 용이거나, 잠시 저장되거나, 거의 변경되지 않는 경우에만 사용하자.
