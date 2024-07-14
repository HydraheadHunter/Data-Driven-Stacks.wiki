This mod was first conceived to increase max_stack_sizes, but it's also possible to make them smaller.

Let's take the example `max_stack_size_4.json` from [datapack](https://github.com/HydraheadHunter/Data-Driven-Stacks/wiki/Datapack) and add an item to it.
```{
"values": [
"minecraft:totem_of_undying",
"minecraft:enchanted_golden_apple"
]
}
```
Both of these items will have their `max_stack_size` set to `4`, increasing the value for totems of undying while decreasing it for enchanted golden apples. Note that stacks which already exist in the world containing more than four enchanted golden apples will not be affected until the number of enchanted golden apples in them is reduced to or below 4. See next point.

# Overloaded Stacks Are Inert.
Say for the sake of example, you're using a datapack whic has assigned dirt to stack to 512. But after playing with it for a while you felt it was too strong and decided to move dirt down to 256. When you reload the 'dirt-nerfed' datapack, your 512x dirt stacks will still exist in the world despite the fact that dirt should only stack to 256 now. These are '`overloaded` stacks' and the mod comes with a few safety features to prevent overloaded stacks from crashing the game or losing you out on items.

1.For any given target value for max_stack_size, the max_stack_size component of a stack will only ever be changed if the stack's current item count is equal to or less than the target. In the dirt example, a `257x` stack of `dirt[max_stack_size=512]` will not become a stack of dirt[max_stack_size=256]` until at least one dirt is removed from the stack. Once it is at or below the target value, and only then, will the component be updated.
2. Stacks of the same item that have different max_stack_sizes but are otherwise identical stack. This means if you pick up that 257xdirt stack, it will merge into and <256x,256m stack of dirt, so you don't need to individually break it up, or spit it onto the ground. You won't be able to place it back down as a 257x stack of dirt once you've picked it up though: trying to put it into an empty stack will fill the stack and leave you still holding one dirt.