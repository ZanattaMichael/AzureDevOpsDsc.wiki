## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **ProjectName** | Key | System.String | The name of the Azure DevOps project. This property is mandatory and serves as a key property for the resource. | |
| **PoolName** | Required | System.String | The name of the agent pool that backs this queue. This is a mandatory property. | |
| **QueueName** | Required | System.String | The name of the agent queue within the project. This is a key property. | |
| **AuthorizeAllPipelines** | Write | System.Boolean | Whether every pipeline in the project is granted access to the queue without an explicit authorization prompt. Defaults to $false. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

This resource manages agent queues within Azure DevOps projects. An agent queue is the project-
level reference to an organization-level agent pool, allowing pipelines in the project to use
that pool.

## Examples

### Example 1


```powershell
Configuration Example {
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'
    node localhost {
        AzDoAgentQueue 'AddAgentQueue' { Ensure='Present'; ProjectName='MyProject'; QueueName='MyQueue'; PoolName='MyAgentPool' }
    }
}
```

### Example 2


```powershell
Configuration Example {
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'
    node localhost {
        AzDoAgentQueue 'UpdateAgentQueue' { Ensure='Present'; ProjectName='MyProject'; QueueName='MyQueue'; PoolName='MyAgentPool'; AuthorizeAllPipelines=$true }
    }
}
```

### Example 3


```powershell
Configuration Example {
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'
    node localhost {
        AzDoAgentQueue 'RemoveAgentQueue' { Ensure='Absent'; ProjectName='MyProject'; QueueName='MyQueue'; PoolName='MyAgentPool' }
    }
}
```


