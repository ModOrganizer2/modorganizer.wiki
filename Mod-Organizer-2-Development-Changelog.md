_See [Mod Organizer 2 Changelog](https://github.com/Modorganizer2/modorganizer/wiki/Mod-Organizer-2-Changelog) for changes to released software._


### v2.2.0 Dev Build x:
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
* Changed NXMHandler to support Vortex Nexus link association
* Added ModGroups flag and icon.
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
* Automatically set CDN as a preferred server
* Modify labels on Nexus server settings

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