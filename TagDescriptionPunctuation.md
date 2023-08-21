# Tag Description Punctuation

Description of certain tags, if present, is in form of a sentence. Therefore,
must have one of end punctuations `.`, `!`, or `?`.

**Before**:

```kotlin
/**
 * @param message a simple text
 */
fun send(message: String)
```

**After**:

```kotlin
/**
 * @param message a simple text.
 */
fun send(message: String)
```
