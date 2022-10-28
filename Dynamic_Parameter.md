![Overview](/OpenKNX/Kaenx-Creator/wiki/Assets/Dynamic_Parameter.JPG)  
Here you can select the [ParameterRef](/OpenKNX/Kaenx-Creator/wiki/Version_ParameterRef) you want to display.
  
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
        <th align="left">Helptext</th>
        <td>You can select a <a href="/OpenKNX/Kaenx-Creator/wiki/Version_Helptext">Helptext</a> for this Parameter</td>
    </tr>
    <tr>
        <th align="left">Icon</th>
        <td>Select the <a href="/OpenKNX/Kaenx-Creator/wiki/Icons">Icon</a> which will be displayed on the left</td>
    </tr>
    <tr>
        <th align="left">Name</th>
        <td>For internal use only</td>
    </tr>
    <tr>
        <th align="left">Parameter Name</th>
        <td>Shows the Name of the <a href="/OpenKNX/Kaenx-Creator/wiki/Version_Parameter">Parameter</a> from the <a href="/OpenKNX/Kaenx-Creator/wiki/Version_ParameterRef">ParameterRef</a></td>
    </tr>
    <tr>
        <th align="left">Parameter Ref</th>
        <td>Select the <a href="/OpenKNX/Kaenx-Creator/wiki/Version_ParameterRef">ParameterRef</a> you want to display</td>
    </tr>
    <tr>
        <th align="left">Parameter (Ref) Text</th>
        <td>Show the displayed text</td>
    </tr>
</table>

XML Example
```XML
<ParameterRefRef RefId="M-00FA_A-0001-01-0000_P-1_R-1" />
<!--If in Module-->
<ParameterRefRef RefId="M-00FA_A-0001-01-0000_MD-1_P-1_R-1" />
```

## Children
Parameter can't have children.