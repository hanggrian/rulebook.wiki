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
>   - Ktlint
>
>     Key | Default value
>     --- | ---
>     `rulebook_punctuated_block_tags` | @param, @return
>
>   - Checkstyle
>
>     Key | Default value
>     --- | ---
>     `BlockTagPunctuation#blockTags` | @param, @return
> </details>

### Exception subclass throwing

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
>   - Ktlint
>
>     Key | Default value
>     --- | ---
>     `rulebook_limit_file_size` | 1.000
>
>   - Checkstyle
>
>     Key | Default value
>     --- | ---
>     `FileLength#max` | 1.000
>
>   - CodeNarc
>
>     Key | Default value
>     --- | ---
>     `ClassSize#maxLines` | 1.000
>
>   - Pylint
>
>     Key | Default value
>     --- | ---
>     `rulebook-limit-file-size` | 1.000
> </details>

### Function single expression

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

### If statement flattening

If a block has only single if statement and the content is at least 2
statements, it should be inverted to avoid nesting and unnecessary indentation.

**Before**

```kotlin
fun foo() {
    if (true) {
        bar()
        baz()
    }
}
```

**After**

```kotlin
fun foo() {
    if (false) {
        return
    }
    bar()
    baz()
}
```

### Kotlin API priority

Do not call API from `java.*` when there are Kotlin equivalents.

**Before**

```kotlin
import java.lang.String

val foo = java.util.ArrayList<String>()
```

**After**

```kotlin
val foo = ArrayList<String>()
```

### Object structural comparison

Enforces that structural equality will always be used instead of referential
equality.

**Before**

```kotlin
if (foo === bar) {
    baz()
}
```

**After**

```kotlin
if (foo == bar) {
    baz()
}
```

### Qualifier consistency

Prohibits redundant qualifier, that is, a reference to a class or method that is
already declared in import statement.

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

### String single quotation

Unless the string contains single quotes, use single quotes for string.

**Before**

```python
print("Hello, World!")
```

**After**

```python
print('Hello, World!')
```

### TODO comment styling

TODO comment keywords should be uppercase and followed by exactly one space.

**Before**

```kotlin
// todo add tests

// FIXME: memory leak
```

**After**

```kotlin
// TODO add tests

// FIXME memory leak
```

## Organization

### Constructor position

Constructor should be placed after properties and initializer blocks, but before
methods.

**Before**

```kotlin
class Foo() {
    constructor(x: Int) : this() { /*...*/ }

    val y = /*...*/

    init { /*...*/ }

    fun z() { /*...*/ }
}
```

**After**

```kotlin
class Foo() {
    val y = /*...*/

    init { /*...*/ }

    constructor(x: Int) : this() { /*...*/ }

    fun z() { /*...*/ }
}
```

### Static class position

Static classes and objects should be placed at the bottom of the class.

**Before**

```kotlin
class Foo() {
    companion object { /*...*/ }

    constructor(x: Int) : this() { /*...*/ }
}
```

**After**

```kotlin
class Foo() {
    constructor(x: Int) : this() { /*...*/ }

    companion object { /*...*/ }
}
```

## Naming

### Class name acronym capitalization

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

### Class name blacklisting

Prohibits vague source naming in class, interface, object and files. The name of
utility classes (or files) should be the plural form of the extended class.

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
>   - Ktlint
>
>     Key | Default value
>     --- | ---
>     `rulebook_blacklist_class_names` | Util, Utility, Helper, Manager, Wrapper
>
>   - Checkstyle
>
>     Key | Default value
>     --- | ---
>     `ClassNameBlacklisting#names` | Util, Utility, Helper, Manager, Wrapper
>
>   - CodeNarc
>
>     Key | Default value
>     --- | ---
>     `ClassNameBlacklisting#names` | Util, Utility, Helper, Manager, Wrapper
>
>   - Pylint
>
>     Key | Default value
>     --- | ---
>     `rulebook-blacklist-class-names` | Util, Utility, Helper, Manager, Wrapper
> </details>

### Generics name whitelisting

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
>   - Ktlint
>
>     Key | Default value
>     --- | ---
>     `rulebook_whitelist_generics_names` | E, K, N, T, V
>
>   - Checkstyle
>
>     Key | Default value
>     --- | ---
>     `GenericsNameWhitelisting#names` | E, K, N, T, V
>
>   - CodeNarc
>
>     Key | Default value
>     --- | ---
>     `GenericsNameWhitelisting#names` | E, K, N, T, V
>
>   - Pylint
>
>     Key | Default value
>     --- | ---
>     `rulebook-whitelist-generics-names` | E, K, N, T, V
> </details>

### Identifier name blacklisting

Prohibits vague names of properties (fields), parameters and local variables.
The name of the identifier should be descriptive and meaningful.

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

> <details>
>   <summary>Configurations</summary>
>
>   - Ktlint
>
>     Key | Default value
>     --- | ---
>     `rulebook_blacklist_identifier_names` | boolean, byte, char, double, float, int, long, short, string, list, set, map
>
>   - Checkstyle
>
>     Key | Default value
>     --- | ---
>     `IllegalIdentifierName#format` | integer, string, list, set, map
>
>   - CodeNarc
>
>     Key | Default value
>     --- | ---
>     `IdentifierNameBlacklisting#names` | integer, string, list, set, map
>
>   - Pylint
>
>     Key | Default value
>     --- | ---
>     `bad-names` | integer, string
> </details>

## Formatting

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

### Block tag separating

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

### Empty block comment line joining

Prohibits consecutive blank lines in block comments.

**Before**

```kotlin
/**
  * This is a
  *
  *
  * very long comment
  */
fun foo()
```

**After**

```kotlin
/**
  * This is a
  *
  * very long comment
  */
fun foo()
```

### Empty code block wrapping

Empty code blocks should not contain any other characters in between the braces.

**Before**

```kotlin
fun foo() {
}
```

**After**

```kotlin
fun foo() {}
```

### Empty comment line joining

Prohibits consecutive blank lines in comments.

**Before**

```kotlin
// This is a
//
//
// very long comment
```

**After**

```kotlin
// This is a
//
// very long comment
```

### Empty line joining

Prohibits consecutive blank lines.

**Before**

```kotlin
foo()


bar()
```

**After**

```kotlin
foo()

bar()
```

### File initial joining

The first line of a file cannot be a blank line.

**Before**

```kotlin

package foo.bar

baz()
```

**After**

```kotlin
package foo.bar

baz()
```

### Switch case joining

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
