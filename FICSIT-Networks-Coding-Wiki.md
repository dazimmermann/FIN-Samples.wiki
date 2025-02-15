# Overview
FICSIT Networks (FIN) is a mod for the **Satisfactory** factory game that adds computers programmed in Lua to monitor and control in-game factory processes. The mod also adds buildable devices to the game constructed at the crafting bench and equipment workshop or adding from the build menu.

In addition to reading data from machines, Lua code can be used to adjust machine settings, display data on vanilla signs as well as displays added to the game via the mod. FIN also allows playesr to design control panels with gauges, buttons, indicator lights, sliders, encoders, and knobs to remotely adjust factory processes. There are also indicator lights and speaker poles that play audio files to inform players of status.

The mod introduces a Network Manager hand-held device players use to inspect objects in the game by pointing at them. Doing so provides the UUID of the object and offers an opportunity to give the object a nickname.  This data is used in one of three ways to set up the proxies to game objects in Satisfactory. Each object has a variety of parameters and functions that are documented in-game in the Reflection Viewer also accessible using the Network Manager and at FIN's in-game Computer console.

# Accessing Game Objects
Game objects like machines, containers, fluid buffers, switches, signs, trains, and more can be accessed by setting up proxy variables in the Lua code, then reading or setting their values.







## Access by Object Classes
```lua 
---accessing a vanilla sign using the classes method, most generalized method
local statussign = component.proxy(component.findComponent(classes.Build_StandaloneWidgetSign_Large_C))[1]
```

## Access by UUID
```lua
---accessing a  using the UUID, specific to one item in the game
local controlpanel = component.proxy("6DBDCA864CC1B930E0B2C8A7F2379E12")
```

## Access by Nickname
```lua
--accessing 
```
