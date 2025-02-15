# Overview
[FICSIT Networks (FIN)](https://ficsit.app/mod/FicsItNetworks) is a mod for the **Satisfactory** factory game by Coffee Stain Studios that adds computers programmed in Lua to monitor and control in-game factory processes. The mod also adds buildable devices to the game constructed at the crafting bench and equipment workshop or adding from the build menu.

In addition to reading data from machines, Lua code can be used to adjust machine settings, display data on vanilla signs as well as displays added to the game via the mod. FIN also allows playesr to design control panels with gauges, buttons, indicator lights, sliders, encoders, and knobs to remotely adjust factory processes. There are also indicator lights and speaker poles that play audio files to inform players of status.

The mod introduces a Network Manager hand-held device players use to inspect objects in the game by pointing at them. Doing so provides the UUID of the object and offers an opportunity to give the object a nickname.  This data is used in one of three ways to set up the proxies to game objects in Satisfactory. Each object has a variety of parameters and functions that are documented in-game in the Reflection Viewer also accessible using the Network Manager and at FIN's in-game Computer console.

# Networking Objects In The Game
Before anything can be done with FIN, you must build a computer and connect it to other machines in the game using Network Cable. The FIN Network Cable connects to the computer, network poles, and then to individual machines, containers, or other objects. For those having power connectors, the LAN cable typically attaches there. On objects that don't have power connectors, like containers, FIN adds a connector.  Start by building your computer, adding subcomponents, and connecting objects you wish to monitor or control using Network Cable and Network Poles.

# Accessing Game Objects in Lua Code
Game objects like machines, containers, fluid buffers, switches, signs, trains, and more can be accessed by setting up proxy variables in the Lua code, then reading or setting their values.

## Access by Object Classes
```lua 
-- multiple instances of the same class of game object can be placed in table for access
AllMyGPUs = {}
AllMyGPUs = computer.getPCIDevices(classes.GPUT1)

-- a single instance can be accessed by doing the same, but specifying the table offset after the parenthesis
MyScreen = component.proxy(component.findComponent(classes.Screen))[1]
```
## Access by UUID
The UUID is a universally unique ID assigned by the game to each item that can be viewed using the FIN Network Manager Tool. When viewing it looks like this:

![Nickname Example](https://github.com/dazimmermann/FIN-Samples/blob/main/images/Nickname-Example.png)

```lua
---accessing a single instance using the UUID obtained by selecting the object with the Network Manager tool
MyAwesomeSink = component.proxy("EA38687645A81246EF06EDAB275EE1362")
```

## Access by Nickname set using Network Manager Tool
To use this method, you must first use the Network Manager and click on the object, then type in a nickname.  Here we set the nickname to "Awesome Sink Nickname", then we can access the machine in Lua like this:

```lua
--accessing a single instance by the nickname CtrlRoomScreen
MyAwesomeSink = component.proxy(component.findComponent("Awesome Sink Nickname"))[1]
```

