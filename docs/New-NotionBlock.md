# New-NotionBlock

## SYNOPSIS
{{ Fill in the Synopsis }}

## SYNTAX

### paragraph (Default)
```
New-NotionBlock [-paragraph] [<CommonParameters>]
```

### bookmark
```
New-NotionBlock [-bookmark] -Url <String> [-Caption <Object>] 
 [<CommonParameters>]
```

### breadcrumb
```
New-NotionBlock [-breadcrumb] [<CommonParameters>]
```

### bulleted_list_item
```
New-NotionBlock [-bulleted_list_item] -Text <Object> [-Color <notion_color>]
 [<CommonParameters>]
```

### callout
```
New-NotionBlock [-callout] [-Icon] [<CommonParameters>]
```

### child_database
```
New-NotionBlock [-child_database] [<CommonParameters>]
```

### child_page
```
New-NotionBlock [-child_page] [<CommonParameters>]
```

### code
```
New-NotionBlock [-code] [-Language] [<CommonParameters>]
```

### column
```
New-NotionBlock [-column] [<CommonParameters>]
```

### column_list
```
New-NotionBlock [-column_list] [<CommonParameters>]
```

### divider
```
New-NotionBlock [-divider] [<CommonParameters>]
```

### embed
```
New-NotionBlock [-embed] [<CommonParameters>]
```

### equation
```
New-NotionBlock [-equation] [<CommonParameters>]
```

### file
```
New-NotionBlock [-file] [<CommonParameters>]
```

### heading_1
```
New-NotionBlock [-heading_1] [<CommonParameters>]
```

### heading_2
```
New-NotionBlock [-heading_2] [<CommonParameters>]
```

### heading_3
```
New-NotionBlock [-heading_3] [<CommonParameters>]
```

### image
```
New-NotionBlock [-image] [<CommonParameters>]
```

### link_preview
```
New-NotionBlock [-link_preview] [<CommonParameters>]
```

### link_to_page
```
New-NotionBlock [-link_to_page] [<CommonParameters>]
```

### numbered_list_item
```
New-NotionBlock [-numbered_list_item] [<CommonParameters>]
```

### pdf
```
New-NotionBlock [-pdf] [<CommonParameters>]
```

### quote
```
New-NotionBlock [-quote] [<CommonParameters>]
```

### synced_block
```
New-NotionBlock [-synced_block] [<CommonParameters>]
```

### table
```
New-NotionBlock [-table] [<CommonParameters>]
```

### table_of_contents
```
New-NotionBlock [-table_of_contents] [<CommonParameters>]
```

### table_row
```
New-NotionBlock [-table_row] [<CommonParameters>]
```

### template
```
New-NotionBlock [-template] [<CommonParameters>]
```

### to_do
```
New-NotionBlock [-to_do] [-Checked] [<CommonParameters>]
```

### toggle
```
New-NotionBlock [-toggle] [<CommonParameters>]
```

### unsupported
```
New-NotionBlock [-unsupported] [<CommonParameters>]
```

### video
```
New-NotionBlock [-video] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### Example 1
```powershell
PS C:> {{ Add example code here }}
```

{{ Add example description here }}

## PARAMETERS

### -bookmark
{{ Fill bookmark Description }}

```yaml
Type: SwitchParameter
Parameter Sets: bookmark
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -breadcrumb
{{ Fill breadcrumb Description }}

```yaml
Type: SwitchParameter
Parameter Sets: breadcrumb
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -bulleted_list_item
{{ Fill bulleted_list_item Description }}

```yaml
Type: SwitchParameter
Parameter Sets: bulleted_list_item
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -callout
{{ Fill callout Description }}

```yaml
Type: SwitchParameter
Parameter Sets: callout
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Caption
{{ Fill Caption Description }}

```yaml
Type: Object
Parameter Sets: bookmark
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Checked
{{ Fill Checked Description }}

```yaml
Type: SwitchParameter
Parameter Sets: to_do
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -child_database
{{ Fill child_database Description }}

```yaml
Type: SwitchParameter
Parameter Sets: child_database
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -child_page
{{ Fill child_page Description }}

```yaml
Type: SwitchParameter
Parameter Sets: child_page
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -code
{{ Fill code Description }}

```yaml
Type: SwitchParameter
Parameter Sets: code
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Color
{{ Fill Color Description }}

```yaml
Type: notion_color
Parameter Sets: bulleted_list_item
Aliases:
Accepted values: blue, blue_background, brown, brown_background, default, default_background, gray, gray_background, green, green_background, orange, orange_background, pink, pink_background, purple, purple_background, red, red_background, yellow, yellow_background

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -column
{{ Fill column Description }}

```yaml
Type: SwitchParameter
Parameter Sets: column
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -column_list
{{ Fill column_list Description }}

```yaml
Type: SwitchParameter
Parameter Sets: column_list
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -divider
{{ Fill divider Description }}

```yaml
Type: SwitchParameter
Parameter Sets: divider
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -embed
{{ Fill embed Description }}

```yaml
Type: SwitchParameter
Parameter Sets: embed
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -equation
{{ Fill equation Description }}

```yaml
Type: SwitchParameter
Parameter Sets: equation
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -file
{{ Fill file Description }}

```yaml
Type: SwitchParameter
Parameter Sets: file
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -heading_1
{{ Fill heading_1 Description }}

```yaml
Type: SwitchParameter
Parameter Sets: heading_1
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -heading_2
{{ Fill heading_2 Description }}

```yaml
Type: SwitchParameter
Parameter Sets: heading_2
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -heading_3
{{ Fill heading_3 Description }}

```yaml
Type: SwitchParameter
Parameter Sets: heading_3
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Icon
{{ Fill Icon Description }}

```yaml
Type: SwitchParameter
Parameter Sets: callout
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -image
{{ Fill image Description }}

```yaml
Type: SwitchParameter
Parameter Sets: image
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Language
{{ Fill Language Description }}

```yaml
Type: SwitchParameter
Parameter Sets: code
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -link_preview
{{ Fill link_preview Description }}

```yaml
Type: SwitchParameter
Parameter Sets: link_preview
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -link_to_page
{{ Fill link_to_page Description }}

```yaml
Type: SwitchParameter
Parameter Sets: link_to_page
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -numbered_list_item
{{ Fill numbered_list_item Description }}

```yaml
Type: SwitchParameter
Parameter Sets: numbered_list_item
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -paragraph
{{ Fill paragraph Description }}

```yaml
Type: SwitchParameter
Parameter Sets: paragraph
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -pdf
{{ Fill pdf Description }}

```yaml
Type: SwitchParameter
Parameter Sets: pdf
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -quote
{{ Fill quote Description }}

```yaml
Type: SwitchParameter
Parameter Sets: quote
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -synced_block
{{ Fill synced_block Description }}

```yaml
Type: SwitchParameter
Parameter Sets: synced_block
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -table
{{ Fill table Description }}

```yaml
Type: SwitchParameter
Parameter Sets: table
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -table_of_contents
{{ Fill table_of_contents Description }}

```yaml
Type: SwitchParameter
Parameter Sets: table_of_contents
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -table_row
{{ Fill table_row Description }}

```yaml
Type: SwitchParameter
Parameter Sets: table_row
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -template
{{ Fill template Description }}

```yaml
Type: SwitchParameter
Parameter Sets: template
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Text
{{ Fill Text Description }}

```yaml
Type: Object
Parameter Sets: bulleted_list_item
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -to_do
{{ Fill to_do Description }}

```yaml
Type: SwitchParameter
Parameter Sets: to_do
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -toggle
{{ Fill toggle Description }}

```yaml
Type: SwitchParameter
Parameter Sets: toggle
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -unsupported
{{ Fill unsupported Description }}

```yaml
Type: SwitchParameter
Parameter Sets: unsupported
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Url
{{ Fill Url Description }}

```yaml
Type: String
Parameter Sets: bookmark
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -video
{{ Fill video Description }}

```yaml
Type: SwitchParameter
Parameter Sets: video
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

### None
## OUTPUTS

### System.Object
## NOTES

## RELATED LINKS



