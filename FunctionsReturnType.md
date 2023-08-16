# Functions Return Type

Prohibits declaration of public **expression function** and
**property accessor** without return type.

## Expression Function

**Before**:

```kotlin
fun isAvailable() = !isBusy
```

**After**:

```kotlin
fun isAvailable(): Boolean = !isBusy
```

## Property Accessor

**Before**:

```kotlin
val fileName get() = "$title.$extension"
```

**After**:

```kotlin
val fileName: String get() = "$title.$extension"
```
