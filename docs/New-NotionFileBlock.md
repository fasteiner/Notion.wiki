# New-NotionFileBlock

## SYNOPSIS
Creates a new Notion file block object.

## SYNTAX

### None (Default)
```
New-NotionFileBlock [<CommonParameters>]
```

### External
```
New-NotionFileBlock -Name <String> -Caption <Object> -Url <String> 
 [<CommonParameters>]
```

### Hosted
```
New-NotionFileBlock -Name <String> -Caption <Object> -Url <String> [-ExpiryTime <Object>]
 [<CommonParameters>]
```

### File
```
New-NotionFileBlock -File <Object> [<CommonParameters>]
```

## DESCRIPTION
This function creates a new instance of the notion_file_block class.
You can create an empty file block, provide a hosted file (with name, caption, url, and expiry time),
provide an external file (with name, caption, and url), or directly assign a file object.

## EXAMPLES

### EXAMPLE 1
```
New-NotionFileBlock -Name "example.pdf" -Caption "Example" -Url "https://example.com/file.pdf" -ExpiryTime "2025-12-31T23:59:59Z"
```

### EXAMPLE 2
```
New-NotionFileBlock -Name "example.pdf" -Caption "Example" -Url "https://example.com/file.pdf"
```

### EXAMPLE 3
```
New-NotionFileBlock -File $notionFileObject
```

### EXAMPLE 4
```
New-NotionFileBlock
```

## PARAMETERS

### -Caption
The caption (rich_text\[\] or object) to be displayed for the file.

```yaml
Type: Object
Parameter Sets: External, Hosted
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ExpiryTime
The expiry time for hosted files.

```yaml
Type: Object
Parameter Sets: Hosted
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -File
A notion_hosted_file or notion_external_file object to assign directly.

```yaml
Type: Object
Parameter Sets: File
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Name
The name of the file.

```yaml
Type: String
Parameter Sets: External, Hosted
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Url
The URL of the file.

```yaml
Type: String
Parameter Sets: External, Hosted
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### notion_file_block
## NOTES

## RELATED LINKS



