# Replace with Kotlin API

Avoid using API from `java.*` where there are Kotlin equivalents.

## Imports

**Before**

```kotlin
import java.lang.String
```

**After**

```kotlin
import kotlin.String
// or remove
```

## References

**Before**

```kotlin
val images = java.util.ArrayList<Image>()
```

**After**

```kotlin
val images = ArrayList<Image>()
```
