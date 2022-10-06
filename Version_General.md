![Overview](/OpenKNX/Kaenx-Creator/wiki/Assets/Version_General.JPG)  
This is the view where you can edit all general information of your Version.

<table>
    <tr>
        <th>Property</th>
        <th>Description</th>
    </tr>
    <tr>
        <th align="left">Activate Help</th>
        <td>Check if you want to use <a href="/OpenKNX/Kaenx-Creator/wiki/Version_Helptext">Helptexts</a></td>
    </tr>
    <tr>
        <td></td>
        <td>
            <a href="/OpenKNX/Kaenx-Creator/wiki/Version_Union">Unions</a> can store multiple <a href="/OpenKNX/Kaenx-Creator/wiki/Version_Parameter">Parameters</a>. Only <b>one</b> <a href="/OpenKNX/Kaenx-Creator/wiki/Version_Parameter">Parameter</a> can be active at the same time in the <a href="/OpenKNX/Kaenx-Creator/wiki/Version_Union">Union</a>. You can also select a default if no <a href="/OpenKNX/Kaenx-Creator/wiki/Version_Parameter">Parameter</a> is active.
        </td>
    </tr>
    <tr>
        <th align="left">Activate Messages</th>
        <td>Check if you want to use <a href="/OpenKNX/Kaenx-Creator/wiki/Version_Messages">Messages</a></td>
    </tr>
    <tr>
        <th align="left">Activate Modules</th>
        <td>Check if you want to use <a href="/OpenKNX/Kaenx-Creator/wiki/Version_Module">Modules</a></td>
    </tr>
    <tr>
        <th align="left">Activate Unions</th>
        <td>Check if you want to use <a href="/OpenKNX/Kaenx-Creator/wiki/Version_Union">Union</a> in your Version</td>
    </tr>
    <tr>
        <th align="left">Addresstable</th>
        <td>Specify the Addresstable</td>
    </tr>
    <tr>
        <th align="left">Associationtable</th>
        <td>Specify the associationtable</td>
    </tr>
    <tr>
        <th align="left">ComObjecttable</th>
        <td>Specify comobjecttable</td>
    </tr>
    <tr>
        <td></td>
        <td>
            View depends on <a href="/OpenKNX/Kaenx-Creator/wiki/Other_MaskVersion">MaskVersion</a>.<br />
            Memory and Offset is visible to Absoulte only.<br />
            Offset is visivle to Relative only.
        </td>
    </tr>
    <tr>
        <th align="left">Default Language</th>
        <td>The default language in the application XML</td>
    </tr>
    <tr>
        <th align="left">Generate ParameterRefs automaticly</th>
        <td>If you check this field <a href="/OpenKNX/Kaenx-Creator/wiki/Version_ParameterRef">ParameterRefs</a> will be generated automaticly.</td>
    </tr>
    <tr>
        <td></td>
        <td>
            So you dont have to worry about them. Each <a href="/OpenKNX/Kaenx-Creator/wiki/Version_Parameter">Parameter</a> will have exactly one <a href="/OpenKNX/Kaenx-Creator/wiki/Version_ParameterRef">ParameterRef</a>. If you import an Application this option will be unchecked.
        </td>
    </tr>
    <tr>
        <th align="left">Generate ComObjectRefs automaticly</th>
        <td>Same as above with <a href="/OpenKNX/Kaenx-Creator/wiki/Version_ComObjectRef">ComObjectRef</a></td>
    </tr>
    <tr>
        <th align="left">Is PreETS4</th>
        <td>Use this if you want the ETS to handle your KnxProd like ETS3. (See <a href="/OpenKNX/Kaenx-Creator/wiki/Other_PreETS4">PreETS4</a>)</td>
    </tr>
    <tr>
        <th align="left">Languages/Edit</th>
        <td>Here you can add new Languages or remove unused ones</td>
    </tr>
    <tr>
        <th align="left">Name</th>
        <td>For internal use only</td>
    </tr>
    <tr>
        <th align="left">Replaces following Versions</th>
        <td>If you enter here an older Versionnumber the ETS will an <i>Update</i> button.</td>
    </tr>
    <tr>
        <td></td>
        <td>
            Update means all parameters keep theyre configuration. Otherwise the ETS will only display *Change* which overwrites all parameters with the default value
        </td>
    </tr>
    <tr>
        <th align="left">Text</th>
        <td>Will not be dispayed</td>
    </tr>
    <tr>
        <th align="left">Version</th>
        <td>Versionnumber of your Version|</td>
    </tr>
    <tr>
        <td></td>
        <td>
            The Unsigned Integer will be splittet in <i>HighNibble</i>.<i>LowNibble</i><br />
            01 = V 0.1<br />
            16 = V 1.0
        </td>
    </tr>
</table>​

## Let's go
Now we can create a [Memory](/OpenKNX/Kaenx-Creator/wiki/Version_Memory).