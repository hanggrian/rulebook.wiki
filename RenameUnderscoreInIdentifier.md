# Rename underscore in identifier

Prohibits property, function, and parameter name that contains underscore. Skips
static properties.

## Property

**Before**

```kotlin
val user_json = "{ name: \"John Doe\" }"
```

**After**

```kotlin
val userJson = "{ name: \"John Doe\" }"
```

## Function

**Before**

```kotlin
fun get_argb(alpha: Int) = Color(alpha, red, green, blue)
```

**After**

```kotlin
fun getArgb(alpha: Int) = Color(alpha, red, green, blue)
```

## Parameter

**Before**

```kotlin
fun add(my_item: Item) {
    items += my_item
}
```

**After**

```kotlin
fun add(myItem: Item) {
    items += myItem
}
```
