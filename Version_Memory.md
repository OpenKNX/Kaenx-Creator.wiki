![Overview](/OpenKNX/Kaenx-Creator/wiki/Assets/Memory_Relative.JPG)  
This is the view where you can edit memories.

<table>
    <tr>
        <th>Property</th>
        <th>Description</th>
    </tr>
    <tr>
        <th align="left">Address</th>
        <td>Start address of the memory</td>
    </tr>
    <tr>
        <td></td>
        <td>
            Only visible if <a href="/OpenKNX/Kaenx-Creator/wiki/Other_MaskVersion">MaskVersion</a> uses Absolute
        </td>
    </tr>
    <tr>
        <th align="left">Automaticly calculate size</th>
        <td>Check if creation tool will calculate size of the memory</td>
    </tr>
    <tr>
        <th align="left">Offset</th>
        <td>Mostly 0. Specify offset for Memory</td>
    </tr>
    <tr>
        <th></th>
        <td>Only visible if <a href="/OpenKNX/Kaenx-Creator/wiki/Other_MaskVersion">MaskVersion</a> uses Relative</td>
    </tr>
    <tr>
        <th align="left">Order Parameter/.. automaticly</th>
        <td>Check if creation tool will calculate positions of the parameters in this memory</td>
    </tr>
    <tr>
        <th align="left">Order automaticly even if they have an address</th>
        <td>Creation tool will overwrite old positions. Check this to use every bit in imported KnxProds</td>
    </tr>
    <tr>
        <th align="left">Name</th>
        <td>For internal use only</td>
    </tr>
    <tr>
        <th align="left">Size</th>
        <td>Enter size manually</td>
    </tr>
</table>

## Heatmap
![Overview](/OpenKNX/Kaenx-Creator/wiki/Assets/Memory_Heatmap.JPG)  
You can show how much of your memory is used and by what type. 
|Color|Used by|
|----|----|
|Blue|Used by [Union](/OpenKNX/Kaenx-Creator/wiki/Version_Union)|
|Brown|ComObjectTable|
|Gray|This Byte is not in your Memory Range|
|Green|Free|
|Red|[Parameter](/OpenKNX/Kaenx-Creator/wiki/Version_Parameter)|
|Pink|Used by AddressTable|
|Wine-Red|AssosiationTable|
|Yellow|[Parameter](/OpenKNX/Kaenx-Creator/wiki/Version_Parameter)  but with at least one free bit|


XML Example
```XML
<Code>
    <RelativeSegment Id="M-00FA_A-0001-01-0000_RS-04-00000" Name="" Size="256" LoadStateMachine="4" Offset="0" />
    <AbsoluteSegment Id="M-00FA_A-0001-01-0000_AS-4000" Size="256" Address="16384" />
</Code>
```

## Let's go
Now we can create our first [ParameterType](/OpenKNX/Kaenx-Creator/wiki/Version_ParameterType).