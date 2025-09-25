# New-NotionToDoBlock

## SYNOPSIS
Creates a new Notion to-do block object.

## SYNTAX

```
New-NotionToDoBlock [-rich_text] <Object> [-Checked] [[-Color] <notion_color>]
 [<CommonParameters>]
```

## DESCRIPTION
This function creates a new instance of the notion_to_do_block class.
You can create an empty to-do block, provide rich text content, or provide rich text content and a checked state.

## EXAMPLES

### EXAMPLE 1
```
New-NotionToDoBlock
```

### EXAMPLE 2
```
New-NotionToDoBlock -RichText "Buy milk"
```

### EXAMPLE 3
```
New-NotionToDoBlock -RichText "Buy milk" -Checked $true
```

## PARAMETERS

### -Checked
Indicates whether the to-do item is checked.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Color
{{ Fill Color Description }}

```yaml
Type: notion_color
Parameter Sets: (All)
Aliases:
Accepted values: blue, blue_background, brown, brown_background, default, default_background, gray, gray_background, green, green_background, orange, orange_background, pink, pink_background, purple, purple_background, red, red_background, yellow, yellow_background

Required: False
Position: 2
Default value: Default
Accept pipeline input: False
Accept wildcard characters: False
```

### -rich_text
{{ Fill rich_text Description }}

```yaml
Type: Object
Parameter Sets: (All)
Aliases: Text, RichText, Content

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### notion_to_do_block
## NOTES

## RELATED LINKS



