# Class body starting whitespace

If a class has a content and its declaration is multiline, the first line of the
content should be an empty line. Otherwise, do not put empty line on single line
class declaration. This rule affects all class-like objects
(`class`, `interface`, etc.).

## Single-line declaration

**Before**:

```kotlin
class ListNode(val value: Any) {

    lateinit var next: ListNode
}
```

**After**:

```kotlin
class ListNode(val value: Any) {
    lateinit var next: ListNode
}
```

## Multi-line declaration

**Before**:

```kotlin
class TreeNode(
    val value: Any,
    val left: TreeNode,
    val right: TreeNode
) {
    val size: Int get() = 1 + left.size + right.size
}
```

**After**:

```kotlin
class TreeNode(
    val root: TreeNode,
    val left: TreeNode,
    val right: TreeNode
) {

    val size: Int get() = 1 + left.size + right.size
}
```
