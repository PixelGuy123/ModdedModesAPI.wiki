# Welcome to the ModdedModesAPI plugin!
This plugin, as you could already tell by the short description, was made to enhance and simplify the process of creating new buttons and screens in the main menu without the worry for compatibility with other mods (considering they also use this api)!

In this wiki, I'll explain the usage of the ModeObject class and the many possibilities you can achieve through the plugin!


Below here, I'll show a pseudo code of how you'd usually use this api in your plugin:
```
 private void Awake()
 {
	CustomModesHandler.OnMainMenuInitialize += () => // Adds a listener to an event from the api, that is called every time the Main Menu loads
	{
		var myModeObject = ModeObject.CreateModeObjectOverExistingScreen(SelectionScreen.MainScreen); // "Creates" a ModeObject targetting the 
                                                                                                              // main selection screen, from the game, to be manipulated
		// .. You create your own game mode (Eg.: SceneObject, GameManager, etc.)

		// ..

		var myButton = myModeObject.StandardButtonBuilder.CreateModeButton(mySceneObject) // Makes a new button to be inserted into the ModeObject
		.AddTextVisual("Men_MyMode", out _); // Adds a visual display to the button, so it can be clickable and visible

		myModeObject.StandardButtonBuilder.AddDescriptionText(myButton, "Men_MyModeDesc"); // Y'know that big text box below the selection screen? 
                                                                                                   // This method makes it display a description of this button when the mouse hovers on it.
	};
 }
```