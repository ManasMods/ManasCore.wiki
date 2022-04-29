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

And then run the `runData` gradle task.

Example:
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
    }
}
```

# Items
1. Create a new Class in your `data` package which extends `com.github.manasmods.manascore.data.gen.ItemModelProvider`
2. Implement the missing Method and the Constructor (your IDE should be able to generate those)
3. Remove the `modId` param from the constructor and replace the `modId` in the `super` statement with your mod id.
4. Register the DataGenerator in the `onGatherData` method of the `DataGenerationHandler` class using `e.getGenerator().addProvider(new ModBlockStateProvider(e));`

Your `DataGenerationHandler` should now look like this:

![image](https://user-images.githubusercontent.com/14293974/166000920-4c6850ae-c981-47fe-9a52-b3171d1d2502.png)

Your custom `ItemModelProvider` should now look like this:

![image](https://user-images.githubusercontent.com/14293974/166001081-a1665067-9f50-49a3-a6c9-64f42c7c5b80.png)

To generate a json file for an Item call one of the following methods from inside of the `generate` method of your ItemModelProvider class 
- `singleTexture` for items like Diamonds
- `handheldSingleTexture` for handheld items like Sword or Pickaxes

And then run the `runData` gradle task.

Examples:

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