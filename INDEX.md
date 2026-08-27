# AzureDevOpsDscNative Wiki - Complete Index

Welcome to the comprehensive wiki for **AzureDevOpsDscNative**, a native DSC v3 module for managing Azure DevOps.

## 📚 Wiki Structure

The wiki is organized into several key sections to help you find what you need:

### Main Pages

| Page | Purpose | Best For |
|------|---------|----------|
| [Home](Home.md) | Overview and quick start | Getting started, module features |
| [Resources](Resources.md) | Resource reference organized by category | Finding specific resources |
| [Permissions & ACLs](Permissions.md) | Permission/ACL concepts, full bit-name reference, pitfalls | Configuring or troubleshooting any permission resource |
| [Pipeline Runner Configuration](LCMConfiguration.md) | How Dsc.PipelineRunner applies configurations at scale | Deploying with Dsc.PipelineRunner |
| [Authentication](Authentication.md) | Authentication methods and setup | Configuring authentication |
| [Best Practices](BestPractices.md) | Guidelines and recommendations | Improving implementations |
| [Examples](Examples.md) | Practical scenarios and workflows | Learning by example |

### Resource Documentation

Each of the 49 DSC resources has its own page, named after the resource itself (see the
sidebar, or [Resources](Resources.md) for the full categorized list):

**Core Resources:**
- [AzDoProject](AzDoProject) - Create and manage projects
- [AzDoGitRepository](AzDoGitRepository) - Manage Git repositories
- [AzDoTeam](AzDoTeam) - Create and manage teams
- [AzDoVariableGroup](AzDoVariableGroup) - Manage variable groups

## 🚀 Getting Started

### I'm New to AzureDevOpsDscNative
1. Start with [Home](Home.md)
2. Read the Quick Start section
3. Review a [Simple Example](Examples.md#basic-project-setup)
4. Check [Authentication](Authentication.md) to set up credentials

### I Need to Use a Specific Resource
1. Find it in [Resources](Resources.md)
2. Open the resource's documentation page
3. Review examples and properties
4. Refer to [Best Practices](BestPractices.md) for optimization

### I'm Setting Up a Complex Environment
1. Review [Best Practices](BestPractices.md) first
2. Study relevant [Examples](Examples.md)
3. Reference individual resources as needed
4. Use configuration data files for organization

### I'm Troubleshooting an Issue
1. Check the specific resource's troubleshooting section
2. Review [Best Practices](BestPractices.md#error-handling--troubleshooting)
3. Verify [Authentication](Authentication.md) setup
4. Check related resources for dependencies

## 📖 Learning Paths

### Path 1: Basic Project Setup (30 minutes)
1. [Home - Quick Start](Home.md#quick-start)
2. [Authentication Guide](Authentication.md) - Choose your method
3. [Example: Basic Project Setup](Examples.md#basic-project-setup)
4. [AzDoProject Resource](AzDoProject)

### Path 2: Complete CI/CD Pipeline (1-2 hours)
1. [Best Practices](BestPractices.md) - Understand patterns
2. [Example: Pipeline and CI/CD Setup](Examples.md#pipeline-and-cicd-setup)
3. [AzDoPipeline Resource](AzDoPipeline)
4. [AzDoVariableGroup Resource](AzDoVariableGroup)
5. [AzDoServiceConnection Resource](AzDoServiceConnection)

### Path 3: Enterprise Deployment (2-4 hours)
1. [Best Practices - Large-Scale Deployments](BestPractices.md#large-scale-deployments)
2. [Example: Multi-Project Organization](Examples.md#multi-project-organization-setup)
3. [Best Practices - Configuration Management](BestPractices.md#configuration-management)
4. [Best Practices - Security](BestPractices.md#security-best-practices)
5. Review multiple resource pages for your specific needs

## 🔑 Key Concepts

### DSC Resources
DSC Resources are the building blocks of AzureDevOpsDscNative. Each resource manages a specific Azure DevOps entity.

**Resource Types:**
- **Ensure** - Controls desired state ('Present' or 'Absent')
- **Key Properties** - Uniquely identify a resource
- **Optional Properties** - Configure the resource
- **Dependencies** - Control execution order

### Common Patterns

**Project Setup:**
```
Create Project → Create Repositories → Configure Permissions
```

**Pipeline Setup:**
```
Create Project → Create Service Connections → Create Variable Groups → Create Pipelines
```

**Team Organization:**
```
Create Project → Create Teams → Add Team Members → Assign Permissions
```

## 📋 Available Resources

AzureDevOpsDscNative includes **49 resources** organized in these categories:

| Category | Count | Resources |
|----------|-------|-----------|
| Organization & Groups | 5 | Groups, Members, Permissions, Settings, Entitlements |
| Project Management | 4 | Projects, Groups, Services, Permissions |
| Team Management | 3 | Teams, Members, Settings |
| Repository & Git | 5 | Repositories, Permissions, Settings, Areas, Iterations |
| Permissions & Security | 4 | Area, Iteration, Namespace, Branch Policies |
| Pipelines & CI/CD | 7 | Pipelines, Environments, Settings, Approvals, Checks |
| Service Connections | 4 | Connections, Permissions, Variables, Group Permissions |
| Agents & Infrastructure | 4 | Pools, Queues, Deployment Groups, Permissions |
| Artifacts | 4 | Feeds, Permissions, Settings, Views |
| Other | 9 | Wikis, Task Groups, Extensions, Webhooks, etc. |

See [Resources.md](Resources.md) for complete list with descriptions.

## 🔐 Authentication

### Supported Methods
1. **Personal Access Token** (PAT) - Simple, widely used
2. **Managed Identity** - Best for Azure resources
3. **Service Principal** - CI/CD and automation
4. **Certificate-Based** - Enhanced security
5. **Azure CLI Token** - Local development
6. **Workload Identity** - Keyless CI/CD

Choose based on your scenario. [Learn more](Authentication.md)

## 🛠️ Common Tasks

### Create a New Project
1. Read [AzDoProject Resource](AzDoProject)
2. Follow the examples on that page
3. Run the configuration

### Set Up Teams
1. Read [AzDoTeam Resource](AzDoTeam)
2. Follow the examples on that page
3. Use [AzDoTeamMember](AzDoTeamMember) for team members

### Configure Permissions
1. Start at [Permissions & ACLs](Permissions.md) for the concepts and full bit-name reference
2. Check [Example: Permission Management](Examples.md#permission-management)
3. Open the specific permission resource's page for detailed syntax

### Set Up Pipelines
1. Review [Example: Pipeline Setup](Examples.md#pipeline-and-cicd-setup)
2. Check [Best Practices - CI/CD](BestPractices.md)
3. Reference pipeline-related resources

## 📚 Documentation Sections

### [Home Page](Home.md)
- Module overview
- Key features
- Quick start guide
- Feature summary

### [Resources](Resources.md)
- Complete resource reference
- Organized by category
- Property descriptions
- Quick links to detailed docs

### Resource Documentation
- Detailed resource pages (one per resource, see the sidebar or [Resources](Resources.md))
- Parameters, syntax, and examples
- Related resources

### [Authentication Guide](Authentication.md)
- Multiple auth methods
- Setup instructions
- Best practices
- Troubleshooting auth issues

### [Best Practices](BestPractices.md)
- Configuration management patterns
- Security guidelines
- Performance optimization
- Error handling
- Large-scale deployment strategies
- Testing and validation
- Maintenance and updates

### [Examples](Examples.md)
- Basic project setup
- Complete project with teams
- Git repository configuration
- Pipeline and CI/CD setup
- Permission management
- Artifact feed setup
- Multi-project organization setup
- Configuration data approaches
- Common patterns and reusable templates

## 🤝 Contributing

### Documentation Contributions

Individual resource pages are generated from each resource class's comment-based help
(`.SYNOPSIS`, `.DESCRIPTION`, `.PARAMETER`, `.EXAMPLE`) in `source/Classes/`, and are pushed
to this wiki automatically as part of the release pipeline's `docs` step. To improve a
resource's documentation, update the comment-based help on the class itself in a pull
request — do not edit the generated resource pages directly, they will be overwritten on
the next release. See `CONTRIBUTING.md` in the main repository for details.

## 🔄 Navigation

**Quick Navigation:**
- [Go to Home](Home.md)
- [View All Resources](Resources.md)
- [Authentication Help](Authentication.md)
- [Find Examples](Examples.md)
- [Best Practices Guide](BestPractices.md)

**By Topic:**
- **Getting Started**: [Home](Home.md) → [Examples](Examples.md)
- **Resources**: [Resources](Resources.md) → individual resource pages (see the sidebar)
- **Implementation**: [Best Practices](BestPractices.md) → [Examples](Examples.md)
- **Problems**: [Troubleshooting](Troubleshooting.md) → Resource pages

## 📊 Quick Stats

- **Total Resources**: 49
- **Code Examples**: 30+
- **Authentication Methods**: 6
- **Resource Categories**: 10

## ⚡ Quick Links

### Most Used Resources
- [AzDoProject](AzDoProject)
- [AzDoGitRepository](AzDoGitRepository)
- [AzDoTeam](AzDoTeam)
- [AzDoVariableGroup](AzDoVariableGroup)

### Most Viewed Pages
- [Home](Home.md)
- [Examples](Examples.md)
- [Best Practices](BestPractices.md)
- [Authentication](Authentication.md)

### Common Searches
- How do I create a project? → [AzDoProject](AzDoProject)
- How do I manage permissions or ACLs? → [Permissions & ACLs](Permissions.md)
- How do I set up a pipeline? → [Pipeline Example](Examples.md#pipeline-and-cicd-setup)
- How do I authenticate? → [Authentication Guide](Authentication.md)
- How do I apply configuration at scale / use the pipeline runner? → [Pipeline Runner Configuration](LCMConfiguration.md)

## 🆘 Need Help?

1. **For specific resources** → Check that resource's page (see the sidebar or [Resources](Resources.md))
2. **For common issues** → Review [Troubleshooting](Troubleshooting.md)
3. **For authentication** → See [Authentication Guide](Authentication.md)
4. **For patterns** → Check [Best Practices](BestPractices.md)
5. **For examples** → Browse [Examples](Examples.md)

## 📝 Changelog

The complete changelog is available in the GitHub repository:
- [GitHub Changelog](https://github.com/ZanattaMichael/AzureDevOpsDsc/blob/main/CHANGELOG.md)

## 🔗 External Resources

- [Azure DevOps Documentation](https://docs.microsoft.com/en-us/azure/devops/)
- [PowerShell DSC Documentation](https://docs.microsoft.com/en-us/powershell/dsc/)
- [GitHub Repository](https://github.com/ZanattaMichael/AzureDevOpsDsc)
- [PowerShell Gallery](https://www.powershellgallery.com/packages/AzureDevOpsDscNative/)

## 📄 License

AzureDevOpsDscNative is licensed under the MIT License. See LICENSE file in the repository for details.

---

**Last Updated**: August 2025  
**Wiki Version**: 1.0  
**Module**: AzureDevOpsDscNative - Native DSC v3 Module

Ready to get started? Head to [Home](Home.md) or choose a [Learning Path](#-learning-paths) above!