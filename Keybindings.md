# Creating a Keybinding

1. Create a new class called `Keybindings`
2. Add a `static final KeybindingCategory` Field to the `Keybindings` class
3. Add a `static final ManasKeybinding` Field to the `Keybindings` class
4. Register the `ManasKeybinding` in your Mod Constructor using the `KeybindingRegistry.register` method

## Example

```java
public class ExampleModKeybindings {
    //Example Category (translation key for this is manascore.category.example)
    private static final KeybindingCategory EXAMPLE_CATEGORY = KeybindingCategory.of("example");
    //Example Keybinding
    private static final ManasKeybinding EXAMPLE_KEYBINDING = new ManasKeybinding("example_mod.keybinding.example", InputConstants.KEY_NUMPAD0, EXAMPLE_CATEGORY, () -> {
        System.out.println("Example Keybinding!");
    });
}

@Mod("example_mod")
public class ExampleMod {
    public ExampleMod(){
        KeybindingRegistry.register(ExampleModKeybindings.EXAMPLE_KEYBINDING);
    }
}

```