Welcome to Rulebook wiki, third-party extended lint rules for Java, Groovy, and
Kotlin.

## Compatibility Table

| Rule | Ktlint | Checkstyle | CodeNarc | Rationale |
| --- | :---: | :---: | :---: | --- |
| Block tag punctuation | &check; | &check; | &cross; | [![Rationale](https://img.shields.io/badge/Oracle-Javadoc_Tool-f80000)](https://www.oracle.com/technical-resources/articles/java/javadoc-tool.html) |
| Exception throwing | &check; | &check; | [&check;](https://codenarc.org/codenarc-rules-exceptions.html) | [![Rationale](https://img.shields.io/badge/Oracle-Exceptions-f80000)](https://docs.oracle.com/javase/tutorial/essential/exceptions/throwing.html) |
| File sizing | &check; | [&check;](https://checkstyle.sourceforge.io/checks/sizes/filelength.html) | [&check;](https://codenarc.org/codenarc-rules-size.html) | [![Rationale](https://img.shields.io/badge/Kotlin-Source_File_Organization-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#source-file-organization) |
| Function expression | &check; | &cross; | &cross; | [![Rationale](https://img.shields.io/badge/Kotlin-Functions-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#functions) |
| If statement nesting | &check; | &cross; | &check; | [![Rationale](https://img.shields.io/badge/JetBrains-Invert_If-000)](https://www.jetbrains.com/help/resharper/InvertIf.html) |
| Java API usage | &check; | &cross; | &cross; | ![Rationale](https://img.shields.io/badge/Personal-gray) |
| Objects comparison | &check; | &cross; | &cross; | ![Rationale](https://img.shields.io/badge/Personal-gray) |
| String interpolation | &check; | &cross; | &cross; | [![Rationale](https://img.shields.io/badge/Kotlin-Java_Migration-7f52ff)](https://kotlinlang.org/docs/java-to-kotlin-idioms-strings.html#concatenate-strings) |
| Qualifier redundancy | &check; | &cross; | &cross; | [![Rationale](https://img.shields.io/badge/JetBrains-Redundant_Name_Qualifier-000)](https://www.jetbrains.com/help/rider/RedundantNameQualifier.html) |
| <sub>**Identifier**</sub> |
| Acronym capitalization | &check; | [&check;](https://checkstyle.sourceforge.io/checks/naming/abbreviationaswordinname.html) | &check; | [![Rationale](https://img.shields.io/badge/Kotlin-Choose_Good_Names-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#choose-good-names) |
| Generics naming | &check; | &check; | &check; | [![Rationale](https://img.shields.io/badge/Oracle-Generics-f80000)](https://docs.oracle.com/javase/tutorial/java/generics/types.html) |
| Word meaning | &check; | &check; | &check; | [![Rationale](https://img.shields.io/badge/Kotlin-Source_File_Names-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#source-file-names) |
| <sub>**Layout**</sub> |
| Constructor position | &check; | &check; | &check; | [![Rationale](https://img.shields.io/badge/Kotlin-Class_Layout-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#class-layout) |
| Static initializer position | &check; | &check; | &check; | [![Rationale](https://img.shields.io/badge/Kotlin-Class_Layout-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#class-layout) |
| <sub>**Whitespace**</sub> |
| Block comment spacing | &check; | [&check;](https://checkstyle.sourceforge.io/checks/javadoc/requireemptylinebeforeblocktaggroup.html) | &cross; | [![Rationale](https://img.shields.io/badge/Oracle-Javadoc_Tool-f80000)](https://www.oracle.com/technical-resources/articles/java/javadoc-tool.html) |
| Comment spacing | [&check;](https://pinterest.github.io/ktlint/0.49.1/rules/standard/#comment-spacing) | &check; | &cross; | [![Rationale](https://img.shields.io/badge/Kotlin-Horizontal_Whitespace﻿-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#horizontal-whitespace) |
| Empty block wrapping | &check; | &cross; | &cross; | [![Rationale](https://img.shields.io/badge/Google-Empty_Blocks-4285f4)](https://google.github.io/styleguide/javaguide.html#s4.1.3-braces-empty-blocks) |
| Switch cases spacing | &check; | &cross; | &cross; | ![Rationale](https://img.shields.io/badge/Personal-gray) |
