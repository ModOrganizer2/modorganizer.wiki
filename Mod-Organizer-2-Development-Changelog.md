_See [Mod Organizer 2 Changelog](https://github.com/Modorganizer2/modorganizer/wiki/Mod-Organizer-2-Changelog) for changes to released software._

### Mod Organizer v2.2.2 - Alpha Build 3
* Updated to Qt 5.13.1
* Fixed freezing in the settings dialog (thanks Syer10)
* Fixed issue when disabling profile-specific game saves (LostDragonist)

### Mod Organizer v2.2.2 - Alpha Build 2
* [Settings Dialog by isa](https://github.com/ModOrganizer2/modorganizer/pull/842)
  * Make sure windows and dialogs are on screen
  * Added option to keep dialogs centered over the main window
  * Visual rework of the General settings tab
  * Added toggle for checking for updates, removed old dubious code
  * Now using ColorTable for colors instead of buttons
  * Query Qt for its default styles instead of hardcoding "Fusion" (added old windows style)
* [Added new dds Texture preview plugin developed by AnyOldName3](https://github.com/ModOrganizer2/modorganizer-preview_dds)
  * Supports all texture formats used by the supported games.
  * Includes useful information on the previewed file like internal format and pixel size.
  * Can set a custom color as background for viewing transparent textures that aren't easy to see on a traditional checkerboard background.
* [Added support for previewing other types of text files such as ini, log, json and cfg](https://github.com/ModOrganizer2/modorganizer-preview_base/commit/29b8a77baa6fd8f47b369ca69871e8999b640b1a)
* [Fixed query info not working on large files due to failing md5 hashing. By LostDragonist](https://github.com/ModOrganizer2/modorganizer/commit/a7afc1664cfa59ca827c186a47101ab5d7eda9ca)
* [Made the filters section on the left of the modlist resizable](https://github.com/ModOrganizer2/modorganizer/commit/b389161077675752b6f551e7a6563c4eb0e0ca80)
* [Rework of the various confirmation dialogs shown when starting executables, such as the "Incorrect Parameter" one.](https://github.com/ModOrganizer2/modorganizer/pull/839)


### Mod Organizer v2.2.2 - Alpha Build 1
* [Qt 5.13](https://github.com/ModOrganizer2/modorganizer/pull/806)
* [Logging rework](https://github.com/ModOrganizer2/modorganizer/pull/807)
* [Settings rework](https://github.com/ModOrganizer2/modorganizer/pull/808)
* [Logging fixes](https://github.com/ModOrganizer2/modorganizer/pull/809)
* [Updated string of the hideAPICounterBox](https://github.com/ModOrganizer2/modorganizer/pull/817)
* [Settings interface](https://github.com/ModOrganizer2/modorganizer/pull/830)
* [Add portable lock feature](https://github.com/ModOrganizer2/modorganizer/pull/831)
* [Add placeholder text to notification dialog](https://github.com/ModOrganizer2/modorganizer/pull/835)
* [Automatically fill in the name of new executables](https://github.com/ModOrganizer2/modorganizer/pull/836)
* [Add translation to "New Executable"](https://github.com/ModOrganizer2/modorganizer/pull/837)
* [USVFS: Handle leak in the tracker](https://github.com/ModOrganizer2/usvfs/pull/15)
* [USVFS: Handle relative paths in the DeleteFileW() hook](https://github.com/ModOrganizer2/usvfs/pull/16)
* [USVFS: Delay parameter](https://github.com/ModOrganizer2/usvfs/pull/17)