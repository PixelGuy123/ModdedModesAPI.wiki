# Introduction
With all set knowledge in the `ModeObject` class. It's time to actually implement buttons into the Main Menu! This is what this section will be about! With the usage of `ModeObject.StandardButtonBuilder`, I'll show all the possibilities that comes with the `ButtonBuilder` class!

## How the buttons position themselves?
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

## `ButtonBuilder.CreateBlankButton(string)`
This method creates a button that does absolutely nothing. It only has one parameter:
- this parameter is the name of the button (the object's name).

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
	
	
	var modeObj = ModeObject.CreateModeObjectOverExistingScreen(SelectionScreen.MainScreen); // Gets the main mode selection screen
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
### Warning: this method cannot be used in screens that whether already has a `SeedInput` or are prohibited of having one (Challenges mode screen)
This method creates a `SeedInput` object to the screen. Example:
```
CustomModesHandler.OnMainMenuInitialize += () =>
{
	var modeObj = ModeObject.CreateBlankScreenInstance("coolScreen", false, Vector2.zero); // Creates a blank screen
	modeObj.StandardButtonBuilder.CreateSeedInput(out SeedInput mySeedInput); // Adds a Seed Input
};
```

# Button Extensions
Alongside the `ButtonBuilder` functions, there's also the `ButtonExtensions` class, which provides useful extension methods to extend the properties of your buttons (such as giving them icons or text) or a highlight animation.

...
