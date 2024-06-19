### Block tag description punctuation

Description of certain block tags, if present, should end with a period.

**Before**

```kt
/**
 * @return the new size of the group
 */
fun add(num: Int): Int
```

**After**

```kt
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
>     `BlockTagDescriptionPunctuation#blockTags` | @param, @return
> </details>

### Control flow multiline bracing

Enforces the use of braces for multiline `if`, `else`, `for`, `while` and `do`
statements.

**Before**

```kt
if (foo)
    bar()
else
    baz()
```

**After**

```kt
if (foo) {
    bar()
} else {
    baz()
}
```

### Error subclass throwing

Do not throw `Exception`, `Error` or `Throwable` because it is ambiguous and
could be caught by any catch block.

**Before**

```kt
throw Exception()
```

**After**

```kt
throw IllegalStateException()
```

### File size limitation

Files should not be longer than 1.000 lines of code. If a file exceeds the
limit, it should be split into multiple files.

**Before**

```kt
fun foo() { /*...*/ }

fun bar() { /*...*/ }
```

**After**

```kt
@file:JvmName("FooBar1")

fun foo() { /*...*/ }
```

```kt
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

```kt
fun foo(): Int {
    return 1
}
```

**After**

```kt
fun foo(): Int = 1
```

### If statement flattening

If a block has only single if statement and the content is at least 2
statements, it should be inverted to avoid nesting and unnecessary indentation.

**Before**

```kt
fun foo() {
    if (true) {
        bar()
        baz()
    }
}
```

**After**

```kt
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

```kt
import java.lang.String

val foo = java.util.ArrayList<String>()
```

**After**

```kt
val foo = ArrayList<String>()
```

### Operand structural equality

Enforces that structural equality will always be used instead of referential
equality.

**Before**

```kt
if (foo === bar) {
    baz()
}
```

**After**

```kt
if (foo == bar) {
    baz()
}
```

### Qualifier consistency

Prohibits redundant qualifier, that is, a reference to a class or method that is
already declared in import statement.

**Before**

```kt
import java.io.FileInputStream

fun read(stream: java.io.FileInputStream)
```

**After**

```kt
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

```kt
// todo add tests

// FIXME: memory leak
```

**After**

```kt
// TODO add tests

// FIXME memory leak
```

### Utility class instance hiding

Utility classes should not have a public constructor to prevent instantiation.

**Before**

```java
public class Lists {
    public static List<String> of(String... elements) { /*...*/ }
}
```

**After**

```java
public class Lists {
    private Lists() {}

    public static List<String> of(String... elements) { /*...*/ }
}
```

## Layout

### Class organization

The class should be organized as follows: properties, initializer block,
constructors and methods.

**Before**

```kt
class Foo() {
    init { /*...*/ }

    constructor(x: Int) : this() { /*...*/ }

    val y = /*...*/

    fun z() { /*...*/ }
}
```

**After**

```kt
class Foo() {
    val y = /*...*/

    init { /*...*/ }

    constructor(x: Int) : this() { /*...*/ }

    fun z() { /*...*/ }
}
```

### Inner class position

Place inner classes at the end of the class.

**Before**

```kt
class Foo() {
    companion object { /*...*/ }

    constructor(x: Int) : this() { /*...*/ }
}
```

**After**

```kt
class Foo() {
    constructor(x: Int) : this() { /*...*/ }

    companion object { /*...*/ }
}
```

### Special function position

Place Object built-in methods such as `toString()`, `hashCode()` and `equals()`
at the end of the class.

**Before**

```kt
class Foo() {
    override fun toString(): String = "Foo"

    fun bar() { /*...*/ }
}
```

**After**

```kt
class Foo() {
    fun bar() { /*...*/ }

    override fun toString(): String = "Foo"
}
```

## Name

### Class name acronym capitalization

Ensures that the first letter of acronyms longer than 3 characters are always
capitalized.

**Before**

```kt
class RestAPI {
    val httpURL = "https://example.com"
}
```

**After**

```kt
class RestApi {
    val httpUrl = "https://example.com"
}
```

### Class final name blacklisting

Prohibits vague source naming in class, interface, object and files. The name of
utility classes (or files) should be the plural form of the extended class.

**Before**

```kt
interface AbstractRocket

object SpaceshipUtility
```

**After**

```kt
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
>     `rulebook_blacklist_class_final_names` | Util, Utility, Helper, Manager, Wrapper
>
>   - Checkstyle
>
>     Key | Default value
>     --- | ---
>     `ClassFinalNameBlacklisting#names` | Util, Utility, Helper, Manager, Wrapper
>
>   - CodeNarc
>
>     Key | Default value
>     --- | ---
>     `ClassFinalNameBlacklisting#names` | Util, Utility, Helper, Manager, Wrapper
>
>   - Pylint
>
>     Key | Default value
>     --- | ---
>     `rulebook-blacklist-class-final-names` | Util, Utility, Helper, Manager, Wrapper
> </details>

### Generics name whitelisting

Only use popular generic type names according to Oracle. Multiple generic types
declaration is ignored.

**Before**

```kt
class Foo<A>(a: A)

fun <X> bar(): X
```

**After**

```kt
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

```kt
val string: String

val list: List<Person>
```

**After**

```kt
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

## Whitespace

### Block comment spacing

Ensures that block comments starts and ends with a whitespace. In multiline
comments, each line after the asterisk should be indented by a whitespace.

**Before**

```kt
/**Short comment.*/
fun foo()

/**
 *Very long
 *comment.
 */
fun bar()
```

**After**

```kt
/** Short comment. */
fun foo()

/**
 * Very long
 * comment.
 */
fun bar()
```

### Block comment line trimming

Block comments should not start or end with a blank line.

**Before**

```kt
/**
 *
 * AUTHOR: John Doe
 * LICENSE: Apache 2.0
 *
 */
```

**After**

```kt
/**
 * AUTHOR: John Doe
 * LICENSE: Apache 2.0
 */
```

### Block tag initial line spacing

Separate block tag group from the summary with a blank line.

**Before**

```kt
/**
 * Returns the absolute value of the given number.
 * @param number The number to return the absolute value for.
 * @return The absolute value.
 */
fun abs(number: Int): Int
```

**After**

```kt
/**
 * Returns the absolute value of the given number.
 *
 * @param number The number to return the absolute value for.
 * @return The absolute value.
 */
fun abs(number: Int): Int
```

### Code block line trimming

Prohibits empty first and last lines in code blocks.

**Before**

```kt
fun foo() {

    if (bar) {

        baz()

    }

}
```

**After**

```kt
fun foo() {
    if (bar) {
        baz()
    }
}
```

### Comment spacing

End-of-file comments should be begin with a whitespace.

**Before**

```kt
//This is a comment
```

**After**

```kt
// This is a comment
```

### Conditional branch line wrapping

Prohibits empty line between switch-case entries.

**Before**

```kt
when (foo) {
    true -> bar()

    false -> { baz() }
}
```

**After**

```kt
when (foo) {
    true -> bar()
    false -> { baz() }
}
```

### Empty block comment line joining

Prohibits consecutive blank lines in block comments.

**Before**

```kt
/**
  * This is a
  *
  *
  * very long comment
  */
fun foo()
```

**After**

```kt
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

```kt
fun foo() {
}
```

**After**

```kt
fun foo() {}
```

### Empty comment line joining

Prohibits consecutive blank lines in comments.

**Before**

```kt
// This is a
//
//
// very long comment
```

**After**

```kt
// This is a
//
// very long comment
```

### Empty line joining

Prohibits consecutive blank lines.

**Before**

```kt
foo()


bar()
```

**After**

```kt
foo()

bar()
```

### File initial line trimming

The first line of a file cannot be a blank line.

**Before**

```kt

package foo.bar

baz()
```

**After**

```kt
package foo.bar

baz()
```
