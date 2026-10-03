## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **ProjectName** | Key | System.String | The name of the Azure DevOps project. This property is mandatory and serves as a key property for the resource. | |
| **GroupName** | Required | System.String | The name of the group to grant permissions to. This is a key property. Use the format [ProjectName]\GroupName or [TEAM FOUNDATION]\GroupName for organization-level groups. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **isInherited** | Write | System.Boolean | Whether permissions are inherited from parent objects. Defaults to $true. | |
| **Permissions** | Write | System.Collections.Hashtable[] | An array of hashtables mapping an action name (e.g. 'View') to 'Allow' or 'Deny'. | |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

This resource manages permissions in the 'AnalyticsViews' security namespace, controlling
access to a project's shared Analytics views. The namespace's ACL token shape is
'$/Shared/{projectId}'.

## Examples

### Example 1

This example shows how to deny read access to a shared Analytics view for a group in Azure DevOps.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoAnalyticsViewsPermission 'AddAzDoAnalyticsViewsPermission'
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

This example shows how to grant write access on a shared Analytics view for a group in Azure DevOps.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoAnalyticsViewsPermission 'UpdateAzDoAnalyticsViewsPermission'
        {
            Ensure      = 'Present'
            ProjectName = 'MyProject'
            GroupName   = '[MyProject]\Contributors'
            isInherited = $false
            Permissions = @(
                @{ Permission = 'Write'; Access = 'Allow' }
            )
        }
    }
}
```

### Example 3

This example shows how to remove explicit AnalyticsViews permissions from a group, reverting
it to inherited permissions.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoAnalyticsViewsPermission 'RemoveAzDoAnalyticsViewsPermission'
        {
            Ensure      = 'Absent'
            ProjectName = 'MyProject'
            GroupName   = '[MyProject]\Contributors'
        }
    }
}
```


