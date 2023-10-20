# Rename uncommon generics

Only use common generic type names in single generic declarations. According to
the [Oracle Generics guide](https://docs.oracle.com/javase/8/docs/technotes/guides/language/generics.html),
the most common generic type names are `E`, `K`, `N`, `T`, `V`. Note that `S`,
`U`, `V` are ignored because they are intended for multiple generics
declarations.

## Class

**Before**

```kotlin
data class Point<G>(
    var x: G,
    var y: G
)
```

**After**

```kotlin
data class Point<N>(
    var x: N,
    var y: N
)
```

## Function

**Before**

```kotlin
inline fun <reified X> getTypeName(): String = X::class.java.simpleName
```

**After**

```kotlin
inline fun <reified T> getTypeName(): String = T::class.java.simpleName
```
