# Update-NotionBlock

## SYNOPSIS
Updates a Notion block with new properties.

## SYNTAX

### ById
```
Update-NotionBlock -BlockId <String> -Properties <Hashtable> [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

### ByObject
```
Update-NotionBlock -Block <notion_block> [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
This function updates a block in Notion using the Notion API.
It allows modifying properties of the block via its ID or a Notion_Block object.

## EXAMPLES

### EXAMPLE 1
```
Update-NotionBlock -BlockId "abc123" -Properties @{"text" = "Updated content"}
Updates the specified Notion block's text content.
```

### EXAMPLE 2
```
$Block = Get-NotionBlock -BlockId "abc123"
# Update the block's properties
```

Update-NotionBlock -Block $Block
Updates the specified Notion block using a Notion_Block object.

## PARAMETERS

### -Block
A Notion_Block object representing the block to update.

```yaml
Type: notion_block
Parameter Sets: ByObject
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -BlockId
The ID of the Notion block to update.

```yaml
Type: String
Parameter Sets: ById
Aliases: id

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Properties
A hashtable of properties to update on the Notion block.

```yaml
Type: Hashtable
Parameter Sets: ById
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### Returns a [Notion_Block] object representing the updated block.
## NOTES

## RELATED LINKS

[https://developers.notion.com/reference/update-a-block](https://developers.notion.com/reference/update-a-block)




