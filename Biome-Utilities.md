# BiomeGenerationSettingsHelper
Is a functional version of Minecrafts `BiomeGenerationSettings.Builder` class and can be converted into it using the `toBuilder()` method.

# MobSpawnHelper
Is a functional version of Minecrafts `MobSpawnSettings.Builder` class and can be converted into it using the `toBuilder()` method.
# BiomeBuilder
Is basically an extended version of Minecrafts `Biome.BiomeBuilder` class.
It provides some default settings for specific biome types.

Currently supported Biome Types:
- Forest (use `BiomeBuilder.forest` to create a `BiomeBuilder`)

If your Biome Type isn't supported yet, just create a new `BiomeBuilder` object and provide the needed constructor params.