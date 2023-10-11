# Rules

| Rules | Ktlint | Checkstyle | CodeNarc |
| --- | :---: | :---: | :---: |
| <small>**Correctness**</small> |
| [Describe throw](DescribeThrow) | &check; | &check; | `ThrowException`<br>`ThrowError`<br>`ThrowThrowable` |
| [Punctuate documentation tag](PunctuateDocumentationTag) | &check; | &check; | &cross; |
| [Replace with abstract collection](ReplaceWithAbstractCollection) | &check; | &check; | &check; |
| [Replace with Kotlin API](ReplaceWithKotlinApi) | &check; | &cross; | &cross; |
| [Standardize string literal](StandardizeStringLiteral) | &check; | &check; | &cross; |
| <small>**Naming**</small> |
| [Rename abbreviation](RenameAbbreviation) | &check; | `AbbreviationAsWordInName` | &check; |
| [Rename underscore](RenameUnderscore) | &check; | `MemberName`<br>`ParameterName` | `PropertyName`<br>`ParameterName` |
| <small>**Readability**</small> |
| [Add blank lines in class](AddBlankLinesInClass) | &check; | &cross; | &cross; |
| [Add blank lines in documentation](AddBlankLinesInDocumentation) | &check; | `RequireEmptyLineBeforeBlockTagGroup` | &cross; |
| [Invert if condition](InvertIfCondition) | &check; | &cross; | &check; |
| [Remove blank lines in switch](RemoveBlankLinesInSwitch) | &check; | &cross; | &cross; |
| [Specify type explicitly](SpecifyTypeExplicitly) | &check; | &cross; | &cross; |
