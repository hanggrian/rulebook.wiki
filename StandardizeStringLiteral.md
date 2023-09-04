# Standardize string literal

Checks all string declaration for uncommon literals.

## Encodings

**Before**:

```kotlin
val utf8 = "utf-8"
```

**After**:

```kotlin
val utf8 = "UTF-8"
```

## Colors

**Before**:

```kotlin
val white = "#FFF"
val purple = "#9C27B0"
```

**After**:

```kotlin
val white = "#fff"
val purple = "#9c27b0"
```
