## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **OrganizationName** | Key | System.String | The name of the Azure DevOps organization. This property is mandatory and serves as the key property for the resource. It is not configurable after initial setup. | |
| **AllowExternalGuestAccess** | Write | System.Boolean | Whether external guest users (Azure AD guests) can be added to the organization. | |
| **AllowPublicProjects** | Write | System.Boolean | Whether users can create public (anonymous-access) projects. | |
| **DisallowAadGuestUserPolicy** | Write | System.Boolean | Whether the Azure AD guest user policy is disallowed. | |
| **EnableOAuthAuthentication** | Write | System.Boolean | Whether OAuth authentication is enabled for third-party applications. | |
| **EnableSSHAuthentication** | Write | System.Boolean | Whether SSH authentication is enabled for Git operations. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

This resource manages organization-level security and access settings in Azure DevOps. These
settings affect the entire organization and should be managed carefully. Only one instance of
this resource should be configured per organization.

## Examples

### Example 1

This example shows how to configure organization-level settings in Azure DevOps.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoOrganizationSettings 'AddAzDoOrganizationSettings'
        {
            Ensure                     = 'Present'
            OrganizationName           = 'test-organization'
            AllowPublicProjects        = $false
            AllowExternalGuestAccess   = $false
            EnableOAuthAuthentication  = $true
            EnableSSHAuthentication    = $true
            DisallowAadGuestUserPolicy = $false
        }
    }
}
```

### Example 2

This example shows how to update organization-level settings in Azure DevOps.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoOrganizationSettings 'UpdateAzDoOrganizationSettings'
        {
            Ensure                     = 'Present'
            OrganizationName           = 'test-organization'
            AllowPublicProjects        = $false
            AllowExternalGuestAccess   = $true
            EnableOAuthAuthentication  = $true
            EnableSSHAuthentication    = $false
            DisallowAadGuestUserPolicy = $true
        }
    }
}
```

### Example 3

This example shows how to reset organization-level settings to their defaults in Azure DevOps.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoOrganizationSettings 'RemoveAzDoOrganizationSettings'
        {
            Ensure           = 'Absent'
            OrganizationName = 'test-organization'
        }
    }
}
```


