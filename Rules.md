# Rules

### Invert if condition

If a block has only single if statement and the content is at least 2 lines, it
should be inverted to avoid nesting and unnecessary indentation. This rule
affects function and control flow statements recursively.

**Before**

```kotlin
fun buy(item: Item) {
    if (balance >= item.price) {
        balance -= item.price
        inventory += item
    }
}
```

**After**

```kotlin
fun buy(item: Item) {
    if (balance < item.price) {
        return
    }
    balance -= item.price
    inventory += item
}
```

### Punctuate documentation tag

Description of certain tags, if present, is in form of a sentence. Therefore,
must have one of end punctuations `.`, `!`, or `?`.

**Before**

```kotlin
/**
 * @param message a simple text
 */
fun send(message: String)
```

**After**

```kotlin
/**
 * @param message a simple text.
 */
fun send(message: String)
```

### Replace with Kotlin API

Avoid using API from `java.*` where there are Kotlin equivalents.

**Before**

```kotlin
import java.lang.String

val images = java.util.ArrayList<Image>()
```

**After**

```kotlin
import kotlin.String // or remove

val images = ArrayList<Image>()
```

### Replace with structural equality

Kotlin supports referential equality `===` that checks if both objects are the
same instance. However, the same operator could easily be mistaken as the
JavaScript strict equality operator.

**Before**

```kotlin
fun meet(personA: Person, personB: Person) {
    if (personA === personB) {
        return
    }
    personA.greet(personB)
}
```

**After**

```kotlin
fun meet(personA: Person, personB: Person) {
    if (personA == personB) {
        return
    }
    personA.greet(personB)
}
```

### Specify type explicitly

Declaration of **public** functions must have return type, any other modifiers
are passed. In Kotlin, return type of expression function is optional. This rule
backtracks that decision. Property getter and setter are also functions, but
only getter has return type.

**Before**

```kotlin
fun isAvailable() = !isBusy

val fileName get() = "$title.$extension"
```

**After**

```kotlin
fun isAvailable(): Boolean = !isBusy

val fileName: String get() = "$title.$extension"
```

### Throw exception subclass

Prohibits the throwing of `Exception`, `Error`, and `Throwable`. Instead, use
[subclasses](https://docs.oracle.com/javase/tutorial/essential/exceptions/throwing.html)
like `IllegalStateExeption`, `StackOverflowError`, etc.

**Before**

```kotlin
fun register(student: Student) {
    if (student in studentDb) {
        throw Exception()
    }
    studentDb += student
}
```

**After**

```kotlin
fun register(student: Student) {
    if (student in studentDb) {
        throw IllegalStateException()
    }
    studentDb += student
}
```

## Naming

### Remove meaningless word

Prohibits vague naming like `Utility`, `Manager`, `Helper`, etc. Only affects
declaration of classes, interfaces, and objects.

**Before**

```kotlin
class AbstractRocket
class SpaceshipManager
```

**After**

```kotlin
class Rocket
class Spaceship
```

### Rename abbreviation word

While uppercase acronym does comply with pascal-case naming standards, lowercase
acronym is easier to read. However, only 3 connecting uppercase letters are
flagged.

**Before**

```kotlin
val userJSON = "{ name: \"John Doe\" }"
fun getARGB(alpha: Int) = Color(alpha, red, green, blue)
data class RestAPI(val endpoint: String)
```

**After**

```kotlin
val userJson = "{ name: \"John Doe\" }"
fun getArgb(alpha: Int) = Color(alpha, red, green, blue)
data class RestApi(val endpoint: String)
```

### Rename uncommon generics

Only use common generic type names in single generic declarations. According to
the [Oracle Generics guide](https://docs.oracle.com/javase/8/docs/technotes/guides/language/generics.html),
the most common generic type names are `E`, `K`, `N`, `T`, `V`. Note that `S`,
`U`, `V` are ignored because they are intended for multiple generics
declarations.

**Before**

```kotlin
data class Point<G>(
    var x: G,
    var y: G
)

inline fun <reified X> getTypeName(): String = X::class.java.simpleName
```

**After**

```kotlin
data class Point<N>(
    var x: N,
    var y: N
)

inline fun <reified T> getTypeName(): String = T::class.java.simpleName
```

## Spacing

### Add blank line in documentation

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

### Remove blank line in switch

Prohibits empty line between switch-case entries.

**Before**

```kotlin
when (oldPassword) {
    newPassword -> resetPassword()

    else -> close()
}
```

**After**

```kotlin
when (oldPassword) {
    newPassword -> resetPassword()
    else -> close()
}
```
