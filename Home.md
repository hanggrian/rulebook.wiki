Welcome to Rulebook wiki, third-party extended lint rules for Java, Groovy, and
Kotlin.

## Compatibility Table

| Rule | Ktlint | Checkstyle | CodeNarc | Rationale |
| --- | :---: | :---: | :---: | --- |
| Block tag punctuation | &check; | &check; | &cross; | [![Rationale](https://img.shields.io/badge/Oracle-Javadoc_documentation-f80000)](https://www.oracle.com/technical-resources/articles/java/javadoc-tool.html) |
| Exception throwing | &check; | [&check;](https://checkstyle.sourceforge.io/checks/coding/illegalthrows.html) | [&check;](https://codenarc.org/codenarc-rules-exceptions.html) | [![Rationale](https://img.shields.io/badge/Oracle-Exceptions-f80000)](https://docs.oracle.com/javase/tutorial/essential/exceptions/throwing.html) |
| File size limitation | &check; | [&check;](https://checkstyle.sourceforge.io/checks/sizes/filelength.html) | [&check;](https://codenarc.org/codenarc-rules-size.html#classsize-rule) | [![Rationale](https://img.shields.io/badge/Kotlin-Source_file_organization-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#source-file-organization) |
| Function expression | &check; | &cross; | &cross; | [![Rationale](https://img.shields.io/badge/Kotlin-Functions-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#functions) |
| If statement nesting | &check; | &cross; | &check; | [![Rationale](https://img.shields.io/badge/JetBrains-Invert_if_statement-000)](https://www.jetbrains.com/help/resharper/InvertIf.html) |
| Kotlin API consistency | &check; | &cross; | &cross; | [![Rationale](https://img.shields.io/badge/Personal-Unnecessary_imports-fff)](Rationales#unnecessary-imports) |
| Objects comparison | &check; | &cross; | &cross; | [![Rationale](https://img.shields.io/badge/Personal-Confusing_equality-fff)](Rationales#confusing-equality) |
| Qualifier redundancy | &check; | &cross; | &cross; | [![Rationale](https://img.shields.io/badge/JetBrains-Redundant_name_qualifier-000)](https://www.jetbrains.com/help/rider/RedundantNameQualifier.html) |
| String interpolation | &check; | &cross; | &cross; | [![Rationale](https://img.shields.io/badge/Kotlin-Strings-7f52ff)](https://kotlinlang.org/docs/strings.html) |
| TODO comment formatting | &check; | [&check;](https://checkstyle.sourceforge.io/checks/misc/todocomment.html) | &cross; | [![Rationale](https://img.shields.io/badge/JetBrains-TODO_comments-000)](https://www.jetbrains.com/help/idea/using-todo.html) |
| <sub>**Identifier**</sub> |
| Generics naming | &check; | &check; | &check; | [![Rationale](https://img.shields.io/badge/Oracle-Generics-f80000)](https://docs.oracle.com/javase/tutorial/java/generics/types.html) |
| Property idiomatic naming | &check; | &check; | &check; | [![Rationale](https://img.shields.io/badge/Personal-Descriptive_identifier-fff)](Rationales#descriptive-identifier) |
| Source acronym capitalization | &check; | [&check;](https://checkstyle.sourceforge.io/checks/naming/abbreviationaswordinname.html) | &check; | [![Rationale](https://img.shields.io/badge/Kotlin-Choose_good_names-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#choose-good-names) |
| Source word meaning | &check; | &check; | &check; | [![Rationale](https://img.shields.io/badge/Kotlin-Source_file_names-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#source-file-names) |
| <sub>**Layout**</sub> |
| Constructor position | &check; | &check; | &check; | [![Rationale](https://img.shields.io/badge/Kotlin-Class_layout-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#class-layout) |
| Static class position | &check; | &check; | &check; | [![Rationale](https://img.shields.io/badge/Kotlin-Class_layout-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#class-layout) |
| <sub>**Whitespace**</sub> |
| Block comment spacing | &check; | [&check;](https://checkstyle.sourceforge.io/checks/javadoc/javadocmissingwhitespaceafterasterisk.html) | [&check;](https://codenarc.org/codenarc-rules-comments.html#spaceaftercommentdelimiter-rule) | [![Rationale](https://img.shields.io/badge/Oracle-Javadoc_references-f80000)](https://docs.oracle.com/javase/8/docs/technotes/tools/windows/javadoc.html) |
| Block tags initial spacing | &check; | [&check;](https://checkstyle.sourceforge.io/checks/javadoc/requireemptylinebeforeblocktaggroup.html) | &cross; | [![Rationale](https://img.shields.io/badge/Kotlin-KDoc_syntax-7f52ff)](https://kotlinlang.org/docs/kotlin-doc.html#kdoc-syntax) |
| Comment spacing | [&check;](https://pinterest.github.io/ktlint/0.49.1/rules/standard/#comment-spacing) | &check; | &cross; | [![Rationale](https://img.shields.io/badge/Kotlin-Horizontal_whitespace-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#horizontal-whitespace) |
| Empty block wrapping | &check; | &cross; | &cross; | [![Rationale](https://img.shields.io/badge/Google-Empty_blocks-4285f4)](https://google.github.io/styleguide/javaguide.html#s4.1.3-braces-empty-blocks) |
| File initial wrapping | &check; | &cross; | [&check;](https://codenarc.org/codenarc-rules-formatting.html#blanklinebeforepackage-rule) | [![Rationale](https://img.shields.io/badge/Personal-Trim_source_file-fff)](Rationales#trim-source-file) |
| Switch statement wrapping | &check; | &cross; | &cross; | [![Rationale](https://img.shields.io/badge/Personal-Wrap_control_flow_branches-fff)](Rationales#wrap-control-flow-branches) |
