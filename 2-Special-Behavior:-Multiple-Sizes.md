Some items can defined to have mult have unique, but predictable behaviors. This page documents all behaviors different than explained in [datapack](https://github.com/HydraheadHunter/Data-Driven-Stacks/wiki/Datapack).

# Shulker Box
Shulker boxes can be configured to have two different maximum stack sizes. To do so, include the shulker boxes you want to behave this way in at least two `max_stack_size_x.jsons` for some values `X` and `Y` such that `X < Y`. Empty shulkers will stack to `Y` while non empty shulkers will stack to `X`.

If you wish to invert this behavior, see [Modifying My Code # Shulker Boxes](https://github.com/HydraheadHunter/Data-Driven-Stacks/wiki/Modifying-My-Code#Shulker-Boxes).

## Example 
If you wanted empty boxes to stack to 64, but non-empty boxes to stack to only 16. Create the following jsons:

`max_stack_size_16.json`
```{ "values": [ "minecraft:shulker_box" ] }```

`max_stack_size_64.json`
```{ "values": [ "minecraft:shulker_box" ] }```

## Shulker-Box Variants
Note that in game the Shulker Box and each of its' colored varients are are 17 seporate `Blocks`/`BlockItem`s. They can be configured to behave differently from each other, especially on accident. All 17 must be configured, whether individually or using an shared item tag.

# Villagers
Items can be configured to stack to different amounts depending on whether it's in a villager or non-villager inventory. To do so, inclued the item in `control/villagers_stack_less.json` and at least two `max_stack_size_x.json`s for some values `X` and `Y` such that `X < Y`. 

This quality of life feature exists to make it so that increasing the stack size for `#'mc:villager_pickupable'`¹ items doesn't necessarily increase the amount of that item a player needs to give a villager to fully fill its' inventory.

## Examples
To have wheat seeds stack to 256 in your inventory and 32 in a villager's inventory, create and include the following .jsons in `data/data_stacks/tags/.

`control/villagers_stack_less.json`
```{ "values":[ "minecraft:wheat_seeds"]}```

`max_stack_size_256.json`
```{ "values":[ "minecraft:wheat_seeds"]} ```

`max_stack_size_32.json`
```{ "values":[ "minecraft:wheat_seeds"]} ```

## Notes
If you would like to invert this behavior, instead use `entity/villagers_stack_more.json`. Including wheat_seeds in that tag instead of stack_less would mean villagers will be able to stack wheat_seeds upto 256, while players would only be able to stack to 32. Never say I don't love stupid features that may never be used by anyone sensible ever.

# Player
Items can be configured to stack to different amounts based on whether they are in a player/non-player inventory. To do so, include the item in `control/players_stack_less.json` or `control/players_stack_more.json` and at least two `max_stack_size_x.json`s for some values `X` and `Y` such that `X < Y`. 

Items included in `players_stack_less` will stack to `X` in a player inventory and `Y` elsewhere while items included in players_stack_more will stack to `Y` in a player inventory and `X` elsewhere.

This balancing feature exists to allow datapack creators to decide whether players should be allowed to carry more items in an inventory slot than they can store in a chest slot, or store more items in chest slots than they can carry in their inventory.

## Examples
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

# Notes
FOR ANY GIVEN ITEM, THAT ITEM CAN ONLY HAVE ONE `X` AND ONE `Y` VALUE. Circumstancially Different Stack Sizes are only really designed with independent use in mind, and I'm not entirely sure how it shakes out if you include something in both `villagers_stack_more` and `players_stack_less` just as an example.




