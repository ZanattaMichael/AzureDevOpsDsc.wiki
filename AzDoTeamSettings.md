## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **ProjectName** | Key | System.String | The name of the Azure DevOps project. This property is mandatory and serves as the key property for the resource. | |
| **TeamName** | Required | System.String | The name of the team whose settings are managed. This property is mandatory. | |
| **AreaPaths** | Write | System.String[] | | |
| **BacklogIterationPath** | Write | System.String | The backlog iteration path for the team. | |
| **BacklogVisibilities** | Write | System.Collections.Hashtable | Which backlog levels the team's backlogs and boards show, as a hashtable of backlog category reference name to boolean, e.g. @{ 'Microsoft.EpicCategory' = $true; 'Microsoft.FeatureCategory' = $false }. Only the categories present in this hashtable are compared and applied; any category the configuration does not mention is left at whatever the team currently has. | |
| **BugsBehavior** | Write | System.String | How bugs are shown on backlogs and boards. Valid values are asRequirements, asTasks and off. | ``, `asRequirements`, `asTasks`, `off` |
| **DefaultAreaPath** | Write | System.String | The default area path for the team. | |
| **DefaultIterationPath** | Write | System.String | The default iteration path for new work items. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **IterationPaths** | Write | System.String[] | | |
| **WorkingDays** | Write | System.String[] | | |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

Allows the iteration paths (default iteration, backlog iteration and the iterations assigned to
the team) and the area paths (default area path and the team's area paths) to be declared as
part of how a team is configured.

## Examples

### Example 1

This example shows how to configure the iteration and area paths for an Azure DevOps team.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoTeamSettings 'ConfigureFrontendTeam'
        {
            Ensure               = 'Present'
            ProjectName          = 'MyProject'
            TeamName             = 'Frontend Team'

            # Iteration configuration
            BacklogIterationPath = 'MyProject'
            DefaultIterationPath = 'MyProject\Sprint 1'
            IterationPaths       = @('MyProject\Sprint 1', 'MyProject\Sprint 2')

            # Area-path configuration
            DefaultAreaPath      = 'MyProject\Frontend'
            AreaPaths            = @('MyProject\Frontend', 'MyProject\Frontend\Web')

            # General team settings
            WorkingDays          = @('monday', 'tuesday', 'wednesday', 'thursday', 'friday')
            BugsBehavior         = 'asRequirements'
        }
    }
}
```


