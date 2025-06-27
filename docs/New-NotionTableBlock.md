# New-NotionTableBlock

## SYNOPSIS
Creates a new Notion table.

## SYNTAX

### ParamSetTableData (Default)
```
New-NotionTableBlock [-TableData] <Object> [-has_column_header] [-has_row_header] [-NoPivot]
 [<CommonParameters>]
```

### ParamSetEmptyTable
```
New-NotionTableBlock [-empty_table] [<CommonParameters>]
```

## DESCRIPTION
The New-NotionTableBlock function creates a new Notion table with specified table data, column headers, and row headers.
By default, the function may automatically pivot (transpose) the data for row headers.
Use the -NoPivot switch to prevent this automatic pivoting.

## EXAMPLES

### EXAMPLE 1
```
$table = New-NotionTableBlock -TableData @( @("Cell1", "Cell2"), @("Cell3", "Cell4") ) -has_column_header
```

### EXAMPLE 2
```
$table = New-NotionTableBlock -TableData @( @("Header1", "Cell1"), @("Header2", "Cell2") ) -has_row_header -NoPivot
```

## PARAMETERS

### -empty_table
Can be specified to create an empty table with no data.

```yaml
Type: SwitchParameter
Parameter Sets: ParamSetEmptyTable
Aliases: empty

Required: False
Position: 2
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -has_column_header
Indicates whether the table has a column header.

```yaml
Type: SwitchParameter
Parameter Sets: ParamSetTableData
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -has_row_header
Indicates whether the table has a row header.

```yaml
Type: SwitchParameter
Parameter Sets: ParamSetTableData
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -NoPivot
Prevents automatic pivoting (transposing) of the table data when row headers are used.

```yaml
Type: SwitchParameter
Parameter Sets: ParamSetTableData
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -TableData
The data for the table.
This should be a two-dimensional array of objects, OrderedDictionaries or hashtables.

```yaml
Type: Object
Parameter Sets: ParamSetTableData
Aliases: data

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

### [notion_table_block] object
## NOTES
This function requires the New-NotionTableBlockRow function and the [notion_table_block] class to be defined.

## RELATED LINKS



