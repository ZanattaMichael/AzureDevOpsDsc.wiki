## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **ProjectName** | Key | System.String | The name of the Azure DevOps project. This property is mandatory and serves as a key property for the resource. | |
| **VariableGroupName** | Required | System.String | The name of the variable group. This is a key property. | |
| **AllowAccess** | Write | System.Boolean | Whether all pipelines can access this variable group. Defaults to $false. | |
| **Description** | Write | System.String | An optional description for the variable group. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **VariableGroupType** | Write | System.String | The type of variable group. Valid values are Vsts (standard) and AzureKeyVault. Defaults to Vsts. | `Vsts`, `AzureKeyVault` |
| **Variables** | Write | System.Collections.Hashtable | A hashtable of key-value pairs representing the variables. | |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

This resource manages variable groups in Azure DevOps, allowing shared variables and secrets to
be used across multiple pipelines within a project.

## Examples

### Example 1

This example shows how to create a variable group in an Azure DevOps project.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoVariableGroup 'AddAzDoVariableGroup'
        {
            Ensure            = 'Present'
            ProjectName       = 'MyProject'
            VariableGroupName = 'MyVariableGroup'
            Description       = 'Shared pipeline variables'
            VariableGroupType = 'Vsts'
            AllowAccess       = $true
            Variables         = @{
                APP_ENV        = 'production'
                APP_LOG_LEVEL  = 'warn'
            }
        }
    }
}
```

### Example 2

This example shows how to update a variable group in an Azure DevOps project.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoVariableGroup 'UpdateAzDoVariableGroup'
        {
            Ensure            = 'Present'
            ProjectName       = 'MyProject'
            VariableGroupName = 'MyVariableGroup'
            Description       = 'Shared pipeline variables - updated'
            VariableGroupType = 'Vsts'
            AllowAccess       = $true
            Variables         = @{
                APP_ENV        = 'production'
                APP_LOG_LEVEL  = 'info'
                APP_VERSION    = '2.0.0'
            }
        }
    }
}
```

### Example 3

This example shows how to remove a variable group from an Azure DevOps project.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoVariableGroup 'RemoveAzDoVariableGroup'
        {
            Ensure            = 'Absent'
            ProjectName       = 'MyProject'
            VariableGroupName = 'MyVariableGroup'
        }
    }
}
```


