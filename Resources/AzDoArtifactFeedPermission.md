# AzDoArtifactFeedPermission Resource

## Description

The `AzDoArtifactFeedPermission` DSC resource is used to manage permissions on Azure Artifacts feeds. Artifact feed permissions control who can read, write, manage, and administer packages within feeds. This resource allows you to configure and enforce the desired state of role-based permissions assigned to groups for specific artifact feeds.

## Syntax

```powershell
AzDoArtifactFeedPermission [string] #ResourceName
{
    ProjectName = [String] $ProjectName
    FeedName = [String] $FeedName
    [ Permissions = [Hashtable[]] $Permissions ]
    [ Ensure = [String] {'Present', 'Absent'} ]
    [ DependsOn = [String[]] ]
    [ PsDscRunAsCredential = [PSCredential] ]
}
```

## Properties

### Key Properties (Required)

- **ProjectName** [String] - The name of the project containing the artifact feed. This identifies which project's feed the permissions are being configured for.

### Mandatory Properties

- **FeedName** [String] - The name of the artifact feed for which permissions are being configured. The feed must exist in the project.

### Optional Properties

- **Permissions** [Hashtable[]] - An array of hashtables specifying the feed permissions to be assigned. Each hashtable should contain:
  - `Identity` - The group or user identity to grant permissions to
  - `Role` - The permission role (e.g., 'Reader', 'Contributor', 'Collaborator', 'Owner', 'Administrator')
  - `Allow` - Boolean value indicating whether the permission is allowed
  - `Deny` - Boolean value indicating whether the permission is explicitly denied

- **Ensure** [String] - Desired state of the resource:
  - `'Present'` - (default) Feed permissions should exist
  - `'Absent'` - Feed permissions should be removed

### Common Properties

- **DependsOn** [String[]] - Dependencies on other resources. Use this to control the order of resource execution.

- **PsDscRunAsCredential** [PSCredential] - Credentials to run this resource under.

## Return Values

The resource returns the following properties:

- **ProjectName** - The name of the project
- **FeedName** - The name of the feed
- **Permissions** - The current permissions assigned to the feed
- **Ensure** - Current state ('Present' or 'Absent')

## Examples

### Example 1: Grant Reader Access to Feed

```powershell
Configuration GrantFeedReadAccess {
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'
    
    Node localhost {
        AzDoArtifactFeedPermission 'DevelopersFeedRead' {
            ProjectName = 'MyProject'
            FeedName = 'CompanyNuGet'
            Permissions = @(
                @{
                    Identity = 'Developers'
                    Role = 'Reader'
                    Allow = $true
                }
            )
            Ensure = 'Present'
        }
    }
}

GrantFeedReadAccess
Start-DscConfiguration -Path ./GrantFeedReadAccess -Wait -Verbose
```

### Example 2: Configure Contributor Access for Package Publishing

```powershell
Configuration GrantFeedContributorAccess {
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'
    
    Node localhost {
        AzDoArtifactFeedPermission 'BuildServiceFeedAccess' {
            ProjectName = 'MyProject'
            FeedName = 'CompanyNuGet'
            Permissions = @(
                @{
                    Identity = 'Build Service'
                    Role = 'Contributor'
                    Allow = $true
                }
            )
            Ensure = 'Present'
        }
    }
}

GrantFeedContributorAccess
Start-DscConfiguration -Path ./GrantFeedContributorAccess -Wait -Verbose
```

### Example 3: Configure Role-Based Feed Permissions

```powershell
Configuration ConfigureRoleBasedFeedPermissions {
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'
    
    Node localhost {
        # Readers group - Read-only access
        AzDoArtifactFeedPermission 'FeedReaders' {
            ProjectName = 'MyProject'
            FeedName = 'CompanyNuGet'
            Permissions = @(
                @{
                    Identity = 'All Users'
                    Role = 'Reader'
                    Allow = $true
                }
            )
            Ensure = 'Present'
        }
        
        # Contributors group - Can publish packages
        AzDoArtifactFeedPermission 'FeedContributors' {
            ProjectName = 'MyProject'
            FeedName = 'CompanyNuGet'
            Permissions = @(
                @{
                    Identity = 'Package Publishers'
                    Role = 'Contributor'
                    Allow = $true
                }
            )
            Ensure = 'Present'
        }
        
        # Administrators group - Full control
        AzDoArtifactFeedPermission 'FeedAdmins' {
            ProjectName = 'MyProject'
            FeedName = 'CompanyNuGet'
            Permissions = @(
                @{
                    Identity = 'Feed Administrators'
                    Role = 'Administrator'
                    Allow = $true
                }
            )
            Ensure = 'Present'
        }
    }
}

ConfigureRoleBasedFeedPermissions
Start-DscConfiguration -Path ./ConfigureRoleBasedFeedPermissions -Wait -Verbose
```

### Example 4: Configure Permissions with Restrictions

```powershell
Configuration ConfigureRestrictedFeedPermissions {
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'
    
    Node localhost {
        # Allow developers to read public packages
        AzDoArtifactFeedPermission 'DevelopersRead' {
            ProjectName = 'MyProject'
            FeedName = 'SecureNuGet'
            Permissions = @(
                @{
                    Identity = 'Developers'
                    Role = 'Reader'
                    Allow = $true
                }
            )
            Ensure = 'Present'
        }
        
        # Deny developers from modifying packages
        AzDoArtifactFeedPermission 'DenyDevelopersWrite' {
            ProjectName = 'MyProject'
            FeedName = 'SecureNuGet'
            Permissions = @(
                @{
                    Identity = 'Developers'
                    Role = 'Contributor'
                    Allow = $false
                }
            )
            Ensure = 'Present'
        }
    }
}

ConfigureRestrictedFeedPermissions
Start-DscConfiguration -Path ./ConfigureRestrictedFeedPermissions -Wait -Verbose
```

### Example 5: Using Invoke-DscResource to Manage Permissions

```powershell
# Get current feed permissions
$properties = @{
    ProjectName = 'MyProject'
    FeedName = 'CompanyNuGet'
}

$result = Invoke-DscResource -Name 'AzDoArtifactFeedPermission' `
    -Method Get `
    -Property $properties `
    -ModuleName 'AzureDevOpsDscNative'

$result | Select-Object ProjectName, FeedName, Permissions

# Set new feed permissions
$setProperties = @{
    ProjectName = 'MyProject'
    FeedName = 'CompanyNuGet'
    Permissions = @(
        @{
            Identity = 'Developers'
            Role = 'Reader'
            Allow = $true
        },
        @{
            Identity = 'Build Service'
            Role = 'Contributor'
            Allow = $true
        }
    )
    Ensure = 'Present'
}

Invoke-DscResource -Name 'AzDoArtifactFeedPermission' `
    -Method Set `
    -Property $setProperties `
    -ModuleName 'AzureDevOpsDscNative'
```

## Important Notes

### Feed Permission Roles

- **Reader** - Can download/install packages; view package metadata and feed settings
- **Contributor** - Can publish packages and delete/unlist package versions
- **Collaborator** - Can publish packages and collaborate with other publishers
- **Owner** - Can publish packages and manage feed membership
- **Administrator** - Full control over feed settings, permissions, and retention

### Package Publishing

- Only `Contributor`, `Collaborator`, and `Owner` roles can publish packages
- `Contributor` role is typically used for build services and automated publishing
- `Owner` role is for manual package publishers and feed maintainers
- Build service accounts usually need `Contributor` role

### Package Consumption

- `Reader` role is sufficient for consuming/downloading packages
- Multiple authentication methods supported (credentials, PAT, MSI)
- Reader access can be granted to external users and organizations

### Feed Scope and Permissions

- Project-scoped feeds: Permissions are within the project
- Organization-scoped feeds: Permissions may be at organization level
- Permission inheritance follows project/organization structure
- More restrictive permissions override inherited permissions

## Troubleshooting

### Issue: "Feed Not Found"

**Cause**: The specified feed does not exist in the project.

**Solution**:
```powershell
# Verify the feed exists using AzDoArtifactFeed resource
# Create the feed first if it doesn't exist
# Ensure the exact feed name is used (case-sensitive)
```

### Issue: "Group Not Found"

**Cause**: The specified group does not exist in the project or organization.

**Solution**:
```powershell
# Create the group first using AzDoProjectGroup or AzDoOrganizationGroup
# Verify the group name matches exactly
# Check group membership and existence
```

### Issue: "Cannot Set Feed Permissions - Insufficient Rights"

**Cause**: Authentication account lacks permission to manage feed permissions.

**Solution**:
```powershell
# Verify account has Administrator role on the feed
# Check project or organization administrative permissions
# Ensure Personal Access Token has appropriate scopes
```

## Related Resources

- [AzDoArtifactFeed](AzDoArtifactFeed.md) - Create and manage artifact feeds
- [AzDoArtifactFeedSettings](AzDoArtifactFeedSettings.md) - Configure feed settings
- [AzDoProjectGroup](AzDoProjectGroup.md) - Create project groups
- [AzDoOrganizationGroup](AzDoOrganizationGroup.md) - Create organization groups

## See Also

- [Azure Artifacts Permissions](https://docs.microsoft.com/en-us/azure/devops/artifacts/feeds/feed-permissions)
- [Azure Artifacts Roles and Permissions](https://docs.microsoft.com/en-us/azure/devops/artifacts/concepts/feeds#roles)
- [PowerShell DSC Documentation](https://docs.microsoft.com/en-us/powershell/dsc/overview)
- [AzureDevOpsDscNative Home](../Home.md)
