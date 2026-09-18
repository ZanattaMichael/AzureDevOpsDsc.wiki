## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **ProjectName** | Key | System.String | The name of the Azure DevOps project. This property is mandatory and serves as a key property for the resource. | |
| **TeamName** | Required | System.String | The name of the team. This is a key property. | |
| **Description** | Write | System.String | An optional description for the team. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

This resource manages teams within Azure DevOps projects. Teams group users together and can be
assigned area paths and iterations for work item organization. Team members can be managed
separately using the AzDoTeamMember resource.

## Examples

### Example 1

This example shows how to create a team in an Azure DevOps project.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoTeam 'AddAzDoTeam'
        {
            Ensure      = 'Present'
            ProjectName = 'MyProject'
            TeamName    = 'Frontend Team'
            Description = 'Team responsible for frontend development'
        }
    }
}
```

### Example 2

This example shows how to update a team in an Azure DevOps project.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoTeam 'UpdateAzDoTeam'
        {
            Ensure      = 'Present'
            ProjectName = 'MyProject'
            TeamName    = 'Frontend Team'
            Description = 'Team responsible for frontend and UX development'
        }
    }
}
```

### Example 3

This example shows how to remove a team from an Azure DevOps project.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoTeam 'RemoveAzDoTeam'
        {
            Ensure      = 'Absent'
            ProjectName = 'MyProject'
            TeamName    = 'Frontend Team'
        }
    }
}
```


