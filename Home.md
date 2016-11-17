# Introduction

CompatLayer is a small library/mod that allows you to write mods that run on 1.10.2 and 1.11 with the same binary jar. At least upto some point. At the very least it helps to minimize the source changes between your 1.10.2 version and 1.11 version of your mod in case you do need to have two versions for whatever reason.

How does it work? Basically CompatLayer is nothing more then a set of classes and functions that help abstract away the differences between 1.10.2 and 1.11. At this moment it contains:

* **CompatBlock**: A simple extension of Block that overrides methods that have changed in 1.11 and calls CompatLayer specific versions that you can override instead in your code. Currently supports 'neighborChanged' and 'onBlockActivated'
* **CompatItem**: A simple extension of Item that basically does the same thing as CompatBlock but then for items. Currently contains 'onItemRightClick'
* **CompatInventory**: an interface that inherits from IInventory and adds a default implementation for the new func_191420_l function.
* **CompatSidedInventory**: same for ISidedInventory.
* **ChatTools**: contains a simple message 'addChatMessage' that avoids the new parameter that player.addChatComponentMessage() has.
* **ItemStackTools**: this is the biggest reason for this mod. ItemStack handling has changed a lot in 1.11. Basically itemstacks are never 'null'. Instead there is a new empty itemstack. This class makes abstraction of that. If you carefully go through all your code that uses itemstacks and replace all calls and tests (especially things like 'stack = null' or 'if (stack == null)') with methods from this class.

In addition to that you also have to do the following to make sure your mod runs on 1.10.2 and 1.11:

* Make sure your modid is lowercase
* Make sure *all* your resource files (lang files, json files, texture files, ...) are lowercase!
* Make sure all your registry names for blocks and items are lowercase.

If you had to change the case of some of the above things and you need your 1.10.2 mod to be compatible with old worlds you have to add a FMLMissingMappingsEvent to your code like this:

> @Mod.EventHandler
>    public void onMissingMapping(FMLMissingMappingsEvent event) {`
>         logger.info("Repairing missing mappings");` 
`@Mod.EventHandler`

`    public void onMissingMapping(FMLMissingMappingsEvent event) {`

`        logger.info("Repairing missing mappings");`
        `for (FMLMissingMappingsEvent.MissingMapping mapping : event.get()) {`
            `String resourcePath = mapping.resourceLocation.getResourcePath().toLowerCase();`
            `if (mapping.type == GameRegistry.Type.BLOCK) {`
                `if (ModBlocks.GEAR_SWAPPER_GLASS.equals(resourcePath)) {`
                    `mapping.remap(ModBlocks.glassGearSwapperBlock);`
                `} else if (ModBlocks.GEAR_SWAPPER_WOOD.equals(resourcePath)) {`
                    `...`
                `}`
            `} else if (mapping.type == GameRegistry.Type.ITEM) {`
                `if ("emptyitem".equals(resourcePath)) {`
                    `mapping.remap(ModItems.forceEmptyItem);`
                `} else if (ModBlocks.GEAR_SWAPPER_GLASS.equals(resourcePath)) {`
                    `mapping.remap(Item.getItemFromBlock(ModBlocks.glassGearSwapperBlock));`
                `} else if (ModBlocks.GEAR_SWAPPER_IRON.equals(resourcePath)) {`
                    `...`
                `}`
            `}`
        `}`

    `}`

