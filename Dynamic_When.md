![Overview](/OpenKNX/Kaenx-Creator/wiki/Assets/Dynamic_When.JPG)  
A When represents a condition. It will be tested with the [ParameterRef](/OpenKNX/Kaenx-Creator/wiki/Version_ParameterRef) of the [Choose](/OpenKNX/Kaenx-Creator/wiki/Dynamic_Choose) above.  
  
## Options
<table>
    <tr>
        <th>Property</th>
        <th>Description</th>
    </tr>
    <tr>
        <th align="left">Condition</th>
        <td>
            Condition = true means Children are visible<br/>
            See Table below what conditions are allowed.
        </td>
    </tr>
    <tr>
        <th align="left">Name</th>
        <td>For internal use only</td>
    </tr>
    <tr>
        <th align="left">Show only if...</th>
        <td>
            Check this option to set the condition as default.<br />
            So if every other condition fails this one will be displayed.
        </td>
    </tr>
</table>

## Allowed Conditions
|Condition|Description|
|---|---|
|<|Lower than|
|<=|Lower than or equal|
|>|Greater than|
|>=|Greater than or euqal|
|=|Equals|
|!=|Not Equals|
|`List`|Gernerate a list with Values separated by space

## Examples
<table>
    <tr>
        <th>Test Value</th>
        <th>Condition</th>
        <th>Result</th>
    </tr>
    <tr>
        <th align="left" rowspan=7>50</th>
        <td>&lt; 60</td>
        <td style="background-color: #66ff66">true</td>
    </tr>
    <tr>
        <td>&gt; 60</td>
        <td style="background-color: #ff4242">false</td>
    </tr>
    <tr>
        <td>&gt;= 50</td>
        <td style="background-color: #66ff66">true</td>
    </tr>
    <tr>
        <td>= 50</td>
        <td style="background-color: #66ff66">true</td>
    </tr>
    <tr>
        <td>!= 50</td>
        <td style="background-color: #ff4242">false</td>
    </tr>
    <tr>
        <td>1 2 48 69</td>
        <td style="background-color: #ff4242">false</td>
    </tr>
    <tr>
        <td>1 2 50 69</td>
        <td style="background-color: #66ff66">true</td>
    </tr>
</table>

XML Example
```XML
<when default="true">
    [...]
</when>
<when test="&lt;2">
    [...]
</when>
```

## Children
You can add following Items:
If nearest parent is a [ParameterBlock](/OpenKNX/Kaenx-Creator/wiki/Dynamic_ParameterBlock):
 - [ParameterBlock](/OpenKNX/Kaenx-Creator/wiki/Dynamic_ParameterBlock)  
 - [Module](/OpenKNX/Kaenx-Creator/wiki/Dynamic_Module)  
 - [Choose](/OpenKNX/Kaenx-Creator/wiki/Dynamic_Choose)  
 - [Parameter](/OpenKNX/Kaenx-Creator/wiki/Dynamic_Parameter) 
 - [ComObject](/OpenKNX/Kaenx-Creator/wiki/Dynamic_ComObject) 
 - [Separator](/OpenKNX/Kaenx-Creator/wiki/Dynamic_Separator) 
 - [Button](/OpenKNX/Kaenx-Creator/wiki/Dynamic_Button) 

 
If nearest parent is a [Channel](/OpenKNX/Kaenx-Creator/wiki/Dynamic_Channel) or [IndependentChannel](/OpenKNX/Kaenx-Creator/wiki/Dynamic_IndependentChannel):
 - [ParameterBlock](/OpenKNX/Kaenx-Creator/wiki/Dynamic_ParameterBlock)  
 - [Choose](/OpenKNX/Kaenx-Creator/wiki/Dynamic_Choose)  
 - [ComObject](/OpenKNX/Kaenx-Creator/wiki/Dynamic_ComObject) 