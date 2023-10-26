# Compatibility Table

| Name | Ktlint | Checkstyle | CodeNarc |
| --- | :---: | :---: | :---: |
| [Invert if condition](rules#add-blank-line-in-documentation) | &check; | &cross; | &check; |
| [Punctuate documentation tag](rules#punctuate-documentation-tag) | &check; | &check; | &cross; |
| [Replace with Kotlin API](rules#replace-with-kotlin-api) | &check; | &cross; | &cross; |
| [Replace with structural equality](rules#replace-with-structural-equality) | &check; | &cross; | &cross; |
| [Specify type explicitly](rules#specify-type-explicitly) | &check; | &cross; | &cross; |
| [Throw exception subclass](rules#throw-exception-subclass) | &check; | &check; | `ThrowException`<br>`ThrowError`<br>`ThrowThrowable` |
| <small>**Naming**</small> |
| [Remove meaningless word](rules#remove-meaningless-word) | &check; | &check; | &check; |
| [Rename abbreviation word](rules#rename-abbreviation-word) | &check; | `AbbreviationAsWordInName` | &check; |
| [Rename uncommon generics](rules#rename-uncommon-generics) | &check; | &check; | &check; |
| <small>**Spacing**</small> |
| [Add blank line in documentation](rules#add-blank-line-in-documentation) | &check; | `RequireEmptyLineBeforeBlockTagGroup` | &cross; |
| [Remove blank line in switch](rules#remove-blank-line-in-switch) | &check; | &cross; | &cross; |
