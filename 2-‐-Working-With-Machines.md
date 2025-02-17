# Machine Monitoring and Control

## Standby Mode (On/Off)
Factory machines ("buildings") can be turned on and off using Standby mode.  Standby means to halt production, so when Standby is true, the machine is not running and false means it should run.  In other words, run = not standby

```lua
MyMachine = component.proxy(component.findComponent("Awesome Sink Nickname"))[1]
print(MyMachine.standby) --outputs _false_, because standby is false by default when machines are constructed so they will run

MyMachine.standby = true --turns on standby, so the machine does not run
print(MyMachine.standby) --outputs _true_ because the Lua code changed the standby setting

MyMachine.standby = false --return machine to default standby status of false (run)
```

## Accessing Inventories

Machines, containers, fluid buffers, train platforms, generators, and even power storage units have inventory. For machines that use recipes to transform input parts into another part, both input and output inventories are maintained separately, and each type of input or output part has its own inventory.

Containers and Fluid Buffers have only one inventory but handle inventory differently. While there are total counts available in both, in containers, each slot is tracked separately since there may be a mix of items. The simplest case is a container with only one type of item in it.

### Inventory of Parts
Let's look at a storage container containing 108 leaves.

![108 Leaves in Container](https://github.com/dazimmermann/FIN-Samples/blob/main/images/container-108-leaves.png)
```lua
MySC = component.proxy("DB41A41944BDDBA382295CB0417F96D6")
local inventories = MySC:getInventories() -- returns table of multiple inventories
local mySCInventory = inventories[1] -- storage containers only have one inventory, so let's just look at the one
print(mySCInventory.itemCount) -- outputs 108

```
### Inventory of Fluids
Fluid buffers are slightly different. Since they can only contain a single fluid, the volume in m^3 is available using the fluidcontent parameter.

![Fluid Buffer UI 112.9](https://github.com/dazimmermann/FIN-Samples/blob/main/images/industrial-fluid-buffer-112.9.png)
```lua
MyIFB = component.proxy("0515C24A468C655E8E0B748374238829")
print(MyIFB.fluidcontent) --outputs 112.39392852783
```

Notice that the reported fill amount in the user interface and Lua query of the fluidcontent property vary. Fluids in fluid buffers will change in amount even when there are no pipes connected to them, or the surrounding equipment is no longer adding or removing fluids. This is supposely supposed to represent sloshing, but it never seems to die down over time. While the volume contained in a tank doesn't vary if it is sealed off from outside influences, sloshing does make any sensors measuring levels change, so this appears to be more about simulating sensors than the actual volume of fluid.

For more complex examples of multiple inventories and different types of items in a container, read the [Complex Inventory](https://github.com/dazimmermann/FIN-Samples/wiki/5-%E2%80%90-Complex-Inventory) page

## Accessing Recipes
Each machine can report its recipe and the necessary ingredients.  Here how to get the recipe and report on the ingredients for a Manufacturer, in this case set to produce Singularity Cells.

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
Iron Plate 100
Concrete 200
Products
========
Singularity Cell 10
```
# Listing All Recipes
Each type of machine has a list of recipes it can produce.  Here is how you list them:

**Code Sample**
```lua 

MyQE = component.proxy(component.findComponent("Quantum Encoder Nickname"))[1]

local AllRecipes = MyQE:getRecipes()
print("List of Recipes Available\n=========================")
for _,recipe in pairs(AllRecipes) do
    print(recipe.name)
end
```
**Output**
```
List of Recipes Available
=========================
Ficsonium Fuel Rood
AI Expansion Server
Neural-Quantum Processor
Superposition Oscillator
Synthetic Power Shard
Alien Power Matrix
```
# Changing Recipes
To change recipes you must provide the recipe object to the setRecipe() function of the machine.  You cannot write, _machine:setRecipe("Iron Plate")_, for example.

Here is a function for setting recipes for any machine by name.

**Code Sample**
```lua
function setRecipe(machine, recipeName) --passes the machine object, and a text string of the recipe name
    for _,r in pairs(machine:getRecipes()) do
        if r.name == recipeName then
          machine:setRecipe(r)
          return true
        end
    end
    return false
end

MyQE = component.proxy(component.findComponent("Quantum Encoder Nickname"))[1]

print("Recipe was ",MyQE:getRecipe().name)

NewRecipeName = "Superposition Oscillator"
if setRecipe(MyQE,NewRecipeName) == true then
    print("Recipe changed to ",MyQE:getRecipe().name)
else
    print(NewRecipeName," recipe not found!")
end

NewRecipeName = "Chocolate Brownies" 
print("Trying change to ",NewRecipeName)

if setRecipe(MyQE,NewRecipeName) == true then
    print("Recipe changed to ",MyQE:getRecipe().name)
else
    print(NewRecipeName," recipe not found!")
end
```

**Output**
```
Recipe was AI Expansion Server
Recipe changed to Superposition Oscillator
Trying change to Chocolate Brownies
Chocolate Brownies recipe not found! 

