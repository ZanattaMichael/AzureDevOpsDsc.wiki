## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **WorkItemTypeName** | Key | System.String | The display name of the work item type, for example 'Incident'. | |
| **ProcessName** | Required | System.String | The name of the inherited process. | |
| **AllowDestructiveRemove** | Write | System.Boolean | Required for Ensure = 'Absent'. Removing a custom work item type deletes every work item of that type. | |
| **Color** | Write | System.String | The hex colour without a leading '#', for example 'F6546A'. | |
| **Description** | Write | System.String | A description for the work item type. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **Icon** | Write | System.String | The icon name, for example 'icon_book' or 'icon_flame'. | |
| **IsDisabled** | Write | System.Boolean | Whether the work item type is disabled - hidden from pickers without being deleted. Disabling is the reversible alternative to removal. | |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

Manages a work item type on an inherited process - either a custom type added to the process,
or the customizable properties (description, colour, icon, disabled state) of a type inherited
from the parent process.

## Examples

### Example 1

This example adds a custom work item type to an inherited process.

Only inherited processes can be customized - the system processes (Agile, Scrum, Basic,
CMMI) are read-only, so an inherited process is created first.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoProcess 'ContosoAgile'
        {
            Ensure            = 'Present'
            ProcessName       = 'Contoso Agile'
            ParentProcessName = 'Agile'
            Description       = 'Contoso customizations on top of Agile'
        }

        AzDoProcessWorkItemType 'Incident'
        {
            Ensure           = 'Present'
            ProcessName      = 'Contoso Agile'
            WorkItemTypeName = 'Incident'
            Description      = 'A production incident'
            Color            = 'F6546A'
            Icon             = 'icon_flame'
            DependsOn        = '[AzDoProcess]ContosoAgile'
        }
    }
}
```

### Example 2

This example hides an inherited work item type without deleting it.

Disabling is the reversible alternative to removal: the type stops appearing in pickers
but existing work items and their history are untouched.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoProcessWorkItemType 'DisableImpediment'
        {
            Ensure           = 'Present'
            ProcessName      = 'Contoso Agile'
            WorkItemTypeName = 'Impediment'
            IsDisabled       = $true
        }
    }
}
```

### Example 3

This example removes a custom work item type.

This deletes every work item of that type in every project using the process, which is why
AllowDestructiveRemove is required. Prefer IsDisabled unless the type really must go.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoProcessWorkItemType 'RemoveIncident'
        {
            Ensure                 = 'Absent'
            ProcessName            = 'Contoso Agile'
            WorkItemTypeName       = 'Incident'
            AllowDestructiveRemove = $true
        }
    }
}
```


