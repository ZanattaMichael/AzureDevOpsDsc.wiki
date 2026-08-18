## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **ProjectName** | Key | System.String | | |
| **WorkItemTrackingTagList** | Required | System.String[] | | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description



## Examples

### Example 1

This example shows how to add Tags

```powershell
Configuration Example
{

    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    Node localhost {
        AzDoWIPTags 'AddProjectWIPTags' {
            Ensure             = 'Present'
            ProjectName        = 'SampleProject'
            WorkItemTrackingTagList = @('Blocked', 'Need More Info', 'Ready for Dev', 'Ready for QA', 'Ready for Prod')
        }
    }
}
```

### Example 2

This example shows how to remove Tags

```powershell
Configuration Example
{

    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    Node localhost {
        AzDoWIPTags 'AddProjectWIPTags' {
            Ensure             = 'Absent'
            ProjectName        = 'SampleProject'
            WorkItemTrackingTagList = @('Blocked', 'Need More Info', 'Ready for Dev', 'Ready for QA', 'Ready for Prod')
        }
    }
}
```

### Example 3

This example shows how to update Tags

```powershell
Configuration Example
{

    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    Node localhost {
        AzDoWIPTags 'AddProjectWIPTags' {
            ProjectName        = 'SampleProject'
            WorkItemTrackingTagList = @('Blocked', 'Need More Info', 'Ready for Review')
        }
    }
}
```


