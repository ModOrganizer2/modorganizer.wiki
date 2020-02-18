_See [Mod Organizer 2 Changelog](https://github.com/Modorganizer2/modorganizer/wiki/Mod-Organizer-2-Changelog) for changes to released software._

### Mod Organizer 2.3.0 Alpha Build 5
- Shift+double-click on mods will open nexus site or custom url (AL)
- Added `.cfg` (moved from INIs tab), `.json`, `.log` files to text files tab (AL)

New Data tab:
 - The tree should never reset when refreshing. In case of problems, shift+clicking the Refresh button will reset the tree completely.
 - Expand/collapse all context menu items
 - Columns for file type, size and date
 - Sort, filter, icons, tooltips
 - Harmonized the UI between the various tabs, all widgets are on top now
 - Shell menu on shift+right-click:
    - If the selected files are all from the same mod, shows a single menu for that selection
    - If there are multiple origins, shows separate shell menus for each with warnings if some files are not present in all origins
    - Files must be in the same directory

### Mod Organizer 2.3.0 Alpha Build 4
- Added new BSA contents Preview:
-  - You can double click on BSA or BA2 archives in the data tab or filetree to see the files that are contained as well as some meta info on the archive itself.
- Added some of the regular modlist context menu options to mod Backups (thanks @LeMagicien!)
- Added extension blacklist for Base Preview plugin as well as enable toggle
- Fix showing unmanaged mods as overwrite option for executables
- Fix CSV primary category export not working in some cases (thanks mdavis199!)
- Fixed file structure not being remembered when drag and dropping files from overwrite to a mod

### Mod Organizer 2.3.0 Alpha Build 3
- Fixed context menu not working in normal conflicts tab.
- Fixed BSA Packer plugin issues on FO4
- Added new context menu option to "Restore All Hidden Files" of a mod to the modlist.
- New context menu option also works with multiple selection.

### Mod Organizer 2.3.0 Alpha Build 2
- Made hidden files check also consider .mohidden folders
- Added new text filters to the Conflicts tab, to search for files.

### Mod Organizer 2.3.0 Alpha Build 1
- Updated a bunch of dependencies
- Added flag for mods containing hidden files (.mohidden).
- Added filter for mods with hidden files.