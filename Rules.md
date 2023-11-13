### End sentence with period

[![Rationale](https://img.shields.io/badge/Oracle-Javadoc_Tool-f80000)](https://www.oracle.com/technical-resources/articles/java/javadoc-tool.html)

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

[![Rationale](https://img.shields.io/badge/JetBrains-Code_Inspection-000)](https://www.jetbrains.com/help/resharper/InvertIf.html)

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

### Remove redundant qualifier

[![Rationale](https://img.shields.io/badge/JetBrains-Code_Inspection-000)](https://www.jetbrains.com/help/rider/RedundantNameQualifier.html)

Prohibits duplicate references to the same class or object if the reference is
already declared in the import statements.

```kotlin
import kotlin.String

val name: kotlin.String = "John"
```

### Specify access explicitly

[![Rationale](https://img.shields.io/badge/Kotlin-Library_Conventions-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#coding-conventions-for-libraries)

No longer allow default (no) visibility modifier on properties and functions.
According to Kotlin documentation, it is to avoid accidentally exposing
declarations as public API.

**Before**

```kotlin
var isBusy: Boolean = false

fun isAvailable(): Boolean = !isBusy
```

**After**

```kotlin
public var isBusy: Boolean = false

public fun isAvailable(): Boolean = !isBusy
```

> Only executes when `ktlint_rulebook_variant = library` is found in
  EditorConfig.

### Specify type explicitly

[![Rationale](https://img.shields.io/badge/Kotlin-Library_Conventions-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#coding-conventions-for-libraries)

Public properties and functions should always have a return type. According to
Kotlin documentation, it is to avoid accidentally changing the return type when
implementations are changed.

**Before**

```kotlin
var isBusy = false

fun isAvailable() = !isBusy
```

**After**

```kotlin
var isBusy: Boolean = false

fun isAvailable(): Boolean = !isBusy
```

> Only executes when `ktlint_rulebook_variant = library` is found in
  EditorConfig.

### Throw exception subclass

[![Rationale](https://img.shields.io/badge/Oracle-Exceptions-f80000)](https://docs.oracle.com/javase/tutorial/essential/exceptions/throwing.html)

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

![Rationale](https://img.shields.io/badge/Personal-gray)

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

![Rationale](https://img.shields.io/badge/Personal-gray)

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

[![Rationale](https://img.shields.io/badge/Kotlin-Source_File_Names-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#source-file-names)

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

[![Rationale](https://img.shields.io/badge/Kotlin-Choose_Good_Names-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#choose-good-names)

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

[![Rationale](https://img.shields.io/badge/Oracle-Generics-f80000)](https://docs.oracle.com/javase/tutorial/java/generics/types.html)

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

[![Rationale](https://img.shields.io/badge/Oracle-Javadoc_Tool-f80000)](https://www.oracle.com/technical-resources/articles/java/javadoc-tool.html)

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

![Rationale](https://img.shields.io/badge/Personal-gray)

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
