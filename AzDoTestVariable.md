## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | System.String | The name of the test variable. Unique within the project. | |
| **ProjectName** | Required | System.String | The name of the Azure DevOps project. | |
| **Description** | Write | System.String | A description of the test variable. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **Values** | Write | System.String[] | The allowed values for the variable, for example @('Edge', 'Chrome', 'Firefox'). Compared as a set - order does not matter, since the API makes no promise to preserve the order the values were supplied in. | |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

Manages a named test variable and its allowed values within a project (for example
'Browser' with the values 'Edge', 'Chrome'). Test variables are the building blocks that
AzDoTestConfiguration combines into concrete test configurations - declare the variable
first and make configurations depend on it.

## Examples

### Example 1

This example shows how to create a test configuration variable.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoTestVariable 'AddAzDoTestVariable'
        {
            Ensure      = 'Present'
            ProjectName = 'MyProject'
            Name        = 'Browser'
            Values      = @('Edge', 'Chrome', 'Firefox')
        }
    }
}
```

### Example 2

This example shows how to remove a test configuration variable.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoTestVariable 'RemoveAzDoTestVariable'
        {
            Ensure      = 'Absent'
            ProjectName = 'MyProject'
            Name        = 'Browser'
        }
    }
}
```


