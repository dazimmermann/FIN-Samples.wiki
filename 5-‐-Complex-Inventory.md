Inventories are more complex in machines using recipes with multiple input parts and multiple output parts. There are also special ways that power storage units and fluid buffers reveal their fill levels. This page provides code for more complex inventory scenarios.

# Handling Multiple Inventories



# Fluids In Machines

# Power Storage Levels
## A Word about Power vs Energy
Before diving into code, it is important to understand the difference between power and energy. Power is a instantaneous rate of use and is expressed as MW or Megawatts in the game.  Energy is an amount of power stored over time and so represents accumulated power and is expressed as MWh or Megawatt-Hours. MWh is MW * hours.  0.5 MW for 2 hours is 0.5*2 = 1 MWh.

Power Storage units have maximum capacity of 100MWh of energy. Technically speaking, Power Storage should probably be called _Energy_ Storage in the game. The power can be dispensed at different rates of MW.

This is similar to an Industrial Fluid Buffer that can hold 2400 m^3 of fluid. It can leave the tank at 300 m^3/min through a MK1 pipe and take 8 minutes to empty, or 600 m^3/min with a MK2 pipe and take 4 minutes to empty. If the machines taking fluid from the pipe only need 150 m^3/min, it will take 16 minutes to empty.

Similar to fluids, energy is a total capacity, and power is the rate of consumption. if 100MW of power demand is placed on a single 100 MWh (energy) storage unit, it will take one hour to discharge because:

_100MWh / 100MW = 1 hour_

If the power demand is reduced to 50MW, then 100MWh will last twice as long.  

_100MWh / 50MW = 2 hours_

If the power demand is instead doubled to 200MW, then it will last half as long. 

_100MWh / 200MW = 0.5 hours_

Filling Power Storage works the same way, accumulating energy at a maximum rate of 100MW.  So, a 100MWh Power Storage unit will fill in 1 hour if given the maximum charge rate of 100MW, but will take 2 hours if only 50MW of spare energy generation is available.