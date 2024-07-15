Some items have unique, but predictable behaviors. This page documents all behaviors different than explained in [datapack](https://github.com/HydraheadHunter/Data-Driven-Stacks/wiki/Datapack).

# Shulker Box
Shulker boxes can be configured to have two different maximum stack sizes. One for empty boxes, and one for non-empty boxes. This behavior is defined by including the shulker's in more than one tag's .json. If the shulker is listed in one tag, it always stacks to the same size, whether empty or full.

## Example 
Consider the following two .jsons as `max_stack_size_16.json` and `max_stack_size_64.json` respectively.

```{ "values": [ "minecraft:shulker_box" ] }```

```{ "values": [ "minecraft:shulker_box" ] }```

Empty shulker boxes select from the largest value. Non-empty ones select from the smallest value. So, empty shulker boxes would stack to 64, and non-empty ones (assuming they have identical `container` contents would only stack to sixteen. To change this behavior, see [Modifying My Code # Shulker Boxes](https://github.com/HydraheadHunter/Data-Driven-Stacks/wiki/Modifying-My-Code#Shulker-Boxes)

## Variants
Note that in game the Shulker Box and each of it's colored varients are registered as 16 seporate `Blocks`/`BlockItem`s. They can be configured to behave differently from each other, especially on accident. All 17 must be configured, whether individually or using an shared item tag.