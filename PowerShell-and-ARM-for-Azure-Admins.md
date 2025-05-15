Table of Contents
==================

[1 PowerShell Basics](#powershell-basics)

[1.1 Commands](#Commands)

[1.2 Variables](#variables)

[1.3 Common Object Types (Classes)](#common-object-types-classes)

[1.3.1 Single Objects](#single-objects)

[1.3.2 Collection Objects](#collection-objects)

[1.4 Common Operators in PowerShell](#common-operators-in-powershell)

[1.5 Arrays](#arrays)

[1.6 Hash Tables](#hash-tables)

[1.7 Other Objects](#other-objects)

[1.8 Assignment Operators](#assignment-operators)

[1.9 Comparison and Type Operators](#comparison-and-type-operators)

[1.10 Logical Operators](#logical-operators)

[1.11 Pipeline Operators](#pipeline-operators)

[1.12 If/Then](#if/then)

[1.13 Loops](#loops)

[1.13.1 While](#while)

[1.13.2 Do-While and Do-Until](#do-while-and-do-until)

[1.13.3 Foreach and ForEach-Object](#foreach-and-foreach-object)

[1.13.4 For](#for)

---

[2 RegEx](#regex)

[2.1 RegEx Reference Sheet](#regex-reference-sheet)

[2.2 RegEx Tricks](#regex-tricks)

[2.3 Regex Examples for Azure](#regex-examples-for-azure)

---

[3 Scripts](#scripts)

[3.1 Defining Parameters](#defining-parameters)

[3.1.1 Basic Param Example](#basic-param-example)

[3.1.2 Parameter/Variable Attributes](#parameter/variable-attributes)

[3.1.3 Example Parameters with Attributes](#example-parameters-with-attributes)

[3.2 #Requires](#requires)

[3.3 Help Text](#help-text)

---

[4 Other PowerShell](#other-powershell)

[4.1 Command Reference](#command-reference)

[4.1.1 Basic and Miscellaneous Cmdlets](#basic-and-miscellaneous-cmdlets)

[4.1.2 Powershell Modules](#powershell-modules)

[4.1.3 Miscellaneous Powerful/Useful Commands](#miscellaneous-powerful/useful-commands)

[4.1.4 Parameters](#parameters)

[4.1.5 Variables](#variable-commands)

[4.1.6 Loops/Processing](#loops/processing)

[4.1.7 Array Cmdlets](#array-cmdlets)

[4.1.8 Hash Table Cmdlets](#hash-table-cmdlets)

[4.1.9 Drives](#drives)

[4.1.10 Operators/Comparisons/Math](#operators/comparisons/math)

[4.1.11 Formatting and Format-Related](#formatting-and-format-related)

[4.1.12 Other Basics](#other-basics)

[4.1.13 Input/Output](#input/output)

[4.1.14 Objects](#objects)

[4.1.15 Error Handling](#error-handling)

[4.1.16 Pipeline](#pipeline)

[4.1.17 Remoting](#remoting)

[4.1.18 Custom Properties](#custom-properties)

[4.1.19 Desired State Configuration](#desired-state-configuration)

[4.1.20 Azure](#azure)

[4.2 Other](#other)

[4.2.1 Calling Non-PowerShell Commands](#calling-non-powershell-commands)

[4.2.2 Backtick/Grave Accent](#backtick/grave-accent)

[4.2.3 Stop Parsing](#stop-parsing)

[4.2.4 Get Culture and Parse DateTime](#get-culture-and-parse-datetime)

[4.3 Efficient Coding](#efficient-coding)

---

[5 JSON](#json)

[5.1 Introduction](#introduction)

[5.2 Object and JSON Examples/Comparison](#object-and-json-examples/comparison)

---

[6 Git](#git)

[6.1 Git Principles](#git-principles)

[6.2 Git Operations](#git-operations)

---

[7 Appendix](#appendix)

[7.1 PowerShell Preference Variables](#powershell-preference-variables)

PowerShell Basics
==================

Commands
--------

- Cmdlets (pronounced \"commandlets\") follow a Verb-Subject (or
    Verb-Noun) format, such as Get-AzResource or Connect-AzureRMAccount.

- Common verbs include, but are <u>not limited to</u>:

||||||||
|----|----|----|----|----|----|----|
|Get|Set|Remove|New|Add| Update|Enable|
|Disable|Start|Stop|Test|Export|Import|Rename|
|Invoke|Reset|Clear|Save|Register|Restore|Unregister|
|Find|Write|Move|Restart|Resume|Suspend|Publish|

- Virtually all cmdlets include parameters, and are used to pass information to the cmdlet. Most parameters require arguments (values), though some serve as switches and require no arguments.

  - Generic example: `Verb-Subject -Parameter \"StringValue\"
        -SwitchParameter`

  - Specific example: `New-Item -Path "c:\temp\item.txt"
        -ItemType File -Verbose`

- Switch parameters can be explicitly set to false or true. This is    necessary, for example, during an unattended or non-interactive session where the default is true even if the switch isn't specified. Explicitly setting a switch to one of these values requires the syntax: -SwitchName:\$booleanVariable

  - Generic Example: `Verb-Subject -ErrorAction SilentlyContinue
        -Confirm:$false -Force`

  - The default value for switch parameters can be changed. The following example sets all cmdlets with a verb of "New" to enable their WhatIf switch by default:

    -   `$PSDefaultParameterValues = @{'New*:WhatIf'=$true}`

- Finding commands

  - `Get-Command -Verb Publish`

  - `Get-Command -Noun *Computer`

Variables
---------

Variables are re-usable pointers to objects in memory.

- Setting a variable:

  - `$variableName = "string"`

  - `$variableName = 15`

  - `$variableName = $true`

  - `$variableName = @("value1","value2")`

  - `$variableName = Get-Process`

- Referencing a variable: `$variableName`

- Variables can be \"strongly typed\" or \"cast\" to force them to be of a certain type. Otherwise, PowerShell figures out what type to assign based on the value provided.

  - Examples:

    -   `[String]$stringVariable`

    -   `[Int32]$integerVariable`

    -   `[Array]$arrayVariable`

    -   `[SecureString]$password`

    -   `[Bool]$booleanVariable`

    -   `[Float]$floatingPointVariable`

    -   `[Double]$doubleFloatingPointVariable`

- Automatic (Built-In) Variables

  - `$error` -- List of all errors

  - `$?` -- Interrogative: Execution status of last operation

  - `$home` -- User's home folder

  - `$host` -- Current host application for PowerShell

  - `$null` -- Null value

  - `$PSHome` -- Full path of PowerShell installation folder

  - `$PSVersionTable` -- Versions of various PowerShell components

  - `$true` and `$false` -- Boolean values

  - `$env` -- Environment Variables (example:
        `$env:Number\_Of\_Processors`)

  - `${^}` -- Last command received

  - ...and others

Common Object Types (Classes)
-----------------------------

### Single Objects

- String
  - Format is the string encapsulated by double quotation marks:
        `"String Value"`

- Integer
  - Format is a whole number not contained by double quotes: `37`

- Float
  - Format is a decimal number not contained by double quotes, which
        may or may not use scientific notation:
    -   `3.402823E+38`
    -   `-48.6`

- Double
  - Format is a decimal number not contained by double quotes, which
        may or may not use scientific notation:
    -   `-1.79769313486232E+308`
    -   `503.827`

- Char
  - Format is a single character, which may or may not be printable.

- Boolean
  - Format is a Boolean reserved variable: `$true` or `$false`

### Collection Objects

- Array
  - Value uses the following syntax: `@( )`

- Hash Table
  - Value uses the following syntax: `@{ }`

- PSCustomObject
  - Value uses the following weakly-typed syntax:
        `[PSCustomObject]@{}`

- Ordered Dictionary
  - Value uses the following weakly-typed syntax: `[Ordered]@{}`

Common Operators in PowerShell
------------------------------

- Parenthesis `()` typically contain:
  - Code that has a higher precedence and should be evaluated before
        surrounding code (just as is done in a math equation).
  - Values for an array: `@(15,20,37,12,22)`
  - Arguments for a method: `methodName(arg1,arg2)`
  - Commands within an expandable string
  - Variable in an expandable string when a property of that variable is to become part of the string.

- Squiggly braces `{}` typically contain:
  - Code blocks (groups of one or more commands) called by other
        commands, such as \"if\", \"foreach-object\", or \"else\".
  - Key:Value pairs for a hash table or ordered dictionary.
  - Key:Value pairs, arrays, and objects within a PSCustomObject.
  - In JSON: Specifies an object.

- Brackets `[]` typically contain:
  - Index Operators -- Selects objects from an indexed location,
        like an array or hash table.
  - Cast operators -- Limits objects to a specified type.
    -   When used on a variable, hard-types that variable forcing it
 to take only values of that type.
    -   When used on a value, soft-types that value, specifying that$type the variable should be.
  - In JSON: Specifies an array.

- Double quotes `"` typically contain:

  - **Expandable strings**, which expands the value of any enclosed
        variables. (e.g. `Write-Host "This is $answer"` yields *This is
        somestringvaluefromthevariable*)
    -   To expand/access the operation or property of an object
 within a string, expression mode must be used by enclosing
 the variable with its member inside of a \$() syntax.
 Example: "This is \$(\$varName.propertyName)"
    -   Expression mode can also be used with commands: "The date is
 \$(Get-Date)"
  - Regular Expressions (RegEx).

- Single quotes `'` typically contain:
  - **Literal strings**, where variables are not evaluated/expanded.
        (e.g. \'This is \$answer\' yields *This is \$answer*)

- Dereference Operator is a period: `.`
  - Used between an object and its member to reference the member.
        For instance: (Get-Volume).DriveLetter references the
        DriveLetter member of the object(s) returned by the Get-Volume
        command.
  - You can also reference custom objects, as in this XML example:
    -   \$euro = \[Char\]8364 \#Note that this example's variable is
 not strongly typed, but the value is given a type.
    -   \[XML\]\$xmlDoc =
 \'\<book\>\<title\>1984\</title\>\<author\>Orwell\</author\>\<price\>\' +
 \$euro + \'10\</price\>\</book\>\'
    -   \$xmlDoc.book

- Dot Sourcing operator is also a period: `.`
  - Calls another script into current scope to run. Allows for
        modularity, where each script does a single thing, but they can
        work together.
  - Example: . .\\otherScript.ps1
  - Example: . C:\\MyScripts\\SomeOtherScript.ps1

- Static Member operator is a double colon: `::`
  - Static members can be called without instantiating an instance
        of that type, and belong to the type (class) itself.
  - Examples:
    -   `[Char]::MaxValue`
    -   `[Char]::IsWhiteSpace(' ') #Returns True`

- Call Operator is an ampersand: `&`
  - Calls non-PowerShell commands to run within the PowerShell
        script.
  - PowerShell will continue to run the next lines of the script
        without waiting for the called command to complete, unless you
        pipe the call operator to Out-Null. Example: &
        c:\\programName\\uninstall001.exe \| Out-Null
  - Example: `& git config --global user.email myEmail@contoso.com`
  - The Call Operator also converts an argument into an expression:
    -   `$cmd = "Get-Process"; $cmd #Returns the string "Get-Process"`
    -   `& $cmd #Returns an actual list of processes`

- Chaining Operator is a semi-colon: `;`
  - Chains several commands together on one line.
  - Primary difference between using this and just having each
        command be on its own line, is that subsequent chained commands
        will inherit the output format of the first command. For
        example, with the following chained command, the GetType method
        would normally output in Table format by default, but instead
        outputs as format List, because that's the default format for
        the Process object type assigned to \$myVar:
    -   `$myVar = Get-Process -Name lsass ; $myVar ; $myVar.Gettype()`

- Some other operators include redirect, split, join, format, range,
    and subexpression.

Arrays
------

- An array is a type of fixed-length collection.
- Arrays contain a collection of indexed values.
- Index starts at 0 and increments by 1 for each additional entry.
- Represented in PowerShell by the \"at\" symbol preceding opening and
    closing parenthesis: `@()`
- Represented in JSON by square bracket operators: `[]`
- Comma-separated values are placed within the parenthesis/brackets on
    the same line or multiple lines.
- Retrieving values from an array is achieved using an index value.
    Example: **\$arrayVariable\[5\]** retrieves the contents of the
    6^th^ item in the array (counting begins at 0).
  - Example: If **\$arrayVar = @(\"First\",\"Second\",\"Third\")**
        then **\$arrayVar\[2\]** will return **Third**. Remember that
        the first item in the array resides at index 0.
- Arrays are fixed-length, meaning they cannot grow or shrink, which
    is why the .Add() method does not work. The append assignment
    operator (+=) appears to increase the size of the array, but behind
    the scenes a new, larger array is being created and the variable
    pointed to the new array.

Hash Tables
-----------

- A Hash Table is a type of collection.
- Is a collection of key:value pairs, where keys are unique.
- Pairs are semi-colon separated or line separated (on separate lines)
    from other pairs.
- Represented in PowerShell with an \"at\" symbol an squiggly braces:
    **@{}**
- Example:
  - \$hashTableVariable = @{ \"Name\"=\"Alice\"; \"Age\"=40;
        \"Present\"=\$true }
- You can force the Hash Table to keep the order given to it when it
    is created by defining it as an ordered dictionary.
  - \$hashTableVariable = \[Ordered\]@{ \"Name\"=\"Alice\";
        \"Age\"=40; \"Present\"=\$true }
- Retrieving values from a Hash Table
  - \$hashTableVariable.keys would return Name, Age, and Present.
  - \$hashTableVariable.values would return Alice,40, and \$true
  - \$hashTableVariable.Name would return Alice
  - ...and so on.
- If any of the keys in the hash table collide with one of the
    property names of the Hash Table type (e.g. \"keys\" or \"values\"),
    then use PSBase:
  - If you set:
    - `$hashTableVariable = @{ "Name"="Alice"; "Age"=40; "Present"=$true; "Keys"=$true }` then...
  - `$hashTableVariable.PSBase.keys` returns Name, Age, Present,
        and Keys
  - `$hashTableVariable.Keys` returns \$true

Other Objects
-------

- Contains a collection of key:value pairs, where keys are unique
    within a given object.
- Similar to a hash table, but can contain a more complex series of
    nested arrays and PSCustomObjects.
- Often represented in PowerShell as: `[PSCustomObject]@{}`
- Represented in JSON by opening and closing braces: `{}`
- Type
  - The type of object. For example:
    -   An array is type \"Object\" with a BaseType of
 \"System.Array\".
    -   A string is type \"String\" with a BaseType of
 \"System.Object\".
  - The type of object contained in a variable can be used with the
        syntax **\$variable.gettype()**
- Members
  - Methods
    -   Actions you can perform on or with the object.
    -   For example: System.String supports the method \"Split\",
 which splits a value into multiple values in an array.
    -   Dereference operator example: `$objectVariable.methodName()`
    -   Typing **\$variable = \"These Words\"** then typing
 **\$variable.split(\" \")** splits on the spaces in the
 string and returns an array with the two values \"These\"
 and \"Words\".
    -   Specifying the method name **without the parenthesis** will
 give you the available **method overload definitions**
 instead of processing the method. This can tell you what
 parameter sets are accepted by the method.
    -   For example:
        -   \$objectVariable.methodName
        -   \[System.Environment\]::GetEnvironmentVariable
  - Properties
    -   Dereference operator example: \$objectVariable.propertyName
    -   Information about an object. For example:
    -   System.Array has the property \"Length\". So using
     **\$arrayVariable.Length** will return the number of
     values in the array.
    -   Properties can be retrieved like so:
    -   From a variable containing one or more objects:
     **\$objectVariable.propertyName**
    -   From a single object in a variable containing several
     objects (as an array):
     **\$objectVariable\[0\].propertyName**
    -   From output of a command:
     **(Get-SomethingThatReturnsObjects).propertyName**
    -   From sub-properties:
     **\$objectVariable.propertyName.subPropertyName**
  - Properties and Methods for an Object contained in a variable can be
    obtained with the syntax **\$variable \| Get-Member**
  - Analogy using a **bicycle**
    - The type could be \"Bicycle\" or \"Bicycle.MountainBike\"
    - Some properties would be its color, the last time it was ridden,
        and the number of gears it has (Color, LastRideTime, and
        NumberOfGears).
    - Some methods could be PedalBike, Disassemble, SwapWheels, or
        SellBike.
    - Referencing and manipulating this hypothetical object:
      -   Assign object reference to a variable: **\$objectVar =
 Get-FitnessObject --Name \"MountainBike\"**
      -   Find out all of the methods and properties of the object:
 **\$objectVar \| Get-Member**
      -   Reference a property of the object: **\$objectVar.Color**
      -   Disassemble the object: **\$objectVar.Disassemble(0,5)**

Assignment Operators
--------------------

Placed between a variable and one or more values in order to assign or
modify the variable\'s value.  After the entire command to the right of the assignment operator generates output, the variable is assigned to reference that output.  This is important to remember when piping is used.

Generic Example: `$variable = "someStringValue"`

| Operation          | Operator | Effect                             |
|----|----|----|
| Equals             | =        | Sets variable to the value provided, such as **\$variable = \"stringValue\"** sets the value to \"stringValue\" and **\$variable = 10** sets the value to 10.|
| Increase or Append | +=       | Increases or appends the variable by the value provided. **\$variable += 10** adds 10 to the existing value, then sets the variable to the new value. \$variable += @(\"string\") appends the provided string to an existing array.|
| Decrease           | -=       | Decreases the variable by the      value provided.                    |
| Multiply or Append | \*=      | Multiplies or appends the variable by the value provided.             **\$variable \*= 10** multiplies   the variable by 10, then sets it   to this new value. Append works    the same as it does for +=         |
| Divide             | /=       | Divides the variable by the value  provided. **\$variable /= 10**     divides the variable by 10, then   sets it to this new value.         |
| Modulus            | %=       | Divides the value of a variable by the specified value and then       assigns the remainder (modulus) to the variable.                                                         Example: If \$variable equals 10,  then \$variable %= 3 will set the  variable\'s value to 1 (10 modulus 3 equals 1).                       |
| Increment          | ++       | Increases the value of a variable, assignable property, or array element by 1. Example \$variable++ takes the current variable and increases its value by 1.          |
| Decrement          | \--      | Decreases the value of a variable, assignable property, or array element by 1.|

Comparison and Type Operators
-----------------------------

Placed between a test value and a reference value. Value on the left
determines the type, and value on the right will be converted to that
type if possible.

Generic Example: (\$a --operator \$b) compares value \$a with value \$b

|Operation&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Operator&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Returns \"true\" in the statement (\$a -operator \$b) if...|
|----|----|----|
|Less Than|-lt|A is less than B|
|Greater Than|-gt|A is greater than B|
|Equal To|-eq|A is equal to B|
|Less Than or Equal To|-le|A is less than or equal to B|
|Greater Than or Equal To|-ge|A is greater than or equal to B|
|Not Equal To|-ne|A is not equal to B|
|Like|-like|A is like B where B contains wildcards. (example: \"something\" --like \"\*ethin\*\"|
|Not Like|-notlike|A is not like B where B contains wildcards|
|Match|-match|A matches B where B is regex (a regular expression)|
|Not Match|-notmatch|A does not match B where B is a regex|
|Contains|-contains|B exists within collection A|
|Not Contains|-notcontains|B does not exist within collection A|
|In|-in|A is in collection B|
|Not In|-notin|A is not in collection B|
|Replace|-replace|(Special case, not a comparison operator) Replaces a string pattern|
|Is|-is|A is the same [type]{.underline} of object as B|
|Is Not|-isnot|A is not the same [type]{.underline} of object as B|
|As|-as|Converts object A's type (input) to another type B. Example: (Get-Date) -as \[String\]|

**Important**: When comparing \$Null with an array, place \$null on the
left side of the comparison.

Logical Operators
-----------------

Returns Boolean values (true or false) when comparing two expressions or
statements.

|Operation&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Command|Returns \"true\" when connecting expressions and statements if...|
|----|----|----|
|And|-and|The expressions/statements are both/all true.|
|Or|-or|At least one of the expressions/statements are true.|
|Exclusive Or|-xor|Only one of the expressions/statements are true.|
|Not|-not|Statement(s) is/are not true.|

Pipeline Operators
------------------

- The pipeline is used to pass objects from commands to other
    commands.

- The pipe symbol \"\|\" is used to separate the commands. Objects are
    passed, starting with the left-most command, to the right.

Example:
**Get-SomeObjects \| Where-Object { \$\_.DisplayName
    -notlike \"A\*\" } \| Sort-Object \| Format-List**

- The first command returns one or more objects, and then passes
        them to the second command.

- The second command filters the objects, and passes only the ones
        where the DisplayName property does not begin with the letter
        \"A\" to the third command.

- The third command Sorts the objects alphabetically, and then
        passes them in this order to the fourth command.

- The fourth command displays the objects passed to in as a list
        in the order received.

- When dealing with piped objects, it is best to filter as early (as
    far to the left) as possible, to reduce processing overhead.

Example 2:
**\$collection = \$biggerCollection \| Where-Object {
    \$\_.location -ne \"New York\" }**

- In this example, the collection \"\$biggerCollection\" is piped
        (passed) to the Where-Object command.

- The Where-Object command filters out all of the objects with a
        location property equal to \"New York\".

- The variable \"\$collection\" is set to contain only this
        filtered list. Because it is a value assignment operation \"=\", it stays to the left of the pipeline rather than being placed to the right. Assignment Operators carry a lower precedence than pipeline operators do, so pipeline operators are evaluated first without the need for parenthesis.

If/Then
-------

- \"**If**\" tests one or more expressions/statements and runs code in the
    squiggly braces if it returns true.

- \"**ElseIf**\" does the same thing as \"If\", but is only evaluated if
    [previous]{.underline} If and ElseIf statements in the same If
    statement return false.

- \"**Else**\" runs the code in its squiggly braces if all previous If and
    ElseIf statements returned false.

Example:
```
If ($variable -eq 10) {
    Do-This
} elseif ($variable -gt 10) {
    Do-ThisOtherThing
} else {
    Do-SomethingElse
}
```

- If the variable's value is equal to 10 the \"Do-This\" cmdlet runs.
- If not, then if the variable is greater than 10 the \"Do-ThisOtherThing\" cmdlet runs.
- If not, then the \"Do-SomethingElse\" cmdlet runs.
- Parenthesis can be used to force the expressions to be evaluated in
    a specific order.

Example: `if ((($var1 -eq 10) -and ($var2 -lt 50)) -or ($var3 -le 4))`

Loops
-----

### While

- Runs a loop continuously while an expression returns true.

- Syntax: While ( This-ReturnsTrue ) { Do-This }

- Only evaluates the expression at the beginning of each loop:

  - Will not run at all if expression returns false initially.

  - If a value changes mid-loop which would cause the expression to
        return false, the current loop still completes.

### Do-While and Do-Until

- Repeatedly executes a code block while or until an expression
    evaluates as true.

- Syntax:

  - `Do { Some-Commands } While ( $variable -ne "String" )`

  - `Do { Some-Commands } Until ( $variable -ne $false )`

- Do-Until and Do-While evaluates the expression at the end of each
    loop, so the loop runs at least once.

### Foreach and ForEach-Object

- **Foreach**: Steps/loops through all of the objects in a collection
    (such as an array), and sets the first variable to reference the
    current object.

  - Example: `foreach ( $item in $collection ) { Do-SomethingTo $item }`

  - Typically, **foreach** is more performant than a **for** statement for smaller collections, and **for** is more performant than **foreach** on larger collections.

- **ForEach-Object**: Steps/loops through a collection passed to it
    from the pipeline, and references the current object with **\$\_ or
    \$PSItem**

  - Example: `$collection | ForEach-Object { Do-SomethingTo $_ }`

### For

- Loops through code repeatedly based on pre-defined number of
    iterations.

- Syntax: For ( initializer; condition; increment ) { code }

- Example: For ( \$a=1; \$a --le 10; \$a++ ) { Write-Host \$a }

  - In this example, the variable is initialized with a value of 1
        and the loop runs as long as it is 10 or less, incrementing by 1
        with each iteration. Note the use of semi-colons rather than
        commas.

RegEx
=====

RegEx Reference Sheet
---------------------

| **RegEx Example**| **Type**| **Description**|
|-----------------------|--------------------|-----------------------|
| z| Character| Match **one** non-reserved  character given (z matches z, 2 matches 2, etc.)|
| \[xyz\]| Character Group| Match **any one of several**non-reserved   characters given.|
| \[a-fA-Z0-9 -\~\]| Character Group| Match **any one of several** characters given **in ranges. (Example: \[a-f0-9\] matches one hex digit.)**|
| \[0-9z\_.-\]| Character Group| Match **one of several** characters in **both ranges and individually. Hyphen must be last if used.**|
| \[\]().\\\^\$\|?\*+{} | Reserved| Must be escaped, except within a character group (Brackets excepted, and hyphen must be last character in a character group).|
| \\\$| Escape| **Escapes** the **reserved**  character that comes **after it**, so the reserved character can be matched.|
| (regex\|regex)| Or statement| Match any one of provided regex patterns.|
| (regex(regex\|regex)) | Nested Parenthesis | Inner parenthesis contains the **Or** statement, and outer contains regex that goes along with it.|
| \\d or \\D| Character| Decimal digit or __not__ decimal digit.|
| \\w or \\W| Character| Word character or __not__ word character (a-zA-Z\_0-9).|
| \\s or \\S| Character| Whitespace or __not__ whitespace character. |
| \\w\*| Quantifier| Match previous character, \[\] group, or () group **0 to infinity** times.|
| \\w+| Quantifier| Match previous character, \[\] group, or () group **1 to infinity** times.|
| \\w?| Quantifier| Match previous character, \[\] group, or () group **0 to 1** times.|
| \\w{n}| Quantifier| Match previous character, \[\] group, or () group **exactly n** times,where n is an integer of 0 or more.|
| \\w{n,}| Quantifier| Match previous character, \[\] group, or () group **at least n** times,where n is an integer of 0 or more.|
| \\w{n,m}| Quantifier| Match previous character, \[\] group, or () group **from n to m** times,where n and m are integers of 0 or more.|
| \^regex| Anchor| Match must occur at **beginning of string**.|
| regex\$| Anchor| Match must occur at **end of string**.|
| \^regex\$| Anchors| Match must be **entire string**.|
| \\b| Anchors| "Word Boundary". Match must be between a word character (usually numerals and letters) and a non-word character.|
| Period: .| Wildcard| Match **any character one time**.|
| \\t \\n \\r| Other escapes| Tab, Newline, and Carriage Return respectively.|

RegEx Tricks
------------

To extract a substring from a larger string based on what it's
surrounded by:

`[regex]::Match($_, '\"nofollow\">([\w\s\d]+)</a></span>').Groups[1].Value`

Where \$\_ is the input object (string), and the substring to match is
encased in parenthesis within the regex. Groups\[1\] calls out the
BackReference \#1, which is encased in the parenthesis.

Lookahead:

Match the "q" where it is not followed by a "z": `q(?!z)`

Match the "q" where it is followed by a "z": `q(?=z)`

Any regex can be in a lookahead. Even capturing groups inside the
lookahead can be back-referenced both within and outside of the
lookahead.

Lookbehind:

Match the "q" where it is not preceded by a "z": `(?\<!z)q`

Match the "q" where it is preceded by a "z": `(?\<=z)q`

Significant restrictions may exist in Lookbehind regex, so keep it
simple for these.

Capturing Groups:

Replacements:

Note that -replace doesn't change the variable's value, but rather the
output of the command.

Remove space at beginning of string: `$variable -replace '^\s\b',''`

Remove extra spaces in string: `$variable -replace '\s+',' '`

RegEx Examples for Azure
------------------------

Note: RegEx (Regular Expressions) allows for pattern matching, to
validate that a string matches a certain pattern. Below are examples of
RegEx matches for Azure resources and configuration, using
ValidatePattern for PowerShell script or function parameters.

Availability Set Name

- **Rules**: 1-80 characters, starting with letter or number, ending
    with letter number or underscore, and containing all of these plus
    periods and hyphens.

- `[ValidatePattern("^([a-zA-Z0-9]|[a-zA-Z0-9][\w.-]{0,78}\w)$")]`

IPv4 Address

- **Rules**: (0.0.0.0 through 255.255.255.255)

- `[ValidatePattern("^(25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9][0-9]|[0-9]{1})(\.(25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9][0-9]|[0-9]{1})){3}$")]`

IPv4 Address Range (CIDR Notation)

- **Rules**: (0.0.0.0/1 through 255.255.255.255/32)

- `[ValidatePattern("^(25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9][0-9]|[0-9])(\.(25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9][0-9]|[0-9])){3}/(3[0-2]|[1-2][0-9]|[1-9])$")]`

Key Vault Name

- **Rules**: Length 3-24, alphanumeric and dashes, cannot start with number,
    begin with letter, end with letter or digit, no consecutive hyphens.

- `[ValidatePattern("^[a-zA-Z]((-[a-zA-Z0-9]|[a-zA-Z0-9][a-zA-Z0-9]?){1,11}|(-[a-zA-Z0-9]|[a-zA-Z0-9][a-zA-Z0-9]?){1,10}[a-zA-Z0-9]?-?)[a-zA-Z0-9]$")]`

Key Vault URL (Azure Government Only)

- **Rules**: `https://validkeyvaultname.vault.usgovcloudapi.net/`

- `[ValidatePattern("^https://[a-zA-Z]((-[a-zA-Z0-9]|[a-zA-Z0-9][a-zA-Z0-9]?){1,11}|(-[a-zA-Z0-9]|[a-zA-Z0-9][a-zA-Z0-9]?){1,10}[a-zA-Z0-9]?-?)[a-zA-Z0-9]\.vault\.usgovcloudapi\.net/$")]`

Key Vault URL (Azure Commercial Only)

- **Rules**: `https://validkeyvaultname.vault.azure.net/`

- `[ValidatePattern("^https://[a-zA-Z]((-[a-zA-Z0-9]|[a-zA-Z0-9][a-zA-Z0-9]?){1,11}|(-[a-zA-Z0-9]|[a-zA-Z0-9][a-zA-Z0-9]?){1,10}[a-zA-Z0-9]?-?)[a-zA-Z0-9]\.vault\.azure\.net/$")]`

Key Vault Resource ID

- **Rules**:
    `/subscriptions/01234567-89ab-cdef-4444-555555555555/resourceGroups/rgName/providers/Microsoft.KeyVault/vaults/validVaultName`

- `[ValidatePattern("^/subscriptions/[a-f0-9]{8}-[a-f0-9]{4}-[a-f0-9]{4}-[a-f0-9]{4}-[a-f0-9]{12}/resourceGroups/[\w.()-]{0,89}[\w()-]/providers/Microsoft.KeyVault/vaults/[a-zA-Z]((-[a-zA-Z0-9]|[a-zA-Z0-9][a-zA-Z0-9]?){1,11}|(-[a-zA-Z0-9]|[a-zA-Z0-9][a-zA-Z0-9]?){1,10}[a-zA-Z0-9]?-?)[a-zA-Z0-9]$")]`

Location (Azure Government)

- **Rules**: N/A

- `[ValidateSet("usgovvirginia","usgovtexas","usgovarizona")]`

NSG Name

- **Rules**: 1-80 characters, starting with letter or number, ending
    with letter number or underscore, and containing all of these plus
    periods and hyphens.

- `[ValidatePattern("^([a-zA-Z0-9]|[a-zA-Z0-9][\w.-]{0,78}\w)$")]`

- Note: First part of Or statement a pipe "|" is required to allow for
    single-character name. Second part allows for 2-80 characters.

Resource Group Name

- **Rules**: 1-90 characters, Alphanumeric, underscore, period,
    parenthesis, and hyphen. Can't end in period.

- `[ValidatePattern("^[\w.()-]{0,89}[\w()-]$")]`

Storage Account Name

- **Rules**: 3-24 characters, only lower-case letters and numbers.

- `[ValidatePattern("^[a-z0-9]{3,24}$")]`
 
Storage Account Container Name

- **Rules**: 3-63 characters, starting and ending with a letter or number, and containing any of these
    plus single hyphens (no multiple hyphens).

- `[ValidatePattern("^[a-z0-9](?!.*--)[a-z0-9-]{1,61}[a-z0-9]$")]`

NOTE:  This uses a negative lookahead, like so: (?!.*--)
- (?!) – This is the syntax for a negative lookahead.
- .* – This means "any sequence of characters." It's a wildcard, allowing the lookahead to scan the entire string.
- -- – This is the forbidden pattern. If -- is found anywhere in the string, the regex fails to match.
 
Subnet Name

- **Rules**: 1-80 characters, beginning with a letter or number,
    ending a with letter, number, or underscore, and containing any of
    these plus periods and hyphens.

- `[ValidatePattern("^([a-zA-Z0-9]|[a-zA-Z0-9][\w.-]{0,78}\w)$")]`

- Note: First part of Or statement a pipe "|" is required to allow for
    single-character name. Second part allows for 2-80 characters.

Subscription ID

- **Rules**: Hyphen-separated groups of lower-case hexadecimal
    characters in the pattern 8-4-4-4-12

- `[ValidatePattern("^[a-f0-9]{8}-[a-f0-9]{4}-[a-f0-9]{4}-[a-f0-9]{4}-[a-f0-9]{12}$", Options = 'None')]`

Virtual Network Name

- **Rules**: 2-64 characters, starting with a letter or number, ending
    with a letter, number, or underscore, and containing any of these
    plus periods and hyphens.

- `[ValidatePattern("^[a-zA-Z0-9][\w.-]{0,62}\w$")]`

Virtual Machine Name

- **Rules**: 1-15 characters, begin and end with letter or number, can
    also contain hyphens.

- `[ValidatePattern("^([a-zA-Z0-9]|[a-zA-Z0-9][a-zA-Z0-9-]{0,13}[a-zA-Z0-9])$")]`

### RegEx Modes

(?i) makes the regex case insensitive.
(?c) makes the regex case sensitive. Only supported by Tcl.
(?x) turn on free-spacing mode.
(?t) turn off free-spacing mode. Only supported by Tcl.
(?xx) turn on free-spacing mode, also in character classes. Supported by Perl 5.26 and PCRE2 10.30.
(?s) for “single line mode” makes the dot match all characters, including line breaks. Not supported by Ruby. In Tcl, (?s) also makes the caret and dollar match at the start and end of the string only.
(?m) for “multi-line mode” makes the caret and dollar match at the start and end of each line in the subject string. In Ruby, (?m) makes the dot match all characters, without affecting the caret and dollar which always match at the start and end of each line in Ruby. In Tcl, (?m) also prevents the dot from matching line breaks.
(?p) in Tcl makes the caret and dollar match at the start and the end of each line, and makes the dot match line breaks.
(?w) in Tcl makes the caret and dollar match only at the start and the end of the subject string, and prevents the dot from matching line breaks.
(?n) turns all unnamed groups into non-capturing groups. Only supported by .NET, XRegExp, and the JGsoft flavor. In Tcl, (?n) is the same as (?m).
(?J) allows duplicate group names. Only supported by PCRE and languages that use it such as Delphi, PHP and R.
(?U) turns on “ungreedy mode”, which switches the syntax for greedy and lazy quantifiers. So (?U)a* is lazy and (?U)a*? is greedy. Only supported by PCRE and languages that use it. Its use is strongly discouraged because it confuses the meaning of the standard quantifier syntax.
(?d) corresponds with UNIX_LINES in Java, which makes the dot, caret, and dollar treat only the newline character \n as a line break, instead of recognizing all line break characters from the Unicode standard. Whether they match or don’t match (at) line breaks depends on (?s) and (?m).
(?b) makes Tcl interpret the regex as a POSIX BRE.
(?e) makes Tcl interpret the regex as a POSIX ERE.
(?q) makes Tcl interpret the regex as a literal string (minus the (?q) characters).
(?X) makes escaping letters with a backslash an error if that combination is not a valid regex token. Only supported by PCRE and languages that use it.

Scripts
===================

Defining Parameters
-------------------

### Basic param example

You can define parameters for a script or function using the param
command. For example:

```
Param (
    [String]$someVariable,
    [Int]$someIntegerVariable
)
````

### Parameter/Variable Attributes

Note that all of these with the exception of the "Parameter" attribute
can also be assigned to variables outside the param block.

Parameters can be defined and validated, as per the following examples:

- `Switch`

- `ValidateRange(60,9999)`

- `ValidateSet("High","Medium","Low")`

- `ValidateScript({Test-Path $_ -PathType 'Container'})`

- `Alias("CN","MachineName")`

- `AllowNull()] & [AllowEmptyString()] &
    [AllowEmptyCollection()`

- `ValidateCount(1,5)`

- `ValidateLength(1,15)`

- `ValidatePattern("regexHere")`

- `ValidateNotNull()] & [ValidateNotNullOrEmpty()`

- `Parameter(argument=value,argument=value)`

  - Some valid "parameter" attribute arguments:

    -   Mandatory

    -   HelpMessage

    -   DontShow

    -   ParameterSetName

    -   Position

    -   ValueFromPipeline

    -   ValueFromPipelineByPropertyName

### Example Parameters with Attributes

``` powershell
Param (

    [Switch]
    $SetSecurity,

    [ValidatePattern("\w{1,14}[a-zA-Z]")]
    [String]$resourceName,

    [Parameter(Mandatory=$true,HelpMessage="This is a descriptive text about this variable.")]
    [Array]$arrayVariable,

    [SecureString]$password

)
```

\#Requires
----------

Adding the comment \#Requires anywhere in a PowerShell script (as it
applies globally) forces a check of the defined condition. The check
must return true in order for the script to run.

`#Requires -Version <N>[.<n>]`

`#Requires -PSSnapin <PSSnapin-Name> [-Version <N>[.<n>]]`

`#Requires -Modules { <Module-Name> | <Hashtable> }`

`#Requires -PSEdition <PSEdition-Name>`

`#Requires -ShellId <ShellId>`

`#Requires --RunAsAdministrator`

Note: \#Requires can be placed prior to the Params block, if desired.

Help Text
---------

Adding help text to a script can assist others in understanding the
purpose and usage of that script. Below is an example block for defining
help text:

```
<#

.SYNOPSIS

Short description text here.

.DESCRIPTION

Long descriptive text here.

.PARAMETER ParameterName

Description of the purpose and usage of this particular parameter.

.EXAMPLE

Example usage here, including the script\'s name with its parameters and
arguments.

#>

```
Additionally, a script can be made easier to read by including
ISE-collapsible sections through the \#region statement. For example:

```
#region Create new Resource Group

New-AzResourceGroup @params

#endregion
```

Other PowerShell 
=================

Command Reference
-----------------

### Basic and Miscellaneous Cmdlets
- Get-Help *partofdesiredcommand* –ShowWindow
- Get-History
- Get-Command: List commands
- Get-Command -Verb Suspend
- Get-Command -Noun *Computer
- Clear-Host (cls)
- Set-Location (cd)
- Get-ChildItem (dir)
- Get-Content (cat)
- Copy-Item (copy)
- Update-Help
- **Throw "xxx"**: Throws an exception with a message.
- Get-Help on receiving command to see whether parameters accept pipeline input, and if it's by value and/or name
- **Read-Host**: Get input from user
- **Some-Command \| more** Displays the output a page at a time

### PowerShell Modules
- Get-PackageProvider -ListAvailable
- Install-PackageProvider -Name NuGet -minimumVersion 2.8.5.208 –Force
- Find-Module: Find modules online, can pipe to Install-Module
- Install-Module –AllowClobber:  Downloads and installs a module (elevated)
- Update-Module: Updates one or more installed modules
- Import-Module:  Adds installed module to current session
- Get-Module –ListAvailable: List locally-available modules, like PowerShellGet
- Get-PSRepository
- Set-PSRepository -InstallationPolicy Trusted -Name PSGallery
- Register-PSRepository
- Unregister-PSRepository

### Miscellaneous Powerful/Useful Commands
- CmdletBinding(SupportsShouldProcess=$true)]:  Provides access to extended parameters like WhatIf and Confirm for your function which would not normally have them.
- Get-ExecutionPolicy
- Set-ExecutionPolicy RemoteSigned
- Get-Member: Get all properties and methods for another Cmdlet or object. Example: Get-Service | Get-Member or $c | Get-Member
- Where-Object
- ForEach-Object { Do Things }
- Foreach ($newVar in $array) { Do Things using $newVar }
- Get-Command –Verb VerbName
- Get-Command –Noun NounName
- Ampersand (&): Sends variables to called script (e.g. & .\script.ps1)
- Single Dot (.):  Send/Receive variables with called script
- Out-Null:  When a command is piped to this, output is suppressed
- Send-MailMessage
- To get PowerShell working on a new Azure VM, so you can install az modules:
```
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
Install-PackageProvider -name nuget -MinimumVersion 2.8.5.208 -Force
Get-PackageProvider -ListAvailable
Register-PSRepository -Default
Install-Module Az
```

### Parameters
- -WhatIf
- -Confirm
- -Verbose
- -Full or -Detailed (for Get-Help)
- -ShowWindow (for Get-Help)
- -Online (for Get-Help)
- -ErrorAction SilentlyContinue
- [Switch]
- [ValidateRange(60,9999)]
- [ValidateSet("foo","bar")]
- [ValidateScript({Test-Path $_ -PathType 'Container'})]
- [Alias("CN","MachineName")]
- [AllowNull()] & [AllowEmptyString()] & [AllowEmptyCollection()]
- [ValidateCount(1,5)]
- [ValidateLength(1,15)]
- [ValidatePattern("regexHere")]
- [ValidateNotNull()] & [ValidateNotNullOrEmpty()]
- [Parameter(attribute=value,attribute=value)]
- Mandatory=$true
- HelpMessage="Message here"
- DontShow
- ParameterSetName="ParameterSet1"
- Position=0
- ValueFromPipeline=$true
- ValueFromPipelineByPropertyName=$true

### Variable Commands
- $_ = Current Object
- $using:<variablename> passes a variable into an Invoke-Command command
- $MyVar = 12345
- [int]$MyVar = 3.14
- [int[]]$MyVar = 3.14,2.6,8
- Expression Mode:  $($name.length)
- $MyVar = Get-Service bits | $MyVar.stop()
- ${c:\test.txt} = Variable is a file, letting you store between sessions.
- Numbers - Integers, Floating Point, and Double
- Strings - Characters surrounded by quotation marks
- Single Quotes (Exact):  'Hello $A' yields Hello, $A
- Double Quotes (Expanded):  "Hello $A" yields Hello, Person
- Backtick/Grave Accent (Break Character):  "Hello `$A" yields Hello, $A
- Boolean - $True or $False
- $USING:variableName:  To bring external variable into an Invoke-Command, Start-Job, or InlineScript in the script workflow.
- [System.Collections.IDictionary]$var = @{}
- Remove-Variable $variableName

### Loops/Processing
- Do {this} while (this is going on)
- Do {this} until (this happens)
- Alternatively: Until (this) {do this}
- While (this) {do this}
- For ( $a=1; $a –le 10; $a++ ) { Write-Host $a }
- ForEach-Object { $_.Name; $_.CreationTime }
- ForEach ($var in $arrayVar) {do this using $var as reference}
- If (this) {do this} elseif (this) {do this} else {do this}
- Switch ($a) { "Value1" { Result 1 } "Value2" { Result 2 } Default {Default Result} }
- Start-Job –Scriptblock {} = Runs commands as a job
- Get-Job | Wait-Job = Waits for jobs to complete
- Get-Job | Receive-Job = Gets output from jobs
- Curly braces contain code
- Parenthesis contain conditions
- Parenthesis can also contain code which should process first:
- (some code that outputs an object).property
- Continue: Quits current loop iteration and continues to next iteration of same loop.
- Break:  Stop the current loop entirely.
- Return:  Break current loop entirely and return to calling scope.
- Exit:  Break everything, including calling scope.

### Array Cmdlets
- Initialize/Clear:  $a = @()
- Set:  $a = @("ABC", 1.2, (get-date))
- Display all:  $a
- Retrieve value:  $a[2]
- Retrieve multiple values:  $a[1,2,6]
- Retrieve range of values:  $a[0..7]
- Add to:  $a += @("Value")
- Change item:  $a[0] = "DEF"
- Compare to array:
- If ( $test –in @('compare1','compare2') { <output if $test matches one of the compare items in the array> }

### Hash Table Cmdlets
- Initialize/Clear:  $Hash = @{}
- Set:  $Hash = @{ UserID = "MikeB"; "Phone Number" = "555-555-1234"
- Retrieve:  $Hash["UserID"]
- Add to:  $Hash += @{UPN = "Mike@contoso.com"}
- Change Value:  $Hash["UserID"] = "MikeB"
- Display:  $Hash
- [Ordered]: Used before "@" to denote that order should stay as defined
- ForEach-Object:  Use $HashVariable.GetEnumerator() | ForEach-Object {} to crawl through a hash table's entries like you would an array.

### Drives
- Cert: Certificate Store
- Env: Environment Variables
- Example: Env:ComputerName
- Function:
- HKLM: HKey_Local_Machine in Registry
- HKCU: HKey_Current_User in Registry
- Variable:
- WSMan:
- AD: Active DIrectory
- Alias:

### Operators/Comparisons/Math
- Standard:  + - / *
- Modulus:  %
- Comparison:  -gt –lt –eq –neq –ge –le
- Pattern matching:  -match –contains –like –in
- Logical:  -and –or –not
- Compound:  
- ++ 
- \-- 
- +=
- Get-Random

### Formatting and Format-Related
- Format-List
- Format-Table
- Format-Wide
- Format-Custom
- Sort-Object
- **\`r\`n**:  Carriage return and line feed, for example ``Write-Host "`r`nNew Line Here"``
- Here String:
```
@"
String contents go here
"@
```
- String Array:  [string[]]$var = "foo","bar",1,2

### Other Basics
- **[]** means parameter takes multiple values
- **\#** means comment
- **<##>** surrounds a multi-line comment block
- **$variable.Method()**: Invokes a method.
- **Get-Host**
- **Get-ComputerInfo**
- **$variable.GetType().FullName**: Gets information about a variable.
- **$MyInvocation.InvocationName**: Gives name of current Function
- **$variable.psobject.properties** to get psobject properties
- **Some-Cmdlet 5>.\output.txt** Redirects stream 5 (debug) output to "output.txt"

### Input/Output
- Read-Host (prompted input)
- Write-Host
- Get-Content (read file)
- Import-CSV
- Output-File
- Export-CSV
- ConvertTo-HTML
- ConvertTo-JSON & ConvertFrom-JSON

### Objects
- Get-Object
- Select-Property
- Select-Object
- get-Azresource | Where-Object { $_.ResourceGroupName -eq "RGName" } | select-object Name,ResourceType | format-table
- Compare-Object
- Group-Object
- Measure-Object
- [PSCustomObject]$C defined then properties referenced with $C.psobject.properties.name

### Error Handling
- $ErrorActionPreference = 'SilentlyContinue':  Suppress Errors
- Write-Host:  Writes to the screen
- Write-Warning:  Writes non-terminating warning
- Write-Error:  Writes non-terminating error
- Throw:  Writes terminating error
- Exit 1: Terminates with exit code 1

### Pipeline
- Cmdlet 1 | Cmdlet 2 – The object returned by Cmdlet 1 is manipulated by Cmdlet 2
- $variable = Cmdlet 1 | Cmdlet 2 – The $variable will be set to the result of whatever Cmdlet 2 does with the object sent to it by Cmdlet 1

### Remoting
- Enable-PSRemoting: To set up machine for remote PowerShell execution
- $session = New-PSSession -computer $RemoteServer
- Invoke-Command -session $s -scriptblock { Do stuff }

### Custom Properties
- Get-ADComputer -filter * | Select-Object -Property name , @{Name='ComputerName';Expression={$_.name}}
- This creates a new property of "ComputerName" for the ADComputer object

### Desired State Configuration
- Requirements:  WMF, WinRM, DSC Role, PowerShell, PowerShellGet module
- Find- and Install-Module xPSDesired* or PSDesired*
- List installed DSC modules:  Get-DscResource | Select-Object Name,Module,Properties | Format-Table -AutoSize
- Get info about a DSC module:  (Get-DSCResource | where name -eq File).Properties | Format-Table
- New-DSCCheckSum
- New-Guid

### Azure
- Install-Module AZ
- Import-Module AZ
- Get-AzEnvironment –Name azureusgovernment
- Connect-AzAccount -environment azureusgovernment
- Remove-AzAccount: Logs out of your account
- Get-AzComputeResourceSku | where-object { $_.locations.contains("usgovvirginia")}
- Get-AzVMImageSku -location usgovvirginia -publishername MicrosoftWindowsServer -offer "WindowsServer"
- Select-AzSubscription -subscription subscriptionName
- New-AzRresourcegroup -name rgname -location "usgovvirginia"
- New-AzResourceGroupDeployment -name mydeployment -resourcegroupname rgname -TemplateFile 'C:\ azure\template.json' –armtemplateparameter 12345
- Test-AzResourceGroupDeployment
- Get-AzResourceGroup
- Get-AzVM -ResourceGroup psdsctesting
- Get-AzResourceProvider -ListAvailable | Select-Object ProviderNamespace, RegistrationState
- $env:PSModulePath:  All paths searched when finding PowerShell modules.

**NOTE**: The Azure examples given above assume you have the current AZ
module installed. If you are using the older AzureRM module, you would
replace \"-az\" with \"-Az\" in each command.

Other
-------------------------------

### Calling Non-PowerShell Commands

To call a command line-style command, such as a git command or an
executable, use the ampersand: **&**

`& git config --system --list`

`& "C:\folder\filename.exe" /SilentInstall /NoRestart`

You can also pipe this to Out-Null to force PowerShell to wait until the
operation completes:

`& $uninstallFile /VERYSILENT /NORESTART | Out-Null`

### Backtick/Grave Accent

- Place at end of current line for line continuation. (e.g.
    Get-Service \| \`)

- Force literal character to be special in a literal string. (e.g. \$a
    = 'The variable value is \`\$variableName')

- Force special character to be literal in an expandable string. (e.g.
    \$a = "The variable name is \`\$variableName")

  - \`0 = Null

  - \`a = Alert

  - \`b = Backspace

  - \`f = Form feed

  - \`n = New line (Advances to beginning of next line)

  - \`r = Carriage return (Returns to beginning of current line)

  - \`t = Horizontal tab

  - \`v = Vertical tab

### Stop Parsing

Used to temporarily stop parsing PowerShell syntax, such as when special
characters to external programs.

Syntax is: \--%

Parsing is halted until the next NewLine or Pipe character

\#This fails because "CI" isn't a PowerShell command:

`icacls X:\\VMS /grant Dom\\HVAdmin:(CI)F`

\#This succeeds because \--% stops PowerShell parsing:

`Icacls X:\VMS --% /grant Dom\HVAdmin:(CI)F`

### Get Culture and Parse DateTime 

\$EnAu =
\[System.Globalization.CultureInfo\]::GetCultures("AllCultures") \|
Where-Object displayName -match 'Australia'

\$parsedCultureDate = \[DateTime\]::Parse('17/06/2018', \$EnAu)

Efficient Coding 
----------------

|Not Efficient|Efficient|Description|
|-----|-----|-----|
|1|2|3|
|PS> <code>Some-Command \| Out-Null</code>|PS> <code>[Void]Some-Command</code><br>PS> <code>Some-Command > $null</code><br>PS> <code>Out-Null -InputObject {Some-Command}</code>|Piping to Out-Null in order to suppress output adds processing overhead.|
|PS> <code>[Array]$myarr = @()</code><br>PS> <code>1..500000 \| Foreach-Object { $myarr += $_ }</code>|PS> <code>$myarrlist = [System.Collections.ArrayList]@()</code><br>PS> <code>1..500000 \| Foreach-Object { [void]$myarrlist.add($_) }</code>|Repeatedly adding objects to an array requires a new array of increasingly large size be created over and over again, because arrays cannot change in size once created.<br>An arraylist's add method is far more efficient for this purpose.  In this example [void] is used to supress output.|

JSON
============

Introduction
------------

JSON (JavaScript Object Notation) is a lightweight data-interchange
format.

JSON consists of Key:Value pairs, where Keys are Strings and values can
be Objects, Arrays, Strings, Numbers, Boolean values (true and false),
or Null.

Pairs are comma-delimited from other pairs.

Because values can be Objects or Arrays, the nesting of these two value
types are possible.

Object and JSON Examples/Comparison
-----------------------------------

The following two examples represent the [same]{.underline} object in
both PowerShell and JSON formats. In PowerShell this creates the object
and stores it in the \$PeeringResource variable, for use in
programmatically creating or updating an ARM template.

|PowerShell|ARM Template (JSON)|
|-|-|
|$PeeringResource = [PSCustomObject]@{  <br>&nbsp;&nbsp;&nbsp;&nbsp;type    = "Microsoft.Network/virtualNetworks/virtualNetworkPeerings"  <br>&nbsp;&nbsp;&nbsp;&nbsp;name    = "[concat(variables('vnetName'), '/', variables('peeringName'))]"  <br>&nbsp;&nbsp;&nbsp;&nbsp;apiVersion = "2018-01-01"  <br>&nbsp;&nbsp;&nbsp;&nbsp;scale      = $null  <br>&nbsp;&nbsp;&nbsp;&nbsp;properties = [PSCustomObject]@{  <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RemoteVirtualNetwork       = [PSCustomObject]@{  <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;id                     = "[parameters('removeVNetId')]"  <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}  <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;allowVirtualNetworkAccess  = $true  <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;allowForwardedTraffic      = $false  <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;allowGatewayTransit        = $false  <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;useRemoteGateways          = $false  <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;remoteAddressSpace         = [PSCustomObject]@{  <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;addressPrefixes        = @(  <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"[variables('remoteAddressPrefix1')]"  <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)  <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}  <br>&nbsp;&nbsp;&nbsp;&nbsp;}  <br>&nbsp;&nbsp;&nbsp;&nbsp;dependsOn = @()}|{<br>&nbsp;&nbsp;&nbsp;&nbsp;"type":&nbsp;"Microsoft.Network/virtualNetworks/virtualNetworkPeerings&nbsp;",<br>&nbsp;&nbsp;&nbsp;&nbsp;"name":&nbsp;"[concat(variables('vnetName'),&nbsp;'/',&nbsp;variables('peeringName'))]",<br>&nbsp;&nbsp;&nbsp;&nbsp;"apiVersion":&nbsp;"2018-01-01",<br>&nbsp;&nbsp;&nbsp;&nbsp;"scale":&nbsp;null,<br>&nbsp;&nbsp;&nbsp;&nbsp;"properties":&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"RemoteVirtualNetwork":&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"id":&nbsp;"[parameters('removeVNetId')]"<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"allowVirtualNetworkAccess":&nbsp;true<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"allowForwardedTraffic":&nbsp;false<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"allowGatewayTransit":&nbsp;false<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"useRemoteGateways":&nbsp;false<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"remoteAddressSpace":&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"addressPrefixes":&nbsp;[<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"[variables('remoteAddressPrefix1')]"<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;]<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;"dependsOn"&nbsp;=&nbsp;[]<br>}
|

Git
===========

Git Principles
--------------

**Workspace** (Working Tree) ---> **Index** (Staging Area) ---> **Repository** (local) ---> **Repository** (remote)

Git Operations
--------------

  |Command|Description|
  |----|----|
  |push|Update remote refs along with associated objects (uploads staged changes from local repo to remote repository).|
  |fetch|Downloads from remote repo to local repository.|
  |commit|Record changes in the index to the local repo. Can copy all changes directly from the Workspace using the --a switch (commit --a).|
  |checkout or checkout HEAD|Updates files in the workspace to match what is in the index or local repo (HEAD).|
  |diff or diff HEAD|Compares diffs (differences) between the workspace version of a file and its index or local repo (HEAD) versions.|
  |clone|Clone a repository into a new directory.|
  |pull|Fetch from and integrate with another repository or a local branch.|
  |add|Add file contents to the index.|

Appendix
========

PowerShell Preference Variables
-------------------------------

| Variable Name | Default Value | Other Valid Values |
|----|----|----|
| User variable: PSExecutionPolicyPreference||
| User variable: PSModulePath||
| \$ConfirmPreference | High | Medium, Low |
| \$DebugPreference | SilentlyContinue | Stop, Inquire, Continue |
| \$ErrorActionPreference | Continue | Stop, Inquire, Suspend, SilentlyContinue |
| \$ErrorView | NormalView | CategoryView |
| \$FormatEnumerationLimit | 4 | Int32 Integers |
|  \$InformationPreference | SilentlyContinue | Stop, Inquire, Continue, Suspend|
| \$LogCommandHealthEvent | False (not logged) | True |
|  \$LogCommandLifecycleEvent | False (not logged) | True |
|  \$LogEngineHealthEvent | True (logged) | False |
|  \$LogEngineLifecycleEvent | True (logged) | False |
|  \$LogProviderLifecycleEvent | True (logged) | False |
|  \$LogProviderHealthEvent | True (logged) | False |
|  \$MaximumAliasCount | 4096 | Int32: 1024 to 32768 |
| \$MaximumDriveCount | 4096 | Int32: 1024 to 32768 |
| \$MaximumErrorCount | 256 | Int32: 256 to 32768 |
| \$MaximumFunctionCount | 4096 | Int32: 1024 to 32768 |
| \$MaximumHistoryCount  | 4096 | Int32: 1 to 32768 |
| \$MaximumVariableCount |4096 | Int32: 1024 to 32768 |
| \$OFS | (Space character (\" \")) | Another character |
| \$OutputEncoding | ASCIIEncoding object | Objects derived from an Encoding class, such as ASCIIEncoding, S BCSCodePageEncoding, UTF7Encoding, UTF8Encoding, UTF32Encoding, and UnicodeEncoding. |
| \$ProgressPreference | Continue | Stop, Inquire, SilentlyContinue |
| \$PSDefaultParameterValues | (None -- empty hash table) | The value of \$PSDefaultParameterValues is a hash table where the key consists of the cmdlet name and parameter name separated by a colon (:<span></span>) and the value is a custom default value that you specify. |
| \$PSEmailServer | (None) | Default email server |
| \$PSModuleAutoLoadingPreference | All | ModuleQualified, None |
| \$PSSessionApplicationName | WSMAN | |
|  \$PSSessionConfigurationName | htt<span></span>p://schemas.microsoft.com/PowerShell/microsoft.PowerShell | |
| \$PSSessionOption | (See below) | |
| \$VerbosePreference | SilentlyContinue | Stop, Inquire, Continue |
| \$WarningPreference | Continue | Stop, Inquire, SilentlyContinue |
| \$WhatIfPreference = 0 | 0 | 1 |

\$PSSessionOption contains an object,
(System.Management.Automation.Remoting.PSSessionObject), which itself
has multiple properties with default values.

