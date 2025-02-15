# Machine Monitoring and Control

## Turning Machines On/Off Using Standby Mode
Factory machines ("buildings") can be turned on and off using Standby mode.  Standby means to halt production, so when Standby is true, the machine is not running and false means it should run.  In other words, run = not standby



```lua
MyMachine = component.proxy(component.findComponent("Awesome Sink Nickname"))[1]
print(MyMachine.standby) --outputs _false_, because standby is false by default when machines are constructed so they will run

MyMachine.standby = true --turns on standby, so the machine does not run
print(MyMachine.standby) --outputs _true_ because the Lua code changed the standby setting

MyMachine.standby = false --return machine to default standby status of false (run)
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