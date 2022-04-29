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

