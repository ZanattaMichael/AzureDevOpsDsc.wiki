## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **UserPrincipalName** | Key | System.String | The user's principal name (email / UPN). | |
| **AccountLicenseType** | Required | System.String | The account license type to assign. Valid values are 'stakeholder', 'express' (Basic), 'advanced' (Basic + Test Plans), 'professional', 'earlyAdopter' and 'none'. | `stakeholder`, `express`, `advanced`, `professional`, `earlyAdopter`, `none` |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

The AzDoUserEntitlement resource adds and removes users from an Azure DevOps organization and manages
their access level (account license type) via the Member Entitlement Management API. It inherits
Test()/Set() from the AzDevOpsDscResourceBase class.

## Examples

### Example 1

This example adds a user to the organization with a Basic access level.

Adding a user consumes a license. For licensing at scale, prefer AzDoGroupEntitlement,
which applies an access level to every member of a group.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoUserEntitlement 'JaneBasic'
        {
            Ensure             = 'Present'
            UserPrincipalName  = 'jane@contoso.com'
            AccountLicenseType = 'express'
        }
    }
}
```

### Example 2

This example removes a user from the organization, releasing their license.

A user also covered by a group licensing rule may retain access through that rule.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoUserEntitlement 'RemoveJane'
        {
            Ensure            = 'Absent'
            UserPrincipalName = 'jane@contoso.com'
        }
    }
}
```


