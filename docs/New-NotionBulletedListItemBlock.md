# New-NotionBulletedListItemBlock

## SYNOPSIS
Creates a new Notion bulleted list item block object.

## SYNTAX

### None (Default)
```
New-NotionBulletedListItemBlock [<CommonParameters>]
```

### WithText
```
New-NotionBulletedListItemBlock -RichText <Object> [-Color <Object>] 
 [<CommonParameters>]
```

## DESCRIPTION
This function creates a new instance of the notion_bulleted_list_item_block class.
You can create an empty bulleted list item block, or provide rich text and an optional color.

## EXAMPLES

### EXAMPLE 1
```
New-NotionBulletedListItemBlock -RichText "Item 1" -Color "red"
```

### EXAMPLE 2
```
New-NotionBulletedListItemBlock -RichText "Item 2"
```

### EXAMPLE 3
```
New-NotionBulletedListItemBlock
```

## PARAMETERS

### -Color
The color for the bulleted list item.
Default is "default".

```yaml
Type: Object
Parameter Sets: WithText
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -RichText
The rich text content for the bulleted list item.

```yaml
Type: Object
Parameter Sets: WithText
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

### notion_bulleted_list_item_block
## NOTES

## RELATED LINKS



