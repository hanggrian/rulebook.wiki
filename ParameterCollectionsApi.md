# Parameter Collections API

Avoid using specific collection types like `ArrayList`, `HashSet`, or `TreeMap`.
Instead, use the abstract types like `List`, `Set`, or `Map`.

## Imports

**Before**:

```kotlin
import java.lang.String
```

**After**:

```kotlin
import kotlin.String
// or remove
```

## References

**Before**:

```kotlin
val images = java.util.ArrayList<Image>()
```

**After**:

```kotlin
val images = ArrayList<Image>()
```
