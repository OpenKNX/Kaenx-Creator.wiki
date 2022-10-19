![Overview](/OpenKNX/Kaenx-Creator/wiki/Assets/Application_Overview.JPG)  
This is the view where you can edit your Application.


<table>
    <tr>
        <th>Property</th>
        <th>Description</th>
    </tr>
    <tr>
        <th align="left">BCU</th>
        <td>Select your BCU Type</td>
    </tr>
    <tr>
        <td></td>
        <td>
            If you develope with OpenKNX and the stack from <a href="https://github.com/thelsing/knx">thelsing</a> you will have to use one of these:<br />
            TP -> MV-07B0<br />
            IP -> MV-57B0<br />
            RF -> MV-27B0<br />
            IP/TP -> MV-091A<br />
            TP/RF -> MV-2920
        </td>
    </tr>
    <tr>
        <th align="left">Name</th>
        <td>For internal use only</td>
    </tr>
    <tr>
        <th align="left">Number</th>
        <td>Has to be unique</td>
    </tr>
    <tr>
        <th></th>
        <td><b>Please note:</b> if you want to publish an OpenKNX device you have to reserve an application range. We use 0xA000 to 0xAFFF so we dont conflict with KNX Virtual devices. For more information look <a href="https://github.com/OpenKNX/OpenKNX/wiki/Information-about-KnxProd#applicationnumber">here</a>.</td>
    </tr>
</table>

After you selected your BCU/MaskVersion you will see the MemoryType (Relative or Absolute) and your LoadProcedureType (Default, Merged or Product).  
Before you can add a new Version you **must** select an BCU.  
And after you added one or more Versions you can't change the BCU anymore.
> If you want to change an old KnxProd to use it with [thelsing Stack](https://github.com/thelsing/knx) change the MaskVersion manually in the ae-manu file.
You will also have to delete all memories where no parameters are stored and change "Type" to 1.

## Open Version
![Version](/OpenKNX/Kaenx-Creator/wiki/Assets/Application_Version.JPG)  
To open a Version right click on it in the list and click "Open".  
Now you will see a new Tab at the top. 
You can edit your version there.

## Open ProdViewer
![Version](/OpenKNX/Kaenx-Creator/wiki/Assets/Application_ProdViewer.JPG)  
You can simply view your [dynamic](/OpenKNX/Kaenx-Creator/wiki/Dynamic_Home) Application in the [ProdViewer](/OpenKNX/Kaenx-Creator/wiki/Version_ProdViewer).  
So you don't have to import every little change in to ETS.  
Simply right-click on the Version and select "Open in ProdViewer".

## Let's go
Let's head over to our new created [ApplicationVersion](/OpenKNX/Kaenx-Creator/wiki/Version_General)