## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **StreamName** | Key | System.String | The name of the audit stream. This property is mandatory and serves as the key property for the resource. | |
| **ConsumerInputs** | Required | System.Collections.Hashtable | A hashtable of configuration inputs specific to the consumer type. | |
| **ConsumerType** | Required | System.String | The type of audit log consumer. Valid values are AzureMonitorLogs, Splunk, AzureEventGrid, and AzureEventHub. | `AzureMonitorLogs`, `Splunk`, `AzureEventGrid`, `AzureEventHub` |
| **Enabled** | Write | System.Boolean | Whether the audit stream is active. Defaults to $true. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

This resource manages audit streams that forward Azure DevOps audit events to external SIEM or
monitoring systems. Audit streams help organizations meet compliance and security monitoring
requirements.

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


