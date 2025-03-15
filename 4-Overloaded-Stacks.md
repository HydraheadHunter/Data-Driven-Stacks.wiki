This mod was first conceived to increase max_stack_sizes. It has been built in such a way that it is also possible to make decrease max_stack_sizes.

Decreasing the max_stack_size of an item does not cause a loss of items from existing stacks over that size. Instead those stacks become 'overloaded'.

## Overloaded Stacks.
An overloaded stack is any stack with more items in it than that item type is configured to allow. This can happen when you change your DDS datapack in a way that decreases the `max_stack_size` of an item.

These stacks are inert until disturbed. They will not change their count as long as they are not moved. Once moved, they will naturally break up into smaller stacks with the same total count. 

### Example
Let's take the `max_stack_size_4.json` from [datapack](https://github.com/HydraheadHunter/Data-Driven-Stacks/wiki/1 The Datapack) and add an item to it.
```{
"values": [
"minecraft:totem_of_undying",
"minecraft:enchanted_golden_apple"
]
}
```
Both of these items are now configured to stack to 4. Which is an increase for totems but a decrease for enchanted golden apples. 

Say then, for the sake of agruement, some try-hard grindnose has a full vanilla stack of 64 Enchanted Golden Apples. Once this datapack is loaded onto that server, they will keep their 64 EGAs, but when they attempt to move it from its current slot, it will naturally break up into 16 stacks of 4 enchanted golden apples as it moves. 



