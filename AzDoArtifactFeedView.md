## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **ProjectName** | Key | System.String | The name of the Azure DevOps project. This property is mandatory and serves as the key property for the resource. | |
| **FeedName** | Required | System.String | The name of the artifact feed that owns the view. This property is mandatory. The feed itself is managed by the AzDoArtifactFeed resource. | |
| **ViewName** | Required | System.String | The name of the feed view. This property is mandatory. | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **ViewType** | Write | System.String | The type of view. Valid values are release and implicit. Defaults to release. | `release`, `implicit` |
| **ViewVisibility** | Write | System.String | Who can see the view. Valid values are private, collection, organization and aadTenant. Defaults to collection. | `private`, `collection`, `organization`, `aadTenant` |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

Manages a named view on an existing feed, including its type (e.g. 'release') and its visibility
(e.g. 'private', 'collection', 'organization', 'aadTenant').

## Examples

### Example 1

This example shows how to create a view on an Azure Artifacts feed.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoArtifactFeedView 'AddReleaseView'
        {
            Ensure         = 'Present'
            ProjectName    = 'MyProject'
            FeedName       = 'MyFeed'
            ViewName       = 'Release'
            ViewType       = 'release'
            ViewVisibility = 'organization'
        }
    }
}
```


