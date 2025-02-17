Inventories are more complex in machines using recipes with multiple input and/or output items and vary to some extent between machines and power generation. There are also special ways that power storage units and fluid buffers reveal their fill levels. This page provides code for more complex inventory scenarios.

# Handling Multiple Items Inventories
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
|    |           +---name
...up to 4 stacks (0-3) except containers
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
|Container, Industrial Container|Contents|N/A|N/A|
|Constructor|Input Item|Output Item|Overclock Items|
|Assembler|Input Items|Output Items|Overclock Items|
|Manufacturer|Input Items|Output Item|Overclock Items|
|Blender|Input Items & Fluids|Output Item|Overclock Items|
|Itemicle Accelerator|Input Items|Output Item|Overclock Items|
|Converter|Input Item|Output Item|Overclock Items|
|Quantum Encoder|Input Items|Output Items|Overclock Items|
|Smelter|Input Item|Output Item|Overclock Items|
|Foundry|Input Items|Output Item|Overclock Items|
|Packager (package)|Input Fluid (x1000)|Output Items|Overclock Items|
|Packager (unpackage)|Input Item|Output Fluid (x1000)|Overclock Items|
|Miner MK1|Output Item|N/A|N/A|
|Miner MK2-3|Output Item|Overclock Items|N/A|
|Biomass Generator|Input Items|Overclock Items|N/A|
|Coal Generator|Input Items|Overclock Items|
|Fuel Generator|Fuel (x1000)|Overclock Items|N/A|
|Nuclear Plant|Output Waste|Input Item, Water (x1000)|Overclock Items|
|Alien Power Augmenter|Input Item|Output Item|Overclock Items|
|Power Storage|Input Item|Output Item|Overclock Items|
|Fluid Buffer|N/A*|N/A|N/A|
|Industrial Fluid Buffer|N/A*|N/A|N/A|
|Geothermal|N/A|N/A|N/A|

### Overclock Items
Overclock Items are handled differently from regular game Items. When available, the overclock inventory looks like this:

|Stack 1|Stack 2|Stack 3|Stack 4|
|:---------|:---------|:---------|:---------|
|0-1 Power Shard|0-1 Power Shard|0-1 Power Shard|Somersloop Count|

Note that if you have no 2nd or 3rd power shard, but have 1 Somersloop, Stack 2 and Stack 3 will be empty.

Also, the presence of power shards does not imply the machine is leveraging them. The overclock/underclock rate is set independently of the number of shards present.


![Inventories in Machine UI](https://github.com/dazimmermann/FIN-Samples/blob/main/images/inventories.png)

### Code Sample
```lua
Nickname=
MyBldg = component.proxy(component.findComponent(Nickname))[1]

local Inventories = MyBldg:getInventories()
print(MyBldg.fluidcontent)
for i=1,#Inventories do
    local inv = Inventories[i]
    print("Inventories[",i,"]")
   if inv == nil then -- Inventories may be empty, so skip those that are nil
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

Fluids in inputs and outputs of machines are handled much like solid Items except the quantities are expressed at 1000x their m^3 values on the UI.  For example, if a machine has 50 m^3 of water in its buffer, it is reported as 50000 in inventory. It is being reported in cubic decimeters (dm^3) also known as liters, so you must divide by 1000 to match m^3 numbers you see on the user interface of the machine.

| ![Fluid Buffer](https://github.com/dazimmermann/FIN-Samples/blob/main/images/buildings/fluid-buffer_256.png) | ![Industrial Fluid Buffer](https://github.com/dazimmermann/FIN-Samples/blob/main/images/buildings/industrial-fluid-buffer_256.png) |
|---------------------------------------|----------------------------------------|
|Fluid Buffer | Industrial Fluid Buffer|

Meanwhile, fluids in **_fluid buffers_** are reported as m^3 but with a lot of decimal places. You usually have to format, round, or truncate those numbers when displaying them. This inconsistency across in-game objects can lead to errors when calculating or settings gauge or display readouts in FIN. If you get strange numbers always look for unit discrepancies like this.

# Power Generators
The coal generator changes up inventories.  inventories[1] is input Items, in this case water and coal, and inventories[2] is 

# Inventory in Nuclear Plants

Nuclear Plants reverse the inventories with inventories[1] being the waste product and inventories[2] being the inputs.  inventories[3] is still the overclock inventory.

![Nuclear Plant Inventory](https://github.com/dazimmermann/FIN-Samples/blob/main/images/inventory-nuclear-plant.png)




