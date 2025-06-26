# Usage of ModeObjects

## Introduction to `ModeObject`

Traditionally, integrating a new game mode, button, or screen into BB+ would involve manually setting up complex UI elements, managing screen transitions, and carefully positioning buttons. This often meant a lot of boilerplate code and trial-and-error for proper alignment.

The `ModeObject` class resolves this issue by serving as a high-level abstraction for an entire Main Menu screen, whether it's an existing one or a completely new, custom screen.

In this section, you'll learn all the essential use-cases for `ModeObject`, from gaining control over existing game selection screens to creating entirely new custom screens from scratch. Shall we take already a look at this class?

## Creating a `ModeObject`

To interact with or create a screen in the game's Main Menu, you must first obtain or create a `ModeObject` instance. The `ModeObject` class provides several convenient static constructors (static methods that return an instance of the class) to help you set up your screens and their buttons.

**Important Pre-requisite:**
You can only create `ModeObject` instances **within the context of the `CustomModesHandler.OnMainMenuInitialize` event handler**. Attempting to create a `ModeObject` outside this event will result in a `System.InvalidOperationException`. This ensures that all UI modifications occur at the correct time during the Main Menu's loading sequence.

### `ModeObject.CreateModeObjectOverExistingScreen(SelectionScreen screen)`

This static constructor allows you to get a `ModeObject` instance that "wraps" an existing screen within the game's Main Menu. This is ideal for scenarios where you want to add new buttons, labels, or other UI elements to a screen that already exists, such as the main mode selection screen.

The `SelectionScreen` enum provides three pre-defined types of selection screens that can be manipulated:

*   **`SelectionScreen.MainScreen`**: Refers to the primary mode selection screen (where you choose between Story, Endless, Challenges, etc.). Internally, this targets the `TutorialPrompt` (one of the components from this screen) object's transform.
*   **`SelectionScreen.ChallengesScreen`**: Refers to the challenges selection screen. Internally, this targets the `PickChallenge` object's transform.
*   **`SelectionScreen.EndlessScreen`**: Refers to the endless mode selection screen. Internally, this targets the `PickEndlessMap` object's transform.

Example Usage:

```csharp
using ModdedModesAPI.ModesAPI;
using UnityEngine; // For debug logging

public class MyCustomModePlugin : BepInEx.BaseUnityPlugin
{
    private void Awake()
    {
        // Register our method to be called when the Main Menu initializes
        CustomModesHandler.OnMainMenuInitialize += OnMainMenuInitialized;
    }

    private void OnMainMenuInitialized()
    {
        // Get a ModeObject instance for the Main Mode Selection Screen
        var myModeObject = ModeObject.CreateModeObjectOverExistingScreen(SelectionScreen.MainScreen);
        Debug.Log($"Successfully obtained ModeObject for: {myModeObject.ScreenTransform.name}");

        // Now you can add buttons or other elements to this existing screen
        myModeObject.StandardButtonBuilder.CreateBlankButton("MyNewButton")
            .AddTextVisual("Custom Mode", out _);

        // If you call this method multiple times for the same screen,
        // it will return the *same* ModeObject instance, not create a duplicate.
        var sameModeObject = ModeObject.CreateModeObjectOverExistingScreen(SelectionScreen.MainScreen);
        Debug.Log($"Are they the same instance? {ReferenceEquals(myModeObject, sameModeObject)}"); // Output: True
    }
}
```

### `ModeObject.CreateBlankScreenInstance(string screenName, bool hasPageSystem, params Vector2[] availablePositions)`

If your goal is to introduce an entirely new screen into the Main Menu, this static constructor is your go-to. When called, it generates a fresh, blank white screen with minimal default UI elements. You'll then use `ModeObject.StandardButtonBuilder` to populate this screen with buttons and other visuals.

*   **`screenName`** (`string`): A unique name for the new screen's root `GameObject` in the Unity hierarchy. This helps with organization and debugging.
*   **`hasPageSystem`** (`bool`): Determines whether this new screen should support a page navigation system. If `true`, the API will automatically create "next" and "previous" page buttons and manage button placement across multiple pages if the `availablePositions` slots are exhausted. If `false`, and you attempt to add more buttons than available positions, a `System.ArgumentOutOfRangeException` will be thrown.
*   **`availablePositions`** (`params Vector2[]`): An array of `Vector2` coordinates defining the "slots" where buttons can be automatically inserted on this screen. These positions are relative to the screen's center (0,0). At least one position **must** be provided; otherwise, a `System.ArgumentException` will be thrown.

Example Usage:

```csharp
using ModdedModesAPI.ModesAPI;
using UnityEngine;

public class MyCustomScreenPlugin : BepInEx.BaseUnityPlugin
{
    private void Awake()
    {
        CustomModesHandler.OnMainMenuInitialize += OnMainMenuInitialized;
    }

    private void OnMainMenuInitialized()
    {
        // Define positions for buttons on our new screen.
        // These will be the "slots" that buttons automatically fill.
        Vector2[] buttonPositions = new Vector2[]
        {
            new Vector2(-100f, 100f), // Top-left area
            new Vector2(100f, 100f),  // Top-right area
            new Vector2(0f, 0f)       // Center
        };

        // Create a new blank screen instance
        var myCustomScreen = ModeObject.CreateBlankScreenInstance("MyCoolCustomScreen", 
                                                                    hasPageSystem: true, 
                                                                    buttonPositions);
        Debug.Log($"Created new blank screen: {myCustomScreen.ScreenTransform.name}");

        // Add a button to our new screen. It will automatically go to the first position.
        myCustomScreen.StandardButtonBuilder.CreateBlankButton("FirstButton")
            .AddTextVisual("Button 1", out _);

        // Add a second button. It will go to the second position.
        myCustomScreen.StandardButtonBuilder.CreateBlankButton("SecondButton")
            .AddTextVisual("Button 2", out _);
        
        // Add a transition button from the Main Screen to our new custom screen.
        var mainScreenObj = ModeObject.CreateModeObjectOverExistingScreen(SelectionScreen.MainScreen);
        mainScreenObj.StandardButtonBuilder.CreateTransitionButton(myCustomScreen)
            .AddTextVisual("Go to Custom Screen", out _);
    }
}
```

## The Properties of the `ModeObject`

A `ModeObject` instance encapsulates various references and functionalities related to the screen it controls. Understanding these properties is key to customizing your UI.

### `ModeObject.StandardButtonBuilder`

This is a read-only field that holds an instance of the `ButtonBuilder` class. The `ButtonBuilder` is your primary tool for creating different types of buttons, labels, and images within the `ModeObject`'s screen. It offers numerous methods to add pre-defined behaviors or to set up custom interactions for your UI elements.

Example:
```csharp
var modeObj = ModeObject.CreateModeObjectOverExistingScreen(SelectionScreen.MainScreen);
modeObj.StandardButtonBuilder.CreateBlankButton("MyButton"); // Accessing the builder
```

### `ModeObject.ScreenTransform`

This read-only field provides a direct reference to the `RectTransform` component of the screen's root `GameObject` that this `ModeObject` is assigned to. `RectTransform` is fundamental for manipulating the position, size, and layout of UI elements in Unity.

Example:
```csharp
var modeObj = ModeObject.CreateModeObjectOverExistingScreen(SelectionScreen.MainScreen);
RectTransform screenRect = modeObj.ScreenTransform;
Debug.Log($"Screen name: {screenRect.name}, Size: {screenRect.sizeDelta}");
```

### `ModeObject.ToolTipControl`

This field provides a reference to the `TooltipController` component attached to the screen. The `TooltipController` is responsible for displaying and managing tooltips that appear when the cursor hovers over certain UI elements.

By default, the `TooltipController` component is disabled (`enabled = false`) on a `ModeObject`. It is automatically enabled only when the `ModeObject.StandardButtonBuilder.AddTooltipAnimation()` method is used for the first time on a button within that screen. You generally won't need to manually enable or disable it.

Example (accessing after it's enabled by a button):
```csharp
// Assume 'modeObj' has a button with AddTooltipAnimation applied
if (modeObj.ToolTipControl != null)
{
    Debug.Log($"TooltipController enabled: {modeObj.ToolTipControl.enabled}");
    // You could potentially modify tooltip properties here if needed
}
```

### `ModeObject.Background`

This property allows you to get or set the `Sprite` used by the background `Image` component of the screen.

**Important Restriction:** You **cannot** change the background of screens obtained via the `SelectionScreen` enum (e.g., `MainScreen`, `ChallengesScreen`, `EndlessScreen`). This property is only mutable for `ModeObject` instances created using `ModeObject.CreateBlankScreenInstance()`. Attempting to set the `Background` on a pre-existing game screen will result in a `System.InvalidOperationException`.

Example (for a custom screen):
```csharp
using UnityEngine.UI; // For Image component

// Assume 'myCustomBackgroundSprite' is a loaded Sprite
var myCustomScreen = ModeObject.CreateBlankScreenInstance("MyBgScreen", false, Vector2.zero);
myCustomScreen.Background = myCustomBackgroundSprite; // This will work
Debug.Log($"Background set to: {myCustomScreen.Background.name}");
```

### `ModeObject.DescriptionText`

This field provides a reference to the `TextMeshProUGUI` object on the screen that is used to display button descriptions (typically found at the bottom of selection screens).

**WARNING:** **Do not use this getter on a pre-existing screen from the Main Menu (`SelectionScreen.MainScreen`, etc.)**. This property is intended primarily for custom screens created with `CreateBlankScreenInstance()`. If you use `ModeObject.StandardButtonBuilder.AddDescriptionText()` on a custom screen for the first time, this `TextMeshProUGUI` object will be automatically created and its reference stored here. Accessing it on existing game screens is blocked by default to prevent unintended modifications to core UI elements and will throw a `System.NotSupportedException`.

Example (for a custom screen after a description is added):
```csharp
var myCustomScreen = ModeObject.CreateBlankScreenInstance("MyDescScreen", false, Vector2.zero);
var button = myCustomScreen.StandardButtonBuilder.CreateBlankButton("TestDescButton").AddTextVisual("Test Button", out _);
myCustomScreen.StandardButtonBuilder.AddDescriptionText(button, "MyCustomDescriptionKey");

// Now you can access and modify the DescriptionText properties for your custom screen
myCustomScreen.DescriptionText.color = Color.blue;
myCustomScreen.DescriptionText.fontSize = 28;
```

## Methods of `ModeObject`

### `ModeObject.SetThePageButtonsAxis(Vector2 offset)`

This method allows you to adjust the position of the "next page" and "previous page" buttons on screens that support a page system.

**WARNING:** This method can only be used on `ModeObject` instances that:
1.  Were created with `hasPageSystem: true` (for custom screens).
2.  Or are pre-existing game screens that inherently support pages (`SelectionScreen.MainScreen`, `ChallengesScreen`, `EndlessScreen`).

Attempting to call this method on a `ModeObject` that does not support pages or is not allowed to change button positions will throw a `System.InvalidOperationException`.

The `offset` parameter defines how much the page buttons will move from their default positions. It's important to understand how this offset is applied:

*   **Y-axis:** The `y` component of `offset` will directly set the new Y-coordinate for both page buttons.
*   **X-axis:** The `x` component of `offset` acts as an *additional offset* to their default horizontal positions. The page buttons are typically positioned symmetrically around the center of the screen (e.g., at `(-230, Y)` and `(230, Y)`). The `offset.x` value you provide will be **added** to these default X positions. A positive `offset.x` will shift both buttons further outwards, while a negative `offset.x` will move them closer to the center. There's an internal limit to prevent them from overlapping too much or going too far off-screen.

Refer to the visual example below for a clearer understanding of how the default X positions are structured:

![8OuMUc3Qf4](https://github.com/user-attachments/assets/7d347b12-52dc-46d9-a22a-8e9f75d082d9)

Example:

```csharp
using ModdedModesAPI.ModesAPI;
using UnityEngine;

public class MyPageOffsetPlugin : BepInEx.BaseUnityPlugin
{
    private void Awake()
    {
        CustomModesHandler.OnMainMenuInitialize += OnMainMenuInitialized;
    }

    private void OnMainMenuInitialized()
    {
        // Get the ModeObject for the Main Screen (which supports pages)
        var mainModeObject = ModeObject.CreateModeObjectOverExistingScreen(SelectionScreen.MainScreen);

        // Move page buttons higher up (Y=50) and slightly closer to the center (shift X by 20).
        mainModeObject.SetThePageButtonsAxis(new Vector2(20f, 50f));

        // You can check it out in the screen now
    }
}
```