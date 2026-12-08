## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **ProjectName** | Key | System.String | The name of the Azure DevOps project. This property is mandatory and serves as the key property for the resource. | |
| **DeploymentGroupName** | Required | System.String | The name of the deployment group (`AzDoDeploymentGroup`) the target belongs to. | |
| **MachineName** | Required | System.String | The name of the machine as registered by the agent. This is how the already-installed target is located; it is never used to install or register a new one. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **Tags** | Write | System.String[] | Tags applied to the target. Compared case-insensitively as a set, and only enforced when this property is specified in the configuration. | |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

Manages the tags of a target machine registered against a deployment group
(`AzDoDeploymentGroup`). A target can only come into existence by an agent installing itself
into the deployment group (`config.cmd`/`config.sh --deploymentgroup` run on the target
machine) - there is no REST call that registers one, and this resource deliberately does not
add one. DSC owns tags and removal of an already-registered target, never its registration.

## Examples

### Example 1

This example shows how to manage the tags of a deployment group target. The machine has
to be registered by installing the agent on it first: DSC manages its tags and removal,
never its registration.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoDeploymentGroupTarget 'AddAzDoDeploymentGroupTarget'
        {
            Ensure              = 'Present'
            ProjectName         = 'MyProject'
            DeploymentGroupName = 'ProductionServers'
            MachineName         = 'prod-vm-01'
            Tags                = @('web', 'prod')
        }
    }
}
```

### Example 2

This example shows how to remove a deployment group target.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoDeploymentGroupTarget 'RemoveAzDoDeploymentGroupTarget'
        {
            Ensure              = 'Absent'
            ProjectName         = 'MyProject'
            DeploymentGroupName = 'ProductionServers'
            MachineName         = 'prod-vm-01'
        }
    }
}
```


