Welcome to Rulebook wiki, third-party extended lint rules for Java, Groovy, and
Kotlin.

## Compatibility Table

| Rule | Ktlint | Checkstyle | CodeNarc | Rationale |
| --- | :---: | :---: | :---: | --- |
| End block tag with period | &check; | &check; | &cross; | [![Rationale](https://img.shields.io/badge/Oracle-Javadoc_Tool-f80000)](https://www.oracle.com/technical-resources/articles/java/javadoc-tool.html) |
| Invert if condition | &check; | &cross; | &check; | [![Rationale](https://img.shields.io/badge/JetBrains-Invert_If-000)](https://www.jetbrains.com/help/resharper/InvertIf.html) |
| Reduce file length | &check; | [&check;](https://checkstyle.sourceforge.io/checks/sizes/filelength.html) | [&check;](https://codenarc.org/codenarc-rules-size.html) | [![Rationale](https://img.shields.io/badge/Kotlin-Source_File_Organization-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#source-file-organization) |
| Remove redundant qualifier | &check; | &cross; | &cross; | [![Rationale](https://img.shields.io/badge/JetBrains-Redundant_Name_Qualifier-000)](https://www.jetbrains.com/help/rider/RedundantNameQualifier.html) |
| Throw narrower type | &check; | &check; | [&check;](https://codenarc.org/codenarc-rules-exceptions.html) | [![Rationale](https://img.shields.io/badge/Oracle-Exceptions-f80000)](https://docs.oracle.com/javase/tutorial/essential/exceptions/throwing.html) |
| Use expression function | &check; | &cross; | &cross; | [![Rationale](https://img.shields.io/badge/Kotlin-Functions-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#functions) |
| Use Kotlin API | &check; | &cross; | &cross; | ![Rationale](https://img.shields.io/badge/Personal-gray) |
| Use string templates | &check; | &cross; | &cross; | [![Rationale](https://img.shields.io/badge/Kotlin-Java_Migration-7f52ff)](https://kotlinlang.org/docs/java-to-kotlin-idioms-strings.html#concatenate-strings) |
| Use structural equality | &check; | &cross; | &cross; | ![Rationale](https://img.shields.io/badge/Personal-gray) |
| <sub>**Naming**</sub> |
| Avoid meaningless word | &check; | &check; | &check; | [![Rationale](https://img.shields.io/badge/Kotlin-Source_File_Names-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#source-file-names) |
| Capitalize first acronym letter | &check; | [&check;](https://checkstyle.sourceforge.io/checks/naming/abbreviationaswordinname.html) | &check; | [![Rationale](https://img.shields.io/badge/Kotlin-Choose_Good_Names-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#choose-good-names) |
| Rename uncommon generics | &check; | &check; | &check; | [![Rationale](https://img.shields.io/badge/Oracle-Generics-f80000)](https://docs.oracle.com/javase/tutorial/java/generics/types.html) |
| <sub>**Spacing**</sub> |
| Add blank line before block tags | &check; | [&check;](https://checkstyle.sourceforge.io/checks/javadoc/requireemptylinebeforeblocktaggroup.html) | &cross; | [![Rationale](https://img.shields.io/badge/Oracle-Javadoc_Tool-f80000)](https://www.oracle.com/technical-resources/articles/java/javadoc-tool.html) |
| Add space before comment | [&check;](https://pinterest.github.io/ktlint/0.49.1/rules/standard/#comment-spacing) | &check; | &cross; | [![Rationale](https://img.shields.io/badge/Kotlin-Horizontal_Whitespace﻿-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#horizontal-whitespace) |
| Remove blank line between cases | &check; | &cross; | &cross; | ![Rationale](https://img.shields.io/badge/Personal-gray) |
| Wrap empty block | &check; | &cross; | &cross; | [![Rationale](https://img.shields.io/badge/Google-Empty_Blocks-4285f4)](https://google.github.io/styleguide/javaguide.html#s4.1.3-braces-empty-blocks) |
