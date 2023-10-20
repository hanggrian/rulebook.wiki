# Replace with structural equality

Kotlin supports referential equality `===` that checks if both objects are the
same instance. However, the same operator could easily be mistaken as the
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
