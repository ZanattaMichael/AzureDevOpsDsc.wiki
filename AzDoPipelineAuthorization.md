## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **ProjectName** | Key | System.String | The name of the Azure DevOps project. This is the key property. | |
| **ResourceType** | Required | System.String | The type of protected resource. One of: endpoint (service connection), queue (agent queue), variablegroup, securefile, environment, repository. | `endpoint`, `queue`, `variablegroup`, `securefile`, `environment`, `repository` |
| **TargetResourceName** | Required | System.String | The name of the protected resource, resolved via the matching Live* cache for ResourceType (falling back to a live API lookup on a cache miss). For 'repository' the underlying API id is composed as "{projectId}.{repositoryId}" - the pipelinePermissions API's own convention. | |
| **AllPipelines** | Write | System.Boolean | Whether all pipelines in the project are authorized to use the resource (maps to allPipelines.authorized on the API). Defaults to $false - "open access off". | |
| **AuthorizedPipelines** | Write | System.String[] | Pipeline paths authorized to use the resource, e.g. '\Platform\deploy-infra'. A root pipeline may be given as just its name. Unresolvable paths are reported as drift/an error rather than silently skipped. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **ExclusiveList** | Write | System.Boolean | When $true, a pipeline currently authorized on the resource but absent from AuthorizedPipelines is revoked. When $false (the default), AuthorizedPipelines is additive only - other pipelines already authorized in the portal are left alone. | |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

Controls which pipeline definitions are allowed to use a protected resource - a service
connection, agent queue, variable group, secure file, environment or repository - through the
pipelinePermissions REST API (the "Pipeline permissions" tab shown against the resource in the
Azure DevOps portal). This is distinct from the resource's security-namespace ACLs (see
AzDoServiceConnectionPermission, AzDoVariableGroupPermission, AzDoEnvironmentPermission, etc.),
which control who may *administer* the resource, not which pipelines may *use* it, and it is
also distinct from AzDoCheckConfiguration, which gates a pipeline run with an approval or other
check rather than deciding whether the pipeline may reach the resource at all.

AzDoPipelineSettings.DisableClassicPipelineCreation and the per-resource AllowAllPipelines /
AuthorizeAllPipelines / AllowAccess flags on AzDoServiceConnection, AzDoVariableGroup and
similar resources overlap in intent with AllPipelines below - they are older, narrower controls
that this module keeps for backward compatibility. AzDoPipelineAuthorization is the modern,
authoritative control because it reads and writes the real pipelinePermissions API; a
configuration should manage a given resource's open-access setting through one owner, not both.

## Examples

### Example 1

This example shows how to manage the pipelines authorized to use a variable group.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoPipelineAuthorization 'AddAzDoPipelineAuthorization'
        {
            Ensure              = 'Present'
            ProjectName         = 'MyProject'
            ResourceType        = 'variablegroup'
            TargetResourceName  = 'Release Secrets'
            AuthorizedPipelines = @('Deploy-Production')
            AllPipelines        = $false
            ExclusiveList       = $true
        }
    }
}
```

### Example 2

This example shows how to remove the pipeline authorizations this resource manages on a variable group.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoPipelineAuthorization 'RemoveAzDoPipelineAuthorization'
        {
            Ensure             = 'Absent'
            ProjectName        = 'MyProject'
            ResourceType       = 'variablegroup'
            TargetResourceName = 'Release Secrets'
        }
    }
}
```


