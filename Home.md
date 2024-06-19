Welcome to Rulebook wiki, third-party extended lint rules for JVM and Python.

## Compatibility Table

Rule | <sup>Ktlint</sup> | <sup>Checkstyle</sup> | <sup>CodeNarc</sup> | <sup>Pylint</sup> | <sup>JS</sup> | Rationale
--- | :---: | :---: | :---: | :---: | :---: | ---:
Block tag description punctuation | &check; | &check; | &ndash; | | ? | [![Rationale](https://img.shields.io/badge/Oracle-Javadoc_documentation-f80000)](https://www.oracle.com/technical-resources/articles/java/javadoc-tool.html)
Control flow multiline bracing | [&check;](https://pinterest.github.io/ktlint/0.49.1/rules/standard/#multiline-if-else)[&check;](https://pinterest.github.io/ktlint/1.1.1/rules/experimental/#multiline-loop) | &check; | [&check;](https://codenarc.org/codenarc-rules-braces.html#ifstatementbraces-rule)[&check;](https://codenarc.org/codenarc-rules-braces.html#forstatementbraces-rule)[&check;](https://codenarc.org/codenarc-rules-braces.html#whilestatementbraces-rule) | | ? | [![Rationale](https://img.shields.io/badge/Google-Use_of_optional_braces-4285f4)](https://google.github.io/styleguide/javaguide.html#s4.1.1-braces-always-used)
Error subclass throwing | &check; | [&check;](https://checkstyle.sourceforge.io/checks/coding/illegalthrows.html) | [&check;](https://codenarc.org/codenarc-rules-exceptions.html#throwerror-rule)[&check;](https://codenarc.org/codenarc-rules-exceptions.html#throwexception-rule)[&check;](https://codenarc.org/codenarc-rules-exceptions.html#throwthrowable-rule) | [&check;](https://pylint.readthedocs.io/en/stable/user_guide/messages/warning/broad-exception-raised.html) | ? | [![Rationale](https://img.shields.io/badge/Oracle-Exceptions-f80000)](https://docs.oracle.com/javase/tutorial/essential/exceptions/throwing.html)
File size limitation | &check; | [&check;](https://checkstyle.sourceforge.io/checks/sizes/filelength.html) | [&check;](https://codenarc.org/codenarc-rules-size.html#classsize-rule) | &check; | ? | [![Rationale](https://img.shields.io/badge/Kotlin-Source_file_organization-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#source-file-organization)
Function single expression | &check; | | | | ? | [![Rationale](https://img.shields.io/badge/Kotlin-Functions-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#functions)
If statement flattening | &check; | &check; | &check; | &check; | ? | [![Rationale](https://img.shields.io/badge/JetBrains-Invert_if_statement-000)](https://www.jetbrains.com/help/resharper/InvertIf.html)
Kotlin API priority | &check; | | | | ? | [![Rationale](https://img.shields.io/badge/Personal-Unnecessary_imports-fff)](Rationales#unnecessary-imports)
Operand structural equality | &check; | | | &check; | ? | [![Rationale](https://img.shields.io/badge/Personal-Confusing_equality-fff)](Rationales#confusing-equality)
Qualifier consistency | &check; | &check; | &check; | | ? | [![Rationale](https://img.shields.io/badge/JetBrains-Redundant_qualifier_name-000)](https://www.jetbrains.com/help/inspectopedia/RemoveRedundantQualifierName.html)
String single quotation | | | | &check; | ? | [![Rationale](https://img.shields.io/badge/Google-Use_single_quotes-4285f4)](https://google.github.io/styleguide/jsguide.html#features-strings-use-single-quotes)
TODO comment styling | &check; | [&check;](https://checkstyle.sourceforge.io/checks/misc/todocomment.html) | &ndash; | &check; | ? | [![Rationale](https://img.shields.io/badge/JetBrains-TODO_comments-000)](https://www.jetbrains.com/help/idea/using-todo.html)
Utility class instance hiding | | [&check;](https://checkstyle.sourceforge.io/checks/design/hideutilityclassconstructor.html) | &check; | | ? | [![Rationale](https://img.shields.io/badge/Kotlin-Object_declarations-7f52ff)](https://kotlinlang.org/docs/object-declarations.html#object-declarations-overview)
<sub>**Layout**</sub>
Class organization | &check; | &check; | &check; | &check; | ? | [![Rationale](https://img.shields.io/badge/Kotlin-Class_layout-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#class-layout)
Inner class position | &check; | [&check;](https://checkstyle.org/checks/design/innertypelast.html) | &check; | &check; | ? | ![Rationale](https://img.shields.io/badge/Class_layout-7f52ff)
Special function position | &check; | &check; | &check; | &check; | ? | [![Rationale](https://img.shields.io/badge/Personal-Put_overridden_methods_last-fff)](Rationales#put-overridden-methods-last)
<sub>**Name**</sub>
Class name acronym capitalization | &check; | [&check;](https://checkstyle.sourceforge.io/checks/naming/abbreviationaswordinname.html) | &check; | &check; | ? | [![Rationale](https://img.shields.io/badge/Kotlin-Choose_good_names-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#choose-good-names)
Class final name blacklisting | &check; | &check; | &check; | &check; | ? | [![Rationale](https://img.shields.io/badge/Kotlin-Source_file_names-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#source-file-names)
Generics name whitelisting | &check; | &check; | &check; | &check; | ? | [![Rationale](https://img.shields.io/badge/Oracle-Generics-f80000)](https://docs.oracle.com/javase/tutorial/java/generics/types.html)
Identifier name blacklisting | &check; | [&check;](https://checkstyle.sourceforge.io/checks/naming/illegalidentifiername.html) | &check; | [&check;](https://pylint.readthedocs.io/en/stable/user_guide/messages/convention/disallowed-name.html) | ? | [![Rationale](https://img.shields.io/badge/Personal-Descriptive_identifier-fff)](Rationales#descriptive-identifier)
<sub>**Whitespace**</sub>
Block comment spacing | &check; | [&check;](https://checkstyle.sourceforge.io/checks/javadoc/javadocmissingwhitespaceafterasterisk.html) | &ndash; | | ? | [![Rationale](https://img.shields.io/badge/Oracle-Javadoc_references-f80000)](https://docs.oracle.com/javase/8/docs/technotes/tools/windows/javadoc.html)
Block comment line trimming | &check; | &check; | [&check;](https://codenarc.org/codenarc-rules-comments.html#javadocemptyfirstline-rule)[&check;](https://codenarc.org/codenarc-rules-comments.html#javadocemptylastline-rule) | &check; | ? | [![Rationale](https://img.shields.io/badge/Personal-Trim_blank_lines-fff)](Rationales#trim-blank-lines)
Block tag initial line spacing | &check; | [&check;](https://checkstyle.sourceforge.io/checks/javadoc/requireemptylinebeforeblocktaggroup.html) | &ndash; | | ? | [![Rationale](https://img.shields.io/badge/Kotlin-KDoc_syntax-7f52ff)](https://kotlinlang.org/docs/kotlin-doc.html#kdoc-syntax)
Code block line trimming | [&check;](https://pinterest.github.io/ktlint/1.0.1/rules/standard/#no-empty-first-line-at-start-in-class-body)[&check;](https://pinterest.github.io/ktlint/0.49.1/rules/standard/#no-blank-lines-before) | &check; | &cross; | &check; | ? | ![Rationale](https://img.shields.io/badge/Trim_blank_lines-fff)
Comment spacing | [&check;](https://pinterest.github.io/ktlint/0.49.1/rules/standard/#comment-spacing) | &check; | [&check;](https://codenarc.org/codenarc-rules-comments.html#spaceaftercommentdelimiter-rule)[&check;](https://codenarc.org/codenarc-rules-comments.html#spacebeforecommentdelimiter-rule) | [&check;](https://peps.python.org/pep-0008/#inline-comments) | ? | [![Rationale](https://img.shields.io/badge/Kotlin-Horizontal_whitespace-7f52ff)](https://kotlinlang.org/docs/coding-conventions.html#horizontal-whitespace)
Conditional branch line wrapping | &check; | &check; | &cross; | &check; | ? | [![Rationale](https://img.shields.io/badge/Personal-Wrap_control_flow_branches-fff)](Rationales#wrap-control-flow-branches)
Empty block comment line joining | &check; | &check; | [&check;](https://codenarc.org/codenarc-rules-comments.html#javadocconsecutiveemptylines-rule) | &check; | ? | [![Rationale](https://img.shields.io/badge/Google-Vertical_whitespace-4285f4)](https://google.github.io/styleguide/jsguide.html#formatting-vertical-whitespace)
Empty code block wrapping | &check; | &check; | &cross; | | ? | [![Rationale](https://img.shields.io/badge/Google-Empty_blocks-4285f4)](https://google.github.io/styleguide/javaguide.html#s4.1.3-braces-empty-blocks)
Empty comment line joining | &check; | &check; | &ndash; | &check; | ? | ![Rationale](https://img.shields.io/badge/Vertical_whitespace-4285f4)
Empty line joining | [&check;](https://pinterest.github.io/ktlint/0.49.1/rules/standard/#no-consecutive-blank-lines) | &cross; | &cross; | [&ndash;](https://peps.python.org/pep-0008/#blank-lines) | ? | ![Rationale](https://img.shields.io/badge/Vertical_whitespace-4285f4)
File initial line trimming | &check; | &check; | [&check;](https://codenarc.org/codenarc-rules-formatting.html#blanklinebeforepackage-rule) | &check; | ? | ![Rationale](https://img.shields.io/badge/Trim_blank_lines-fff)

**Legends**

- &check;: Rule is available or natively suported by the linter
- &ndash;: Not currently implemented or conflicting with another rule
- &cross;: Not supported by the linter
- &quest;: Incubating
- Empty: Not applicable for this language
