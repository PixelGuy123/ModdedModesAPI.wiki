# Introduction
This class handles the process of registering any mods/listeners that wants to add their own screens and running the event that registers those listeners.
To create your `ModeObject`, you must, and always, add a listener (once) in the `CustomModesHandler.OnMainMenuInitialize`. Here's a small code block that exemplifies the process:

```
 private void Awake()
 {
	CustomModesHandler.OnMainMenuInitialize += () => // Adds a listener to an event from the api, that is called every time the Main Menu loads
	{
	       // code here...
	};
 }
```

Once you register the handler, you're free to add as many screens, buttons and stuff you want! The next section will explain how you _actually_ create `ModeObject` instances and how you manipulate them.

**Note that this event is called every time the Main Menu loads. If you have any custom assets for your screen, you must load your assets once - to avoid filling up the memory usage.**
