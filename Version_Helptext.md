![Overview](/OpenKNX/Kaenx-Creator/wiki/Assets/Helptext_Overview.JPG)  
This is the view where you can edit your Helptexts.  
The user can edit helptext which will be displayed in the ets when the user clicks on the [Parameter](/OpenKNX/Kaenx-Creator/wiki/Dynamic_Parameter).  

<table>
    <tr>
        <th>Property</th>
        <th>Description</th>
    </tr>
    <tr>
        <th align="left">Name</th>
        <td>For internal use only</td>
    </tr>
    <tr>
        <th align="left">Text</th>
        <td>Add the Text you want to display. A small part of Markdown is supported.</td>
    </tr>
    <tr>
        <th align="left">Edit Helptext</th>
        <td>You will have to select a text element above which you can edit in this textbox.</td>
    </tr>
    <tr>
        <th align="left">Preview Helptext</th>
        <td>This is a preview about how it could look. Please notice not evey Markdown element is supported by ETS.</td>
    </tr>
</table>

## Markdown
Following elements are supported by ETS:
```
**bold**
*italic*
***bold and italic**

separator, horizontal line
***

# Header 1
## Header 2
### Header 3
#### Header 4

List (list elements requires a leading blank line and a space between * and text):

* list item 1
* list item 2
* list item 3
```
> **Note:** Add a new line between list header and items.  

![Overview](/OpenKNX/Kaenx-Creator/wiki/Assets/Helptext_ETS.JPG)  

## XML

These texts won't be store in the xml.  
Each Helptext will be saved as txt file in a zip which is referenced by the Application Attribute `ContextHelpFile`.  
  
If you export to namespace >= 20 the zip will be added as [Baggage](/OpenKNX/Kaenx-Creator/wiki/Baggages) and the BaggageId is the value for `ContextHelpFile`.  
If you export to namespace == 14 only the filename is the value for `ContextHelpFile`.

## Let's go
If you unchecked "generate ParameterRefs automaticly" start now with [ParameterRefs](/OpenKNX/Kaenx-Creator/wiki/Version_ParameterRef).  
Otherwise go next with [ComObjects](/OpenKNX/Kaenx-Creator/wiki/Version_ComObject).