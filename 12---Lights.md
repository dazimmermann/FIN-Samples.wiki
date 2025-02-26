# Lights
Standard lights all have the same properties and functions and can be directly controlled if attached to the LAN.

<img src="images/buildings/street-light_256.png" width="150"/> <img src="images/buildings/wall-mounted-flood-light_256.png" width="150" /> <img src="images/buildings/floodlight_256.png" 
width="150" /> <img src="images/buildings/ceiling-light_256.png" 
width="150" />

## Properties
|Property|Purpose|Values|
|:-------|:------|:-----|
|isLightEnabled|Standy switch is on/off|true=on, false=off|
|isTimeOfDayAware|Night mode|true=on, false=off|
|intensity|Brightness slider setting|0.0 (full off) - 1.0 (full on)|
|colorSlot|color slot is selected|0-6|

## Functions (requires : after object to call)
|Function|Purpose|
|:-------|:------|
|getColorFromSlot(<slotnumber>)|returns color from specified slot number|
|setColorFromSlot(<slotnumber>,<color>)|sets color in specified slot|

*the color returned and set is a table {r,g,b,a}


## Code Sample
```lua
MyLight = component.proxy(component.findComponent("Light Nickname"))[1]

print(MyLight.isLightEnabled) --true/false
print(MyLight.isTimeOfDayAware) -- true/false
print(MyLight.intensity) -- float value 0.0 - 1.0
print(MyLight.colorSlot) --currently selected color slot (0-6)

local color = MyLight:getColorFromSlot(MyLight.colorSlot) --get current color
print(color.r, color.g, color.b, color.a) --print individual RGB color levels
```
## Output
```
true --light is enabled
false --light is not time of day aware
1.0 --intensity is 100%
0 --color slot 0
1.0 1.0 1.0 1.0 --white
```

# Light Control Panel
<img src="images/buildings/lights-control-panel_256.png" width="150"/> 

The light control panel can be controlled in FIN Lua to change many attached lights at once.  It has the same properties as individual lights plus some of the properties of the power switch.

## Properties
|Property|Purpose|Values|
|:-------|:------|:-----|
|isLightEnabled|Standy switch is on/off|true=on, false=off|
|isTimeOfDayAware|Night mode|true=on, false=off|
|intensity|Brightness slider setting|0.0 (full off) - 1.0 (full on)|
|colorSlot|color slot is selected|0-6|
|isBridgeConnected|indicates cable connected to both sides|true=yes, false=no|
|isBridgeActive|indicates if Bridge is Active*|true=yes, false=no|

## Functions
|Function|Purpose|
|:-------|:------|
|setColorFromSlot(\<slotnumber\>,\<color\>)|sets color in specified slot|

*note there is no getColor() function for Light Control Panels

## Code Sample
```lua
MyLight = component.proxy(component.findComponent("Light Control Panel Nickname"))[1]
print(MyLight.isLightEnabled) --true/false
print(MyLight.isTimeOfDayAware) -- true/false
print(MyLight.intensity) --0-1
print(MyLight.colorSlot) --0-6

local newcolor = {0,1,0,1} --bright green
MyLight:setColorFromSlot(3,newcolor) --put the new color in slot 3
MyLight.colorSlot = 3 -- choose the slot you changed
```


