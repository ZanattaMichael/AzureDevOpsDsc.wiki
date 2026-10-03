## SYNOPSIS
Exports every manageable Azure DevOps project as AzDoProject-shaped property hashtables.

## SYNTAX

```
Export-AzDoProject [[-OrganizationName] <String>] [<CommonParameters>]
```

## DESCRIPTION
Export-AzDoProject is the '<ResourceName>' half of the AzDoProject DSC v3 Export() naming
convention: it is discovered and invoked by AzDevOpsDscResourceBase.ExportDscResourceInstances()
(via the static [AzDoProject]::Export() the DSC v3 PowerShell adapter calls), never called
directly by a configuration.

It lists every project in the organization with List-DevOpsProjects (the same call the
LiveProjects cache is built from) and emits, for each one, exactly the property set
Get-AzDoProject compares: ProjectName, ProjectDescription and Visibility, with Ensure set to
'Present'.
Feeding these straight back through Invoke-DscResource -Method Test therefore reports
InDesiredState True, because Get-AzDoProject's own drift check only ever looks at Description and
Visibility.

SourceControlType and ProcessTemplate are left out.
Both are immutable once a project exists
(AzDoProject.GetDscResourcePropertyNamesWithNoSetSupport() lists them, and Get-AzDoProject never
compares them - it only warns), and the project-list API this reads from does not return either
value, so there is nothing observed to export; the resource's own defaults ('Git'/'Agile') apply
when the exported hashtable is converted into an instance.

## EXAMPLES

### EXAMPLE 1
```
Export-AzDoProject
```

Returns one hashtable per project currently in the organization.

## PARAMETERS

### -OrganizationName
The name of the Azure DevOps organization to export projects from.
Defaults to
Get-AzDoOrganizationName (the same global the resource's own Get/New/Set/Remove functions use).

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: (Get-AzDoOrganizationName)
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Collections.Hashtable[]
### One hashtable per exportable project, each with Ensure, ProjectName, ProjectDescription and
### Visibility.
## NOTES
List-DevOpsProjects defaults to '-StateFilter wellFormed', so a project mid-creation or
mid-deletion is already excluded by the API call itself and is never returned here.

## RELATED LINKS




