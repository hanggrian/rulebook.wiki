Welcome to Rulebook wiki, third-party extended lint rules for Java, Groovy, and
Kotlin.

## Compatibility Table

| Rule | Ktlint | Checkstyle | CodeNarc | Rationale |
| --- | :---: | :---: | :---: | --- |
| End sentence with period | &check; | &check; | &cross; | [![Rationale](https://img.shields.io/badge/Oracle-Javadoc_Tool-f80000)](https://www.oracle.com/technical-resources/articles/java/javadoc-tool.html) |
| Invert if condition | &check; | &cross; | &check; | [![Rationale](https://img.shields.io/badge/JetBrains-Code_Inspection-000)](https://www.jetbrains.com/help/resharper/InvertIf.html) |
| Remove redundant qualifier | &check; | &check; | &check; | [![Rationale](https://img.shields.io/badge/JetBrains-Code_Inspection-000)](https://www.jetbrains.com/help/rider/RedundantNameQualifier.html) |
| Specify access explicitly | &check; | &cross; | &cross; | [![Rationale](https://img.shields.io/badge/Kotlin-Library_Conventions-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#coding-conventions-for-libraries) |
| Specify type explicitly | &check; | &cross; | &cross; | [![Rationale](https://img.shields.io/badge/Kotlin-Library_Conventions-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#coding-conventions-for-libraries) |
| Throw exception subclass | &check; | &check; | [&check;](https://codenarc.org/codenarc-rules-exceptions.html) | [![Rationale](https://img.shields.io/badge/Oracle-Exceptions-f80000)](https://docs.oracle.com/javase/tutorial/essential/exceptions/throwing.html) |
| Use Kotlin API | &check; | &cross; | &cross; | ![Rationale](https://img.shields.io/badge/Personal-gray) |
| Use structural equality | &check; | &cross; | &cross; | ![Rationale](https://img.shields.io/badge/Personal-gray) |
| <small>**Naming**</small> |
| Avoid meaningless word | &check; | &check; | &check; | [![Rationale](https://img.shields.io/badge/Kotlin-Source_File_Names-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#source-file-names) |
| Capitalize first acronym letter | &check; | [&check;](https://checkstyle.sourceforge.io/checks/naming/abbreviationaswordinname.html) | &check; | [![Rationale](https://img.shields.io/badge/Kotlin-Choose_Good_Names-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#choose-good-names) |
| Use common generics | &check; | &check; | &check; | [![Rationale](https://img.shields.io/badge/Oracle-Generics-f80000)](https://docs.oracle.com/javase/tutorial/java/generics/types.html) |
| <small>**Spacing**</small> |
| Add blank line before tags | &check; | [&check;](https://checkstyle.sourceforge.io/checks/javadoc/requireemptylinebeforeblocktaggroup.html) | &cross; | [![Rationale](https://img.shields.io/badge/Oracle-Javadoc_Tool-f80000)](https://www.oracle.com/technical-resources/articles/java/javadoc-tool.html) |
| Remove blank line between cases | &check; | &cross; | &cross; | ![Rationale](https://img.shields.io/badge/Personal-gray) |
