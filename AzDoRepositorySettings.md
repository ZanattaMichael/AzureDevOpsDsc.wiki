## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **ProjectName** | Key | System.String | The name of the Azure DevOps project. This property is mandatory and serves as a key property for the resource. It cannot be changed after creation. | |
| **RepositoryName** | Required | System.String | The name of the Git repository. This is a key property. It cannot be changed after creation. | |
| **AllowNoFastForward** | Write | System.Boolean | Whether regular (no-fast-forward) merges are allowed for pull requests. Defaults to $true. | |
| **AllowRebaseMerge** | Write | System.Boolean | Whether rebase merges are allowed for pull requests. Defaults to $true. | |
| **AllowSquashMerge** | Write | System.Boolean | Whether squash merges are allowed for pull requests. Defaults to $true. | |
| **DefaultBranch** | Write | System.String | The default branch name for the repository. Defaults to main. | |
| **DisableForking** | Write | System.Boolean | Whether forking the repository is disabled. Defaults to $false. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

This resource manages repository-level settings in Azure DevOps Git repositories, including
merge strategy restrictions and forking policies. These settings enforce consistent
contribution workflows across teams.

## Examples

### Example 1

This example shows how to configure repository settings in an Azure DevOps project.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoRepositorySettings 'AddAzDoRepositorySettings'
        {
            Ensure             = 'Present'
            ProjectName        = 'MyProject'
            RepositoryName     = 'MyRepository'
            DefaultBranch      = 'main'
            AllowSquashMerge   = $true
            AllowRebaseMerge   = $true
            AllowNoFastForward = $true
            DisableForking     = $false
        }
    }
}
```

### Example 2

This example shows how to update repository settings to restrict merge strategies.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoRepositorySettings 'UpdateAzDoRepositorySettings'
        {
            Ensure             = 'Present'
            ProjectName        = 'MyProject'
            RepositoryName     = 'MyRepository'
            DefaultBranch      = 'main'
            AllowSquashMerge   = $true
            AllowRebaseMerge   = $false
            AllowNoFastForward = $false
            DisableForking     = $true
        }
    }
}
```

### Example 3

This example shows how to reset repository settings to defaults in an Azure DevOps project.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoRepositorySettings 'RemoveAzDoRepositorySettings'
        {
            Ensure         = 'Absent'
            ProjectName    = 'MyProject'
            RepositoryName = 'MyRepository'
        }
    }
}
```


