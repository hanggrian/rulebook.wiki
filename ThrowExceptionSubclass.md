# Throw exception subclass

Prohibits the throwing of `Exception`, `Error`, and `Throwable`. Instead, use
[subclasses](https://docs.oracle.com/javase/tutorial/essential/exceptions/throwing.html)
like `IllegalStateExeption`, `StackOverflowError`, etc.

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
