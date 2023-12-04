### Block tag punctuation

Description of certain block tags, if present, should end with a period. Block
tags often generate Javadoc and HTML documentation, so it is important to
maintain good grammar.

**Before**

```kotlin
/**
 * @param message a simple text
 */
fun log(message: String) {
    println(message)
}
```

**After**

```kotlin
/**
 * @param message a simple text.
 */
fun log(message: String) {
    println(message)
}
```

> <details>
>   <summary>Configurations</summary>
>
>   | Configuration | Keys | Default value |
>   | --- | --- | --- |
>   | Punctuated tags | <ul><li>Ktlint: `rulebook_punctuated_tags`</li><li>Checkstyle: `BlockTagsPunctuation#punctuatedTags`</li><li>CodeNarc: `...BlockTagsPunctuation#punctuatedTags`</li></ul> | `@param, @return` |
> </details>

### Exception throwing

Throwing `Exception`, `Error`, or `Throwable` is not appropriate because it
could be caught by any catch block. Instead, throw a more specific exception
like `IllegalStateException`, `StackOverflowError`, etc.

**Before**

```kotlin
fun register(person: Person) {
    if (person in personDb) {
        throw Exception()
    }
    personDb += person
}
```

**After**

```kotlin
fun register(person: Person) {
    if (person in personDb) {
        throw IllegalStateException()
    }
    personDb += person
}
```

### File sizing

Files should not be longer than 1.000 lines of code. If a file exceeds the
limit, it should be split into multiple files.

**Before**

```kotlin
fun Foo.bar() {
    longImplementation()
}

fun Foo.baz() {
    anotherLongImplementation()
}
```

**After**

```kotlin
@file:JvmName("FooExt")
@file:JvmMultifileClass

fun Foo.bar() {
    longImplementation()
}
```

```kotlin
@file:JvmName("FooExt")
@file:JvmMultifileClass

fun Foo.baz() {
    anotherLongImplementation()
}
```

> <details>
>   <summary>Configurations</summary>
>
>   | Configuration | Keys | Default value |
>   | --- | --- | --- |
>   | Max file length | <ul><li>Ktlint: `rulebook_max_file_length`</li><li>Checkstyle: `FileLength#max`</li><li>CodeNarc: `...ClassSize#maxLines`</li></ul> | `1.000` |
> </details>

### Function expression

If a function only has single return statement, it should be converted to
an expression function.

**Before**

```kotlin
fun sum(a: Int, b: Int): Int {
    return a + b
}
```

**After**

```kotlin
fun sum(a: Int, b: Int): Int = a + b
```

### If statement nesting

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

### Java API usage

Do not call API from `java.*` when there are Kotlin equivalents.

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

### Objects comparison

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

### String interpolation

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

### Qualifier redundancy

Prohibits duplicate references to the same class or object if the reference is
already declared in the import statements.

**Before**

```kotlin
import java.io.FileInputStream

fun read(stream: java.io.FileInputStream)
```

**After**

```kotlin
import java.io.FileInputStream

fun read(stream: FileInputStream)
```

## Identifier

### Acronym capitalization

Ensures that the first letter of acronyms longer than 3 characters are always
capitalized. While uppercase acronym (`RestAPI`) does comply with pascal-case
naming standards, lowercase acronym (`RestApi`) is easier to read.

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

### Generics naming

Only use popular generic type names according to Oracle. Multiple generic types
declaration is ignored.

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

> <details>
>   <summary>Configurations</summary>
>
>   | Configuration | Keys | Default value |
>   | --- | --- | --- |
>   | Common generics | <ul><li>Ktlint: `rulebook_common_generics`</li><li>Checkstyle: `GenericsNaming#commonGenerics`</li><li>CodeNarc: `...GenericsNaming#commonGenerics`</li></ul> | `E, K, N, T, V` |
> </details>

### Word meaning

Prohibits vague source naming in class, interface, object, and files. The name
of utility classes (or files) should be the plural form of the extended class.

**Before**

```kotlin
interface AbstractRocket

object SpaceshipUtility
```

**After**

```kotlin
interface Rocket

object Spaceships
```

> <details>
>   <summary>Configurations</summary>
>
>   | Configuration | Keys | Default value |
>   | --- | --- | --- |
>   | Meaningless words | <ul><li>Ktlint: `rulebook_meaningless_words`</li><li>Checkstyle: `WordMeaning#meaninglessWords`</li><li>CodeNarc: `...WordMeaning#meaninglessWords`</li></ul> | `Abstract, Base, Util, Utility, Helper, Manager, Wrapper, Data, Info` |
>   | Ignored words | <ul><li>Ktlint: `rulebook_meaningless_words_ignored`</li><li>Checkstyle: `WordMeaning#ignoredWords`</li><li>CodeNarc: `...WordMeaning#ignoredWords`</li></ul> | |
> </details>

## Layout

### Constructor position

Constructor should be placed after properties and initializer blocks, but before
methods.

**Before**

```kotlin
class Person(val name: String) {
    constructor() : this("John Doe")

    val nickname: String

    init {
        nickname = name.substring(0, 3)
    }

    fun greet() = println("Hi $nickname!")
}
```

**After**

```kotlin
class Person(val name: String) {
    val nickname: String

    init {
        nickname = name.substring(0, 3)
    }

    constructor() : this("John Doe")

    fun greet() = println("Hi $nickname!")
}
```

### Static initializer position

Companion object should be placed at the bottom of the class.

**Before**

```kotlin
class Person(val name: String) {
    companion object {
        val DEFAULT_NAME = "John Doe"
    }

    constructor() : this(DEFAULT_NAME)
}
```

**After**

```kotlin
class Person(val name: String) {
    constructor() : this(DEFAULT_NAME)

    companion object {
        val DEFAULT_NAME = "John Doe"
    }
}
```

## Whitespace

### Block comment spacing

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

### Comment spacing

End-of-file comments should be separated from the code by a space. Block
comments are ignored.

**Before**

```kotlin
//This is a comment.
```

**After**

```kotlin
// This is a comment.
```

### Empty block wrapping

Empty blocks should not contain any other characters in between the braces.

**Before**

```kotlin
fun doNothing() {
}
```

**After**

```kotlin
fun doNothing() {}
```

### Switch cases spacing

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
