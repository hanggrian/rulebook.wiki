# Rules

| Rules | Ktlint | Checkstyle | CodeNarc |
| --- | :---: | :---: | :---: |
| <small>**Correctness**</small> | | | |
| [Describe throw](DescribeThrow) | &check; | &check; | `ThrowException`<br>`ThrowError`<br>`ThrowThrowable` |
| [Punctuate tag](PunctuateTag) | &check; | &check; | &cross; |
| [Standardize string literal](StandardizeStringLiteral) | &check; | &check; | &cross; |
| [Use abstract collection](UseAbstractCollection) | &check; | &check; | &check; |
| [Use Kotlin API](UseKotlinApi) | &check; | &cross; | &cross; |
| <small>**Naming**</small> | | | |
| [Lowercase acronym name](LowercaseAcronymName) | &check; | `AbbreviationAsWordInName` | &check; |
| [No underscore name](NoUnderscoreName) | &check; | `MemberName`<br>`ParameterName` | `PropertyName`<br>`ParameterName` |
| <small>**Readability**</small> | | | |
| [Add empty line before tags](AddEmptyLineBeforeTags) | &check; | `RequireEmptyLineBeforeBlockTagGroup` | &cross; |
| [Add empty line in class](AddEmptyLineInClass) | &check; | &cross; | &cross; |
| [Invert if condition](InvertIfCondition) | &check; | &cross; | &check; |
| [Remove empty line in switch](RemoveEmptyLineInSwitch) | &check; | &cross; | &cross; |
| [Specify return type](SpecifyReturnType) | &check; | &cross; | &cross; |
