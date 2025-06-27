# New-NotionTableRowBlock

## SYNOPSIS
Creates a new Notion table row.

## SYNTAX

```
New-NotionTableRowBlock [[-CellData] <Object[]>] [<CommonParameters>]
```

## DESCRIPTION
The New-NotionTableRowBlock function creates a new Notion table row with specified cell data.

## EXAMPLES

### EXAMPLE 1
```
$row = New-NotionTableRowBlock -CellData @("Cell1", "Cell2", "Cell3")
```

## PARAMETERS

### -CellData
The cell data for the table row.
This should be an array of objects.

```yaml
Type: Object[]
Parameter Sets: (All)
Aliases: data

Required: False
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### [notion_table_row_block] object
## NOTES
This function requires the [notion_table_row_block] class to be defined.

## RELATED LINKS



