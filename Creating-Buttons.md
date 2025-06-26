# Creating Buttons

## Introduction

With a solid understanding of the `ModeObject` class and its capabilities, it's time to learn how to implement interactive buttons into the Main Menu! This section will guide you through the process, focusing on the extensive possibilities offered by the `ModeObject.StandardButtonBuilder` and the `ButtonExtensions` helper class.

## Button Positioning in Blank Screens

When adding buttons to pre-existing game screens (like the `MainScreen`), buttons will automatically attempt to follow the positioning and sizing patterns of other existing buttons to maintain a consistent UI. A crucial detail for these screens is that the `sizeDelta`'s Y-axis of your custom button will always correspond to the existing buttons' Y-axis to ensure proper alignment and a uniform look.

However, for blank screens you create using `ModeObject.CreateBlankScreenInstance()`, the positioning works differently. You define specific "slots" where buttons will be placed. Let's illustrate with a code example:
```csharp
CustomModesHandler.OnMainMenuInitialize += () =>
{
    // Creates a new blank screen instance.
    // The three Vector2 values (0f, 65f), (-75f, 0f), (75f, 0f) define the positions for buttons on this screen.
    var templateObject = ModeObject.CreateBlankScreenInstance("MyCustomScreen", false,
        new Vector2(0f, 65f),   // Position for the 1st button
        new Vector2(-75f, 0f),  // Position for the 2nd button
        new Vector2(75f, 0f)    // Position for the 3rd button
    );

    // This button will automatically be placed at the first defined position: new Vector2(0f, 65f)
    templateObject.StandardButtonBuilder.CreateBlankButton("ExampleButton1")
        .AddTextVisual("Example Button One", out _); 

    // This button will be placed at the second defined position: new Vector2(-75f, 0f)
    templateObject.StandardButtonBuilder.CreateBlankButton("ExampleButton2")
        .AddTextVisual("Example Button Two", out _); 

    // This button will be placed at the third defined position: new Vector2(75f, 0f)
    templateObject.StandardButtonBuilder.CreateBlankButton("ExampleButton3")
        .AddTextVisual("Example Button Three", out _); 
};
```

As you can see, the `ModeObject.CreateBlankScreenInstance()` static constructor takes `params Vector2[] availablePositions`. When you then create a new button using `templateObject.StandardButtonBuilder.CreateBlankButton()`, that button will automatically be placed at the next available position defined in the constructor's `availablePositions` array.

What happens if you try to create a fourth button when only three positions are defined?
*   If the blank screen was created with `hasPageSystem: true`, it will automatically create a new page and insert the button into the first position of that new page (i.e., `new Vector2(0f, 65f)` in the example above).
*   If the screen was created with `hasPageSystem: false`, attempting to add a fourth button will result in a `System.ArgumentOutOfRangeException`, as there's no space or page system to accommodate it.

If you need a basic visual reference for the coordinate system used by the buttons for positioning, here's a simple image:

![demo](https://github.com/user-attachments/assets/c101015e-dbe0-4b88-b358-67c16833f7a5)

_The center of the screen is (0,0). Positive X is right, negative X is left. Positive Y is up, negative Y is down._

---

## ButtonBuilder Methods

The `ButtonBuilder` class, accessible via `ModeObject.StandardButtonBuilder`, provides a comprehensive set of methods to create various types of buttons with pre-defined functionalities or custom behaviors.

### `ButtonBuilder.CreateBlankButton(string name)`

This method creates a `StandardMenuButton` that, by default, performs no specific action upon interaction. It is ideal for buttons where you intend to add entirely custom press logic or simply use it as a visual placeholder.

*   **`name`** (`string`): The name of the `GameObject` that will represent this button in the Unity hierarchy.

Example:

```csharp
CustomModesHandler.OnMainMenuInitialize += () =>
{
    // Gets the main mode selection screen's ModeObject
    var modeObj = ModeObject.CreateModeObjectOverExistingScreen(SelectionScreen.MainScreen); 

    // Creates a blank button named "ExampleButton"
    modeObj.StandardButtonBuilder.CreateBlankButton("ExampleButton")
        // Adds a text visual to the button. This makes it clickable and visible.
        .AddTextVisual("Example Button", out _); 
};
```

### `ButtonBuilder.CreateTransitionButton(ModeObject screenToGo, float transitionTime = 0.0167f, UiTransition transitionType = UiTransition.Dither)`

This method creates a button whose primary function is to transition the player to a different `ModeObject` screen.

*   **`screenToGo`** (`ModeObject`): The `ModeObject` instance representing the target screen the button will redirect the player to.
*   **`transitionTime`** (`float`, default `0.0167f`): The duration of the screen transition in seconds. The default value is approximately 1/60th of a second (one frame at 60 FPS), which is the standard transition speed used by the game.
*   **`transitionType`** (`UiTransition`, default `UiTransition.Dither`): The visual effect used during the screen transition.

**Important:** When a `CreateTransitionButton` links to a new screen (`screenToGo`), the API automatically creates a "Back" button on `screenToGo` that links back to the original screen (`modeObject`). This prevents the need for manual back button creation and ensures navigation consistency. If `screenToGo` is already linked to another transition button, an `InvalidOperationException` will be thrown to prevent conflicting navigation paths.

Example:

```csharp
CustomModesHandler.OnMainMenuInitialize += () =>
{
    // Creates a template blank screen with defined button positions.
    var templateObject = ModeObject.CreateBlankScreenInstance("MyCustomScreen", false, new Vector2(0f, 65f), new Vector2(-75f, 0f), new Vector2(75f, 0f)); 
    
    // Gets the main mode selection screen's ModeObject.
    var modeObj = ModeObject.CreateModeObjectOverExistingScreen(SelectionScreen.MainScreen);

    // Adds a transition button to the main selection screen.
    // This button will redirect the player to 'MyCustomScreen'.
    modeObj.StandardButtonBuilder.CreateTransitionButton(templateObject) 
        .AddTextVisual("Go To My Custom Screen", out _);
};
```

### `ButtonBuilder.CreateModeButton(SceneObject sceneToStart, bool createsASave = false, int lives = 2, Mode mode = Mode.Main, ElevatorScreen elevatorScreen = null)`

This method creates a button designed to start a game level. It encapsulates the logic required to load a specific `SceneObject` and configure initial game parameters.

*   **`sceneToStart`** (`SceneObject`): The `SceneObject` instance representing the game level that will be loaded when the button is pressed.
*   **`createsASave`** (`bool`, default `false`): If `true`, the game will create a save file for this level instance (e.g., for modes like Hide-and-Seek).
*   **`lives`** (`int`, default `2`): The number of lives the player starts with in the elevator. Note that the game counts lives starting from 0, so `2` means three lives (0, 1, 2).
*   **`mode`** (`Mode`, default `Mode.Main`): The game mode that the level will run under (e.g., `Mode.Main`, `Mode.Challenge`, `Mode.Endless`).
*   **`elevatorScreen`** (`ElevatorScreen`, default `null`): The `ElevatorScreen` prefab to use when loading the level. If `null`, the game will use its default elevator screen prefab.

Example:

```csharp
CustomModesHandler.OnMainMenuInitialize += () =>
{
    // Retrieves the first available SceneObject from Unity's Resources. 
    // In a real scenario, you'd likely target a specific SceneObject for your custom level.
    var sceneObject = Resources.FindObjectsOfTypeAll<SceneObject>()[0]; 

    // Gets the main mode selection screen's ModeObject.
    var modeObj = ModeObject.CreateModeObjectOverExistingScreen(SelectionScreen.MainScreen);

    // Creates a button that redirects the player to the level defined by 'sceneObject'.
    // It will save game progress and start with the default 3 lives (lives=2).
    modeObj.StandardButtonBuilder.CreateModeButton(sceneObject, true) 
        .AddTextVisual("Start My Level", out _);
};
```

### `ButtonBuilder.CreateSeedInput(out SeedInput input)`

This method creates a `SeedInput` object on the screen, allowing players to enter a custom seed for level generation.

*   **`input`** (`out SeedInput`): An `out` parameter that will receive a reference to the newly created `SeedInput` instance, allowing you to manipulate it if needed.

**Warning:**
*   This method cannot be used in screens that already have a `SeedInput` component attached.
*   It is prohibited to add a `SeedInput` directly to the Challenge screen (due to internal game logic). If your challenge requires a seed, you should create a transition button to a *separate* blank screen where you can then add a `SeedInput` component. Attempting to add a `SeedInput` to a prohibited screen or one already containing one will throw a `System.InvalidOperationException`.

Example:

```csharp
CustomModesHandler.OnMainMenuInitialize += () =>
{
    // Creates a blank screen specifically for a seed input.
    var modeObj = ModeObject.CreateBlankScreenInstance("SeedInputScreen", false, Vector2.zero); 
    
    // Adds a SeedInput component to this blank screen.
    // The 'mySeedInput' variable will now hold a reference to the created SeedInput instance.
    modeObj.StandardButtonBuilder.CreateSeedInput(out SeedInput mySeedInput); 
};
```

### `ButtonBuilder.CreateTextLabel(Vector2 position, string textKey, bool encrypted = false)`

This method creates a `TextMeshProUGUI` instance, primarily used for displaying static text labels on a screen, similar to the informative labels found in some of the Main Menu's screens.

*   **`position`** (`Vector2`): The local position where the label will be placed on the screen.
*   **`textKey`** (`string`): The subtitle key that the label will use to fetch its localized text.
*   **`encrypted`** (`bool`, default `false`): If `true`, the `textKey` will be treated as an encrypted subtitle key and decrypted using the game's standard encryption method (`baldi` as the password) before display. Refer to the "The Game's Standard Encryption" section in `Home.md` for more details.

Example:

```csharp
CustomModesHandler.OnMainMenuInitialize += () =>
{
    // Creates a blank screen.
    var modeObj = ModeObject.CreateBlankScreenInstance("CoolScreen", false, Vector2.zero); 
    
    // Adds a text label to the screen at position (0,0) with the text "I am a label!".
    modeObj.StandardButtonBuilder.CreateTextLabel(Vector2.zero, "I am a label!");
};
```

### `ButtonBuilder.CreateImage(Sprite visual, Vector2 position, Vector2 sizeDelta)`

This method creates an `Image` instance directly on the screen, useful for adding custom visuals like logos, decorative elements, or complex backgrounds (though the `ModeObject.Background` property is more suitable for full-screen backgrounds).

*   **`visual`** (`Sprite`): The `Sprite` that the image component will display.
*   **`position`** (`Vector2`): The local position on the screen where the image will be located.
*   **`sizeDelta`** (`Vector2`): The `RectTransform.sizeDelta` of the image, defining its width and height. A common test size is `new Vector2(100f, 100f)` (`Vector2.one * 100f`).

Example:

```csharp
CustomModesHandler.OnMainMenuInitialize += () =>
{
    // Assume 'mySprite' is a loaded UnityEngine.Sprite instance.
    // For example: var mySprite = ResourceStorage.yourCustomSprite; 

    var modeObj = ModeObject.CreateBlankScreenInstance("CoolScreen", false, Vector2.zero); 
    
    // Creates an image at (0,0) with a size of 100x100 pixels, displaying 'mySprite'.
    modeObj.StandardButtonBuilder.CreateImage(mySprite, Vector2.zero, Vector2.one * 100);
};
```

### `ButtonBuilder.AddDescriptionText(StandardMenuButton but, string descriptionKey)`

This method adds functionality to a button so that when the cursor hovers over it, a descriptive text appears at the bottom of the screen.

*   **`but`** (`StandardMenuButton`): The `StandardMenuButton` instance to which the description functionality will be added.
*   **`descriptionKey`** (`string`): The subtitle key that holds the descriptive text to be displayed.

**Important:** If you use this method for the first time on a custom screen (one created with `ModeObject.CreateBlankScreenInstance()`), it will automatically create a `TextMeshProUGUI` component that mimics the style of description texts found on the main mode selection screen. This newly created text object will then be set as the `ModeObject.DescriptionText` reference for that screen, allowing you to modify its properties directly if needed. This auto-creation does not happen for pre-existing game screens.

Example:

```csharp
CustomModesHandler.OnMainMenuInitialize += () =>
{
    var modeObj = ModeObject.CreateBlankScreenInstance("CoolScreen", false, Vector2.zero); 
    
    // Create a blank button and add a text visual.
    var button = modeObj.StandardButtonBuilder.CreateBlankButton("TestButton").AddTextVisual("Example Button", out _);
    
    // Add a description text to this button. When hovered, "myDescription" (subtitle key) will appear.
    modeObj.StandardButtonBuilder.AddDescriptionText(button, "myDescription");
};
```

### `ButtonBuilder.AddTooltipAnimation(StandardMenuButton but, string toolTipKey)`

This method adds a tooltip functionality to a button, displaying a small text box when the cursor hovers over it.

*   **`but`** (`StandardMenuButton`): The `StandardMenuButton` instance to which the tooltip functionality will be added.
*   **`toolTipKey`** (`string`): The subtitle key that holds the tooltip text to be displayed.

**Important:** Using this method for the first time on any `ModeObject` (whether a custom screen or an existing one) will enable the screen's `ModeObject.ToolTipControl` component. This component is responsible for managing the display and hiding of tooltips.

Example:

```csharp
CustomModesHandler.OnMainMenuInitialize += () =>
{
    var modeObj = ModeObject.CreateBlankScreenInstance("CoolScreen", false, Vector2.zero); 
    
    // Create a blank button and add a text visual.
    var button = modeObj.StandardButtonBuilder.CreateBlankButton("TestButton").AddTextVisual("Example Button", out _);
    
    // Add a tooltip animation to this button. When hovered, "myTooltip" (subtitle key) will appear.
    modeObj.StandardButtonBuilder.AddTooltipAnimation(button, "myTooltip");
};
```

---

## ButtonExtensions Helper Class

Beyond the `ButtonBuilder` functions, the `ButtonExtensions` static class provides convenient **extension methods** that can be chained directly onto your `StandardMenuButton` instances. These methods help extend the visual and interactive properties of your buttons, such as adding icons, text, or highlight animations.

### `ButtonExtensions.AddVisual(this StandardMenuButton but, Sprite visual)`

This extension method creates an `Image` component on your button and assigns a `Sprite` to it, making the button visually represented and clickable. This is commonly used for button icons.

*   **`but`** (`StandardMenuButton`): The instance of the button itself (used as `this` in extension methods).
*   **`visual`** (`Sprite`): The `Sprite` that the button will display as its visual representation.

Example:

```csharp
CustomModesHandler.OnMainMenuInitialize += () =>
{
    // Assume 'mySprite' is a loaded UnityEngine.Sprite instance.
    var mySprite = Resources.Load<Sprite>("MyCustomIcon"); 

    var modeObject = ModeObject.CreateModeObjectOverExistingScreen(SelectionScreen.MainScreen); 

    // Creates a blank button and adds 'mySprite' as its visual.
    modeObject.StandardButtonBuilder.CreateBlankButton("A Test Button") 
        .AddVisual(mySprite); // Chained call to the extension method
};
```

### `ButtonExtensions.AddTextVisual(this StandardMenuButton but, string textKey, bool encrypted, out TextMeshProUGUI textMesh)`

This extension method adds a `TextMeshProUGUI` component to your button, allowing it to display text. It configures the text with standard properties used by other menu buttons in the game, ensuring consistency.

*   **`but`** (`StandardMenuButton`): The instance of the button itself.
*   **`textKey`** (`string`): The subtitle key for the text that the button will display. This key is used by the game's `TextLocalizer` to fetch the correct localized string.
*   **`encrypted`** (`bool`): If `true`, the `textKey` is treated as an encrypted subtitle key and decrypted using the game's standard encryption.
*   **`textMesh`** (`out TextMeshProUGUI`): An `out` parameter that will receive a reference to the newly created `TextMeshProUGUI` component, allowing you to further customize its properties if needed.

Example:

```csharp
CustomModesHandler.OnMainMenuInitialize += () =>
{
    var modeObject = ModeObject.CreateModeObjectOverExistingScreen(SelectionScreen.MainScreen); 

    // Creates a blank button and adds a text visual using the subtitle key "myKey".
    // The 'out var _text' captures the TextMeshProUGUI component if you needed it later.
    modeObject.StandardButtonBuilder.CreateBlankButton("A Test Button") 
        .AddTextVisual("myKey", false, out var _text); 
};
```

### `ButtonExtensions.AddHighlightAnimation(this StandardMenuButton but, Sprite highlightOn, Sprite highlightOff)`

This extension method adds a visual highlight animation to your button, typically by swapping sprites when the cursor hovers over it. This is similar to the page navigation buttons in the game.

*   **`but`** (`StandardMenuButton`): The instance of the button itself.
*   **`highlightOn`** (`Sprite`): The `Sprite` to display when the cursor is hovering over the button.
*   **`highlightOff`** (`Sprite`): The `Sprite` to display when the cursor is *not* hovering over the button.

Example:

```csharp
CustomModesHandler.OnMainMenuInitialize += () =>
{
    // Assume 'mySprite' and 'myDisabledSprite' are loaded UnityEngine.Sprite instances.
    var mySprite = Resources.Load<Sprite>("ButtonActive");
    var myDisabledSprite = Resources.Load<Sprite>("ButtonInactive");

    var modeObject = ModeObject.CreateModeObjectOverExistingScreen(SelectionScreen.MainScreen); 

    // Creates a blank button, adds a base visual, and then adds a highlight animation.
    modeObject.StandardButtonBuilder.CreateBlankButton("A Test Button") 
        .AddVisual(mySprite) // Adds a visual so the button is actually visible
        .AddHighlightAnimation(mySprite, myDisabledSprite); // Adds the highlight animation effect
};
```

---