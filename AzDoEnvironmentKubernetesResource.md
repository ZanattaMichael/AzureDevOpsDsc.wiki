## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **ProjectName** | Key | System.String | The name of the Azure DevOps project. This property is mandatory and serves as the key property for the resource. | |
| **EnvironmentName** | Required | System.String | The name of the pipeline environment (`AzDoPipelineEnvironment`) the resource belongs to. | |
| **KubernetesResourceName** | Required | System.String | The name of the Kubernetes resource within the environment. | |
| **Namespace** | Required | System.String | The Kubernetes namespace the resource addresses. | |
| **ServiceConnectionName** | Required | System.String | The name of the Kubernetes (or Azure RM) service connection used to reach the cluster. Resolved to `serviceEndpointId` before the API call is made. | |
| **ClusterName** | Write | System.String | An optional display name for the cluster. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **Tags** | Write | System.String[] | Tags applied to the resource. Compared case-insensitively as a set. | |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

Manages a Kubernetes namespace resource registered against a pipeline environment
(`AzDoPipelineEnvironment`). Unlike VM and deployment-group targets, a Kubernetes resource is
fully creatable through the REST API - it addresses a namespace via a service connection
rather than requiring an agent to register itself.

## Examples

### Example 1

This example shows how to create a Kubernetes resource in a pipeline environment.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoEnvironmentKubernetesResource 'AddAzDoEnvironmentKubernetesResource'
        {
            Ensure                 = 'Present'
            ProjectName            = 'MyProject'
            EnvironmentName        = 'Production'
            KubernetesResourceName = 'prod-namespace'
            Namespace              = 'prod'
            ServiceConnectionName  = 'prod-k8s-connection'
            Tags                   = @('prod', 'primary')
        }
    }
}
```

### Example 2

This example shows how to remove a Kubernetes resource in a pipeline environment.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoEnvironmentKubernetesResource 'RemoveAzDoEnvironmentKubernetesResource'
        {
            Ensure                 = 'Absent'
            ProjectName            = 'MyProject'
            EnvironmentName        = 'Production'
            KubernetesResourceName = 'prod-namespace'
            Namespace              = 'prod'
            ServiceConnectionName  = 'prod-k8s-connection'
        }
    }
}
```


