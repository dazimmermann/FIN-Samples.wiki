# Machine Monitoring and Control

## Standby Mode
Factory machines ("buildings") can be turned on and off using Standby mode.  Standby means to halt production, so when Standby is true, the machine is not running and false means it should run.

```lua
MyMachine = component.proxy(component.findComponent("Awesome Sink Nickname"))[1]
print(MyMachine.standby) --outputs _false_, because standby is off by default when machines are constructed

MyMachine.standby = true
print(MyMachine.standby) --outputs _true_ because the Lua code changed the standby setting
```

## Recipes

## Inventories
### Parts
### Fluids

 


Machines typically contain a buffer of input parts or fluids and a buffer of output parts and fluids

* Miner MK1-3
* Smelter
* Foundry
* Constructor
* Assembler
* Manufacturer
* Packager
* Refinery
* Blender
* Particle Accelerator
* Converter
* Quantum Encoder