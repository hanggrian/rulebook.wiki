# No empty line in switch case

Prohibits empty line between switch-case entries.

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
