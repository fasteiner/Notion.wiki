---
Category: Commands
external help file: Notion-help.xml
Module Name: Notion
online version: https://developers.notion.com/reference/update-a-database
schema: 2.0.0
Type: Command
---

# Restore-NotionDatabase

## SYNOPSIS
Restores a Notion database from the trash.

## SYNTAX

```
Restore-NotionDatabase [-DatabaseId] <String> [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The \`Restore-NotionDatabase\` function marks a Notion database as "not in trash" by sending
a PATCH request to the Notion API.
This allows a previously trashed database to become active again.

## EXAMPLES

### EXAMPLE 1
```
Restore-NotionDatabase -DatabaseId "12345678-abcd-1234-efgh-56789ijklmn0"
```

This example restores the database with the specified ID from the trash.

## PARAMETERS

### -DatabaseId
The ID of the Notion database to restore.
This parameter is mandatory.

```yaml
Type: String
Parameter Sets: (All)
Aliases: Id

Required: True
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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### [notion_database]
### Returns a `notion_database` object representing the restored database.
## NOTES
Requires the \`Invoke-NotionAPICall\` function and appropriate API authentication to be configured.
Ensure you have the necessary permissions to modify the database in Notion.

## RELATED LINKS

[https://developers.notion.com/reference/update-a-database](https://developers.notion.com/reference/update-a-database)

