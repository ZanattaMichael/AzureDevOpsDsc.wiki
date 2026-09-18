## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **ProjectName** | Key | System.String | The name of the Azure DevOps project. This property is mandatory and serves as a key property for the resource. | |
| **TaskGroupName** | Required | System.String | The name of the task group. This is a key property. | |
| **Category** | Write | System.String | The category of the task group (e.g., Build, Deploy, Test). | |
| **Description** | Write | System.String | An optional description for the task group. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **Inputs** | Write | System.Collections.Hashtable[] | | |
| **Tasks** | Write | System.Collections.Hashtable[] | | |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

This resource manages task groups in Azure DevOps, which are reusable collections of pipeline
tasks that can be shared across multiple pipelines. Task groups help enforce consistent build
and deployment processes.

## Examples

### Example 1

This example shows how to create a task group in an Azure DevOps project.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoTaskGroup 'AddAzDoTaskGroup'
        {
            Ensure        = 'Present'
            ProjectName   = 'MyProject'
            TaskGroupName = 'MyBuildTaskGroup'
            Description   = 'Reusable build steps for .NET projects'
            Category      = 'Build'
        }
    }
}
```

### Example 2

This example shows how to update a task group in an Azure DevOps project.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoTaskGroup 'UpdateAzDoTaskGroup'
        {
            Ensure        = 'Present'
            ProjectName   = 'MyProject'
            TaskGroupName = 'MyBuildTaskGroup'
            Description   = 'Reusable build steps for .NET and Node.js projects'
            Category      = 'Build'
        }
    }
}
```

### Example 3

This example shows how to remove a task group from an Azure DevOps project.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoTaskGroup 'RemoveAzDoTaskGroup'
        {
            Ensure        = 'Absent'
            ProjectName   = 'MyProject'
            TaskGroupName = 'MyBuildTaskGroup'
        }
    }
}
```


