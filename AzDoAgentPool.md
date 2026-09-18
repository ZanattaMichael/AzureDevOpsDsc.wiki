## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **PoolName** | Key | System.String | The name of the agent pool. This property is mandatory and serves as the key property for the resource. | |
| **AutoProvision** | Write | System.Boolean | Whether to automatically provision the agent pool to new projects. Defaults to $false. | |
| **AutoUpdate** | Write | System.Boolean | Whether to automatically update agents in the pool. Defaults to $true. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **IsHosted** | Write | System.Boolean | Whether the pool is a Microsoft-hosted pool. Microsoft-hosted pools cannot be created or removed through this resource, so this is only meaningful when reading existing pools. Defaults to $false. | |
| **PoolType** | Write | System.String | The type of agent pool. Valid values are automation and deployment. Defaults to automation. | `automation`, `deployment` |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

This resource manages Azure DevOps agent pools at the organization level. Agent pools provide
the infrastructure for running pipeline jobs. Pools can be shared across multiple projects.

## Examples

### Example 1


```powershell
Configuration Example {
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'
    node localhost {
        AzDoAgentPool 'AddAgentPool' { Ensure='Present'; PoolName='MyAgentPool'; PoolType='automation'; AutoProvision=$false; AutoUpdate=$true }
    }
}
```

### Example 2


```powershell
Configuration Example {
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'
    node localhost {
        AzDoAgentPool 'UpdateAgentPool' { Ensure='Present'; PoolName='MyAgentPool'; PoolType='automation'; AutoProvision=$true; AutoUpdate=$true }
    }
}
```

### Example 3


```powershell
Configuration Example {
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'
    node localhost {
        AzDoAgentPool 'RemoveAgentPool' { Ensure='Absent'; PoolName='MyAgentPool' }
    }
}
```


