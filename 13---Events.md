# Events

FICSIT Networks supports monitoring of events that occur on both vanilla and FICSIT Networks game objects. As a FIN developer, you will listen to these objects (the senders of the events) and then take action in code known as an event handler depending on which event has occurred.

You must instruct the FIN computer to listen for these events from particular objects. As events being listened for occur, they are queued with information about what object triggered the event and what event occurred.

To access events, developers ask for an event to be pulled from the event queue after which if/then statements (a handler) runs code to respond appropriately.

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
|Codeable Splitter/Merger|ItemOutputted|An item has been outputted at the output(s)|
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

--these steps only have to be done once
event.ignoreAll() --ignore all objects to stop new events from entering queue
event.clear() --clear all events from the queue
event.listen(MyHTE) --set up a new listener to the Hyper Tube Entrance

--now that events can arrive, we enter a loop to pull them and handle them
while true do
    local e, s, arg1 = event.pull(0.5) --pull any events
    if (s == MyHTE) then --verify the event is from the Hyper Tube Entrance
        if (e == "PlayerEntered") then -- if entering
          MyInd:setColor(0,1,0,1) --green
        elseif (e == "PlayerExited") then -- if exiting
          MyInd:setColor(1,0,0,1) --red
        end
    end
end
```
# Event Filters

Read more about [Event Filters](https://docs.ficsit.app/ficsit-networks/latest/lua/Events.html#_event_filters)