# Rules

| Rules | Ktlint | Checkstyle | CodeNarc |
| --- | :---: | :---: | :---: |
| [Invert if condition](InvertIfCondition) | &check; | &cross; | &check; |
| [Punctuate documentation tag](PunctuateDocumentationTag) | &check; | &check; | &cross; |
| [Replace with abstract type](ReplaceWithAbstractType) | &check; | &check; | &check; |
| [Replace with Kotlin API](ReplaceWithKotlinApi) | &check; | &cross; | &cross; |
| [Specify type explicitly](SpecifyTypeExplicitly) | &check; | &cross; | &cross; |
| [Throw exception subclass](ThrowExceptionSubclass) | &check; | &check; | `ThrowException`<br>`ThrowError`<br>`ThrowThrowable` |
| <small>**Naming**</small> |
| [Rename abbreviation in identifier](RenameAbbreviationInIdentifier) | &check; | `AbbreviationAsWordInName` | &check; |
| [Rename generics](RenameGenerics) | &check; | &check; | &check; |
| [Rename underscore in identifier](RenameUnderscoreInIdentifier) | &check; | `TypeName`<br>`MemberName`<br>`MethodName`<br>`ParameterName` | `ClassName`<br>`InterfaceName`<br>`FieldName`<br>`PropertyName`<br>`MethodName`<br>`ParameterName` |
| <small>**Spacing**</small> |
| [Add blank line in class](AddBlankLineInClass) | &check; | &cross; | &cross; |
| [Add blank line in documentation](AddBlankLineInDocumentation) | &check; | `RequireEmptyLineBeforeBlockTagGroup` | &cross; |
| [Remove blank line in switch](RemoveBlankLineInSwitch) | &check; | &cross; | &cross; |
