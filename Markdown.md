# Introduction

This is how to write Markdown for documentation in your repository.

# Escaping

You can escape certain characters in Markdown that have special meaning using a backslash.

Markdown provides backslash escapes for the following characters:

- \\   backslash
- \`   backtick
- \*  asterisk
- \_   underscore
- \{\}  curly braces
- \[\]  square brackets
- \(\)  parentheses
- \#   hash mark
- \+   plus sign
- \-   minus sign (hyphen)
- \.   dot
- \!   exclamation mark

# Headings

- Heading 1
  - Example:  `# Heading Name`
  - Alternative Format: 
    ```
    Heading Name
    ------------
    ```
- Heading 2
  - Example:  `## Heading2 Name`
- Heading 3
  - Example:  `### Heading 3 Name`

# Lists

## Bulleted Lists

``` markdown
- Item, using hyphen then space
- Item, using hyphen then space
  - Item indented one level, using two spaces then hyphen then space
  - Item indented one level, using two spaces then hyphen then space
    - Item indented two levels, using four spaces then hyphen then space
```

## Numbered Lists

``` markdown
```

# Code

## Single Line of Code

A single line of code is surrounded by single backticks (also called grave accents):

``` markdown
`This is code enclosed in single backticks`
```

## Multiple Lines of Code

Multiple lines of code are surrounded by triple backticks on their own lines.  Optionally, the language can be provided on the initial triple-backtick line, like so:

```` markdown
``` json
{
    "key": [
        "value1",
        "value2",
        "value3"
    ]
}
```
````