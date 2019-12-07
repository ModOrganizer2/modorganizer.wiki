_See [Mod Organizer 2 Changelog](https://github.com/Modorganizer2/modorganizer/wiki/Mod-Organizer-2-Changelog) for changes to released software._

### Mod Organizer v2.2.2 - Alpha Builds 7 and 8
* The lock dialog that appears when launching a program has been reworked so that it's an overlay instead of an actual dialog. The main window can now be minimized, resized, etc. At the same time, I've rewritten basically all the code that controls how programs are launched, so I'm hoping things continue to work.
* The "Sort" button has been revamped. The dialog that opens will now show the raw output from LOOT (controlled by a new log level setting in the Diagnostics tab) and a detailed report once LOOT has finished sorting. Some of that information is also available in the Plugins tab as tooltips and icons: errors for incompatibilities and missing masters, lightbulbs for general messages and brooms for dirty plugins. Sorting should also be much faster.
* A tentative fix for the "failed to receive from instance" error message. It should be gone. For good.
* The new dialog that shows a list of possible matches when no mods were found is now sorted by date.
* usvfs 4.4.6: Fixed a rare crash when starting multiple processes quickly.

### Mod Organizer v2.2.2 - Alpha Build 6
* Updated dependencies
  - Python 3.7.5
  - spdlog 1.4.2
* Updates to python
  - Core py files are now packed into a zip (again)
  - Added support for bzip, zlib, and openssl
* Allow for manual installation of FOMOD C# installers [NCC]
* Improved naming of new executables
  - Extensions will be removed using "Add from a file..."
  - Adding an executable to an empty option or adding from the data tab context menu will only drop the extension

### Mod Organizer v2.2.2 - Alpha Build 5
New UI features:
* Added a button to the images tab in the mod information dialog to open a preview window for the image.
* Added LOOT to the default executables for Morrowind games.

UI fixes:
* Fixed an issue when editing the title for executables when the title contains spaces.
* Fixed plugin list showing plugins as "light" for games that do not support light plugins.
* Improved selection of mod ID when querying info on a download that could not be found with an MD5 search.
* Removed a mention of 32-bit Java when adding .jar executables.  This suggested that 32-bit Java specifically was required when any version of Java will likely work.

USVFS:
* Fixed a null string being passed to MoveFileExA() and MoveFileWithProgressA() when dwFlags specifies MOVEFILE_DELAY_UNTIL_REBOOT.  This should be fairly rare issue that most people would not have run into. 

### Mod Organizer v2.2.2 - Alpha Build 4
New UI features:
* Added a "Remember my choice" option for clearing the read-only flag on INI files.
* Added "No valid game data" and "No Nexus ID" filters ([#295](https://github.com/ModOrganizer2/modorganizer/issues/295))
* Added a toggle for the Log panel in the context menu.

UI fixes:
* Some tooltips were missing or had the wrong text
* Better errors for failed files extraction
* Fixed API stats visibility not respecting setting on startup ([#828](https://github.com/ModOrganizer2/modorganizer/issues/828))
* Symlinks now only warn in the log instead of closing MO.
* Fixed Categories panel collapsing when minimizing the window.
* Fixed window geometries not being remembered when restarting MO from the Settings dialog. This is part of [a larger set of changes on MO's exit procedure](https://github.com/ModOrganizer2/modorganizer/pull/858).
* The disappearing Sort button has now reappeared. (Thanks Syer10!)

Blocked files:
* MO will scan for any blocked files on startup and log them as warnings.
* Blocked files typically come from blocked archives, like 7z files. Blocked archives are typically marked as such by Windows when downloading them. Unless archives are manually unblocked (right-click, Properties, check "Unblock" at the bottom), the files they extract will also be blocked.
* Blocked files, especially executables and DLLs, cause all sorts of issues by being somewhat sandboxed by Windows.

Connection dialog that opens on startup:
* It won't show before the first failure, which should prevent it from flickering on startup.
* It will attempt to connect multiple times before failing with "Try again".
* Fixed theme errors spam when restarting MO because the dialog wasn't destroyed.

Executables dialog:
* Added a new "Hide" option to hide an executable from the main window: hidden executables will not be visible in the dropdown, the toolbar or the menu.
* When it's opened, the dialog will automatically select the same executable that's selected in the main window.
* The "Add" button now shows a menu: add new, add from file and clone selected.
* Removed separators and backups from the "output to mod" list.

USVFS:
* Updated to 4.4.4.
* [Deprecation of a bunch of stuff](https://github.com/ModOrganizer2/usvfs/pull/23) having to do with passing settings between MO and usvfs.
* Added a hidden setting to delay process creation, useful for developers.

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