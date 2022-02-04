# Introduction

This very short document is intended to introduce you to basic JSON formatting, particularly as it pertains to Azure ARM templates and resource definitions.  Additional information on JSON more broadly can be found at https://json.org

# Step by Step Walkthrough

First, we start with curly braces, which represent an object:  `{}`

An object needs to be described, of course, so we know what the object is.  We do this with key:value pairs that are separated with commas.  We'll use a bicycle as an example:

```json
{
    "name": "My Bicycle",
    "location":  "Home",
    "type": "vehicles.nonmotorized/bicycles"
}
```

Objects can also be logical groupings of traits.  For example, the properties of this specific bicycle such as color and whether it's in ridable condition:

```json
{
    "name": "My Bicycle",
    "location":  "Home",
    "type": "vehicles.nonmotorized/bicycles",
    "properties": {
        "frameColor": "red",
        "numberOfWheels": 2,
        "isOperational": true
    }
}
```

We also use brackets to denote arrays:  `[]`  An array is a grouping of values (without keys) and just like the key:value pairs found in objects, the values found in arrays are also comma-separated.  In ARM templates these values are usually all the same type within a given array.  For example:

```json
[
    5,
    6,
    23,
    42
]
```

We can use an array within our bicycle object:

```json
{
    "name": "My Bicycle",
    "location":  "Home",
    "type": "vehicles.nonmotorized/bicycles",
    "properties": {
        "frameColor": "red",
        "numberOfWheels": 2,
        "isOperational": true,
        "wheelData": [
            {
                "size": 18,
                "location": "front"
            },
            {
                "size": 18,
                "location": "rear"
            }
        ]
    }
}
```

# Value Types

|Type|Symbols|Example|
|-----|-----|-----|
|Number|None|17|
|Boolean|None|true|
|String|""|"This is a string that uses a backslash to escape \"quotation marks\" inside of itself."|
|Object|{}|{"key1": "value1", "key2": "value2"}|
|Array|[]|[false, 7, "string1", "string2", {"key": "value"}]|

- Numbers in JSON can be decimals, but typically not in the ARM implementation of JSON.
- Booleans are true or false without quotation marks.  If they are surrounded by quotation marks, they are strings.
- Strings are surrounded by quotation marks.  Certain JSON control characters must be escaped with a backslash, typically if the string contains quotation marks or backslashes.  For example:  `\" and \\`
- Objects are surrounded by braces {} and contain one or more comma-separated key:value pairs.  Keys are strings, and values can be any of the value types on this list.
- Arrays are surrounded by brackets [] and contain one or more comma-separated values.  Values can be any of the value types on this list.  In an array in an ARM template values are typically all the same type, but do not have to be.


# Basic JSON Format

``` json
{
    "Description1": "Braces {} enclose an 'object'.  An object is composed of key:value pairs.",
    "Description2": "The first key:value pair in this example's parent object has a key of 'Description1'.",
    "Description3": "A key is a string enclosed in double quotes.  Values can be any value type listed previously.",
    "Description4": "Key:value pairs are separated with commas.",
    "Description4": "In JSON line breaks and space indentation are optional, but greatly improve legibility.",
    "booleanValue": true,
    "booleanValue2": false,
    "numberValue": 17,
    "stringValue1": "This is a string",
    "stringValue2": "This is a string with \"escaped quotation marks\" in it",
    "stringValue3": "This is a string with an escaped backslash in it: \\",
    "Object1": {
        "Description": "This is an object inside of the root object."
    },
    "Array1": [
        {
            "ArrayDescription1": "Square brackets [] surround arrays, which are collections of values.",
            "ArrayDescription2": "This array contains two objects.",
            "ArrayDescription3": "Values in an array are separated by commas",
            "ArrayDescription4": "Values in an array are usually the same type, but not always."
        },
        {
            "ArrayDescription5": "This is the second object in the array."
        }
    ],
    "Array2": [
        "This array has different value types",
        17,
        false,
        {
            "This": "Is an object",
            "objectValueInAnObject": {
                "Nested": "object"
            },
            "arrayValueInAnObject": [
                1,
                2,
                3
            ]
        }
    ],
    "schemaDescription1": "A key:value pair in the parent object of '$schema': '<url>' can inform various editors",
    "schemaDescription2": "of how a specific JSON file should be formatted.  ARM templates use a schema provided",
    "schemaDescription3": "by Microsoft, which in turn refers to the json.org root schema, as seen here:",
    "$schema": "http://json-schema.org/draft-04/schema#"
}
```

