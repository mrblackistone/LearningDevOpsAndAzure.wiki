# Table of Contents

<!-- TOC -->

- [Table of Contents](#table-of-contents)
- [Introduction](#introduction)
  - [Value Types](#value-types)
  - [User-Defined Data Types](#user-defined-data-types)
  - [Syntax](#syntax)
  - [Symbolic Names](#symbolic-names)
- [Parameters](#parameters)
- [Variables](#variables)
- [Resources](#resources)
  - [Defining Resources](#defining-resources)
  - [Referencing Existing Resources](#referencing-existing-resources)
  - [Conditional and Iterative Resource Deployments](#conditional-and-iterative-resource-deployments)
- [Functions](#functions)
  - [Tenant Function](#tenant-function)
  - [Subscription Function](#subscription-function)
  - [ResourceGroup Function](#resourcegroup-function)
  - [Union Function](#union-function)
  - [ResourceID Function](#resourceid-function)
  - [Concat Function](#concat-function)
  - [Split Function](#split-function)
  - [Items Function](#items-function)
  - [JSON Function](#json-function)
  - [Map Fuction](#map-fuction)
  - [Filter Function](#filter-function)
  - [Flatten Function](#flatten-function)
  - [Reduce Function](#reduce-function)
- [Operators](#operators)
  - [Accessor Operators](#accessor-operators)
  - [Comparison Operators](#comparison-operators)
  - [Logical Operators](#logical-operators)
  - [Null-forgiving Operators](#null-forgiving-operators)
  - [Safe-dereference](#safe-dereference)
  - [Spread](#spread)
  - [Coalesce](#coalesce)
  - [Conditional Expression (Ternary)](#conditional-expression-ternary)
  - [Other](#other)
- [Scopes](#scopes)
  - [Tenant Level](#tenant-level)
  - [Management Group Level](#management-group-level)
  - [Subscription Level](#subscription-level)
- [Modules](#modules)
- [Outputs and Troubleshooting](#outputs-and-troubleshooting)
  - [Error Handling](#error-handling)
  - [Outputs](#outputs)
- [Appendix](#appendix)
  - [Sample Template](#sample-template)

<!-- /TOC -->

<div class="page"/>

# Introduction

Bicep is an indentation-based format for declaring Azure resource configurations.

Benefits of Bicep include:
- Concise format
- Easier to read
- Ability to provide a multi-line string using multiple lines in the template.

This document will approach the introduction of Bicep concepts from the standpoint of someone who is already familiar with JSON-based ARM templates.  In fact, Bicep templates are still converted into JSON ARM templates behind the scenes during a deployment to Azure.

Detailed information and examples can be found online at Microsoft's learning site:  https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/

&nbsp;  

## Value Types

As with ARM/JSON, Bicep supports strings, booleans, integers, objects (dictionaries), and arrays.  Strings are enclosed with single quotes `' '`, wheres booleans and integers are not.

```c
var thisIsAnInteger = 5
var thisIsAString =  'some string'
var thisIsABoolean = true
```

Multi-line strings are also supported and use the same format as docstrings in Python, beginning with a triple single quote and a newline `'''` and ending with a triple single quote `'''`. However, multi-line strings cannot contain expression injection, escaping, or triple single quotes.  They are read by the interpreter literally and no translation of their contents is performed.

```python
var thisIsAMultilineString = '''
line 1
line 2
${this injection won't work}
This escaping won't work: \r\n'''
var someOtherVar = 'value'
```

In Bicep, arrays and objects must be declared on multiple lines and, like YAML but unlike JSON, do not have comma-separated members.

For example:

```c
var AnObject = {
  key1: 'stringValue1'
  key2: 5
  key3: true
  key4: resourceGroup().name
}

var AnArray = [
  'stringValue1'
  5
  true
  resourceGroup().name
]
```

## User-Defined Data Types

Types let you define custom value types.  For instance, parameters accept strings, objects, bools, etc. natively.  But by defining types, you can construct what inputs to those parameters look like.  
Types allow you to define expected properties, the number of properties allowed, allowed values, etc.


```bicep
param location string = resourceGroup().location

type storageAccountSkuType = 'Standard_LRS' | 'Standard_GRS'

type storageAccountConfigType = {
  name: string
  sku: storageAccountSkuType
}

param storageAccountConfig storageAccountConfigType

resource storageAccount 'Microsoft.Storage/storageAccounts@2023-04-01' = {
  name: storageAccountConfig.name
  location: location
  sku: {
    name: storageAccountConfig.sku
  }
  kind: 'StorageV2'
}
```

&nbsp;  

## Syntax

Unlike ARM templates, Bicep allows for the addition of comments using a double solidus (two forward slashes) for an inline comment, or a solidus and asterisk for a block comment.

```c
//This is a comment

/*
This is a 
block comment.
*/
```

Additionally, whereas JSON wraps both keys and string values in double quotes, Bicep wraps string values in single quotes and doesn't use any quotation marks for the key.

JSON example:
```json
"key1": "string value"
```

Bicep example:
```yaml
key1: 'string value'
```

&nbsp;  

## Symbolic Names

In Bicep, every parameter, variable, module, and resource has a symbolic name, which must be unique within the template.  This is different from an ARM template where, for instance, a parameter can have the same name as a variable.  These symbolic names are **case-sensitive**.

Symbolic names are used to reference each item within the template.  Some examples:
- A variable's value that references the value of a parameter.
- A resource's dependsOn statement referencing the symbolic name of another resource.
- A property of a resource that uses a value from parameters or variables.

Symbolic names provide access to properties, for example: `_resourceSymbolicName.properties.propertyName` or `_resourceSymbolicName.tags['Environment']`

Since it's possible to reference a property that may not exist or may have a null value, you can implement "call safety" through the use of a nullable by placing a question mark in front of the property's name:  `_myResourceSymbolicName.tags.?Environment`

You can also stack nullables, in cases where both the property and its parent property(ies) may not exist:  `_myResourceSymbolicName.properties.?parent.?child`

<div class="page"/>

# Parameters

In a Bicep template, parameters are declared using the `param` keyword using the format `param SymbolicNameOfTheParameter <dataType> = <defaultValue>` where "`<dataType>`" is the type of value (string, bool, int, object, or array) and where the default value assignment is optional.

In Bicep you can also use **decorators**, which precede the param declaration and are identified by the `@` symbol, to identify a parameter as secure, give it a description, or provide input validation.

| Decorator      | Valid value types |
|----------------|-------------------|
| @description() | All               |
| @allowed()     | All               |
| @metadata()    | All               |
| @secure()      | String or Object  |
| @minValue()    | Int               |
| @maxValue()    | Int               |
| @minLength()   | Array or String   |
| @maxLength()   | Array or String   |

Some examples:

```c
param DeployFirewall bool = false
param NumberOfVMs int = 3

@minLength(3)
@maxLength(40)
param VMBaseNameWithMinAndMaxLength string = 'myapp'

@description('This is a description of the purpose of this parameter')
@secure()
param MySecureString string

@metadata({
  key1: 'value1'
})
@allowed([
  'Standard_LRS'
  'Premium_LRS'
])
param StringWithAllowedValues string = 'Standard_LRS'

@minValue(0)
@maxValue(50)
param IntegerWithMinimumAndMaximumAllowedValues
```

<div class="page"/>

# Variables

In a Bicep template, variables are declared using the `var` keyword and using the format `var variableName = <value>`.  Unlike parameters, the value type is not explicitly declared.

Some example variable declarations:

```c
param AString string = 'another string'

var booleanValue = true
var integerValue = 5
var stringValue = 'some value'
var stringUsingParamValueInjection = 'some string plus ${AString}'  //yields 'some string plus another string'
var stringUsingFunctions = uniqueString(resourceGroup().id)
var stringUsingExpressionInjection = 'some string plus ${uniqueString(resourceGroup().id)}'
```

The syntax `${}` is used to embed functions or references to symbolic names within strings and replaces the need to use the concat() function for this purpose.  Functions are discussed later in this document.

<div class="page"/>

# Resources

In a Bicep template, resources are declared with the `resource` keyword and typically use the format:
```c
resource symbolicName 'resourceProvider/resourceType@APIVersion' = {}
```

&nbsp;  

## Defining Resources

Simple example using dependsOn:

```c
param Region string = resourceGroup().location

resource nsgSymbolicNameInTemplate 'Microsoft.Network/networkSecurityGroups@2021-08-01' = {
  name: 'nsgResourceNameInAzure'
  location: Region
  tags: {
    Environment: 'Dev'
    CostCenter: '12345'
  }
  properties: {}
}

resource virtualNetwork 'Microsoft.Network/virtualNetworks@2021-08-01' = {
  name: 'vnetResourceNameInAzure'
  location: Region
  tags: {
    Environment: 'Dev'
    CostCenter: '12345'
  }
  dependsOn: [
    nsgSymbolicNameInTemplate
  ]
  properties: {}
}
```

&nbsp;  

## Referencing Existing Resources

You can also reference existing resources that aren't defined in the current template using the `existing` keyword, in either the current scope or a different scope.

Same subscription and resource group:

```c
resource symbolicName 'Microsoft.Network/networkSecurityGroups@2022-05-01' existing = {
  name: resourceNameInAzure
}
```

Same subscription, different resource group:

```c
resource symbolicName 'Microsoft.Network/networkSecurityGroups@2022-05-01' existing = {
  name: resourceNameInAzure
  scope: resourceGroup(otherRgName)
}
```

Different subscription and resource group:

```c
resource symbolicName 'Microsoft.Network/networkSecurityGroups@2022-05-01' existing = {
  name: resourceNameInAzure
  scope: resourceGroup(otherSubscriptionId, otherRgName)
}
```

## Conditional and Iterative Resource Deployments

Resources can also be deployed conditionally:

- `if (condition) {}`

And by iterating through a collection:

- Iterate through an Array
   - `[ for itemName in arrayName: {} ]` iterates through all members of an array.  "itemName" is used within the resource's block to reference the current member of the array.
   - `[ for (itemName, indexValue) in collectionName: {} ]` iterates through all members of an array, but also makes the current index value of the array (indexValue) available for use within the resource's block.

- Iterate a certain number of times
   - `[ for indexValue in range(startIndex, numberOfElements): {} ]` uses the range() function to iterate beginning at a certain number for a certain number of times (e.g. 0 through 5 would be starting at 0 and iterating 6 times, or `range(0,6)`).  "indexValue" is used within the resource's block to reference the current integer.

- Iterate through an object
   - `[ for itemName in items(objectName): {} ]` uses the items() function to convert members of an object into an array, then iterates through them.

And you can combine the two to iterate conditionally:

- `[ for itemName in collectionName: if(condition) {} ]` iterates through members of a collection where a specified condition is true.

<hr>

Example `if (condition) {}` block:

```c
param DeployNSG bool = true

resource nsgSymbolicNameInTemplate 'Microsoft.Network/networkSecurityGroups@2021-08-01' = if (DeployNSG) {
  name: 'nsgResourceNameInAzure'
  location: Region
  properties: {}
}
```

Note:  The condition must be a symbolic name, comparison operation, or function that returns a boolean value.  Here's another example using a function:

```c
param NSGName = ''

resource nsgSymbolicNameInTemplate 'Microsoft.Network/networkSecurityGroups@2021-08-01' = if (length(NSGName) > 0) {
  name: 'nsgResourceNameInAzure'
  location: Region
  properties: {}
}
```

<hr>

Example `[for itemName in arrayName: {}]` block:

```c
param NameList array = [
  'subnet'
  'nic'
]

resource nsgLoop 'Microsoft.Network/networkSecurityGroups@2021-08-01' = [for nsgPurpose in NameList: {
  name: 'nsg-${nsgPurpose}'
}]
```

This will deploy NSGs with the following names because it iterates through all members of the collection (NameList):

- nsg-subnet
- nsg-nic

<hr>

Example `[ for (itemName, indexValue) in collectionName: {} ]` block:

```c
param NameList array = [
  'subnet'
  'nic'
  'nic'
]

resource nsgLoop 'Microsoft.Network/networkSecurityGroups@2021-08-01' = [for (nsgPurpose, purposeIndex) in NameList: {
  name: 'nsg-${nsgPurpose}-${purposeIndex}'
}]
```

This will deploy NSGs with the following names because it iterates through all members (nsgPurpose) of the collection (NameList) and also returns each one's index value (purposeIndex):

- nsg-subnet-0
- nsg-nic-1
- nsg-nic-2

<hr>

Example `[ for indexValue in range(startIndex, numberOfElements): {} ]` block:

```c
param NameList array = [
  'rtv'
  'sxg'
  'qar'
  'hhl'
  'vbm'
  'plr'
]
param RecordToStartAt int = 2
param HowManyToDeploy int = 3

resource nsgLoop 'Microsoft.Network/networkSecurityGroups@2021-08-01' = [for indexValue in range(RecordToStartAt,HowManyToDeploy): {
  name: 'nsg-${NameList[indexValue]}'
}]
```

This will deploy NSGs with the following names, because it starts at index 2 (RecordToStartAt) and is instructed to reference three elements (HowManyToDeploy):

- nsg-qar
- nsg-hhl
- nsg-vbm

<hr>

Example `[ for itemName in items(objectName): {} ]` block:

```c
param nsgValues object = {
  nsg1: {
    name: 'nsg-westus1'
    location: 'westus'
  }
  nsg2: {
    name: 'nsg-east1'
    location: 'eastus'
  }
}

resource nsg 'Microsoft.Network/networkSecurityGroups@2020-06-01' = [for nsg in items(nsgValues): {
  name: nsg.value.name
  location: nsg.value.location
}]
```

<hr>

Example `[ for itemName in arrayName: if (condition) {} ]` block:

```c
param NameList array = [
  'subnet'
  'nic'
  'example'
]
param DeployNSGs bool

resource nsgLoop 'Microsoft.Network/networkSecurityGroups@2021-08-01' = [for nsgPurpose in NameList: if (nsgPurpose != 'example' ) {
  name: 'nsg-${nsgPurpose}'
}]
```

This will deploy NSGs with the following names because it iterates through all members of the collection (NameList), but only when the value is not equal to 'example':

- nsg-subnet
- nsg-nic

Note:  The condition must be a symbolic name, comparison operation, or function that returns a boolean value.


<div class="page"/>

# Functions

Bicep functions are discussed in depth at this link:  https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/bicep-functions

In this section you will be introduced only to the most common or useful functions, or ones used elsewhere in this document.

Some ARM functions such as comparison operators like greater() are replaced with standard programmatic Operators in Bicep.  Please see the "Operators" section for more details.

&nbsp;  

## Tenant Function

`tenant()` is most often used to retrieve the current Tenant ID, and is also used to set scope.

```c
var tenantId = tenant().tenantId
```

&nbsp;  

## Subscription Function

`subscripion()` is most often used to retrieve the current Subscription ID, and is also used to set scope.

```c
var subscriptionId = subscription().subscriptionId
```

&nbsp;  

## ResourceGroup Function

`resourceGroup()` is most often used to get the name or location (region) of a resource group, and is also used to set scope. 

```c
param Region string = resourceGroup().location
```

&nbsp;  

## Union Function

`union()` combines the elements of two or more objects or arrays into a single object or array, respectively.  This is particularly useful if you want to have a template that includes a mandatory set of tags all resources should have, but also want to allow the template to ingest additional custom tags through a parameter.  For example:

```c
param CustomTags object

var MandatoryTags = {
  CostCenter: '12345'
}
var Tags = union(CustomTags, MandatoryTags)

resource MyNSG 'Microsoft.Network/networkSecurityGroups@2022-05-01' = {
  name: 'MyNSG'
  tags: Tags
}
```

&nbsp;  

## ResourceID Function

`resourceId()` allows you to dynamically create a resource ID using some key bits of information, per the examples below.  (For these examples the resource name and its symbolic name within the template are both "MyNSG".)

Same Subscription and Resource Group:

`resourceId('Microsoft.Network/networkSecurityGroups', 'MyNSG')`

Same Subscription, Different Resource Group:

`resourceId('ResourceGroupName', 'Microsoft.Network/networkSecurityGroups', 'MyNSG')`

Different Subscription and Resource Group:

`resourceId('11111111-1111-1111-1111-111111111111', 'ResourceGroupName', 'Microsoft.Network/networkSecurityGroups', 'MyNSG')`

In Bicep, you can reference another resource in the same template with symbolic name and "id" property instead of using the resourceId() function:

`MyNSG.id`

&nbsp;  

## Concat Function

`concat()` in Bicep is different than in ARM templates.  In Bicep it's only used to combine arrays.  It is no longer used to create strings because that can now be done through the use of expression injection: `${}`

&nbsp;  

## Split Function

`split()` is used to split a string containing delimiters into an array of values.  For example, a resource ID can be split into its constituent parts such as subscription ID, provider, resource name, resource group, resource type, etc.

```c
param InputResourceId string

var InputSubscriptionId = split(InputResourceId, '/')[2]
```

So the resource ID "/subscription/11111111-1111-1111-1111-111111111111/resourceGroups/rgname/providers/Microsoft.Network/virtualNetworks/vnetname/subnets/subnetname" would be split into an array as follows:

```c
[
  '',
  'subscriptions'
  '11111111-1111-1111-1111-111111111111'
  'resourceGroups'
  'rgName'
  'providers'
  'Microsoft.Network'
  'virtualNetworks'
  'vnetname'
  'subnets'
  'subnetname
]
```

&nbsp;  

## Items Function

`items()` converts an object into an array.  Each object will have a key property and a value property that allows you to reference the key and value of each element of the original object respectively.

So this object...

```c
{
  key1: {
    name: 'some name'
    types: 8
  }
  key2: {
    name: 'some other name'
    types: 5
  }
}
```

...is converted into this array of objects...

```c
[
  {
    key: 'key1'
    value: {
      name: 'some name'
      types: 8
    }
  }
  {
    key: 'key2'
    value: {
      name: 'some other name'
      types: 5
    }
  }
]
```

&nbsp;  

## JSON Function

`json()` takes a string and converts it to JSON.  One instance where this is necessary is when you need to reference a user-assigned managed identity within a virtual machine's resource block.  This particular reference is atypical because the resource ID of the managed identity is the "key" of the key:value pair, and its value is an empty object.

In the example below the json() function is used because the managed identity reference needs to look something like the following:

```c
userAssignedIdentities: {
  '/subscriptions/11111111-1111-1111-1111-111111111111/resourceGroups/resourceGroupName/providers/Microsoft.ManagedIdentity/userAssignedIdentities/myapp-1-dev': {}
}
```

But since you cannot use functions within an object's key to generate the resource ID, you have to do so as part of the generation of a string, and then use the json() function to convert that string into the JSON that will be used in either an ARM or Bicep template.  The example below uses Bicep.

```c
param VMCount int = 1
param Stage string = 'dev'
param Region string = 'usgovvirginia'
resource AVDSessionHosts 'Microsoft.Compute/virtualMachines@2022-03-01' = [for index in range(1, VMCount): {
  name: 'myapp-${index}-${Stage}'
  location: Region
  dependsOn: [
    AVDHostPool
    ManagedIdentities
    NetworkInterfaces
  ]
  identity: {
    type: 'UserAssigned'
    userAssignedIdentities: json('{"${resourceId('Microsoft.ManagedIdentity/userAssignedIdentities', 'myapp-${index}-${Stage}')}": {}}')
  }
  properties: {}
}

```

## Map Fuction

TODO

## Filter Function

TODO

## Flatten Function

TODO

## Reduce Function

TODO

<div class="page"/>

# Operators

Bicep operators are covered in depth at this link:  https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/operators

Below is a summary table of all current operators, followed by more detailed descriptions.

| Operator | Name                          | Type           | Example(s) |
|:--------:|-------------------------------|----------------|------------|
| []       | Index                         | Accessor       | `arrayName[0]`<br>`objectName['keyName']` |
| .        | Property                      | Accessor       | `resourceSymbolicName.properties.parent.child`<br>`resourceSymbolicName.tags['Environment']` |
| ::       | Nested Resource               | Accessor       | `parentResourceSymbolicName::childResourceSymbolicName` |
| .        | Function<br>getSecret() and list*() only | Accessor | `keyVaultSymbolicName.getSecret('secretName')`<br>`resourceSymbolicName.list()`<br>`resourceSymbolicName.listKeys()`<br>`resourceSymbolicName.listKeyVault()`<br>`resourceSymbolicName.listSecrets()` |
| >=       | Greater than or equal to      | Comparison     | `a >= b`   |
| >        | Greater than                  | Comparison     | `a > b`    |
| <=       | Less than or equal to         | Comparison     | `a <= b`   |
| <        | Less than                     | Comparison     | `a < b`    |
| ==       | Equal to                      | Comparison     | `a == b`   |
| !=       | Not equal to                  | Comparison     | `a != b`   |
| =~       | Case-insensitive equal to     | Comparison     | `a =~ b`   |
| !~       | Case-insensitive not equal to | Comparison     | `a !~ b`   |
| &&       | And                           | Logical        | `a && b`   |
| \|\|     | Or                            | Logical        | `a \|\| b` |
| !        | Not                           | Logical        | `!a`       |
| ??       | Coalesce                      | Logical        | `a ?? b`   |
| ? :      | Conditional expression        | Logical        | `isThisTrue ? ifSo : ifNot` |
| !        | Unary Postfix                 | Null-forgiving | `first(filter(paramInput, ref => ref.poolSize > 1))!` |
| *        | Multiply                      | Numeric | `var nodes = poolSize * pools` |
| /        | Divide                        | Numeric | `var poolSize = nodes / pools` |
| %        | Modulo                        | Numeric | `var excessNodes = nodes % poolSize` |
| +        | Add                           | Numeric | `var newPools = pools + toAdd` |
| -        | Subtract                      | Numeric | `var newPools = pools - toRemove` |
| -        | Unary minus                   | Numeric | `var toRemove = -throttleDownStep` |
| ?        | Safe-dereference              | Safe-dereference | `resource.properties.?enableVmProtection`<br>`resource.properties.subnets[?0].?properties.?natGateway` |
| ...      | Spread                        | Spread  | `var obj2 = { key2: 'value2', ...obj1 }`<br>`var arr2 = [15, 7, 28, ...arr1, 66, 12]` |

## Accessor Operators

**Index accessor** - This is used to reference values within an object or array.  For an object you reference the value of a key:value pair by its key.  For an array you reference values by their numeric index (location) within the array.

Examples:

- Object:  `objectName['keyName']`
- Array: `arrayName[0]`

**Property accessor** - This is used to reference values within an object by property names.  This can consist of several layers of properties, and can also include index accessors.

Examples:

```bicep
// Single level:
   // A resource:
      symbolicName.location
   // A variable of type "object":
      objectVar.size
   // A parameter of type "object":
      ObjectParam.sku

// Multiple levels:
symbolicName.properties.displayName

// Including index accessor(s):
vnet.properties.subnets[0].name
```

**Function accessor** - The function accessor is only available for the getSecret() function and for the four list*() functions.

Examples:

```bicep
keyVaultSymbolicName.getSecret('secretName')
resourceSymbolicName.list()
resourceSymbolicName.listKeys()
resourceSymbolicName.listKeyVault()
resourceSymbolicName.listSecrets()
```

**Nested resource accessor** - This is used to reference a nested (child) resource within a parent resource from outside of that parent.  Within the parent resource, you only have to use the nested resource's symbolic name.

```bicep
resource _parent 'Microsoft.ResourceProvider/parentResourceType@2024-01-01' = {
  name: 'parent'
  location: 'usgovvirginia'

  resource _nested 'childResourceType' = {
    name: 'nested'
    properties: {
      displayName: 'Nested child resource'
    }
  }
}

output nestedDisplayName string = _parent::_nested.properties.displayName //outputs the string "Nested child resource"
```

## Comparison Operators

Comparison operators are the same as most scripting/programming languages, for instance:  `>`, `<`, `>=`, `<=`, `==`, and `!=`.  Bicep also has `=~` for "case-insensitive equals" and `!~` for "case-insensitive not-equals".

```bicep
var1 = 5
var2 = 6
var3 = var1 < var2 // Value of this variable will be boolean 'true'
```

## Logical Operators

Common logical operators are AND `&&`, OR `||`, and NOT `!`.

```bicep
var var1 = 5
var var2 = 5
var var3 = var1 == 5 && var2 == 5 // The value of var3 will be boolean 'true' because both expressions are true.
var var4 = var1 == 5 || var2 == 5 // The value of var4 will be boolean 'true' because at least one expression is true.
var var5 = !(var1 == 5 || var2 == 5) // The value of var5 will be boolean 'false' because it reverses the boolean value returned by the expression.
```

Others include coalesce `??` and the conditional expression `? :`

Coalesce returns the first non-null value from a sequence of two or more expressions, evaluated from left to right

```bicep
var expression1 = null
var expression2 = 42
var expression3 = 12
var var1 = expression1 ?? expression2
// var1 will be set to the same value as variable "expression2", because variable "expression1" returned null, and because expression 2 was non-null and to the left of expression 3.  Otherwise it would have been set to the value of "expression1", if it had a value, or to "expression3" if both 1 and 2 were null.
```

A Conditional Expression evaluates if an expression is true, returning one value if it is, and another if it is not.

```bicep
var isThisTrue = false
var ifSoSetVar1ToThisValue = 'It was true'
ifNotSetVar1ToThisValue = 'It was false'
var var1 = isThisTrue ? ifSoSetVar1ToThisValue : ifNotSetVar1ToThisValue
// var1's value will be set to the string "It was false"
```

## Null-forgiving Operators

In some circumstances, you will get an error like `Expected a value of type "string" but the provided value is of type "null | string".`

To resolve this, you can append the null-forgiving operator "!" to the end of the expression representing the value.

Example:  
```bicep
param inputString string

output outString string = first(skip(split(inputString, '/'), 1))!
```
**Unary postfix** - This null-forgiving (or null-suppression) operator is used during compilation to suppress nullable warnings for the preceding expression.  It changes the assigned type of the expression from `null | <type>` to `<type>`.  To use it, place an exclamation point after the expression.

Example:

```bicep
first(filter(paramInput, ref => ref.poolSize > 1))!
```

Numeric operators operate on number values, such as integers.  These are well understood across languages, so I will not go into detail how they work here.

## Safe-dereference

The safe-dereference operator helps to prevent errors that can occur when attempting to access properties or elements without proper knowledge of their existence or value.

It can take the following forms:  
<base>.?<property>  
<base>[?<index>]  

The safe-dereference operators are short-circuiting. That is, if one operation in a chain of conditional member or element access operations returns null, the rest of the chain doesn't execute. In the following example, .?name isn't evaluated if storageAccountsettings[?i] evaluates to null:  

```bicep
param storageAccountSettings array = []
param storageCount int
param location string = resourceGroup().location

resource storage 'Microsoft.Storage/storageAccounts@2023-04-01' = [for i in range(0, storageCount): {
  name: storageAccountSettings[?i].?name ?? 'defaultname'
  location: storageAccountSettings[?i].?location ?? location
  kind: storageAccountSettings[?i].?kind ?? 'StorageV2'
  sku: {
    name: storageAccountSettings[?i].?sku ?? 'Standard_GRS'
  }
}]
## Numeric Operators

- **Multiply** - Multiplies two integers.
- **Divide** - Divides an integer by another.
- **Modulo** - Returns the remainer of dividing an integer by another.
- **Add** - Adds integers.
- **Subtract** - Subtracts an integer from another.
- **Unary minus** - Makes a positive value negative and vice versa.

```bicep
var nodes = poolSize * pools
var poolSize = nodes / pools
var excessNodes = nodes % poolSize
var newPools = pools + toAdd
var newPools = pools - throttleDownStep
var toRemove = -throttleDownStep
```

## Spread

The spread operator is used to copy properties from one object to another or to merge arrays and objects in a concise and readable way.

The following example shows the spread operator used in an object:  
```bicep
var objA = { color: 'white' }
output objB object = { shape: 'circle', ...objA }
```

| Name	| Type	 | Value                               |
|-------|--------|-------------------------------------|
| objB	| object | { shape: 'circle', color: 'white' } |

## Coalesce

Coalesce is denoted with:  `??`

It returns the first non-null value returned by two or more expressions, as evaluated in order from left to right.

```bicep
kind: StorageInfo.?Kind ?? 'StorageV2'
```

Coalesce is a great way to ensure some default value is populated if other expressions lack the required value, and to prioritize the authoritative source of a given value.

## Conditional Expression (Ternary)

A conditional expression (ternary) is denoted with:  `? :`

- You can dynamically set values using a conditional expression (ternary) with the syntax "{evaluation} ? {value if true} ? {value if false}"
   - One of the values can be "null", which is helpful when a property might have a value based on some criterion, but must contain a valid value if it does, and can't exist if it doesn't.
   - Example: `networkSecurityGroup: !DeployNSG ? null : { id: _NSG.id }`
   - Example: `networkSecurityGroup: DeployNSG ? { id: _NSG.id } : null`
- You can also deploy or avoid deploying a resource (or module) based on a logical test using the syntax "resource (or module) '{resource provider/type@api version}' = (if {logical test}) {resource properties}"
- You can use the coalesce operator "??" to return the first non-null value.

> Note: In the two examples above, both do the same thing, but the second one is easier to understand and should typically be used.

```bicep
// Here you can see logic that creates an object as the value if a variable isn't empty but leaves the value null otherwise.  You can split the expression across lines to make it easier to read.

extendedLocation: !empty(extendedLocation)
  ? {
      name: extendedLocation
    }
  : null
```

## Other

In addition to standard accessors `[]` and `.`, Bicep also offers `::` to access a nested resource from outside the parent resource.

Numeric operators are standard:  `*`, `/`, `+`, `-`, and `%`.


<div class="page"/>

# Scopes

In Azure, scopes include the root Tenant, Management Group, Subscription, or Resource Group.  By default the scope is set to 'resourceGroup'.

To set a target scope so something else in a Bicep template use the targetScope command.  For example:

```c
targetScope = 'tenant'
```

&nbsp;  

## Tenant Level

At the tenant level, the following resource types are supported:  roleAssignments, deployments, managementGroups, aliases, billingProfiles, billingRoleAssignments, instructions, invoiceSections, policies, and tenantConfigurations.  If you aren't deploying any of these resource types, you probably do not need to deploy at this scope.

&nbsp;  

## Management Group Level

At the management group level, the following resource types are supported:  artifacts, blueprints, blueprintAssignments, versions, policyAssignments, policyDefinitions, policySetDefinitions, remediations, privateLinkAssociations, roleAssignments, roleAssignmentScheduleRequests, roleDefinitions, roleEligibilityScheduleRequests, roleManagementPolicyAssignments, deployments, diagnosticSettings, and tags.  If you aren't deploying any of these resource types, you probably do not need to deploy at this scope.

Example:  Create a management group and make it a member of another management group.
```c
targetScope = 'managementGroup'

param mgName string = 'mg-${uniqueString(newGuid())}'

resource newMG 'Microsoft.Management/managementGroups@2020-05-01' = {
  scope: tenant()
  name: mgName
  properties: {
    details: {
      parent: {
        id: managementGroup().id
      }
    }
  }
}

output newManagementGroup string = mgName
```

&nbsp;  

## Subscription Level

At the subscription level, the following resource types are supported:  artifacts, blueprints, blueprintAssignments, versions (Blueprints), policyAssignments, policyDefinitions, policySetDefinitions, remediations, accessReviewScheduleDefinitions, accessReviewScheduleSettings, roleAssignments, roleAssignmentScheduleRequests, roleDefinitions, roleEligibilityScheduleRequests, roleManagementPolicyAssignments, deployments, resourceGroups, budgets, configurations - Advisor, lineOfCredit, locks, profile - Change Analysis, supportPlanTypes, tags, diagnosticSettings, logprofiles, advancedThreatProtectionSettings, alertsSuppressionRules, assessmentMetadata, assessments, autoProvisioningSettings, connectors, deviceSecurityGroups, ingestionSettings, pricings, securityContacts, settings, workspaceSettings, scopeAssignments, eventSubscriptions, and peerAsns.  If you aren't deploying any of these resource types, you probably do not need to deploy at this scope.

<div class="page"/>

# Modules

Bicep enables you to organize deployments into modules. A module is a Bicep template (or an ARM template) that is deployed from another file. With modules, you improve the readability of your Bicep files by encapsulating complex details of your deployment. You can also easily reuse modules for different deployments.

For example:

```c
module storageModule './storageAccount.Bicep' = {
  name: 'storageDeploy'
  params: {
    storagePrefix: 'stringValue'
  }
}
```

The name property is required. It becomes the name of the nested deployment resource in the generated template.  You can prevent conflicts where concurrent deployments to the same resource group using the same module have the same name by ensuring the name of the reference is unique:

```c
module stgModule 'storageAccount.Bicep' = {
  name: '${deployment().name}-storageDeploy'
  scope: resourceGroup('storage')
}
```

Note the use of the `scope` property, which allows a called module to target a different scope than the calling template.  For example, a different resource group in the subscription or in a different subscription.  The `resourceGroup()`, `subscription()`, `managementGroup()`, and `tenant()` functions can be used for this purpose.

Reference:  https://docs.microsoft.com/en-us/azure/azure-resource-manager/Bicep/modules

<div class="page"/>

# Outputs and Troubleshooting

## Error Handling

- In Bicep, you can use #disable-next-line to suppress linter warnings/errors that may prevent deployment.
- You can specify an individual error by ID or name.
- You should include a comment on the same line describing why the warning/error is being suppressed.

Examples:  
```bicep
#disable-next-line BCP321 //Resource type is a valid key in the object
resourceTypeMapping[first(config.privateLinkTypes)],


#disable-next-line BCP053 //Property could be added to var in the future
EnableAutomaticUpgrade: extensionAntiMalwareConfig.?enableAutomaticUpgrade ?? false

#disable-next-line use-resource-id-functions //The string resource Id of the storage account
storageAccountId: diagnosticSetting.?storageAccountResourceId ?? null

#disable-next-line no-unused-params // used in the deployment name
param CurrentTime string = utcNow('yyyyMMdd-HHmmss')

#disable-next-line BCP089 //Additional properties may be defined by the user.
type customDscConfig = {...
```

## Outputs

Get information about a management group:
```c
targetScope = 'managementGroup'

var mgInfo = managementGroup()

output mgResult object = mgInfo
```

Get information about a resource group:
```c
output resourceGroupOutput object = resourceGroup()
```

Get information about a subscription:
```c
output subscriptionOutput object = subscription()
```

Get information about the tenant:
```c
var tenantInfo = tenant()

output tenantResult object = tenantInfo
```

<div class="page"/>

# Appendix

&nbsp;  

## Sample Template

```c
/*
Making the deployment region a parameter and defaulting its value to 
the resource group's region is a recommended practice in all Bicep
and ARM templates.  This makes it easy to deploy to a different region
without modifying the templates themselves.
*/
param Region string = resourceGroup().location
param AppBaseName string
@allowed([
  'dev'
  'test'
  'qa'
  'prod'
])
param DeploymentStage string
param VNets array = [
  {
    subnets: [
      {
        name: 'default'
        properties: {
          addressPrefix: '10.0.0.0/24'
        }
      }
    ]
    tags: {
      CostCenter: '33387'
    }
  }
  {
    subnets: [
      {
        name: 'default'
        properties: {
          addressPrefix: '10.1.0.0/24'
        }
      }
      {
        name: 'default'
        properties: {
          addressPrefix: '10.1.1.0/24'
        }
      }
    ]
    tags: {
      CostCenter: '91900'
    }
  }
]

var MandatoryTags = {
  Environment: DeploymentStage
}
var DefaultCostCenterTag = {
  CostCenter: '12345'
}

resource nsg 'Microsoft.Network/networkSecurityGroups@2021-08-01' = {
  name: '${AppBaseName}-${DeploymentStage}'
  location: Region
  tags: union(MandatoryTags,DefaultCostCenterTag)
  properties: {}
}

resource vnet 'Microsoft.Network/virtualNetworks@2021-08-01' = [for (VNetInfo, Iteration) in VNets: {
  name: '${AppBaseName}-${DeploymentStage}-${Iteration}'
  location: Region
  tags: union(VNetInfo.tags,MandatoryTags)
  dependsOn: [
    nsg
  ]
  properties: {
    subnets: VNetInfo.subnets
  }
}]
```
