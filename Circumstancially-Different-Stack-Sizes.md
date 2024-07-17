Some items can defined to have mult have unique, but predictable behaviors. This page documents all behaviors different than explained in [datapack](https://github.com/HydraheadHunter/Data-Driven-Stacks/wiki/Datapack).

# Shulker Box
Shulker boxes can be configured to have two different maximum stack sizes. One for empty boxes, and one for non-empty boxes. This behavior is defined by including the shulker's in more than one tag's .json. If the shulker is listed in one tag, it always stacks to the same size, whether empty or full.

## Example 
Consider the following two .jsons as `max_stack_size_16.json` and `max_stack_size_64.json` respectively.

```{ "values": [ "minecraft:shulker_box" ] }```

```{ "values": [ "minecraft:shulker_box" ] }```

Empty shulker boxes select from the largest value. Non-empty ones select from the smallest value. So, empty shulker boxes would stack to 64, and non-empty ones (assuming they have identical `container` contents would only stack to sixteen. To change this behavior, see [Modifying My Code # Shulker Boxes](https://github.com/HydraheadHunter/Data-Driven-Stacks/wiki/Modifying-My-Code#Shulker-Boxes)

## Variants
Note that in game the Shulker Box and each of it's colored varients are registered as 16 seporate `Blocks`/`BlockItem`s. They can be configured to behave differently from each other, especially on accident. All 17 must be configured, whether individually or using an shared item tag.

# Villagers
Items can be configured such that they have different max stack sizes when held by villagers vs nonvillagers. This was implemented as a quality of life feature such that increasing `#'mc:villager_pickupable'`¹ item's stack sizes wouldn't force players to fill villager inventories with fully stacks of 256.
To configure this feature for any item: 
1. Include the item's id as a value in `data_stacks:tags/item/entity/villagers_stack_less` 
2. Include the item's id in at least two other .jsons: `item/max_stack_size_X.json`, and `item/max_stack_size_Y.json` where X and Y are your desired values. 

## Examples
To have wheat seeds stack to 256 in your inventory and 32 in a villager's inventory, create and include the following .jsons in `data/data_stacks/tags/.

`entity/villagers_stack_less.json`
```{ "values":[ "minecraft:wheat_seeds"]}```


`max_stack_size_256.json`
```{ "values":[ "minecraft:wheat_seeds"]} ```

`max_stack_size_32.json`
```{ "values":[ "minecraft:wheat_seeds"]} ```

## Notes
It is possible to reverse this behavior. I don't know why you'd want to, but if replace `entity/villagers_stack_more.json` with an identical one named `entity/villagers_stack_less.json`, villagers will be able to stack wheat to 256, and you to only 32. Never say I don't love stupid features that may never be used by anyone sensible ever.










