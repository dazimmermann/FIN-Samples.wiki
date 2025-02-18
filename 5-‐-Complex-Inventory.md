Inventories are more complex in machines using recipes with multiple input and/or output items and vary between production machines, power generation, and containers. There are also special ways that power storage units and fluid buffers reveal their fill levels. This page provides code for more complex inventory scenarios.

# Handling Multiple-Item Inventories
Machines with multiple input and/or output items store them as separate inventories. The input and output inventories each have a property called _itemcount_ which is of little use in machines with 2 or more inputs or outputs since it represents the sum of all items, regardless of type.

The getInventories() function returns a table of inventories with numeric offsets 1-3. Within each of those inventories are stacks of Items. To read the level of mulitple Items independently, you must read each stack within each of the inventory tables returned. Each stack contains a count, and an item that can be further inspected to reveal the name, stack size and other valuable information.
```
Inventories = myMachine:getInventories()  
+----Inventories[1]
|    +---stack[0]
|    |   +---count
|    |   +---item
|    |       +---type
|    |           +---name
|    +---stack[1]
|    |   +---count
|    |   +---item
|    |       +---type
|    ↓           +---name
...up to 4 stacks (0-3) for production machines
|
+----Inventories[2]
|    + (same as above)
|
+----Inventories[3]
     + (same as above)
```

One frustration is that the purpose of the inventories at each offset can change from building to building. For example, on most production buildings inventories[1] is inputs, inventories[2] is outputs, and inventories[3] is overclocking power shards and somersloops. On coal generators, inventories[1] is inputs, but since there is no waste or output, inventories[2] is overclocking items. Other variations are listed in the table below.


## Table of Inventories by Object

|**Production Building**|**Inventories[1]**|**Inventories[2]**|**Inventories[3]**|
|:-------------|:-------------------------|:-------------------------|:-------------------------|
|Alien Power Augmenter|Input|Output|Overclock|
|Assembler|Input|Output|Overclock|
|Biomass Generator|Input|Overclock|N/A|
|Blender|Input & Fluids|Output|Overclock|
|Coal Generator|Input|Overclock|
|Constructor|Input|Output|Overclock|
|Container, Industrial Container|Contents|N/A|N/A|
|Converter|Input|Output|Overclock|
|Fluid Buffer|N/A*|N/A|N/A|
|Foundry|Input|Output|Overclock|
|Fuel Generator|Fuel (x1000)|Overclock|N/A|
|Geothermal|N/A|N/A|N/A|
|Industrial Fluid Buffer|N/A*|N/A|N/A|
|Manufacturer|Input|Output|Overclock|
|Miner MK1|Output|N/A|N/A|
|Miner MK2-3|Output|Overclock|N/A|
|Nuclear Plant|Output Waste|Input, Water (x1000)|Overclock|
|Packager (package)|Input Fluid (x1000)|Output|Overclock|
|Packager (unpackage)|Input|Output Fluid (x1000)|Overclock|
|Particle Accelerator|Input|Output|Overclock|
|Power Storage|Input|Output|Overclock|
|Quantum Encoder|Input|Output|Overclock|
|Smelter|Input|Output|Overclock|

\* Fluid Buffers don't use inventory stacks but instead report fill through the *fluidcontent* property 

### Overclock Items
Overclock Item inventory is handled differently from regular game items. When available, the overclock inventory looks like this:

|Stack 1|Stack 2|Stack 3|Stack 4|
|:---------|:---------|:---------|:---------|
|1st Power Shard|2nd Power Shard|3rd Power Shard|Somersloop Count|

Note that if you have no 2nd or 3rd power shard, but have 1 Somersloop, Stack 2 and Stack 3 will be empty.

Also, the presence of power shards does not imply the machine is leveraging them. The overclock/underclock rate is set independently of the number of shards present.


![Inventories in Machine UI](https://github.com/dazimmermann/FIN-Samples/blob/main/images/inventories.png)

### Code Sample
```lua
BldgNickname="Manufacturer Nickname"
MyBldg = component.proxy(component.findComponent(BldgNickname))[1]

local Inventories = MyBldg:getInventories()
print(MyBldg.fluidcontent)
for i=1,#Inventories do
    local inv = Inventories[i]
    print("Inventories["..i.."]")
    for s=0,inv.size-1 do --note 0 base array for stacks
        local stack = inv:getStack(s)
        if stack ~= nil and stack.count > 0 then --some stacks may be empty
            --referencing these properties if stack == nil results in error
            print(stack.count, stack.item.type.name)
        else
            print("Stack",s," is empty")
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

Fluids in inputs and outputs of machines are handled like solid items except the quantities are expressed at 1000x their m³ values on the UI.  For example, if a machine has 50m³ of water in its buffer, it is reported as 50000 in inventory. It is being reported in cubic decimeters (dm³) also known as liters, so you must divide by 1000 to match m³ numbers you see on the user interface of the machine.

| ![Fluid Buffer](https://github.com/dazimmermann/FIN-Samples/blob/main/images/buildings/fluid-buffer_256.png) | ![Industrial Fluid Buffer](https://github.com/dazimmermann/FIN-Samples/blob/main/images/buildings/industrial-fluid-buffer_256.png) |
|---------------------------------------|----------------------------------------|
|Fluid Buffer | Industrial Fluid Buffer|

Meanwhile, fluids in **_fluid buffers_** are reported using the MyBuilding.fluidcontent() property in m³ but with many decimal places. You usually have to format, round, or truncate those numbers when displaying them. This inconsistency across in-game objects can lead to errors when calculating or settings gauges or display readouts in FIN. If you get strange numbers always look for unit discrepancies.

# Inventory in Nuclear Plants

Nuclear Plants reverse the inventories with inventories[1] being the output (waste) item and inventories[2] being the inputs.  inventories[3] is still the overclock inventory.

![Nuclear Plant Inventory](https://github.com/dazimmermann/FIN-Samples/blob/main/images/inventory-nuclear-plant.png)




