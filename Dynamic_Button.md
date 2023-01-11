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