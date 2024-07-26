Datapacks compatable with this mod use data-pack format 48.

# Namespace
This mod's data is kept in the `data_stacks` name space

## Directory
Currently this mod's only data are item tags located in `data_stacks/tags/items`

# Jsons
This mods jsons all follow the naming convention `max_stack_size_N.json` where N is the desired maximum stack size.

## .Json format
The `max_stack_size.json` uses a simple value list format, like with most item tags. Adding an item's id to the json's values[] will assign it that tag.

## Example .Jsons
Below are three example jsons.

### Empty .Json
This is empty. It will add no items to the tag.
```
{
"values": [
]
}
```
### Single Item .Json
Contains a single item. If this were the `max_stack_size_4.json`, it would make that item stack to `4`.
```
{
"values": [
"minecraft:totem_of_undying"
]
}
```
### Multiple Item .Json
Contains multiple items. If this were the `max_stack_size_64.json`, it would make these items all stack to `64`.
```
{
"values": [
"minecraft:egg",
"minecraft:cake",
"minecraft:white_bed"
]
}
```
## Supported Numbers
Currently, all numbers betwixt `1` and `2048` inclusive have been implemented. That's right, now you too can have all your diamonds stack to [1837](https://stackoverflow.com/questions/78746225/best-data-structure-for-storing-2048-minecraft-itemtags)

Thank you to the QBrute of stack overflow for answering my questions and helping me with get those horrid numbers implemented.

## Notes

### Absence
If an item is not included in any json, it will default to it's vanilla default value.

### Conflicts
Unless it is [an exception](https://github.com/HydraheadHunter/Data-Driven-Stacks/wiki/Circumstancially-Different-Stack-Sizes), all items can only have one max_stack_size. Conflicts are settle by giving deference to the largest number. That is, if an item is included in multiple stack-size .jsons, the mod will only apply the tag reprenting the largest stack. For example, if `"minecraft:dirt"` were included in both `max_stack_size_128` and `"max_stack_size_512`, dirt would stack to 512.

In the case of items being exceptions, deference is given to inclusion.

In the case of items which are exceptions (and therefore have two stacksizes, deference is given to both the largest stack size and the smallest stack size. That is, if dirt has two stack sizes and is included in `max_stack_size_1` `"max_stack_size_16` `max_stack_size_64` and `"max_stack_size_128`, it will stack to `1` in the smaller case and `128` in the larger case.