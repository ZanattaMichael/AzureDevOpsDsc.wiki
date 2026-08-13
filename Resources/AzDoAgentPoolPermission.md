# AzDoAgentPoolPermission Resource

## Description

The `AzDoAgentPoolPermission` DSC resource is used to manage permissions on agent pools within an Azure DevOps organization. Agent pools contain build and deployment agents that execute pipeline tasks. This resource allows you to configure and enforce the desired state of permissions assigned to groups for specific agent pools, controlling who can queue builds and manage agents.

## Syntax

```powershell
AzDoAgentPoolPermission [string] #ResourceName
{
    PoolName = [String] $PoolName
    GroupName = [String] $GroupName
    [ isInherited = [Boolean] $isInherited ]
    [ Permissions = [Hashtable[]] $Permissions ]
    [ Ensure = [String] {'Present', 'Absent'} ]
    [ DependsOn = [String[]] ]
    [ PsDscRunAsCredential = [PSCredential] ]
}
```

## Properties

### Key Properties (Required)

- **PoolName** [String] - The name of the agent pool. This is the unique identifier for the pool within the organization.

### Mandatory Properties

- **GroupName** [String] - The name of the group to which permissions are assigned. The group must exist in the organization or project.

### Optional Properties

- **isInherited** [Boolean] - Specifies whether the permissions are inherited from the organization level. Default is `$true`. When set to `$false`, only explicitly assigned permissions apply.

- **Permissions** [Hashtable[]] - An array of hashtables specifying the agent pool permissions to be assigned. Each hashtable should contain:
  - `Permission` - The name of the permission (e.g., 'UseAgentPool', 'Administer', 'Manage')
  - `Allow` - Boolean value indicating whether the permission is allowed
  - `Deny` - Boolean value indicating whether the permission is explicitly denied

- **Ensure** [String] - Desired state of the resource:
  - `'Present'` - (default) Agent pool permissions should exist
  - `'Absent'` - Agent pool permissions should be removed

### Common Properties

- **DependsOn** [String[]] - Dependencies on other resources. Use this to control the order of resource execution.

- **PsDscRunAsCredential** [PSCredential] - Credentials to run this resource under.

## Return Values

The resource returns the following properties:

- **PoolName** - The name of the agent pool
- **GroupName** - The name of the group
- **isInherited** - Whether permissions are inherited
- **Permissions** - The current agent pool permissions assigned
- **Ensure** - Current state ('Present' or 'Absent')

## Examples

### Example 1: Grant Agent Pool Access to Developers

```powershell
Configuration GrantAgentPoolAccess {
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'
    
    Node localhost {
        AzDoAgentPoolPermission 'DevelopersPool' {
            PoolName = 'Default'
            GroupName = 'Developers'
            isInherited = $false
            Permissions = @(
                @{
                    Permission = 'UseAgentPool'
                    Allow = $true
                }
            )
            Ensure = 'Present'
        }
    }
}

GrantAgentPoolAccess
Start-DscConfiguration -Path ./GrantAgentPoolAccess -Wait -Verbose
```

### Example 2: Configure Full Agent Pool Administration

```powershell
Configuration GrantAgentPoolAdmin {
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'
    
    Node localhost {
        AzDoAgentPoolPermission 'AgentPoolAdmins' {
            PoolName = 'Default'
            GroupName = 'DevOps Administrators'
            isInherited = $false
            Permissions = @(
                @{
                    Permission = 'UseAgentPool'
                    Allow = $true
                },
                @{
                    Permission = 'Administer'
                    Allow = $true
                },
                @{
                    Permission = 'Manage'
                    Allow = $true
                }
            )
            Ensure = 'Present'
        }
    }
}

GrantAgentPoolAdmin
Start-DscConfiguration -Path ./GrantAgentPoolAdmin -Wait -Verbose
```

### Example 3: Configure Role-Based Access to Multiple Agent Pools

```powershell
Configuration ConfigureMultipleAgentPoolPermissions {
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'
    
    Node localhost {
        # Default pool - Access for all developers
        AzDoAgentPoolPermission 'DevelopersDefaultPool' {
            PoolName = 'Default'
            GroupName = 'Developers'
            isInherited = $false
            Permissions = @(
                @{ Permission = 'UseAgentPool'; Allow = $true }
            )
            Ensure = 'Present'
        }
        
        # Windows pool - Access for Windows developers
        AzDoAgentPoolPermission 'DevelopersWindowsPool' {
            PoolName = 'Windows Agents'
            GroupName = 'Windows Development Team'
            isInherited = $false
            Permissions = @(
                @{ Permission = 'UseAgentPool'; Allow = $true }
            )
            Ensure = 'Present'
        }
        
        # Linux pool - Access for Linux developers
        AzDoAgentPoolPermission 'DevelopersLinuxPool' {
            PoolName = 'Linux Agents'
            GroupName = 'Linux Development Team'
            isInherited = $false
            Permissions = @(
                @{ Permission = 'UseAgentPool'; Allow = $true }
            )
            Ensure = 'Present'
        }
        
        # Secure pool - Admin access for DevOps only
        AzDoAgentPoolPermission 'AdminSecurePool' {
            PoolName = 'Secure Agents'
            GroupName = 'DevOps Administrators'
            isInherited = $false
            Permissions = @(
                @{ Permission = 'UseAgentPool'; Allow = $true },
                @{ Permission = 'Administer'; Allow = $true },
                @{ Permission = 'Manage'; Allow = $true }
            )
            Ensure = 'Present'
        }
    }
}

ConfigureMultipleAgentPoolPermissions
Start-DscConfiguration -Path ./ConfigureMultipleAgentPoolPermissions -Wait -Verbose
```

### Example 4: Restrict Agent Pool Access

```powershell
Configuration RestrictAgentPoolAccess {
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'
    
    Node localhost {
        # Deny developers access to production pool
        AzDoAgentPoolPermission 'RestrictProductionPool' {
            PoolName = 'Production Agents'
            GroupName = 'Developers'
            isInherited = $false
            Permissions = @(
                @{
                    Permission = 'UseAgentPool'
                    Allow = $false
                }
            )
            Ensure = 'Present'
        }
    }
}

RestrictAgentPoolAccess
Start-DscConfiguration -Path ./RestrictAgentPoolAccess -Wait -Verbose
```

### Example 5: Using Invoke-DscResource to Manage Agent Pool Permissions

```powershell
# Get current agent pool permissions
$properties = @{
    PoolName = 'Default'
    GroupName = 'Developers'
}

$result = Invoke-DscResource -Name 'AzDoAgentPoolPermission' `
    -Method Get `
    -Property $properties `
    -ModuleName 'AzureDevOpsDscNative'

$result | Select-Object PoolName, GroupName, isInherited, Permissions

# Set new agent pool permissions
$setProperties = @{
    PoolName = 'Default'
    GroupName = 'Developers'
    isInherited = $false
    Permissions = @(
        @{ Permission = 'UseAgentPool'; Allow = $true }
    )
    Ensure = 'Present'
}

Invoke-DscResource -Name 'AzDoAgentPoolPermission' `
    -Method Set `
    -Property $setProperties `
    -ModuleName 'AzureDevOpsDscNative'
```

## Important Notes

### Agent Pool Permissions

- **UseAgentPool** - Allows users/groups to queue builds and run pipelines using agents in the pool
- **Administer** - Allows users to manage permissions on the agent pool
- **Manage** - Allows users to add, remove, and configure agents in the pool

### Common Agent Pool Scenarios

- **Default Pool** - Standard agents for general-purpose builds and deployments
- **Platform-Specific Pools** - Separate pools for Windows, Linux, macOS
- **Specialized Pools** - Pools with specific software or hardware requirements
- **Secure Pools** - Restricted pools for sensitive operations
- **Self-Hosted Pools** - Custom agents running in your infrastructure

### Agent Queue vs Agent Pool

- Agent pools are organization-level resources
- Agent queues are project-level access points to pools
- Permissions set here control organization-level access
- Project-level queue permissions provide additional granularity

### Inheritance Behavior

- When `isInherited` is `$true`, groups inherit permissions from organization defaults
- When `isInherited` is `$false`, only explicitly defined permissions apply
- Most pools should have controlled inheritance to maintain security

### Pipeline Dependencies

- Pipelines must have "UseAgentPool" permission to execute on agents
- If a pipeline has no access, it will fail at queue time
- Check both pool and queue permissions for complete access control

## Troubleshooting

### Issue: "Agent Pool Not Found"

**Cause**: The specified agent pool does not exist in the organization.

**Solution**:
```powershell
# Verify the agent pool exists
# Check Azure DevOps Organization Settings -> Agent pools
# Ensure the exact pool name is used (case-sensitive)
# Create the agent pool first if it doesn't exist
```

### Issue: "Pipeline Cannot Queue on Specified Pool"

**Cause**: The project or group lacks permission to use the agent pool.

**Solution**:
```powershell
# Grant UseAgentPool permission to the appropriate group
# Check project queue configuration
# Verify inheritance settings
# Ensure the pipeline's service account has access
```

### Issue: "Cannot Modify Agent Pool Permissions"

**Cause**: Insufficient permissions to manage agent pool settings.

**Solution**:
```powershell
# Verify account has administrative rights on the pool
# Check organization-level permissions
# Ensure Personal Access Token has appropriate scopes
# Contact organization administrators if needed
```

## Related Resources

- [AzDoAgentPool](AzDoAgentPool.md) - Create and manage agent pools
- [AzDoAgentQueue](AzDoAgentQueue.md) - Create queues that expose pools to projects
- [AzDoOrganizationGroup](AzDoOrganizationGroup.md) - Manage organization groups
- [AzDoProjectGroup](AzDoProjectGroup.md) - Manage project groups

## See Also

- [Azure DevOps Agent Pools and Queues](https://docs.microsoft.com/en-us/azure/devops/pipelines/agents/pools-queues)
- [Azure DevOps Agent Pool Security](https://docs.microsoft.com/en-us/azure/devops/pipelines/policies/permissions)
- [PowerShell DSC Documentation](https://docs.microsoft.com/en-us/powershell/dsc/overview)
- [AzureDevOpsDscNative Home](../Home.md)
