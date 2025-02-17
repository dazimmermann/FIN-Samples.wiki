Inventories are more complex in machines using recipes with multiple input parts and multiple output parts, and vary to some extent between machines and power generation. There are also special ways that power storage units and fluid buffers reveal their fill levels. This page provides code for more complex inventory scenarios.

# Handling Multiple Parts Inventories
Machines with multiple input parts and one or more output parts store them as an input inventory and an output inventory.  These are at offset 1 and 2 respectively.  The input and output inventories each have a property called itemcount which is of little use in machines with 2 or more input parts since it represents the sum of all parts, regardless of type.

To read the level of each type of part, it is necessary to read each stack within the input or output inventory.  Each stack contains a count, and an item that can be further inspected to reveal the type, including its name, description, stack size and other valuable information.

One frustration is that the purpose of the inventories can change from building to building. For example, on constructors, assemblers, manufacturers, and other manufacturing machines, inventory #1 is inputs, inventory #2 is outputs, and inventory #3 is overclocking power shards and somersloops.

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
# Fluids In Machines