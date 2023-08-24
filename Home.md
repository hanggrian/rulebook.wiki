# Rules

| Rules | Ktlint | Checkstyle | CodeNarc |
| --- | :---: | :---: | :---: |
| <small>**Empty Line**</small> | | | |
| [Add empty line before tags](AddEmptyLineBeforeTags) | &check; | `RequireEmptyLineBeforeBlockTagGroup` | &cross; |
| [Add empty line in class](AddEmptyLineInClass) | &check; | &cross; | &cross; |
| [Remove empty line in switch](RemoveEmptyLineInSwitch) | &check; | &cross; | &cross; |
| <small>**Type**</small> | | | |
| [Specify return type](SpecifyReturnType) | &check; | &cross; | &cross; |
| [Use abstract collection](UseAbstractCollection) | &check; | &check; | &check; |
| [Use Kotlin API](UseKotlinApi) | &check; | &cross; | &cross; |
| <small>**Other**</small> | | | |
| [Describe throw](DescribeThrow) | &check; | &check; | `ThrowException`, `ThrowError`, `ThrowThrowable` |
| [Lowercase acronym name](LowercaseAcronymName) | &check; | `AbbreviationAsWordInName` | &check; |
| [Punctuate tag](PunctuateTag) | &check; | &check; | &cross; |
| [Uncommon string literal](UncommonStringLiteral) | &check; | &check; | &cross; |
