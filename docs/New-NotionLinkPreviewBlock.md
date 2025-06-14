# New-NotionLinkPreviewBlock

## SYNOPSIS
Creates a new Notion link preview block object.

## SYNTAX

### None (Default)
```
New-NotionLinkPreviewBlock [<CommonParameters>]
```

### WithUrl
```
New-NotionLinkPreviewBlock -Url <String> [<CommonParameters>]
```

## DESCRIPTION
This function creates a new instance of the notion_link_preview_block class.
You can create an empty link preview block or provide a URL for the preview.

## EXAMPLES

### EXAMPLE 1
```
New-NotionLinkPreviewBlock -Url "https://example.com"
```

### EXAMPLE 2
```
New-NotionLinkPreviewBlock
```

## PARAMETERS

### -Url
The URL to be used in the link preview block.

```yaml
Type: String
Parameter Sets: WithUrl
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

### notion_link_preview_block
## NOTES

## RELATED LINKS



