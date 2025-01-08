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
The `SelectionScreen` enum provides two types of selection screens that can be manipulated: `MainScreen` and `ChallengeScreen`.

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

