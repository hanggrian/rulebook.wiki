# Rules

| Rules | Ktlint | Checkstyle | CodeNarc |
| --- | :---: | :---: | :---: |
| [Invert if condition](InvertIfCondition) | &check; | &cross; | &check; |
| [Punctuate documentation tag](PunctuateDocumentationTag) | &check; | &check; | &cross; |
| [Rename abbreviation](RenameAbbreviation) | &check; | `AbbreviationAsWordInName` | &check; |
| [Rename generics](RenameGenerics) | &check; | &check; | &check; |
| [Rename underscore](RenameUnderscore) | &check; | `MemberName`<br>`ParameterName` | `PropertyName`<br>`ParameterName` |
| [Replace with abstract collection](ReplaceWithAbstractCollection) | &check; | &check; | &check; |
| [Replace with Kotlin API](ReplaceWithKotlinApi) | &check; | &cross; | &cross; |
| [Specify type explicitly](SpecifyTypeExplicitly) | &check; | &cross; | &cross; |
| [Throw subclass](ThrowSubclass) | &check; | &check; | `ThrowException`<br>`ThrowError`<br>`ThrowThrowable` |
| <small>**Blank Lines**</small> |
| [Add blank line in class](AddBlankLineInClass) | &check; | &cross; | &cross; |
| [Add blank line in documentation](AddBlankLineInDocumentation) | &check; | `RequireEmptyLineBeforeBlockTagGroup` | &cross; |
| [Remove blank line in switch](RemoveBlankLineInSwitch) | &check; | &cross; | &cross; |
