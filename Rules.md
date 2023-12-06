### Block tag punctuation

Description of certain block tags, if present, should end with a period. Block
tags often generate Javadoc and HTML documentation, so it is important to
maintain good grammar.

**Before**

```kotlin
/**
 * @param message a simple text
 */
fun log(message: String)
```

**After**

```kotlin
/**
 * @param message a simple text.
 */
fun log(message: String)
```

> <details>
>   <summary>Configurations</summary>
>
>   | Configuration | Keys | Default value |
>   | --- | --- | --- |
>   | Punctuated block tags | <ul><li>Ktlint: `rulebook_punctuated_block_tags`</li><li>Checkstyle: `BlockTagsPunctuation#punctuatedTags`</li><li>CodeNarc: `...BlockTagsPunctuation#punctuatedTags`</li></ul> | `@param, @return` |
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

### File size limitation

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
>   | Max file size | <ul><li>Ktlint: `rulebook_max_file_size`</li><li>Checkstyle: `FileLength#max`</li><li>CodeNarc: `...ClassSize#maxLines`</li></ul> | `1.000` |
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
equality.

**Before**

```kotlin
fun meet(personA: Person, personB: Person) {
    if (personA !== personB) {
        personA.greet(personB)
    }
}
```

**After**

```kotlin
fun meet(personA: Person, personB: Person) {
    if (personA != personB) {
        personA.greet(personB)
    }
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

### Generics naming

Only use popular generic type names according to Oracle. Multiple generic types
declaration is ignored.

**Before**

```kotlin
data class Point<G>(var x: G, var y: G)

fun <X> getFirst(list: List<X>): X
```

**After**

```kotlin
data class Point<N>(var x: N, var y: N)

fun <E> getFirst(list: List<E>): E
```

> <details>
>   <summary>Configurations</summary>
>
>   | Configuration | Keys | Default value |
>   | --- | --- | --- |
>   | Common generics | <ul><li>Ktlint: `rulebook_common_generics`</li><li>Checkstyle: `GenericsNaming#commonGenerics`</li><li>CodeNarc: `...GenericsNaming#commonGenerics`</li></ul> | `E, K, N, T, V` |
> </details>

### Property idiomatic naming

When declaring primitive and collection properties, the identifier cannot be
named after the class they are declared in.

**Before**

```kotlin
val string: String

val list: List<Person>
```

**After**

```kotlin
val name: String

val people: List<Person>
```

### Source acronym capitalization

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

### Source word meaning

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
>   | Meaningless words | <ul><li>Ktlint: `rulebook_meaningless_words`</li><li>Checkstyle: `SourceWordMeaning#meaninglessWords`</li><li>CodeNarc: `...SourceWordMeaning#meaninglessWords`</li></ul> | `Abstract, Base, Util, Utility, Helper, Manager, Wrapper, Data, Info` |
>   | Ignored words | <ul><li>Ktlint: `rulebook_meaningless_words_ignored`</li><li>Checkstyle: `SourceWordMeaning#ignoredWords`</li><li>CodeNarc: `...SourceWordMeaning#ignoredWords`</li></ul> | |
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
        nickname = name.substringAfter(' ')
    }

    fun greet() = println("Hi $nickname!")
}
```

**After**

```kotlin
class Person(val name: String) {
    val nickname: String

    init {
        nickname = name.substringAfter(' ')
    }

    constructor() : this("John Doe")

    fun greet() = println("Hi $nickname!")
}
```

### Static class position

Static classes and objects should be placed at the bottom of the class.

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

Ensures that block comments starts and ends with a whitespace. In multi-line
comments, each line after the asterisk should be indented by a whitespace.

**Before**

```kotlin
/*Person name.*/
val name

/**
 *@returns nickname call name.
 */
fun getNickname()
```

**After**

```kotlin
/* Person name. */
val name

/**
 * @returns nickname call name.
 */
fun getNickname()
```

### Block tags initial spacing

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

### File initial wrapping

The first line of a file cannot be a blank line.

**Before**

```kotlin

package com.example

// ...
```

**After**

```kotlin
package com.example

// ...
```

### Switch cases wrapping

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
