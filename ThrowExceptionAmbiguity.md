# Throw exception ambiguity

Throwing `Exception`, `Error`, and `Throwable` require a detail message. Does
not apply to their subtypes (`IllegalStateExeption`, `StackOverflowError`, etc.)
as they are explicit enough.

**Before**:

```kotlin
fun register(student: Student) {
    if (student in studentDb) {
        throw Exception()
    }
    studentDb += student
}
```

**After**:

```kotlin
fun register(student: Student) {
    if (student in studentDb) {
        throw Exception("Already exist.")
        // or throw IllegalStateException()
    }
    studentDb += student
}
```
