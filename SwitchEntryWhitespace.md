# Switch entry whitespace

Prohibits empty line in switch statement.

**Before**:

```kotlin
when (oldPassword) {
    newPassword -> resetPassword()

    else -> close()
}
```

**After**:

```kotlin
when (oldPassword) {
    newPassword -> resetPassword()
    else -> close()
}
```
