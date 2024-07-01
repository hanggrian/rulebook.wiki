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
fun create(article: Article): Int { /*...*/ }

fun read(articleId: Int): Article { /*...*/ }

fun update(articleId: Int, article: Article) { /*...*/ }

fun delete(articleId: Int) { /*...*/ }
```

**After**

```kt
@file:JvmName("ArticleCrud1")

fun create(article: Article): Int { /*...*/ }

fun read(articleId: Int): Article { /*...*/ }
```

```kt
@file:JvmName("ArticleCrud2")

fun update(articleId: Int, article: Article) { /*...*/ }

fun delete(articleId: Int) { /*...*/ }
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

### If statement flattening

If a block has only single if statement and the content is at least 2
statements, it should be inverted to avoid nesting and unnecessary indentation.

**Before**

```kt
fun login(user: User) {
    if (!isLoggedIn(user)) {
        updateProfile(user)
        displayDashboard()
    }
}
```

**After**

```kt
fun login(user: User) {
    if (isLoggedIn(user)) {
        return
    }
    updateProfile(user)
    displayDashboard()
}
```

### Kotlin API priority

Do not call API from `java.*` when there are Kotlin equivalents.

**Before**

```kt
import java.lang.String

val names = java.util.ArrayList<String>()
```

**After**

```kt
val names = ArrayList<String>()
```

### Multiline assignment breaking

Assignments that span multiple lines should be broken after the operator.

**Before**

```kt
val message = buildString {
    append("Hello, ")
    append("World!")
}
```

**After**

```kt
val message =
    buildString {
        append("Hello, ")
        append("World!")
    }
```

### Multiline collection comma trailing

Insert trailing comma in multiline collection declarations.

**Before**

```kt
val names =
    listOf(
        "Alice",
        "Bob"
    )
```

**After**

```kt
val names =
    listOf(
        "Alice",
        "Bob",
    )
```

### Multiline control flow bracing

Enforces the use of braces for multiline `if`, `else`, `for`, `while` and `do`
statements.

**Before**

```kt
if (validateCart(cart))
    processPayment(credentials)
else
    showError()
```

**After**

```kt
if (validateCart(cart)) {
    processPayment(credentials)
} else {
    showError()
}
```

### Multiline parameter comma trailing

Insert trailing comma in multiline parameter declarations. This rule applies to
both declaration and invocation sites.

**Before**

```kt
fun checkInventory(
    item: String,
    quantity: Int
)
```

**After**

```kt
fun checkInventory(
    item: String,
    quantity: Int,
)
```

### Operand structural equality

Enforces that structural equality will always be used instead of referential
equality.

**Before**

```kt
if (existingOrder === newOrder) {
    cancelOrder(existingOrder)
}
```

**After**

```kt
if (existingOrder == newOrder) {
    cancelOrder(existingOrder)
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

### Single statement declaration

Do not join statements in a single line.

**Before**

```kt
val x = 0; val y = 0
```

**After**

```kt
val x = 0
val y = 0
```

### String single quotation

Unless the string contains single quotes, use single quotes for string.

**Before**

```py
print("Hello, World!")
```

**After**

```py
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

### Utility class constructor hiding

Utility classes should not have a public constructor to prevent instantiation.

**Before**

```java
public class Lists {
    public static List<String> of(String... elements) {
        return Arrays.asList(elements);
    }
}
```

**After**

```java
public class Lists {
    private Lists() {}

    public static List<String> of(String... elements) {
        return Arrays.asList(elements);
    }
}
```

## Layout

### Class organization

The class should be organized as follows: properties, initializer block,
constructors and methods.

**Before**

```kt
class Car(brand: String, model: String): Vehicle {
    init {
        log("Car created")
    }

    constructor(brand: String) : this(brand, "Unknown")

    override val wheels = 4

    fun start() {
        log("Car started")
    }
}
```

**After**

```kt
class Car(brand: String, model: String): Vehicle {
    override val wheels = 4

    init {
        log("Car created")
    }

    constructor(brand: String) : this(brand, "Unknown")

    fun start() {
        log("Car started")
    }
}
```

### Inner class position

Place inner classes at the end of the class.

**Before**

```kt
class Article(title: String, content: String, author: Author) {
    class Author(name: String, email: String)

    constructor(content: String, author: Author) : this("untitled", content, author)
}
```

**After**

```kt
class Article(title: String, content: String, author: Author) {
    constructor(content: String, author: Author) : this("untitled", content, author)

    class Author(name: String, email: String)
}
```

### Special function position

Place Object built-in methods such as `toString()`, `hashCode()` and `equals()`
at the end of the class.

**Before**

```kt
class Notification(val message: String) {
    override fun toString(): String = "$id: $message"

    val id: Int = randomize()
}
```

**After**

```kt
class Notification(val message: String) {
    val id: Int = randomize()

    override fun toString(): String = "$id: $message"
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
class Box<A>(a: A) {
    var value = a
}
```

**After**

```kt
class Box<T>(t: T) {
    var value = t
}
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
/**Pass on user behavior.*/
fun report()
```

**After**

```kt
/** Pass on user behavior. */
fun report()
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
override fun onReceive(message: String?) {

    if (message != null) {
        messages += message

    }
}
```

**After**

```kt
override fun onReceive(message: String?) {
    if (message != null) {
        messages += message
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
when {
    event.date > now -> createEvent(event)

    else -> throw IllegalStateException()
}
```

**After**

```kt
when {
    event.date > now -> createEvent(event)
    else -> throw IllegalStateException()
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
```

**After**

```kt
/**
  * This is a
  *
  * very long comment
  */
```

### Empty code block wrapping

Empty code blocks should not contain any other characters in between the braces.

**Before**

```kt
fun main() {
}
```

**After**

```kt
fun main() {}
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
val name = "Alice"
val age = 30


val user = User(name, age)
```

**After**

```kt
val name = "Alice"
val age = 30

val user = User(name, age)
```

### File initial line trimming

The first line of a file cannot be a blank line.

**Before**

```kt

package com.test

fun test() {}
```

**After**

```kt
package com.test

fun test() {}
```
