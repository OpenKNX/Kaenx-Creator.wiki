![Overview](/OpenKNX/Kaenx-Creator/wiki/Assets/ComObject_Overview.JPG)  
This is the view where you can edit your ComObjects.  
With an ComObject you can interact with other devices via the knx bus.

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
        <th align="left">DataPointType</th>
        <td>You can set a specific DatapointType like:<br />
        1.xxx 1-bit<br />
        6.xxx 8-bit signed value<br />
        If you don't select one you have to set Object Size correct.
        </td>
    </tr>
    <tr>
        <th align="left">DataPointSubType</th>
        <td>You can set a specific DatapointSubType like:<br />
        1.001 switching<br />
        6.001 percentage
        </td>
    </tr>
    <tr>
        <th align="left">FunctionText</th>
        <td>
            Will be displayed in the <a href="/OpenKNX/Kaenx-Creator/wiki/Other_ComObjectTree">ComObjectTree</a>.<br />
            Can contain <a href="/OpenKNX/Kaenx-Creator/wiki/Version_Module#arguments">Arguments</a>
        </td>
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
        <th align="left">Number</th>
        <td>Will be displayed in the <a href="/OpenKNX/Kaenx-Creator/wiki/Other_ComObjectTree">ComObjectTree</a></td>
    </tr>
    <tr>
        <th align="left">Object Size</th>
        <td>You have to set the Object Size.<br />
        If you set a DataPointType it will be set automaticly.</td>
    </tr>
    <tr>
        <th align="left">Text</th>
        <td>
            Will be displayed in the <a href="/OpenKNX/Kaenx-Creator/wiki/Other_ComObjectTree">ComObjectTree</a>.<br />
            Can contain <a href="/OpenKNX/Kaenx-Creator/wiki/Version_Module#arguments">Arguments</a>
        </td>
    </tr>
    <tr>
        <th align="left">Text Parameter</th>
        <td>Select a <a href="/OpenKNX/Kaenx-Creator/wiki/Version_ParameterRef">ParameterRef</a> for the <a href="/OpenKNX/Kaenx-Creator/wiki/Dynamic_DynamicText">dynamic Text</a></td>
    </tr>
    <tr>
        <th align="left">UID</th>
        <td>This is an ID used only by the creation tool</td>
    </tr>
</table>

### Flags
Each ComObject has 6 Flags you can set and control it's behavior.  

|Flag|Description|
|---|---|
|Communication|This will enable all other Flags.<br/>If unchecked the ComObject will ignore all telegrams.|
|Read|ComObject can be read by the bus.<br/>It will therefor answer a GroupValueReadRequest.|
|Write|ComObject can be writted by the bus.<br/>It will therefor answer a GroupValueWriteRequest with an Ack and handle the received value.|
|Transmit|ComObject will send a GroupValueWriteRequest when the value has been set.|
|Update|ComObject will handle a GroupValueReadResponse and update it's value to it.<br/>(Example: Hearing GroupAddress for Status)|
|Read on Init|ComObject will send a GroupValueReadRequest when the device starts.|

Detailed Info can be found here:  
[Timberwolf Forum](https://forum.timberwolf.io/app.php/kb/viewarticle?a=122) (German)  
[Knx User Forum](https://knx-user-forum.de/forum/öffentlicher-bereich/knx-eib-forum/knx-einsteiger/1640400-hilfe-zu-ga-senden-datentyp-flags) (German)  
[Knx Blog](https://support.knx.org/hc/de/articles/115003188089-Flags) (German)  
[Knx Blog](https://support.knx.org/hc/en-us/articles/115003188089-Flags) (English)


XML Example
```XML
<ComObject Id="M-00FA_A-0207-23-E298_MD-1_O-2-0" Name="" Text="Switch {{argChan}}" Number="0" FunctionText="OnOff" ObjectSize="1 Bit" ReadFlag="Disabled" WriteFlag="Enabled" CommunicationFlag="Enabled" TransmitFlag="Disabled" UpdateFlag="Disabled" ReadOnInitFlag="Disabled" DatapointType="DPST-1-1" />
```
If Parameter is in Module add Attribute BaseNumber:
```Xml
<ComObject [...]  BaseNumber="M-00FA_A-0001-01-0000_MD-1_A-2"/>
```

## Let's go
If you unchecked "generate ComObjectRefs automaticly" start now with [ComObjectRefs](/OpenKNX/Kaenx-Creator/wiki/Version_ComObjectRef).  
Otherwise go next with [LoadProcedures](/OpenKNX/Kaenx-Creator/wiki/Version_LoadProcedure).