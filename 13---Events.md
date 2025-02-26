# Events

FICSIT Networks supports monitoring of events that occur on both vanilla and FICSIT Networks game objects. FIN developers listen to these objects (the senders of the events) and then take action depending on which event has occurred.

The Events are queued with information about what object sent the message and what event occurred so that actions can be taken in order. Each event is pulled from the event queue and analyzed with if/then statements that run code to respond appropriately.

Not every object that can send events may be relevant to the program and the queue is limited to 250 events. For this reason, listen() should only be set for relevant objects.

Some event examples include:

|Object|Event|Description|
|:------------|:-----------|:----------------|
|**Vanilla Game Objects**|||
|Hyper Tube Entrance|PlayerEntered|A player has entered the hyper tube entrance|
|Hyper Tube Entrance|PlayerExited|A player has exited the hyper tube entrance|
|Train|SelfDrivingUpdate|Train self-driving updated|
|Train Station|StartDocking|Docking has been started|
|Train Station|FinishtDocking|Docking has been finished|
|Train Station|CancelDocking|Player canceled docking|
|All production buildings|ProductionChanged|Production state of the building changed|
|**FICSIT Networks Objects**|||
|Control panel switches & buttons|Trigger|User has interacted with the switch/button|
|Codeable Splitter/Merger|ItemRequest|An item has arrived at the input(s)|
|Network Interface Card|NetworkMessage|A network message was received|
|GPU_T1|ScreenSizeChanged|width or height changed|
|GPU_T1|OnMouseUp|Button released w/ Mouse XY and button|
|GPU_T1|OnMouseMove|Mouse XY and button pressed|
|GPU_T1|OnMouseDown|Button pressed w/ Mouse XY and button|
|GPU_T1|OnKeyUp|Keyboard released|
|GPU_T1|OnKeyDown|Keyboard pressed|
|GPU_T1|OnKeyChar|Character and button ID for single key|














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