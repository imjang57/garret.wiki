# Java Enum Example

```java
package imjang57.test.java;

import java.util.HashMap;
import java.util.Map;

public class EnumTest {
    public static void main(String[] args) {
        System.out.println(Day.SUNDAY);
        System.out.println(Day.SUNDAY.getValue());
        System.out.println(Day.SUNDAY.name());
        System.out.println(Day.SUNDAY.ordinal());
        System.out.println("====================================");

        for(Day day : Day.values()) {
            System.out.println(String.format("%s, %d, %s, %d", day, day.getValue(), day.name(), day.ordinal()));
        }
        System.out.println("====================================");

        System.out.println(Day.getByNum(2000));
    }
}

enum Day {
    SUNDAY(1000), MONDAY(2000), TUESDAY(3000), WEDNESDAY(4000), THURSDAY(5000), FRIDAY(6000), SATURDAY(7000);

    private final int dayNum;
    private static final Map<Integer, Day> lookup = new HashMap<>();

    static {
        for (Day day : Day.values()) {
            lookup.put(day.getValue(), day);
        }
    }

    private Day(int dayNum) {
        this.dayNum = dayNum;
    }

    public int getValue() {
        return this.dayNum;
    }

    public static Day getByNum(int dayNum) {
        return lookup.get(dayNum);
    }
}
```