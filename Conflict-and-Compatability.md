This mod probably breaks a lot of things. At the very least, it has the potential to do so. Here are some known issues and their fixes

# Max_stack_size set by DDS overrides MSS set by other datapacks.
Any datapack that relies on `max_stack_size` as a stand-alone data component will conflict with any data driven stacks datapack which assigns that item a max-stack-size. And data-driven-stacks will win.

## Compatability
However, there Data Driven Stacks comes with a compatability feature: it will ignore any stack that has a non-empty `custom-data` component. Adding any custom-data to an item will prevent DDS from setting it's `max-stack-size`.

###Example 
If you wanted your datapack to make a special type of diamond which stacks to 69* but you also want diamonds in general to stack to the other funny number, 420* replacing each mcfunction instance of `diamond[max_stack_size=69]` with `diamond[max_stack_size=69,custom_data={foo:1}]` would solve the compatability issue.

*Neither 69 nor 420 are numbers currently supported by Data Driven Stacks.