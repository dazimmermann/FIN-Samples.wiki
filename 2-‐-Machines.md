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

Machines, containers, fluid buffers, train platforms, generators, and even power storage units have inventory. For machines that use recipes to transform input parts into another part, both input and output inventory are maintained separately, and there may be multiple parts for input or output.

Containers and Fluid Buffers have only one inventory, but each slot is tracked separately since there may be a mix of items in a container. The simplest case is a container with only one type of item in it.

Let's look at a storage container containing 108 leaves.
![108 Leaves in Container](https://github.com/dazimmermann/FIN-Samples/blob/main/images/container-108-leaves.png)
```lua
MySC = component.proxy("DB41A41944BDDBA382295CB0417F96D6")
local inventories = MySC:getInventories() -- returns table of multiple inventories
local mySCInventory = inventories[1] -- storage containers only have one inventory, so let's just look at the one
print(mySCInventory.itemCount) -- outputs 108

```
Since you may have many containers to inventory, here's a function to return the type of item, the fill, and the total count of items

```lua
function QuickInventoryOneItemContainer(cont)    
    local inv = cont:getInventories()[1]
    local itemtype="-"
    local fill=0
    local icount=0
    local smax=1 --set to 1 instead of 0 so we don't divide by zero below

    for x=0,inv.size-1,1 do  --iterate through all slots in the container
        local istack = inv:getstack(x) --get each stacks   
        if (istack.count > 0) then            
            --print("slot contains",istack.item.type.name)
            icount = icount + istack.count
            smax = istack.item.type.max            
            itemtype = istack.item.type.name
            --print("Count:",icount, " TotalByStack:",stackcount," ItemType:",itemtype)                                 
        end                     
     end --for
     fill = math.floor(icount/(smax*inv.size)*100)   

     --print(itemtype,icount, fill)
     --return type of item, # of slots in container, total count of items
    return itemtype,fill,icount
end
```

 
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