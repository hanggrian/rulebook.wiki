# Rules

| Name | Ktlint | Checkstyle | CodeNarc |
| --- | :---: | :---: | :---: |
| [Invert if condition](InvertIfCondition) | &check; | &cross; | &check; |
| [Punctuate documentation tag](PunctuateDocumentationTag) | &check; | &check; | &cross; |
| [Replace with Kotlin API](ReplaceWithKotlinApi) | &check; | &cross; | &cross; |
| [Replace with structural equality](ReplaceWithStructuralEquality) | &check; | &cross; | &cross; |
| [Specify type explicitly](SpecifyTypeExplicitly) | &check; | &cross; | &cross; |
| [Throw exception subclass](ThrowExceptionSubclass) | &check; | &check; | `ThrowException`<br>`ThrowError`<br>`ThrowThrowable` |
| <small>**Naming**</small> |
| [Rename abbreviation word](RenameAbbreviationWord) | &check; | `AbbreviationAsWordInName` | &check; |
| [Rename meaningless word](RenameMeaninglessWord) | &check; | &check; | &check; |
| [Rename uncommon generics](RenameUncommonGenerics) | &check; | &check; | &check; |
| <small>**Spacing**</small> |
| [Add blank line in documentation](AddBlankLineInDocumentation) | &check; | `RequireEmptyLineBeforeBlockTagGroup` | &cross; |
| [Remove blank line in switch](RemoveBlankLineInSwitch) | &check; | &cross; | &cross; |
