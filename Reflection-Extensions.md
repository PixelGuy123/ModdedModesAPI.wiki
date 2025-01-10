# Introduction to `ReflectionExtensions` helper class
Although this api is not fully focused on _creating_ a new game mode by itself. It includes this class that contains a few extension methods to assist in the process of making a game mode.


# Using `ReflectionExtensions`
## `ReflectionExtensions.GetACopyFromFields<T, C>(T, C) T : MonoBehaviour C : MonoBehaviour`
This method, in basic terms, copies the data from one instance to another. But with a few rules: the type `T` must, and always need to, inherit the type `C` or be of type `C` - failing this rule throws an exception.

Example:
```
MainGameManager originalGameManager = GetManager(); // pretend this "method" gives you an instance of MainGameManager
MyGameManager myGameManager = GetAnotherManager(); // pretend this other "method" gives you an instance of "MyGameManager" (that inherits MainGameManager)

myGameManager.GetACopyFromFields(originalGameManager); // Basically all the references and values from the 'originalGameManager' will be copied to 'myGameManager'
```

## `ReflectionExtensions.ReplaceComponent<T, C>(C) T : MonoBehaviour C : MonoBehaviour`
This method uses `ReflectionExtensions.GetACopyFromFields()` but simplifies a procedure that you'd mostly do when creating a new game mode. That is, replacing entirely a component with another. This function will add a component of type `T` to the object that `C` is attached to, then copy all the fields from type `C` to `T` and destroy the `C` component - that way, essentially replacing `T` with `C`.

**It's highly recommended that the object that holds the component of type `C` is disabled or is in a scene that doesn't call [Awake()](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/MonoBehaviour.Awake.html) immediately.**

Example:
```
MainGameManager originalGameManager = GetManager(); // pretend this "method" gives you an instance of MainGameManager
originalGameManager.gameObject.SetActive(false); // To make sure it's disabled during the process (this class has an Awake function)

originalGameManager.ReplaceWith<MyGameManager, MainGameManager>(); // This method will completely destroy the originalGameManager instance and replace with an instance of "MyGameManager"
                                                                   // The second generic parameter is necessary, for the compiler to recognize the method.

```
