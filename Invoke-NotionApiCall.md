---
Category: Commands
external help file: Notion-help.xml
Module Name: Notion
online version: https://www.notion.com/developers/api-reference
Notion API Reference
schema: 2.0.0
Type: Command
---

# Invoke-NotionApiCall

## SYNOPSIS
Invokes an API call to Notion.

## SYNTAX

```
Invoke-NotionApiCall [[-uri] <String>] [-APIKey <SecureString>] [-APIVersion <String>] [-method <Object>]
 [-body <Object>] [-fileName <Object>] [-pageSize <Int32>] [-first <Object>]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
This function is used to make API calls to Notion.
It supports various HTTP methods such as GET, POST, PUT, DELETE, and PATCH.
It also allows you to specify the API key, API version, and other parameters required for the API call.

## EXAMPLES

### EXAMPLE 1
```
Invoke-NotionApiCall -uri "https://api.notion.com/v1/databases" -APIKey "YOUR_API_KEY" -APIVersion "2021-05-13" -method "GET" -pageSize 50
```

This example invokes a GET API call to the Notion API to retrieve a list of databases.
It specifies the API key, API version, and page size of 50.

## PARAMETERS

### -APIKey
The API key to authenticate the API call.
(Optional)

```yaml
Type: SecureString
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -APIVersion
The version of the Notion API.
(Optional)

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: $global:NotionAPIVersion
Accept pipeline input: False
Accept wildcard characters: False
```

### -body
The body of the API request.
(Optional)

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -fileName
The name of the log file to write the API call details.
(Optional)

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -method
The HTTP method to use for the API call.
Valid values are "GET", "POST", "PUT", "DELETE", and "PATCH".

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: GET
Accept pipeline input: False
Accept wildcard characters: False
```

### -pageSize
The number of items from the full list desired in the response.
Maximum: 100.
(Default: 100)

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: 0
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

### -uri
The URI to Notion.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -first
The number of items returned from the first page in the response.
Maximum: 100.

```yaml
Type: Object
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

### The output of the API call, which can be an array of results or null if an error occurs.
## NOTES
This function requires the "Invoke-RestMethod" cmdlet to be available.

## RELATED LINKS

[https://www.notion.com/developers/api-reference
Notion API Reference](https://www.notion.com/developers/api-reference
Notion API Reference)

[https://www.notion.com/developers/api-reference
Notion API Reference]()

