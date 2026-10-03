## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **ProjectName** | Key | System.String | The name of the Azure DevOps project. This property is mandatory and serves as a key property for the resource. | |
| **GroupName** | Required | System.String | The name of the group to grant permissions to. This is a key property. Use the format [ProjectName]\GroupName or [TEAM FOUNDATION]\GroupName for organization-level groups. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **isInherited** | Write | System.Boolean | Whether permissions are inherited from parent objects. Defaults to $true. | |
| **Permissions** | Write | System.Collections.Hashtable[] | An array of hashtables mapping an action name (e.g. 'View analytics') to 'Allow' or 'Deny'. | |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

This resource manages permissions in the 'Analytics' security namespace, controlling
Power BI / OData access to a project's work-tracking analytics data. The namespace's ACL
token shape is '$/{projectId}'.

## Examples

### Example 1

This example shows how to deny analytics read access for a group in Azure DevOps.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoAnalyticsPermission 'AddAzDoAnalyticsPermission'
        {
            Ensure      = 'Present'
            ProjectName = 'MyProject'
            GroupName   = '[MyProject]\Contributors'
            isInherited = $false
            Permissions = @(
                @{ Permission = 'Read'; Access = 'Deny' }
            )
        }
    }
}
```

### Example 2

This example shows how to update analytics permissions for a group in Azure DevOps.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoAnalyticsPermission 'UpdateAzDoAnalyticsPermission'
        {
            Ensure      = 'Present'
            ProjectName = 'MyProject'
            GroupName   = '[MyProject]\Contributors'
            isInherited = $false
            Permissions = @(
                @{ Permission = 'Read'; Access = 'Allow' }
            )
        }
    }
}
```

### Example 3

This example shows how to remove explicit analytics permissions from a group, reverting
it to inherited permissions.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoAnalyticsPermission 'RemoveAzDoAnalyticsPermission'
        {
            Ensure      = 'Absent'
            ProjectName = 'MyProject'
            GroupName   = '[MyProject]\Contributors'
        }
    }
}
```


