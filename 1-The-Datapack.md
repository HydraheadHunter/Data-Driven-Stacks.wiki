The most recent version of this mod uses datapack format 61, compatable with 1.21.4.

# Structure

## Namespace
This mod uses the `data_stacks` namespace.

## Directory
Currently, DDS packs have two mod-specific directories:
* `data_stacks/tags/items`: contains all max_stack_size tags' jsons.
* `data_stacks/tags/items/control`: contains all other tags' jsons.

## Tags
### Stack Size Tags
All tags which control the `max_stack_size` component follow the naming convention: 
* `max_stack_size_N.json` where N is the desired maximum stack size.
### Control Tags
This mod currently has four tags which control special behavior:
* `Villagers_stack_more.json`: Items in this tag will form larger stacks when picked up by villagers compared to any other inventory.
* `Villagers_stack_less.json`: Items in this tag will form smaller stacks when picked up by villagers compared to any other inventory. 
* `Players_stack_more.json`  : Item in this tag will form larger stacks when held in a player's inventory.
* `Players_stack_less.json`  : Item in this tag will form smaller stacks when held in a player's inventory.

Items tagged with these control tags differencially select the largest max_stack_size they are tagged with or the smallest max_stack_size they are tagged with, depending on what kind of inventory that item is in. To see an appreciable effect, items must be tagged with both the control tag and two different max_stack_size tags.
 
These tags are fully functional, in that they do not cause the duplication or loss of items. They are buggy in that they are prone to client-side visual hiccuppin'.

## The .Json format
The `max_stack_size.json`, like most minecraft tags, is a single json element containing a list of values. Below are some examples.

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
Currently, all numbers betwixt `1` and `2048` inclusive have been exhaustively implemented. That's right, now you too can have all your diamonds stack to [1837](https://stackoverflow.com/questions/78746225/best-data-structure-for-storing-2048-minecraft-itemtags) Thank you to the QBrute of stack overflow for answering my questions and helping me with getting all the horridly weird numbers implemented.

### Larger numbers
It is very easy to implement numbers larger than 2048. I will NOT be doing this as 2048 is already 4 times larger than I think sensible. If you really want bigger numbers, I've provided a guide under [Modifying My Code](https://github.com/HydraheadHunter/Data-Driven-Stacks/wiki/Modifying-My-Code) to help you do so. It assumes you already have a passing familarity with modding minecraft, but is no better time to learn yeah?

### Zero
A planned feature of this mod is the ability to disappear all items of a specific type forever by putting them in a max_stack_size_0 tag. This behavior has currently **NOT BEEN IMPLEMENTED**.

# Additional Information

## Default Minecraft Behavior
An item not included in any max_stack_size tag will default to its vanilla behavior.

## Smaller Stacks
An item included in a max_stack_size tag smaller than its vanilla behavior will **NOT** cause the loss of items. Newly made stacks will conform to the smaller stack size while existing stacks become, 'overloaded'.

## Changing and Removing Tags
An item removed from a max_stack_size tag will **NOT** cause a loss of items. Newly made stacks will conform to the new or default stacksize for that item, and stacks that already exist at a larger size will become 'overloaded'.

## Redundant Tags
An item included in two or more max_stack_size tags will default to using the largest max_stack_size tag it is included in. If it is also included in a control tag, it will stack to the absolute largest and absolute smallest max_stack_size it is tagged as appropriate for the control tag's behavior.

## Shulker Boxes
Shulker Boxes and their color varients are a hard-coded special case. As if they had a control tag, they stack to the largest max_stack_size they are tagged with when empty, and stack (when contents are indentical) to the smallest max_stack_size they are tagged with when not empty.


