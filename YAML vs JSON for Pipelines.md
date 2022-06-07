<!-- TOC -->

- [Preparation](#preparation)
- [Definitions](#definitions)
- [JSON vs YAML Terminology](#json-vs-yaml-terminology)
- [JSON vs YAML Syntax](#json-vs-yaml-syntax)
  - [YAML Parsing](#yaml-parsing)
  - [Basic JSON to YAML Comparisons](#basic-json-to-yaml-comparisons)
  - [Individual Examples](#individual-examples)
  - [Combined Example](#combined-example)
  - [Real-life Example](#real-life-example)
  - [Additional YAML Capabilities](#additional-yaml-capabilities)
    - [Tagging](#tagging)
    - [Anchors and aliases](#anchors-and-aliases)
- [Appendix](#appendix)
  - [YAML Specification](#yaml-specification)

<!-- /TOC -->

&nbsp;  

# Preparation

1. Download the **Azure Pipelines** extension for VS Code.
2. Optional:
   - Download the Azure DevOps Server's YAML schema from https://devops.dosdev.us/SIO/_apis/distributedtask/yamlschema
   - Save it to your user profile.
   - Update your VSCode settings.json with { "azure-pipelines.customSchemaFile": "./path/to/my-schema.json" }
5. Change the file type from YAML to Azure Pipelines (bottom right corner of the VS Code window).

&nbsp;  

# Definitions

In JSON (which is a subset of YAML), and specifically in Azure ARM templates, the following data types and collections exist:

- String:  A collection of 0 or more characters.
- Boolean:  A value that is only either `true` or `false`.
- Number:  Normally integers in Azure ARM templates, but can also be floating point numbers (e.g. 5.7).
- Object:  A collection of one or more key:value pairs.<sup>1</sup>
- Array:  A collection of zero or more values.<sup>1</sup>

Note 1: Values can be any of the data types or collections listed in this section.

In YAML these data types and collections have different names:
- In YAML a **node** represents a single native data structure (any one of the above).
- Strings, booleans, and numbers are collectively called **scalar** nodes in YAML.
- Arrays are called **Sequence** nodes in YAML and are an ordered series of zero or more nodes.
- Objects are called called **Mapping** nodes in YAML and are an unordered series of key:value pairs where the keys are unique strings and the values can be any node type.

YAML also allows for additional data types such as binary, datetime, etc.

&nbsp;  

# JSON vs YAML Terminology

| JSON Name                         | YAML Name              |
|-----------------------------------|------------------------|
| **Value**                         | **Node**               |
| **String, Number, or Bool** value | **Scalar** node type   |
| **Array**                         | **Sequence** node type |
| **Object**                        | **Mapping** node type  |
| **Array** on multiple lines       | **Block Sequence**     |
| **Object** on multiple lines      | **Block Mapping**      |
| **Array** on one line             | **Flow Sequence**      |
| **Object** on one line            | **Flow Mapping**       |

- When the first non-space character on a line is a hyphen followed by a whitespace character in YAML, that means it's the beginning of some sort of value (node).
- When a line's first non-space characters are a string followed by a colon and then another whitespace character, that string is a key (mapping), and what follows is its value.

&nbsp;  

# JSON vs YAML Syntax

Details regarding the YAML Pipeline schema can be found here:  https://docs.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/?view=azure-pipelines

&nbsp;  

## YAML Parsing

1. Presentation (Character Stream):  Parse from styles, comments, directives, spacing, formatted string values, etc.
2. Serialization (Event Tree):  Compose from anchors, aliases, and key order.
3. Representation (Node Graph):  Construct from tags, mapping/sequence/scalar, canonical string values.
4. Native (Data Structures):  Opaque program data.

From 3.1:  https://yaml.org/spec/1.2.2/#31-processes

&nbsp;  

## Basic JSON to YAML Comparisons

| Scenario         | In JSON                   | In YAML                        |
|------------------|---------------------------|--------------------------------|
| String           | `"A String"`              | `A String`                     |
| Integer          | `5`                       | `5`                            |
| Float            | `5.5`                     | `5.5`                          |
| Boolean          | `true` or `false`         | `true` or `false`              |
| Key:String Pair  | `"key": "value"`          | `key: value`                   |
| Key:Array Pair   | `"key": ["val1", "val2"]` | `key:`<br>`- val1`<br>`- val2` |
| Comment          | `// Comment`              | `# Comment`                    |

- Arrays/Sequences:
  - In JSON an array is enclosed in brackets and contains comma-separated values.
  - In YAML a sequence is (normally) indented from its initiating node or mapping and each node begins with a hyphen and a whitespace character "`- `"
- Objects/Flow Mappings:
  - In JSON an object is enclosed in braces and contains comma-separated key:value pairs.
  - In YAML a flow mapping is indented from its initiating key or node, and contains newline-separated key:value pairs that begin with a scalar, colon, and whitespace character "`string: `".
  
&nbsp;  

## Individual Examples

<table>
  <tr>
    <th width="25%">JSON</th>
    <th width="25%">YAML</th>
    <th width="50%">Description</th>
  </tr>
  <tr valign="top">
    <td>

```json
{
    "key1": "value",
    "key2": 5,
    "key3": 5.5,
    "key4": true
}
```

</td>
    <td>

```yaml
key1: value
key2: 5
key3: 5.5
key4: true
```

</td>
    <td>Key:Value pairs for strings, integers, floats, and booleans in JSON are called mappings of scalars in YAML.<br>The key is a scalar mapped to another scalar (the value).</td>
  </tr>
  <tr valign="top">
    <td>

```json
{
    "array": [
        "one",
        "two"
    ]
}
```

</td>
    <td>

```yaml
array:
    - one
    - two
```

</td>
    <td>Key:Value pairs where the value is an array in JSON is called mapping a scalar (the key) to a block sequence (the array) in YAML.<br>Individual values by themselves are prefaced with "- ", which are called nodes.</td>
  </tr>
  <tr valign="top">
    <td>

```json
{
    "key": {
        "objectKey1": "one",
        "objectKey2": "two"
    }
}
```

</td>
    <td>

```yaml
key:
    objectKey1: one
    objectKey2: two
```

</td>
    <td>Key:Value pairs where the value is an object in JSON is called mapping a scalar (the key) to a block mapping (the object) in YAML.</td>
  </tr>
  <tr valign="top">
    <td>

```json
[
  "val1",
  5,
  5.5
]
```

</td>
    <td>

```yaml
- val1
- 5
- 5.5
```

</td>
    <td>An array of simple values in JSON is a sequence of scalar nodes in YAML.</td>
  </tr>
  <tr valign="top">
    <td>


```json
[
  {
    "key1": "value1",
    "key2": "value2"
  },
  {
    "key1": "value1",
    "key2": "value2"
  }
]
```

</td>
    <td>

```yaml
-
  key1: value1
  key2: value2
-
  key1: value1
  key2: value2
```

</td>
    <td>An array of objects in JSON is a block sequence of block mapping nodes in YAML.<br>The first mapping for each node in this example is placed on the line below the node indicator, but you can also place it on the same line after the node "- " indicator.  Indentation would be the same in either case.</td>
  </tr>
  <tr valign="top">
    <td>

```json
{
    "key": [
        "string",
        "string"
    ]
}
```

</td>
    <td>

```yaml
key:
    - string
    - string
```

</td>
    <td>A key:value pair where the value is an array in JSON is a mapping of a scalar to a block sequence of scalar nodes in YAML.</td>
  </tr>
  <tr valign="top">
    <td>

```json
{
    "key1": "This is line 1 for a mapping\nThis is line 2 for a mapping\nAll newline characters are preserved\n The extra space in this line is preserved\n"
}
```

```json
[
    "This is line 1 for a node\nThis is line 2 for a node\nAll newline characters are preserved\n The extra space in this line is preserved\n"
]
```

</td>
    <td>

```yaml
key1: |
  This is line 1 for a mapping
  This is line 2 for a mapping
  All newline characters are preserved
   The extra space in this line is preserved
```

```yaml
- |
  This is line 1 for a node
  This is line 2 for a node
  All newline characters are preserved
   The extra space in this line is preserved
```

</td>
    <td>Multi-line string scalars are denoted by typing a pipe "|" and then a newline, indenting each line.</td>
  </tr>
    <tr valign="top">
    <td>

```json
[
    "-arg1 'val1' -arg2 'val2'"
]
```

</td>
    <td>

```yaml
- >
  -arg1 'val1'
  -arg2 'val2'
```

</td>
    <td>The opposite of the block scalar pipe (|) is the folded scalar greater-than (>), which allows you to break a single string out into multiple lines, but where the newline characters will be ignored when compiled, converting the block back into a single line string.</td>
  </tr>
  <tr valign="top">
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>

&nbsp;  

## Combined Example

<table>
  <tr>
    <th>JSON</th>
    <th>YAML</th>
  </tr>
  <tr valign="top">
    <td>

```json
{
    "string": "string value",
    "string2": "string value",
    "integer": 5,
    "float": 5.5,
    "boolean": true,
    "object": {
        "objectKey1": "value",
        "objectKey2": "value"
    },
    "array1": [
        "arrayIndex0",
        "arrayIndex1"
    ],
    "array2": [
        "arrayIndex0",
        "arrayIndex1"
    ],

    "objectWithNesting": {
        "nestedArrayRequiresIndent": [
            "nestedArrayIndex0",
            "nestedArrayIndex1"
        ],
        "nestedBool": false,
        "nestedString": "nestedStringValue",
        "nestedInt": 9,
        "nestedFloat": 9.9
    },

    "arrayOfObjects": [
        {
            "key1": "value",
            "key2": "value"
        },
        {
            "key": "value"
        }
    ],

    "inlineObject": {"key1": "val1", "key2": "val2"},
    "inlineArray": ["val1", "val2"],


    "arrayOfArrays": [
        [
            "val1",
            "val2"
        ],
        [
            {
                "key1": "val1"
            }
        ]
    ]
}
```

</td>
    <td>

```yaml
# Description in JSON:          # Name in YAML:
string: string value            # Mapping, quotes optional for string
string: 'string value'          # Mapping, quotes optional for string
integer: 5                      # Mapping
float: 5.5                      # Mapping
boolean: true                   # Mapping
object:                         # Block Mapping
    objectKey1: value           # Mapping
    objectKey2: value           # Mapping

array1:                         # Block Sequence, not nested - indents optional
- arrayIndex0                   # Node: Scalar
- arrayIndex1                   # Node: Scalar

array2:                         # Block Sequence, not nested - indents optional
    - arrayIndex0               # Node: Scalar
    - arrayIndex1               # Node: Scalar


objectWithNesting:              # Block Mapping
    nestedArrayRequiresIndent:  # Block Sequence, nested - indents required
        - nestedArrayIndex0     # Node: Scalar
        - nestedArrayIndex1     # Node: Scalar
    nestedBool: false           # Mapping
    nestedString: value         # Mapping
    nestedInt: 9                # Mapping
    nestedFloat: 9.9            # Mapping
&nbsp;  

# Separate line and indented needed for multiple mappings:
arrayOfObjects:                 # Block Sequence
    -                           # Node: Block Mapping
        key1: value             # Mapping
        key2: value             # Mapping
    - key: value                # Node: Mapping, same line for single mapping





inlineObject: {"key1": "val1", "key2": "val2"}  # Flow Mapping
inlineArray: ["val1", "val2"]                   # Flow Sequence


arrayOfArrays:                   # Block Sequence
    -                            # Node: BLock Sequence
        - val1                   # Node: Scalar
        - val2                   # Node: Scalar
    -                            # Node: Block Sequence
        - key1: val1             # Node: Mapping
```

</td>
  </tr>
</table>

&nbsp;  

## Real-life Example

```yaml
parameters:                                    # Mapping string "parameters" to a block mapping value.
  stage: []                                    # First mapping (string to empty stream sequence) in the "parameters" block mapping.
  moduleName: $(moduleName)                    # Second mapping (string to string) in the "parameters" block mapping.

jobs:                                          # Mapping string "jobs" to a block sequence.
- job: 'Release_${{ set.environment }}'        # 1st and only node in block sequence begins a block mapping on the same line.
  dependsOn:                                   # 2nd mapping in the block mapping maps string "dependsOn" to a 2-node block sequence.
    - Build_${{ set.environment }}             # 1st node in the block sequence is a string.
    - Release_${{ set.prevenvironment }}       # 2ndt node in the block sequence is a string.
  pool: 'default'                              # 3rd mapping in the block mapping is string:string.
  timeoutInMinutes: 30                         # 4th mapping in the block mapping is string:integer.
  displayName: Release_${{ set.environment }}  # 5th mapping in the block mapping is string:string.
  steps:                                       # 6th mapping in the block mapping is string:block sequence.
    - task: PowerShell@2                       # 1st and only node of this block mapping is a mapping.
  displayName: 'Run Script'                    # 7th mapping in the block mapping is string:string.
  inputs:                                      # 8th mapping in the block mapping is string:block mapping.
    targetType: inline                         # 1st mapping of this block mapping is string:string.
    script: |                                  # 2nd mapping of this block mapping is string:block scalar (multi-line-string).
            write-host "This is a script for ${{ set.environment }}"
            arguments: -Environment "${{ set.environment }}"
  enabled: true                                # 9th and final mapping in the block mapping is string:boolean.
```
&nbsp;  

## Additional YAML Capabilities

### Tagging

- In YAML a "tag" denotes the data type explicitly.
- Tags are indicated with the `!` character.
- Doubling the tag character to `!!` is shorthand for the expanded version `!tag:yaml.org,2002:`
  - Therefore, `!!str` shorthand for `!tag:yaml.org,2002:str` which indicates a data type of "string".
- Safe YAML that's compatible with all parsers only contains str, map, and seq data types.
- You can declare your own shorthand for other tags by creating an alias using `@TAG`
- The basic tags (map, seq, and str) are supported but not necessary for YAML multistage pipelines.

Example of declaring and using an alias:

```yaml
%TAG !py! tag:yaml.org,2002:python/object:             # Declare the py! tag to condense tag:yaml.org,2002:python/object:
---                                                    # Start of document
- !py!__main__.MyClass                                 # py! used to condense "tag:yaml.org,2002:python/object:
- !!python/object:__main__.MyClass                     # Second ! used to condense "tag:yaml.org,2002:"
- !<tag:yaml.org,2002:python/object:__main__.MyClass>  # No shorthand used
```

Examples of well-supported tags:

```yaml
BlockMapping: !!map
  Key1: Val1
  Key2: Val2
  Key3: Val3

FlowMapping: !!map { Key1: Val1, Key2: Val2, Key3: Val3 }

BlockSequence: !!seq
- Val1
- Val2
- Val3

FlowSequence: !!seq [ Val1, Val2, Val3 ]

BlocString: !!str | -
  Line 1 of the string
  Line 2 of the string

FlowString: !!str "Line 1 of the string\nLine 2 of the string"
```
Additional short-hand tags:

```yaml
IntType: !!int 200
FloatType: !!float 5.7
NullType: !!null
```

&nbsp;  

### Anchors and aliases

Unlike JSON, YAML allows for the use of an anchor `&` which is then aliased with `*` elsewhere in the document to avoid having to maintain copies of the same node.  In this example a billing name and address is associated with the `&id001` anchor, then referenced later with the `*&id001` alias.

Note:  Anchors are not yet supported in YAML Pipelines.

```yaml
bill-to: &id001
  given  : John
  family : Doe
  address:
    lines: |
      123 Main St.
      Apt 303
    city    : Littletowne
    state   : VA
    postal  : 22313
ship-to: *id001
```

See:  https://yaml.org/spec/1.2.2/#25-full-length-example

&nbsp;  

# Appendix

&nbsp;  

## YAML Specification
Full YAML spec:  https://yaml.org/spec/1.2.2/

YAML reference card:

```yaml
%YAML 1.1   # Reference card
From:  https://yaml.org/refcard.html
---
Collection indicators:
  '? ' : Key indicator.
  ': ' : Value indicator.
  '- ' : Nested series entry indicator.
  ', ' : Separate in-line branch entries.
  '[]' : Surround in-line series branch.
  '{}' : Surround in-line keyed branch.
Scalar indicators:
  '''' : Surround in-line unescaped scalar ('' escaped ').
  '"'  : Surround in-line escaped scalar (see escape codes below).
  '|'  : Block scalar indicator.
  '>'  : Folded scalar indicator.
  '-'  : Strip chomp modifier ('|-' or '>-').
  '+'  : Keep chomp modifier ('|+' or '>+').
  1-9  : Explicit indentation modifier ('|1' or '>2').
         # Modifiers can be combined ('|2-', '>+1').
Alias indicators:
  '&'  : Anchor property.
  '*'  : Alias indicator.
Tag property: # Usually unspecified.
  none    : Unspecified tag (automatically resolved by application).
  '!'     : Non-specific tag (by default, "!!map"/"!!seq"/"!!str").
  '!foo'  : Primary (by convention, means a local "!foo" tag).
  '!!foo' : Secondary (by convention, means "tag:yaml.org,2002:foo").
  '!h!foo': Requires "%TAG !h! <prefix>" (and then means "<prefix>foo").
  '!<foo>': Verbatim tag (always means "foo").
Document indicators:
  '%'  : Directive indicator.
  '---': Document header.
  '...': Document terminator.
Misc indicators:
  ' #' : Throwaway comment indicator.
  '`@' : Both reserved for future use.
Special keys:
  '='  : Default "value" mapping key.
  '<<' : Merge keys from another mapping.
Core types: # Default automatic tags.
  '!!map' : { Hash table, dictionary, mapping }
  '!!seq' : { List, array, tuple, vector, sequence }
  '!!str' : Unicode string
More types:
  '!!set' : { cherries, plums, apples }
  '!!omap': [ one: 1, two: 2 ]
Language Independent Scalar types:
  { ~, null }              : Null (no value).
  [ 1234, 0x4D2, 02333 ]   : [ Decimal int, Hexadecimal int, Octal int ]
  [ 1_230.15, 12.3015e+02 ]: [ Fixed float, Exponential float ]
  [ .inf, -.Inf, .NAN ]    : [ Infinity (float), Negative, Not a number ]
  { Y, true, Yes, ON  }    : Boolean true
  { n, FALSE, No, off }    : Boolean false
  ? !!binary >
      R0lG...BADS=
  : >-
      Base 64 binary value.
Escape codes:
 Numeric   : { "\x12": 8-bit, "\u1234": 16-bit, "\U00102030": 32-bit }
 Protective: { "\\": '\', "\"": '"', "\ ": ' ', "\<TAB>": TAB }
 C         : { "\0": NUL, "\a": BEL, "\b": BS, "\f": FF, "\n": LF, "\r": CR,
             "\t": TAB, "\v": VTAB }
 Additional: { "\e": ESC, "\_": NBSP, "\N": NEL, "\L": LS, "\P": PS }
...
```&nbsp;  

## Basic Table

<table>
  <tr>
    <th></th>
    <th></th>
  </tr>
  <tr valign="top">
    <td></td>
    <td></td>
  </tr>
</table>