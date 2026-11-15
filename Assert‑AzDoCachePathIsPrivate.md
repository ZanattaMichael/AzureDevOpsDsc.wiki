## SYNOPSIS
Throws when the cache directory could have been written by another account.

## SYNTAX

```
Assert-AzDoCachePathIsPrivate [[-Path] <String>] [<CommonParameters>]
```

## DESCRIPTION
ModuleSettings.clixml decides which organization the module talks to and with which credential, and
the cache files map names to identities.
An account that can write either can redirect a
permission grant, so they are only trusted when the directory belongs to the account reading it
and nobody else has access.

On Linux and macOS the directory must be owned by the current user (or by root) and carry no group
or other permissions - what Protect-AzDoCachePath sets.
The check is not made on Windows, where
the credential in the file is DPAPI-encrypted for the account that wrote it and a file from
another account cannot be decrypted at all.

Setting the AZDODSC_ALLOW_SHARED_CACHE_DIRECTORY environment variable to 1 turns the failure into
a warning, for a directory whose permissions cannot be changed (a mounted volume in a container).

## EXAMPLES

### Example 1
```powershell
PS C:> {{ Add example code here }}
```

{{ Add example description here }}

## PARAMETERS

### -Path
The cache directory.
Defaults to AZDODSC_CACHE_DIRECTORY.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: $env:AZDODSC_CACHE_DIRECTORY
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS




