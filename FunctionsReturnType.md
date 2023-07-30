# Functions return type

Prohibits declaration of public **expression function** and
**property accessor** without return type.

## Expression function

**Before**:

```kotlin
fun isAvailable() = !isBusy
```

**After**:

```kotlin
fun isAvailable(): Boolean = !isBusy
```

## Property accessor

**Before**:

```kotlin
val fileName get() = "$title.$extension"
```

**After**:

```kotlin
val fileName: String get() = "$title.$extension"
```
