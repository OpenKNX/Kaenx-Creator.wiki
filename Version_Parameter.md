![Overview](/OpenKNX/Kaenx-Creator/wiki/Assets/Parameter_Overview.JPG)  
This is the view where you can edit your Parameters.  
The user can edit parameters which control the behavier of your device.

<table>
    <tr>
        <th>Property</th>
        <th>Description</th>
    </tr>
    <tr>
        <th align="left">Access</th>
        <td>
            <ul>
                <li>Default (ReadWrite)</li>
                <li>None - User can't change and won't see</li>
                <li>Read - User can't change but see</li>
                <li>ReadWrite - User can change and see</li>
            </ul>
        </td>
    </tr>
    <tr>
        <th align="left">Bit Offset</th>
        <td>Set bit offset in Memory/Property</td>
    </tr>
    <tr>
        <th align="left">ID</th>
        <td>This is the ID of the Parameter.<br />
        You can set it manually or automaticly.<br />
        It will be calculated automaticly if not set at <a href="/OpenKNX/Kaenx-Creator/wiki/Publish">Publish</a> or <a href="/OpenKNX/Kaenx-Creator/wiki/ProdViewer">ProdViewer</a></td>
    </tr>
    <tr>
        <th align="left">Name</th>
        <td>For internal use only</td>
    </tr>
    <tr>
        <th align="left">Offset</th>
        <td>Set offset in Memory/Property</td>
    </tr>
    <tr>
        <th align="left">Save in</th>
        <td>
            <ul>
                <li>NoWhere - only for ui</li>
                <li>Memory - will be downloaded in memoy</li>
                <li>Property - propterty will be set</li>
            </ul>
        </td>
    </tr>
    <tr>
        <th align="left">Suffix</th>
        <td>Will be displayed on teh right.<br />
        Note hints at <a href="/OpenKNX/Kaenx-Creator/wiki/Version_ParameterType">ParameterTypes</a></td>
    </tr>
    <tr>
        <th align="left">Text</th>
        <td>Will be displayed on the left</td>
    </tr>
    <tr>
        <th align="left">Type</th>
        <td><a href="/OpenKNX/Kaenx-Creator/wiki/Version_ParameterType">ParameterType</a></td>
    </tr>
    <tr>
        <th align="left">UID</th>
        <td>This is an ID used only by the creation tool</td>
    </tr>
    <tr>
        <th></th>
        <td>
            Memory: <a href="/OpenKNX/Kaenx-Creator/wiki/Version_Memory">Select Memory</a><br />
            Propert: <a href="/OpenKNX/Kaenx-Creator/wiki/Other_Properties">ObjectIndex and PropertyId</a>
        </td>
    </tr>
    <tr>
        <th align="left">Value</th>
        <td>Default Value</td>
    </tr>
</table>

### Union
![Union](/OpenKNX/Kaenx-Creator/wiki/Assets/Parameter_Union.JPG)  
A Parameter can also be in a [Union](/OpenKnx/Kaenx-Creator/wiki/Version_Union).  
This Option is only availible if you activated [Unions](/OpenKnx/Kaenx-Creator/wiki/Version_Union) in the [General](/OpenKnx/Kaenx-Creator/wiki/Version_General) Tab.  
  
This means a bunch of Parameters can be located at the same Memory Address.  


XML Example
```XML
<Parameters>
    <Parameter Id="M-00FA_A-0001-01-0000_P-1" Name="staircase" ParameterType="M-00FA_A-0001-01-0000_PT-ParameterType.5FStairCaseTimeout" Text="Staircase Timeout : " Value="0">
        <Memory CodeSegment="M-00FA_A-0001-01-0000_RS-04-00000" Offset="0" BitOffset="0" />
    </Parameter>
</Parameters>
```
If you don't want to save it in a Memory just remove the Line.  
If Parameter is in Module add Attribute BaseOffset:
```Xml
<Memory [...] BaseOffset="M-00FA_A-0207-23-E298_MD-1_A-3" /> 
```

## Let's go
If you unchecked "generate ParameterRefs automaticly" start now with [ParameterRefs](/OpenKNX/Kaenx-Creator/wiki/Version_ParameterRef).  
Otherwise go next with [ComObjects](/OpenKNX/Kaenx-Creator/wiki/Version_ComObject).