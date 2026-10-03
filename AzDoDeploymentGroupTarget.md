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


