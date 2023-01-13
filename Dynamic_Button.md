![Overview](/OpenKNX/Kaenx-Creator/wiki/Assets/Dynamic_Button.JPG)  
A Button gives you the ability to read or set a [Parameter](/OpenKNX/Kaenx-Creator/wiki/Version_ParameterRef).  
You can also communicate with the device read/write memory/property and set the progressbar in the ActionsView of the ETS. 

## Options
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
            In most cases None or Default
        </td>
    </tr>
    <tr>
        <th align="left">Cell</th>
        <td>Row and Column if <a href="/OpenKNX/Kaenx-Creator/wiki/Dynamic_ParameterBlock">ParameterBlock</a> Layout is Grid/Table</td>
    </tr>
    <tr>
        <th align="left">Conectiontype</th>
        <td>
            <ul>
                <li>Default (Offline)</li>
                <li>Offline - No connection to KNX-Bus</li>
                <li>ConnectionLess - Connection to KNX-Bus but only broadcast</li>
                <li>ConnectionOriented - Direct connection to a device</li>
            </ul>
            Parameter progress
        </td>
    </tr>
    <tr>
        <th align="left">EventHandler Parameter</th>
        <td>This is the 'context' parameter in the function. Encode as JSON.</td>
    </tr>
    <tr>
        <th align="left">Icon</th>
        <td><b>Not implemented yet</b>Select the <a href="/OpenKNX/Kaenx-Creator/wiki/Icons">Icon</a> which will be displayed on the left</td>
    </tr>
    <tr>
        <th align="left">Name</th>
        <td>For internal use only. The function in the Script-Section will be named like this.</td>
    </tr>
    <tr>
        <th align="left">Text</th>
        <td>Displayed Text</td>
    </tr>
    <tr>
        <th align="left">Text Parameter</th>
        <td><b>Not implemented yet</b>Select a <a href="/OpenKNX/Kaenx-Creator/wiki/Version_Parameter">Parameter</a> for the <a href="/OpenKNX/Kaenx-Creator/wiki/Dynamic_DynamicText">dynamic Text</a></td>
    </tr>
</table>

## Function
The button will trigger the function which will you can edit at the bottom.  
The function has three parameters. With them you can access Parameters from the ETS or connect to the selected device.  
```javascript
function buttonXXXX(device, online, progress, context) {
    //your code here
    var para = device.getParameterById("P-1_R-1");
    para.value = "1";
}
```

### Parameter device
This object gives access to the device instance data.  
It has following Methods:
|Method|Description|Returns|
|---|---|---|
|getMessage(number)|Get a [Message](/OpenKNX/Kaenx-Creator/wiki/Version_Message) by it's Id|string|
|getParameterById(string)|**ETS5 only** Get a [ParameterRef](/OpenKNX/Kaenx-Creator/wiki/Version_ParameterRef) by using it's id like `P-1_R-1`|[ParameterObject](#parameterobject)|
|getParameterById(number)|**ETS6 only** Get a [ParameterRef](/OpenKNX/Kaenx-Creator/wiki/Version_ParameterRef) by using it's id like `??` (don't know how it works)|[ParameterObject](#parameterobject)|
|getParameterbyName(string)|Get a [ParameterRef](/OpenKNX/Kaenx-Creator/wiki/Version_ParameterRef) by using it's Name Attribute|[ParameterObject](#parameterobject)|

### Parameter online
This object gives you access to the physical device.  
You can read/write in Memory/Properties.  
|Method|Description|Returns|
|---|---|---|
|connect()|Connects to the device|-|
|disconnect()|Disconnects from the device|-|
|readDeviceDescriptor()|Read [MaskVersion](/OpenKNX/Kaenx-Creator/wiki/Other_MaskVersion)|Number|
|readFunctionProperty(objidx, propid, data)|Reads the state of a function property|Byte Array|
|invokeFunctionProperty(ibjidx, propid, data)|Execute a function property|Byte Array|
|readProperty(objidx, propid, propType, startElement, count)|Reads the value of a data property|Byte Array|
|writeProperty(objidx, propid, propType, startElement, count, data, verify)|Write the value of a data property|-|
|readMemory(startaddr, size)|Read from the device memory|Byte Array|
|writeMemory(startaddr, data, verify)|Write to the device memory|-|
|readUserMemory(startaddr, size)|Read from the device user memoy|Byte Array|
|writeUserMemory(startaddr, data, verify)|Write to the device user memory|-|
|restart()|Restart the device|-|

### Parameter progress
This objects gives you access to the progress in the ActionView in the ETS.  
You can set the progressbar and the text.
|Method|Description|Returns|
|---|---|---|
|setProgress(percent)|0 = hidden ; <0 = interminate;>= 0 = show progress|-|
|setText(text)|Sets the displayed text with the progressbar|-|
|isCanceled()|Returns true if the action ist canceled by the user|Bool|

### Parameter context
This object was defined by you with the `EventHandler Parameter`.  
The JSON will be parsed and is accessable as an object.  
For example with `{ Factor = 2 }`:
```Javascript
var value = 15;
var doubled = value * context.Factor;
```


### ParameterObject
With the ParameterObject you can change the value of it or read some properties.  
|Property|Type|Description|Acces|
|---|---|---|---|
|isActive|bool|Gets the current activity state of the device parameter after evaluation of the choose/when conditions|read-only|
|name|string|Gets the ParameterRef Name|read-only|
|parameterRefId|string|Gets the full ParameterRef ID|read-only|
|value|see list below|Gets or sets the current parameter value|read-write|

|ParameterType|Value Type|
|---|---|
|Number|Number|
|Restriction|Number/String|
|Text|String|
|Float|Number|
|Time|Number|
|Date|String (yyyy-mm-dd)|
|IPAddress|String|
|Color|Number (as RGB value)|
|RawData|Array or Uint8Array|
>None and Picture are not listed because they have no value.
