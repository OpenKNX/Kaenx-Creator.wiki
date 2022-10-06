![Overview](/OpenKNX/Kaenx-Creator/wiki/Assets/Dynamic_Parameter.JPG)  
Here you can select the [ParameterRef](/OpenKNX/Kaenx-Creator/wiki/Version_ParameterRef) you want to display.
  
## Options
<table>
    <tr>
        <th>Property</th>
        <th>Description</th>
    </tr>
    <tr>
        <th align="left">ComObject Name</th>
        <td>Shows the Name of the <a href="/OpenKNX/Kaenx-Creator/wiki/Version_Parameter">ComObject</a> from the <a href="/OpenKNX/Kaenx-Creator/wiki/Version_ComObjectRef">ComObjectRef</a></td>
    </tr>
    <tr>
        <th align="left">ComObject Ref</th>
        <td>Select the <a href="/OpenKNX/Kaenx-Creator/wiki/Version_ComObjectRef">ComObjectRef</a> you want to display</td>
    </tr>
    <tr>
        <th align="left">ComObject (Ref) Text</th>
        <td>Show the displayed text</td>
    </tr>
    <tr>
        <th align="left">Name</th>
        <td>For internal use only</td>
    </tr>
</table>

XML Example
```XML
<ComObjectRefRef RefId="M-00FA_A-0001-01-0000_O-1_R-1" />
<!--If in Module-->
<ParameterRefRef RefId="M-00FA_A-0001-01-0000_MD-1_O-2-1_R-1" />
```

## Children
ComObject can't have children.