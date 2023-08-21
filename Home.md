# Rules

| Rules | Ktlint | Checkstyle | CodeNarc |
| --- | :---: | :---: | :---: |
| [All Kotlin API](AllKotlinApi) | &check; | &cross; | &cross; |
| [All name acronym](AllNameAcronym) | &check; | `AbbreviationAsWordInName` | &cross; |
| [Class body starting newline](ClassBodyStartingNewline) | &check; | &cross; | &cross; |
| [Function return type](FunctionReturnType) | &check; | &cross; | &cross; |
| [Parameter collections API](ParameterCollectionsApi) | &check; | &check; | &check; |
| [Switch entry no newline](SwitchEntryNoNewline) | &check; | &cross; | &cross; |
| [Throw ambiguity](ThrowAmbiguity) | &check; | &check; | `ThrowException`<br>`ThrowError`<br>`ThrowThrowable` |

## Documentation rules

| Rules | Ktlint | Checkstyle | CodeNarc |
| --- | :---: | :---: | :---: |
| [Tag description punctuation](TagDescriptionPunctuation) | &check; | &check; | &check; |
| [Tag group after newline](TagGroupAfterNewline) | &check; | `RequireEmptyLineBeforeBlockTagGroup` | &check; |
