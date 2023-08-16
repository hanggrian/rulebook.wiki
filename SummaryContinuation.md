# Summary Continuation

Every new line of continuation paragraph cannot start with **link** or **code**.

I believe this is a default behavior of markdown editor on *IntelliJ* IDEs.

**Before**:

```kotlin
/**
 * This is a superclass of all
 * [cars] and
 * `bikes`.
 */
interface Vehicle
```

**After**:

```kotlin
/**
 * This is a superclass of
 * all [cars]
 * and `bikes`.
 */
interface Vehicle
```
