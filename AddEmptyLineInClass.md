# Add empty line in class

If a class has a content and its declaration is multiline, the first line of the
content should be an empty line.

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
