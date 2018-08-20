_See [Mod Organizer 2 Changelog](https://github.com/Modorganizer2/modorganizer/wiki/Mod-Organizer-2-Changelog) for changes to released software._

Current v2.1.5 development:
* Added "enable selected" and "disable selected" to plugin list context menu
* Added "enable selected" and "disable selected" to mod list context menu
* Allowed the user to cancel launching an executable when VFS mapping is canceled
* Prevented the user from deleting the currently active profile
* Added detection of errors when writing downloads to disk (e.g., out of space), notify the user, and cancel the download to prevent corruption and crashes
* Fixed included Paper Dark 3.0.1 theme for disabled menu items (introduced in Dev Build 1)

v2.1.5 Dev Build 1:
* Fixed plugin sort button for Skyrim VR
* Fixed endorsement of newly downloads mods (broken in 2.1.4)
* Fixed selecting the active profile when opening the profiles dialog
* Fixed the file category (main, update, etc.) when manually querying info
* Fixed capitalization of "Open in Explorer" in the mod list context menu (thanks, Freso!)
* Modified mod/plugin load order backups to list from newest to oldest
* Allowed stylesheets to modify toolbar widgets
* Added "Open File" to downloads context menu (thanks, Freso!)
* Updated included Paper themes by 6780-00/Kob to version 3.0.1
* Modified dark and dracula themes to show colors on downloads text
* Modified dracula theme to better distinguish disabled options (thanks, Kob!)
* Allowed python plugins to be an IPlugin object
* Added "mwse" to the list of top level directories (thanks, NullCascade!)