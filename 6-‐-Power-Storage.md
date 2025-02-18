# Power vs Energy
Before diving into code examples, it is important to understand the difference between power and energy. Power is an instantaneous rate of use and is expressed as Megawatts (MW) in the game.  Energy is an amount of power stored or used over time and so represents accumulated power and is expressed as Megawatt-Hours (MWh) or MW * hours. 0.5 MW for 2 hours is 0.5*2 = 1 MWh.

# Power Storage Units

Power Storage units have maximum capacity of 100MWh of energy. Technically speaking, Power Storage should probably be called **Energy** Storage in the game. The stored energy can be dispensed at different rates of MW.

By comparison, an Industrial Fluid Buffer can hold 2400m³ of fluid. It can leave the tank at 300m³/min through a MK1 pipe and take 8 minutes to empty, or 600m³/min with a MK2 pipe and take 4 minutes to empty. If the machines consuming fluid only need 150m³/min, it will take 16 minutes to empty.

Like fluids, energy is a total capacity, and power is the rate of consumption. If 100MW of power demand is placed on a single 100 MWh Power Storage unit, it will take one hour to discharge.

_100MWh / 100MW = 1 hour_

If the power demand is reduced to 50MW, then 100MWh will last twice as long.  

_100MWh / 50MW = 2 hours_

If the power demand is instead doubled to 200MW, then it will last half as long. 

_100MWh / 200MW = 0.5 hours_

Filling Power Storage works the same way but in reverse, accumulating energy at a maximum rate of 100MW. A 100MWh Power Storage unit will fill in 1 hour if given a full 100MW, but will take 2 hours if only 50MW of spare energy generation is available.

# Reading Power Storage Capacity

If the Power Storage is 10MWh energy, has a maximum capacity of 100MWh, then it is 10% full.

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
|:----:|:----:|
|0|No connection|
|1|Fully Discharged|
|2|Fully Charged?|
|3|Charging|
|4|Discharging|

The *timeUntilFull* and *timeUntilEmpty* properties cannot both have values simultaneously since the Power Storage is either charging or discharging. The time is express in seconds.

Here a handy function to convert seconds to a time string for display. It handles values that are not a nmber or infinity because those can be outputs from *timeUntilFull* or *timeUntilEmpty*.
### Sample Code
```lua
function SecToString(seconds)  
    if tostring(seconds) == "nan" or tostring(seconds) == "inf" then
        return "--:--:--"
    end
    local hrs = math.floor((seconds % 86400)/3600)
    local min = math.floor((seconds % 3600)/60)
    local sec = math.floor(seconds % 60)
    return string.format("%02d:%02d:%02d",hrs,min,sec) 
end

print(SecToString(3599))
print("Until Full: ",SecToString(MyPS.timeUntilFull)) --57:23 in UI
print("Until Empty:",SecToString(MyPS.timeUntilEmpty)) -- inf
```
### Output
```
00:59:59
Until Full:  00:57:23
Until Empty: --:--:--
```
