# All Name Acronym

While uppercase acronym does comply with pascal-case naming standards, lowercase
acronym is easier to read. However, only 3 connecting uppercase letters are
flagged. This rule affects **property**, **function**, **class-alike** and
even **file**.

## Property

**Before**:

```kotlin
val userJSON = "{ name: \"John Doe\" }"
```

**After**:

```kotlin
val userJson = "{ name: \"John Doe\" }"
```

## Function

**Before**:

```kotlin
fun getARGB(alpha: Int) = Color(alpha, red, green, blue)
```

**After**:

```kotlin
fun getArgb(alpha: Int) = Color(alpha, red, green, blue)
```

## Class-alike

**Before**:

```kotlin
data class RestAPI(val endpoint: String)
```

**After**:

```kotlin
data class RestApi(val endpoint: String)
```

## File

**Before**:

```
SQLUtility.kt
```

**After**:

```
SqlUtility.kt
```
