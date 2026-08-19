## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **PublisherId** | Key | System.String | | |
| **ExtensionId** | Required | System.String | | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **DisplayName** | Read | System.String | | |
| **LookupResult** | Read | System.Collections.Hashtable | | |
| **Version** | Read | System.String | | |

## Description



## Examples

### Example 1

This example shows how to install an extension in an Azure DevOps organization.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoExtension 'AddAzDoExtension'
        {
            Ensure      = 'Present'
            PublisherId = 'ms'
            ExtensionId = 'vss-services-github'
        }
    }
}
```

### Example 2

This example shows how to install a different extension in an Azure DevOps organization.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoExtension 'UpdateAzDoExtension'
        {
            Ensure      = 'Present'
            PublisherId = 'ms-devlabs'
            ExtensionId = 'workitemsearch'
        }
    }
}
```

### Example 3

This example shows how to uninstall an extension from an Azure DevOps organization.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoExtension 'RemoveAzDoExtension'
        {
            Ensure      = 'Absent'
            PublisherId = 'ms'
            ExtensionId = 'vss-services-github'
        }
    }
}
```


