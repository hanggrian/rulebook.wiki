Welcome to Rulebook wiki, third-party extended lint rules for JVM and Python.

## Compatibility Table

Rule | <sup>Ktlint</sup> | <sup>Checkstyle</sup> | <sup>CodeNarc</sup> | <sup>Pylint</sup> | <sup>JS</sup> | Rationale
--- | :---: | :---: | :---: | :---: | :---: | ---:
Block tag description punctuation | &check; | &check; | &ndash; | | ? | [![Rationale](https://img.shields.io/badge/Oracle-Javadoc_documentation-f80000)](https://www.oracle.com/technical-resources/articles/java/javadoc-tool.html)
Error subclass throwing | &check; | [&check;](https://checkstyle.sourceforge.io/checks/coding/illegalthrows.html) | [&check;](https://codenarc.org/codenarc-rules-exceptions.html) | [&check;](https://pylint.readthedocs.io/en/stable/user_guide/messages/warning/broad-exception-raised.html) | ? | [![Rationale](https://img.shields.io/badge/Oracle-Exceptions-f80000)](https://docs.oracle.com/javase/tutorial/essential/exceptions/throwing.html)
File size limitation | &check; | [&check;](https://checkstyle.sourceforge.io/checks/sizes/filelength.html) | [&check;](https://codenarc.org/codenarc-rules-size.html#classsize-rule) | &check; | ? | [![Rationale](https://img.shields.io/badge/Kotlin-Source_file_organization-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#source-file-organization)
Function single expression | &check; | | | | ? | [![Rationale](https://img.shields.io/badge/Kotlin-Functions-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#functions)
If statement flattening | &check; | &check; | &check; | &check; | ? | [![Rationale](https://img.shields.io/badge/JetBrains-Invert_if_statement-000)](https://www.jetbrains.com/help/resharper/InvertIf.html)
Kotlin API priority | &check; | | | | ? | [![Rationale](https://img.shields.io/badge/Personal-Unnecessary_imports-fff)](Rationales#unnecessary-imports)
Operand structural equality | &check; | | | &check; | ? | [![Rationale](https://img.shields.io/badge/Personal-Confusing_equality-fff)](Rationales#confusing-equality)
Qualifier consistency | &check; | &check; | &check; | | ? | [![Rationale](https://img.shields.io/badge/JetBrains-Redundant_qualifier_name-000)](https://www.jetbrains.com/help/inspectopedia/RemoveRedundantQualifierName.html)
String single quotation | | | | &check; | ? | [![Rationale](https://img.shields.io/badge/Google-Use_single_quotes-4285f4)](https://google.github.io/styleguide/jsguide.html#features-strings-use-single-quotes)
TODO comment styling | &check; | [&check;](https://checkstyle.sourceforge.io/checks/misc/todocomment.html) | &ndash; | &check; | ? | [![Rationale](https://img.shields.io/badge/JetBrains-TODO_comments-000)](https://www.jetbrains.com/help/idea/using-todo.html)
<sub>**Layout**</sub>
Class organization | &check; | &check; | &check; | &check; | ? | [![Rationale](https://img.shields.io/badge/Kotlin-Class_layout-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#class-layout)
Inner class position | &check; | [&check;](https://checkstyle.org/checks/design/innertypelast.html) | &check; | &check; | ? | ![Rationale](https://img.shields.io/badge/Class_layout-7f52ff)
Special function position | &check; | &check; | &check; | &check; | ? | [![Rationale](https://img.shields.io/badge/Personal-Put_overridden_methods_last-fff)](Rationales#put-overridden-methods-last)
<sub>**Naming**</sub>
Class name acronym capitalization | &check; | [&check;](https://checkstyle.sourceforge.io/checks/naming/abbreviationaswordinname.html) | &check; | &check; | ? | [![Rationale](https://img.shields.io/badge/Kotlin-Choose_good_names-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#choose-good-names)
Class name blacklisting | &check; | &check; | &check; | &check; | ? | [![Rationale](https://img.shields.io/badge/Kotlin-Source_file_names-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#source-file-names)
Generics name whitelisting | &check; | &check; | &check; | &check; | ? | [![Rationale](https://img.shields.io/badge/Oracle-Generics-f80000)](https://docs.oracle.com/javase/tutorial/java/generics/types.html)
Identifier name blacklisting | &check; | [&check;](https://checkstyle.sourceforge.io/checks/naming/illegalidentifiername.html) | &check; | [&check;](https://pylint.readthedocs.io/en/stable/user_guide/messages/convention/disallowed-name.html) | ? | [![Rationale](https://img.shields.io/badge/Personal-Descriptive_identifier-fff)](Rationales#descriptive-identifier)
<sub>**Formatting**</sub>
Block comment spacing | &check; | [&check;](https://checkstyle.sourceforge.io/checks/javadoc/javadocmissingwhitespaceafterasterisk.html) | [&check;](https://codenarc.org/codenarc-rules-comments.html#spaceaftercommentdelimiter-rule) | | ? | [![Rationale](https://img.shields.io/badge/Oracle-Javadoc_references-f80000)](https://docs.oracle.com/javase/8/docs/technotes/tools/windows/javadoc.html)
Block tag separating | &check; | [&check;](https://checkstyle.sourceforge.io/checks/javadoc/requireemptylinebeforeblocktaggroup.html) | &ndash; | | ? | [![Rationale](https://img.shields.io/badge/Kotlin-KDoc_syntax-7f52ff)](https://kotlinlang.org/docs/kotlin-doc.html#kdoc-syntax)
Comment spacing | [&check;](https://pinterest.github.io/ktlint/0.49.1/rules/standard/#comment-spacing) | &check; | &ndash; | [&check;](https://peps.python.org/pep-0008/#inline-comments) | ? | [![Rationale](https://img.shields.io/badge/Kotlin-Horizontal_whitespace-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#horizontal-whitespace)
Conditional branch joining | &check; | &check; | &cross; | &check; | ? | [![Rationale](https://img.shields.io/badge/Personal-Wrap_control_flow_branches-fff)](Rationales#wrap-control-flow-branches)
Empty block comment line joining | &check; | &check; | &ndash; | &check; | ? | [![Rationale](https://img.shields.io/badge/Google-Empty_blocks-4285f4)](https://google.github.io/styleguide/javaguide.html#s4.1.3-braces-empty-blocks)
Empty code block wrapping | &check; | &check; | &cross; | | ? | [![Rationale](https://img.shields.io/badge/Google-Vertical_whitespace-4285f4)](https://google.github.io/styleguide/jsguide.html#formatting-vertical-whitespace)
Empty comment line joining | &check; | &check; | &ndash; | &check; | ? | ![Rationale](https://img.shields.io/badge/Vertical_whitespace-4285f4)
Empty line joining | [&check;](https://pinterest.github.io/ktlint/0.49.1/rules/standard/#no-consecutive-blank-lines) | &cross; | &cross; | [&ndash;](https://peps.python.org/pep-0008/#blank-lines) | ? | ![Rationale](https://img.shields.io/badge/Vertical_whitespace-4285f4)
File initial joining | &check; | &check; | [&check;](https://codenarc.org/codenarc-rules-formatting.html#blanklinebeforepackage-rule) | &check; | ? | [![Rationale](https://img.shields.io/badge/Personal-Trim_source_file-fff)](Rationales#trim-source-file)

**Legends**

- &check;: Rule is available or natively suported by the linter
- &ndash;: Not currently implemented or conflicting with another rule
- &cross;: Not supported by the linter
- &quest;: Incubating
- Empty: Not applicable for this language
