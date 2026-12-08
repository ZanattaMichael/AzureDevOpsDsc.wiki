## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | System.String | The name of the test plan. | |
| **ProjectName** | Required | System.String | The name of the Azure DevOps project. | |
| **AreaPath** | Write | System.String | The area path new test cases are assigned to by default. | |
| **BuildDefinitionId** | Write | System.Int32 | The numeric id of the build pipeline used to identify the build under test for automated runs. Optional - omit for a plan with no associated build pipeline. | |
| **EndDate** | Write | System.String | The date testing is scheduled to end. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **Iteration** | Write | System.String | The iteration path the plan is scoped to. | |
| **Owner** | Write | System.String | The user or group who owns the plan. Resolved via Find-AzDoIdentity the same way other resources resolve identity strings (UPN, '[Project]\Group', or display name). | |
| **StartDate** | Write | System.String | The date testing is scheduled to start. | |
| **State** | Write | System.String | The plan's state: 'Active' or 'Inactive'. | `Active`, `Inactive` |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

Manages a test plan - the top-level container for test suites, configurations and runs
within a project. See the Test Plan REST API 7.1 (`_apis/testplan/plans`).

There is no dedicated test-plan security namespace. 'Manage test plans' and 'Manage test
suites' are permissions on the CSS (area path) security namespace, which AzDoAreaPermission
already manages - there is no AzDoTestPlanPermission resource.

Creating or updating a test plan requires the DSC identity to have Basic access plus a Test
Plans license/access level in the organization. Integration tests detect a licensing or
access refusal up front and skip with a reason rather than failing.

## Examples

### Example 1

This example shows how to create a test plan.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoTestPlan 'AddAzDoTestPlan'
        {
            Ensure      = 'Present'
            ProjectName = 'MyProject'
            Name        = 'Sprint 1 Regression'
            AreaPath    = 'MyProject'
            Iteration   = 'MyProject\Sprint 1'
            State       = 'Active'
        }
    }
}
```

### Example 2

This example shows how to remove a test plan.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoTestPlan 'RemoveAzDoTestPlan'
        {
            Ensure      = 'Absent'
            ProjectName = 'MyProject'
            Name        = 'Sprint 1 Regression'
        }
    }
}
```


