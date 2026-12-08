## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **ProjectName** | Key | System.String | The name of the Azure DevOps project. This property is mandatory and serves as the key property for the resource. | |
| **EnvironmentName** | Required | System.String | The name of the pipeline environment (`AzDoPipelineEnvironment`) the resource belongs to. | |
| **MachineName** | Required | System.String | The name of the machine as registered by the agent. This is how the already-installed VM resource is located; it is never used to install or register a new one. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **Tags** | Write | System.String[] | Tags applied to the resource. Compared case-insensitively as a set, and only enforced when this property is specified in the configuration. | |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

Manages the tags of a virtual machine resource registered against a pipeline environment
(`AzDoPipelineEnvironment`). A VM resource can only come into existence by an agent installing
itself against the environment (`config.cmd`/`config.sh` run on the target machine) - there is
no REST call that registers one, and this resource deliberately does not add one. DSC owns
tags and removal of an already-registered resource, never its registration.

## Examples

### Example 1

This example shows how to manage the tags of a virtual machine resource in a pipeline
environment. The machine has to be registered by installing the agent on it first: DSC
manages its tags and removal, never its registration.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoEnvironmentVMResource 'AddAzDoEnvironmentVMResource'
        {
            Ensure          = 'Present'
            ProjectName     = 'MyProject'
            EnvironmentName = 'Production'
            MachineName     = 'prod-vm-01'
            Tags            = @('web', 'prod')
        }
    }
}
```

### Example 2

This example shows how to remove a virtual machine resource in a pipeline environment.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoEnvironmentVMResource 'RemoveAzDoEnvironmentVMResource'
        {
            Ensure          = 'Absent'
            ProjectName     = 'MyProject'
            EnvironmentName = 'Production'
            MachineName     = 'prod-vm-01'
        }
    }
}
```


