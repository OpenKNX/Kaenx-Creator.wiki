![Overview](/OpenKNX/Kaenx-Creator/wiki/Assets/Dynamic_Choose.JPG)  
A Choose gives you the ability to control when a [Parameter](/OpenKNX/Kaenx-Creator/wiki/Dynamic_Parameter) is visible or not.  
  
## Options
<table>
    <tr>
        <th>Property</th>
        <th>Description</th>
    </tr>
    <tr>
        <th align="left">Name</th>
        <td>For internal use only</td>
    </tr>
    <tr>
        <th align="left">Parameter Ref</th>
        <td>Select a <a href="/OpenKNX/Kaenx-Creator/wiki/Version_ParameterRef">ParameterRef</a>. It's value will be evaluated against the conditions (<a href="/OpenKNX/Kaenx-Creator/wiki/Dynamic_When">When</a>).</td>
    </tr>
</table>

XML Example
```XML
<choose ParamRefId="M-00FA_A-0001-01-0000_P-1_R-1">
    [...]
</choose>
```

## Children
You can add following Items:
 - [When](/OpenKNX/Kaenx-Creator/wiki/Dynamic_When)