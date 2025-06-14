# New-NotionEquationBlock

## SYNOPSIS
Creates a new Notion equation block object.

## SYNTAX

```
New-NotionEquationBlock [-Expression <String>] [<CommonParameters>]
```

## DESCRIPTION
This function creates a new instance of the notion_equation_block class.
You can create an empty equation block or provide an expression for the equation.

## EXAMPLES

### EXAMPLE 1
```
New-NotionEquationBlock -Expression "\frac{a}{b}"
```

### EXAMPLE 2
```
New-NotionEquationBlock
```

## PARAMETERS

### -Expression
The LaTeX expression to be displayed in the equation block.

```yaml
Type: String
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

### notion_equation_block
## NOTES

## RELATED LINKS



