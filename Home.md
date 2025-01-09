# Introduction to the plugin
This plugin, as you could already tell by the short description, was made to enhance and simplify the process of creating new buttons and screens in the main menu without the worry for compatibility with other mods (considering they also use this api)!

In this wiki, I'll explain the usage of the `ModeObject` class and the many possibilities you can achieve through the plugin! All the useful classes are located in the `ModdedModesAPI.ModesAPI` namespace.

Since this api works on UI stuff, making your screen can be difficult sometimes if you change the positions of the buttons by trial-and-error. Using [UnityExplorer](https://github.com/sinai-dev/UnityExplorer/releases/latest) is highly recommended for that occasion.

The GUID of this plugin is: `pixelguy.pixelmodding.baldiplus.moddedmodesapi`.

## The game's standard encryption
Both BB+ and BBCR uses a library to encrypt and decrypt some _secret_ subtitles in the game. It uses the [UnityCipher](https://github.com/TakuKobayashi/UnityCipher#encryption) library with the decryption password `baldi`.

## Note: this wiki is still a WIP, but being actively developed!