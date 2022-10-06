![Overview](/OpenKnx/Kaenx-Creator/wiki/Assets/Dynamic_Sample1_ETS.JPG)  
A ParameterBlock groups [Parameter](/OpenKNX/Kaenx-Creator/wiki/Dynamic_Parameter).  
  
ParameterBlocks can be nested.  
![Overview](/OpenKnx/Kaenx-Creator/wiki/Assets/Dynamic_Sample2_ETS.JPG)  

In the Image above you can see that the ParameterBlock has a `-` on the left. Its for collapsing and unfolding the Channel.  
Let's see it in the Creator Tool:  
![Overview](/OpenKnx/Kaenx-Creator/wiki/Assets/Dynamic_Sample2.JPG)  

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
        <th align="left">Is InLine</th>
        <td>ParameterBlock won't be displayed in the left navigation</td>
    </tr>
    <tr>
        <th align="left">Layout</th>
        <td>
            <ul>
                <li>List (Default)</li>
                <li>Grid</li>
                <li>Table</li>
            </ul>
            Parameters in Grid/Table can use the Cell propertie to place them
        </td>
    </tr>
    <tr>
        <th align="left">Name</th>
        <td>For internal use only</td>
    </tr>
    <tr>
        <th align="left">Parameter Ref</th>
        <td>Select a <a href="/OpenKNX/Kaenx-Creator/wiki/Version_ParameterRef">ParameterRef</a> where the Text will be displayed.<br/>Can't be used with Text Parameter</td>
    </tr>
    <tr>
        <th align="left">Show in ComObjectTree</th>
        <td>ParameterBlock will group <a href="/OpenKNX/Kaenx-Creator/wiki/Dynamic_ComObject">ComObjects</a> in the <a href="/OpenKNX/Kaenx-Creator/wiki/Other_ComObjectTree">ComObjectTree</a></td> 
    </tr>
    <tr>
        <th align="left">Text</th>
        <td>Displayed Text</td>
    </tr>
    <tr>
        <th align="left">Text Parameter</th>
        <td>Select a <a href="/OpenKNX/Kaenx-Creator/wiki/Version_Parameter">Parameter</a> for the <a href="/OpenKNX/Kaenx-Creator/wiki/Dynamic_DynamicText">dynamic Text</a></td>
    </tr>
</table>

## Children
You can add following Items:
 - [ParameterBlock](/OpenKnx/Kaenx-Creator/wiki/Dynamic_ParameterBlock)
 - [Channel](/OpenKnx/Kaenx-Creator/wiki/Dynamic_Channel)
 - [Choose](/OpenKnx/Kaenx-Creator/wiki/Dynamic_Choose)
 - [Module](/OpenKnx/Kaenx-Creator/wiki/Dynamic_Module)
 - [Parameter](/OpenKnx/Kaenx-Creator/wiki/Dynamic_Parameter)
 - [ComObject](/OpenKnx/Kaenx-Creator/wiki/Dynamic_ComObject)
 - [Separator](/OpenKnx/Kaenx-Creator/wiki/Dynamic_Separator)
 - [Assign](/OpenKnx/Kaenx-Creator/wiki/Dynamic_Assign)
 - [Button](/OpenKnx/Kaenx-Creator/wiki/Dynamic_Button)