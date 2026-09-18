## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **ProjectName** | Key | System.String | The name of the Azure DevOps project. | |
| **CanonicalTags** | Required | System.String[] | The approved tag vocabulary. Usually the same list given to AzDoWIPTags. | |
| **Aliases** | Write | System.Collections.Hashtable[] | Explicit mappings applied regardless of threshold: @( @{ From = 'Bugfix'; To = 'Bug' } ) | |
| **Ensure** | Write | Ensure | | `Present`, `Absent` |
| **ExcludedTags** | Write | System.String[] | Tags that are never touched. | |
| **MatchStrategy** | Write | System.String | 'Exact', 'Fuzzy' or 'Both'. Defaults to 'Exact'. | `Exact`, `Fuzzy`, `Both` |
| **MaxAutoCorrections** | Write | System.Int32 | A safety cap. If more misalignments are found than this, nothing is merged and the resource reports an error instead - a misconfigured vocabulary should not quietly rewrite a whole project. Defaults to 25. | |
| **MinimumTagLength** | Write | System.Int32 | Tags shorter than this are never fuzzy-matched. Defaults to 5. | |
| **RemediationAction** | Write | System.String | 'Report' (the default) detects and reports without changing anything. 'Merge' applies the corrections. | `Report`, `Merge` |
| **SimilarityThreshold** | Write | System.Int32 | 0-100. The minimum normalized similarity for a fuzzy match. Defaults to 85. | |
| **LookupResult** | Read | System.Collections.Hashtable | | |

## Description

A companion to AzDoWIPTags. Where that resource ensures a tag vocabulary exists, this one
deals with the tags that accumulate beside it - 'Bugfix' next to 'Bug', 'frontend' next to
'Frontend', 'Tech-Debt' next to 'Tech Debt'.

Correction is performed by renaming the misaligned tag to its canonical name. Azure DevOps
merges the two tags and re-tags every affected work item, so a correction costs one API call
per tag rather than one per work item.

## Examples

### Example 1

This example reports misaligned work item tags without changing anything.

This is the default behaviour. Test() returns $false when misalignments exist and Set()
lists them as warnings, which makes the resource usable as a compliance check on its own.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoWIPTagHygiene 'ReportTagHygiene'
        {
            ProjectName       = 'MyProject'
            CanonicalTags     = @('Bug', 'Tech Debt', 'Frontend', 'Backend')
            RemediationAction = 'Report'
        }
    }
}
```

### Example 2

This example corrects misaligned tags by merging them into the canonical vocabulary.

A tag merge is irreversible and project-wide. Run with RemediationAction = 'Report'
first and read the warnings before switching to 'Merge'.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoWIPTags 'Vocabulary'
        {
            ProjectName             = 'MyProject'
            WorkItemTrackingTagList = @('Bug', 'Tech Debt', 'Frontend', 'Backend')
        }

        AzDoWIPTagHygiene 'MergeTagHygiene'
        {
            ProjectName       = 'MyProject'
            CanonicalTags     = @('Bug', 'Tech Debt', 'Frontend', 'Backend')
            Aliases           = @(
                @{ From = 'Bugfix'; To = 'Bug' }
                @{ From = 'Defect'; To = 'Bug' }
            )
            ExcludedTags      = @('Sprint1', 'Sprint2')
            RemediationAction = 'Merge'
            DependsOn         = '[AzDoWIPTags]Vocabulary'
        }
    }
}
```

### Example 3

This example enables fuzzy matching to catch typos as well as case and punctuation
differences.

Fuzzy matching is a guess, so it is gated by SimilarityThreshold and MinimumTagLength,
and it is worth running as a report first to see what it would do.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'AzureDevOpsDscNative'

    node localhost
    {
        AzDoWIPTagHygiene 'FuzzyTagHygiene'
        {
            ProjectName         = 'MyProject'
            CanonicalTags       = @('Frontend', 'Backend', 'Infrastructure')
            MatchStrategy       = 'Both'
            SimilarityThreshold = 85
            MinimumTagLength    = 5
            MaxAutoCorrections  = 10
            RemediationAction   = 'Report'
        }
    }
}
```


