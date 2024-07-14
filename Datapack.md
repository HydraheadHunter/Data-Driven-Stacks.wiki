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
Contains a single item. If this were the `max_stack_size_4.json`, it would make that item stack to 4.
```
{
"values": [
"minecraft:totem_of_undying"
]
}
```
### Multiple Item .Json
Contains multiple items. If this were the `max_stack_size_64.json`, it would make these items all stack to 64.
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
Currently, only powers of two are supported. That is, `1`, `2`, `4`, `8`, `16`, `32`, `64`, `128`, `256`, `512`, `1024`, and `2048`. 

## Notes
### Absence
If an item is not included in any json, it will default to it's true default value.
### Conflicts
If an item is included in multiple jsons, the mod will only apply the tag reprenting the larger stacks. That is, if `"minecraft:dirt"` were included in both `max_stack_size_128` and `"max_stack_size_512`, dirt would stack to 512.