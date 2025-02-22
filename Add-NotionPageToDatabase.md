---
Category: Commands
external help file: Notion-help.xml
Module Name: Notion
online version: https://developers.notion.com/reference/update-property-schema-object
schema: 2.0.0
Type: Command
---

# Add-NotionPageToDatabase

## SYNOPSIS
Adds a new page to a Notion database.

## SYNTAX

```
Add-NotionPageToDatabase [[-parent_database] <Object>] [[-properties] <Hashtable>] [[-children] <Object>]
 [[-icon] <Object>] [[-cover] <Object>] [[-title] <Object>] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
The Add-NotionPageToDatabase function creates a new page in a specified Notion database. 
It is an alias for the New-NotionPage function and allows setting various properties, 
including the parent database, properties of the page, children blocks, icon, cover image, and title.

## EXAMPLES

### EXAMPLE 1
```
Add-NotionPageToDatabase -parent_database $database -properties $props -title "New Page"
This example creates a new page in the specified Notion database with the given properties and title.
```

Alias for New-NotionPage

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

### -cover
The cover image object of the page (see notion_file).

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

### -icon
The icon object of the page.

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

### -parent_database
The parent database object of the page.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ProgressAction
{{ Fill ProgressAction Description }}

```yaml
Type: ActionPreference
Parameter Sets: (All)
Aliases: proga

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -properties
A hashtable containing the properties of the page.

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

### -title
The title of the page.
This will overwrite the title-property if it exists.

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

### [notion_page]
### Returns the created Notion page object.
## NOTES

## RELATED LINKS
