# Introduction to the Plugin

This plugin, as indicated by its description, aims to enhance and simplify the creation of new buttons and screens within the game's Main Menu. A key benefit is its design for compatibility with other mods that also leverage this API, reducing potential conflicts.

Throughout this wiki, we will explore the `ModeObject` class and the extensive possibilities it offers through this plugin. All essential classes are located within the `ModdedModesAPI.ModesAPI` namespace.

Given that this API deals with Unity UI elements, precisely positioning your screens and buttons can sometimes be challenging. For accurate UI design and debugging, using a tool like [UnityExplorer](https://github.com/sinai-dev/UnityExplorer/releases/latest) is highly recommended.

---

## The Game's Standard Encryption

Both Baldi's Basics Plus (BB+) and Baldi's Basics Classic Remastered (BBCR) utilize the [UnityCipher](https://github.com/TakuKobayashi/UnityCipher#encryption) library to encrypt and decrypt certain `TextMeshProUGUI` subtitle keys within the game. The decryption password used by the game is `baldi`.

While this API doesn't directly handle the encryption/decryption process, it provides an option when creating text-based UI elements (like button labels or text labels) to specify whether a given subtitle key should be treated as encrypted by the game's standard. If marked as encrypted, the game's internal systems will attempt to decrypt it using the `baldi` password before displaying the text.