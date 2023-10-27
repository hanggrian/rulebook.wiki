# Compatibility Table

| Name | Ktlint | Checkstyle | CodeNarc |
| --- | :---: | :---: | :---: |
| [Invert if condition](Rules#invert-if-condition) | &check; | &cross; | &check; |
| [Punctuate documentation tag](Rules#punctuate-documentation-tag) | &check; | &check; | &cross; |
| [Replace with Kotlin API](Rules#replace-with-kotlin-api) | &check; | &cross; | &cross; |
| [Replace with structural equality](Rules#replace-with-structural-equality) | &check; | &cross; | &cross; |
| [Specify type explicitly](Rules#specify-type-explicitly) | &check; | &cross; | &cross; |
| [Throw exception subclass](Rules#throw-exception-subclass) | &check; | &check; | `ThrowException`<br>`ThrowError`<br>`ThrowThrowable` |
| <small>**Naming**</small> |
| [Remove meaningless word](Rules#remove-meaningless-word) | &check; | &check; | &check; |
| [Rename abbreviation word](Rules#rename-abbreviation-word) | &check; | `AbbreviationAsWordInName` | &check; |
| [Rename uncommon generics](Rules#rename-uncommon-generics) | &check; | &check; | &check; |
| <small>**Spacing**</small> |
| [Add blank line in documentation](Rules#add-blank-line-in-documentation) | &check; | `RequireEmptyLineBeforeBlockTagGroup` | &cross; |
| [Remove blank line in switch](Rules#remove-blank-line-in-switch) | &check; | &cross; | &cross; |
