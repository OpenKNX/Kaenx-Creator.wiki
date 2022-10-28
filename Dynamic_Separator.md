![Overview](/OpenKNX/Kaenx-Creator/wiki/Assets/Dynamic_Separator.JPG)  
A Separator separates [Parameters](/OpenKNX/Kaenx-Creator/wiki/Dynamic_Parameter).
  
## Options
<table>
    <tr>
        <th>Property</th>
        <th>Description</th>
    </tr>
    <tr>
        <th align="left">Cell</th>
        <td>Row and Column if <a href="/OpenKNX/Kaenx-Creator/wiki/Dynamic_ParameterBlock">ParameterBlock</a> Layout is Grid/Table</td>
    </tr>
    <tr>
        <th align="left">Icon</th>
        <td>Select the <a href="/OpenKNX/Kaenx-Creator/wiki/Icons">Icon</a> which will be displayed on the left</td>
    </tr>
    <tr>
        <th align="left">ID</th>
        <td>Unique ID will be generated automaticly on <a href="/OpenKNX/Kaenx-Creator/wiki/Publish">Publish</a> or <a href="/OpenKNX/Kaenx-Creator/wiki/ProdViewer">ProdViewer</a></td>
    </tr>
    <tr>
        <th align="left">Text</th>
        <td>Text to display. If text is empty an horizontal ruler will be displayed</td>
    </tr>
    <tr>
        <th align="left">Text Parameter</th>
        <td>Select a <a href="/OpenKNX/Kaenx-Creator/wiki/Version_ParameterRef">ParameterRef</a> it's text will be displayed. Id will be the same of the ParameterRef</td>
    </tr>
    <tr>
        <th align="left">UIHint</th>
        <td>
            <ul>
                <li>None - Text will be displayed or if empty ruler</li>
                <li>HorizontalRuler - Same like None</li>
                <li>Headline - Text will be bold</li>
                <li>Information - Text will be wrapped by a blue box</li>
                <li>Error - Text will be wrapped by a red box</li>
            </ul>
        </td>
    </tr>
</table>

Let's have a look how it looks like in the ETS.  
![ETS](/OpenKNX/Kaenx-Creator/wiki/Assets/Dynamic_Separator_ETS.JPG)  
You can see 5 Separators:
|Index|Text|UIHint|
|---|---|---|
|1|Separator None|None|
|2|`Empty`|None|
|3|Separator HorizontalRuler|HorizonalRuler|
|4|Separator Information|Information|
|5|Separator Error|Error|

XML Example
```XML
<ParameterSeparator Id="M-00FA_A-0001-01-0000_PS-3" Text="Separator HorizontalRuler" UIHint="HorizontalRuler" />
<ParameterSeparator Id="M-00FA_A-0001-01-0000_PS-3" TextParameterRefId="M-00FA_A-0001-01-0000_P-1_R-1" />
```

## Children
Separator can't have children.