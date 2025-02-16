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

## Inventories

Machines, containers, fluid buffers, train platforms, generators, and even power storage units have inventory. For machines that use recipes to transform input parts into another part, both input and output inventories are maintained separately, and each type of input or output part has its own inventory.

Containers and Fluid Buffers have only one inventory but handle inventory differently. While there are total counts available in both, in containers, each slot is tracked separately since there may be a mix of items. The simplest case is a container with only one type of item in it.

### Parts
Let's look at a storage container containing 108 leaves.

![108 Leaves in Container](https://github.com/dazimmermann/FIN-Samples/blob/main/images/container-108-leaves.png)
```lua
MySC = component.proxy("DB41A41944BDDBA382295CB0417F96D6")
local inventories = MySC:getInventories() -- returns table of multiple inventories
local mySCInventory = inventories[1] -- storage containers only have one inventory, so let's just look at the one
print(mySCInventory.itemCount) -- outputs 108

```
### Fluids
Fluid buffers are slightly different. Since they can only contain a single fluid, the volume in m^3 is available using the fluidcontent parameter.
![Fluid Buffer UI 112.9](https://github.com/dazimmermann/FIN-Samples/blob/main/images/industrial-fluid-buffer-112.9.png)
```lua
MyIFB = component.proxy("0515C24A468C655E8E0B748374238829")
print(MyIFB.fluidcontent) --outputs 112.39392852783
```
Notice that the amount reported, though fixed and unchanging, is not identical to the in-game UI which is also fixed and unchanging. Even when the Industrial Fluid Buffer is disconnected from all pipes and left to settle until fill and drain rate are 0, these values may vary by a few m^3. It is not sloshing. Also, fluid buffers have a maximum capacity of 2400, but you will see amounts up to 2-3% over such as 2450.
 
## Recipes
Each machine can report its recipe and the necessary ingredients.  Here how to get the recipe and report on the ingredients for a Manufacturer set to produce Singularity Cells.

**Code Sample**
```lua
MyMfg = component.proxy(component.findComponent("Manufacturer Nickname"))[1]

local MfgRecipe = MyMfg:getRecipe()
if MfgRecipe == nil then --check if recipe is not set
    print("No recipe is set")
else
    print("Current Recipe is: ",MfgRecipe.name)
    local ingredients = MfgRecipe:getIngredients()
    print("Ingredients\n===========")
    for _, ing in pairs(ingredients) do
         print(ing.type.name, ing.amount) --outputs "Iron Ingot", 3
    end

    local products = MfgRecipe:getProducts()
    print("Products\n========")
    for _, prod in pairs(products) do
        print(prod.type.name, prod.amount) --outputs "Iron Plate",2
    end
end
```
**Output**
```
Current Recipe is: Singularity Cell
Ingredients
===========
Nuclear Pasta 1
Dark Matter Crystal 20
Iron Plate 1100
Concrete 200
Products
========
Singularity Cell 10
```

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