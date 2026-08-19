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


