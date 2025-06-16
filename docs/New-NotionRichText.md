# New-NotionRichText

## SYNOPSIS
Creates a new Notion rich text block object.

## SYNTAX

### None (Default)
```
New-NotionRichText [<CommonParameters>]
```

### WithTextAnnotationsAndLink
```
New-NotionRichText -Text <String> [-Annotations] <Object> [-Link] <Object> 
 [<CommonParameters>]
```

### WithTextAnnotations
```
New-NotionRichText -Text <String> [-Annotations] <Object> 
 [<CommonParameters>]
```

### WithText
```
New-NotionRichText -Text <String> [<CommonParameters>]
```

## DESCRIPTION
This function creates a new instance of the rich_text class.
You can create an empty rich text block, provide text content, or provide text content with annotations and a link.

## EXAMPLES

### EXAMPLE 1
```
New-NotionRichText
```

Creates an empty rich text object.

### EXAMPLE 2
```
New-NotionRichText -Text "Hello World"
```

Creates a rich text object with the specified text "Hello World".

### EXAMPLE 3
```
$annotations = New-NotionRichTextAnnotation -Bold -Color "blue"
New-NotionRichText -Text "Hello World" -Annotations $annotations -Link "https://example.com"
```

Creates a rich text object with the specified text, annotations, and link.

## PARAMETERS

### -Annotations
The annotations (bold, italic, etc.) for the rich text block.

```yaml
Type: Object
Parameter Sets: WithTextAnnotationsAndLink, WithTextAnnotations
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Link
The link object or URL for the rich text block.

```yaml
Type: Object
Parameter Sets: WithTextAnnotationsAndLink
Aliases:

Required: True
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Text
The text content for the rich text block.

```yaml
Type: String
Parameter Sets: WithTextAnnotationsAndLink, WithTextAnnotations, WithText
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

### [rich_text]
## NOTES

## RELATED LINKS



