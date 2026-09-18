## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Path** | Key | System.String | The full path of the folder, for example '\Platform\Release'. | |
| **ProjectName** | Required | System.String | The name of the Azure DevOps project. | |
| **AllowRecursiveDelete** | Write | System.Boolean | Deleting a pipeline folder deletes every pipeline definition beneath it. Removal of a folder that still has contents is refused unless this is set to $true. | |
| **Description** | Write | System.String | An optional description shown in the Azure DevOps UI. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

Manages a folder in a project's pipeline tree. Pipeline folders are configuration in their own
right: they carry ACLs that the definitions beneath them inherit, which is how pipeline
security is normally administered.

## Examples

### Example 1

This example creates a pipeline folder.

Pipeline folder paths are backslash-delimited, unlike work item query paths.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoPipelineFolder 'AddPlatformFolder'
        {
            Ensure      = 'Present'
            ProjectName = 'MyProject'
            Path        = '\Platform'
            Description = 'Platform team pipelines'
        }
    }
}
```

### Example 2

This example removes a pipeline folder and every pipeline beneath it.

Deleting a pipeline folder deletes its pipeline definitions, so the resource refuses
unless AllowRecursiveDelete is set.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoPipelineFolder 'RemovePlatformFolder'
        {
            Ensure               = 'Absent'
            ProjectName          = 'MyProject'
            Path                 = '\Platform'
            AllowRecursiveDelete = $true
        }
    }
}
```


