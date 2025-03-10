Data Driven Stacks changes a part of the code to do with stack validation to allow for larger stacks. Uninstalling it is perfectly safe if you never created any stacks larger than the vanilla `max_stack_size` cap of `99`. If you have created stacks of 100+ items, there are some prepatory steps you can follow to safely uninstall DDS.

If you do not follow these steps, it will result in **the loss of all but 1 item from all item stacks sized 100+**, as the game resolves the validation failure having too large a stack size creates by re-defaulting the stack's size to 1. 

There is nothing I can do to change this behavior: if you don't want to lose upwards of 99 items per over-sized stack, follow the steps below to uninstall the mod safely.

# Pre-uninstall Steps
## Make a back up of your world.
Do it. Seriously.

## Change your Datapack for compatability.
Remove all items from `max_stack_size_[100+].jsons`. Put all items removed this way into the `max_stack_size_99_.json`. When you've done that, reload your datapacks

## Find every stack with 100+ items in it and reduced it to 99.
Doing so manually or using commands, reduce the stack-size of every item stack in every chest, barrel, shulker_box, shulker_box item, hopper, dropper, dispensor, crafter, furance, decorative pot, villager inventory, player inventory, ender chest, item entity, and so-on.

## Make another back up of your world.
I know you didn't do it the first time I said it, so I'm saying it again. Seriously, do it. _**MAKE A BACK UP.**_

## Uninstall the mod
Uninstall the mod.

## Check for instability
Once you've uninstalled the mod, you'll need to check for instability in your world. Go to places in your world that have items. See if the game crashes; it shouldn't, the invalid stack error isn't supposed to cause crashes. But, if it does, reinstall the mod, check those locations for the offending stacks, correct them, refresh your backup, and uninstall the mod again and continue your stability check.