Welcome to Rulebook wiki, third-party extended lint rules for Java, Groovy, and
Kotlin.

## Compatibility Table

| Rule | Ktlint | Checkstyle | CodeNarc | Rationale |
| --- | :---: | :---: | :---: | --- |
| End tag with period | &check; | &check; | &cross; | [Java: Javadoc Tool (Tag Conventions)](https://www.oracle.com/technical-resources/articles/java/javadoc-tool.html) |
| Invert if condition | &check; | &cross; | &check; | [JetBrains: Code Inspection (Invert 'if' statement to reduce nesting)](https://www.jetbrains.com/help/resharper/InvertIf.html) |
| Specify type explicitly | &check; | &cross; | &cross; | [Kotlin: Coding conventions (Coding conventions for libraries)](https://kotlinlang.org/docs/coding-conventions.html#coding-conventions-for-libraries) |
| Throw exception subclass | &check; | &check; | [&check;](https://codenarc.org/codenarc-rules-exceptions.html) | [Java: Exceptions (Throwable Class and Its Subclasses)](https://docs.oracle.com/javase/tutorial/essential/exceptions/throwing.html) |
| Use Kotlin API | &check; | &cross; | &cross; | &ndash; |
| Use structural equality | &check; | &cross; | &cross; | &ndash; |
| <small>**Naming**</small> |
| Avoid meaningless word | &check; | &check; | &check; | [Kotlin: Coding conventions (Source file names)](https://kotlinlang.org/docs/coding-conventions.html#source-file-names) |
| Capitalize first acronym letter | &check; | [&check;](https://checkstyle.sourceforge.io/checks/naming/abbreviationaswordinname.html) | &check; | [Kotlin: Coding conventions (Choose good names)](https://kotlinlang.org/docs/coding-conventions.html#choose-good-names) |
| Use common generics | &check; | &check; | &check; | [Java: Generic Types (Type Parameter Naming Conventions)](https://docs.oracle.com/javase/tutorial/java/generics/types.html) |
| <small>**Spacing**</small> |
| Add blank line before tags | &check; | [&check;](https://checkstyle.sourceforge.io/checks/javadoc/requireemptylinebeforeblocktaggroup.html) | &cross; | [Java: Javadoc Tool (Format of a Doc Comment)](https://www.oracle.com/technical-resources/articles/java/javadoc-tool.html) |
| Remove blank line between cases | &check; | &cross; | &cross; | &ndash; |
