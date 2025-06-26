# CustomModeHandler

## Introduction and Usage

The `CustomModesHandler` static class is the central entry point for interacting with the ModdedModesAPI. It manages the registration process for any mods or listeners that wish to add their own screens or custom UI elements to the Main Menu, and it's responsible for invoking the event that initiates this registration.

To begin creating your custom `ModeObject` instances and adding UI elements, you **must** register a listener to the `CustomModesHandler.OnMainMenuInitialize` event. This registration should typically occur only once, for example, within your plugin's `Awake()` method.

Here's a small code block that exemplifies this process:

```csharp
using ModdedModesAPI.ModesAPI;
using BepInEx;
using UnityEngine;

// Your main BepInEx plugin class
[BepInPlugin("com.anothername.yourmodid.yourplugin", "My Awesome Baldi Mod", "1.0.0")]
public class MyPlugin : BaseUnityPlugin
{
    private void Awake()
    {
        // Add a listener to an event from the API, which is called every time the Main Menu loads.
        CustomModesHandler.OnMainMenuInitialize += OnMainMenuInitialized;
        Logger.LogInfo("Registered OnMainMenuInitialize listener.");
    }

    private void OnMainMenuInitialized()
    {
        // Your code to create ModeObjects, screens, and buttons goes here.
        // For example:
        // var myModeObject = ModeObject.CreateModeObjectOverExistingScreen(SelectionScreen.MainScreen);
        // myModeObject.StandardButtonBuilder.CreateBlankButton("MyCustomButton").AddTextVisual("Hello World!", out _);
        
        Logger.LogInfo("Main Menu initialized event triggered! Creating custom UI elements...");
    }
}
```

Once you've registered your handler, you are free to add as many screens, buttons, and other UI elements as your mod requires! The next sections will delve into how you actually create and manipulate `ModeObject` instances.

**Important Note on `OnMainMenuInitialize`:**
This event is called *every time* the Main Menu loads (e.g., when you return to the Main Menu from a level, or when the game first starts). If your custom screen or UI elements require loading custom assets (like sprites, audio, or prefabs), it is crucial to manage these assets carefully. You should load your custom assets only **once** to avoid redundant loading and unnecessary memory usage increase with each Main Menu reload. Consider using a tool for managing that, such as the [Baldi's Basics Plus Dev API (by MissingTextureMan101)](https://gamebanana.com/mods/383711).