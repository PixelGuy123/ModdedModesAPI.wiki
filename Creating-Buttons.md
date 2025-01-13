# Introduction
With all set knowledge in the `ModeObject` class. It's time to actually implement buttons into the Main Menu! This is what this section will be about! With the usage of `ModeObject.StandardButtonBuilder`, I'll show all the possibilities that comes with the `ButtonBuilder` class!

# How do the buttons position themselves?
In pre-made screens, the button will always follow the position that the other existent buttons have. The only important thing to note is that **the sizeDelta's Y axis of the button will always correspond to the existent one** - because this avoids issues with alignment, and makes sure that every button follows the same pattern.

This explanation is for, specifically, the blank screens, about how the buttons are positioned. I'll show a quick block of code as example:
```
CustomModesHandler.OnMainMenuInitialize += () =>
{
	var templateObject = ModeObject.CreateBlankScreenInstance("myScreen", false,
            new Vector2(0f, 65f), new Vector2(-75f, 0f), new Vector2(75f, 0f));

	templateObject.StandardButtonBuilder.CreateBlankButton("ExampleButton")
	.AddTextVisual("ExampleButton", out _); // This creates a visual to the button. It'll be explained later on.
};
```
As you can see, the static constructor (`ModeObject.CreateBlankScreenInstance()`) has 3 Vector2 positions set. When I create a new button (seen by the `templateObject.StandardButtonBuilder.CreateBlankButton()`), that button will automatically go to the first position given in the constructor, that is: `new Vector2(0f, 65f)`. And this pattern repeats when I create a second or third button. What happens if I make a fourth?
If the blank screen supports pages, it'll automatically create a new page and insert the button in the first position (that is, `new Vector2(0f, 65f)`). If the screen doesn't support, it'll throw an exception.

If you want a basic reference over the axis that the buttons use when positioning, here's a simple image:
![demo](https://github.com/user-attachments/assets/c101015e-dbe0-4b88-b358-67c16833f7a5) 

_The center is (0,0)_
# Creating the buttons
## `ButtonBuilder.CreateBlankButton(string)`
This method creates a button that does absolutely nothing. It only has one parameter:
- The first parameter is the name of the button (the object's name).

Example:
```
CustomModesHandler.OnMainMenuInitialize += () =>
{
	var modeObj = ModeObject.ModeObject.CreateModeObjectOverExistingScreen(SelectionScreen.MainScreen); // Gets the main mode selection screen

	modeObj.StandardButtonBuilder.CreateBlankButton("ExampleButton") // Creates a blank button
	.AddTextVisual("ExampleButton", out _);
};
```

## `ButtonBuilder.CreateTransitionButton(ModeObject, float, UiTransition)`
This method creates a button that has the function of changing screens. In order to do create it, you'll have to fulfill a few parameters:
- The first parameter is the `ModeObject` on which the button will redirect the player to;
- The second parameter is the speed of the transition (by default, it's `0.167f` or approximately 1/6 of a second each frame);
- The third parameter is the type of transition the button will use when switching (by default, it's `UiTransition.Dither`).

Example:
```
CustomModesHandler.OnMainMenuInitialize += () =>
{
	var templateObject = ModeObject.CreateBlankScreenInstance("myScreen", false, new(0f, 65f), new(-75f, 0f), new(75f, 0f)); // Creates a template blank screen
	
	
	var modeObj = ModeObject.CreateModeObjectOverExistingScreen(SelectionScreen.MainScreen);
	modeObj.StandardButtonBuilder.CreateTransitionButton(templateObject) // Adds a transition button to that selection screen which redirects the player to the template screen
	.AddTextVisual("myTransitionButton", out _);
};
```

## `ButtonBuilder.CreateModeButton(SceneObject, bool, int, Mode, ElevatorScreen)`
This method creates a button that has the function of starting a level.
- The first parameter is the `SceneObject` that the game will load;
- The second parameter is to tell the game whether this level should be saved or not (like Hide-and-seek);
- The third parameter is how many lives the player starts with (nope, it's not 3 lives, it's 2 by default. The game reads 0 lives as 1 life);
- The fourth parameter is the mode that the game starts on (`Mode.Main` by default);
- The fifth parameter is the elevator screen that the game uses when loading the level (by default, it's the one generally used by the game).

Example:
```
CustomModesHandler.OnMainMenuInitialize += () =>
{
	var sceneObject = Resources.FindObjectsOfTypeAll<SceneObject>()[0]; // Gets the first SceneObject it can find in Resources

	var modeObj = ModeObject.CreateModeObjectOverExistingScreen(SelectionScreen.MainScreen);
	modeObj.StandardButtonBuilder.CreateModeButton(sceneObject, true) // Creates a button that redirects the player to a level from the sceneObject
	.AddTextVisual("myPlayButton", out _);
};
```

## `ButtonBuilder.CreateSeedInput(out SeedInput)`
### Warning: this method cannot be used in screens that whether already has a `SeedInput` or are prohibited of having one.
This method creates a `SeedInput` object to the screen. 
- The first parameter is the outputted Seed Input.

Example:
```
CustomModesHandler.OnMainMenuInitialize += () =>
{
	var modeObj = ModeObject.CreateBlankScreenInstance("coolScreen", false, Vector2.zero); // Creates a blank screen
	modeObj.StandardButtonBuilder.CreateSeedInput(out SeedInput mySeedInput); // Adds a Seed Input
};
```

## `ButtonBuilder.CreateTextLabel(Vector2, string, bool)`
This method creates a `TextMeshProUGUI` instance. Basically those labels from some of the Main Menu's screens.
- The first parameter tells the position on which this label will be on;
- The second parameter tells the subtitle key that the label will use;
- The third parameter tells whether the key is encrypted (by the [game's encryption standards](https://github.com/PixelGuy123/ModdedModesAPI/wiki#the-games-standard-encryption)) or not.

Example:
```
CustomModesHandler.OnMainMenuInitialize += () =>
{
	var modeObj = ModeObject.CreateBlankScreenInstance("coolScreen", false, Vector2.zero); // Creates a blank screen
	modeObj.StandardButtonBuilder.CreateTextLabel(Vector2.zero, "I am a label!");
};
```

## `ButtonBuilder.CreateImage(Sprite, Vector2, Vector2)`
This method creates a `Image` instance in the screen.
- The first parameter is the visual that the image will have;
- The second parameter is the position the image will stay on;
- The third parameter is the size of the image (you can try a size of 100x100 to test it).

Example:
```
CustomModesHandler.OnMainMenuInitialize += () =>
{
	var modeObj = ModeObject.CreateBlankScreenInstance("coolScreen", false, Vector2.zero); // Creates a blank screen
	modeObj.StandardButtonBuilder.CreateImage(mySprite, Vector2.zero, Vector2.one * 100);
};
```

## `ButtonBuilder.AddDescriptionText(StandardMenuButton, string)`
**If you use this method in a custom screen, it'll automatically create a text that imitates the ones from the main mode selection screen and add itself as a reference to `ModeObject.DescriptionText`.**
This method adds a function to the button to display its own description.
- The first parameter is the instance of the button;
- The second parameter is the description (subtitle key) required.

Example:
```
CustomModesHandler.OnMainMenuInitialize += () =>
{
	var modeObj = ModeObject.CreateBlankScreenInstance("coolScreen", false, Vector2.zero); // Creates a blank screen
        var button = modeObj.StandardButtonBuilder.CreateBlankButton("TestButton").AddTextVisual("ExampleButton", out _);
        modeObj.StandardButtonBuilder.AddDescriptionText(button, "myDescription");
};
```

## `ButtonBuilder.AddTooltipAnimation(StandardMenuButton, string)`
**Using this method for the first time in any screen will enable the `ModeObject.ToolTipControl` component.**
This method adds a function to the button to display a tool tip when the cursor hovers it.
- The first parameter is the instance of the button;
- The second parameter is the tool tip description (subtitle key) required.

Example:
```
CustomModesHandler.OnMainMenuInitialize += () =>
{
	var modeObj = ModeObject.CreateBlankScreenInstance("coolScreen", false, Vector2.zero); // Creates a blank screen
        var button = modeObj.StandardButtonBuilder.CreateBlankButton("TestButton").AddTextVisual("ExampleButton", out _);
        modeObj.StandardButtonBuilder.AddTooltipAnimation(button, "myDescription");
};
```

# Button Extensions
Alongside the `ButtonBuilder` functions, there's also the `ButtonExtensions` class, which provides useful **extension methods** to extend the properties of your buttons (such as giving them icons or text) or a highlight animation.

## `ButtonExtensions.AddVisual(StandardMenuButton, Sprite)`
This method will create a image/visual to your button, making it clickable.
- The first parameter is the instance of the button itself;
- The second parameter is the sprite that the button will have.

Example:
```
CustomModesHandler.OnMainMenuInitialize += () =>
{
	var modeObject = ModeObject.CreateModeObjectOverExistingScreen(SelectionScreen.MainScreen); // Gets the ModeObject

	modeObject.StandardButtonBuilder.CreateBlankButton("A test button") // Creates a blank button
		.AddVisual(mySprite); // For being an extension method, you can use this syntax too.
};
```

## `ButtonExtensions.AddTextVisual(StandardMenuButton, string, bool, out TextMeshProUGUI)`
This method will create a `TextMeshProUGUI` component to your button, making it clickable.
- The first parameter is the instance of the button itself;
- The second parameter is subtitle key for the text;
- The third parameter is to tell whether the subtitle key is encrypted (by the [game's standard encryption](https://github.com/PixelGuy123/ModdedModesAPI/wiki#the-games-standard-encryption)) or not;
- The fourth parameter is the text component outputted

Example:
```
CustomModesHandler.OnMainMenuInitialize += () =>
{
	var modeObject = ModeObject.CreateModeObjectOverExistingScreen(SelectionScreen.MainScreen); // Gets the ModeObject

	modeObject.StandardButtonBuilder.CreateBlankButton("A test button") // Creates a blank button
				.AddTextVisual("myKey", false, out var _text); // Adds a text visual to it
};
```

## `ButtonExtensions.AddHighlightAnimation(StandardMenuButton, Sprite, Sprite)`
This method will add a highlight animation to your button (like those buttons to switch page).
- The first parameter is the instance of the button itself;
- The second parameter is the sprite for when the cursor is hovering the button;
- The third parameter is the sprite for when the cursor isn't hovering the button;

Example:
```
CustomModesHandler.OnMainMenuInitialize += () =>
{
	var modeObject = ModeObject.CreateModeObjectOverExistingScreen(SelectionScreen.MainScreen); // Gets the ModeObject

	modeObject.StandardButtonBuilder.CreateBlankButton("A test button") // Creates a blank button
				.AddVisual(mySprite) // Adds a visual, so it's actually visible
                                .AddHighlightAnimation(mySprite, myDisabledSprite);
};
```


