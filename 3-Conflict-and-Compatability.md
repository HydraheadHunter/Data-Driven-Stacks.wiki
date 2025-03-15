This mod probably breaks a lot of things. At the very least, it has the potential to do so. Here are some known issues and their fixes

# Max_stack_size set by DDS overrides MSS set by other datapacks.
Any datapack that relies on `max_stack_size` as a stand-alone data component will conflict with any DDS datapack, and data-driven-stacks will win.

## Compatability
DDS has an in-built compatability feature to address this potential issue. Any stack with a non-empty `custom-data` component will be ignored by DDS when it is over-writing items `max_stack_size`s.

### Example 
If you have a datapack that creates a special type of diamond which stack to `69`, but you want diamonds in general to stack to `420`, you can do this by setting up your DDS datapack as normal, and then going into your other datapack and replacing each instance of `diamond[max_stack_size=69]` in your mcfunction code with `diamond[max_stack_size=69,custom_data={foo:1}]`.