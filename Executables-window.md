<a href="https://user-images.githubusercontent.com/14251494/60931816-18b14200-a289-11e9-8fd3-90b3e9710a90.png"><img src="https://user-images.githubusercontent.com/14251494/60931816-18b14200-a289-11e9-8fd3-90b3e9710a90.png" width="400" align="right"></a>

_Executables_ are shortcuts to programs. These executbales are kept in a list accessible in the top right corner of Mod Organizer. After selecting an executable, clicking the _Run_ button will start it. The different between starting an executable this way or double-clicking on it in Windows Explorer is that it will be using Mod Organizer's virtual file system.

If a game is started from Windows Explorer, or through a shortcut created by the game's installer, mods installed in Mod Organizer will not be available. Programs have to be started through Mod Organizer by clicking on the _Run_ button to have mods work correctly.

The Executables window can be opened by selecting `<Edit...>` from the list of executables. The window that opens allow for adding, removing and modifying the executables that are shown in the list.

<a href="https://user-images.githubusercontent.com/14251494/60932348-92e2c600-a28b-11e9-85af-fb062ba8dbd4.png"><img src="https://user-images.githubusercontent.com/14251494/60932348-92e2c600-a28b-11e9-85af-fb062ba8dbd4.png" width="400"></a>

## The executables list
On the left is the list of existing executables. Clicking an executable will load its information on the right side of the window, where it can be modified.

At the top are several buttons:

 - The _plus_ button adds a new executable to the list.
 - The _minus_ button removes the currently selected executable from the list. It does not delete the file from the hard drive.
 - The _up_ and _down_ arrows move the currently selected executable in the list. The order of the executables is only used when creating a shortcut for executables on the toolbar and in the _Run_ menu.
 - The _broom_ button is used to re-add the [default executables](#default-executables).

### Default executables
Each game that is supported by Mod Organizer comes as a _plugin_. It is typically a `.dll` file in the `plugins` folder of Mod Organizer. These plugins know about the variety of executables that come with specific games. For example, the Skyrim Special Edition plugin knows about SKSE (`skse64_loader.exe`), the game executable (`SkyrimSE.exe`) and the game's launcher (`SkyrimSELauncher.exe`). All games also provide a shortcut to `Explorer++`, a program similar to Windows Explorer that can be used to browse the game's Data folder as seen from the game's perspective.

These executables are typically mandatory for running and managing the game correctly. If they ever get deleted from the list, or modified in a way that breaks them, the _broom_ button can be clicked to re-add all the default executables with their default settings. If there are currently executables in the list with the same name, they are renamed to move them out of the way.