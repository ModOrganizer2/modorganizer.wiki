_See [Mod Organizer 2 Changelog](https://github.com/Modorganizer2/modorganizer/wiki/Mod-Organizer-2-Changelog) for changes to released software._

### v2.2.0 Dev Build 10:
**Changes**
* Fixed order of files in USVFS (fixes some problems with Race Menu and possibly other DLL mods).
* Fixed NCC installer to preserve the full install path for files out the MO2 downloads folder.
* Fixed some Nexus IDs for games (probably doesn't change anything).
* Fixed name of Skyrim SE (fixes some problems with preloaders).
* Changed display of MO2 version to always include at least 3 segments (2.2.0 vs 2.2).
* Changed various logs to be more consistent in format and content.
* Added geometry memory for problems dialog.
* Renamed problems to notifications as they don't always need to be fixed.
* Fixed errors being generated when the data tab's "write to file" is canceled.
* Changed edit executables dialog to auto-populate the title when browsing for an executable.
* Fixed the mod list flags column to not add invisible icons that don't need to be there.
* Fixed modsSortedByProfilePriority to not return overwrite or backup mods (fixes MO2->OpenMW plugin)

### v2.2.0 Dev Build 9:
**Changes**
* Archive parsing is now considered experimental and disabled by default.  It can be enabled by checking Settings > Workarounds > Enable parsing of Archives
* Added "Move content to mod..." option to overwrite context menu.  This merges the contents of the overwrite with the mod.
* Improved display of notes and alternate game source tooltips.
* Improved performance when enabling/disabling many mods at once.
* Fixed a crash with the "disable selected" option while the "checked" filter is active (and similar cases).
* Improved performance of plugin list refresh.
* Improved text of the "choose instance name" dialog.
* Changed mod list to open conflicts tab when double-clicking on mod flags.
* Fixed library forced loading when using MO shortcuts.
* Fixed the installation progress bar covering the BSA extractor dialog.
* Improved tooltips and location of archive parsing option.

### v2.2.0 Dev Build 7:
**Known Issues:**
* Possible crashes on FNV and FO3.
* Low performance with big setups, need for a caching system and optimizing duplicated tasks.
* Archives tab shows incorrect order of archives.

**Changes**
* Fixed wrong conflicts indication after closing a mod information window or disabling/enabling a mod.
* Added Archive (BSAs) conflict detection following normal plugin loading rules.
* Added new flags for conflicts between BSAs.
* Added new flags for conflicts between BSAs and loose files.
* Added option to disable Archive conflict parsing to keep performance high.
* Added option hide files from BSAs in the Data tab.
* Changed font of files coming from archives in the conflicts window.

### v2.1.7alpha7:
**Changes**
* Overhauled text search for pluginlist and modlsit:
  * Spaces are now considered logical AND, each word is a keyword that must be present in the mod (name/note/category).
  * Each word does not have to match a full word, searching "static improvement" will match "StaticMeshImprovements".
  * By using keywords (`OR` `||` `|` `;`) the search can be divided in OR segments (OR wins over AND).
*  Added link to discord and documentation to help menu.
*  Added Parchment theme by TheBobAbides.
*  Improved overwrite description and warning.
*  Updated internal 7zip library to 18.06 (performance and bugfix update).

### v2.1.7alpha6:
**Changes**
* Initial OBSE support!
  * This is done through loading the OBSE DLL when Oblivion.exe is hooked by USVFS.  This can be setup in the edit executables dialog.  Example: https://i.imgur.com/8UL3yrV.png
  * This feature theoretically supports force loading any DLL like SKSE, NVSE, etc.
* Added "shadersfx" as a valid game data folder.
* Fixed some version notification messages.
* Changed "delete profile-specific INIs" and "delete profile-specific saves" dialogs to be able to remember the user's selection.
* Fixed dropping files on the downloads tab.
* Fixed updating valid mod status when moving files from overwrite.
* Fixed crash that would happen when trying to install mods that are querying info.
* Changed notes tab to save rich text across restart.
* Fixed issue where the incorrect URL would be saved for a mod after running a FOMOD installer.
* Added web page URL field in mod info dialog.  This will be used for opening web pages when the mod's nexus ID is invalid.
* Changed "visit on Nexus" and "open web page" actions to open both Nexus pages and custom pages.
* Changed downgrade warning to only occur once.
* Updated Paper Automata theme to A2-2.0 (new download list support + other changes)
* Updated Paper Dark and Paper Light themes to 5.0 (new download list support + other changes)
* Updated dev versions of SIP and PyQT

### v2.1.7alpah5:
**Changes**
* Updated to libloot 0.14.0, boost 1.69.0, Qt 5.12.0, PyQt 5.12 dev version, SIP 4.19.14 dev version, OpenSSL 1.0.2q, and ICU 063.1
* Updated to Qt fixes windows shifting when opened
* Added "NetScriptFramework" as top level directory
* Improved support for non-ASCII paths, file names, and text
* Fixed and improved counters visuals, performance, and functionality
* Improved performance when enabling/disabling mods
*  Fixed download list spacing/sizing/padding
* Added Tannin to thanks in about dialog

### v2.1.7alpha4:
**Changes**
* Completely revamped downloads tab to use actual columns (thanks to bshd!)
  * Fixed the long standing issue of download progress bar not moving.
  * Fixed "You already downloaded this file" dialog to show name and allow other downloads to be started.
  * Added ability to hide columns from the downloads tab (right click on header).
* Changed Send To Separator dialog to list separators in priority order instead of alphabetically.
 

### v2.1.7alpha3:
**Changes**
* More improvments to Skyrim plugin order.
* Fixes to file attribute checker.
* Fixed FOMOD installer being completely hidden when the FOMOD has no options.
* Added alpha settings to color selections.
* Improved display of long file names in the downloads tab.

### v2.1.7alpha2:
**Changes**
* Fixed download list refresh, courtesy of bshd!
* Fixed Skyrim plugin list (invalid priorities, resetting when running Wrye Bash).
* Fixed warning about missing signal.
* Fixed warning about missing English translations.
* Fixed counters not updating when switching profiles.
* Fixed "Loads BSA" flag to find loaded archives in the entire virtual folder.
* Added file attribute checker to basic diagnosis plugin.
  * When launching an executable, this will search your game directory and MO2 mods directory for files that have invalid attributes.  If any are found, this will offer to fix them.  
  * This is disabled by default. It may be activated in the MO2 plugins settings > Basic Diagnosis Plugin > check_fileattributes.
  * "Invalid attributes" are defined as not having the archive flag and having any other flag. Read-only. System.  Hidden. Etc.  Files with these flags may not be loaded properly. This is known to affect Skyrim, Skyrim SE, Fallout 4, and Fallout 76.  This is known to affect games and creation kits.

### v2.1.7alpha1:
**Changes**
* Added "skyrimcustom.ini" support for Skyrim SE.
* Added active mod and active plugin counters.
  * See the top-right of each list.
  * Click/hover over it for additional information.
* Added an option to disable endorsements (Settings > Nexus > Endorsement integration).
* Added Ctrl+F and ESC hotkeys for the downloads tab filter.
* Added dialog that will clear the read-only flag on INI files when writing to them.
* Added dialogs to catch and report exceptions that happen when closing MO2.
* Added enumerations for plugin states and mod states for python plugins.
* Added option for the user to "won't endorse" MO2 itself.
* Added sorting for the notes column in the mod list.
* Added support for GIF animations in the FOMOD installer.
* Changed "Namefilter" objects to "Filter" objects to reflect additional functionality below.
* Changed "visit on nexus", "unendorse", "endorse", and "won't endorse" options to work with multiple mods.
* Changed double-clicking of mod list to open the relevant tab of the mod information dialog.
* Changed ESC hotkey to clear the filter when the list is selected.
* Changed mod list filter to also search categories, nexus IDs, and notes.
* Fixed description not loading when the mod information dialog opens with the Nexus tab selected.
* Fixed installer not being able to locate a prior installation that had spaces in it.
* Fixed the missing INI dialog popping up when creating a new instance that supports archive invalidation.
* Improved display of long file names in the downloads tab.
* Improved launching executables that require administrator.
  * MO2 will restart itself as administrator.  You will be required to retry whatever you were doing that caused the prompt.
* Improved tooltip for alternate game source flag.