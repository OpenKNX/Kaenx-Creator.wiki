![Overview](/OpenKnx/Kaenx-Creator/wiki/Assets/Hardware_Overview.JPG)  
This is the view where you can edit the Catalog.xml.  

## General
**Name:** The name is for interal use only.  
**Serialnumber:** Has to be unique  
**Version:** If you update your Hardware.
> OpenKNX uses for every Device SerialNumber 1 and Version 1
> Since almost every Project runs on RP2040

**Bus Current:** How much current (mA) your Device needs on the KNX Bus.  
**Device has an Physical Address:** Every DIY-Device has an PA. (except PowerSupply)  
**Device is a Power Supply:** Is it a Power Supply?  
**Device is a Coupler:** Is it a coupler or router?  
**Device is IP Enabled:** Does it use KNXnetIP? (like Routers oder KNX-IP Devces)  
**Device has an Applicationprogram:** [Yes](/OpenKnx/Kaenx-Creator/wiki/Application) it has otherwise you wouldn't use my tool :wink:  
**Device has a second Applicationprogram:** This can be false in 99.9%

## Devices
![Devices](/OpenKnx/Kaenx-Creator/wiki/Assets/Hardware_Devices.JPG)
To add a new Device just select the last row and enter a new Name.  
Text and Description will be displayes on import an in the ETS Catalog.  
**Ordernumber:** Has to be unique. It has nothing to do with[PID_PROPERTY](/OpenKnx/Kaenx-Creator/wiki/Other_Properties)  
**Device is REG:** Check if your device can be mounted in a power distributor.

## Applications
![Devices](/OpenKnx/Kaenx-Creator/wiki/Assets/Hardware_Applications.JPG)  
Simply select an [Application](/OpenKnx/Kaenx-Creator/wiki/Application) which is supported by this Hardware.
> Versions can be selected when you [publish](/OpenKnx/Kaenx-Creator/wiki/Publish) your [Application](/OpenKnx/Kaenx-Creator/wiki/Application)

## Let's go
Now we can start adding an [Application](/OpenKnx/Kaenx-Creator/wiki/Application).