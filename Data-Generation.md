# Basic Setup

1. Create a new package with the name `data`.
2. Create a new Class called `DataGenerationHandler` inside of the `data` package
3. Add a `@Mod.EventBusSubscriber(bus = Mod.EventBusSubscriber.Bus.MOD,modid = "<mod_id>")` Annotation on top of the class
4. Add a `public static void` method with a `GatherDataEvent` as param to the `DataGenerationHandler` and Annotate it with `@SubscribeEvent`

Your file structure should now look like this:

![image](https://user-images.githubusercontent.com/14293974/165994266-0e900f52-0398-489e-914d-dadf7c51b400.png)

Your `DataGenerationHandler` now should look like this:

![image](https://user-images.githubusercontent.com/14293974/165997243-032be0af-7ee9-4c36-be10-999ad44a15fc.png)

**Don't forget to replace `<mod_id>` with your mod id!**

We need add ManasCore to the runData task of your mod. This can be done by adding `'--existing-mod', "manascore"` to the run config args in your `build.grade`

```gradle
minecraft {
    //...
    runs {
        //Other run configs

        data {
            workingDirectory project.file('run')


            property 'forge.logging.markers', 'REGISTRIES'

            property 'forge.logging.console.level', 'debug'

            // Specify the modid for data generation, where to output the resulting resource, and where to look for existing resources.
            args '--mod', "${modId}", '--all', '--output', file('src/generated/resources/'), '--existing', file('src/main/resources/'),'--existing-mod', "manascore"

            mods {
                <mod_id> {
                    source sourceSets.main
                }
            }
        }
        //Other run configs
    }
}
```

# Blocks

1. Create a new Class in your `data` package which extends `com.github.manasmods.manascore.data.gen.BlockStateProvider`
2. Implement the missing Method and the Constructor (your IDE should be able to generate those)
3. Remove the `modId` param from the constructor and replace the `modId` in the `super` statement with your mod id.
4. Register the DataGenerator in the `onGatherData` method of the `DataGenerationHandler` class using `e.getGenerator().addProvider(new ModBlockStateProvider(e));`

Your `DataGenerationHandler` should now look like this:

![image](https://user-images.githubusercontent.com/14293974/165998998-76e5bc5a-a6c0-4cee-a707-da28494f5050.png)

Your custom `BlockStateProvider` should now look like this:

![image](https://user-images.githubusercontent.com/14293974/165999076-c8bfc06a-a73a-4ac1-afcb-079ab7af2c34.png)

To generate a json file for a block call one of the following methods from inside of the `generate` method of your BlockStateProvider class

- `defaultBlock` for Blocks with a single texture
- `pillar` for Blocks like Logs or Pillars
- `stairs` for Stairs
- `slab` for Slabs
- `nonRotatablePillar` for Blocks only the default blockstate and a texture like Pillars (different top/bottom and side textures)

And then run the `runData` gradle task.

## Example

```java
public class ModBlockStateProvider extends BlockStateProvider {
    public ModBlockStateProvider(GatherDataEvent gatherDataEvent) {
        super(gatherDataEvent, "<mod_id>");
    }

    @Override
    protected void generate() {
        defaultBlock(Blocks.OAK_PLANKS);
        pillar(Blocks.OAK_LOG);
        stairs(Blocks.OAK_STAIRS, Blocks.OAK_PLANKS);
        slab(Blocks.OAK_SLAB, Blocks.OAK_PLANKS);
        nonRotatablePillar(CustomBlocks.FAKE_OAK_LOG, mcLoc("block/oak_log_top"), mcLoc("block/oak_log"));
        //Stairs with overlay
        stairs(CustomBlocks.GRASS_BLOCK_STAIRS, mcLoc("block/grass_block_top"), mcLoc("block/dirt"), mcLoc("block/grass_block_side"), mcLoc("block/grass_block_side_overlay"));
        //Slab with overlay
        slab(CustomBlocks.GRASS_BLOCK_SLAB, Blocks.GRASS_BLOCK, mcLoc("block/grass_block_top"), mcLoc("block/dirt"), mcLoc("block/grass_block_side"), mcLoc("block/grass_block_side_overlay"));
        //Slab with different top and side textures
        slab(CustomBlocks.OAK_LOG_SLAB, Blocks.OAK_LOG, mcLoc("block/oak_log"), mcLoc("block/oak_log_top"));
        //Stairs with different top and side textures
        stairs(CustomBlocks.OAK_LOG_STAIRS, mcLoc("block/oak_log"), mcLoc("block/oak_log_top"));
        //Slab with top texture on bottom part
        sidedSlab(CustomBlocks.PODZOL_SLAB, Blocks.PODZOL, mcLoc("block/podzol_top"), mcLoc("block/dirt"), mcLoc("block/podzol_side"));
        //Stairs with top texture on bottom part
        sidedStairs(CustomBlocks.PODZOL_STAIRS, mcLoc("block/podzol_top"), mcLoc("block/dirt"), mcLoc("block/podzol_side"));
    }
}
```

# Items

1. Create a new Class in your `data` package which extends `com.github.manasmods.manascore.data.gen.ItemModelProvider`
2. Implement the missing Method and the Constructor (your IDE should be able to generate those)
3. Remove the `modId` param from the constructor and replace the `modId` in the `super` statement with your mod id.
4. Register the DataGenerator in the `onGatherData` method of the `DataGenerationHandler` class using `e.getGenerator().addProvider(new ModItemModelProvider(e));`

Your `DataGenerationHandler` should now look like this:

![image](https://user-images.githubusercontent.com/14293974/166000920-4c6850ae-c981-47fe-9a52-b3171d1d2502.png)

Your custom `ItemModelProvider` should now look like this:

![image](https://user-images.githubusercontent.com/14293974/166001081-a1665067-9f50-49a3-a6c9-64f42c7c5b80.png)

To generate a json file for an Item call one of the following methods from inside of the `generate` method of your ItemModelProvider class

- `singleTexture` for items like Diamonds
- `handheldSingleTexture` for handheld items like Sword or Pickaxes

And then run the `runData` gradle task.

## Example

```java
public class ModItemModelProvider extends ItemModelProvider {
    public ModItemModelProvider(GatherDataEvent gatherDataEvent) {
        super(gatherDataEvent, "<mod_id>");
    }

    @Override
    protected void generate() {
        singleTexture(Items.DIAMOND);
        handheldSingleTexture(Items.DIAMOND_AXE);
    }
}
```

# Translations

1. Create a new Class in your `data` package which extends `com.github.manasmods.manascore.data.gen.LanguageProvider`
2. Implement the missing Method and the Constructor (your IDE should be able to generate those)
3. Remove the `modId` param from the constructor and replace the `modId` in the `super` statement with your mod id.
4. Register the DataGenerator in the `onGatherData` method of the `DataGenerationHandler` class using `e.getGenerator().addProvider(new ModLanguageProvider(e));`

Your `DataGenerationHandler` should now look like this:

![image](https://user-images.githubusercontent.com/14293974/166003385-3f66e155-137d-4058-9730-6822e6df297e.png)

Your custom `LanguageProvider` should now look like this:

![image](https://user-images.githubusercontent.com/14293974/166003570-498faf59-8dbd-4e47-906a-09a88632fa84.png)

To generate the lang json file use the `add` method from inside of the `generate` method of your LanguageProvider class and then run the `runData` gradle task.

## Example

```java
public class ModLanguageProvider extends LanguageProvider {

    public ModLanguageProvider(GatherDataEvent gatherDataEvent) {
        super(gatherDataEvent, "<mod_id>");
    }

    @Override
    protected void generate() {
        add(Items.DIAMOND, "Diamond");
        add("itemGroup.Combat", "Combat");
        add(Blocks.AIR, "Air");
    }
}
```

# Recipes

1. Create a new Class in your `data` package which extends `com.github.manasmods.manascore.data.gen.RecipeProvider`
2. Implement the missing Method and the Constructor (your IDE should be able to generate those)
3. Register the DataGenerator in the `onGatherData` method of the `DataGenerationHandler` class using `e.getGenerator().addProvider(new ModRecipeProvider(e));`

Your `DataGenerationHandler` should now look like this:

![image](https://user-images.githubusercontent.com/14293974/166007084-ea8acf24-f39f-4d79-92fc-122d76dc3a15.png)

Your custom `RecipeProvider` should now look like this:

![image](https://user-images.githubusercontent.com/14293974/166008133-57c485d3-c5be-420d-af09-d05ece72dad3.png)

To generate the recipe json file use one of the countless methods from inside of the `generate` method of your LanguageProvider class and then run the `runData` gradle task.

## Example

```java
public class ModRecipeProvider extends RecipeProvider {

    public ModRecipeProvider(GatherDataEvent gatherDataEvent) {
        super(gatherDataEvent);
    }

    @Override
    protected void generate(Consumer<FinishedRecipe> pFinishedRecipeConsumer) {
        allSmeltingRecipes(pFinishedRecipeConsumer, Ingredient.of(Items.BEEF), Items.COOKED_BEEF, 0.35F, 200, 600, 100);
        //Slab Examples
        slab(pFinishedRecipeConsumer, Blocks.QUARTZ_SLAB, Blocks.CHISELED_QUARTZ_BLOCK, Blocks.QUARTZ_BLOCK, Blocks.QUARTZ_PILLAR);
        slab(pFinishedRecipeConsumer, Blocks.OAK_SLAB, Blocks.OAK_PLANKS);
        slab(pFinishedRecipeConsumer, Blocks.QUARTZ_SLAB, Tags.Items.STORAGE_BLOCKS_QUARTZ);
        //Stairs Examples (8 stairs per craft)
        stairs(pFinishedRecipeConsumer, Blocks.QUARTZ_STAIRS, Blocks.CHISELED_QUARTZ_BLOCK, Blocks.QUARTZ_BLOCK, Blocks.QUARTZ_PILLAR);
        stairs(pFinishedRecipeConsumer, Blocks.OAK_STAIRS, Blocks.OAK_PLANKS);
        stairs(pFinishedRecipeConsumer, Blocks.QUARTZ_STAIRS, Tags.Items.STORAGE_BLOCKS_QUARTZ);
        //Stairs Examples (4 stairs per craft)
        stairs(pFinishedRecipeConsumer, false, Blocks.QUARTZ_STAIRS, Blocks.CHISELED_QUARTZ_BLOCK, Blocks.QUARTZ_BLOCK, Blocks.QUARTZ_PILLAR);
        stairs(pFinishedRecipeConsumer, false, Blocks.OAK_STAIRS, Blocks.OAK_PLANKS);
        stairs(pFinishedRecipeConsumer, false, Blocks.QUARTZ_STAIRS, Tags.Items.STORAGE_BLOCKS_QUARTZ);
        //Stairs to Blocks
        stairsToBlock(pFinishedRecipeConsumer, Blocks.QUARTZ_STAIRS, Blocks.QUARTZ_BLOCK);
        //Slabs to Blocks
        slabsToBlock(pFinishedRecipeConsumer, Blocks.QUARTZ_SLAB, Blocks.QUARTZ_BLOCK);
    }
}
```

# Tags

1. Create a new Class in your `data` package which extends `com.github.manasmods.manascore.data.gen.BlockTagProvider`
2. Implement the missing Method and the Constructor (your IDE should be able to generate those)
3. Remove the `modId` param from the constructor and replace the `modId` in the `super` statement with your mod id.
4. Create a new Class in your `data` package which extends `com.github.manasmods.manascore.data.gen.ItemTagProvider`
5. Implement the missing Method and the Constructor (your IDE should be able to generate those)
6. Remove the `modId` param from the constructor and replace the `modId` in the `super` statement with your mod id.
7. Create a new instance of your BlockTagProvider and store it in a local variable inside of the `onGatherData` method of the `DataGenerationHandler` class
8. Register the BlockTagProvider in the `onGatherData` method of the `DataGenerationHandler` class using `event.getGenerator().addProvider(modBlockTagProvider)`
9. Register the ItemTagProvider in the `onGatherData` method of the `DataGenerationHandler` class using  `event.getGenerator().addProvider(new ModItemTagProvider(e, blockTagProvider));`

Your `DataGenerationHandler` should now look like this:

![image](https://user-images.githubusercontent.com/14293974/166441346-1e24f345-0706-469c-90a6-81164a0da26e.png)

Your custom `BlockTagProvider` should now look like this:

![image](https://user-images.githubusercontent.com/14293974/166441518-a38e3a19-14b4-41bd-80e1-0fc73ff8403f.png)

Your custom `ItemTagProvider` should now look like this:

![image](https://user-images.githubusercontent.com/14293974/166441556-6fc9153f-5e74-4a2e-92eb-bc21b5ec3596.png)

To generate the tag files use the `tag` or `copy` methods from inside of the `generate` method of your BlockTagProvider / ItemTagProvider class and then run the `runData` gradle task.

## Item Example

```java
public class ModItemTagProvider extends ItemTagProvider {
    public ModItemTagProvider(GatherDataEvent gatherDataEvent, BlockTagProvider blockTagProvider) {
        super(gatherDataEvent, "<mod_id>", blockTagProvider);
    }

    @Override
    protected void generate() {
        tag(ItemTags.FISHES).add(Items.TROPICAL_FISH);
    }
}
```

## Block Example

```java
public class ModBlockTagProvider extends BlockTagProvider {
    public ModBlockTagProvider(GatherDataEvent gatherDataEvent) {
        super(gatherDataEvent, "<mod_id>");
    }

    @Override
    protected void generate() {
        tag(BlockTags.LOGS).add(Blocks.OAK_LOG, Blocks.BIRCH_LOG);
        mineableWithAxe(Blocks.OAK_LOG); //Special Tas which doesn't need to be applied on the Item
        mineableWithPickaxe(Blocks.STONE); //Special Tas which doesn't need to be applied on the Item
        mineableWithShovel(Blocks.DIRT); //Special Tas which doesn't need to be applied on the Item
        mineableWithHoe(Blocks.POTATOES); //Special Tas which doesn't need to be applied on the Item
    }
}

public class ModItemTagProvider extends ItemTagProvider {
    public ModItemTagProvider(GatherDataEvent gatherDataEvent, BlockTagProvider blockTagProvider) {
        super(gatherDataEvent, "<mod_id>", blockTagProvider);
    }

    @Override
    protected void generate() {
        copy(BlockTags.LOGS, ItemTags.LOGS);
    }
}
```