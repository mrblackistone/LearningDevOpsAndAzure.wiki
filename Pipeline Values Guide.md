Table of Contents
=================

[1   Introduction](#introduction)

[2   Basic Value Handling](#basic-value-handling)

[3   Advanced Value Handling](#advanced-value-handling)

# Introduction

In code-based build/release pipelines, part of the CI/CD process, values are used in many places.  Examples include the name of a VM, the resource group(s) an application will be deployed to, the size of a database, host many data drives a VM will have, etc.  Further complicating matters is that some values may change based on another value, or may not be the same during each stage of a deployment pipeline (e.g. dev, test, qa, and production).

For those new to code-based deployment pipelines, the variety of options available, and potential complexity of tracking where values are stored, can be overwhelming.  Whether to use pipeline variables, ARM template parameters, ARM template variables, hard-coded values in templates or scripts themselves, ARM parameter files, default values, and other options can make simple tasks seem more complex than they need to be.  In this article, you will be better informed regarding the options available to you and when you should use each option, if at all, based on the properties of any given value and the nature of your deployments.

Optimally, all of the values you probably change will exist in a single location, in source control, so that your team knows that a change there will definitely apply everywhere it is expected.

# Basic Value Handling

This section presents the more common and more easily implemented options, which should serve as a good starting point for application teams with less experience using build/release pipelines.  More advanced teams should consult the Advanced section below for other options.

## Summary

|If the value will be used...|...and is the value likely<br>to change over time?|...and will the value change<br>between deployment stages?|Then use this solution:|
|----------|-----------------|---------------------------------|--------------------|
|Once in one file|Unlikely|No|Hard code the value in the template/script|
|Once in one file|Any|Yes|Pipeline variables or<br>Custom JSON file|
|Once in one file|Probable|Any|Pipeline variables or<br>Custom JSON file|
|In one ARM template,<br>multiple times|Any|No|Hard code the value in the template as an ARM variable|
|In one ARM template,<br>one or more times|Any|Yes|ARM template parameters file|
|Across multiple templates/scripts|Any|No|Pipeline variables|
|Across multiple templates/scripts|Any|Yes|Pipeline variables or<br>Custom JSON file|
|Anywhere|Likely|No|Pipeline variables or<br>Custom JSON file|
|Anywhere|Unlikely|Yes|Pipeline variables or<br>Custom JSON file|

## Default Values

Where it makes sense, an application team should define default values in the parameters of their deployment scripts and ARM templates.  For example, it may make sense to have the default name of an Azure resource be the name of the application and deployment stage (e.g. myapp-dev), or to default a given VM template to a specific size.  However, you probably don't want to hard-code a default password into your scripts or ARM templates, as this presents a security risk.

Regarding resource names, specifically, you should be cognizant of uniqueness limitations.  For instance, any resource (such as Key Vault or Storage Account) that has a public URI will need to be universally unique.  However, many other resources only need to have a unique name within a given resource group.

## Hard-coded Values

Hard-coded values should only be used if the value will not change frequently, and will not vary between deployment stages.

Example:  Your application includes an Application Gateway w/ Web App Firewall V2, and you will only be using WAF V2 in every deployment stage.  In this instance you would simply hard-code the V2 value in the App Gateway's ARM template.

Hard-coded values could or should be found in:
- An ARM template as an individual value occurring once in a single template
- An ARM template as a variable, referenced multiple times in a single template
- A script
- A Multistage pipeline YAML definition

You should not use the following for hard-coded values:
- Pipeline variables

### ARM Template Variables

ARM template variables are useful for three tasks:
- Using values passed in through parameters to construct other values.
- Performing more complex logic so you don't clutter up your resource section, leaving it more legible.
- Defining a hard-coded value once that is used multiple times in the same template file.

The last point is what we're concerned with for the purposes of this article.  By using a variable, you can eliminate multiple instances of a hard-coded value throughout the template and simply define it once, minimizing the risk that some instances will be missed if an update to the value is made.

## ARM Template Parameters Files

ARM template parameters files should be used when an ARM template has values that will vary between release stages.

For example:  If you have a VM that uses a cheaper SKU for the development stage, but will use a larger, more expensive SKU for the production stage, you should define this is the parameters file for the VM's ARM template.

### Overrides

Note that in Azure DevOps, it is always possible to override values found in the parameters file with different values from the pipeline.

## Pipeline Variables

##Single Source Values

- Most variable values are SIngle Source
  - Primary:  Parameter Files and ARM Templates
  - Secondary:  Key Vault
  - Tertiary:  Pipeline Variables
  - Quaternary:  Dynamically-generated, looked up, or contained within inline pipeline scripts

## Dynamic values

Some values cannot be known by the application team, and instead are either dynamically generated or discovered during the course of a pipeline's run.

Examples:
- The thumbprint of a certificate stored in Key Vault.
- A randomly-generated name created during a deployment.
- The private key for a newly-deployed resource.
- The IP address assigned to a new static Public IP resource.

For these values, there are a variety of options to obtain this information, typically through ARM template outputs, scripts, or a combination of these.  Please see the advanced section below for more information.

# Advanced Value Handling

## Key Vault

Once your team learns how to deploy, use, manage, and secure a Key Vault resources, you can use Key Vault as a secure and convenient repository of values.

## ARM Outputs

Some values are generated during the course of an ARM template deployment.  In order to obtain these values for use by later stages of a pipeline, you can perform the following steps:

1. In the Azure Resource Group Deployment task, set an unused Pipeline Variable name in the Deployment Outputs field.  (e.g. ARMOutput)
2. Follow this task with an inline PowerShell task, like so:

``` PowerShell
$ARMInputs = @"
$(ARMOutput)
"@

$json = ConvertFrom-JSON -InputObject $ARMInputs
$kvName = $json.keyVaultName.value

Write-Host "##vso[task.setvariable variable=keyVaultName]$kvName"
```

You will now have a pipeline variable named "keyVaultName", derived via PowerShell from the output of the previous ARM template deployment task.

### Alternative:  How to Parse JSON, Pull from Key Vault, and Set Pipeline Variables

You can also parse the JSON in an ARM parameters file directly...

In this example, we pull a value from the relevant Parameters file, use that value and the "Stage" pipeline variable to obtain the correct, stage-specific value from Key Vault, and then set a new Pipeline Variable with its value.

``` PowerShell
$stage = $(Stage)
$content = Get-Content "$(System.DefaultWorkingDirectory)/_MyProject/ARM_Templates/Key Vault/keyvault.parameters.$Stage.json" | ConvertFrom-Json
$keyVaultName = $content.parameters.keyVaultName.value

$secretName = "sshKey-"$(Stage)

$sshKeyData = (Get-AzKeyVaultSecret -VaultName $keyVaultName -Name secretName).SecretValueText

Write-Host "##vso[task.setvariable variable=sshKeyData]$sshKeyData"
```

## Custom JSON and Script

The best option overall, for any values that are likely to change, or that change between release stages, is to set up a custom JSON file, and use a PowerShell script to parse that file, extract the relevant values, and create pipeline variables with those values.

First, you set up a JSON file, as shown.  This file contains two arrays.  The first is an array of objects containing names and values for things that will remain the same through all stages of your release.  The second is an array of objects specific to individual stages.  In this example there are two values that remain unchanged throughout the entire release, named "keyVaultName" and "webAppPlanName".  Following this, in the environments section "env", there are two release stages named "dev" and "tst".  Each of these contain arrays of objects, just like the release array, consisting of names and values for things that are specific to each release stage.  In this example, the "webAppName" and the "pipelineServicePrincipalName".

``` JSON
{
    "release": [
        {
            "name":"keyVaultName",
            "value":"myapp-dev"
        },
        {
            "name":"webAppPlanName",
            "value":"myapp-dev"
        }
    ],
    "env": [
        {
            "name":"dev",
            "variables": [
                {
                    "name":"webAppName",
                    "value":"myapp-dev"
                },    
                {
                    "name":"pipelineServicePrincipalDisplayName",
                    "value":"myapp-dev-deploy"
                }
            ]
        },
        {
            "name":"tst",
            "variables": [
                {
                    "name":"webAppName",
                    "value":"myapp-test"
                },    
                {
                    "name":"pipelineServicePrincipalDisplayName",
                    "value":"myapp-tst-deploy"
                }
            ]
        }
    ]
}
```

Then you use a PowerShell script in each stage of your release pipeline to extract the relevant values, and assign them to pipeline variables.

``` PowerShell
<#
.SYNOPSIS
    Used to parse a JSON file and create pipeline variables with the same names and values found in the file.
.DESCRIPTION
    Used to parse a JSON file and create pipeline variables with the same names and values found in the file.
.PARAMETER Path
    This can either be the file path of the JSON file this script will use to obtain values, or it can be a JSON-formatted string.
    Variables and their values will either remain the same across the entire release, or will change from one environment (stage)
    to another.  The contents of the file or the string must be in the following format:
    {
      "release": [
          {
              "name":"variableName",
              "value":"variableValue"
          }
      ],
      "env": [
          {
              "name":"nameOfReleasePipelineStage",
              "variables": [
                  {
                      "name":"stage-specificVariableName",
                      "value":"stage-specificVariableValue"
                  }
              ]
          }
      ]
    }
.PARAMETER Environment
    This is the name of the environment (stage) in the JSON file that the script should use to get stage-specific values.
    Normally you'll want to simply pass $(Release.EnvironmentName) in the pipeline as the value for this script, and ensure your environment names match the environment names you used in the JSON file.
.EXAMPLE
    New-PipelineVariables -Environment $(Release.EnvironmentName) -Path "$(System.DefaultWorkingDirectory)/_myAppRepo/Variables/variables.json" -DebugMode -Prefix
.NOTES
#>
[CmdletBinding(PositionalBinding=$false)]
param(
    [string]$Environment, #Pass $(Release.EnvironmentName) in the pipeline
    [string]$Path,
    [switch]$DebugMode,
    [string]$Prefix
)

$schema = @'
{
  "definitions": {},
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": [
    "release",
    "env"
  ],
  "properties": {
    "release": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "name": {
            "type": "string"
          },
          "value": {
            "type": "string"
          }
        },
        "required": [
          "name",
          "value"
        ]
      }
    },
    "env": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "name": {
            "type": "string"
          },
          "variables": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "name": {
                  "type": "string"
                },
                "value": {
                  "type": "string"
                }
              },
              "required": [
                "name",
                "value"
              ]
            }
          }
        },
        "required": [
            "name",
            "variables"
        ]
      }
    }
  }
}
'@

$Inputs = @()
try {
    if(Test-Path "$Path")
    {
        $variables =  Get-Content "$Path" | ConvertFrom-Json
    }
    else
    {
        $Json = @"
$Path
"@
        try { Test-Json -Json $Json -Schema $schema -ErrorAction "Stop" }
        catch [System.Management.Automation.CommandNotFoundException] { Write-Output "Test-Json cmdlet not found.  Skipping JSON validation." }
        catch { throw "Invalid JSON provided to Path parameter.  Exiting." }
        $Json = $Json | ConvertFrom-Json
        $Inputs = foreach($key in (Get-Member -InputObject $Json -MemberType NoteProperty).Name)
        {
            New-Object -TypeName PSCustomObject -Property @{
                Name="$key"
                Value="$($Json.$key.value)"
            }
        }
    }
} catch {
    Write-Error "Value of path is: $Path"
}
function Set-PipelineVariables {
    param(
        $ValuePairs,
        $Environment,
        $Prefix
    )
    foreach($key in $ValuePairs)
    {
        Write-Output "##vso[task.setvariable variable=$(if($Prefix){$Prefix + $key.Name}else{$key.Name});]$($key.value)"
        #Write-Host "##vso[task.setvariable variable=$($key.Name)]$($key.value)"
        if($DebugMode)
        {
            Write-Output "Setting variable:: 
            Name: $($Prefix + $key.Name)
            Value: $($Prefix + $key.Value)
            Environment: $Environment"
        }
    }
}

if($variables)
{
    Set-PipelineVariables -Environment $Environment -ValuePairs $variables.release 
    Set-PipelineVariables -Environment $Environment -ValuePairs ($variables.env | Where {$_.name -eq "$environment"}).variables
}
else
{
    Set-PipelineVariables -Environment $Environment -ValuePairs $Inputs -Prefix $Prefix
}
```

