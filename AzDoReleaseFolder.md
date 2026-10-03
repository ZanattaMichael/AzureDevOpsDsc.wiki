## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Path** | Key | System.String | The full path of the folder, for example '\Platform\Release'. | |
| **ProjectName** | Required | System.String | The name of the Azure DevOps project. | |
| **AllowRecursiveDelete** | Write | System.Boolean | Deleting a release folder deletes every release definition beneath it. Removal of a folder that still has contents is refused unless this is set to $true. | |
| **Description** | Write | System.String | An optional description shown in the Azure DevOps UI. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

Manages a folder in a project's classic Release (Release Management) folder tree. Release
folders carry ACLs that the release definitions beneath them inherit, which is how release
security is normally administered - see AzDoReleaseFolderPermission.

## Examples

### Example 1

This example creates a classic Release Management folder.

Release folder paths are backslash-delimited, the same convention used by pipeline
folders, but the folder lives on the vsrm.dev.azure.com host.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoReleaseFolder 'AddPlatformReleaseFolder'
        {
            Ensure      = 'Present'
            ProjectName = 'MyProject'
            Path        = '\Platform'
            Description = 'Platform team releases'
        }
    }
}
```

### Example 2

This example removes a classic Release Management folder.

Removal is refused unless AllowRecursiveDelete is set, because deleting a folder
deletes every sub-folder and release definition beneath it.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoReleaseFolder 'RemovePlatformReleaseFolder'
        {
            Ensure               = 'Absent'
            ProjectName          = 'MyProject'
            Path                 = '\Platform'
            AllowRecursiveDelete = $true
        }
    }
}
```


