# New-NotionPage

## SYNOPSIS
Creates a new Notion page.

## SYNTAX

```
New-NotionPage [-parent_obj] <Object> [[-properties] <Hashtable>] [[-children] <Object>] [[-Icon] <Object>]
 [[-Cover] <Object>] [[-Title] <Object>] [<CommonParameters>]
```

## DESCRIPTION
The New-NotionPage function creates a new Notion page with specified properties, children blocks, icon, and cover image.
If no parent object is provided, the page will be created at the root (workspace) level.

## EXAMPLES

### EXAMPLE 1
```
New-NotionPage -parent_obj $parent -properties @{Property1="Value1"} -title "New Page Title"
```

Creates a new Notion page with the specified parent object, properties, and title "New Page Title".

### EXAMPLE 2
```
$parent = New-NotionParent -Type "workspace"
New-NotionPage -parent_obj $parent -properties @{Title="My New Page"; Status="Draft"} -children @([notion_paragraph_block]::new("This is a new page.")) -Icon (New-NotionEmoji -Emoji "📄") -Cover (New-NotionFile -Type "external" -Url "https://example.com/cover.jpg")
```

Creates a new Notion page under the specified workspace parent with properties, children blocks, an icon, and a cover image.

## PARAMETERS

### -children
An array of blocks within this page.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: @()
Accept pipeline input: False
Accept wildcard characters: False
```

### -Cover
The cover image of the page (see notion_file).

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Icon
The icon of the page.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -parent_obj
The parent object of the page.
If empty, the page will be created at the root (workspace) level.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -properties
The properties of the page.
This should be a hashtable.

```yaml
Type: Hashtable
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: @{}
Accept pipeline input: False
Accept wildcard characters: False
```

### -Title
The title of the page.
This will overwrite the title property if it exists.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### notion_page
## NOTES
This function requires the Invoke-NotionApiCall function to be defined.

## RELATED LINKS

[https://developers.notion.com/reference/post-page](https://developers.notion.com/reference/post-page)




