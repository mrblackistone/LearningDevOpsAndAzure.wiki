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
- [Example Templates by Resource Type](#example-templates-by-resource-type)
  - [Storage](#storage)
  - [Key Vault](#key-vault)
  - [Azure SQL](#azure-sql)
  - [Azure Cosmos DB Account untested](#azure-cosmos-db-account-untested)
  - [Azure Database for MySQL Flexible Servers untested](#azure-database-for-mysql-flexible-servers-untested)
  - [Azure Database for MySQL Single Server untested](#azure-database-for-mysql-single-server-untested)
  - [Azure Database for Postgre SQL Flexible Servers untested](#azure-database-for-postgre-sql-flexible-servers-untested)
  - [Azure Database for Postgre SQL Single Server untested](#azure-database-for-postgre-sql-single-server-untested)
  - [App Service Web App untested](#app-service-web-app-untested)

<!-- /TOC -->


&nbsp;  

# Introduction

The purpose of this article is to provide example Azure Policy definitions that could be used to audit various PaaS services to ensure they are using only allowed IP addresses or ranges in their individual firewall rules.


&nbsp;  

# Warnings and Considerations

Remember that IP rules are only one way to limit access to your PaaS services and should be neither relied on nor expected to fulfill the entirety of your security hardening needs.  In some cases IP rules may not be appropriate or possible.  Some specific examples and considerations are listed here.

- Some services do not have static ranges that can be added to IP rules.  In these circumstances you may need to use the option to allow all Azure IPs, which still blocks traffic coming from outside the Azure environment.
   - Resources that use separate start and end IPs (e.g. Azure SQL and Azure MySQL) can enable this by allowing the range that starts and ends with 0.0.0.0
- The way Azure routes traffic in certain circumstances internally results in traffic appearing to come from the 100.64.0.0/10 range (100.64.0.0 through 100.127.255.255), which is a range reserved by IANA as "Shared Address Space" per RFC 6598 that is not publicly routable.  Ergo, this range may be necessary to prevent intermittent failures.
- Trusted Services may need to be given permission to access a PaaS service such as Key Vault.  This allows them to bypass the firewall.  A list of services can be found <a href="https://learn.microsoft.com/en-us/azure/key-vault/general/overview-vnet-service-endpoints#trusted-services">here</a>.

Policy rule definitions have limits, as detailed here:  https://learn.microsoft.com/en-us/azure/governance/policy/concepts/definition-structure#policy-rule

&nbsp;  

# Customization

These rules are written by default to be applied within a Policy Set (Initiative) that's assigned at the Root Tenant or Management Group level, and also contain comments that must be removed before use.  Modify the examples as specified in whichever one of the three scenarios listed below suits your purpose:


&nbsp;  

## Use in a Policy Set (Initiative) assigned at the Root Tenant or Management Group level

- Remove all comments, if any, as denoted with a preceding `//`
- No other changes required


&nbsp;  

## Use in a Policy Set (Initiative) assigned at the Subscription Level

If a rule is to be applied as part of a Policy Set (Initiative) that is assigned at an individual Subscription's level, you should make the following changes:

- Remove all comments, if any, as denoted with a preceding `//`
- Change the name of the parameter from `ResourceGroupIDExemptions` to `ResourceGroupExemptions`.
- Change the default value(s), if any, of this parameter from resource IDs to resource group names.
- In the body of the policy rule, change the reference to the parameter from `"notIn": "[parameters('ResourceGroupIDExemptions')]"` to `"notIn": "[parameters('ResourceGroupExemptions')]"`
- In the body of the policy rule, change the value that's compared to the parameter from `"value": "[resourceGroup().id]"` to `"value": "[resourceGroup().name]"`

&nbsp;  

## Individual Assignment of Definition to any Scope

If a rule is to be applied individually and not as part of a Policy Set (Initiative) then you can remove all references to the Resource Group ID Exemptions, as follows:

- **Remove** all comments, if any, as denoted with a preceding `//`
- **Remove** the `ResourceGroupIDExemptions` parameter from the definition.  This parameter block looks something like this before you remove it:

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

- **Remove** the reference to this parameter from the body of the policy rule.  This reference often looks something like this before you remove it:

```json
{
  "value": "[resourceGroup().id]",
  "notIn": "[parameters('ResourceGroupIDExemptions')]"
}
```

- Use the built-in exemptions feature to exempt various scopes from the applied definition.

&nbsp;  

# IP Rule Format Summary

| Resource         | Parent Resource                       | Child Resource | Alias Suffix                      | Accepts IP? | Accepts CIDR? | Separate Start/End IPs?     |
|------------------|---------------------------------------|:--------------:|:---------------------------------:|:-----------:|:-------------:|:---------------------------:|
| Storage          | Microsoft.Storage/storageAccounts     | /networkAcls    | .ipRules[\*].value                | No          | Yes           | No                          |
| Key Vault        | Microsoft.KeyVault/vaults             | /networkAcls    | .ipRules[\*].value                | No          | Yes           | No                          |
| SQL              | Microsoft.Sql/servers                 | /firewallRules  | /startIpAddress<br>/endIpAddress | No          | No            | Yes                         |
| CosmosDB         | Microsoft.DocumentDb/databaseAccounts | N/A             | /ipRules[\*].ipAddressOrRange     | Yes         | Yes           | No                          |
| MySQL Flexible   | Microsoft.DBForMySql/flexibleServers  | /firewallRules  | /startIpAddress<br>/endIpAddress | No          | No            | Yes                         |
| MySQL Single     | Microsoft.DBForMySql/servers          | /firewallRules  | /startIpAddress<br>/endIpAddress | No          | No            | Yes                         |
| Postgre Flexible | Microsoft.DBForPostgreSQL/flexibleServers  | /firewallRules  | /startIpAddress<br>/endIpAddress | No     | No            | Yes                         |
| Postgre Single   | Microsoft.DBForPostgreSQL/servers     | /firewallRules  | /startIpAddress<br>/endIpAddress | No          | No            | Yes                         |
| App Service      | Microsoft.Web/sites                   | /config         | /ipSecurityRestrictions[\*].ipAddress<br>/ipSecurityRestrictions[\*].action | No | Yes | No    |

Note:  The full alias is composed by combining the parent resource, child resource (if any), and alias suffix indicated above.  (e.g. `Microsoft.Storage/storageAccounts/networkAcls.ipRules[*].value` or `Microsoft.DocumentDb/databaseAccounts/ipRules[*].ipAddressOrRange`)

&nbsp;  

# Example Templates by Resource Type

&nbsp;  

## Storage

This example policy definition for an Azure Key Vault works by:

1. Ensuring the target's resource group is not in the exemption list.
2. Ensuring the resource type is either 'Microsoft.Storage/storageAccounts' or 'Microsoft.Storage/storageAccounts/networkAcls'.  This is necessary to ensure the policy is applied whether a networkAcl child resource is deployed individually or nested within a storageAccount parent resource's template.
3. Counting the number of IP rules that are not in the allow list.

If the count of IP rules not in the allow list is greater than '0' and the other checks pass, the policy effect is triggered.

Note:  Azure Storage also has an alias `Microsoft.Storage/storageAccounts/networkAcls.bypass` that can be set to "Azure Services" to allow trusted Microsoft services to reach the Storage Account or "None" to block them.  This control, like VNet rules, falls outside of the IP firewall rules and is therefore not included in the example policy definition.

```json
{
  "mode": "All",
  "parameters": {
      "AllowedIPs": {
          "type": "Array",
          "metadata": {
              "displayName": "Storage Account IP Rule Audit",
              "description": "Array of IP addresses allowed in firewall rules in CIDR format (e.g. 42.0.0.0/24)."
          },
          "defaultValue": [
            "23.23.23.40/29",
            "23.23.23.48/29",
            "23.23.23.56/29",
            "23.23.23.64/29",
            "170.170.37.0/24",
            "170.170.36.20/30",
            "170.170.36.28/30"
          ]
      },
      "ResourceGroupIDExemptions": {
          "type": "Array",
          "metadata": {
              "displayName": "Resource Group ID Exemptions",
              "description": "Array of the Resource IDs of Resource Groups that are exempted from this policy, in the format '/subscriptions/{SubscriptionId}/resourceGroups/{ResourceGroupName}'."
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
                  "count": {
                      "field": "Microsoft.Storage/storageAccounts/networkAcls.ipRules[*]",
                      "where": {
                          "field": "Microsoft.Storage/storageAccounts/networkAcls.ipRules[*].value",
                          "notIn": "[parameters('AllowedIPs')]"
                      }
                  },
                  "greater": 0
              },
              {
                  "value": "[resourceGroup().id]",
                  "notIn": "[parameters('ResourceGroupIDExemptions')]"
              }
          ]
      },
      "then": {
          "effect": "audit"
      }
  }
}
```

&nbsp;  

## Key Vault

This example policy definition for an Azure Key Vault works by:

1. Ensuring the target's resource group is not in the exemption list.
2. Ensuring the resource type is either 'Microsoft.KeyVault/vaults' or 'Microsoft.KeyVault/vaults/networkAcls'.  This is necessary to ensure the policy is applied whether a networkAcl child resource is deployed individually or nested within a vault parent resource's template.
3. Counting the number of IP rules that are not in the allow list.

If the count is greater than '0' and the other checks pass, the policy effect is triggered.

Note:  Azure Key Vault also has an alias `Microsoft.KeyVault/vaults/networkAcls.bypass` that can be set to "Azure Services" to allow trusted Microsoft services to reach the Key Vault or "None" to block them.  This control, like VNet rules, falls outside of the IP firewall rules and is therefore not included in the example policy definition.

```json
{
  "mode": "All",
  "parameters": {
      "AllowedIPs": {
          "type": "Array",
          "metadata": {
              "displayName": "Key Vault Allowed IP Rules",
              "description": "Array of IP addresses allowed in firewall rules, in CIDR format (e.g. 42.0.0.0/24)."
          },
          "defaultValue": [
            "23.23.23.40/29",
            "23.23.23.48/29",
            "23.23.23.56/29",
            "23.23.23.64/29",
            "170.170.37.0/24",
            "170.170.36.20/30",
            "170.170.36.28/30"
          ]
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
                  "count": {
                      "field": "Microsoft.KeyVault/vaults/networkAcls.ipRules[*]",
                      "where": {
                          "field": "Microsoft.KeyVault/vaults/networkAcls.ipRules[*].value",
                          "notIn": "[parameters('AllowedIPs')]"
                      }
                  },
                  "greater": 0
              },
              {
                  "value": "[resourceGroup().id]",
                  "notIn": "[parameters('ResourceGroupIDExemptions')]"
              }
          ]
      },
      "then": {
          "effect": "audit"
      }
  }
}
```

&nbsp;  

## Azure SQL

This example policy definition for an Azure Key Vault works by:

1. Ensuring the target's resource group is not in the exemption list.
2. Ensuring the resource type is either 'Microsoft.Sql/servers' or 'Microsoft.Sql/servers/firewallRules'.  This is necessary to ensure the policy is applied whether a firewallRule child resource is deployed individually or nested within a vault parent resource's template.
3. Checking to see if the individual firewallRule resource is not any of the specified combinations of startIpAddress and endIpAddress.

If the firewall rule is not any of the specified combinations and the other checks pass, the policy effect is triggered.

```json
{
  "mode": "All",
  "parameters": {
    "ResourceGroupIDExemptions": {
      "type": "Array",
      "metadata": {
        "displayName": "Resource Group ID Exemptions",
        "description": "Array of the Resource IDs of Resource Groups that are exempted from this policy, in the format '/subscriptions/{SomeSubscriptionId}/resourceGroups/{ResourceGroupName}'."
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
              "equals": "Microsoft.Sql/servers"
            },
            {
              "field": "type",
              "equals": "Microsoft.Sql/servers/firewallRules"
            }
          ]
        },
        {
          "value": "[resourceGroup().id]",
          "notIn": "[parameters('ResourceGroupIDExemptions')]"
        },
        {
          "not": {
            "anyOf": [
              {
                "allOf": [
                  {
                    "field": "Microsoft.Sql/servers/firewallRules/startIpAddress",
                    "equals": "23.23.23.40"
                  },
                  {
                    "field": "Microsoft.Sql/servers/firewallRules/endIpAddress",
                    "equals": "23.23.23.47"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.Sql/servers/firewallRules/startIpAddress",
                    "equals": "23.23.23.48"
                  },
                  {
                    "field": "Microsoft.Sql/servers/firewallRules/endIpAddress",
                    "equals": "23.23.23.55"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.Sql/servers/firewallRules/startIpAddress",
                    "equals": "23.23.23.56"
                  },
                  {
                    "field": "Microsoft.Sql/servers/firewallRules/endIpAddress",
                    "equals": "23.23.23.63"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.Sql/servers/firewallRules/startIpAddress",
                    "equals": "23.23.23.64"
                  },
                  {
                    "field": "Microsoft.Sql/servers/firewallRules/endIpAddress",
                    "equals": "23.23.23.71"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.Sql/servers/firewallRules/startIpAddress",
                    "equals": "170.170.37.0"
                  },
                  {
                    "field": "Microsoft.Sql/servers/firewallRules/endIpAddress",
                    "equals": "170.170.37.255"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.Sql/servers/firewallRules/startIpAddress",
                    "equals": "170.170.36.20"
                  },
                  {
                    "field": "Microsoft.Sql/servers/firewallRules/endIpAddress",
                    "equals": "170.170.36.23"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.Sql/servers/firewallRules/startIpAddress",
                    "equals": "170.170.36.28"
                  },
                  {
                    "field": "Microsoft.Sql/servers/firewallRules/endIpAddress",
                    "equals": "170.170.36.31"
                  }
                ]
              }
            ]
          }
        }
      ]
    },
    "then": {
      "effect": "audit"
    }
  }
}
```

Note:  There are examples online that show a simplified Policy for Sql Server IP rules, but those examples compare any given startIpAddress to a list of allowed starting IP addresses, and does the same for endIpAddress.  The problem with that method is it allows someone to combined a startIpAddress with an inappropriate endIpAddress and create an allowed range that's greater than should be allowed.

For example, if the rules should be 23.0.0.0 through 23.0.0.31 and 23.0.0.64 through 23.0.0.127, those other policy definitions only check to see that the start IP is either 23.0.0.0 or 23.0.0.64 and that the end IP is either 23.0.0.31 or 23.0.0.127.  The problem with that is someone could deploy a rule with a start IP of 23.0.0.0 and an end IP of 23.0.0.127, thus allowing the disallowed IPs in the range from 23.0.0.32 through 23.0.0.63

&nbsp;  

## Azure Cosmos DB Account (untested)

This example policy definition for Cosmos DB works by:

1. Ensuring the target's resource group is not in the exemption list.
2. Ensuring the resource type is 'Microsoft.DocumentDb/databaseAccounts'.  Unlike some other examples, only the one resource type is needed because IP rules for this resource type are properties of the parent and not of a child resource.
3. Counting the number of IP rules that are not in the allow list.

If the count is greater than '0' and the other checks pass, the policy effect is triggered.

**IMPORTANT**: The following IPs, and probably others, are necessary in order to reach the Cosmos DB database from the Azure portal.  Allowing these IP addresses is the equivalent of checking the box in the portal labeled "Allow access from Azure portal".

```json
"52.244.48.71",
"52.176.6.30",
"52.169.50.45",
"52.187.184.26"
```

```json
{
  "mode": "All",
  "parameters": {
    "AllowedIPs": {
      "type": "Array",
      "metadata": {
        "displayName": "Allowed IP Rules",
        "description": "Array of IP addresses allowed within the firewall IP rules.  These can be single IPs and/or CIDR ranges (e.g. 23.0.0.53 and/or 42.55.66.0/24)."
      },
      "defaultValue": [
        "23.23.23.40/29",
        "23.23.23.48/29",
        "23.23.23.56/29",
        "23.23.23.64/29",
        "170.170.37.0/24",
        "170.170.36.20/30",
        "170.170.36.28/30"
      ]
    },
    "ResourceGroupIDExemptions": {
      "type": "Array",
      "metadata": {
        "displayName": "Resource Group ID Exemptions",
        "description": "Array of the Resource IDs of Resource Groups that are exempted from this policy, in the format '/subscriptions/{SubscriptionId}/resourceGroups/{ResourceGroupName}'."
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
          "count": {
            "field": "Microsoft.DocumentDB/databaseAccounts/ipRules[*]",
            "where": {
              "field": "Microsoft.DocumentDB/databaseAccounts/ipRules[*].ipAddressOrRange",
              "notIn": "[parameters('AllowedIPs')]"
            }
          },
          "greater": 0
        },
        {
          "value": "[resourceGroup().id]",
          "notIn": "[parameters('ResourceGroupIDExemptions')]"
        }
      ]
    },
    "then": {
      "effect": "audit"
    }
  }
}
```

&nbsp;  

## Azure Database for MySQL Flexible Servers (untested)

This example policy definition for an Azure Database for MySQL Flexible Servers works by:

1. Ensuring the target's resource group is not in the exemption list.
2. Ensuring the resource type is either 'Microsoft.DBForMySql/flexibleServers' or 'Microsoft.DBForMySql/flexibleServers/firewallRules'.  This is necessary to ensure the policy is applied whether a firewallRule child resource is deployed individually or nested within a vault parent resource's template.
3. Checking to see if the individual firewallRule resource is not any of the specified combinations of startIpAddress and endIpAddress.

If the firewall rule is not any of the specified combinations and the other checks pass, the policy effect is triggered.

Note:  If "Allow All Windows Azure IPs" option is allowed, you'll need to modify the definition to add a rule that allows 0.0.0.0 as both the start and end IPs.

```json
{
  "mode": "All",
  "parameters": {
    "ResourceGroupIDExemptions": {
      "type": "Array",
      "metadata": {
        "displayName": "Resource Group ID Exemptions",
        "description": "Array of the Resource IDs of Resource Groups that are exempted from this policy, in the format '/subscriptions/{SubscriptionId}/resourceGroups/{ResourceGroupName}'."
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
              "equals": "Microsoft.DBForMySql/flexibleServers"
            },
            {
              "field": "type",
              "equals": "Microsoft.DBForMySql/flexibleServers/firewallRules"
            }
          ]
        },
        {
          "value": "[resourceGroup().id]",
          "notIn": "[parameters('ResourceGroupIDExemptions')]"
        },
        {
          "not": {
            "anyOf": [
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBForMySql/flexibleServers/firewallRules/startIpAddress",
                    "equals": "23.23.23.40"
                  },
                  {
                    "field": "Microsoft.DBForMySql/flexibleServers/firewallRules/endIpAddress",
                    "equals": "23.23.23.47"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBForMySql/flexibleServers/firewallRules/startIpAddress",
                    "equals": "23.23.23.48"
                  },
                  {
                    "field": "Microsoft.DBForMySql/flexibleServers/firewallRules/endIpAddress",
                    "equals": "23.23.23.55"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBForMySql/flexibleServers/firewallRules/startIpAddress",
                    "equals": "23.23.23.56"
                  },
                  {
                    "field": "Microsoft.DBForMySql/flexibleServers/firewallRules/endIpAddress",
                    "equals": "23.23.23.63"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBForMySql/flexibleServers/firewallRules/startIpAddress",
                    "equals": "23.23.23.64"
                  },
                  {
                    "field": "Microsoft.DBForMySql/flexibleServers/firewallRules/endIpAddress",
                    "equals": "23.23.23.71"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBForMySql/flexibleServers/firewallRules/startIpAddress",
                    "equals": "170.170.37.0"
                  },
                  {
                    "field": "Microsoft.DBForMySql/flexibleServers/firewallRules/endIpAddress",
                    "equals": "170.170.37.255"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBForMySql/flexibleServers/firewallRules/startIpAddress",
                    "equals": "170.170.36.20"
                  },
                  {
                    "field": "Microsoft.DBForMySql/flexibleServers/firewallRules/endIpAddress",
                    "equals": "170.170.36.23"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBForMySql/flexibleServers/firewallRules/startIpAddress",
                    "equals": "170.170.36.28"
                  },
                  {
                    "field": "Microsoft.DBForMySql/flexibleServers/firewallRules/endIpAddress",
                    "equals": "170.170.36.31"
                  }
                ]
              }
            ]
          }
        }
      ]
    },
    "then": {
      "effect": "audit"
    }
  }
}
```

&nbsp;  

## Azure Database for MySQL Single Server (untested)

This example policy definition for an Azure Database for MySQL Single Server works by:

1. Ensuring the target's resource group is not in the exemption list.
2. Ensuring the resource type is either 'Microsoft.DBforMySQL/servers' or 'Microsoft.DBforMySQL/servers/firewallRules'.  This is necessary to ensure the policy is applied whether a firewallRule child resource is deployed individually or nested within a vault parent resource's template.
3. Checking to see if the individual firewallRule resource is not any of the specified combinations of startIpAddress and endIpAddress.

If the firewall rule is not any of the specified combinations and the other checks pass, the policy effect is triggered.

Note:  If "Allow All Windows Azure IPs" option is allowed, you'll need to modify the definition to add a rule that allows 0.0.0.0 as both the start and end IPs.

```json
{
  "mode": "All",
  "parameters": {
    "ResourceGroupIDExemptions": {
      "type": "Array",
      "metadata": {
        "displayName": "Resource Group ID Exemptions",
        "description": "Array of the Resource IDs of Resource Groups that are exempted from this policy, in the format '/subscriptions/{SubscriptionId}/resourceGroups/{ResourceGroupName}'."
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
              "equals": "Microsoft.DBforMySQL/servers"
            },
            {
              "field": "type",
              "equals": "Microsoft.DBforMySQL/servers/firewallRules"
            }
          ]
        },
        {
          "value": "[resourceGroup().id]",
          "notIn": "[parameters('ResourceGroupIDExemptions')]"
        },
        {
          "not": {
            "anyOf": [
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBforMySQL/servers/firewallRules/startIpAddress",
                    "equals": "23.23.23.40"
                  },
                  {
                    "field": "Microsoft.DBforMySQL/servers/firewallRules/endIpAddress",
                    "equals": "23.23.23.47"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBforMySQL/servers/firewallRules/startIpAddress",
                    "equals": "23.23.23.48"
                  },
                  {
                    "field": "Microsoft.DBforMySQL/servers/firewallRules/endIpAddress",
                    "equals": "23.23.23.55"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBforMySQL/servers/firewallRules/startIpAddress",
                    "equals": "23.23.23.56"
                  },
                  {
                    "field": "Microsoft.DBforMySQL/servers/firewallRules/endIpAddress",
                    "equals": "23.23.23.63"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBforMySQL/servers/firewallRules/startIpAddress",
                    "equals": "23.23.23.64"
                  },
                  {
                    "field": "Microsoft.DBforMySQL/servers/firewallRules/endIpAddress",
                    "equals": "23.23.23.71"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBforMySQL/servers/firewallRules/startIpAddress",
                    "equals": "170.170.37.0"
                  },
                  {
                    "field": "Microsoft.DBforMySQL/servers/firewallRules/endIpAddress",
                    "equals": "170.170.37.255"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBforMySQL/servers/firewallRules/startIpAddress",
                    "equals": "170.170.36.20"
                  },
                  {
                    "field": "Microsoft.DBforMySQL/servers/firewallRules/endIpAddress",
                    "equals": "170.170.36.23"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBforMySQL/servers/firewallRules/startIpAddress",
                    "equals": "170.170.36.28"
                  },
                  {
                    "field": "Microsoft.DBforMySQL/servers/firewallRules/endIpAddress",
                    "equals": "170.170.36.31"
                  }
                ]
              }
            ]
          }
        }
      ]
    },
    "then": {
      "effect": "audit"
    }
  }
}
```

&nbsp;  

## Azure Database for Postgre SQL Flexible Servers (untested)

This example policy definition for an Azure Database for Postgre SQL Flexible Servers works by:

1. Ensuring the target's resource group is not in the exemption list.
2. Ensuring the resource type is either 'Microsoft.DBForPostgreSql/flexibleServers' or 'Microsoft.DBForPostgreSql/flexibleServers/firewallRules'.  This is necessary to ensure the policy is applied whether a firewallRule child resource is deployed individually or nested within a vault parent resource's template.
3. Checking to see if the individual firewallRule resource is not any of the specified combinations of startIpAddress and endIpAddress.

If the firewall rule is not any of the specified combinations and the other checks pass, the policy effect is triggered.

Note:  If "Allow All Windows Azure IPs" option is allowed, you'll need to modify the definition to add a rule that allows 0.0.0.0 as both the start and end IPs.

```json
{
  "mode": "All",
  "parameters": {
    "ResourceGroupIDExemptions": {
      "type": "Array",
      "metadata": {
        "displayName": "Resource Group ID Exemptions",
        "description": "Array of the Resource IDs of Resource Groups that are exempted from this policy, in the format '/subscriptions/{SubscriptionId}/resourceGroups/{ResourceGroupName}'."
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
              "equals": "Microsoft.DBForPostgreSql/flexibleServers"
            },
            {
              "field": "type",
              "equals": "Microsoft.DBForPostgreSql/flexibleServers/firewallRules"
            }
          ]
        },
        {
          "value": "[resourceGroup().id]",
          "notIn": "[parameters('ResourceGroupIDExemptions')]"
        },
        {
          "not": {
            "anyOf": [
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBForPostgreSql/flexibleServers/firewallRules/startIpAddress",
                    "equals": "23.23.23.40"
                  },
                  {
                    "field": "Microsoft.DBForPostgreSql/flexibleServers/firewallRules/endIpAddress",
                    "equals": "23.23.23.47"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBForPostgreSql/flexibleServers/firewallRules/startIpAddress",
                    "equals": "23.23.23.48"
                  },
                  {
                    "field": "Microsoft.DBForPostgreSql/flexibleServers/firewallRules/endIpAddress",
                    "equals": "23.23.23.55"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBForPostgreSql/flexibleServers/firewallRules/startIpAddress",
                    "equals": "23.23.23.56"
                  },
                  {
                    "field": "Microsoft.DBForPostgreSql/flexibleServers/firewallRules/endIpAddress",
                    "equals": "23.23.23.63"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBForPostgreSql/flexibleServers/firewallRules/startIpAddress",
                    "equals": "23.23.23.64"
                  },
                  {
                    "field": "Microsoft.DBForPostgreSql/flexibleServers/firewallRules/endIpAddress",
                    "equals": "23.23.23.71"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBForPostgreSql/flexibleServers/firewallRules/startIpAddress",
                    "equals": "170.170.37.0"
                  },
                  {
                    "field": "Microsoft.DBForPostgreSql/flexibleServers/firewallRules/endIpAddress",
                    "equals": "170.170.37.255"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBForPostgreSql/flexibleServers/firewallRules/startIpAddress",
                    "equals": "170.170.36.20"
                  },
                  {
                    "field": "Microsoft.DBForPostgreSql/flexibleServers/firewallRules/endIpAddress",
                    "equals": "170.170.36.23"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBForPostgreSql/flexibleServers/firewallRules/startIpAddress",
                    "equals": "170.170.36.28"
                  },
                  {
                    "field": "Microsoft.DBForPostgreSql/flexibleServers/firewallRules/endIpAddress",
                    "equals": "170.170.36.31"
                  }
                ]
              }
            ]
          }
        }
      ]
    },
    "then": {
      "effect": "audit"
    }
  }
}
```

&nbsp;  

## Azure Database for Postgre SQL Single Server (untested)

This example policy definition for an Azure Database for Postgre SQL Flexible Servers works by:

1. Ensuring the target's resource group is not in the exemption list.
2. Ensuring the resource type is either 'Microsoft.DBforPostgreSQL/servers' or 'Microsoft.DBforPostgreSQL/servers/firewallRules'.  This is necessary to ensure the policy is applied whether a firewallRule child resource is deployed individually or nested within a vault parent resource's template.
3. Checking to see if the individual firewallRule resource is not any of the specified combinations of startIpAddress and endIpAddress.

If the firewall rule is not any of the specified combinations and the other checks pass, the policy effect is triggered.

Note:  If "Allow All Windows Azure IPs" option is allowed, you'll need to modify the definition to add a rule that allows 0.0.0.0 as both the start and end IPs.

```json
{
  "mode": "All",
  "parameters": {
    "ResourceGroupIDExemptions": {
      "type": "Array",
      "metadata": {
        "displayName": "Resource Group ID Exemptions",
        "description": "Array of the Resource IDs of Resource Groups that are exempted from this policy, in the format '/subscriptions/{SubscriptionId}/resourceGroups/{ResourceGroupName}'."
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
              "equals": "Microsoft.DBforPostgreSQL/servers"
            },
            {
              "field": "type",
              "equals": "Microsoft.DBforPostgreSQL/servers/firewallRules"
            }
          ]
        },
        {
          "value": "[resourceGroup().id]",
          "notIn": "[parameters('ResourceGroupIDExemptions')]"
        },
        {
          "not": {
            "anyOf": [
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBforPostgreSQL/servers/firewallRules/startIpAddress",
                    "equals": "23.23.23.40"
                  },
                  {
                    "field": "Microsoft.DBforPostgreSQL/servers/firewallRules/endIpAddress",
                    "equals": "23.23.23.47"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBforPostgreSQL/servers/firewallRules/startIpAddress",
                    "equals": "23.23.23.48"
                  },
                  {
                    "field": "Microsoft.DBforPostgreSQL/servers/firewallRules/endIpAddress",
                    "equals": "23.23.23.55"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBforPostgreSQL/servers/firewallRules/startIpAddress",
                    "equals": "23.23.23.56"
                  },
                  {
                    "field": "Microsoft.DBforPostgreSQL/servers/firewallRules/endIpAddress",
                    "equals": "23.23.23.63"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBforPostgreSQL/servers/firewallRules/startIpAddress",
                    "equals": "23.23.23.64"
                  },
                  {
                    "field": "Microsoft.DBforPostgreSQL/servers/firewallRules/endIpAddress",
                    "equals": "23.23.23.71"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBforPostgreSQL/servers/firewallRules/startIpAddress",
                    "equals": "170.170.37.0"
                  },
                  {
                    "field": "Microsoft.DBforPostgreSQL/servers/firewallRules/endIpAddress",
                    "equals": "170.170.37.255"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBforPostgreSQL/servers/firewallRules/startIpAddress",
                    "equals": "170.170.36.20"
                  },
                  {
                    "field": "Microsoft.DBforPostgreSQL/servers/firewallRules/endIpAddress",
                    "equals": "170.170.36.23"
                  }
                ]
              },
              {
                "allOf": [
                  {
                    "field": "Microsoft.DBforPostgreSQL/servers/firewallRules/startIpAddress",
                    "equals": "170.170.36.28"
                  },
                  {
                    "field": "Microsoft.DBforPostgreSQL/servers/firewallRules/endIpAddress",
                    "equals": "170.170.36.31"
                  }
                ]
              }
            ]
          }
        }
      ]
    },
    "then": {
      "effect": "audit"
    }
  }
}
```

&nbsp;  

## App Service (Web App) (untested)

This example policy definition for an Azure App Service works by:

1. Ensuring the target's resource group is not in the exemption list.
2. Ensuring the resource type is either 'Microsoft.Web/sites' or 'Microsoft.Web/sites/config'.  This is necessary to ensure the policy is applied whether a config child resource is deployed individually or nested within a site parent resource's template.
3. Counting the number of IP rules that are not in the allow list and are set to "Allow".

If the count is greater than '0' and the other checks pass, the policy effect is triggered.

Note:  An app service's SCM endpoint can either inherit the front end's IP restrictions by setting the property "scmIpSecurityRestrictionsUseMain" to "true" or else have its own set of IP rules in "/scmIpSecurityRestrictions[*].ipAddress" and ".action" set to "Allow".  This example policy definition does not address IP security restrictions for the SCM endpoint.

```json
{
  "mode": "All",
  "parameters": {
    "AllowedIPs": {
      "type": "Array",
      "metadata": {
        "displayName": "Key Vault Allowed IP Rules",
        "description": "Array of IP addresses allowed in firewall rules, in CIDR format (e.g. 42.0.0.0/24)."
      },
      "defaultValue": [
        "23.23.23.40/29",
        "23.23.23.48/29",
        "23.23.23.56/29",
        "23.23.23.64/29",
        "170.170.37.0/24",
        "170.170.36.20/30",
        "170.170.36.28/30"
      ]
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
              "equals": "Microsoft.Web/sites"
            },
            {
              "field": "type",
              "equals": "Microsoft.Web/sites/config"
            }
          ]
        },
        {
          "count": {
            "field": "Microsoft.Web/sites/config/ipSecurityRestrictions[*]",
            "where": {
              "allOf": [
                {
                  "field": "Microsoft.Web/sites/config/ipSecurityRestrictions[*].ipAddress",
                  "notIn": "[parameters('AllowedIPs')]"
                },
                {
                  "field": "Microsoft.Web/sites/config/ipSecurityRestrictions[*].action",
                  "equals": "Allow"
                }
              ]
            }
          },
          "greater": 0
        },
        {
          "value": "[resourceGroup().id]",
          "notIn": "[parameters('ResourceGroupIDExemptions')]"
        }
      ]
    },
    "then": {
      "effect": "audit"
    }
  }
}```

&nbsp;  

# Appendix

