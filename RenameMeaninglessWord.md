# Remove meaningless word

Prohibits vague naming like `Utility`, `Manager`, `Helper`, etc. Only affects
declaration of classes, interfaces, and objects.

## Prefix

**Before**

```kotlin
class AbstractRocket
```

**After**

```kotlin
class Rocket
```

## Suffix

**Before**

```kotlin
class SpaceshipManager
```

**After**

```kotlin
class Spaceship
```
