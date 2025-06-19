# New-NotionParent

## SYNOPSIS
Creates a new Notion parent object.

## SYNTAX

### None (Default)
```
New-NotionParent [<CommonParameters>]
```

### WithTypeAndId
```
New-NotionParent -Type <String> -Id <String> [<CommonParameters>]
```

### WithType
```
New-NotionParent -Type <String> [<CommonParameters>]
```

## DESCRIPTION
This function creates a new instance of the notion_parent class.
You can create an empty parent, a parent with a type, or a parent with both type and id.

## EXAMPLES

### EXAMPLE 1
```
New-NotionParent
```

Creates an empty Notion parent object.

### EXAMPLE 2
```
New-NotionParent -Type "database_id"
```

Creates a Notion parent object with the type set to "database_id".

### EXAMPLE 3
```
New-NotionParent -Type "page_id" -Id "some-guid"
```

Creates a Notion parent object with the type set to "page_id" and id set to "some-guid".

### EXAMPLE 4
```
New-NotionParent -Type "database_id" -Id "12345678-1234-1234-1234-123456789012"
```

Creates a Notion parent object with the type set to "database_id" and id set to "12345678-1234-1234-1234-123456789012".

## PARAMETERS

### -Id
The id of the parent (string).

```yaml
Type: String
Parameter Sets: WithTypeAndId
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Type
The type of the parent (notion_parent_type) Values are: database_id, page_id, workspace, block_id.

```yaml
Type: String
Parameter Sets: WithTypeAndId, WithType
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

### [notion_parent]
## NOTES

## RELATED LINKS



