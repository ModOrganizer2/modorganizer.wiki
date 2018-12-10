_See [Mod Organizer 2 Changelog](https://github.com/Modorganizer2/modorganizer/wiki/Mod-Organizer-2-Changelog) for changes to released software._


### v2.2.0 Dev Build 7:
**Known Issues:**
* Opening a mod Information window and closing seems to mess up conflicts until next refresh.
* Low performance with big setups, need for a caching system and optimizing duplicated tasks.
* Archives tab shows incorrect order of archives.

**Changes**
* Added Archive (BSAs) conflict detection following normal plugin loading rules.
* Added new flags for conflicts between BSAs.
* Added new flags for conflicts between BSAs and loose files.
* Added option to disable Archive conflict parsing to keep performance high.
* Added option hide files from BSAs in the Data tab.
* Changed font of files coming from archives in the conflicts window.

### v2.1.6 Dev Build x:
* Improved refresh of archives list and save games when changing profile settings
* Added option to reset MO window geometries (Settings->Workarounds->Reset Window Geometries)
* Added option to not lock MO when launching an executable (Settings->Workarounds->Lock GUI when running executable)
* Added SkyrimVR, TTW, and Morrowind to list of suggested instance names
* Added notes column to mod list (see notes tab in mod info dialog)
* Added Ctrl-F shortcut to select name filter in mod list and plugin list
* Fixed file attributes issue that causes XDI.esm to be installed incorrectly

### v2.1.6 Dev Build 8:
* FO3/FNV/TTW: Added the GECK INI files to the MO2 handled INIs.
* Changed Data tab to show empty directories in the virtual folder. 
* Changed Data tab to show folders and file icons so that it looks more like an actual explorer.
* Updated mod list to create empty mods where the user right-clicks.
* Improved robustness of automatic archive invalidation and other per-profile settings.
  * **WARNING:**  This may affect your profile settings in the profile settings window.  It would be prudent to double-check these settings when updating to this build.  This change may not be backwards compatible with older versions of MO2.
* Renamed "local game settings" and "local savegames" to be more descriptive.
* Fixed USVFS issue causing mods to not show if Windows Event Logs are cleared manually or with CCleaner.
* Fixed USVFS issue that prevents creating BodySlide presets.
* Added button to clear Geometry data in the workaround settings, to fix UI glitches.

### v2.1.6 Dev Build 6:
* Modified paths settings to prevent extraneous characters from being saved
* Added a cancel button and related behavior to "Start Steam?" dialog
* Improved spacing and sorting in the plugins settings tab
* Prevented the user from setting a mod to a negative priority
* Prevented the user from renaming unmanaged and DLC mods
* Added the ability to blacklist executables from the virtual file system (Settings->Workarounds->Configure Executables Blacklist)

### v2.1.6 Dev Build 5, Patch 1:
* Added send to priority option to the mod list and plugin list
* Changed the run button to prevent the user from clicking it more than once
* In Dev Improvements:
  * Disable send to commands when sorting by other than priority
  * Don't change priority of new separator to -1 when right-clicking overwrite
  * Show separators with the "checked" filter

### v2.1.6 Dev Build 5:
* Fixed a crash when extracting an archive fails
* Added send to top/bottom options to the mod list and plugin list
* Added ability to customize colors for conflict and plugin highlights in Setting.
* Added Visual Studio 15 and Skyrim themes by chintsu.
* Fixed mods/plugins highlighting when selecting multiple mods or multiple plugins.
* In Dev Improvements:
  * Fixed separators not getting deleted while deleting multiple items.
  * Changed cancel button of ColorSelectionDialog to leave previous selected color.
  * Added reset color context menu option.
  * Fixed missing Category selection options for Separators.
  * Changed "Create new Separator" to make it appear over the currently selected mod instead of the bottom of loadorder.

### v2.1.6 Dev Build 4:
* Added modList Separators:
  * Create a new Separator by right-clicking on the modlist->All mods->Create Separator.
  * These are in Bold and have centralized text to be more easily distinguished.
  * You can rename separators, set categories and add Notes to them.
  * You can set a custom Color for the separator by right-clicking->Select Color.
  * Color will show up on the scroll bar for easier navigation.
  * There are more features planned for separators, like the ability to hide the following mods.
* Improved modlist and Log view performance when populated with lots of items.

### v2.1.6 Dev Build 3:
* FalloutNV/TTW: Expanded maximum length of sArchiveList to support NVAC
* Expand version in mod info dialog to 12 characters (thanks, Gaerzi!)
* Added new FNIS automatic integration tool by AnyOldName3:
  * Accessible from the puzzle (tools) icon on the top bar.
  * You can configure the patches you need once and then automatically generate FNIS files with just one click.
  * Allows you to select a mod where to output the FNIS files.
* Changed "Ignore missing game data" to no longer just make an empty Textures folder and instead save properly the choice.
* Changed NXMHandler to use the first "other" handler if a game's handler is not found.
* Updated libraries (lz4, NMM, PyQt, Qt, SIP)
* Increased filter view size to not cut off filter names

### v2.1.6 Dev Build 2:
* Changed NXMHandler to support Vortex Nexus link association
* Fixed Script Extender Plugins filter to actually look for Dlls.
* Added new Script Extender Files filter that will only check for the script extender folder.
* Added filter for Mod Backups.
* Added option to create a Mod Backup to the modlist context menu.
* TTW: Fixed priority of plugins based on TTW documentation
* Fixed crash in nxmhandler.exe
* Added exception window for uncaught exceptions in nxmhandler.exe
* Added refresh button to downloads tab
* INI Bakery: Remove dead code and reduce extraneous writes to INI files
* Fallout 4: Add Ultra High Resolution DLC to list of primary plugins
* Fixed NCC installs not having the correct mod ID
* Added store/restore of geometry for more dialogs
* Automatically set CDN as a preferred server
* Modify labels on Nexus server settings
* Morrowind: Don't override filetime order and move inactive plugins to the bottom
* All games:  Preparations for archive conflict parsing.  Should be no functional change (yet)
* Updated libraries...
  * loot-api: v0.13.6 to v0.13.7 (primarily improves performance of the sort button)
  * OpenSSL: v1.0.2o to v1.0.2p
  * NMM: v0.65.4 to 0.65.9
  * ICU: v59.1 to v62.1

### v2.1.6 Dev Build 1:
* Updated libraries...
  * lz4: v1.7.1.2 to v1.8.2
  * PyQT: v5.10 to v5.11.2
  * Python: v2.7.14 to v3.7.0
  * SIP: v4.19.8 to v4.19.12
  * Qt: v5.10 to v5.11.1
* Morrowind: Fixed local game settings and local game saves
* Added arguments to nxmhandler.exe to allow compatibility with Vortex, et al.
* Added Added ModGroups contents icon and flag