## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **StreamName** | Key | System.String | | |
| **ConsumerInputs** | Required | System.Collections.Hashtable | | |
| **ConsumerType** | Required | System.String | | `AzureMonitorLogs`, `Splunk`, `AzureEventGrid`, `AzureEventHub` |
| **Enabled** | Write | System.Boolean | | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description



## Examples

### Example 1


```powershell
configuration Add_AzDoAuditStream
{
    Import-DscResource -ModuleName AzureDevOpsDscNative

    AzDoAuditStream 'AddAuditStream'
    {
        StreamName     = 'MySlackAuditStream'
        ConsumerType   = 'Slack'
        ConsumerInputs = @{
            webhookUrl = 'https://hooks.slack.com/services/T000/B000/XXXX'
            channelId  = '#audit'
        }
        Enabled        = $true
        Ensure         = 'Present'
    }
}
```

### Example 2


```powershell
configuration Update_AzDoAuditStream
{
    Import-DscResource -ModuleName AzureDevOpsDscNative

    AzDoAuditStream 'UpdateAuditStream'
    {
        StreamName     = 'MySlackAuditStream'
        ConsumerType   = 'Slack'
        ConsumerInputs = @{
            webhookUrl = 'https://hooks.slack.com/services/T000/B000/YYYY'
            channelId  = '#audit-updated'
        }
        Enabled        = $true
        Ensure         = 'Present'
    }
}
```

### Example 3


```powershell
configuration Remove_AzDoAuditStream
{
    Import-DscResource -ModuleName AzureDevOpsDscNative

    AzDoAuditStream 'RemoveAuditStream'
    {
        StreamName     = 'MySlackAuditStream'
        ConsumerType   = 'Slack'
        ConsumerInputs = @{
            webhookUrl = 'https://hooks.slack.com/services/T000/B000/XXXX'
        }
        Ensure         = 'Absent'
    }
}
```


