# Switch Entry Whitespace

Prohibits empty line in switch-case statement.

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
