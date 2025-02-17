Inventories are more complex in machines using recipes with multiple input parts and multiple output parts and vary to some extent between machines and power generation. There are also special ways that power storage units and fluid buffers reveal their fill levels. This page provides code for more complex inventory scenarios.

# Handling Multiple Parts Inventories
Machines with multiple input parts and one or more output parts store them as an input inventory and an output inventory.  These are at offset 1 and 2 respectively.  The input and output inventories each have a property called _itemcount_ which is of little use in machines with 2 or more input parts since it represents the sum of all parts, regardless of type.

To read the level of each type of part, it is necessary to read each stack within the input or output inventory.  Each stack contains a count, and an item that can be further inspected to reveal the type, including its name, description, stack size and other valuable information.

One frustration is that the purpose of the inventories can change from building to building. For example, on constructors, assemblers, manufacturers, and other manufacturing machines, inventory #1 is inputs, inventory #2 is outputs, and inventory #3 is overclocking power shards and somersloops. On coal generators, inventory #1 is inputs, but since there is no waste or output inventory #2 is overclocking parts. Nuclear plants change it yet again, 

## Table of Inventories by Object

|**Production Building**|**getInventories()[1]**|**getInventories()[2]**|**getInventories()[3]**|
|:-------------|:-------------------------|:-------------------------|:-------------------------|
|Container, Industrial Container|Contents|N/A|N/A|
|Constructor|Input Part|Output Part|Overclock Parts|
|Assembler|Input Parts|Output Parts|Overclock Parts|
|Manufacturer|Input Parts|Output Part|Overclock parts|
|Blender|Input Parts & Fluids|Output Part|Overclock parts|
|Particle Accelerator|Input Parts|Output Part|Overclock parts|
|Converter|Input Part|Output Part|Overclock parts|
|Quantum Encoder|Input Parts|Output Parts|Overclock parts|
|Smelter|Input Part|Output Part|Overclock parts|
|Foundry|Input Parts|Output Part|Overclock parts|
|Packager (package)|Input Fluid (x1000)|Output Parts|Overclock parts|
|Packager (unpackage)|Input Part|Output Fluid (x1000)|Overclock parts|
|Miner MK1|Output Part|N/A|N/A|
|Miner MK2-3|Output Part|Overclock parts|N/A|
|Biomass Generator|Input Parts|Overclock parts|N/A|
|Coal Generator|Input Parts|Overclock parts|
|Fuel Generator|Fuel (x1000)|Overclock parts|N/A|
|Nuclear Plant|Output Waste|Input Part, Water (x1000)|Overclock parts|
|Alien Power Augmenter|Input Part|Output Part|Overclock parts|
|Power Storage|Input Part|Output Part|Overclock parts|
|Fluid Buffer|N/A*|N/A|N/A|
|Industrial Fluid Buffer|N/A*|N/A|N/A|
|Geothermal|N/A|N/A|N/A|

### Overclock Parts
Overclock Parts are handled differently from regular game parts. When available, the overclock inventory looks like this:

|Stack 1|Stack 2|Stack 3|Stack 4|
|:---------|:---------|:---------|:---------|
|0-1 Power Shard|0-1 Power Shard|0-1 Power Shard|Somersloop Count|

Note that the presence of power shards does not imply the machine is leveraging them. The overclock/underclock rate is set independently of the number of shards present.


![Inventories in Machine UI](https://github.com/dazimmermann/FIN-Samples/blob/main/images/inventories.png)

### Code Sample
```lua
MyMfg = component.proxy(component.findComponent("Manufacturer Nickname"))[1]

local inventories = MyMfg:getInventories()
for i=1,#inventories do
    local inv = inventories[i] -- for machines, 1 is input inventory, 2 is output inventory, but power generation is different
    if i == 1 then 
        print("Input Inventory #",i)
    elseif i == 2 then
        print("Output Inventory #",i)
    else --
        print("Overclock Inventory #",i)
    end
   if inv == nil then -- inventories may be empty, so skip those that are nil
       print("Inventory #",i,"was nil")
   else
        for s=0,inv.size-1 do
            local stack = inv:getStack(s)
            if stack ~= nil and stack.count > 0 then --stacks may also be empty, so they have no name or count
            print(stack.count, stack.item.type.name)
            else
                print("Stack",s," is empty")
            end
        end       
   end
end
```
### Output
```
Input Inventory # 1
40 Modular Frame
160 Steel Pipe
90 Encased Industrial Beam
260 Screw
Output Inventory # 2
2 Heavy Modular Frame
Stack 1 is empty
Overclock Inventory #3
1 Power Shard
1 Power Shard
Stack 2 is empty
4 Somersloop
```
# Fluids Inventories

Fluids in inputs and outputs of machines are handled much like solid items except the quantities are expressed at 1000x their m^3 values on the UI.  For example, if a machine has 50 m^3 of water in its buffer, it is reported as 50000 in inventory. It is being reported in cubic decimeters (dm^3) also known as liters, so you must divide by 1000 to match m^3 numbers you see on the user interface of the machine.

| ![Fluid Buffer](https://github.com/dazimmermann/FIN-Samples/blob/main/images/buildings/fluid-buffer_256.png) | ![Industrial Fluid Buffer](https://github.com/dazimmermann/FIN-Samples/blob/main/images/buildings/industrial-fluid-buffer_256.png) |
|---------------------------------------|----------------------------------------|
|Fluid Buffer | Industrial Fluid Buffer|

Meanwhile, fluids in **_fluid buffers_** are reported as m^3 but with a lot of decimal places. You usually have to format, round, or truncate those numbers when displaying them. This inconsistency across in-game objects can lead to errors when calculating or settings gauge or display readouts in FIN. If you get strange numbers always look for unit discrepancies like this.

# Power Generators
The coal generator changes up inventories.  inventories[1] is input parts, in this case water and coal, and inventories[2] is 

# Inventory in Nuclear Plants

Nuclear Plants reverse the inventories with inventories[1] being the waste product and inventories[2] being the inputs.  inventories[3] is still the overclock inventory.

![Nuclear Plant Inventory](https://github.com/dazimmermann/FIN-Samples/blob/main/images/inventory-nuclear-plant.png)




