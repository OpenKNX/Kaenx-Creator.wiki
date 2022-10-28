![Overview](/OpenKNX/Kaenx-Creator/wiki/Assets/Dynamic_Sample1_ETS.JPG)  
A Channel groups [ParameterBlocks](/OpenKNX/Kaenx-Creator/wiki/Dynamic_ParameterBlock).  
Only the first Channel will be visible.  
Channels in Channels or Channels in [ParameterBlocks](/OpenKNX/Kaenx-Creator/wiki/Dynamic_ParameterBlock) will only be seen in the [ComObjectTree](/OpenKNX/Kaenx-Creator/wiki/Other_ComObjectTree).  
It's a good way to group [ComObjects](/OpenKNX/Kaenx-Creator/wiki/Dynamic_ComObject).    

In the Image above you can see that the Channel (with display text Channel) has a `-` on the left.  
Its for collapsing and unfolding the Channel.  
Let's see it in the Creator Tool:  
![Overview](/OpenKNX/Kaenx-Creator/wiki/Assets/Dynamic_Sample1.JPG)  

## Options
<table>
    <tr>
        <th>Property</th>
        <th>Description</th>
    </tr>
    <tr>
        <th align="left">Icon</th>
        <td>Select the <a href="/OpenKNX/Kaenx-Creator/wiki/Icons">Icon</a> which will be displayed on the left</td>
    </tr>
    <tr>
        <th align="left">Name</th>
        <td>For internal use only</td>
    </tr>
    <tr>
        <th align="left">Number</th>
        <td>Like the ID</td>
    </tr>
    <tr>
        <th align="left">Text</th>
        <td>Displayed Text</td>
    </tr>
    <tr>
        <th align="left">Text Parameter</th>
        <td>Select a <a href="/OpenKNX/Kaenx-Creator/wiki/Version_ParameterRef">ParameterRef</a> for the <a href="/OpenKNX/Kaenx-Creator/wiki/Dynamic_DynamicText">dynamic Text</a></td>
    </tr>
</table>

XML Example
```XML
<Channel Name="Generic" Text="" Number="0" Id="M-00FA_A-0001-01-000_CH-0">
    [...]
</Channel>
```

## Children
You can add following Items:
 - [ParameterBlock](/OpenKNX/Kaenx-Creator/wiki/Dynamic_ParameterBlock)
 - [Choose](/OpenKNX/Kaenx-Creator/wiki/Dynamic_Choose)
 - [Module](/OpenKNX/Kaenx-Creator/wiki/Dynamic_Module)
 - [ComObject](/OpenKNX/Kaenx-Creator/wiki/Dynamic_ComObject)