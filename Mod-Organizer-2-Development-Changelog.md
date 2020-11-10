_See [2 Changelog](https://github.com/Modorganizer2/modorganizer/wiki/Mod-Organizer-2-Changelog) for changes to released software._

### 2.4.0alpha3
Improvements:
- Add a completely new instance management dialog to switch/create/rename/delete instances.
- Comes with buttons to explore the paths of an instance and opening the modorganizer.ini file.
- Instance deletion will now support deleting customized instance paths such as base directory/mods/downloads etc.
- Users can now select which paths to keep or delete.
- Instance creation comes with a new wizard like setup to choose the game, define paths and optionally log into nexus.
- Overhaul Mo2 command line with new commands and options(backwards compatible with current stuff):
  * `crashdump`: replaces the old `--crashdump`.
  * `-i <instanceName>`: overrides the instance to open.
  * `-p <profileName>`: overrides the profile to open.
  * `--multiple`: allow running a new MO2 process even if other MO2 processes are already running.  
  * Warning! `--multiple` is unsupported and can create all sorts of weird problems. To minimize these:
    * 1) never have multiple MO processes running that manage the same game instance;
    * 2) if an executable is launched from an MO process, only this process may launch executables until all processes are terminated;
    * 3) it is recommended to close _all_ MO processes as soon as multiple processes become unnecessary.
- Add counter tooltips to general conflicts tab with more info such as total amounts of files, archive/loose and percentages.
- Remember currently open tab in right panel.
- Improve simple archive detection (when archive contains Data + images).
- Recognize Nemesis_Engine as valid mod content.
- Moved the registry key from `HKCU/Software/Tannin` to `HKCU/Software/Mod Organizer Team`.

New game support:
- Mod Organizer now comes with support for a couple of new games:
  - Darkest Dungeon
  - Dark Messiah of Might & Magic
  - Dark Souls
  - Dungeon Siege II
  - Mirror's Edge
  - Mount & Blade II: Bannerlord
  - STALKER Anomaly
  - Stardew Valley
  - The Binding of Isaac: Rebirth
  - The Witcher 3: Wild Hunt
  - Zeus and Poseidon
- Support for these games is still preliminary. Some parts of the user interface might show elements that are unused by the game.
- Many thanks to Holt59 for his hard work on the infrastructure to support these non-Bethesda games, as well as erri120, EzioTheDeadPoet, Qudix and Syer10 for creating plugins for some of the games.

Fixes:
- Fix bsa packer "Archive is not on writing mode" error when packing.
- Fix archive conflicts not updating during refresh (NOTE! This is still bugged, two consecutive refreshes are required to properly update archive conflicts).
- Fix advanced conflicts tab not respecting correct archive conflicts ordering.
- Fix conflicts tabs sorting being case sensitive.
- Fomod installer: use first option when incorrect archives have multiple options with same priority.

Plugin interface:
- Plugin can now access the underlying data structure of a mod using `fileTree()`.
- Improve handling of inactive plugins:
  - `onInstallationStart` and `onInstallationEnd` is not called anymore on inactive installers.
  - Registered callbacks will not be triggered for inactive plugins.
  - Inactive preview plugins will not be used for previews.
- `IInstallationManager::setUrl` has been removed, use `IModInterface::setUrl` in `onInstallationEnd`.
- Some methods from `IOrganizer` have been moved to `IModList`: 
  - `allModsByProfilePriority` (previously `modsSortedByProfilePriority`), `getMod`, `removeMod`, `onModInstalled`.
  - New callback `IModList::onModRemoved()`.
- `IOrganizer::refreshModList()` is now `IOrganizer::refresh()` and is a complete refresh (equivalent to F5).
- Add profile-related callbacks to `IOrganizer`: `onProfileCreated`, `onProfileRenamed` and `onProfileRemoved`.


### 2.4.0alpha2
- Cancelled installation are not considered failures anymore.
- Fix an issue of the bulk update check for mods with invalid game sources, improved result logging.
- Allow users to choose which mod to install when multiple mods are bundled together in a single archive.
- Add a setting to allow installation of mods from Nexus SSE in MO2 instances for Skyrim or Enderal (disabled by default).
- Fix an issue where the installation file was not set properly in `meta.ini` when using bundled archives.
- Re-installing a BAIN mod will now select the previously chosen options by default when possible.
- The "Plugins" tab of MO2 Settings has been improved.
- Fixed rare case of MO2 skipping mod files during refresh for conflict detection.

Games support improvements:
- Fix an issue where saves would not be displayed properly when INI files where present with non profile-specific saves for non-Bethesda games.
- Fix an issue where saves would not be displayed for games that have a non-flat saves directory.
- Profile-specific game saves cannot be enabled anymore if the game plugin does not support them.

Dependencies updates:
- libLoot 0.15.2 -> 0.16.1
- Qt 5.14.2 -> 5.15.0
- Boost 1.73.0 -> 1.74.0
- fmt 6.2.0 -> 7.0.3
- icu 66 -> 67
- nasm 2.14.02 -> 2.15.05
- nuget 4.9.3 -> 5.7.0
- openssl 1.1.1g -> 1.1.1h
- pyqt 5.14.2 -> 5.15.1
- sip 5.2.0 -> 5.4.0
- spdlog 1.5.0 -> 1.8.0

Plugin interface:
- Plugins can now access most of the information in the `meta.ini` of mods.
- Plugins can now store settings per-mod.
- Add new pre- and post- installation callbacks to installer plugins.
- `onPluginStateChanged` now accepts a list of plugins instead of a single plugin.
- Add missing calls to the `onPluginStateChanged` callbacks.

### 2.4.0alpha1
- Fomod installer: ignore some missing folder warnings (unofficial NMM standard).
- Added "Open meta file" right-click option to Downloads tab (Thanks erri120).
- Made Mo2 update dialog show changelogs from all the releases, not just the last one.
- Made Ini Editor CTRL+F search wrap around the document instead of failing if cursor is after the match.
- Fixed some Mo2 metadata getting lost when reinstalling a mod.
- Fixed executables crashing if they were installed in paths starting with the mods folder, but not actually in it: (C:\MO2\mods tools\bleh.exe).
- Correctly mark downloads of replaced mods as uninstalled (archives of updated mods will now show up as uninstalled).
- No longer mark downloads as uninstalled when removing a backup.
- Improved mod conflicts tab labels and tooltips.
- Ask whether BSA archives should be deleted after extraction during mod installation.

Plugin interface:
- Added missing onPluginStateChanged().
- Fixed onPluginMoved().
- Added a bulk-version of ModList::setActive(). 
- Added IPluginList::setPriority(). 


### 2.3.2 RC2
- usvfs 0.4.4.8: Fixed skse 2.0.19 not creating cosaves with profile-specific saves
- Fixed endless creation of coredumps when Mod Organizer crashes

### 2.3.2 RC1
Installer:
  - Stopped deleting the plugins and stylesheets folders
  - Added Windows Defender exclusions
  - Removed redundant Nexus links association, it's done by Mod Organizer on startup

Fixes:
  - Plugins would sometimes be deactivated, along with errors like "invalid plugin priority" or "Plugin not found"
  - Skyrim VR would always report that the file structure "does not look valid" when installing mods
  - Installing mods from split archives would hang

Note that 2.4 probably [won't provide an archive version at all any more](https://github.com/ModOrganizer2/modorganizer/issues/1191).

### 2.3.0 RC 2
Data tab:
  - Tentative fix for crashes.
  - Some performance improvements for search, faster sorting by file type.

More stuff:
  - New Turkish translation (thanks Nyks45!).
  - Shift+double-click (open Nexus/custom URL in browser) and Ctrl+double-click (open in explorer) will only open one item instead of the full selection.
  - Fixed incorrect sorting after hiding an item in the conflicts tab.
  - Added confirmation dialog when sorting plugins.

Fixes:
  - Fix crashes when forcing libraries with Python game plugins.

### 2.3.0 RC 1
- `.toml` files are available in the Text Files tab of mod info window.
- Fixed long delays when searching in the data tab.


### 2.3.0 Alpha Build 11

Fixed regressions in alpha10:

- Fix crashes during extraction.
- Fix (potential) crashes when closing MO2 on Windows 7.
- Some FOMOD C# installer fixes.
- Fix refresh issues with tabs on the right panel.
- Proper display of python errors during plugin initialization.

### 2.3.0 Alpha Build 10
Changes:
- New native C# FOMOD installer that replaces the NMM based one by default, please test extensively.
- New "Contains Optional Plugins" filter for modlist.
- Contents flags and filters are now defined per game.

Performance:
- Improved mod installer performance for partial extractions.
  - Note: Disabling Windows Defender has been found to drastically improve extraction performance (e.g. 24s -> 4s, 4min20s -> 30s). Try excluding the modorganizer.exe process and measuring. Other antiviruses could be doing the same.
- Improved performance of the Form43 checker.
- Made all Problems Checks operate asynchronously on a different thread to improve startup and refresh performance on big setups.
- Improved ui responsiveness and performance when starting executables or during extraction.

Fixes:
- Fixed abnormal use of Nexus API calls for mod update check. Consecutive update checks on the same modlist should now only take one request.
- Archive extraction:
  - Progression during archive extraction should be more faithful to the actual extraction progress.
  - Fixed a bug with progress dialog flashing very quickly on and off during extraction.
- Fixed modlist randomly scrolling to wrong location in some cases (like after editing categories).
- Fixed a very rare issue that could prevent the DDS preview from working correctly.
- Improved error handling for python preview plugins.
- Fixed game version detection for SkyrimSE.
- Fixed detection of some FOMOD installers for the external NCC installer.
- "Plugins" and "Archives" tab are now hidden if a game does not provide appropriate features.

### 2.3.0 Alpha Build 9
New stuff:
  - You can now open the log folder by using the context menu of the log panel (right click).
  - Each game now checks the "data" folder of mods in a game-specific way.
    - This applies for both the "valid" flag in the mod list and the installers. 

Fixes:
  - Fix issue where plugins from mods in junction folder were not being activated properly.
  - BSA Packer: Fix issue where a user would always have the name of the mod be the name of the created archive.

Performance:
  - Dramatically increased refresh performance with high number of mods and folders.

For plugin creators:
  - Improved the python interface to make it equivalent to the C++ one.
  - Python plugins can now be installed in their own separate folders.
  - Stubs are now available for the python interface (https://github.com/ModOrganizer2/mo2-pystubs-generation).
  - Fix an issue where MO2 would crash if a game plugin did not implement the GamePlugins feature.

### 2.3.0 Alpha Build 8
New stuff:
  - The loot sort report dialog can now be resized.
  - The "Notes" of each Mod row can now be colored (right click on notes column or from info dialog Notes tab).

Fixes:
  - Some pictures that were not properly displayed in the FOMOD installer should now be displayed correctly.

Others:
  - The mod installers have received a huge refactor to later allow support for other games.
  - Updated a bunch of dependencies to latest version.


### 2.3.0 Alpha Build 7
**UI improvements**
- Allowed loglist to be shrinked further.
- Added icons for all log levels.
- Made all Mo2 lists alternating row color.
- Added colored checkbox icons to modlist filters.
- Moved right pane filters back to bottom.
- Improved general spacing and alignments of ui in base style.
- Moved the "Manual" mod install button away from the normal install button.
- Fixed context menu and comboboxes lagging due to bad qt animation.

**Other changes**
- Added small delay before filtering data tab to improve typing responsiveness.
- Added option to some filters to keep the current selection in view.
- Improved nexus description handling with incorrect BBCode.
- Removed annoying flashing window during Mo2 startup.

### 2.3.0 Alpha Build 6
**The performance update:**
- Starting MO should be much faster through various optimizations, mostly by eliminating duplicate or unnecessary refreshing like the list of downloads. It also turns out the splash screen took about a second just to show it. (AL)
- Refreshing files should now be much faster. Refreshing is done on startup, F5 and when clicking the Refresh button on the Data tab. It uses multiple threads and a faster way to retrieve the list of files in folders from Windows.

Regex in filters:
- Regular expressions in filter boxes for the Data, Conflicts, Images and Text/INI tabs. We're in the process of moving all the other filter boxes to the new one.
- Right-click the filter box to enable it. The setting is global.

Other stuff:
- The mod info window will remember the last opened tab. (AL)
- Stopped notifying for updates for optional and miscellaneous files when only the main mod is updated. (AL)
- Don't overwrite custom URLS when reinstalling a mod. (AL)
- Customizable columns for plugins and data tabs.

### 2.3.0 Alpha Build 5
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

### 2.3.0 Alpha Build 4
- Added new BSA contents Preview:
-  - You can double click on BSA or BA2 archives in the data tab or filetree to see the files that are contained as well as some meta info on the archive itself.
- Added some of the regular modlist context menu options to mod Backups (thanks @LeMagicien!)
- Added extension blacklist for Base Preview plugin as well as enable toggle
- Fix showing unmanaged mods as overwrite option for executables
- Fix CSV primary category export not working in some cases (thanks mdavis199!)
- Fixed file structure not being remembered when drag and dropping files from overwrite to a mod

### 2.3.0 Alpha Build 3
- Fixed context menu not working in normal conflicts tab.
- Fixed BSA Packer plugin issues on FO4
- Added new context menu option to "Restore All Hidden Files" of a mod to the modlist.
- New context menu option also works with multiple selection.

### 2.3.0 Alpha Build 2
- Made hidden files check also consider .mohidden folders
- Added new text filters to the Conflicts tab, to search for files.

### 2.3.0 Alpha Build 1
- Updated a bunch of dependencies
- Added flag for mods containing hidden files (.mohidden).
- Added filter for mods with hidden files.