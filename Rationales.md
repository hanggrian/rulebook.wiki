## Unnecessary blank lines

### Source file boundaries

A source file should start with a package declaration or file headers (license,
company watermark, Kotlin annotations, etc). The final line, however, should be
exactly one blank line to comply with Linux's [K&R style](https://en.wikipedia.org/wiki/Indentation_style#K&R_style).

```kotlin
/**
 * @ 2023, Awesome Company, Inc. All rights reserved.
 */

@file:JvmName("Example")

package com.example

// ...

```

### Between control flows

This preference goes against the general recommendation of [control flow statements](https://kotlinlang.org/docs/coding-conventions.html#control-flow-statements)
which encourages separating adjacent case blocks.

```kotlin
when (token) {
    is Token.ValueToken ->
        callback.visitValue(propName, token.value)
    Token.LBRACE -> { // ...
    }
}
```

When a condition have too many block cases with only a few lines, the blank
lines become a nuisance.

```kotlin
when (token) {
    Token.LBRACE -> {
        // ...
    }

    Token.RBRACE -> {
        // ...
    }

    Token.COMMA -> {
        // ...
    }

    Token.COLON -> {
        // ...
    }
}
```

## Unnecessary imports

Kotlin supports full Java interoperability by automatically [converting platform types](https://kotlinlang.org/docs/java-interop.html#mapped-types)
during compilation. This means that `java.util.List` is equivalent to
`kotlin.collections.List` (or `MutableList`). However, Java's default imports
are only `java.lang.*`, so `java.util.List` would have to be declared. With
Kotlin types, the import line can be omitted.

```kotlin
import java.util.List

val list: List<String> = listOf(1, 2, 3)
```

## Descriptive identifier

When declaring objects in a limited scope, it is tempting to use simple names
based on their type. In fact, they are usually recommendations given by the IDE.
But these names are not descriptive and hard to understand what their purpose
is.

```java
String string = "Hello, World!";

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

## Confusing equality

Referential equality is checked with the `===` operator (and its negated form
`!==`). However, they are not common and provide [no benefits](https://kotlinlang.org/docs/equality.html#structural-equality)
when comparing to a null value. Moreover, it could be easily mistaken for the
strict equality operator of JavaScript, which has a different purpose.

```kotlin
if (foo === bar) {
    // ...
}
```
