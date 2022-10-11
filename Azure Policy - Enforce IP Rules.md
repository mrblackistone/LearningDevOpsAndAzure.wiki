# Table of Contents

<!-- TOC -->

- [Table of Contents](#table-of-contents)
- [Introduction](#introduction)
- [Warnings and Considerations](#warnings-and-considerations)
- [Customization](#customization)
  - [Use in a Policy Set Initiative assigned at the Root Tenant or Management Group level](#use-in-a-policy-set-initiative-assigned-at-the-root-tenant-or-management-group-level)
  - [Use in a Policy Set Initiative assigned at the Subscription Level](#use-in-a-policy-set-initiative-assigned-at-the-subscription-level)
  - [Individual Assignment of Definition to any Scope](#individual-assignment-of-definition-to-any-scope)
- [IP Rule Format Summary](#ip-rule-format-summary)
- [Using the Example Policy Definitions](#using-the-example-policy-definitions)
- [Example Templates by Resource Type](#example-templates-by-resource-type)
  - [Storage](#storage)
  - [Key Vault](#key-vault)
  - [Azure Cosmos DB Account untested](#azure-cosmos-db-account-untested)

<!-- /TOC -->


&nbsp;  

# Introduction

The purpose of this article is to provide example Azure Policy definitions that could be used to enforce required IP rules for various PaaS services through the use of the "modify" effect.

Improperly used, the "modify" effect can be dangerous when introduced to a production environment.  Always test first with an "audit" effect, and consider the use of the "deny" affect instead of "modify" to avoid the risk of changing in-use resources the next time they are updated.

&nbsp;  

# Warnings and Considerations

**WARNING**:  Assignment of these Azure Policy definitions is almost certain to cause existing applications in your environment to break.  In order to deploy these safely, you must perform the following *in order*:

1. Identify all instances of the PaaS service affected by the policy you plan to assign.
2. Assign the policy to the specific resource groups which require custom IP rules, using the appropriate parameter to provide the necessary IP addresses.
3. Assign the policy with a blank set of rules to some form of larger scope (subscription, management group, or root tenant) with the following caveats:
   - It must exclude all of the resource groups identified in step 1 that were assigned the policy with custom IP rules in step 2, to prevent a "modify" conflict between the two policy assignments.
   - It must have a blank set of IP rules to ensure the default state is to deny inbound access to the PaaS services from any public IP addresses, and strips any added IP rules so that no disallowed IP rules can persist.

If these steps are followed in order, you'll have:

- A "global" assignment at a high level that by default blocks inbound traffic to the PaaS service(s) from public IP addresses, and removes all IP rules (thus preventing the use of unapproved IPs.)
- Various "local" assignments at individual resource group levels, with customized/approved lists of IPs provided that are appropriate to the resource(s) in each resource group.
   - Note that if two resources of the same type have different sets of approved IP rules, they must be placed in separate resource groups, as Azure Policy cannot be scoped to individual resources.

Remember that IP rules are only one way to limit access to your PaaS services and should be neither relied on nor expected to fulfill the entirety of your security hardening needs.  In some cases IP rules may not be appropriate or possible.  Some specific examples and considerations are listed here.

- Some services do not have static ranges that can be added to IP rules.  In these circumstances you may need to use the option to allow all Azure IPs, (which still does not allow inbound traffic from outside the Azure environment).
   - Note:  Resources that use separate start and end IPs (e.g. Azure SQL and Azure MySQL) can enable this by allowing a range that starts and ends with "0.0.0.0".
- The way Azure routes traffic in certain circumstances internally results in traffic appearing to come from the 100.64.0.0/10 range (100.64.0.0 through 100.127.255.255), which is a range reserved by IANA as "Shared Address Space" per RFC 6598 that is not publicly routable.  Ergo, it may be necessary to add this range to your service's IP rules to prevent intermittent failures.
- Trusted Services may need to be given permission to access a PaaS service such as Key Vault.  This allows them to bypass the firewall.  A list of services can be found <a href="https://learn.microsoft.com/en-us/azure/key-vault/general/overview-vnet-service-endpoints#trusted-services">here</a>.

Policy rule definitions have limits, as detailed here:  https://learn.microsoft.com/en-us/azure/governance/policy/concepts/definition-structure#policy-rule

&nbsp;  

# Customization

These rules are written by default to be applied within a Policy Set (Initiative) that's assigned at the Root Tenant or Management Group level, and may contain comments that must be removed before use.  Modify the examples as specified in whichever one of the three scenarios listed below suits your purpose:


&nbsp;  

## Use in a Policy Set (Initiative) assigned at the Root Tenant or Management Group level

1. Remove all comments, if any, as denoted with a preceding `//`
2. No other changes required


&nbsp;  

## Use in a Policy Set (Initiative) assigned at the Subscription Level

If a rule is to be applied as part of a Policy Set (Initiative) that is assigned at an individual Subscription's level, you should make the following changes:

1. Remove all comments, if any, as denoted with a preceding `//`
2. Change the name of the parameter from `ResourceGroupIDExemptions` to `ResourceGroupExemptions`.
3. Change the default value(s), if any, of this parameter from resource group resource IDs to resource group names.
4. In the body of the policy rule, change the reference to the parameter from `"notIn": "[parameters('ResourceGroupIDExemptions')]"` to `"notIn": "[parameters('ResourceGroupExemptions')]"`
5. In the body of the policy rule, change the value that's compared to the parameter from `"value": "[resourceGroup().id]"` to `"value": "[resourceGroup().name]"`

&nbsp;  

## Individual Assignment of Definition to any Scope

If a rule is to be applied individually and not as part of a Policy Set (Initiative) then you can remove all references to the Resource Group ID Exemptions, as follows:

1. **Remove** all comments, if any, as denoted with a preceding `//`
2. **Remove** the `ResourceGroupIDExemptions` parameter from the definition.  This parameter block looks something like this before you remove it:

```json
"ResourceGroupIDExemptions": {
  "type": "Array",
  "metadata": {
    "displayName": "Resource Group ID Exemptions",
    "description": "Array of the Resource IDs of Resource Groups that are exempted from this policy."
  },
  "defaultValue": [
    "/subscriptions/{SubscriptionId}/resourceGroups/{ResourceGroupName}"
  ]
}
```

3. **Remove** the reference to this parameter from the body of the policy rule.  This reference often looks something like this before you remove it:

```json
{
  "value": "[resourceGroup().id]",
  "notIn": "[parameters('ResourceGroupIDExemptions')]"
}
```

4. You will then instead use the built-in exemptions feature to exempt various scopes from the assigned definition.

&nbsp;  

# IP Rule Format Summary

| Resource         | Parent Resource                       | Child Resource | Alias Suffix                       | Accepts IP? | Accepts CIDR? | Separate Start/End IPs?     |
|------------------|---------------------------------------|:--------------:|:----------------------------------:|:-----------:|:-------------:|:---------------------------:|
| Storage          | Microsoft.Storage/storageAccounts     | /networkAcls    | .ipRules<br>.defaultAction        | Yes         | Yes           | No                          |
| Key Vault        | Microsoft.KeyVault/vaults             | /networkAcls    | .ipRules<br>.defaultAction        | Yes         | Yes           | No                          |
| CosmosDB         | Microsoft.DocumentDb/databaseAccounts | N/A             | /ipRules[\*].ipAddressOrRange     | Yes         | Yes           | No                          |

Note:  App Service cannot be enforced in this way because the Microsoft.Web/sites/config/ipSecurityRestrictions alias is currently (at the time of this writing) not modifiable.

Note:  Azure SQL Server, Azure DB for MySQL, and Azure DB for Postgre SQL cannot be enforced in this way because their IP rules are each individual child resources and Azure Policy is evaluated against each resource individually.  You can block disallowed IP rules for these services, but you cannot force that a specific list of allowed IP rules exist.

Note:  The full alias is composed by combining the parent resource, child resource (if any), and alias suffix indicated above.  (e.g. `Microsoft.Storage/storageAccounts/networkAcls.ipRules[*].value` or `Microsoft.DocumentDb/databaseAccounts/ipRules[*].ipAddressOrRange`)

&nbsp;  

# Using the Example Policy Definitions

Using the "modify" effect to strip out or set IP rules can be very dangerous in a live environment, and implementing this capability in production must be done with extreme care and caution.  Generally it's safer to use Audit or Deny effects, and then address out-of-compliance resources directly with the application team rather than automatically changing their IP rules, possibly without warning, the next time their resources are updated or deployed.

If you still decide to use the "modify" effect to enforce IP rules, then to do so safely you would need to perform the following steps *in order*:

1. **Identify** the parent scope (subscription, management group, or root tenant) where the "remove all IP rules from all Key Vault/Storage services" policy will be assigned in Step 5.
2. **Identify** within that scope which applications have Key Vault and/or Storage resources that need IP rules.
3. **Remediate** resource group architecture: If an app has multiple instances of the same type of PaaS service that need different sets of IP rules, they need to be deployed to separate resource groups.  This would need to be resolved for all apps within the identified scope in Step 1 before you can proceed to Step 4.
   - For example, if "App A" uses two Key Vaults, and those two Key Vaults need different IP rules, then "App A" needs to be redeployed with the two Key Vaults in different resource groups.
4. **Assign** a "modify" policy for each resource type to each resource group containing a resource that requires IP rules and supply the approved IPs as part of the assignment.  This needs to be completed for all PaaS services of a given type that need IP rules within the scope from Step 1 before you can proceed to Step 5.
5. **Assign** the same "modify" policy for each resource type at the scope from Step 1, supplying a blank set of allowed IP rules (a blank array).  This will strip IP rules from all PaaS services of the given type (storage or key vault) within that scope that aren't modified by the assignments from Step 4.

&nbsp;  

# Example Templates by Resource Type

&nbsp;  

## Storage

This example policy definition for Azure Storage works by:

1. Ensuring the target's resource group is not in the exemption list.
2. Ensuring the resource type is either 'Microsoft.Storage/storageAccounts' or 'Microsoft.Storage/storageAccounts/networkAcls'.  This is necessary to ensure the policy is applied whether a networkAcl child resource is deployed individually or nested within a storageAccount parent resource's template.

If the checks pass, the policy effect "modify" is triggered and the rules are updated to either disallow any IPs or to allow only defined (approved) IPs.

Note:  Azure Storage also has an alias `Microsoft.Storage/storageAccounts/networkAcls.bypass` that can be set to "Azure Services" to allow trusted Microsoft services to reach the Storage Account or "None" to block them.  This control, like VNet rules, falls outside of the IP firewall rules and is therefore not included in the example policy definition.

Example parameter value:

```json
[
  {
    "value": "23.0.0.0/8",
    "action":"allow"
  },
  {
    "value": "24.5.6.7",
    "action":"allow"
  }
]
```

Example policy definition:

```json
{
  "$schema": "https://azurepolicyfullschema.blob.core.windows.net/schemas/2020-10-01/policyFullDefinition.json#",
  "mode": "All",
  "parameters": {
    "RequiredIPRules": {
      "type": "Array",
      "metadata": {
        "displayName": "Storage Account required IP rules",
        "description": "Array of IP addresses required in firewall rules, in the format {\"value\": \"{IP-or-CIDR-Formatted-IP}\",\"action\":\"allow\"}."
      },
      "defaultValue": []
    },
    "ResourceGroupIDExemptions": {
      "type": "Array",
      "metadata": {
        "displayName": "Resource Group ID Exemptions",
        "description": "Array of the Resource IDs of Resource Groups that are exempted from this policy, in the format'/subscriptions/{SubscriptionId}/resourceGroups/{ResourceGroupName}'."
      },
      "defaultValue": []
    }
  },
  "policyRule": {
    "if": {
      "allOf": [
        {
          "anyOf": [
            {
              "field": "type",
              "equals": "Microsoft.Storage/storageAccounts"
            },
            {
              "field": "type",
              "equals": "Microsoft.Storage/storageAccounts/networkAcls"
            }
          ]
        },
        {
          "value": "[resourceGroup().id]",
          "notIn": "[parameters('ResourceGroupIDExemptions')]"
        }
      ]
    },
    "then": {
      "effect": "modify",
      "details": {
        "roleDefinitionIds": [
          "/providers/Microsoft.Authorization/roleDefinitions/17d1049b-9a84-46fb-8f53-869881c3d3ab"
        ],
        "conflictEffect": "deny",
        "operations": [
          {
            "operation": "addOrReplace",
            "field": "Microsoft.Storage/storageAccounts/networkAcls/ipRules",
            "value": "[parameters('RequiredIPRules')]"
          },
          {
            "operation": "addOrReplace",
            "field": "Microsoft.Storage/storageAccounts/networkAcls/defaultAction",
            "value": "Deny"
          }
        ]
      }
    }
  }
}
```

&nbsp;  

## Key Vault

This example policy definition for an Azure Key Vault works by:

1. Ensuring the target's resource group is not in the exemption list.
2. Ensuring the resource type is either 'Microsoft.KeyVault/vaults' or 'Microsoft.KeyVault/vaults/networkAcls'.  This is necessary to ensure the policy is applied whether a networkAcl child resource is deployed individually or nested within a vault parent resource's template.

If the checks pass, the policy effect "modify" is triggered and the rules are updated to either disallow any IPs or to allow only defined (approved) IPs.

Note:  Azure Key Vault also has an alias `Microsoft.KeyVault/vaults/networkAcls.bypass` that can be set to "Azure Services" to allow trusted Microsoft services to reach the Key Vault or "None" to block them.  This control, like VNet rules, falls outside of the IP firewall rules and is therefore not included in the example policy definition.

Example parameter value:

```json
[
  {
    "value": "23.0.0.0/8",
    "action":"allow"
  },
  {
    "value": "24.5.6.7",
    "action":"allow"
  }
]
```

Example policy definition:

```json
{
  "$schema": "https://azurepolicyfullschema.blob.core.windows.net/schemas/2020-10-01/policyFullDefinition.json#",
  "mode": "All",
  "parameters": {
    "RequiredIPRules": {
      "type": "Array",
      "metadata": {
        "displayName": "Key Vault Required IP Rules",
        "description": "Array of IP addresses required in firewall rules, in the format {\"value\": \"{IP-or-CIDR-Formatted-IP}\",\"action\":\"allow\"}."
      },
      "defaultValue": []
    },
    "ResourceGroupIDExemptions": {
      "type": "Array",
      "metadata": {
        "displayName": "Resource Group ID Exemptions",
        "description": "Array of the Resource IDs of Resource Groups that are exempted from this policy, in the format'/subscriptions/{SubscriptionId}/resourceGroups/{ResourceGroupName}'."
      },
      "defaultValue": []
    }
  },
  "policyRule": {
    "if": {
      "allOf": [
        {
          "anyOf": [
            {
              "field": "type",
              "equals": "Microsoft.KeyVault/vaults"
            },
            {
              "field": "type",
              "equals": "Microsoft.KeyVault/vaults/networkAcls"
            }
          ]
        },
        {
          "value": "[resourceGroup().id]",
          "notIn": "[parameters('ResourceGroupIDExemptions')]"
        }
      ]
    },
    "then": {
      "effect": "modify",
      "details": {
        "roleDefinitionIds": [
          "/providers/Microsoft.Authorization/roleDefinitions/f25e0fa2-a7c8-4377-a976-54943a77a395"
        ],
        "conflictEffect": "deny",
        "operations": [
          {
            "operation": "addOrReplace",
            "field": "Microsoft.KeyVault/vaults/networkAcls.ipRules",
            "value": "[parameters('RequiredIPRules')]"
          },
          {
            "operation": "addOrReplace",
            "field": "Microsoft.KeyVault/vaults/networkAcls.defaultAction",
            "value": "Deny"
          }
        ]
      }
    }
  }
}
```

&nbsp;  

## Azure Cosmos DB Account (untested)

Modification/enforcement of IP rules for Azure CosmosDB is more complicated because, though it's similar to the process for Storage and Key Vault, it requires two separate and completely different Azure Policies.  This is because Azure CosmosDB requires "publicNetworkAccess" to be enabled when it has IP rules, but also when it has no IP rules but does have subnet rules, but then requires it to be either disabled or enabled (depending on need) when there are no rules of either type.  As a result, the two policies required are:

- A policy to modify the IP rules.  If at least 1 rule is supplied, the policy also sets "publicNetworkAccess" to "enabled".  Otherwise, it leaves it alone.
- A policy to block public network access by default if the resource has no IP rules and no subnet rules.

Because of the potential for conflict between the two policies, the one to disable public network access is set to have a conflict effect of "audit" and the one to apply the IP rules is set to "deny".

Beyond that, you would largely follow the same steps as with Storage and Key Vault, but you would need to perform assignments and exemptions for one or both of the two policies on a case-by-case basis.

<hr>

The first example policy definition for Cosmos DB to apply approved IP rules works by:

1. Ensuring the target's resource group is not in the exemption list.
2. Ensuring the resource type is 'Microsoft.DocumentDb/databaseAccounts'.  Unlike some other examples, only the one resource type is needed because IP rules for this resource type are properties of the parent and not of a child resource.

If the checks pass, the policy effect "modify" is triggered and the rules are updated to either disallow any IPs or to allow only defined (approved) IPs.

<hr>

The second example policy definition for Cosmos DB to deny public network access works by:

1. Ensuring the target's resource group is not in the exemption list.
2. Ensuring the resource type is 'Microsoft.DocumentDb/databaseAccounts'.  Unlike some other examples, only the one resource type is needed because IP rules for this resource type are properties of the parent and not of a child resource.
3. Counting the IP rules.
4. Counting the virtual network rules.

If the policy counts 0 IP rules and 0 virtual network rules, and the other checks pass, the policy effect "modify" is triggered and "publicNetworkAccess" is set to "disabled".

<hr>

**IMPORTANT**: The following IPs, and probably others, are necessary in order to reach the Cosmos DB database from the Azure portal.  Allowing these IP addresses is the equivalent of checking the box in the portal labeled "Allow access from Azure portal".

```json
"52.244.48.71",
"52.176.6.30",
"52.169.50.45",
"52.187.184.26"
```

Example parameter value:

```json
[
  {
    "ipAddressOrRange": "23.0.0.0/8"
  },
  {
    "ipAddressOrRange": "24.5.6.7"
  }
]
```

Example policy definition:

```json
{
  "$schema": "https://azurepolicyfullschema.blob.core.windows.net/schemas/2020-10-01/policyFullDefinition.json#",
  "mode": "All",
  "parameters": {
    "RequiredIPRules": {
      "type": "Array",
      "metadata": {
        "displayName": "Azure CosmosDB Account required IP rules",
        "description": "Array of IP addresses required in firewall rules, in the format {\"ipAddressOrRange\": \"{IP-or-CIDR-Formatted-IP}\"}."
      },
      "defaultValue": []
    },
    "ResourceGroupIDExemptions": {
      "type": "Array",
      "metadata": {
        "displayName": "Resource Group ID Exemptions",
        "description": "Array of the Resource IDs of Resource Groups that are exempted from this policy, in the format'/subscriptions/{SubscriptionId}/resourceGroups/{ResourceGroupName}'."
      },
      "defaultValue": []
    }
  },
  "policyRule": {
    "if": {
      "allOf": [
        {
          "field": "type",
          "equals": "Microsoft.DocumentDB/databaseAccounts"
        },
        {
          "value": "[resourceGroup().id]",
          "notIn": "[parameters('ResourceGroupIDExemptions')]"
        }
      ]
    },
    "then": {
      "effect": "modify",
      "details": {
        "roleDefinitionIds": [
          "/providers/Microsoft.Authorization/roleDefinitions/230815da-be43-4aae-9cb4-875f7bd000aa"
        ],
        "conflictEffect": "deny",
        "operations": [
          {
            "operation": "addOrReplace",
            "field": "Microsoft.DocumentDB/databaseAccounts/ipRules",
            "value": "[parameters('RequiredIPRules')]"
          },
          {
            "condition": "[greater(length(parameters('RequiredIPRules')), 0)]",
            "operation": "addOrReplace",
            "field": "Microsoft.DocumentDB/databaseAccounts/publicNetworkAccess",
            "value": "Enabled"
          }
        ]
      }
    }
  }
}
```

Example policy to disable internet access:

```json
{
  "$schema": "https://azurepolicyfullschema.blob.core.windows.net/schemas/2020-10-01/policyFullDefinition.json#",
  "mode": "All",
  "parameters": {
    "ResourceGroupIDExemptions": {
      "type": "Array",
      "metadata": {
        "displayName": "Resource Group ID Exemptions",
        "description": "Array of the Resource IDs of Resource Groups that are exempted from this policy, in the format'/subscriptions/{SubscriptionId}/resourceGroups/{ResourceGroupName}'."
      },
      "defaultValue": []
    }
  },
  "policyRule": {
    "if": {
      "allOf": [
        {
          "field": "type",
          "equals": "Microsoft.DocumentDB/databaseAccounts"
        },
        {
          "value": "[resourceGroup().id]",
          "notIn": "[parameters('ResourceGroupIDExemptions')]"
        },
        {
          "count": {
            "field": "Microsoft.DocumentDB/databaseAccounts/ipRules[*]"
          },
          "equals": 0
        },
        {
          "count": {
            "field": "Microsoft.DocumentDB/databaseAccounts/virtualNetworkRules[*]"
          },
          "equals": 0
        }
      ]
    },
    "then": {
      "effect": "modify",
      "details": {
        "roleDefinitionIds": [
          "/providers/Microsoft.Authorization/roleDefinitions/230815da-be43-4aae-9cb4-875f7bd000aa"
        ],
        "conflictEffect": "deny",
        "operations": [
          {
            "operation": "addOrReplace",
            "field": "Microsoft.DocumentDB/databaseAccounts/publicNetworkAccess",
            "value": "Disabled"
          }
        ]
      }
    }
  }
}
```
