![alt](https://github.com/ZanattaMichael/AzureDevOpsDsc/blob/main/assets/logo/wordmark-banner.svg)

# Welcome to the AzureDevOpsDscNative wiki

<sup>*AzureDevOpsDscNative v#.#.#*</sup>

Here you will find all the information you need to make use of the AzureDevOpsDscNative
DSC resources in the latest release. This includes details of the resources that are
available, current capabilities, known issues, and information to help plan a DSC based
implementation of AzureDevOpsDscNative.

Please leave comments, feature requests, and bug reports for this module in the
[issues section](https://github.com/ZanattaMichael/AzureDevOpsDsc/issues) for this repository.

> **Note:** This is a native DSC v3 module where every resource is discoverable and invokable
> by `dsc.exe` via the `Microsoft.Adapter/PowerShell` adapter, using generated adapted resource
> manifests. No wrapper resources required.

## About AzureDevOpsDscNative

**AzureDevOpsDscNative** is a comprehensive DSC module that enables you to:

- **Manage Projects**: Create and configure Azure DevOps projects with specific settings
- **Control Permissions**: Define fine-grained permissions for users and groups across resources
- **Manage Teams**: Create and manage teams and team membership
- **Configure Repositories**: Manage Git repositories, permissions, and settings
- **Setup Pipelines**: Configure pipelines, environments, and pipeline settings
- **Manage Service Connections**: Create and manage service connections for CI/CD
- **Configure Variable Groups**: Create and manage variable groups
- **Manage Artifacts**: Configure artifact feeds and permissions
- **Setup Infrastructure**: Manage agent pools, deployment groups, and other infrastructure
- **Apply Policies**: Configure branch policies and other governance settings

## Getting started

To get started either:

- Install from the PowerShell Gallery using PowerShellGet by running the following command:

```powershell
Install-Module -Name AzureDevOpsDscNative -Repository PSGallery
```

- Download AzureDevOpsDscNative from the [PowerShell Gallery](https://www.powershellgallery.com/packages/AzureDevOpsDscNative)
  and then unzip it to one of your PowerShell modules folders (such as
  `$env:ProgramFiles\WindowsPowerShell\Modules`).

To confirm installation, run the below command and ensure you see the AzureDevOpsDscNative
DSC resources available:

```powershell
Get-DscResource -Module AzureDevOpsDscNative
```

### Prerequisites

The minimum requirement for this module is PowerShell 7.0.

- **PowerShell 7.0 or later** — Required for this module
- **Azure DevOps Account** — Access to an Azure DevOps organisation
- **Authentication** — Personal Access Token (PAT), Managed Identity, Service Principal, or
  other supported authentication methods (see [Authentication Guide](Authentication))

### Basic Usage Example

```powershell
# Set up authentication
New-AzDoAuthenticationProvider -OrganizationName 'my-organization' -PersonalAccessToken 'my-pat'

# Apply a DSC configuration
Configuration AzureDevOpsConfig {
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    Node localhost {
        AzDoProject 'MyProject' {
            Ensure             = 'Present'
            ProjectName        = 'MySampleProject'
            ProjectDescription = 'This is a sample Azure DevOps project.'
            SourceControlType  = 'Git'
            ProcessTemplate    = 'Agile'
            Visibility         = 'Private'
        }
    }
}

AzureDevOpsConfig
Start-DscConfiguration -Path ./AzureDevOpsConfig -Wait -Verbose
```

## Documentation

### [Authentication Guide](Authentication)

How to configure authentication using `New-AzDoAuthenticationProvider`:

- Personal Access Tokens (PAT)
- Managed Identity
- Service Principal (client secret or certificate)
- Azure CLI Token
- Workload Identity Federation

### [Pipeline Runner Configuration](LCMConfiguration)

How to apply configurations at scale using the companion
**[Dsc.PipelineRunner](https://github.com/ZanattaMichael/Dsc.PipelineRunner)** project: Datum-based
configuration layering, Pipeline Rules, `dependsOn`/`condition`/`postExecutionScript`, and
running `Invoke-DscPipelineRunner`.

### [Permissions & ACLs](Permissions)

The single reference for permissions and ACLs — CSS Security Namespaces, ACL/ACE concepts,
full permission bit reference, identity syntax, and common pitfalls.

### [Best Practices](BestPractices)

Guidelines and recommendations for using AzureDevOpsDscNative effectively:

- Configuration management patterns
- Security best practices
- Performance optimisation
- Error handling and troubleshooting
- Large-scale deployments with Dsc.PipelineRunner

### [Examples](Examples)

Practical examples and scenarios covering project setup, security, CI/CD pipelines, artifact
feeds, and team structure automation.

### [FAQ](FAQ)

Frequently asked questions.

### [Troubleshooting](Troubleshooting)

Common issues and how to resolve them.

## DSC Resource Documentation

AzureDevOpsDscNative includes **49 DSC resources** covering:

### Organisation & Groups

* [AzDoOrganizationGroup](AzDoOrganizationGroup) — Manage organisation-level groups
* [AzDoGroupMember](AzDoGroupMember) — Manage group membership
* [AzDoGroupPermission](AzDoGroupPermission) — Manage group permissions
* [AzDoOrganizationSettings](AzDoOrganizationSettings) — Configure organisation settings
* [AzDoUserEntitlement](AzDoUserEntitlement) — Manage user entitlements

### Projects

* [AzDoProject](AzDoProject) — Create and manage projects
* [AzDoProjectGroup](AzDoProjectGroup) — Manage project groups
* [AzDoProjectServices](AzDoProjectServices) — Manage project services
* [AzDoProjectPermission](AzDoProjectPermission) — Manage project permissions

### Teams

* [AzDoTeam](AzDoTeam) — Create and manage teams
* [AzDoTeamMember](AzDoTeamMember) — Manage team membership
* [AzDoTeamSettings](AzDoTeamSettings) — Configure team settings

### Repository & Git

* [AzDoGitRepository](AzDoGitRepository) — Create and manage Git repositories
* [AzDoGitPermission](AzDoGitPermission) — Manage repository permissions
* [AzDoRepositorySettings](AzDoRepositorySettings) — Configure repository settings
* [AzDoAreaNodes](AzDoAreaNodes) — Manage area nodes
* [AzDoIterationNodes](AzDoIterationNodes) — Manage iteration nodes

### Permissions & Security

* [AzDoAreaPermission](AzDoAreaPermission) — Manage area permissions
* [AzDoIterationPermission](AzDoIterationPermission) — Manage iteration permissions
* [AzDoSecurityNamespacePermission](AzDoSecurityNamespacePermission) — Manage security namespace permissions
* [AzDoBranchPolicy](AzDoBranchPolicy) — Configure branch policies

### Pipelines & CI/CD

* [AzDoPipeline](AzDoPipeline) — Create and manage pipelines
* [AzDoPipelinePermission](AzDoPipelinePermission) — Manage pipeline permissions
* [AzDoPipelineEnvironment](AzDoPipelineEnvironment) — Manage pipeline environments
* [AzDoEnvironmentPermission](AzDoEnvironmentPermission) — Manage environment permissions
* [AzDoEnvironmentApproval](AzDoEnvironmentApproval) — Configure environment approvals
* [AzDoPipelineSettings](AzDoPipelineSettings) — Configure pipeline settings
* [AzDoCheckConfiguration](AzDoCheckConfiguration) — Manage pipeline checks

### Service Connections & Variables

* [AzDoServiceConnection](AzDoServiceConnection) — Create and manage service connections
* [AzDoServiceConnectionPermission](AzDoServiceConnectionPermission) — Manage service connection permissions
* [AzDoVariableGroup](AzDoVariableGroup) — Create and manage variable groups
* [AzDoVariableGroupPermission](AzDoVariableGroupPermission) — Manage variable group permissions

### Agents & Infrastructure

* [AzDoAgentPool](AzDoAgentPool) — Create and manage agent pools
* [AzDoAgentPoolPermission](AzDoAgentPoolPermission) — Manage agent pool permissions
* [AzDoAgentQueue](AzDoAgentQueue) — Manage agent queues
* [AzDoDeploymentGroup](AzDoDeploymentGroup) — Create and manage deployment groups

### Artifacts

* [AzDoArtifactFeed](AzDoArtifactFeed) — Create and manage artifact feeds
* [AzDoArtifactFeedPermission](AzDoArtifactFeedPermission) — Manage feed permissions
* [AzDoArtifactFeedSettings](AzDoArtifactFeedSettings) — Configure feed settings
* [AzDoArtifactFeedView](AzDoArtifactFeedView) — Manage feed views

### Other Resources

* [AzDoWiki](AzDoWiki) — Manage project wikis
* [AzDoTaskGroup](AzDoTaskGroup) — Create and manage task groups
* [AzDoExtension](AzDoExtension) — Manage extensions
* [AzDoAuditStream](AzDoAuditStream) — Configure audit streams
* [AzDoNotificationSubscription](AzDoNotificationSubscription) — Manage notification subscriptions
* [AzDoServiceHook](AzDoServiceHook) — Create and manage service hooks
* [AzDoProcess](AzDoProcess) — Create and manage custom processes
* [AzDoProcessPermission](AzDoProcessPermission) — Manage process permissions
* [AzDoWIPTags](AzDoWIPTags) — Manage WIP tags

## Change log

A full list of changes in each version can be found in the
[change log](https://github.com/ZanattaMichael/AzureDevOpsDsc/blob/main/CHANGELOG).