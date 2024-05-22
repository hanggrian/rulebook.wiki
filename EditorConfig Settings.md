Configuration starts with standard preset from [EditorConfig Wiki](https://github.com/editorconfig/editorconfig/wiki/EditorConfig-Properties).
Then, apply code snippets from sub-section according to which lint tools.

```ini
root = true

[*]
indent_style = space
indent_size = 2
end_of_line = lf
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true
```

## Ktlint Official Style

```ini
[*.kt]
indent_size = 4
max_line_length = 100
ktlint_function_signature_rule_force_multiline_when_parameter_count_greater_or_equal_than = unset
```

## Google Java Style

```ini
[*.java]
indent_size = 4
max_line_length = 100
```

## Groovy Style

```ini
[*.groovy]
indent_size = 4
max_line_length = 100
```

## Python Style

```ini
[*.groovy]
indent_size = 4
max_line_length = 100
```
