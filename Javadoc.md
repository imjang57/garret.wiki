# Javadoc

Javadoc 은 자바에서 지원하는 문서 생성기(Documentation Generator)이다. API 문서를 HTML 포맷으로 생성할 수 있다. 특정한 규칙을 지켜서 클래스, 메서드, 변수 등에 대한 설명을 소스 코드에 주석(Comment)로 작성하면, `javadoc` 명령어를 실행하거나 Apache Maven 등의 빌드 도구를 이용하여 문서를 생성할 수 있다.

1. `/**` 로 시작하고 `*/` 로 종료되어야 한다.
2. Keyword 는 `@keyword` 형식으로 작성한다.

자주 사용되는 키워드 :

- `{@link}` : 내부/외부 클래스/메서드로 연결할 때 사용
- `@deprecated` : 지원종료/삭제 예정인 클래스/메서드/인터페이스 등에 사용
- `@see` : 다른 클래스/메서드를 참고할 경우 사용
- `@since` : 클래스/메서드가 생성된 시점 정보를 표시
- `@param` : 파라미터의 이름과 용도
- `@return` : 메서드가 리턴하는 데이터 설명
- `@throws` : Exception 설명
- `{@code}` : 예제 코드 작성

가장 기본적인 형태의 Javadoc format :

```java
/**
 * Test Main Class
 * 
 * This class is Dummy Test Main Class for describe Javadoc.
 * 
 * @since 1.5
 * @see org.imjang.DummyClass
 */
public class Test {
    /**
     * Description of the variable here.
     */
    private int testNum = 0;

    /**
     * Short one line description.
     * 
     * Longer description. If there were any, it would be here.
     * 
     * And even more explanations to follow in consecutive
     * paragraphs separated by HTML paragraph breaks.
     * 
     * <pre>
     * {@code
     * Test t = new Test();
     * int n = t.runTest(10);
     * }
     * </pre>
     * 
     * @since 1.7
     * @param  testParam Integer value for test
     * @return sum of testParam and testNum
     */
    public int runTest(int testParam) {
        // method body
        return testParam + testNum;
    }

    /**
     * Old Test method.
     * 
     * This method is older test method.
     * 
     * @deprecated use {@link #runTest()} instead.
     * @see #runTest(int testParam)
     * @since 1.5
     * @see <a href="http://google.com">http://google.com</a>
     * @return zero
     */
    public int oldTest() {
        return 0;
    }
}
```

# References

- [The Java API Documentation Generator](https://docs.oracle.com/javase/1.5.0/docs/tooldocs/solaris/javadoc.html)
- [Javadoc wikipedia](https://en.wikipedia.org/wiki/Javadoc)