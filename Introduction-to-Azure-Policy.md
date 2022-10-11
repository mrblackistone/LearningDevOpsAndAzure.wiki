<!-- TOC -->

- [Table of Contents](#table-of-contents)
- [Introduction to Azure Policy](#introduction-to-azure-policy)
- [Azure Policy Overview](#azure-policy-overview)
- [Azure Policy Definitions](#azure-policy-definitions)
- [Policy Initiative Policy Set Definition](#policy-initiative-policy-set-definition)
- [Policy Assignment](#policy-assignment)
- [Structure of Policy Resources](#structure-of-policy-resources)
  - [Policy Initiative or Set Structure](#policy-initiative-or-set-structure)
  - [Policy Definition - Overall Structure](#policy-definition---overall-structure)
    - [Policy Definition Allowed Values](#policy-definition-allowed-values)
    - [Policy Effects](#policy-effects)
    - [Policy Definition Rule Structure – Portal](#policy-definition-rule-structure--portal)
    - [Sample Rule Structure](#sample-rule-structure)
- [Parameter Inheritance](#parameter-inheritance)
  - [Array Handling](#array-handling)
  - [Log Analytics queries](#log-analytics-queries)
- [Examples](#examples)
  - [Block App Gateway Listeners from Using Frontend IP Configurations That Use Public IP Addresses](#block-app-gateway-listeners-from-using-frontend-ip-configurations-that-use-public-ip-addresses)

<!-- /TOC -->

# Table of Contents



# Introduction to Azure Policy
Azure Policy is a service in Azure that you use to create, assign and, manage policies. These policies enforce different rules and effects over your resources, so those resources stay compliant with your corporate standards and service level agreements. Azure Policy does this by running evaluations of your resources and scanning for those not compliant with the policies you have created. For example, you can have a policy to allow only a certain SKU size of virtual machines in your environment. Once this policy has been implemented, it will then be evaluated when creating and updating resources, as well as over your already existing resources. Later on in this documentation, we will go over more details on how to create and implement policies with Azure policy.

There are a few key differences between policy and role-based access control (RBAC). RBAC focuses on user actions at different scopes. For example, you might be added to the contributor role for a resource group at the desired scope. The role allows you to make changes to that resource group. Policy focuses on resource properties during deployment and for already existing resources. For example, through policies, you can control the types of resources that can be provisioned. Or, you can restrict the locations in which the resources can be provisioned. 

Unlike RBAC, policy is a default allow and explicit deny system.

# Azure Policy Overview
Azure Policy consists of three primary Azure resource types:
- Policy Definition – Defines a specific policy and its rule.
- Policy Set Definition (Initiative) – References multiple existing definitions.
- Policy Assignment – Can be used to assign either an initiative or a definition to a **single** management group, subscription, or resource group.

![](https://github.com/mrblackistone/LearningDevOps/blob/master/images/policy1.png)

Figure 1 Overview of Azure Policy Resources

# Azure Policy Definitions
The journey of creating and implementing a policy in Azure Policy begins with creating a policy definition. Every policy definition has conditions under which it is enforced. And, it has an accompanying effect that takes place if the conditions are met.

In Azure Policy, we offer some built-in policies that are available to you by default. For example:
- Allowed Storage Account SKUs: This policy definition has a set of conditions/rules that determine if a storage account that is being deployed is within a set of SKU sizes. Its effect is to deny all storage accounts that do not adhere to the set of defined SKU sizes.
- Allowed Resource Type: This policy definition has a set of conditions/rules to specify the resource types that your organization can deploy. Its effect is to deny all resources that are not part of this defined list.
- Allowed Locations: This policy enables you to restrict the locations that your organization can specify when deploying resources. Its effect is used to enforce your geo-compliance requirements.
- Allowed Virtual Machine SKUs: This policy enables you to specify a set of virtual machine SKUs that your organization can deploy.
- Apply tag and its default value: This policy applies a required tag and its default value, if it is not specified by the user.
- Enforce tag and its value: This policy enforces a required tag and its value to a resource.
- Not allowed resource types: This policy enables you to specify the resource types that your organization cannot deploy.

In order to implement these policy definitions (both built-in and custom definitions), you will need to assign them. You can assign any of these policies through the Azure portal, PowerShell, or Azure CLI.
Keep in mind that a policy re-evaluation happens about once an hour, which means that if you make changes to your policy definition after implementing the policy (creating a policy assignment) it will be re-evaluated over your resources within the hour.

# Policy Initiative (Policy Set Definition)

An initiative definition is a collection of policy definitions that are tailored towards achieving a singular overarching goal. Initiative definitions simplify managing and assigning policy definitions. They simplify by grouping a set of policies as one single item. For example, you could create an initiative titled Enable Monitoring in Azure Security Center, with a goal to monitor all the available security recommendations in your Azure Security Center.

Initiatives should only contain definitions which will always all apply together or all be exempted together.

Under this initiative, you would have policy definitions such as:

* Monitor unencrypted SQL Database in Security Center – For monitoring unencrypted SQL databases and servers.
* Monitor OS vulnerabilities in Security Center – For monitoring servers that do not satisfy the configured baseline.
* Monitor missing Endpoint Protection in Security Center – For monitoring servers without an installed endpoint protection agent.

# Policy Assignment

A policy assignment is a policy definition that has been assigned to take place within a specific scope. This scope could be a subscription or a resource group. The term scope refers to the resource group or subscription that the policy definition is assigned to. Policy assignments are inherited by all child resources. This means that if a policy is applied to a resource group, it is applied to all the resources in that resource group. However, you can exclude sub-scopes from a policy assignment.

For example, at the subscription scope, you can assign a policy that prevents the creation of networking resources. However, you exclude one resource group within the subscription that is intended for networking infrastructure. You grant access to this networking resource group to users that you trust with creating networking resources.

**NOTE**:  The policy assignment's Scope property is a string, and therefore can reference only a single scope (such as an individual subscription or resource group).  However, the notScopes property is an array, which can contain multiple scopes (such as several resource groups within a single subscription).

In another example, you might want to assign a resource type whitelist policy at the subscription level. And then assign a more permissive policy (allowing more resource types) on a child resource group. However, this example wouldn't work because policy is an explicit deny system. Instead, you need to exclude the child resource group from the subscription-level policy assignment. Then, assign the more permissive policy on the child resource group. To summarize, if any policy results in a resource getting denied, then the only way to allow the resource is to modify the denying policy.

Like a policy assignment, an initiative assignment is an initiative definition assigned to a specific scope. Initiative assignments reduce the need to make several policy assignments for each scope. This scope could also be either a subscription or a resource group.

**NOTE**:  New policy and initiative assignments can take up to 30 minutes to take effect, and existing ones are evaluated on a cycle of an hour or more, depending on the number of assigned rules and affected resources.

![](https://github.com/mrblackistone/LearningDevOps/blob/master/images/policy2.png)

Figure 2 Overview of Assignment Logical Flow

# Structure of Policy Resources

## Policy Initiative (or Set) Structure

```
{
    "properties": {
        "displayName": "<policySetDisplayName>",
        "policyType": "Custom",
        "description": "<policySetDescription>",
        "parameters": {
            "parameterName": {
                "type": "string",
                "metadata": {
                    "description": "string"
                }
            }
        },
        "policyDefinitions": [
            {
                "policyDefinitionId": "/providers/Microsoft.Authorization/policyDefinitions/<builtInPolicyDefinitionName>",
                "parameters": {
                    "parameterName": {
                        "value": "string"
                    }
                }
            },
            {
                "policyDefinitionId": "/subscriptions/<subscriptionId>/providers/Microsoft.Authorization/policydefinitions/<customPolicyDefinitionName>",
                "parameters": {
                    "parameterName": {
                        "value": "[parameters('initiativeParameterName')]"
                    }
                }
            }
        ]
    },
    "id": "/subscriptions/<subscription-id>/providers/Microsoft.Authorization/policySetDefinitions/<policySetName>",
    "type": "Microsoft.Authorization/policySetDefinitions",
    "name": "<policySetName>"
}
```
In the policyDefinitions block, multiple definitions are referenced by their Id and provided with parameter values, if desired.
Note that parameter values can be passed to the policy definition from within each reference, and that their values can either be hardcoded (seen here as `"value": "string"`) or reference the policy initiative/set's parameters (seen here as `"value": "[parameters('initiativeParameterName')]"`).

## Policy Definition - Overall Structure
```
{
    "properties": {
        "displayName": "string",
        "policyType": "custom | builtIn",
        "mode": "allowedValue",
        "description": "string",
        "parameters": {
            "parameterName": {
                "type": "string | array | boolean",
                "metadata": {
                    "description": "string",
                    "displayName": "string",
                    "strongType": "allowedValue"
                }
            }
        },
        "policyRule": {
            "if": {
                "conditionOrLogicalOperator": ["allowedValue": []or{}, "allowedValue": []or{} ] **or** {"allowedValue"}
            },
            "then": {
                "effect": "allowedValue"
            }
        }
    }
}
```

### Policy Definition Allowed Values
* **mode** - all | indexed
* **strongType** -   location | resourceTypes | storageSkus | vmSKUs | existingResourceGroups | omsWorkspace
* **condition** or **logicalOperator** -   allOf | anyOf | not
* **effect** - append | deny | audit | auditIfNotExists | deployIfNotExists

In the **policyRule** block, one or more conditions can be defined, with nesting available as well.  See the sample rule structure, later in this article.

The "**indexed**" mode should be used when creating policies that will enforce tags or locations. This isn't required but it will prevent resources that don't support tags and locations from showing up as non-compliant in the compliance results. The one exception to this is resource groups. Policies that are attempting to enforce location or tags on a resource group should set mode to all and specifically target the Microsoft.Resources/subscriptions/resourceGroup type.  Policies that do not enforce tags or locations should be set to the "all" mode.

The "**strongType**" parameter metadata can be used to provide a multi-select list of options within the Azure portal.

The **allOf** condition is an array which requires that **all** of the conditions or logical operations it contains return **True**.  The **anyOf** condition is an array which requires only that **at least one** of the conditions or logical operations it contains returns **True**.  The **not** condition requires that the contained logical operation returns **False**.

### Policy Effects
Effects are applied in the following order:
- **disabled** - Policy and its assignment exist, but it has no effect.
- **append** and **modify**
  - Append adds field(s) to a resource if the condition(s) of the policy rule are met.  If the Append effect would change a field which already exists in the deployment request, then this is instead treated as a Deny effect for a deployment and as an Audit effect for an existing resource.  Append evaluates first in case it makes changes which would impact whether another effect would be applied.
  - Modify adds, updates, or removes properties from a resource.
- **deny** - Applies only upon deployment.  If an existing resource's configuration would have triggered the Deny effect, then it is instead treated as an Audit effect.  Deny is evaluated second to avoid duplicate audit entries, denial of a resource which would be made compliant by an Append effect, or deployment of a resource which should be denied.
- **audit** - Logs an audit entry if the condition(s) of the policy rule are met.
- **_____IfNotExists** - Once the request is provided to the Resource Provider and the Resource Provider returns a success status code, AuditIfNotExists and DeployIfNotExists are evaluated to determine if follow-up compliance logging or action is required.
  - **auditIfNotExists** - Generates an audit entry if the resource does not already exist.
  - **deployIfNotExists** - Deploys a resource if it does not already exist, defined within the Policy Rule Definition.  At this time the "deployIfNotExists" effect is only supported for built-in policy definitions.

### Policy Definition Rule Structure – Portal

When creating a policy definition in the Azure portal, you need to provide the full "policyRule" block of the configuration (see example).  Note that the portal is case sensitive in this particular circumstance.

Example:
```
{
  "policyRule": {
      "if": {<condition(s) or logicalOperator(s)>},
      "then": {<effect>}
  }
}
```

However, when reviewing an already-created policy rule in the portal, only the rule block itself, containing the "if" and "then" blocks, will be displayed like so:

```
{
  "if": {<condition(s) or logicalOperator(s)>},
  "then": {<effect>}
}
```

### Sample Rule Structure

```
{
  "if": {
    "allOf": [
      {
        "not": {
          "field": "tags",
          "containsKey": "application"
        }
      },
      {
        "field": "type",
        "equals": "Microsoft.Storage/storageAccounts"
      }
    ]
  },
  "then": {
    "effect": "deny"
  }
}

```

In the policy rule, you reference the definition's parameters with the following (example) syntax:

```
{
  "field": "location",
  "in": "[parameters('allowedLocations')]"
}
```

Here "field" refers to the "location" field in the target Azure resource being assessed for compliance.  In this example, the policy definition's rule is comparing the value of the resource's location field with the array of values in the definition's own "allowedLocations" parameter.  If the target (assessed) resource's location matches one of the definition's "allowedLocations" values, this code will return "true".

# Parameter Inheritance
There are several locations where values can be supplied to parameters in the Azure Policy resource objects.  Typically they are assigned when the Policy Definition or Policy Set Definition (Initiative) is assigned to a Subscription or Resource Group.  However, values can also be hard-coded into an individual Policy Definition's reference block _within_ a Policy Set Definition.  Additionally, if a built-in Policy Definition with the deployIfNotExists effect is assigned, values can also be hard-coded into the effect's details (to be passed to the nested ARM deployment template) or within the nested ARM template (just as is possible in any ARM template).

The table below summarizes the flow of supplied values, and what is possible at each:

| Order | Containing Policy Object | Parameters For...                     | Pulls from target Azure resource? | Accepts static value? |
| :---: | ------------------------ | ------------------------------------- | :-------------------------------: | :-------------------: |
| 0     | Policy Assignment        | Policy Assignment                     |                                   | ✔                     |
| 1     | Policy Set/Initiative    | Policy Set/Initiative                 |                                   |                       |
| 2     | Policy Set/Initiative    | Set's Definition Reference            |                                   | ✔                     |
| 3     | Policy Definition        | Policy Definition                     |                                   |                       |
| 4*    | Policy Definition        | deployIfNotExists Deployment          | ✔                                 | ✔                     |
| 5*    | Policy Definition        | deployIfNotExists Nested ARM Template |                                   | ✔                     |

The following diagram shows the logical flow of parameter value inheritance.  Note that this does not include the additional steps for a "deployIfNotExists" effect.

![](https://github.com/mrblackistone/LearningDevOps/blob/master/images/policy3.png)

Figure 3: Overview of Parameter Inheritance Logical Flow

## Array Handling
Note that conditional tests against arrays (using wildcard aliases) in Azure Policy definitions are all-or-nothing affairs.  There is currently no way to check each item in an array.

"Equals" means "all of the elements in the array equals this"
"notEquals" means "none of the elements in the array equals this"
When some elements of the array match and some don't, both "Equals" and "NotEquals" evaluate false.

|Not?&sup1;|Equals/notEquals|Value is in array?|Return|Effect|Explanation|
|--------|----|----|----|----|----|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|notEquals|Some|false|None|One of the elements of the array has the value. NotEquals means none do, so it evaluates false.
||notEquals|None|true|Deny|All of the elements come back as notEquals, so this logic returns true.
|✔|Equals|Some|true|Deny|Not all elements in array equal the value, so evaluates false.  "Not" reverses that to true.
|✔|Equals|None|true|Deny|No elements in array equal the value, so evaluates false.  "Not" reverses that to true.
|✔|notEquals|Some|true|Deny|
|✔|notEquals|None|false|None|
||equals|Some|false|None|Not all elements in array equal the value, so evaluates false.|
||equals|None|false|None|No elements in array equal the value, so evaluates false.|
||notEquals|All|false|None|All elements in array equal the value, so notEquals is false.|
|✔|notEquals|All|true|Deny|All elements in array equal the value, so notEquals is false.  "Not" reverses that to true.|
||equals|All|true|Deny|All elements in array equal the value, so equals is true.|
|✔|equals|All|false|None|All elements in array equal the value, so equals is true.  "Not" reverses that to false.|

Note 1:  If checked, logical test includes a "not" statement to reverse the result (true/false) of the underlying logic.

Examples of the four possible combinations of "not" and "equals/notEquals" for a single wildcard alias:

`"not": {"field": "Microsoft.Network/virtualNetworks/subnets[*].networkSecurityGroup.id", "equals": "<NSGResourceId>"}`

`"not": {"field": "Microsoft.Network/virtualNetworks/subnets[*].networkSecurityGroup.id", "notEquals": "<NSGResourceId>"}`

`{"field": "Microsoft.Network/virtualNetworks/subnets[*].networkSecurityGroup.id", "equals": "<NSGResourceId>"}`

`{"field": "Microsoft.Network/virtualNetworks/subnets[*].networkSecurityGroup.id", "notEquals": "<NSGResourceId>"}`

The following table makes it easier to figure out how to construct conditional logic based on desired outcomes when none, some, or all elements of an array match a reference value:

|Desired result when: All Match|Desired results when: Some match|Desired result when: None match|Code this:|
|----|----|----|----|
|Deny/Effect|Deny/Effect|Allow|Not(notEquals)|
|Deny/Effect|Allow|Allow|equals|
|Deny/Effect|Allow|Deny/Effect|anyOf(equals & notEquals)|
|Allow|Deny/Effect|Deny/Effect|Not(equals)|
|Allow|Deny/Effect|Allow|Not(anyOf(equals & notEquals))|
|Allow|Allow|Deny/Effect|notEquals|


## Log Analytics queries
The Log Analytics KQL (Kusto) query `AzureActivity | where OperationName == "Microsoft.Authorization/policies/deny/action"` returns any deny results due to Azure Policy.

# Examples

## Block App Gateway Listeners from Using Frontend IP Configurations That Use Public IP Addresses

Here we use Azure Policy's **count()** function to check if any frontend IP configurations on an Application Gateway don't conform to a naming standard that requires a specific suffix ("-PublicIP" by default).  It also checks if any of the App Gateway's listeners point to any frontend IP configurations so-named.  This means in Audit mode it will alert that at least one of the two requirements is not met.  In Deny mode it means that the app gateway cannot be deployed or updated unless all frontend IP configurations conform to the naming standard, and all listeners point to frontend IP configurations that *don't* have names indicating use of a public IP.

Note that if this policy is applied to a non-compliant existing Application Gateway, it may prevent any updates that would resolve the compliance items and instead require complete deletion of the resource, and then re-deployment with a compliant ARM template.

``` json
{
    "properties": {
        "mode": "all",
        "displayName": "Deny connection of listener to public front end IP configuration.",
        "description": "With a Deny effect this policy requires front end IP configurations that use public IPs to conform to a naming convention, and denies any listeners from using any frontend IP configurations so named.  With an Audit effect, this policy reports when a frontend IP configuration is not named as defined in this policy, or when a listener is configured to point to one so named.",
        "parameters": {
            "policyEffect": {
                "type": "String",
                "metadata": {
                    "displayName": "policyEffect",
                    "description": null
                },
                "allowedValues": [
                    "disabled",
                    "audit",
                    "deny"
                ],
                "defaultValue": "audit"
            },
            "frontendSuffix": {
                "type": "String",
                "metadata": {
                    "displayName": "Front end suffix",
                    "description": "Suffix required on any frontend IP configuration that's configured to use a public IP address resource."
                },
                "defaultValue": "-PublicIP"
            }
        },
        "policyRule": {
            "if": {
                "allOf": [
                    {
                        "field": "type",
                        "equals": "Microsoft.Network/applicationGateways"
                    },
                    {
                        "anyOf": [
                            {
                                "count": {
                                    "field": "Microsoft.Network/applicationGateways/frontendIPConfigurations[*]",
                                    "where": {
                                        "allOf": [
                                            {
                                                "field": "Microsoft.Network/applicationGateways/frontendIPConfigurations[*].publicIPAddress.id",
                                                "exists": "true"
                                            },
                                            {
                                                "field": "Microsoft.Network/applicationGateways/frontendIPConfigurations[*].name",
                                                "notLike": "[concat('*', parameters('frontendSuffix'))]"
                                            }
                                        ]
                                    }
                                },
                                "greater": 0
                            },
                            {
                                "count": {
                                    "field": "Microsoft.Network/applicationGateways/httpListeners[*]",
                                    "where": {
                                        "field": "Microsoft.Network/applicationGateways/httpListeners[*].frontendIPConfiguration.id",
                                        "like": "[concat('*', parameters('frontendSuffix'))]"
                                    }
                                },
                                "greater": 0
                            }
                        ]
                    }
                ]
            },
            "then": {
                "effect": "[parameters('policyEffect')]"
            }
        }
    }
}
```