# Specify type explicitly

Declaration of **public** functions must have return type, any other modifiers
are passed.

## Expression Function

In Kotlin, return type of expression function is optional. This rule backtracks
that decision.

**Before**

```kotlin
fun isAvailable() = !isBusy
```

**After**

```kotlin
fun isAvailable(): Boolean = !isBusy
```

## Property Accessor

Property getter and setter are also functions, but only getter has return type.

**Before**

```kotlin
val fileName get() = "$title.$extension"
```

**After**

```kotlin
val fileName: String get() = "$title.$extension"
```
