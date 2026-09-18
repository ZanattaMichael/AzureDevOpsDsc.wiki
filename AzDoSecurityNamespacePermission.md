## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **SecurityNamespace** | Key | System.String | The name of the Azure DevOps security namespace (e.g., Build, Git Repositories, Project). This property is mandatory and serves as a key property for the resource. | |
| **GroupName** | Required | System.String | The name of the group to grant permissions to. This is a key property. Use the format [ProjectName]\GroupName. | |
| **Token** | Required | System.String | The security token identifying the specific object within the namespace. This is a key property. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **isInherited** | Write | System.Boolean | Whether permissions are inherited. Defaults to $true. | |
| **Permissions** | Write | System.Collections.Hashtable[] | | |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

This resource provides low-level access to Azure DevOps security namespaces, allowing fine-
grained permission control over any object in the system. It is the escape hatch for namespaces
with no dedicated resource. ### Prefer a dedicated resource where one exists This resource
takes a caller-supplied Token string, and constructing that token correctly is the hard and
error-prone part — the shape differs per namespace, and a wrong token silently targets nothing.
The dedicated resources build it for you from readable names: | Namespace | Dedicated resource
| |---|---| | Git Repositories | [AzDoGitPermission](AzDoGitPermission.md) | | CSS |
[AzDoAreaPermission](AzDoAreaPermission.md) | | Iteration |
[AzDoIterationPermission](AzDoIterationPermission.md) | | Project |
[AzDoProjectPermission](AzDoProjectPermission.md) | | Process |
[AzDoProcessPermission](AzDoProcessPermission.md) | | Build |
[AzDoPipelinePermission](AzDoPipelinePermission.md),
[AzDoPipelineFolderPermission](AzDoPipelineFolderPermission.md) | | Library |
[AzDoVariableGroupPermission](AzDoVariableGroupPermission.md),
[AzDoSecureFilePermission](AzDoSecureFilePermission.md) | | ServiceEndpoints |
[AzDoServiceConnectionPermission](AzDoServiceConnectionPermission.md) | | AgentPool,
DistributedTask | [AzDoAgentPoolPermission](AzDoAgentPoolPermission.md),
[AzDoEnvironmentPermission](AzDoEnvironmentPermission.md) | | WorkItemQueryFolders |
[AzDoQueryPermission](AzDoQueryPermission.md) | Use this resource for anything not in that
list. ### Permission names come from the namespace Do not assume a fixed set of action names.
Read them from _apis/securitynamespaces/{namespaceId} — they differ per namespace and have
changed between API versions.

## Examples

### Example 1

This example shows how to grant permissions within a security namespace in Azure DevOps.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoSecurityNamespacePermission 'AddAzDoSecurityNamespacePermission'
        {
            Ensure            = 'Present'
            SecurityNamespace = 'Build'
            Token             = 'repoV2/00000000-0000-0000-0000-000000000001'
            GroupName         = '[MyProject]\Contributors'
            isInherited       = $true
            Permissions       = @(
                @{ Permission = 'ViewBuilds'; Access = 'Allow' }
                @{ Permission = 'QueueBuilds'; Access = 'Allow' }
            )
        }
    }
}
```

### Example 2

This example shows how to update permissions within a security namespace in Azure DevOps.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoSecurityNamespacePermission 'UpdateAzDoSecurityNamespacePermission'
        {
            Ensure            = 'Present'
            SecurityNamespace = 'Build'
            Token             = 'repoV2/00000000-0000-0000-0000-000000000001'
            GroupName         = '[MyProject]\Contributors'
            isInherited       = $false
            Permissions       = @(
                @{ Permission = 'ViewBuilds'; Access = 'Allow' }
                @{ Permission = 'QueueBuilds'; Access = 'Allow' }
                @{ Permission = 'DeleteBuilds'; Access = 'Deny' }
            )
        }
    }
}
```

### Example 3

This example shows how to remove permissions within a security namespace in Azure DevOps.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoSecurityNamespacePermission 'RemoveAzDoSecurityNamespacePermission'
        {
            Ensure            = 'Absent'
            SecurityNamespace = 'Build'
            Token             = 'repoV2/00000000-0000-0000-0000-000000000001'
            GroupName         = '[MyProject]\Contributors'
        }
    }
}
```


