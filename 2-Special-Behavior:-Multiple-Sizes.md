Some items can defined to have mult have unique, but predictable behaviors. This page documents all behaviors different than explained in [datapack](https://github.com/HydraheadHunter/Data-Driven-Stacks/wiki/Datapack).

# Shulker Box
Shulker boxes and its color variants can be configured to have two different maximum stack sizes. To do so, include shulker boxes in at least two `max_stack_size_x.jsons`.

Empty Shulkers will stack to the largest max_stack_size they are tagged with, while non-empty shulkers will stack (assuming identical contents) to the smallest one. If you wish to invert this behavior, see [Modifying My Code # Shulker Boxes](https://github.com/HydraheadHunter/Data-Driven-Stacks/wiki/Modifying-My-Code#Shulker-Boxes).

## Color Variants
The shulker box and all of its' colored varients are coded as 17 seporate `Blocks`/`BlockItem`s. They may and must be configured seporately, and it is possible to, especially on accident, configure them to behave differently from each other. Be mindful of that.

### Example 
If you wanted empty boxes to stack to 64, but non-empty boxes to stack to only 16. Create the following jsons:

`max_stack_size_16.json`
```{ "values": [ "minecraft:shulker_box" ] }```

`max_stack_size_64.json`
```{ "values": [ "minecraft:shulker_box" ] }```

### Purpose
This is a quality of life feature. Empty shulker boxes take up so much space while having nothing in them.


# Villagers
Items can be configured to stack to different amounts depending on whether it's in a villager or non-villager inventory. To do so, tag the item in both `villagers_stack_less` and at least two different `max_stack_size`s. Doing so will cause villagers to stack the items to the smallest max_stack_size the item is tagged with, and everywhere else to use the largest one.

To invert this behavior, instead tag the item with `villager_stack_more`.

### Examples
To have wheat seeds stack to 256 in your inventory and 32 in a villager's inventory, create and include the following .jsons in `data/data_stacks/tags/.

`control/villagers_stack_less.json`
```{ "values":[ "minecraft:wheat_seeds"]}```

`max_stack_size_32.json`
```{ "values":[ "minecraft:wheat_seeds"]} ```

`max_stack_size_256.json`
```{ "values":[ "minecraft:wheat_seeds"]} ```

### Purpose
This is a quality of life feature that allows datapack makers to give items tagged villager_picks_up rather large max_stack_sizes without increasing the number of items needed to fill up a villager's inventory.

# Player
Items can be configured to stack to different amounts based on whether they are in a player/non-player inventory. To do so, tag the item with both `players_stack_less` and at least two `max_stack_size_`s. Doing so will cause items to stack to the smallest max_stack_size the item is tagged with when in a player inventory, and the largest one anywhere else.

### Examples
To have totems of undying stack to 4 in chests but only 1 in player iventories, and dirt stack to 256 in player inventories but only 128 in chests, configure the following jsons.

`control/players_stack_less.json`
```{ "values":[ "minecraft:totem_of_undying"]}```

`control/players_stack_more.json`
```{ "values":[ "minecraft:dirt"]}```

`max_stack_size_1.json`
```{ "values":[ "minecraft:totem_of_undying"]} ```

`max_stack_size_4.json`
```{ "values":[ "minecraft:totem_of_undying"]} ```

`max_stack_size_128.json`
```{ "values":[ "minecraft:dirt"]} ```

`max_stack_size_256.json`
```{ "values":[ "minecraft:dirt"]} ```

### Purpose
This is a balancing feature. It allows datapack makers to balance their datapacks better by treating an item in storage differently from an item in a player's inventory, and allows for that treatment to be preferencial to either direction.

