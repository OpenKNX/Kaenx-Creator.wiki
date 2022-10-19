![Overview](/OpenKNX/Kaenx-Creator/wiki/Assets/ParameterType_Overview.JPG)  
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
            Availible types:<br />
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

```XML
<ParameterType Id="M-00FA_A-0001-01-0000_PT-text" Name="text">
    <TypeXXXXX />
</ParameterType>
```
ID: `M-{ManuID}_A-{AppNumber}-{AppVersion}-{AppHash**}_PT-{ParameterTypeName*}`  
\* Must be [Encoded](/OpenKNX/Kaenx-Creator/wiki/Other_Encoding)  
** Hash will be calculated at signation ([Publish](/OpenKNX/Kaenx-Creator/wiki/Publish)). Just leave it 0000

## Parameter Types

### Text
![Text](/OpenKNX/Kaenx-Creator/wiki/Assets/ParameterType_Text.JPG)  
Size **has to** be dividable by 8.  
So a string with 10 characters will need size 80.  
10 will also be the length limit in ETS.  

XML Example
```XML
<TypeText SizeInBit="80" />
```
------------
### Enum
![Text](/OpenKNX/Kaenx-Creator/wiki/Assets/ParameterType_EnumOptions.JPG)  
You can add new EnumItems with the `+` Button.  
Only the text from **Language** will be displayed in ETS.  
You can edit the translation by select one EnumItem.  
  
The visual type depends on how many EnumItems you have.  
This is how it will look in ETS if you have 2 options:  
![Text](/OpenKNX/Kaenx-Creator/wiki/Assets/ParameterType_Enum2.JPG)  
*Note:* At some point your options are to long horizontally so they will be displayed vertically.  
  
This is how it will look in ETS if you have 3 or more options:  
![Text](/OpenKNX/Kaenx-Creator/wiki/Assets/ParameterType_Enum3.JPG)  

XML Example
```XML
<TypeRestriction Base="Value" SizeInBit="8">
    <Enumeration Text="no feedback" Value="0" Id="M-00FA_A-0207-23-E298_PT-ParameterType.5FFeedback_EN-0" />
    <Enumeration Text="Info OnOff" Value="1" Id="M-00FA_A-0207-23-E298_PT-ParameterType.5FFeedback_EN-1" />
</TypeRestriction>
```
> Base sets where the Value comes from.
You can also set BinaryValue as Base and Attribute for each Enumeration.

------------
### Number
![Text](/OpenKNX/Kaenx-Creator/wiki/Assets/ParameterType_Number.JPG)  
Number has properties for min and max. The user can only enter a number between these.  
You can also add an increment. (Mostly used for Slider)  
So if you have increment=2 and min=1 the user can only enter:  
1, 3, 5, 7, 9, ...  
  
**UIHint** with UIHint you can change how it will be displayed:  
**None**  
![Text](/OpenKNX/Kaenx-Creator/wiki/Assets/ParameterType_NumberNone.JPG)  
The user can enter manually the number. He can also use buttons to increase or decrease the nummber.  
  
**Slider**  
![Text](/OpenKNX/Kaenx-Creator/wiki/Assets/ParameterType_NumberSlider.JPG)  
The user uses a slider to enter the number.  
Value is displayed above the slider.  
  
**Checkbox**  
![Text](/OpenKNX/Kaenx-Creator/wiki/Assets/ParameterType_NumberCheckbox.JPG)  
User can check=1 or uncheck=0 the checkbox.  
Min has to be 0 and Max has to be 1!

XML Example
```XML
<TypeNumber SizeInBit="8" Type="unsignedInt" minInclusive="0" maxInclusive="255" Increment="2" UIHint="None" />
```
-----------

### Float
A float is the same like Number with the same UIHints.  
But here you can enter numbers like 1.3 or 44.2231  
Min, Max and Increment can be floats.  

XML Example
```XML
<TypeFloat Encoding="DPT 9" minInclusive="-671088" maxInclusive="670760" Increment="0.5" />
```
-----------

### Picture
![Text](/OpenKNX/Kaenx-Creator/wiki/Assets/ParameterType_PictureOptions.JPG)  
Here you can select the Picture you added in the [Baggage](/OpenKNX/Kaenx-Creator/wiki/Baggages) Section.  
  
![Text](/OpenKNX/Kaenx-Creator/wiki/Assets/ParameterType_Picture.JPG)  
The Picture doesn't have a Suffixtext.  
It will maximise to the width of a textbox.  
If the Picture is smaller you can also add an alignment (Left, Center, Right). *not implemented yet*  

XML Example
```XML
<TypePicture RefId="M-00FA_BG--Symbol1.5FLüfter.2Epng" />
```
-----------

### None
This ParameterType won't be displayed.  
Can be used for assigns or default values in Unions.  
If you use this option you **have to** activate [PreETS4](/OpenKNX/Kaenx-Creator/wiki/Other_PreEts4).  

XML Example
```XML
<TypeNone />
```
-----------

### IpAddress
![Text](/OpenKNX/Kaenx-Creator/wiki/Assets/ParameterType_IpAddressOptions.JPG)  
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

XML Example
```XML
<TypeIPAddress AddressType="HostAddress" />
```
-----------

### Color
![Text](/OpenKNX/Kaenx-Creator/wiki/Assets/ParameterType_ColorOptions.JPG)  
You can specify the Color Space:
|Space|SizeInBits|
|---|---|
|RGB|24|
|RGB+W|32|
|HSV|24|
Color doesn't have a Suffix.  

XML Example
```XML
<TypeColor Space="RGB" />
```
-----------

## Let's go
Now we can create our first [Parameter](/OpenKNX/Kaenx-Creator/wiki/Version_Parameter) or a [Union](/OpenKNX/Kaenx-Creator/wiki/Version_Union).