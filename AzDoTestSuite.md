## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Path** | Key | System.String | The suite's path under the plan's root suite, for example 'Regression/Smoke'. Backslashes are accepted and normalized to forward slashes. | |
| **PlanName** | Required | System.String | The name of the test plan the suite belongs to. | |
| **ProjectName** | Required | System.String | The name of the Azure DevOps project. | |
| **AllowRecursiveDelete** | Write | System.Boolean | Deleting a suite deletes everything beneath it. Removal of a suite that still has children is refused unless this is set to $true. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **RequirementIds** | Write | System.Int32[] | The work item ids of the requirements the suite tracks. Only meaningful for a RequirementTestSuite. | |
| **SuiteType** | Write | System.String | The kind of suite: 'StaticTestSuite', 'DynamicTestSuite' or 'RequirementTestSuite'. | `StaticTestSuite`, `DynamicTestSuite`, `RequirementTestSuite` |
| **Wiql** | Write | System.String | The WIQL that selects the suite's test cases. Only meaningful for a DynamicTestSuite. | |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

Manages a test suite beneath a test plan's root suite. Suites are identified by their path
of suite names under the root, for example 'Regression/Smoke' - the same way AzDoQueryFolder
treats query folder paths. Declare an ancestor suite as its own AzDoTestSuite resource and
make descendant suites depend on it, rather than letting each suite create its own ancestry.

There is no dedicated test-plan security namespace. 'Manage test plans' and 'Manage test
suites' are permissions on the CSS (area path) security namespace, which AzDoAreaPermission
already manages - there is no AzDoTestSuitePermission resource.

## Examples

### Example 1

This example shows how to create a static test suite in a test plan.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoTestSuite 'AddAzDoTestSuite'
        {
            Ensure      = 'Present'
            ProjectName = 'MyProject'
            PlanName    = 'Sprint 1 Regression'
            Path        = 'Regression'
            SuiteType   = 'StaticTestSuite'
        }
    }
}
```

### Example 2

This example shows how to remove a static test suite in a test plan.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoTestSuite 'RemoveAzDoTestSuite'
        {
            Ensure      = 'Absent'
            ProjectName = 'MyProject'
            PlanName    = 'Sprint 1 Regression'
            Path        = 'Regression'
        }
    }
}
```


