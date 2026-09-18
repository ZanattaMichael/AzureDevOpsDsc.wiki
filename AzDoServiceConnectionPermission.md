## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **ProjectName** | Key | System.String | The name of the Azure DevOps project. This property is mandatory and serves as a key property for the resource. | |
| **ConnectionName** | Required | System.String | The name of the service connection. This is a key property. | |
| **GroupName** | Required | System.String | The name of the group to grant permissions to. This is a key property. Use the format [ProjectName]\GroupName. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **isInherited** | Write | System.Boolean | Whether permissions are inherited. Defaults to $true. | |
| **Permissions** | Write | System.Collections.Hashtable[] | | |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

This resource manages security permissions on Azure DevOps service connections, controlling
which groups or users can use or manage specific service connections in pipelines.

## Examples

### Example 1

This example shows how to grant permissions on a service connection in an Azure DevOps project.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoServiceConnectionPermission 'AddAzDoServiceConnectionPermission'
        {
            Ensure         = 'Present'
            ProjectName    = 'MyProject'
            ConnectionName = 'MyAzureServiceConnection'
            GroupName      = '[MyProject]\Contributors'
            isInherited    = $true
            Permissions    = @(
                @{ Permission = 'Use'; Access = 'Allow' }
            )
        }
    }
}
```

### Example 2

This example shows how to update permissions on a service connection in an Azure DevOps project.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoServiceConnectionPermission 'UpdateAzDoServiceConnectionPermission'
        {
            Ensure         = 'Present'
            ProjectName    = 'MyProject'
            ConnectionName = 'MyAzureServiceConnection'
            GroupName      = '[MyProject]\Contributors'
            isInherited    = $false
            Permissions    = @(
                @{ Permission = 'Use'; Access = 'Allow' }
                @{ Permission = 'Administer'; Access = 'Deny' }
            )
        }
    }
}
```

### Example 3

This example shows how to remove permissions on a service connection in an Azure DevOps project.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoServiceConnectionPermission 'RemoveAzDoServiceConnectionPermission'
        {
            Ensure         = 'Absent'
            ProjectName    = 'MyProject'
            ConnectionName = 'MyAzureServiceConnection'
            GroupName      = '[MyProject]\Contributors'
        }
    }
}
```


