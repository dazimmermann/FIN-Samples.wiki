# Accessing Game Objects in Lua Code
Game objects like machines, containers, fluid buffers, switches, signs, trains, and more can be accessed by setting up proxy variables in the Lua code, then reading or setting their values.

You will need to make a FICSIT Networks Network Manager device in the Equipment Workshop, and add it to your hand-tools.

![FIN Network Manager Tool](https://github.com/dazimmermann/FIN-Samples/blob/main/images/Network-Manager-Tool.png)

*FIN Network Manager Tool*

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

