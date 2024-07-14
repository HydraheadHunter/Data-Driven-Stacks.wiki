Do whatever you want forever, but if you're gonna modify my code, here are some things you should probably like to know

## Increasing the max_stack_size cap
Why anyone would need an item to stack to more than 2048 is beyond me, but if you're eldrich like that, I've made it both straight forward and easy.

In `src/main/java/hydraheadhunter.datastacks.DataDrivenStacks, change the value of `MAX_STACK_SIZE_CAP`. If you do this, you'll still need to add support for numbers greater than 2048. See the next Section 

## Adding Data Support for an individual a New Number

To add support for a new number, there are three places in the code that need modified.
1. In `main/java/hydraheadhunter.datastacks.util.ModTags`add a field for your new number's item tag by copying an existing field and passing it's register call a unique string.
2. In that same class, change the `addReloadListeners()` method by calling the `addReloadListeners` line with the same unique string.
3. In `main/java/hydraheadhunter.datastacks.mixin.ItemStack_SizeMixin` change the `updateMaxStackSizeWithTag(cir)` method by duplicating an `else if` clause. Change the Field being checked to your field, and change the number being passed to your desired number.

Whatever you use as your unique string when registering the field and adding the reloadlistener will also need to be the name of your .json file for that number.

## Stack Count Rendering.
My code modifies how a stack's count is rendered in `client/java/hydraheadhunter.datastacks.mixin.client.DrawContextMixin`. If you'd like your version of the mod to render stack count differently, or you decide it's a good idea to abandon god and increase the max stack cap beyond four digits in to the realm of ten-thousandaires, well, this is the place in the code for you!