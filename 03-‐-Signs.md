# Satisfactory Signs

The vanilla signs that are part of the base game can be connected with LAN cables. There is no visible connection point on signs, so the LAN cable will attach to the center spare of a sign on the back. None of the FIN GPUs or Display Drivers are required to write data to the vanilla game signs.

Once a connection is established with a sign, getPrefabSignData() can be used to read the signs current information. This object can be changed and written back to update sign using setPrefabSignData().

## Code Sample

```lua
--Click on the in-game sign with the Network Manager Tool and review Reflection for the appropriate class to use after the _classes_ in the code below
local statussign = component.proxy(component.findComponent(classes.Build_StandaloneWidgetSign_Small_C))[1]

signdata = statussign:getPrefabSignData() --gets the data on the sign
signdata:setTextElement("Name","Words You Want") --changes text
signdata:setIconElement("Icon",598) -- changes icon (numeric values. 598 is the checkmark, see link below for list of icon numbers)
signdata.foreground = {0,1,0,1} --RGBA, changes color (green, here)
statussign:setPrefabSignData(signdata) --put the signdata back which updates the sign
```
See this [Complete List of Satisfactory Icon Numbers](https://github.com/SyBozzDEV/Satisfactory-Icons/blob/main/icons/part-equipment.lua)

# FICSIT Networks Display
