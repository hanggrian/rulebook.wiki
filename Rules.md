### End sentence with period

Block tag descriptions and end-of-file comments are in the form of a sentence
instead of a phrase. Therefore, they should end with a period.

**Before**

```kotlin
/**
 * @param message a simple text
 */
fun send(message: String) {
    // This line sends the message
    Messages.send(message)
}
```

**After**

```kotlin
/**
 * @param message a simple text.
 */
fun send(message: String) {
    // This line sends the message.
    Messages.send(message)
}
```

### Invert if condition

If a block has only single if statement and the content is at least 2 lines, it
should be inverted to avoid nesting and unnecessary indentation.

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

### Specify type explicitly

Declaration of public function and property should have a return type, as
recommended for Kotlin libraries. Property getter and setter are also functions,
but only getter has return type.

**Before**

```kotlin
fun isAvailable() = !isBusy
```

**After**

```kotlin
fun isAvailable(): Boolean = !isBusy
```

### Throw exception subclass

Prohibits the throwing of `Exception`, `Error`, and `Throwable`. Instead, use
subclasses like `IllegalStateExeption`, `StackOverflowError`, etc.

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

### Use Kotlin API

Avoid using API from `java.*` when there are Kotlin equivalents.

**Before**

```kotlin
val images = java.util.ArrayList<Image>()
```

**After**

```kotlin
val images = ArrayList<Image>()
```

### Use structural equality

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

## Naming

### Avoid meaningless word

Prohibits vague source file naming like `Utility`, `Manager`, `Helper`, etc.

**Before**

```kotlin
class SpaceshipManager
```

**After**

```kotlin
class Spaceship
```

### Capitalize first acronym letter

While uppercase acronym does comply with pascal-case naming standards, lowercase
acronym is easier to read.

**Before**

```kotlin
class RestAPI
```

**After**

```kotlin
class RestApi
```

### Use common generics

Only use common generic type names in single generic declarations. According to
the official Java documentation, the most common generic type names are `E`,
`K`, `N`, `T`, `V`. Note that `S`, `U`, `V` are ignored because they are
intended for multiple generics declarations.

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

## Spacing

### Add blank line before tags

Both Javadoc and Kdoc recommend putting an empty space separating summary and
block tag group.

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

### Remove blank line between cases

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
