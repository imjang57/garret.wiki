# Java useful libraries

- Java UUID Generator (JUG)
    - https://github.com/cowtowncoder/java-uuid-generator
    - generates UUIDs according to the [UUID specification (RFC-4122)](https://tools.ietf.org/html/rfc4122)
- Google Guava
    - https://github.com/google/guava
    - set of core libraries
- jodatime
    - https://github.com/JodaOrg/joda-time
    - replacement for the Java date and time classes
- lombok
    - https://github.com/rzwitserloot/lombok
    - java library that automatically plugs into your editor and build tools, spicing up your java
    - http://jnb.ociweb.com/jnb/jnbJan2010.html
- jcommander
    - https://github.com/cbeust/jcommander
    - Annotation based parameter parsing framework
    - http://jcommander.org/

## JSON

- Gson
    - https://github.com/google/gson
    - Googls JSON library
    - 하나의 jar 파일로 구성
    - 가벼운 JSON 데이터 처리 성능 탁월, 전반적으로 고성능
    - 상대적으로 가벼운 패키지 무게
    - [[Gson Example]]
- jackson
    - https://github.com/FasterXML/jackson
    - JSON library
    - https://github.com/FasterXML/jackson-docs
    - https://github.com/FasterXML/jackson-databind
    - 코드가 심플한 편
    - 특히 고용량(100MB 이상)의 JSON 데이터 처리 성능이 탁월
    - 패키지는 무거운 편

JSON Performance :

- https://blog.takipi.com/the-ultimate-json-library-json-simple-vs-gson-vs-jackson-vs-json
- https://djkeh.github.io/articles/The-fastest-way-to-parse-json-data-to-java-kor