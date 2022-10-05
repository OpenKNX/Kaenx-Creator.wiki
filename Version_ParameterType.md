![Overview](/OpenKnx/Kaenx-Creator/wiki/Assets/ParameterType_Overview.JPG)  
This is the view where you can edit your ParameterTypes.  
A ParameterType describes what your Parameter is, how it will be displayed and its limits.

<table>
    <tr>
        <th>Property</th>
        <th>Description</th>
    </tr>
    <tr>
        <th align="left">Name</th>
        <td>Name of your ParameterType. Will be referenced by <a href="/OpenKNX/Kaenx-Creator/wiki/Version_Parameter">Parameter</a>.</td>
    </tr>
    <tr>
        <th align="left">Type</th>
        <td>Select a Type</td>
    </tr>
    <tr>
        <td></td>
        <td>
            Availible are:<br />
            <a href="/OpenKNX/Kaenx-Creator/wiki/Version_ParameterType#text">Text</a><br />
            <a href="/OpenKNX/Kaenx-Creator/wiki/Version_ParameterType#enum">Enum</a><br />
            <a href="/OpenKNX/Kaenx-Creator/wiki/Version_ParameterType#number">Number</a><br />
            <a href="/OpenKNX/Kaenx-Creator/wiki/Version_ParameterType#float">Float</a><br />
            <a href="/OpenKNX/Kaenx-Creator/wiki/Version_ParameterType#picture">Picture</a><br />
            <a href="/OpenKNX/Kaenx-Creator/wiki/Version_ParameterType#none">None</a><br />
            <a href="/OpenKNX/Kaenx-Creator/wiki/Version_ParameterType#ipaddress">IPAddress</a><br />
            <a href="/OpenKNX/Kaenx-Creator/wiki/Version_ParameterType#color">Color</a><br />
        </td>
    </tr>
    <tr>
        <th align="left">Manually size in bits</th>
        <td>For most Types the Tool can calculate the needed size automaticly. If you want to set it to a fixed value you can check the bix and enter it.</td>
    </tr>
</table>

## Parameter Types

### Text
![Text](/OpenKnx/Kaenx-Creator/wiki/Assets/ParameterType_Text.JPG)  
Size **have to** be dividable by 8.  
So a string with 10 characters will need size 80.  
This will also be the limit in ETS.

### Enum
![Text](/OpenKnx/Kaenx-Creator/wiki/Assets/ParameterType_EnumOptions.JPG)  
You can add new EnumItems with the **+** Button.  
Only the text from **Language** will be displayed in ETS.  
You can edit the translation by select one EnumItem.  
  
The display depends on how many EnumItems you have.  
This is how it will look in ETS if you have 2 options:  
![Text](/OpenKnx/Kaenx-Creator/wiki/Assets/ParameterType_Enum2.JPG)  
*Note:* At some point if your text is long in the options the options will be displayed vertically.  
  
This is how it will look in ETS if oyu have 3 or more options:  
![Text](/OpenKnx/Kaenx-Creator/wiki/Assets/ParameterType_Enum3.JPG)  

### Number
![Text](/OpenKnx/Kaenx-Creator/wiki/Assets/ParameterType_Enum3.JPG)  
Number has properties for min and max. The user can only enter a number between these.  
You can also add an increment. (Mostly used for Slider)  
So if you have increment=2 and min=1 the user can only enter:  
1, 3, 5, 7, 9, ...  
  
**UIHint** with UIHint you can change how it will be displayed:  
**None**  
![Text](/OpenKnx/Kaenx-Creator/wiki/Assets/ParameterType_NumberNone.JPG)  
The user can enter manually the number. He can also use buttons to increase or decrease the nummber.  
  
**Slider**  
![Text](/OpenKnx/Kaenx-Creator/wiki/Assets/ParameterType_NumberSlider.JPG)  
The user uses a slider to enter the number.  
Value is displayed above the slider.  
  
**Checkbox**  
![Text](/OpenKnx/Kaenx-Creator/wiki/Assets/ParameterType_NumberCheckbox.JPG)  
User can check=1 or uncheck=0 the checkbox.  
Min has to be 0 and Max has to be 1!

### Float
A float is the same like Number with the same UIHints.  
But here you can enter numbers like 1.3 or 44.2231  
Min, Max and Increment can be floats.  

### Picture
![Text](/OpenKnx/Kaenx-Creator/wiki/Assets/ParameterType_PictureOptions.JPG)  
Here you can select the Picture you added in the [Baggage](/OpenKnx/Kaenx-Creator/wiki/Baggages) Section.  
  
![Text](/OpenKnx/Kaenx-Creator/wiki/Assets/ParameterType_Picture.JPG)  
The Picture doesn't have a Suffixtext.  
It will maximise to the size of a textbox.  
If the Picture is smaller you can also add an alignment (Left, Center, Right). *not implemented yet*  

### None
This ParameterType won't be displayed.  
Can be used for assigns or default values in Unions.  
If you use this option you **have to** activate [PreETS4](/OpenKnx/Kaenx-Creator/wiki/Other_PreEts4).  

### IpAddress
![Text](/OpenKnx/Kaenx-Creator/wiki/Assets/ParameterType_IpAddressOptions.JPG)  
The AddressType can be:  
 - HostAddress (normal IP)
 - GatewayAddress
 - UnicastAddress
 - BroadcastAddress
 - MulticastAddress
 - SubnetMask

This has affects on the validation of the input.  
So the user can only enter valid Addresses.  
The size is always 32 bits (4 Bytes).  
IpAddress has no Suffix.

### Color
![Text](/OpenKnx/Kaenx-Creator/wiki/Assets/ParameterType_ColorOptions.JPG)  
You can specify the Color Space:
|Space|SizeInBits|
|---|---|
|RGB|24|
|RGB+W|32|
|HSV|24|
Color doesn't have a Suffix.  

## Let's go
Now we can create our first [Parameter](/OpenKnx/Kaenx-Creator/wiki/Version_Parameter) or a [Union](/OpenKnx/Kaenx-Creator/wiki/Version_Union).