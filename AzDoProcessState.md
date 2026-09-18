## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **StateName** | Key | System.String | The name of the state. | |
| **ProcessName** | Required | System.String | The name of the inherited process. | |
| **WorkItemTypeName** | Required | System.String | The display name of the work item type. | |
| **Color** | Write | System.String | The hex colour without a leading '#'. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **Order** | Write | System.Int32 | The position of the state within its category. | |
| **StateCategory** | Write | System.String | 'Proposed', 'InProgress', 'Resolved', 'Completed' or 'Removed'. | `Proposed`, `InProgress`, `Resolved`, `Completed`, `Removed` |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

Manages a custom workflow state on a work item type - its category, colour and order.

## Examples

### Example 1

This example adds a custom workflow state to a work item type.

The category is what matters: boards, cumulative flow diagrams and Analytics all reason
about categories rather than state names.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoProcessState 'Triaged'
        {
            Ensure           = 'Present'
            ProcessName      = 'Contoso Agile'
            WorkItemTypeName = 'Incident'
            StateName        = 'Triaged'
            StateCategory    = 'InProgress'
            Color            = '007ACC'
            Order            = 2
        }
    }
}
```


