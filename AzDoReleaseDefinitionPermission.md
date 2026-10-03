## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **ProjectName** | Key | System.String | The name of the Azure DevOps project. | |
| **DefinitionName** | Required | System.String | The name of the Release definition. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **FolderPath** | Write | System.String | The Release folder the definition lives in, for example '\Platform'. Omit when the definition lives at the release root, or when its name is unique across the project. | |
| **isInherited** | Write | System.Boolean | Whether the ACL inherits permissions from its parent. Defaults to $true. | |
| **Permissions** | Write | System.Collections.Hashtable[] | The access control entries, as an array of hashtables: @{ Identity = '[ProjectName]\GroupName'; Permission = @{ ViewReleaseDefinition = 'Allow' } } | |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

Manages the ACL on a single Release definition, using the 'ReleaseManagement' security
namespace. The definition is resolved by name (optionally disambiguated by the folder it
lives in) rather than by its numeric id, since the id is an implementation detail the
configuration author does not see.

## Examples

### Example 1

This example grants a team permissions on a specific classic release definition,
resolved by name (and, when given, by folder).

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoReleaseDefinitionPermission 'PlatformReleaseDefinitionPermissions'
        {
            ProjectName    = 'MyProject'
            DefinitionName = 'Platform Release'
            FolderPath     = '\Platform'
            isInherited    = $true
            Permissions    = @(
                @{
                    Identity   = '[MyProject]\Platform Team'
                    Permission = @{
                        ViewReleaseDefinition  = 'Allow'
                        ManageReleaseApprovers = 'Allow'
                    }
                }
            )
        }
    }
}
```


