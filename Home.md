Welcome to Rulebook wiki, third-party extended lint rules for JVM and Python.

## Philosophy

The ruleset should not cover hints recommended by the IDE, this includes:

- Unused imports, variables and parameters
- Unnecessary lambda, braces and semicolons
- Invalid modifier visibility and ordering
- Conditional or loop statement has empty body

> Ideally, most modern IDEs should ideally mark these warnings. But the ruleset
  is only tested on *IntelliJ IDEA* and *PyCharm*.

When possible, merge rules of the same target that achieve the same goal. For
example, `if-bracing` and `for-bracing` can be merged into
`control-flow-bracing`. Ignore this guideline if one of the rules is natively
supported by the linter tool or inapplicable to other languages.
