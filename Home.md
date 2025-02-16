# Overview
[FICSIT Networks (FIN)](https://ficsit.app/mod/FicsItNetworks) is a mod for the **Satisfactory** factory game by Coffee Stain Studios that adds computers programmed in Lua to monitor and control in-game factory processes. The mod also adds buildable devices to the game constructed at the crafting bench and equipment workshop or adding from the build menu.

In addition to reading data from machines, Lua code can be used to adjust machine settings, display data on vanilla signs as well as displays added to the game via the mod. FIN also allows playesr to design control panels with gauges, buttons, indicator lights, sliders, encoders, and knobs to remotely adjust factory processes. There are also indicator lights and speaker poles that play audio files to inform players of status.

The mod introduces a Network Manager hand-held device players use to inspect objects in the game by pointing at them. Doing so provides the UUID of the object and offers an opportunity to give the object a nickname.  This data is used in one of three ways to set up the proxies to game objects in Satisfactory. Each object has a variety of parameters and functions that are documented in-game in the Reflection Viewer also accessible using the Network Manager and at FIN's in-game Computer console.

# Networking Objects In The Game
Before anything can be done with FIN, you must build a computer and connect it to other machines in the game using Network Cable. The FIN Network Cable connects to the computer, network poles, and then to individual machines, containers, or other objects. For those having power connectors, the LAN cable typically attaches there. On objects that don't have power connectors, like containers, FIN adds a connector.  Start by building your computer, adding subcomponents, and connecting objects you wish to monitor or control using Network Cable and Network Poles.

# Accessing Game Objects in Lua Code
Game objects like machines, containers, fluid buffers, switches, signs, trains, and more can be accessed by setting up proxy variables in the Lua code, then reading or setting their values.
