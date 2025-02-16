Inventories are more complex in machines using recipes with multiple input parts and multiple output parts. There are also special ways that power storage units and fluid buffers reveal their fill levels. This page provides code for more complex inventory scenarios.

# Handling Multiple Parts Inventories
Machines with multiple input parts and one or more output parts store them as an input inventory and an output inventory.  These are at offset 1 and 2 respectively.  The input and output inventories each have a property called itemcount which is of little use in machines with 2 or more input parts since it represents the sum of all parts, regardless of type.

To read the level of each type of part, it is necessary to read each stack within the input or output inventory.  Each stack contains a count, and an item that can be further inspected to reveal the type, including its name, description, stack size and other valuable information.


# Fluids In Machines