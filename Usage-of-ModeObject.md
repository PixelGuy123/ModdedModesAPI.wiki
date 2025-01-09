# Introduction to `ModeObject`
When you need to create a new mode/button/screen into the game. You'd usually need to manually make those yourself, by creating the screen, and insert the buttons into the positions that you'd need to set too.

This ends with the introduction of the `ModeObject`. This class is an abstraction of an entire screen, it simplifies some elements in order to ease the construction of a screen or the modification of an existing one.

In this section, I'll introduce all the use-cases of the `ModeObject`, such as creating Mode Objects for the selection screens of the game and to make new screens. With no more to say, let's see how you use it!

# Creating a `ModeObject`
If you want to add your own mode to the game, you need to create a `ModeObject` instance first to manipulate a screen. In order to do so, the class provides a few useful static constructors (that is, static methods that returns an instance of this class) to build up your buttons in a screen.

## `ModeObject.CreateModeObjectOverExistingScreen(SelectionScreen)`
Let's start by using the `ModeObject.CreateModeObjectOverExistingScreen(SelectionScreen.MainScreen)`. This method will always return an instance of `ModeObject` to manipulate the main selection screen of the game. Here's an usage example:
```
CustomModesHandler.OnMainMenuInitialize += () =>
{
	var myModeObject = ModeObject.CreateModeObjectOverExistingScreen(SelectionScreen.MainScreen);
};
 
```
The `SelectionScreen` enum provides three types of selection screens that can be manipulated: `MainScreen`, `ChallengeScreen` and `EndlessScreen`.

## `ModeObject.CreateModeObjectOverExistingScreen(Transform)`
If the enum doesn't satisfy you and your need is to override a different screen of the Main Menu, you can always use this method. 
**Since, for the most of the time, the players will access either the main selection screen or the challenge mode screen, this method is not really recommended unless you know what you're doing.** 
Upon using this method, it'll **always** add a page system, so be careful on what screen you override, to avoid breaking the api or the game. Here's an usage example:
```
CustomModesHandler.OnMainMenuInitialize += () =>
{
	var myModeObject = ModeObject.CreateModeObjectOverExistingScreen(
        Resources.FindObjectsOfTypeAll<Transform>().First(x => x.name == "targettedScreenName") // Searches all the Transform objects, looking for one that has the expected name
        );
};
 
```

## `ModeObject.CreateBlankScreenInstance(string, bool, params Vector2[])`
If you're aiming to make a new screen into the Main Menu, you might consider using this method then. Once called, it'll create a fresh new blank white screen, with _basically nothing_. To add new elements to this screen - that is buttons - you'll have to use the `ModeObject.StandardButtonBuilder`, but we'll get there.
For now, all you need to know is how to use this method, here's an example for it:
```
CustomModesHandler.OnMainMenuInitialize += () =>
{
         var myModeObject = ModeObject.CreateBlankScreenInstance("MyScreenName", hasPageSystem:false, new(-100f, 100f), new(100f, 100f));
};
 
```
- The first parameter defines the name for the scene's game object;
- The second parameter defines whether this screen should support a page system or not (if you use this plugin in-game, you'll notice it quickly when checking out the main mode selection screen);
- The third parameter sets the "slots" where the buttons can be inserted in. When you read about making buttons, this will make more sense.

# The properties of the `ModeObject`
## `ModeObject.StandardButtonBuilder`
This field holds an instance of the `ButtonBuilder` class, which has many useful methods to create your button with pre-defined behaviors or for you to make new ones.

## `ModeObject.ScreenTransform`
This field is a reference to the `RectTransform` of the screen this `ModeObject` is attached to.

## `ModeObject.ToolTipControl`
This field contains a reference to the `TooltipController` of the screen. This component is disabled by default, and can only be enabled when using `ModeObject.StandardButtonBuilder.AddTooltipAnimation()` to a button (the usage will be explained later on).

## `ModeObject.DescriptionText`
This field contains a reference to the `TextMeshProUGUI` object inside the screen. **WARNING: Do not use this getter on a pre-existing screen from the Main Menu, this is to avoid changing its properties when they don't need to be changed.**

# Methods of `ModeObject`
## `ModeObject.SetThePageButtonsAxis(Vector2)`
### WARNING: Only use this method on screens that support pages or are allowed to change the buttons' positions, otherwise it'll throw an exception.

Although it might look simple, it has a small change that makes it a bit more confusing. You see, when using this method, it'll change the X and Y axis from the page buttons, it works normally for the Y axis. But, for the X axis, it works a bit differently, instead of setting to the exact offset in the X axis, it'll add instead. Here's a visual example of how that look like:
![8OuMUc3Qf4](https://github.com/user-attachments/assets/7d347b12-52dc-46d9-a22a-8e9f75d082d9)
