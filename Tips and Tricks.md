Table of Contents
=================

[Reserved and Controlled Names](#reserved-and-controlled-names)

[Azure DevOps Pipelines](#azure-devops-pipelines)

[Azure Policy](#azure-policy)

[ARM Templates](#arm-templates)

[Markdown](#markdown)

[PowerShell](#powershell)

Reserved and Controlled Names
----------------------
Before you get started, you should be aware that certain names or strings are reserved and not available for use, or are controlled and will be handled differently.
- Key Vault - You may not use the name "bin" as the name of a secret.  This is a reserved folder name in IIS, so the underlying software will cause errors to occur if you attempt to use it.
- Azure DevOps Pipelines - Variables - You may not use the name "path" as the name of a variable when dealing with PowerShell tasks, as this will result in errors.
- Azure DevOps Pipelines - GUIDs - Strings consisting of a pattern matching thata of a GUID are automatically masked like secrets in Azure DevOps Pipeline output.  This is very frustrating and can make troubleshooting significantly harder.  In order to view the value of the string that's been masked, you can us an output command and the .ToCharArray() method.  For example:  `Write-Output $stringifiedGuid.ToCharArray()`

Azure DevOps Pipelines
----------------------

### Set Current Folder for Scripts on Build Agents
If you have a pipeline that generates files that later tasks will read, and want to ensure that they agree on where those files reside locally on a build agent, you can use the built-in variables to pass a given path to your scripts via their params.

Some common built-in variables and the paths they refer to are:

|Variable Name|Path|
|---|---|
|**System.DefaultWorkingDirectory**|**c:\agent_work\1\s**|
|Agent.BuildDirectory|c:\agent_work\1|
|Agent.HomeDirectory|c:\agent|
|Build.ArtifactStagingDirectory|c:\agent_work\1\a|
|Build.BinariesDirectory|c:\agent_work\1\b|
|Build.Repository.LocalPath|c:\agent_work\1\s|
|Build.SourcesDirectory|c:\agent_work\1\s|
|Build.StagingDirectory|c:\agent_work\1\a|
|Common.TestResultsDirectory|c:\agent_work\1\TestResults|

In your scripts you'll include a parameter that'll accept the path from the pipeline.  For example:
`params ( $folderPath )

And in your PowerShell or Azure PowerShell task, you'll pass the value of the variable to the parameter.  For example:
`-folderPath $(Build.StagingDirectory)`

...or...

`-folderPath "$(System.DefaultWorkingDirectory)/_CoreCodebase/PowerShell/Tools"`

### Skip Interactive Prompts
If you have a PowerShell command in your pipeline that fails because the session is not interactive, you can typically add the following to the command to force it to run:

`-Force -Confirm:$false`

### Dynamically Assign Values to Pipeline Variables During Pipeline Execution
One excellent security practice is to keep keys/secrets stored in a Key Vault, and have your build dynamically access them when it runs, passing that value to successive tasks.  This avoids the need to store sensitive information in the code or the release definition's variables.  The following sample script reaches out to key vault "sasstoragejfiewodyshfiweh", grabs the current value stored in the secret named "AppSecretKey", and then creates a release variable named "secretString" and assigns it that value.  Subsequent tasks during that run of the release will have access to that variable to access its value.
```
param (
    $secretName = "AppSecretKey",
    $keyVaultName = "sasstoragejfiewodyshfiweh"
)
$secretKey = (Get-AzureKeyVaultSecret -VaultName $keyVaultName -Name $secretName).SecretValueText
Write-Host "##vso[task.setvariable variable=sasString]$secretKey"
```

### Pass Values to Other Tasks From ARM Deployment Output

1. Ensure your ARM template has an output defined.
2. Ensure the Azure Resource Group Deployment task has a variable name defined.  This is found near the bottom of the task setup pane:

![](https://github.com/mrblackistone/LearningDevOps/raw/master/images/ARMTaskOutputVariable.png)

3. Use the inline PowerShell task to grab the output object from the variable, extract a specific value, and pass that value back into the pipeline as another variable:

```powershell
# First, use a 'here string' to get the output from the pipeline, as passed to
# it by the Azure Resource Group Deployment task.
$InputObjectJson = @"
$(ARMOutput)
"@

# Then convert from JSON to a PSCustomObject
$InputObject = $InputObjectJson | ConvertFrom-Json

# Finally, set a new pipeline variable (named "variableNameToSetInPipeline" in this example)
# and set its value to the value of the "WebServicePlanResourceId" output that was set in the ARM template.
Write-Host "##vso[task.setvariable variable=variableNameToSetInPipeline]$($InputObject.WebServicePlanResourceId.value)"

```

Azure Policy
------------

### Update the values assigned to a policy definition that's assigned to a policy set (initiative)
In this short example, we have a Policy Set (Initiative) with a display name of "My Policy Set Display Name".  This policy set has several policy definitions assigned to it, and we need to modify the values provided to the parameter for one of these assigned policies within the set.  In this particular case, to update the value of the "listOfResourceTypesAllowed" with an array containing resource types.
```
$myArr = @(
    "Microsoft.Compute/virtualMachines",
    "Microsoft.Compute/disks",
)
Connect-AzAccount
(Get-AzSubscription)[0] | Select-AzSubscription
$policySetToChange = (Get-AzPolicySetDefinition | Where-Object { $_.Properties.DisplayName -eq "My Policy Set Display Name" })[0]
$policySetToChange.Properties.policyDefinitions[0].parameters.listOfResourceTypesAllowed.value = $myArr
$policyDefinitions = $policySetToChange.Properties.policyDefinitions | ConvertTo-Json -Depth 100
Set-AzPolicySetDefinition -Id $policySetToChange.ResourceId -PolicyDefinition $policyDefinitions
```
Note that we're assuming that the definition we want to change will be at index 0.  Normally we'd check first or, better yet, add some logic to select the correct definition based on one of its properties.

As a side note:  This list of allowed resources is short for demo purposes.  In real life, allowing only these two resources would likely leave you with an unusable subscription if the policy has a Deny effect.

ARM Templates
-------------

## Clean Parameterization of Repeated Properties
When generalizing a template for broad use across a variety of scenarios, one is likely to run into a situation where the parameters file and/or the ARM template becomes overly large and hard to use.  But you can avoid this through a combination of the copyIndex() function and flat objects containing just the values that might vary.

To implement this solution, you must first identify which values may change for each object in a given property, and make a list.  Then, in your parameters file, you'll create a single value of type "array", containing one or more objects.  These objects will contain only key:value pairs for each of the variable values you noted.  You do not need to repeatedly provide the structure of the overall property's object that will be used in the ARM template.

Then you will update the property in your ARM template, changing it from type "array" to type "object", and use the copyIndex() function to reference the values from each of the objects defined in your parameters file.  This all sounds complex, but is very easy once you see it in an example:

In this example, we are allowing the user of our template to define one or more frontEnds for an Azure resource.  Normally, in the ARM template, you would have several objects:
```
"frontendIPConfigurations": [
    {
        "name": "frontEndIpConfiguration1",
        "properties": {
            "PublicIPAddress": {
                "id": "[resourceId(parameters('pip1ResourceGroup'), 'Microsoft.Network/publicIPaddresses', parameters('pip1Name'))]"
            }
        }
    },
    {
        "name": "frontEndIpConfiguration2",
        "properties": {
            "PublicIPAddress": {
                "id": "[resourceId(parameters('pip2ResourceGroup'), 'Microsoft.Network/publicIPaddresses', parameters('pip2Name'))]"
            }
        }
    }
]
```

...or, instead, you might define the above in your parameters file like this:
```
"frontendIPConfigurations": {
    "value": [
        {
            "name": "frontEndIpConfiguration1",
            "properties": {
                "PublicIPAddress": {
                    "id": "[resourceId(parameters('pip1ResourceGroup'), 'Microsoft.Network/publicIPaddresses', parameters('pip1Name'))]"
                }
            }
        },
        {
            "name": "frontEndIpConfiguration2",
            "properties": {
                "PublicIPAddress": {
                    "id": "[resourceId(parameters('pip2ResourceGroup'), 'Microsoft.Network/publicIPaddresses', parameters('pip2Name'))]"
                }
            }
        }
    ]
}
```

...and then reference it in the ARM template, like so:
```
"frontEndIpConfigurations": "[parameters('frontEndIpConfigurations')]"
```

But either solution means you are repeating the same structure over and over again, making either the template or the parameters file harder to read and update.

Instead, you can define a value in your parameters value like so:
```
"frontEndIpConfigs": {
    "value": [
        {
            "name": "FrontEndConfig1",
            "pipRg": "ResourceGroup1",
            "pipName": "PublicIP1"
        },
        {
            "name": "FrontEndConfig2",
            "pipRg": "ResourceGroup2",
            "pipName": "PublicIP2"
        },
        {
            "name": "FrontEndConfig3",
            "pipRg": "ResourceGroup3",
            "pipName": "PublicIP3"
        }
    ]
}
```

Notice that your parameters file is now easier to read, and contains only the information that might change, without introducing clutter by repeatedly defining the structure of each final object.

You must then update your template, using the copyIndex() function to reduce clutter:
```
"properties": {
    "copy": [
        {
            "name": "frontendIPConfigurations",
            "count": "[length(parameters('frontEnds'))]",
            "input": {
                "name": "[parameters('frontEndIpConfigs')[copyIndex('frontendIPConfigurations')].name]",
                "properties": {
                    "PublicIPAddress": {
                        "id": "[resourceId(parameters('frontEndIpConfigs')[copyIndex('frontendIPConfigurations')].pipRg, 'Microsoft.Network/publicIPaddresses', parameters('frontEndIpConfigs')[copyIndex('frontendIPConfigurations')].pipName)]"
                    }
                }
            }
        }
    ]
}
```
Notice now how both the parameters file and ARM template have a minimized structure, where no updates need to be made to the ARM template for this property, and where both the number of objects and values for those objects are easily reviewed and changed within the parameters file.  Note also how the "copy" command takes the place of the name of the property, and the copy's name must be the same as the property being replaced.

## Enable Diagnostics on a Resource via ARM Template

This example is for a Virtual Network, but will work for any resource that supports sending diagnostic logs to Log Analytics.  This can also be used for sending logs to a storage account.

Add this child resource to the parent Microsoft.Network/virtualNetworks resource.  This "resources" block is nested in the parent's object block.
```
"resources": [
                {
                    "name": "[concat(parameters('virtualNetworkName'), '/Microsoft.Insights/', parameters('diagnosticSettingName'))]",
                    "type": "Microsoft.Network/virtualNetworks/providers/diagnosticSettings",
                    "apiVersion": "2017-05-01-preview",
                    "location": "[resourceGroup().name]",
                    "dependsOn": [
                        "[resourceId('Microsoft.Network/virtualNetworks', parameters('virtualNetworkName'))]"
                    ],
                    "properties": {
                        "metrics": [
                            {
                                "category": "AllMetrics",
                                "enabled": true,
                                "retentionPolicy": {
                                    "enabled": true,
                                    "days": 0
                                }
                            }
                        ],
                        "workspaceId": "[parameters('logAnalyticsWorkspaceResourceId')]",
                        "storageAccountId": "[parameters('storageAccountResourceId')]"
                    }
                }
            ],
```

# Markdown

## Different ways to do code blocks in a markdown table

|Formatting|Output|
|-----|-----|
|Backticks and BR tag|`let rulesets = dynamic(["AzureFirewallApplicationRule","AzureFirewallNetworkRule"]);`<br>`AzureDiagnostics`<br>`\| where Category in (rulesets)`|
|Pre tag with language set to kusto|<pre lang="kusto">let rulesets = dynamic(["AzureFirewallApplicationRule","AzureFirewallNetworkRule"]);<br>AzureDiagnostics<br>\| where Category in (rulesets)</pre>|
|Pre tag with language set to kql|<pre lang="kql">let rulesets = dynamic(["AzureFirewallApplicationRule","AzureFirewallNetworkRule"]);<br>AzureDiagnostics<br>\| where Category in (rulesets)</pre>|
|Pre tag with language set to sql|<pre lang="sql">let rulesets = dynamic(["AzureFirewallApplicationRule","AzureFirewallNetworkRule"]);<br>AzureDiagnostics<br>\| where Category in (rulesets)</pre>|
|Pre tag with language set to json|<pre lang="json">let rulesets = dynamic(["AzureFirewallApplicationRule","AzureFirewallNetworkRule"]);<br>AzureDiagnostics<br>\| where Category in (rulesets)</pre>|

PowerShell
----------

## Download Speeds from PowerShell

**Good** - Invoke-WebRequest allows you to download from PowerShell, but is natively slow as compared to downloading via a browser.

``` PowerShell
$downloadUri = "https://www.contoso.com/somefolder/somefile.csv"
$csvFile = "c:\temp\somefile.csv"
$download = Invoke-WebRequest -Uri $downloadUri -UseBasicParsing
Set-Content -Path $csvFile -Value $download.Content -Force
```

**Better** - Turning off the progress bar can turn a 5 minute download into a 10 second download.  Don't forget to turn ProgressPreference back on after the command.

``` PowerShell
$ProgressPreference = 'SilentlyContinue'
$downloadUri = "https://www.contoso.com/somefolder/somefile.csv"
$csvFile = "c:\temp\somefile.csv"
$download = Invoke-WebRequest -Uri $downloadUri -UseBasicParsing
Set-Content -Path $csvFile -Value $download.Content -Force
$ProgressPreference = 'Continue'
```

**Best** - Though Invoke-WebRequest uses the Net.WebClient internally, the cmdlet also has internal checks that slow downloads, even without the progress bar.  Going to the "source", so to speak, greatly increases download speeds.

``` PowerShell
$downloadUri = "https://www.contoso.com/somefolder/somefile.csv"
$csvFile = "c:\temp\somefile.csv"
(New-Object Net.WebClient).DownloadFile($downloadUri, $csvFile)
```