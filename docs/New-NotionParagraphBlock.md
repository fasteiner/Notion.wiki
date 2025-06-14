# New-NotionParagraphBlock

## SYNOPSIS
Creates a new Notion paragraph block object.

## SYNTAX

### None (Default)
```
New-NotionParagraphBlock [<CommonParameters>]
```

### WithTextAndColor
```
New-NotionParagraphBlock -RichText <Object[]> [-Color <Object>] 
 [<CommonParameters>]
```

### WithText
```
New-NotionParagraphBlock -RichText <Object[]> [<CommonParameters>]
```

## DESCRIPTION
This function creates a new instance of the notion_paragraph_block class.
You can create an empty paragraph block, provide rich text content, or provide rich text content and a color.

## EXAMPLES

### EXAMPLE 1
```
New-NotionParagraphBlock
```

### EXAMPLE 2
```
New-NotionParagraphBlock -RichText "This is a paragraph."
```

### EXAMPLE 3
```
New-NotionParagraphBlock -RichText "This is a paragraph." -Color "yellow"
```

## PARAMETERS

### -Color
The color for the paragraph block.

```yaml
Type: Object
Parameter Sets: WithTextAndColor
Aliases:

Required: False
Position: Named
Default value: Default
Accept pipeline input: False
Accept wildcard characters: False
```

### -RichText
The rich text content for the paragraph block.

```yaml
Type: Object[]
Parameter Sets: WithTextAndColor, WithText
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

### notion_paragraph_block
## NOTES

## RELATED LINKS



