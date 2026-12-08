## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | System.String | The name of the test configuration. Unique within the project. | |
| **ProjectName** | Required | System.String | The name of the Azure DevOps project. | |
| **Description** | Write | System.String | A description of the configuration. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **IsDefault** | Write | System.Boolean | Whether new test plans/suites should use this configuration by default. | |
| **State** | Write | System.String | 'active' or 'inactive'. Defaults to 'active'. | `active`, `inactive` |
| **Values** | Write | System.String[] | The variable/value pairs that make up the configuration, each written as 'VariableName=Value' (for example 'Browser=Edge', 'OS=Windows 11'). Each VariableName must be an existing AzDoTestVariable in the project, and each Value must be one of that variable's allowed values. | |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

Manages a named test configuration built from one or more test variable/value pairs (for
example 'Windows 11 + Edge'). Every pair must reference a test variable that already exists
in the project, and a value that variable allows - AzDoTestConfiguration validates both and
fails with a clear message when either is missing, rather than letting the API's generic
error stand in for it.

## Examples

### Example 1

This example shows how to create a test configuration.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoTestConfiguration 'AddAzDoTestConfiguration'
        {
            Ensure      = 'Present'
            ProjectName = 'MyProject'
            Name        = 'Windows 11 + Edge'
            Values      = @('Browser=Edge', 'OS=Windows 11')
        }
    }
}
```

### Example 2

This example shows how to remove a test configuration.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoTestConfiguration 'RemoveAzDoTestConfiguration'
        {
            Ensure      = 'Absent'
            ProjectName = 'MyProject'
            Name        = 'Windows 11 + Edge'
        }
    }
}
```


