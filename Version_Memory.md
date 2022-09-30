![Overview](/OpenKnx/Kaenx-Creator/wiki/Assets/Memory_Relative.JPG)  
This is the view where you can edit memories.

|Property|Description|Hint|
|----|----|----|
|**Name**|For internal use only||
|**Address**|Start address of the memory|Only visible if [MaskVersion](/OpenKnx/Kaenx-Creator/wiki/Other_MaskVersion) uses Absolute|
|**Automaticly calculate size**|Check if creation tool will calculate size of the memory||
|**Size**|Enter manually size|  
|**Order Parameter/.. automaticly**|Check if creation tool will calculate positions of the parameters in this memory.|
|**Order automaticly even if they have an address**|Creation tool will overwrite old positions.|Check this to use every bit in imported KnxProds|
|**Offset**|Mostly 0. Specify offset for Memory|Only visible if [MaskVersion](/OpenKnx/Kaenx-Creator/wiki/Other_MaskVersion) uses Relative|

## Heatmap
![Overview](/OpenKnx/Kaenx-Creator/wiki/Assets/Memory_Heatmap.JPG)  
You can show how much of your memory is used and by what type. 
|Color|Used by|
|----|----|
|Gray|This Byte is not in your Memory Range|
|Green|Free|
|Red|[Parameter](/OpenKnx/Kaenx-Creator/wiki/Version_Parameter)|
|Yellow|[Parameter](/OpenKnx/Kaenx-Creator/wiki/Version_Parameter)  but with at least one free bit|
|Blue|Used by [Union](/OpenKnx/Kaenx-Creator/wiki/Version_Union)|
|Brown|ComObjectTable|
|Wine-Red|AssosiationTable|
|Pink|Used by AddressTable|

## Let's go
Now we can create our first [ParameterType](/OpenKnx/Kaenx-Creator/wiki/Version_ParameterType) .