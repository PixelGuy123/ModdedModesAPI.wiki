# ReflectionExtensions Helper Class

## Introduction to `ReflectionExtensions` Helper Class

While the primary focus of this API is on simplifying Main Menu UI creation, it also includes the `ReflectionExtensions` static class. This class provides a few utility extension methods that can be particularly helpful when developing custom game modes, especially for tasks involving dynamic manipulation of `MonoBehaviour` components at runtime. These methods leverage Unity's reflection capabilities to assist in scenarios like copying component data or replacing components entirely.

## Using `ReflectionExtensions`

### `ReflectionExtensions.GetACopyFromFields<T, C>(this T original, C toCopyFrom) where T : MonoBehaviour where C : MonoBehaviour`

This extension method copies the values of all declared fields from one `MonoBehaviour` instance (`toCopyFrom`) to another (`original`).

**Crucial Rule:** The type `T` (the target instance) **must** inherit from, or be exactly of, the type `C` (the source instance). Failing this rule will result in an `ArgumentException`.

The method iterates through the inheritance hierarchy of `C` (up to `MonoBehaviour`), copying fields declared at each level. This ensures that all relevant fields, including those from base classes, are transferred.

*   **`original`** (`T`): The `MonoBehaviour` instance *to which* the field values will be copied.
*   **`toCopyFrom`** (`C`): The `MonoBehaviour` instance *from which* the field values will be read and copied.

Returns the `original` instance after the fields have been copied.

Example:

```csharp
using UnityEngine;
using ModdedModesAPI.ModesAPI; // Ensure this namespace is imported

// Assume you have these MonoBehaviour classes:
public class MainGameManager : MonoBehaviour
{
    public int score = 0;
    public string levelName = "Default Level";
    // ... other fields
}

public class MyGameManager : MainGameManager // MyGameManager inherits from MainGameManager
{
    public bool customModeActive = true;
    // ... other fields
}

// Example usage within a BepInEx plugin context:
public class MyReflectivePlugin : BepInEx.BaseUnityPlugin
{
    private void Awake()
    {
        // Pretend these methods get existing game objects or create new ones
        MainGameManager originalGameManager = FindObjectOfType<MainGameManager>(); 
        if (originalGameManager == null) 
        {
            GameObject go = new GameObject("GameManager");
            originalGameManager = go.AddComponent<MainGameManager>();
            originalGameManager.score = 100;
            originalGameManager.levelName = "OriginalLevel";
        }

        // Create a new instance of MyGameManager (which inherits MainGameManager)
        GameObject myGo = new GameObject("MyCustomGameManager");
        MyGameManager myGameManager = myGo.AddComponent<MyGameManager>();
        myGameManager.customModeActive = false; // Initial value

        Logger.LogInfo($"Before copy: MyGameManager score: {myGameManager.score}, levelName: {myGameManager.levelName}");

        // Copy all fields from originalGameManager to myGameManager
        // This will copy 'score' and 'levelName' from MainGameManager's fields.
        myGameManager.GetACopyFromFields(originalGameManager); 

        Logger.LogInfo($"After copy: MyGameManager score: {myGameManager.score}, levelName: {myGameManager.levelName}");
        Logger.LogInfo($"After copy: MyGameManager customModeActive (unaffected): {myGameManager.customModeActive}");

        // Expected output:
        // Before copy: MyGameManager score: 0, levelName: Default Level
        // After copy: MyGameManager score: 100, levelName: OriginalLevel
        // After copy: MyGameManager customModeActive (unaffected): False
    }
}
```

### `ReflectionExtensions.ReplaceComponent<T, C>(this C toReplace) where T : MonoBehaviour where C : MonoBehaviour`

This extension method simplifies the common procedure of replacing one `MonoBehaviour` component on a `GameObject` with another. It utilizes `GetACopyFromFields()` internally to ensure data is preserved during the replacement.

The function performs the following steps:
1.  Adds a new component of type `T` to the `GameObject` that `C` is attached to.
2.  Copies all declared field values from the existing `C` component to the newly added `T` component using `GetACopyFromFields()`.
3.  Destroys the original `C` component.

Essentially, this replaces the `C` component with a `T` component while attempting to maintain its state.

*   **`toReplace`** (`C`): The instance of the `MonoBehaviour` component that will be replaced.

Returns a new instance of type `T`.

**Recommendation:** It is highly recommended that the `GameObject` holding the component of type `C` be disabled (`gameObject.SetActive(false)`) or be in a scene that does not immediately call `Awake()` on its components. This is because `Awake()` methods often initialize critical game state, and prematurely calling `Awake()` on the component being replaced or its replacement might lead to unexpected behavior or errors if dependencies are not yet set up correctly.

Example:

```csharp
using UnityEngine;
using ModdedModesAPI.ModesAPI; // Ensure this namespace is imported

// Assume you have these MonoBehaviour classes:
public class MainGameManager : MonoBehaviour
{
    public int gameVersion = 1;

    void Awake()
    {
        Debug.Log("MainGameManager Awake called.");
    }
}

public class MyGameManager : MainGameManager 
{
    public string customTag = "Custom";

    void Awake()
    {
        Debug.Log("MyGameManager Awake called.");
    }
}

// Example usage within a BepInEx plugin context:
public class MyReflectivePlugin : BepInEx.BaseUnityPlugin
{
    private void Start() // Using Start to ensure Awake might have been called, but then we disable
    {
        MainGameManager originalGameManager = FindObjectOfType<MainGameManager>();
        if (originalGameManager == null)
        {
            GameObject go = new GameObject("GameManagerInstance");
            originalGameManager = go.AddComponent<MainGameManager>();
            originalGameManager.gameVersion = 5;
        }

        Logger.LogInfo($"Original component type: {originalGameManager.GetType().Name}, Game Version: {originalGameManager.gameVersion}");

        // Disable the GameObject before replacement to prevent Awake() being called again prematurely
        originalGameManager.gameObject.SetActive(false); 

        // Replace MainGameManager with MyGameManager
        MyGameManager newGameManager = originalGameManager.ReplaceComponent<MyGameManager, MainGameManager>();

        // Re-enable the GameObject after replacement
        newGameManager.gameObject.SetActive(true);

        Logger.LogInfo($"New component type: {newGameManager.GetType().Name}");
        Logger.LogInfo($"Copied Game Version: {newGameManager.gameVersion}"); // Should be 5
        Logger.LogInfo($"New component's custom property: {newGameManager.customTag}"); // Should be "Custom" (default from MyGameManager)

        // Expected output (Awake calls depend on when the object was first enabled):
        // (Possibly) MainGameManager Awake called.
        // Original component type: MainGameManager, Game Version: 5
        // MyGameManager Awake called.
        // New component type: MyGameManager
        // Copied Game Version: 5
        // New component's custom property: Custom
    }
}
```