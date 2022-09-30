![Overview](/OpenKnx/Kaenx-Creator/wiki/Assets/Version_General.JPG)  
This is the view where you can edit all general information of your Version.

**Name:** For internal use only.  
**Text:** Will not be dispayes.  
**Version:** Versionnumber of your Version.
> The Unsigned Integer will be splittet in *HighNibble*.*LowNibble*
01 = V 0.1
10 = V 0.10
16 = V 1.0
18 = V 1.2
32 = V 2.0

**Replaces following Versions:** If you enter here an older Versionnumber the ETS will an *Update* button.
> Update means all parameters keep theyre configuration.
Otherwise the ETS will only display *Change* which overwrites all parameters with the default value.

**Text:** For internal use only.  
**Languages/Edit:** Here you can add new Languages or remove unused ones.  
**Default Language:** The default language in the application XML.  
**Generate ParameterRefs automaticly:** Ich you check this field [ParameterRefs](/OpenKnx/Kaenx-Creator/wiki/Version_ParameterRef) will be generated automaticly. So you dont have to worry about them. Each [Parameter](/OpenKnx/Kaenx-Creator/wiki/Version_ParameterRef) will have exactly one [Parameter](/OpenKnx/Kaenx-Creator/wiki/Version_ParameterRef).
> If you import an Application this option will be unchecked.

**Generate ComObjectRefs automaticly:** Same as above with [ComObjects](/OpenKnx/Kaenx-Creator/wiki/Version_ComObjectRef).  
**Activate Unions:** Check if you want to use Unions in your Version.  
> Unions can store multiple Parameters.  
Only **one** Parameter can be active at the same time in the Union.  
You can also select a default if no Parameter is active.

**Activate Modules:** Check if you want to use [Modules](/OpenKnx/Kaenx-Creator/wiki/Version_Module).  
**Activate Messages:** Check if you want to use [Messages](/OpenKnx/Kaenx-Creator/wiki/Version_Message).  
**Activate Help:** Check if you want to use [Helptexts](/OpenKnx/Kaenx-Creator/wiki/Version_Helptext).  
**Is PreETS4:** Use this if you want the ETS to handle your KnxProd like ETS3. (See [PreETS4](/OpenKnx/Kaenx-Creator/wiki/PreETS4))  
**Addresstable:** Specify the Addresstable
> View depends on [MaskVersion](/OpenKnx/Kaenx-Creator/wiki/Other_MaskVersion).
Memory and Offset is visible to Absoulte only.  


**Associationtable:** Specify the associationtable.
> View depends on [MaskVersion](/OpenKnx/Kaenx-Creator/wiki/Other_MaskVersion).
Memory and Offset is visible to Absoulte only. 

**ComObjecttable:** Specify comobjecttable.
> View depends on [MaskVersion](/OpenKnx/Kaenx-Creator/wiki/Other_MaskVersion).
Only visible for Absolute.  


## Let's go
Now we can create a [Memory](/OpenKnx/Kaenx-Creator/wiki/Version_Memory).