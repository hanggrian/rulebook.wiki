### Unnecessary imports

Kotlin supports full Java interoperability by automatically [converting platform types](https://kotlinlang.org/docs/java-interop.html#mapped-types)
during compilation. This means that `java.util.List` is equivalent to
`kotlin.collections.List` (or `MutableList`). However, Java's default imports
are only `java.lang.*`, so `java.util.List` would have to be declared. With
Kotlin types, the import line can be omitted.

```kt
import java.util.List

val list: List<String> = listOf(1, 2, 3)
```

### Descriptive identifier

When declaring objects in a limited scope, it is tempting to use simple names
based on their type. In fact, they are usually recommendations given by the IDE.
But these names are not descriptive and hard to understand what their purpose
is.

```java
String string = "Hello World!";

List<String> list = new ArrayList<>();
```

Consider the solution below to the [LeetCode TwoSum problem](https://leetcode.com/problems/two-sum/)
using single-pass memoization. It is not immediately apparent that `map` is a
collection of `indices` (the keys are the remaining values).

> Given an array of integers `nums` and an integer `target`, *return indices of the
  two numbers such that they add up to `target`*.
>
> You may assume that each input would have exactly one solution, and you may
  not use the same element twice.
>
> You can return the answer in any order.
>
> **Example**
>
> - **Input**: nums = [2,7,11,15], target = 9
> - **Output**: [0,1]
> - **Explanation**: Because nums[0] + nums[1] == 9, we return [0, 1].
>
> **Answer**
>
> ```java
> public int[] twoSum(int[] nums, int target) {
>   final Map<Integer, Integer> map = new HashMap<>();
>   for (int i = 0; i < nums.length; i++) {
>     final int num = nums[i];
>     if (map.containsKey(num)) {
>       return new int[]{map.get(num), i};
>     }
>     map.put(target - num, i);
>   }
>   return new int[]{-1, -1};
> }
> ```

### Confusing equality

Referential equality is checked with the `===` operator (and its negated form
`!==`). However, they are not common and provide [no benefits](https://kotlinlang.org/docs/equality.html#structural-equality)
when comparing to a null value. Moreover, it could be easily mistaken for the
strict equality operator of JavaScript, which has a different purpose.

```js
if (this === other) {
    // In JavaScript, this checks
    // if both objects have the same value and type.
}
```

### Put overridden methods last

When a class is overriding `toString`, `hashCode`, or `equals`, it is
recommended to place them at the end of the class. They are often unrelated to
the rest of the class and can be distracting when reading the source code.

```kt
class Robot {
    val model: String
    val serial: String

    fun activate() {
        // ...
    }

    override fun toString(): String = "Robot(model=$model, serial=$serial)"

    override fun hashCode(): Int = Objects.hash(model, serial)

    override fun equals(other: Any?): Boolean {
        if (this === other) return true
        if (other !is Robot) return false
        return model == other.model && serial == other.serial
    }
}
```

## Unnecessary blank lines

### Trim blank lines

Code block, source file and comment lines should not have leading or trailing
blank lines. However, the final line of a source file should have exactly one
blank line to comply with [POSIX's standard](https://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap03.html#tag_03_206).

```kt

/**
 * @ 2023, Awesome Company, Inc. All rights reserved.
 */

class Robot {

    val model: String
    val serial: String

    fun activate() {

        // ...

    }

}
```

### Wrap control flow branches

Blank lines are encouraged by the official [Kotlin coding convention](https://kotlinlang.org/docs/coding-conventions.html#control-flow-statements)
when a branch is multiline. However, vertical spacing is not necessary because
the branches are already horizontally indented.

```kt
when (token) {
    is Token.ValueToken -> callback(token)

    Token.LBRACE -> {
        // ...
    }

    else ->
        throw IllegalStateException("Unexpected token: $token")
}
```
