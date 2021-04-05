Mod Organizer can manage multiple games at the same time. Each game is managed in what's called an _instance_. An instance contains:
 - Mods
 - Downloads
 - Profiles
 - Overwrite
 - Settings
 - Logs

There are two types of instances: global and portable.

### Global instance
All global instances are stored in a common location, outside of Mod Organizer itself. Global instances are stored in `C:\Users\username\AppData\Local\ModOrganizer\`. Each instance lives in a separate folder. These folders _cannot be moved_ from `AppData`, although most of their content can, such as the mods or downloads folders.

If there are multiple installations of Mod Organizer on the system, they will all find these instances.

Global instances allow for managing multiple games from a single Mod Organizer installation. The program can be installed somewhere like `C:\Modding\MO2`, well outside of game folders, and only one installation has to be updated when there is a new release of Mod Organizer.

Switching between global instances or creating a new instance is easy: the first button on the toolbar opens a window that lists all the available instances and there is a "Create new instance" button that starts the process of creating a new one.

### Portable instance
An installation of Mod Organizer can have _one_ portable instance. All the files and folders that would normally be in a global instance folder are stored directly inside Mod Organizer's installation folder instead.

The main advantage of a portable instance is that it is self-contained and easy to move somewhere else. However, managing multiple games requires multiple installations of Mod Organizer. This makes it more time consuming to update Mod Organizer and more difficult to switch between instances.

Anther disadvantage is that the portable instance files are mixed with the Mod Organizer installation files, which can lead user errors when manually messing with either. Keeping them separate and distinct would be safer.

### Managing global instances
<a href="https://user-images.githubusercontent.com/14251494/71560119-c3820c00-2a33-11ea-850f-f3a6bb557683.png"><img src="https://user-images.githubusercontent.com/14251494/98455829-c6fe1d80-2143-11eb-9607-5785ea4f1a28.png" align="right"></a>

There are two ways to open the instance manager window:
- Selecting the `File` menu, then `Manage Instances...`.
- Clicking the first button on the toolbar.

<a href="https://user-images.githubusercontent.com/14251494/98455939-02e5b280-2145-11eb-9d55-4ed403fe7084.png"><img src="https://user-images.githubusercontent.com/14251494/98455939-02e5b280-2145-11eb-9d55-4ed403fe7084.png" width="400"></a>

On the left is the list of all the instances, including the portable instance if there is one. Selecting an instance in the list shows more information on the right side.

| Field | Description |
| --- | --- |
| Name | The name of the instance. For global instances, this is the name of their folder, which can be renamed by clicking the "Rename" button. The name must be unique and the active instance cannot be renamed. The portable instance cannot have a name and so it always shown as "Portable" and the "Rename" button is disabled. |
| Location | The folder where the instance is stored. For global instances, this is always in `AppData`. For a portable instance, this is always Mod Organizer's installation folder.  The location cannot be changed. |
| Base folder | The "base directory" from [the Paths tab in the Settings](https://github.com/ModOrganizer2/modorganizer/wiki/Settings-window#paths). |
| Game | The name of the game managed by this instance. |
| Game location | The folder where the game is installed. |

There are two buttons below these fields:

- _Open INI_: Instances store their settings in an INI file. This file should not normally be edited by hand. Clicking this button will open the INI file in the system's default text editor.
- _Delete instance..._: Opens a window that allows for deleting the instance. The active instance cannot be deleted.

Clicking "Switch to this instance" at the bottom of the window will restart Mod Organizer with the selected instance. Items can also be double-clicked in the list.

### Deleting an instance
To delete an instance, select it in the instance manager window and click _Delete instance..._. This will open a window that lists the files and folders that are related to this instance and can be deleted. If the location of the various folders have been customized, they will be shown in this list.

<a href="https://user-images.githubusercontent.com/14251494/98456090-1eea5380-2147-11eb-9c18-f381cb03139c.png"><img src="https://user-images.githubusercontent.com/14251494/98456090-1eea5380-2147-11eb-9c18-f381cb03139c.png" width="400"></a>

Some files or folders cannot be unchecked from the list because they must be deleted to remove them from Mod Organizer:
- For a global instance, the folder in `AppData` will always be deleted.
- For a portable instance, `ModOrganizer.ini` will always be deleted.

Other folders and files can be unchecked to keep them. This can be useful if multiple instances share the same folders.
