# New-NotionColumnListBlock

## SYNOPSIS
Creates a new Notion column list block object.

## SYNTAX

```
New-NotionColumnListBlock [-Children <Object[]>] [<CommonParameters>]
```

## DESCRIPTION
This function creates a new instance of the notion_column_list_block class.
You can create an empty column list block or provide child blocks for the column list.

## EXAMPLES

### EXAMPLE 1
```
New-NotionColumnListBlock -Children $childBlocks
```

### EXAMPLE 2
```
New-NotionColumnListBlock
```

## PARAMETERS

### -Children
The child blocks to include in the column list.

```yaml
Type: Object[]
Parameter Sets: (All)
Aliases:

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

### notion_column_list_block
## NOTES

## RELATED LINKS



