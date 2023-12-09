### Block tag punctuation

Description of certain block tags, if present, should end with a period.

**Before**

```kotlin
/**
 * @return the new size of the group
 */
fun add(num: Int): Int
```

**After**

```kotlin
/**
 * @return the new size of the group.
 */
fun add(num: Int): Int
```

> <details>
>   <summary>Configurations</summary>
>
>   | Configuration | Keys | Default value |
>   | --- | --- | --- |
>   | Punctuated block tags | <ul><li>Ktlint: `rulebook_punctuated_block_tags`</li><li>Checkstyle: `BlockTagsPunctuation#punctuatedTags`</li><li>CodeNarc: `...BlockTagsPunctuation#punctuatedTags`</li></ul> | `@param, @return` |
> </details>

### Exception throwing

Do not throw `Exception`, `Error`, or `Throwable` because it is ambiguous and
could be caught by any catch block.

**Before**

```kotlin
throw Exception()
```

**After**

```kotlin
throw IllegalStateException()
```

### File size limitation

Files should not be longer than 1.000 lines of code. If a file exceeds the
limit, it should be split into multiple files.

**Before**

```kotlin
fun foo() { /*...*/ }

fun bar() { /*...*/ }
```

**After**

```kotlin
@file:JvmName("FooBar1")

fun foo() { /*...*/ }
```

```kotlin
@file:JvmName("FooBar2")

fun bar() { /*...*/ }
```

> <details>
>   <summary>Configurations</summary>
>
>   | Configuration | Keys | Default value |
>   | --- | --- | --- |
>   | Max file size | <ul><li>Ktlint: `rulebook_max_file_size`</li><li>Checkstyle: `FileLength#max`</li><li>CodeNarc: `...ClassSize#maxLines`</li></ul> | `1.000` |
> </details>

### Function expression

Convert function with single return statement to expression function.

**Before**

```kotlin
fun foo(): Int {
    return 1
}
```

**After**

```kotlin
fun foo(): Int = 1
```

### If statement nesting

If a block has only single if statement and the content is at least 2 lines, it
should be inverted to avoid nesting and unnecessary indentation.

**Before**

```kotlin
fun iterate() {
    if (elements != null) {
        for (element in elements) {
            // ...
        }
    }
}
```

**After**

```kotlin
fun iterate() {
    if (elements == null) {
        return
    }
    for (element in elements) {
        // ...
    }
}
```

### Kotlin API consistency

Do not call API from `java.*` when there are Kotlin equivalents.

**Before**

```kotlin
import java.lang.String

val strings = java.util.ArrayList<String>()
```

**After**

```kotlin
val strings = ArrayList<String>()
```

### Objects comparison

Enforces that structural equality will always be used instead of referential
equality.

**Before**

```kotlin
if (foo === bar) {
    // ...
}
```

**After**

```kotlin
if (foo == bar) {
    // ...
}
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

### String interpolation

Do not concatenate strings because it creates a new string object every append,
use string interpolation instead.

**Before**

```kotlin
println(name + " has " + children.size + " children")
```

**After**

```kotlin
println("$name has ${children.size} children")
```

### TODO comment listing

Check for incomplete and incorrect-casing TODO comments.

**Before**

```kotlin
// todo: add tests

// fix bug
```

**After**

```kotlin
// TODO: add tests

// FIXME: fix bug
```

## Identifier

### Generics naming

Only use popular generic type names according to Oracle. Multiple generic types
declaration is ignored.

**Before**

```kotlin
class Foo<A>(a: A)

fun <X> bar(): X
```

**After**

```kotlin
class Foo<E>(a: E)

fun <N> bar(): N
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
capitalized.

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
class Foo(a: Int) {
    constructor(x: String) : this(x) { /*...*/ }

    val y = /*...*/

    init { /*...*/ }

    fun z() { /*...*/ }
}
```

**After**

```kotlin
class Foo(a: Int) {
    val y = /*...*/

    init { /*...*/ }

    constructor(x: String) : this(x) { /*...*/ }

    fun z() { /*...*/ }
}
```

### Static class position

Static classes and objects should be placed at the bottom of the class.

**Before**

```kotlin
class Foo(a: Int) {
    companion object {
        const val VALUE = /*...*/
    }

    constructor() : this(VALUE) { /*...*/ }
}
```

**After**

```kotlin
class Foo(a: Int) {
    constructor() : this(VALUE) { /*...*/ }

    companion object {
        const val VALUE = /*...*/
    }
}
```

## Whitespace

### Block comment spacing

Ensures that block comments starts and ends with a whitespace. In multiline
comments, each line after the asterisk should be indented by a whitespace.

**Before**

```kotlin
/**This is a short documentation comment.*/

/**
 *This is a documentation comment
 *on multiple lines.
 */
```

**After**

```kotlin
/** This is a short documentation comment. */

/**
 * This is a documentation comment
 * on multiple lines.
 */
```

### Block tags initial spacing

Separate block tag group from the summary with a blank line.

**Before**

```kotlin
/**
 * Returns the absolute value of the given number.
 * @param number The number to return the absolute value for.
 * @return The absolute value.
 */
fun abs(number: Int): Int
```

**After**

```kotlin
/**
 * Returns the absolute value of the given number.
 *
 * @param number The number to return the absolute value for.
 * @return The absolute value.
 */
fun abs(number: Int): Int
```

### Comment spacing

End-of-file comments should be begin with a whitespace.

**Before**

```kotlin
//This is a comment
```

**After**

```kotlin
// This is a comment
```

### Empty block wrapping

Empty blocks should not contain any other characters in between the braces.

**Before**

```kotlin
fun foo() {
}
```

**After**

```kotlin
fun foo() {}
```

### File initial wrapping

The first line of a file cannot be a blank line.

**Before**

```kotlin

package foo.bar

// ...
```

**After**

```kotlin
package foo.bar

// ...
```

### Switch cases wrapping

Prohibits empty line between switch-case entries.

**Before**

```kotlin
when (foo) {
    true -> bar()

    false -> { baz() }
}
```

**After**

```kotlin
when (foo) {
    true -> bar()
    false -> { baz() }
}
```
