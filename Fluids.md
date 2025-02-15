When reading fluid inventories, the values must be divided by 1000.

```lua
function GetTankFill(tank)
    local fill = tank.fluidContent
    local capmax = tank.maxFluidContent
    local flowFill = tank.flowFill
    local flowDrain = tank.flowDrain
    return fill, capmax,flowFill,flowDrain
end

tank1 = component.proxy(component.findComponent("Tank1"))[1]

fill, maxcap, flowFill, flowDrain = GetTankFill(tank1)

```