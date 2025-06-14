# New-NotionTableOfContentsBlock

## SYNOPSIS
Creates a new Notion table of contents block object.

## SYNTAX

### None (Default)
```
New-NotionTableOfContentsBlock [<CommonParameters>]
```

### WithColor
```
New-NotionTableOfContentsBlock [-Color <Object>] [<CommonParameters>]
```

## DESCRIPTION
This function creates a new instance of the notion_table_of_contents_block class.
You can create a table of contents block with a specific color or use the default color.

## EXAMPLES

### EXAMPLE 1
```
New-NotionTableOfContentsBlock
```

### EXAMPLE 2
```
New-NotionTableOfContentsBlock -Color "gray"
```

## PARAMETERS

### -Color
The color for the table of contents block.
Default is "default".

```yaml
Type: Object
Parameter Sets: WithColor
Aliases:

Required: False
Position: Named
Default value: Default
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### notion_table_of_contents_block
## NOTES

## RELATED LINKS



