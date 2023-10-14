# Replace with abstract type

Avoid using specific types like `ArrayList`, `HashSet`, or `TreeMap`. Instead,
use the abstract types like `List`, `Set`, or `Map`. This rule only affects
parameters.

## Collections

**Before**

```kotlin
fun remove(items: ArrayList<String>) {
    allItems.removeAll(items)
}
```

**After**

```kotlin
fun remove(items: List<String>) {
    // or MutableList<String>
    allItems.removeAll(items)
}
```

## IO

**Before**

```kotlin
fun remove(stream: FileOutputStream) {
    stream.write(byteArrayOf(0))
    stream.close()
}
```

**After**

```kotlin
fun remove(stream: OutputStream) {
    stream.write(byteArrayOf(0))
    stream.close()
}
```
