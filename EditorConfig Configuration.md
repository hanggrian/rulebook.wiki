Configuration starts with standard preset from [EditorConfig Wiki](https://github.com/editorconfig/editorconfig/wiki/EditorConfig-Properties).
Then, apply code snippets from sub-section according to which lint tools.

**Default**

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

## Ktlint

**Default**

```ini
[*.{kt,kts}]
indent_size = 4
max_line_length = 100
```

**Variant**

The default variant is set to `application`. Changing the value to `library`
will enable rules that are more strict for library development.

```ini
[*.kt]
ktlint_rulebook_variant = library
```

## Checkstyle

**Default**

```ini
[*.java]
max_line_length = 100
ij_java_continuation_indent_size = 4
```

## CodeNarc

**Default**

```ini
[*.groovy]
indent_size = 4
max_line_length = 100
```
