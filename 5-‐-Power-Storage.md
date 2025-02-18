# Power vs Energy
Before diving into code examples, it is important to understand the difference between power and energy. Power is an instantaneous rate of use and is expressed as Megawatts (MW) in the game.  Energy is an amount of power stored or used over time and so represents accumulated power and is expressed as Megawatt-Hours (MWh) or MW * hours. 0.5 MW for 2 hours is 0.5*2 = 1 MWh.

# Power Storage Units

Power Storage units have maximum capacity of 100MWh of energy. Technically speaking, Power Storage should probably be called **Energy** Storage in the game. The stored energy can be dispensed at different rates of MW.

By comparison, an Industrial Fluid Buffer can hold 2400m³ of fluid. It can leave the tank at 300m³/min through a MK1 pipe and take 8 minutes to empty, or 600m³/min with a MK2 pipe and take 4 minutes to empty. If the machines consuming fluid only need 150m³/min, it will take 16 minutes to empty.

Like fluids, energy is a total capacity, and power is the rate of consumption. If 100MW of power demand is placed on a single 100 MWh Power Storage unit, it will take one hour to discharge.

_100MWh / 100MW = 1 hour_

If the power demand is instead doubled to 200MW, then it will last half as long. 

_100MWh / 200MW = 0.5 hours_

Filling Power Storage works the same way but in reverse, accumulating energy at a maximum rate of 100MW. A 100MWh Power Storage unit will fill in 1 hour if given a full 100MW, but will take 2 hours if only 50MW of spare energy generation is available.

>NOTE: Multiple Power Storage units can operate in unison to offer expanded capacity, and the user interface reports percentage time to charge for both an individual unit and for all units on the grid, collectively.  The properties documented here are only reporting one individual Power Storage unit's status. Each unit must be on the LAN or there may be other methods by scanning the power grid connections to find and report on Power Storage units collectively.

# Power Storage Properties

Power Storage units provide a number of useful properties you can read to determine what is happening.  Key elements include:

|Properties|Purpose|Units|
|:---------|:------|:----|
|powerStore|energy stored|MWh|
|powerCapacity|Maximum energy stored (always 100MWh)|MWh|
|powerStorePercent|decimal percentage (0.10 = 10%) of powerStore/powerCapacity|decimal %|
|powerIn|Instantaneous power incoming (charging), max 100MW|MW|
|powerOut|Instantaneous power outgoing (discharging)|MW|
|timeUntilFull|time until reaches 100% charge|seconds
|timeUntilEmpty|time until reaches 0% charge|seconds|
|batteryStatus|integer|see table below|  

### Code Sample
```lua
MyPS = component.proxy(component.findComponent("Power Storage Nickname"))[1]
print(MyPS.powerStore, MyPS.powerCapacity, MyPS.powerStorePercent)
print(MyPS.powerIn, MyPS.timeUntilFull, MyPS.powerOut, MyPS.timeUntilEmpty, MyPS.batteryStatus)
```

### Output
```
10.021575927734  100.0   0.1002157628562

100.0 3230.796875 0.0 inf 3
```
The first line of output indicates 10.02MWh stored, a 100.0 MWh capacity, and 10.02% charged.

The second line shows 100MW power in, 3230.79 seconds until full, 0.0MW power output, infinite time until drained, and batteryStatus of 3.

When fully discharged, the Power Storage reports its timeUntilEmpty as -nan(ind)

## Power Storage Battery Status

|Status Code|Meaning|
|:----:|:----|
|0|No connection|
|1|Fully Discharged|
|2|Fully Charged|
|3|Charging|
|4|Discharging|

The *timeUntilFull* and *timeUntilEmpty* properties cannot both have values simultaneously since the Power Storage is either charging or discharging. The time is reported in seconds.

Here a handy function to convert seconds to a time string for display. It handles values that are not a nmber or infinity because those can be outputs from *timeUntilFull* or *timeUntilEmpty*.
### Sample Code
```lua
--charge/discharge cannot occur simultaneously. When the opposite is happening,
--time to charge is infinite. When fully discharged, there is a Not a Number 
--indivisible [nan(ind)] not handled by the game or FIN.

function SecToString(seconds)  
    --handle edge conditions and return displayable text
    if tostring(seconds) == "-nan(ind)" or tostring(seconds) == "inf" then
        return "--:--:--"
    end
    local hrs = math.floor((seconds % 86400)/3600)
    local min = math.floor((seconds % 3600)/60)
    local sec = math.floor(seconds % 60)
    return string.format("%02d:%02d:%02d",hrs,min,sec) 
end

--Power Storage has 57:13 before full at the time of run
print(SecToString(3599))
print("Until Full: ",SecToString(MyPS.timeUntilFull))
print("Until Empty:",SecToString(MyPS.timeUntilEmpty)) -- inf
```
### Output
```
00:59:59
Until Full:  00:57:23
Until Empty: --:--:--
```
