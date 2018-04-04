# Gson Example

`pom.xml` :

```xml
    <dependencies>
        <!--  Gson: Java to Json conversion -->
        <dependency>
            <groupId>com.google.code.gson</groupId>
            <artifactId>gson</artifactId>
            <version>2.8.2</version>
            <scope>compile</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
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
```

`src/main/java/imjang57/test/gson/GsonTest.java` :

```java
package imjang57.test.gson;

import com.google.gson.Gson;
import com.google.gson.JsonObject;
import com.google.gson.JsonParser;

import java.util.Map;

public class GsonTest {
    public static void main(String[] args) {
        String jsonStr = "{" +
                "\"strKey01\":\"strValue01\"," +
                "\"strKey02\":\"strValue02\"," +
                "\"intKey01\":1," +
                "\"intKey02\":2," +
                "\"longKey01\":10," +
                "\"longKey02\":20," +
                "\"floatKey01\":0.1," +
                "\"floatKey02\":0.2," +
                "\"doubleKey01\":0.01," +
                "\"doubleKey02\":0.02" +
                "}";

        // Use Gson
        Gson gson = new Gson();
        Map jsonMap = gson.fromJson(jsonStr, Map.class);
        System.out.println(jsonMap);
        System.out.println(jsonMap.get("strKey01"));
        System.out.println(jsonMap.get("strKey02"));
        System.out.println(jsonMap.get("intKey01"));
        System.out.println(jsonMap.get("intKey02"));
        System.out.println(jsonMap.get("longKey01"));
        System.out.println(jsonMap.get("longKey02"));
        System.out.println(jsonMap.get("floatKey01"));
        System.out.println(jsonMap.get("floatKey02"));
        System.out.println(jsonMap.get("doubleKey01"));
        System.out.println(jsonMap.get("doubleKey02"));

        // Use Gson's raw parser API
        JsonParser parser = new JsonParser();
        JsonObject jsonObject = parser.parse(jsonStr).getAsJsonObject();
        System.out.println(jsonObject);
        String strVal01 = jsonObject.get("strKey01").getAsString();
        System.out.println(strVal01);
        int intVal01 = jsonObject.get("intKey01").getAsInt();
        System.out.println(intVal01);
        float floatVal01 = jsonObject.get("floatKey01").getAsFloat();
        System.out.println(floatVal01);
        double doubleVal01 = jsonObject.get("doubleKey01").getAsDouble();
        System.out.println(doubleVal01);

        JsonObject newJsonObj = new JsonObject();
        newJsonObj.addProperty("testStr", "testvalue01");
        newJsonObj.addProperty("testInt", 10);
        newJsonObj.addProperty("testLong", 1000L);
        newJsonObj.addProperty("testDouble", 0.01);
        String encoded = gson.toJson(newJsonObj);
        System.out.println(encoded);
    }
}
```