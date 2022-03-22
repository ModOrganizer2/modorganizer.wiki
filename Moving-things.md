### Moving everything to a new computer while keeping the same paths
Things to backup and reinstall on the new computer:

- `C:\Users\username\AppData\Local\ModOrganizer`: the global instances are in there (if any), plus some other global settings
- MO's installation folder (this folder includes the portable instance, if any)
- Any custom folders that were set in the Paths tab in the Settings, for all instances.

Mod Organizer always stores data in the registry (in `HKCU/Software/Mod Organizer Team/Mod Organizer`), even for portable instances, but it does not need to be transferred. It just keeps track of the last opened instance, plus some options about tutorials, etc.

---

### Moving a folder in your instance (mods, downloads, etc.)

Before starting:

1) **Always make a backup of your profile. It is likely that Mod Organizer will reset both your mod and load orders when changing folders.**
2) Mod Organizer will not move files by itself. They have to be moved manually.

The paths to the various folders used by Mod Organizer can be changed in the Settings, in the Paths tab.

1) Close MO2.
2) Use Windows Explorer to copy the content of the old folder into the new location.
3) Start Mod Organizer.
4) Go in the Settings, Paths tab.
5) Change the location of the folder that needs to be moved.
6) Restore your mod and load orders if necessary.
7) Delete the contents of the old folders.

---

### Moving the game to a different folder

#### Moving the game
1) Exit Mod Organizer.
2) Move or reinstall the game to a different folder.
3) Run the game at least once.

#### Fixing the instance
1) Start Mod Organizer.
2) Change the game location setting:
    - Since version 2.4, Mod Organizer should pick up the game's new location automatically.
    - If it does not, a window will open asking for the game's folder.
    - Confirm that the new path is correct in the Settings, Paths tab, in "Managed game" at the bottom. Change it manually if necessary.

#### Fixing the executables
1) Mod Organizer will not change any of the paths to the various executables. Some may still point to the old location.
2) In the list of executables next to the Run button, select "<Edit...>" to open the [executables window](Executables-window).
3) Go through all the executables in the list and fix their paths if necessary.
4) [The "broom" button](Executables-window#default-executables) can be used to reset the default executables.

---

### FAQ

- Q: Do I need to have Mod Organizer and the game on the same drive?<br>
  A: No.

- Q: Does it matter which drive my mods are on?<br>
  A: Yes, for load times. Although Mod Organizer makes it look like the files come from the game's `Data` folder, they're still physically on whatever drive the `mods` folder is on. The faster the drive, the faster the load times.

