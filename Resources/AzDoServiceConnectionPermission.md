# AzDoServiceConnectionPermission Resource

## Description

The `AzDoServiceConnectionPermission` DSC resource is used to manage permissions on service connections (service endpoints) within an Azure DevOps project. Service connections are credentials and authentication mechanisms used by pipelines to connect to external services. This resource allows you to configure and enforce the desired state of permissions assigned to groups for specific service connections, controlling who can use and manage these connections.

## Syntax

```powershell
AzDoServiceConnectionPermission [string] #ResourceName
{
    ProjectName = [String] $ProjectName
    ConnectionName = [String] $ConnectionName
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

- **ProjectName** [String] - The name of the Azure DevOps project containing the service connection.

### Mandatory Properties

- **ConnectionName** [String] - The name of the service connection for which permissions are being configured. Service connections authenticate to external systems like Azure, Docker, or Kubernetes.

- **GroupName** [String] - The name of the group to which permissions are assigned. The group must exist in the project or organization.

### Optional Properties

- **isInherited** [Boolean] - Specifies whether the permissions are inherited from the project level. Default is `$true`. When set to `$false`, only explicitly assigned permissions apply.

- **Permissions** [Hashtable[]] - An array of hashtables specifying the service connection permissions to be assigned. Each hashtable should contain:
  - `Permission` - The name of the permission (e.g., 'Use', 'Administer')
  - `Allow` - Boolean value indicating whether the permission is allowed
  - `Deny` - Boolean value indicating whether the permission is explicitly denied

- **Ensure** [String] - Desired state of the resource:
  - `'Present'` - (default) Service connection permissions should exist
  - `'Absent'` - Service connection permissions should be removed

### Common Properties

- **DependsOn** [String[]] - Dependencies on other resources. Use this to control the order of resource execution.

- **PsDscRunAsCredential** [PSCredential] - Credentials to run this resource under.

## Return Values

The resource returns the following properties:

- **ProjectName** - The name of the project
- **ConnectionName** - The name of the service connection
- **GroupName** - The name of the group
- **isInherited** - Whether permissions are inherited
- **Permissions** - The current service connection permissions assigned
- **Ensure** - Current state ('Present' or 'Absent')

## Examples

### Example 1: Grant Use Permission to Developers

```powershell
Configuration GrantServiceConnectionUse {
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'
    
    Node localhost {
        AzDoServiceConnectionPermission 'DevelopersAzureConnection' {
            ProjectName = 'MyProject'
            ConnectionName = 'AzureSubscription'
            GroupName = 'Developers'
            isInherited = $false
            Permissions = @(
                @{
                    Permission = 'Use'
                    Allow = $true
                }
            )
            Ensure = 'Present'
        }
    }
}

GrantServiceConnectionUse
Start-DscConfiguration -Path ./GrantServiceConnectionUse -Wait -Verbose
```

### Example 2: Configure Administrator Access for DevOps Team

```powershell
Configuration GrantServiceConnectionAdmin {
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'
    
    Node localhost {
        AzDoServiceConnectionPermission 'DevOpsAzureConnection' {
            ProjectName = 'MyProject'
            ConnectionName = 'AzureSubscription'
            GroupName = 'DevOps Team'
            isInherited = $false
            Permissions = @(
                @{
                    Permission = 'Use'
                    Allow = $true
                },
                @{
                    Permission = 'Administer'
                    Allow = $true
                }
            )
            Ensure = 'Present'
        }
    }
}

GrantServiceConnectionAdmin
Start-DscConfiguration -Path ./GrantServiceConnectionAdmin -Wait -Verbose
```

### Example 3: Configure Multiple Service Connections with Role-Based Access

```powershell
Configuration ConfigureMultipleServiceConnections {
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'
    
    Node localhost {
        # Development connection - Allow developers to use
        AzDoServiceConnectionPermission 'DevelopersDevConnection' {
            ProjectName = 'MyProject'
            ConnectionName = 'AzureDevelopment'
            GroupName = 'Developers'
            isInherited = $false
            Permissions = @(
                @{ Permission = 'Use'; Allow = $true }
            )
            Ensure = 'Present'
        }
        
        # Staging connection - Allow QA team to use
        AzDoServiceConnectionPermission 'QAStagingConnection' {
            ProjectName = 'MyProject'
            ConnectionName = 'AzureStaging'
            GroupName = 'Quality Assurance'
            isInherited = $false
            Permissions = @(
                @{ Permission = 'Use'; Allow = $true }
            )
            Ensure = 'Present'
        }
        
        # Production connection - Admin access for Release team only
        AzDoServiceConnectionPermission 'ReleaseProductionConnection' {
            ProjectName = 'MyProject'
            ConnectionName = 'AzureProduction'
            GroupName = 'Release Administrators'
            isInherited = $false
            Permissions = @(
                @{ Permission = 'Use'; Allow = $true },
                @{ Permission = 'Administer'; Allow = $true }
            )
            Ensure = 'Present'
        }
        
        # Docker registry - Restrict use for developers
        AzDoServiceConnectionPermission 'DevelopersDockerRegistry' {
            ProjectName = 'MyProject'
            ConnectionName = 'DockerRegistry'
            GroupName = 'Developers'
            isInherited = $false
            Permissions = @(
                @{ Permission = 'Use'; Allow = $false },
                @{ Permission = 'Administer'; Allow = $false }
            )
            Ensure = 'Present'
        }
    }
}

ConfigureMultipleServiceConnections
Start-DscConfiguration -Path ./ConfigureMultipleServiceConnections -Wait -Verbose
```

### Example 4: Restrict Service Connection to Specific Teams

```powershell
Configuration RestrictServiceConnectionAccess {
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'
    
    Node localhost {
        # Only allow DevOps to use production connection
        AzDoServiceConnectionPermission 'RestrictProductionConnection' {
            ProjectName = 'MyProject'
            ConnectionName = 'ProductionKubernetes'
            GroupName = 'Developers'
            isInherited = $false
            Permissions = @(
                @{ Permission = 'Use'; Allow = $false }
            )
            Ensure = 'Present'
        }
    }
}

RestrictServiceConnectionAccess
Start-DscConfiguration -Path ./RestrictServiceConnectionAccess -Wait -Verbose
```

### Example 5: Using Invoke-DscResource to Manage Permissions

```powershell
# Get current service connection permissions
$properties = @{
    ProjectName = 'MyProject'
    ConnectionName = 'AzureSubscription'
    GroupName = 'Developers'
}

$result = Invoke-DscResource -Name 'AzDoServiceConnectionPermission' `
    -Method Get `
    -Property $properties `
    -ModuleName 'AzureDevOpsDscNative'

$result | Select-Object ProjectName, ConnectionName, GroupName, isInherited, Permissions

# Set new service connection permissions
$setProperties = @{
    ProjectName = 'MyProject'
    ConnectionName = 'AzureSubscription'
    GroupName = 'Developers'
    isInherited = $false
    Permissions = @(
        @{ Permission = 'Use'; Allow = $true }
    )
    Ensure = 'Present'
}

Invoke-DscResource -Name 'AzDoServiceConnectionPermission' `
    -Method Set `
    -Property $setProperties `
    -ModuleName 'AzureDevOpsDscNative'
```

## Important Notes

### Service Connection Permissions

- **Use** - Allows users/groups to use the service connection in pipelines
- **Administer** - Allows users to modify service connection settings and permissions

### Common Service Connection Types

- **Azure Resource Manager** - Authenticate to Azure subscriptions
- **GitHub** - Connect to GitHub repositories and actions
- **Docker Registry** - Connect to container registries
- **Kubernetes** - Connect to Kubernetes clusters
- **npm Registry** - Connect to npm package feeds
- **Generic** - Generic HTTP connections for custom endpoints

### Sensitive Credentials

- Service connections often store sensitive authentication data
- Restrict access to production service connections carefully
- Separate development, staging, and production connections
- Consider using managed identities instead of stored credentials

### Pipeline Access

- Users need "Use" permission on a service connection to access it in pipelines
- Pipelines can be configured to require specific service connections
- Pipeline owners must have at least "Use" permission

### Inheritance Behavior

- When `isInherited` is `$true`, the group inherits permissions from project level
- When `isInherited` is `$false`, only explicitly defined permissions apply
- Production connections should typically not inherit broad permissions

## Troubleshooting

### Issue: "Service Connection Not Found"

**Cause**: The specified service connection does not exist in the project.

**Solution**:
```powershell
# Verify the service connection exists
# Check Azure DevOps Project Settings -> Service connections
# Ensure the exact connection name is used (case-sensitive)
# Create the service connection first if it doesn't exist
```

### Issue: "Group Cannot Access Service Connection"

**Cause**: The group does not have "Use" permission on the service connection.

**Solution**:
```powershell
# Grant "Use" permission to the group using this resource
# Check pipeline service connection settings
# Verify the group exists and has access
```

### Issue: "Insufficient Permissions to Manage Service Connections"

**Cause**: The authentication account lacks permission to manage service connection permissions.

**Solution**:
```powershell
# Verify the account has "Administer" permissions on the service connection
# Check project or organization administrative permissions
# Ensure the Personal Access Token has appropriate scopes
```

## Related Resources

- [AzDoServiceConnection](AzDoServiceConnection.md) - Create and manage service connections
- [AzDoProjectPermission](AzDoProjectPermission.md) - Manage project-level permissions
- [AzDoProjectGroup](AzDoProjectGroup.md) - Manage project groups
- [AzDoPipeline](AzDoPipeline.md) - Create pipelines that use service connections

## See Also

- [Azure DevOps Service Connections](https://docs.microsoft.com/en-us/azure/devops/pipelines/library/service-endpoints)
- [Azure DevOps Service Connection Security](https://docs.microsoft.com/en-us/azure/devops/pipelines/security/secure-project-settings)
- [PowerShell DSC Documentation](https://docs.microsoft.com/en-us/powershell/dsc/overview)
- [AzureDevOpsDscNative Home](../Home.md)
