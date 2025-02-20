# Power Switches

# Power Switch
The basic On/Off switch can be confusing because the lever in the down position is connected or on, and up is disconnected or off.

Power switches have a text display but it is not accessible from FIN Lua.

|Properties|Purpose|Values|
|:---------|:------|:----|
|isSwitchOn|current switch status|true=on, false=off|
|isBridgeConnected|indicates cable connected to both sides|true=yes, false=no|
|isBridgeActive|indicates if Bridge is Active*|true=yes, false=no|

*The switch monitored by FIN indicated the bridge was active even when an upstream power switch was used to interrupt incoming power. It is unclear what additional information isBridgeActive provides. The indicator light remains green even when input power is interrupted.


### Code Sample

```lua
MySwitch = component.proxy(component.findComponent("Switch Nickname"))[1]

print("Switch is on?",MySwitch.isSwitchOn)
print("Bridge connected?",MySwitch.isBridgeConnected)
print("Bridge active?",MySwitch.isBridgeActive)

print("Turning off Switch")
MySwitch:setIsSwitchOn(false) --turn off Switch


print("Switch is on?",MySwitch.isSwitchOn)
print("Bridge connected?",MySwitch.isBridgeConnected)
print("Bridge active?",MySwitch.isBridgeActive)

MySwitch:setIsSwitchOn(true) --turn on Switch
```
### Output
```
Switch is on? true
Bridge connected? true
Bridge active? true
Turning off Switch
Switch is on? false
Bridge connected? true
Bridge active? false
```

# Priority Power Switch

|Properties|Purpose|Values|
|:---------|:------|:----|
|priority|priority group number|integer 0-8, 0=undefined|
|isSwitchOn|current switch status|true=on, false=off|
|isBridgeConnected|indicates cable connected to both sides|true=yes, false=no|
|isBridgeActive|indicates if Bridge is Active*|true=yes, false=no|

Priority Power Switches have no additional controls other than the priority property. The priority can be changed from FIN.

```lua
MySwitch = component.proxy(component.findComponent("Priority Power Switch Nickname"))[1]

print(MySwitch.priority) --started in undefined group, so value = 0
MySwitch.priority = 3
print(MySwitch.priority)
```

### Output
```
0
3
```