# Replace with abstract collection

Avoid using specific collection types like `ArrayList`, `HashSet`, or `TreeMap`.
Instead, use the abstract types like `List`, `Set`, or `Map`.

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
