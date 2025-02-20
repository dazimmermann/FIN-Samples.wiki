>Note: Both pumps and valves are reporting flow rates in m³/sec (1/60th) rather than m³/min as players are used to. This means players must multiply any values returned by FIN * 60 and, when setting valve limits, divide your value by 60. For example, if you want 240m³/min, then your code will read
>*MyValve.userFlowLimit = 240/60*

# Pumps
MK1 and MK2 pumps have the same properties and functions.

|Properties|Purpose|Values|
|:---------|:------|:----|
|maxHeadLift|maximum headlift possible (internal data)|meters|
|designedHeadLift|Recommended Max Head Lift (in UI)|meters|
|indicatorHeadlift|Head Lift UI Reading|meters|
|indicatorHeadliftPct|UI Gauge Reading|decimal %|
|flow|instantaneous flow|m³/SECOND*|
|flowLimit|maximum flow possible given attached pipes|m³/SECOND*|

*flow and flowLimit are reported in m³/***SECOND***.  Multiply by 60 to obtain m³/min.

# Valves

Valves can report their flow and flow limit but also have the userFlowLimit set which is equivalent to adjusting the valve in game using the E interaction.

|Properties|Purpose|Values|
|:---------|:------|:----|
|flow|instantaneous flow|m³/SECOND*|
|flowLimit|maximum flow possible given attached pipes|m³/SECOND*|
|userFlowLimit|sets valve flow limit (like you can in UI in game)|m³/SECOND*|

As with pumps, any readings have to multiplied by 60 to obtain m³/min and any adjustments you make to the valve must be expressed as the m³/min divided by 60. An issue was raised on GitHub to the mod author to see if this can be changed.


