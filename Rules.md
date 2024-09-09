### Block tag punctuation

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
>     `rulebook_punctuated_block_tags` | @constructor, @receiver, @property, @param, @return
>
>   - Checkstyle
>
>     Key | Default value
>     --- | ---
>     `BlockTagPunctuation#blockTags` | @param, @return
> </details>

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

### Kotlin contract function inlining

All Kotlin contract functions should be have `inline` modifier. Without the
modifier, user cannot assign a global variable within the code block.

**Before**

```kt
fun require(condition: Boolean) {
    kotlin.contract
}
```

### Kotlin type priority

Do not use types from `java.*` when there are Kotlin equivalents.

**Before**

```kt
import java.lang.String

val names = java.util.ArrayList<String>()
```

**After**

```kt
val names = ArrayList<String>()
```

### Null structural equality

Use structural equality when comparing object to a null value.

**Before**

```kt
instance.takeUnless { it === null }
```

**After**

```kt
instance.takeUnless { it == null }
```

### Qualifier consistency

Prohibits redundant qualifier, that is, a reference to a class or method that is
already declared in import statement.

**Before**

```java
import java.io.FileInputStream;

public void read(stream: java.io.FileInputStream) {
   use(stream);
}
```

**After**

```java
import java.io.FileInputStream;

public void read(stream: FileInputStream) {
   use(stream);
}
```

### String single quotation

Unless the string contains a single quote, use single quotes for string.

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

### Trailing comma insertion

Put trailing comma in the last element of multiline declaration and invocation
sites.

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

### Utility class instance hiding

Utility classes should have a final modifier and a private constructor to
prevent instantiation.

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
public final class Lists {
    private Lists() {}

    public static List<String> of(String... elements) {
        return Arrays.asList(elements);
    }
}
```

## Error

### Exception extending

Use `Exception` as superclass of custom exceptions. Most applications should not
extend `Error` or `Throwable`.

**Before**

```kt
class ConfigurationException : Throwable()
```

**After**

```kt
class ConfigurationException : Exception()
```

### Exception subclass catching

Catch specific exception subclass instead of the generic `Throwable`,
`Exception` or `Error`.

**Before**

```java
try {
    unsafeOperation();
} catch (Throwable e) {
    e.printStackTrace();
}
```

**After**

```java
try {
    unsafeOperation();
} catch (IOException | SQLException e) {
    e.printStackTrace();
}
```

### Exception subclass throwing

Throw a narrower exception type instead of `Exception`, `Error` or `Throwable`.

**Before**

```kt
throw Exception()
```

**After**

```kt
throw IllegalStateException()
```

## Fold

### Assignment wrapping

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

### Elvis wrapping

In a multiline statement, the elvis operator should be separated into a new line
instead of trailing the statement.

**Before**

```kt
val name =
    user.name
        .takeIf { it.isNotBlank() } ?: "Unknown"
```

**After**

```kt
val name =
    user.name
        .takeIf { it.isNotBlank() }
        ?: "Unknown"
```

### Empty code block unwrapping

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

### Infix call wrapping

When breaking an infix function call, the operator should be placed at the end
of the line.

**Before**

```kt
val ages =
    mapOf(
        "Alice"
            to 25,
        "Bob"
            to 30,
    )
```

**After**

```kt
val ages =
    mapOf(
        "Alice" to
            25,
        "Bob" to
            30,
    )
```

### Lambda wrapping

When breaking a multiline lambda expression, the arrow should be placed at the
end of the line.

**Before**

```java
int sum =
    IntStream
        .range(0, 10)
        .map(
          i -> i
            * 2
        ).sum();
```

**After**

```java
int sum =
    IntStream
        .range(0, 10)
        .map(
            i ->
              i * 2
        ).sum();
```

### Parameter wrapping

When breaking a multiline parameter list, each parameter should be placed on a
new line.

**Before**

```kt
fun createUser(
    name: String, email: String, age: Int
)
```

**After**

```kt
fun createUser(
    name: String,
    email: String,
    age: Int,
)
```

### Statement wrapping

Compound statements are not allowed.

**Before**

```kt
val x = 0; val y = 0
```

**After**

```kt
val x = 0
val y = 0
```

## Flow

### Control flow bracing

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

### Default denesting

If every branch of a switch statement has a return or throw statement, the
default branch can be lifted.

**Before**

```kt
fun park(car: Car) {
    when {
        car.isMoving() -> throw IllegalStateException()
        car.isParked() -> return
        else -> findParking(car)
    }
}
```

**After**

```kt
fun park(car: Car) {
    when {
        car.isMoving() -> throw IllegalStateException()
        car.isParked() -> return
    }
    findParking(car)
}
```

### Else denesting

When every if and else-if block has a return or throw statement, the else block
can be lifted.

**Before**

```kt
fun park(car: Car) {
    if (car.isMoving()) {
        throw IllegalStateException()
    } else if (car.isParked()) {
        return
    } else {
        findParking(car)
    }
}
```

**After**

```kt
fun park(car: Car) {
    if (car.isMoving()) {
        throw IllegalStateException()
    } else if (car.isParked()) {
        return
    }
    findParking(car)
}
```

### If-else denesting

If a block ends with single if statement and the content is at least 2
statements, it should be inverted to avoid nesting and unnecessary indentation.

**Before**

```kt
fun login(user: User) {
    if (user.isValid()) {
        if (!isLoggedIn(user)) {
            updateProfile(user)
            displayDashboard()
        }
    }
}
```

**After**

```kt
fun login(user: User) {
    if (!user.isValid()) {
        return
    }
    if (isLoggedIn(user)) {
        return
    }
    updateProfile(user)
    displayDashboard()
}
```

### Switch-case branching

If a switch statement has single branch, it should be replaced with an if
statement.

**Before**

```kt
when (token) {
    is Token.ValueToken -> callback(token)
}
```

**After**

```kt
if (token is Token.ValueToken) {
    callback(token)
}
```

## Layout

### Block tag ordering

Block tags should be ordered in the following sequence: `@constructor`,
`@receiver`, `@param`, `@property`, `@return`, `@throws`, `@see`.

**Before**

```kt
/**
 * @see User
 * @return The user object.
 * @param name The name of the user.
 */
fun createUser(name: String): User
```

**After**

```kt
/**
 * @param name The name of the user.
 * @return The user object.
 * @see User
 */
fun createUser(name: String): User
```

### Class member ordering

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

### Overload function position

Place overloaded functions next to each other.

**Before**

```kt
fun sum(a: Int, b: Int): Int = a + b

fun times(a: Int, b: Int): Int = a * b

fun sum(a: Int, b: Int, c: Int): Int = a + b + c
```

**After**

```kt
fun sum(a: Int, b: Int): Int = a + b

fun sum(a: Int, b: Int, c: Int): Int = a + b + c

fun times(a: Int, b: Int): Int = a * b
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

### Class final name disallowing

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
>     `rulebook_disallowed_class_final_names` | Util, Utility, Helper, Manager, Wrapper
>
>   - Checkstyle
>
>     Key | Default value
>     --- | ---
>     `ClassFinalNameDisallowing#names` | Util, Utility, Helper, Manager, Wrapper
>
>   - CodeNarc
>
>     Key | Default value
>     --- | ---
>     `ClassFinalNameDisallowing#names` | Util, Utility, Helper, Manager, Wrapper
>
>   - Pylint
>
>     Key | Default value
>     --- | ---
>     `rulebook-disallowed-class-final-names` | Util, Utility, Helper, Manager, Wrapper
> </details>

### Generics name allowing

Only use common generic type names according to Oracle. Multiple generic types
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
>     `rulebook_allowed_generics_names` | E, K, N, T, V
>
>   - Checkstyle
>
>     Key | Default value
>     --- | ---
>     `GenericsNameAllowing#names` | E, K, N, T, V
>
>   - CodeNarc
>
>     Key | Default value
>     --- | ---
>     `GenericsNameAllowing#names` | E, K, N, T, V
>
>   - Pylint
>
>     Key | Default value
>     --- | ---
>     `rulebook-allowed-generics-names` | E, K, N, T, V
> </details>

### Identifier name disallowing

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
>     `rulebook_disallowed_identifier_names` | any, boolean, byte, char, double, float, int, integer, long, short, string, booleans, bytes, chars, doubles, floats, ints, integers, longs, shorts
>
>   - Checkstyle
>
>     Key | Default value
>     --- | ---
>     `IllegalIdentifierName#format` | object, integer, string, integers, strings
>
>   - CodeNarc
>
>     Key | Default value
>     --- | ---
>     `IdentifierNameDisallowing#names` | object, integer, string, integers, strings
>
>   - Pylint
>
>     Key | Default value
>     --- | ---
>     `bad-names` | object, integer, string, integers, strings
> </details>

### Kotlin property name interoperability

Kotlin field definitions that are Boolean types should be prefixed with `is`.
Otherwise, the compiler will generate a getter method with `get` prefix.

**Before**

```kt
val active: Boolean // translates to getActive()
```

**After**

```kt
val isActive: Boolean // translates to isActive()
```

## Whitespace

### Block comment line joining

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

### Case line joining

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

### Comment line joining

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

### Comment line trimming

Prohibits empty first and last lines in EOL comments.

**Before**

```kt
//
// This is a
// multiline comment
//
```

**After**

```kt
// This is a
// multiline comment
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

### Member line spacing

Class, function and property declarations should be separated by a blank line.

**Before**

```kt
interface Vehicle {
    fun start() {}
    fun stop() {}
}
```

**After**

```kt
interface Vehicle {
    fun start() {}

    fun stop() {}
}
```
