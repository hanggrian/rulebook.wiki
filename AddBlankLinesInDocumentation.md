# Add blank lines in documentation

Both [Javadoc](https://www.oracle.com/technical-resources/articles/java/javadoc-tool.html)
and [Kdoc](https://kotlinlang.org/docs/kotlin-doc.html) recommend putting an
empty space separating summary and tag group.

**Before**

```kotlin
/**
 * Insert an item to this collection.
 * @param element item to add.
 * @return true if element is successfully added.
 */
fun add(element: E): Boolean
```

**After**

```kotlin
/**
 * Insert an item to this collection.
 *
 * @param element item to add.
 * @return true if element is successfully added.
 */
fun add(element: E): Boolean
```
