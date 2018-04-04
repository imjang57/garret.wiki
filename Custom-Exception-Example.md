# Custom Exception Example

```java
package imjang57.test.java;

public class ExceptionTest {
    public static void main(String[] args) {
        try {
            throw new MyException("Test 01");
        } catch (MyException e) {
            e.printStackTrace();
        }

        try {
            throw new MyException(new Exception("Test 02"));
        } catch (MyException e) {
            e.printStackTrace();
            System.out.println("Test 02 Exception message : " + e.getMessage());
            System.out.println("Test 02 Exception Cause class : " + e.getCause().getClass());
        }
    }
}

class MyException extends Exception {
    public MyException(String msg) {
        super(msg);
    }

    public MyException(Exception ex) {
        super(ex);
    }
}
```