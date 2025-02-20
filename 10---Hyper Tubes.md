# Hyper Tubes

Hyper Tube Entrances can be attached to the LAN. The Reflect documentation shows they inherit a standby property, but it has no effect on them. Power must be turned off with a switch.

Although functions exist to alter setPotential() and setProductionBoost(), setting values above or below 1.0 do not alter the speed of the player through the entrance. In other words, you can't build a hyper tube cannon by altering the potential or production boost in FIN.

## Triggers
There are two triggers that can be monitored called PlayerEntered() and PlayerExited()

|Trigger |Purpose |
|:------|:--------|
|PlayerEntered()|Fires when player enters the Hyper Tube Entrance|
|PlayerExited()|Fires when player exits the Hyper Tube Entrance | 

## Code Sample
Here's a code sample of the event triggers in action which changes the color of an indicator pole according to entry vs exit. 

```lua
MyHTE = component.proxy(component.findComponent("Hyper Tube Nickname"))[1]
MyInd = component.proxy(component.findComponent("Indicator Pole Nickname"))[1]

MyInd:setColor(1,1,1,1) --sets indicator pole color to white

event.ignoreAll() --ignore all events
event.clear() --clear all event listeners
event.listen(MyHTE) --set up a listener to the Hyper Tube Entrance

while true do --loop endlessly until manually stopped
    local e, s, arg1 = event.pull(0) --pull any events
    if (s == MyHTE) then --verify the event is from the Hyper Tube Entrance
        if (e == "PlayerEntered") then -- if entering
          MyInd:setColor(0,1,0,1) --green
        elseif (e == "PlayerExited") then -- if exiting
          MyInd:setColor(1,0,0,1) --red
        end
    end
end
```

