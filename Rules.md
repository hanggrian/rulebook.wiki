### Avoid data class

[![Rationale](https://img.shields.io/badge/Kotlin-API_Guidelines-7f52ff)](https://kotlinlang.org/docs/jvm-api-guidelines-backward-compatibility.html)

Data classes are not recommended for public API because they are not
binary-compatible, use standard class instead.

**Before**

```kotlin
data class Person(
    val name: String,
    val age: Int,
)
```

**After**

```kotlin
class Person(
    val name: String,
    val age: Int,
)
```

> Only executes when `ktlint_rulebook_variant = library` is found in
  EditorConfig.

### Compare structures

![Rationale](https://img.shields.io/badge/Personal-gray)

Enforces that structural equality will always be used instead of referential
equality. Referential equality `===` and `!==` could easily be mistaken as the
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

### End comment with period

[![Rationale](https://img.shields.io/badge/Oracle-Javadoc_Tool-f80000)](https://www.oracle.com/technical-resources/articles/java/javadoc-tool.html)

Block tag descriptions and end-of-file comments should end with a period.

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

### Interpolate strings

[![Rationale](https://img.shields.io/badge/Kotlin-Java_Migration-7f52ff)](https://kotlinlang.org/docs/java-to-kotlin-idioms-strings.html#concatenate-strings)

String concatenation is expensive because it creates a new string object every
append. In Kotlin, the preferred way to combine strings is by using [string templates](https://kotlinlang.org/docs/strings.html#string-templates).

**Before**

```kotlin
val name = "John Doe"
println("Hello, " + name + ". How are you today?")
```

**After**

```kotlin
val name = "John Doe"
println("Hello, $name. How are you today?")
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

**Before**

```kotlin
import java.io.FileInputStream

interface Reader {
    fun read(stream: java.io.FileInputStream)
}
```

**After**

```kotlin
import java.io.FileInputStream

interface Reader {
    fun read(stream: FileInputStream)
}
```

### Throw narrower exception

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
import java.lang.String

val images = java.util.ArrayList<Image>()
```

**After**

```kotlin
import kotlin.String

val images = ArrayList<Image>()
```

## Naming

### Avoid meaningless word

[![Rationale](https://img.shields.io/badge/Kotlin-Source_File_Names-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#source-file-names)

Prohibits vague source file naming like `Utility`, `Manager`, `Helper`, etc.
The name of utility classes (or files) should be the plural form of the
extended class.

**Before**

```kotlin
class AbstractRocket

class SpaceshipUtility
```

**After**

```kotlin
class AbstractRocket

class Spaceships
```

### Capitalize first acronym letter

[![Rationale](https://img.shields.io/badge/Kotlin-Choose_Good_Names-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#choose-good-names)

While uppercase acronym does comply with pascal-case naming standards, lowercase
acronym is easier to read.

**Before**

```kotlin
class RestAPI {
    val httpURL = "https://example.com"
}
```

**After**

```kotlin
class RestApi {
    val httpUrl = "https://example.com"
}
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
    var y: G,
)
```

**After**

```kotlin
data class Point<N>(
    var x: N,
    var y: N,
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
