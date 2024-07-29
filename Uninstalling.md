Data Driven Stacks changes a part of the code to do with stack validation to allow for larger stacks. Uninstalling it is perfectly safe if you never created any stacks larger than the vanilla `max_stack_size` cap of `99` but if you have there are some prepatory steps you'll need to complete to uninstall safely.

# Pre-uninstall Steps
## Make a back up of your world.
Do it. Seriously.

## Change your Datapack for compatability.
Remove all items from `max_stack_size_[100+].jsons`. Put all items removed this way into the `max_stack_size_99_.json`. When you've done that, reload your datapacks

## Find every stack with 100+ items in it and reduced it to 99.
Doing so manually or using commands, reduce the stack-size of every item stack in every chest, barrel, shulker_box, shulker_box item, hopper, dropper, dispensor, crafter, furance, decorative pot, villager inventory, player inventory, ender chest, and item entity.

## Make another back up of your world.
I know you didn't do it the first time I said it, so I'm saying it again. Seriously, do it. _**MAKE A BACK UP.**_

## Uninstall the mod
Uninstall the mod.

## Check for instability
Once you've uninstalled the mod, you'll need to check for instability in your world. Go to places in your world that have items. See if the game crashes. If it does, reinstall the mod, check those locations for the offending stacks, correct them, refresh your backup, and uninstall the mod again and continue your stability check.