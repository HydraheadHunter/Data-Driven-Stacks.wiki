The most recent version of this mod uses datapack format 61, compatable with 1.21.4.

# Structure

## Namespace
This mod uses the `data_stacks` namespace.

## Directory
Currently, DDS packs have two mod-specific directories:
* `data_stacks/tags/items`: contains all max_stack_size tags' jsons.
* `data_stacks/tags/items/control`: contains all other tags' jsons.

## Tags
### Standard Stack Size Tags
All tags which control the `max_stack_size` component follow the naming convention: 
* `max_stack_size_N.json` where N is the desired maximum stack size, a value between 1 and 2048.
### Control Tags
This mod currently has four tags which control special behavior:
* `Villagers_stack_more.json`
* `Villagers_stack_less.json`
* `Players_stack_more.json` 
* `Players_stack_less.json`

Items tagged with these control tags will be able to stack to two different sizes. See [Special Behavior: Multiple Sizes](https://github.com/HydraheadHunter/Data-Driven-Stacks/wiki/2-Special-Behavior:-Multiple-Sizes) for more in-depth information.
 
These tags are fully functional, in that they do not cause the duplication or loss of items. They are buggy, in that they are prone to client-side visual hiccuppin'.

### Max Stack Size of Zero
This feature is intentially **dangerous**: **Do not use** half-heartedly: **Back up your world** before using it. See [below](https://github.com/HydraheadHunter/Data-Driven-Stacks/wiki/1-The-Datapack#zero) for more details.

## The .Json format
The `max_stack_size_#.json`s, like most minecraft tags, is a single json element containing a list of values. Below are some examples.

#### No Items
This json is empty. It will add no items to its respective tag.
```
{
"values": [
]
}
```
### An Item
Contains a single item. If this were the `max_stack_size_4` json, it would make that item stack to `4`.
```
{
"values": [
"minecraft:totem_of_undying"
]
}
```
### Multiple Items
Contains multiple items. If this were the `max_stack_size_64` json, it would make these items all stack to `64`.
```
{
"values": [
"minecraft:egg",
"minecraft:cake",
"minecraft:white_bed"
]
}
```
### An Item Stacking to A Smaller Size When Held by a Villager
These three jsons contain the same items. If they were the `villager_stacks_less`, `max_stack_size_16`, and `max_stack_size_128` .jsons, they would make wheat seeds stack to 16 when held by villagers, and to 128 in any other circumstance. Adding more items to **ALL THREE** tags would result in those items also exhibiting this behavior.
```
{
"values": [
"minecraft:wheat_seeds"
]
}
```

```
{
"values": [
"minecraft:wheat_seeds"
]
}
```
```
{
"values": [
"minecraft:wheat_seeds"
]
}
```

## Supported Numbers
All integers betwixt `1` and `2048` inclusive have been exhaustively implemented. That's right, now you too can have all your diamonds stack to [1837](https://stackoverflow.com/questions/78746225/best-data-structure-for-storing-2048-minecraft-itemtags). Thank you to the QBrute of stack overflow for answering my questions and helping me with getting all the horridly weird numbers implemented.

### Larger numbers
It is very easy to implement numbers larger than 2048. I will **NOT** be doing this as 2048 is already 4 times larger than sensible. If you really want bigger numbers, you can do it for yourself. I've provided a guide under [Modifying My Code](https://github.com/HydraheadHunter/Data-Driven-Stacks/wiki/Modifying-My-Code) to help you on that journey. The guide assumes you already have a passing familarity with modding minecraft, but there's no better time to learn then now, yeah?

### Zero
The max stack size of zero, `0`, have also been implemented: **THIS IMPLEMENTATION IS INTENTIONALLY LOSSY.** Items tagged with max_stack_size_0 will automatically reduce their count to zero, effectively emptying and becoming `minecraft:air`. This will happen to every existing stack in the world, and any stack that is created. THIS TAG CAN, WILL, AND IS INTENDED TO LOSS ITEMS ON A SYSTEMIC SCALE, effectively removing thes items from the game. 

**DO NOT USE THIS FEATURE IF THIS IS NOT WHAT YOU WANT.**

It can, like any other max_stack_size tag, be ignored using non-empty custom data components, as detailed in [Conflicts and Compatability](https://github.com/HydraheadHunter/Data-Driven-Stacks/wiki/3-Conflict-and-Compatability#compatability)
 
# Additional Information

## Default Minecraft Behavior
Items not tagged with any max_stack_size will default to their their vanilla behavior.

## Smaller Stacks
Tagging items with `max_stack_size`s smaller than their vanilla behavior will **NOT** cause item loss. Newly-made stacks will conform to the datapack while existing stacks will become 'overloaded' without changing count.

## Removing and Changing Tags
Removing items for large max_stack_size tags will **NOT** cause items loss. Newly made stacks will conform to the vanilla behavior, or if tagged with another `max_stack_size` the new tag, while existing stacks larger than either case will become 'overloaded' without changing count.

## Redundant Tags
Tagging items with two or more max stack sizes is redundent. The item will stack to the largest `max_stack_size` they are tagged with.
In cases where items are configured to have two different stack sizes, taggin three or more is redundant instead, with them stacking to the most extreme max_stack_size as appropriate.

## Shulker Boxes
Shulker Boxes and its color varients are a hard-coded special case and act as if they were included in a control tag named, `empty_shulkers_stack_more`. See [Special Behavior: Multiple Sizes](https://github.com/HydraheadHunter/Data-Driven-Stacks/wiki/2-Special-Behavior:-Multiple-Sizes#Shulker-Box) for more information


