## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **BehaviorName** | Key | System.String | The name or reference name of the behavior, for example 'Stories' or 'System.RequirementBacklogBehavior'. | |
| **ProcessName** | Required | System.String | The name of the inherited process. | |
| **WorkItemTypeName** | Required | System.String | The display name of the work item type. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **IsDefault** | Write | System.Boolean | Whether this work item type is the default for creating new items at that backlog level. | |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

Manages the behavior association that puts a work item type on a backlog.

## Examples

### Example 1

This example puts a custom work item type onto a backlog.

Without a behavior association a custom type exists but appears on no backlog and no
board, which is the usual reason a newly created type seems to do nothing.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoProcessWorkItemType 'Incident'
        {
            Ensure           = 'Present'
            ProcessName      = 'Contoso Agile'
            WorkItemTypeName = 'Incident'
            Color            = 'F6546A'
            Icon             = 'icon_flame'
        }

        AzDoProcessBehavior 'IncidentOnRequirements'
        {
            Ensure           = 'Present'
            ProcessName      = 'Contoso Agile'
            WorkItemTypeName = 'Incident'
            BehaviorName     = 'Stories'
            DependsOn        = '[AzDoProcessWorkItemType]Incident'
        }
    }
}
```


