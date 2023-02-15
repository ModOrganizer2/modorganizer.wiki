This page is an attempt to dive deeper into some common issues and solutions.

Before assuming this is a problem with MO2 please make sure to:
* Test running things outside Mo2.
* Testing on a new empty profile (select DefaultGameSettings when creating it)
* Making sure you don't have leftover mods in your actual game folder and data folder that could cause crashes.
* Have correct version of script extender for the correct version of the game, as well as all the script extender mods being up to date as well.
* Disabling Antivirus.
* Completing Windows Updates.
* Rebooting PC (using the actual "Restart" option, not shutdown, or it will not help). 

<details><summary><i>Click things with arrows to expand them</i></summary>
<p>Note: If you see this without clicking on something, this page does not support your browser.  Chrome or Firefox is recommended.</p>
</details>

For other games (with basic support), check the [basic_games wiki](../../../modorganizer-basic_games/wiki), too.

## List of possible issues

<details><summary>Form 43 warning</summary><p>
<list>
  <li><a href=#user-content-form-43>Upgrade your plugin files using the Creation Kit</a></li>
</list>
</p></details><br>

<details><summary>Failed to start process (the parameter is incorrect [87])</summary><p>
<list>
  <li><a href=#user-content-solution-exe-options>Check the options for the executable</a></li>
  <li><a href=#user-content-solution-anti-malware>Disable anti-malware and anti-virus programs</a></li>
</list>
</p></details><br>

<details><summary>My mods don't show up in the game / LOOT / Wrye Bash / xEdit!</summary><p>
<list>
  <li>Make sure you are running the game/tool using MO2</li>
  <li>Restart your PC</li>
  <li><a href=#user-content-solution-anti-malware>Disable anti-malware and anti-virus programs</a></li>
  <li><a href=#user-content-solution-clear-system-log>Do not clear the Windows system log</a></li>
  <li><a href=#user-content-solution-windows-event-log-service>Check the Windows Event Log service</a></li>
  <li><a href=#user-content-solution-windows-update>Check for pending Windows updates</a></li>
</list>
</p></details><br>

<details><summary>Switching profiles causes MO2 to crash!</summary><p>
<list>
  <li><a href=#user-content-solution-anti-malware>Disable anti-malware and anti-virus programs</a></li>
</list>
</p></details><br>

<details><summary>I have an Alienware/Dell computer and MO2 crashes!</summary><p>
<list>
  <li><a href=#user-content-solution-alienware-dell>Update or uninstall Alienware/Dell software</a></li>
</list>
</p></details><br>

<details><summary>Bodyslide failed to load setup.xrc / BodySlide.xrc file!</summary><p>
<list>
  <li><a href=#user-content-solution-anti-malware>Disable anti-malware and anti-virus programs</a></li>
</list>
</p></details><br>

<details><summary>Skyrim SE or SKSE64 crashes when launched through MO2!</summary><p>
<list>
  <li><a href=#user-content-solution-firewall>Block Skyrim SE in your firewall</a></li>
</list>
</p></details><br>

## List of possible solutions

<details><summary>Form 43 warning</summary><p><a id=form-43></a>
The form 43 warning typically involves Skyrim LE plugins that were ported to a Skyrim SE install. The latest version of plugin files that was released on LE was 43, while SE has a newer version 44. Sometimes, the game is able to load older records and so this may not be an issue, however, it is typically ideal to upgrade the plugin files to the latest version.

To do so, you will need to install the Skyrim SE Creation Kit. [Instructions are here.](https://www.creationkit.com/index.php?title=Category:Getting_Started) This will need to be added to Mod Organizer 2 as an executable. It can typically be auto-detected, so restarting MO2 may be all that you need to do. It is important to install [SSE CreationKit Fixes](https://www.nexusmods.com/skyrimspecialedition/mods/20061), otherwise some forms won't convert properly.

Launch the CK via MO2. Once the GUI has finished loading, you will need to use the 'Open' dialog to select the plugin that you wish to upgrade. Right click the plugin and select it as the 'primary' plugin and make sure the box has an X. Once this is done, hit OK to load the plugin into the CK. This process can take quite some time, and there may be a lot of warnings. You can usually just ignore these.

The CK will generally automatically upgrade the form version simply by resaving the plugin, however you often need trigger the CK to flag the plugin as being changed first. The easiest way to do this is to find a record stored in the plugin file, typically marked by an asterisk (*). You can add a letter to a record name, change it back, and it will then be marked as having a change. Simply save the plugin and the form should now be updated to version 44. 

</p></details><br>

<details><summary>Disable anti-malware and anti-virus programs</summary><p><a id=solution-anti-malware></a>
USVFS hooks into the programs you run through MO2.  To many anti-malware programs, this can look like a nefarious action.  Many of these program will interfere with MO2 or USVFS with absolutely no indication to the user.  Adding exclusions or exceptions to the entire MO2 installation folder, not just the executable, may allow MO2 and USVFS to work correctly.  Some particularly stubborn programs seem to not respect exclusions and may need to be completely uninstalled.

_Note: Not all users will be affected by this in the same way._

_Note: This list is non-exhaustive.  This only includes programs we've seen interfere._

**Acronis**

Some versions of Acronis backup software include anti-ransomware protection.  Adding an exclusion for ModOrganizer.exe should work.  Last reported: 2018-08-03.

**Avast**

No details available.

**Bitdefender**

Adding exclusions for the entire MO2 installation folder works for some users.  Other users have had to completely uninstall Bitdefender.  Last reported: 2018-08-01.

**Malwarebytes**

No details available.

**VIPRE Advanced Security**

Adding exclusions for the entire MO2 installation folder works for some users.  Other users have had to manually specify exclusions for each executable in the MO2 installation folder.  Last reported: 2018-12-29.

**Windows Defender**

No details available.
</p></details><br>

<details><summary>Check the options for the executable</summary><p><a id=solution-exe-options></a>
In the Modify Executables dialog, double-check the "start in" and "arguments" fields for the executable having problems.  The possible problems are too numerous to list here.  If you're not sure what they should be, maybe ask in the Discord channel.
</p></details><br>

<details><summary>Check the Windows Event Log service</summary><p><a id=solution-windows-event-log-service></a>
For currently unknown reasons, the Windows Event Log service can be critical to properly hooking some programs like LOOT, Wrye Bash, and xEdit.  As of version 2.1.4, MO2 will warn the user of a busted event log service when running an executable.

To check the state of the service, open the Windows start menu and type "Services".  Find the "Windows Event Log" service in the list.  The status should be "running" and the startup type should be "automatic".  If they are not in this state, double-click the service to bring up the properties.  Change the startup type in the drop-down menu, hit apply, and then hit the start button.

If the service refuses to start, something could be wrong with Windows logs.  Fixing this is out of the scope of this wiki.  One user has reported success by deleting the logs located somewhere in the C:\Windows folder.
</p></details><br>

<details><summary>Do not clear the Windows system log</summary><p><a id=solution-clear-system-log></a>
For currently unknown reasons, the Windows system log can cause problems if it has been cleared.  This can happen if it's done manually with the Windows Event Viewer or if it's done automatically with a tool like CCleaner.  Any time the system log is cleared, your PC must be restarted for MO2 to work properly.

In the case of CCleaner, this should be able to be avoided by disabling the "Advanced > Windows Event Logs" option.
</p></details><br>

<details><summary>Update or uninstall Alienware/Dell software</summary><p><a id=solution-alienware-dell></a>
A crash in this manner is usually caused by a program that creates overlay icons on files.  This is an incompatibility between these programs and Qt, the GUI framework used by MO2.

A known offender of this is software for Alienware or Dell computers that may be called Alien Respawn or Dell Backup and Recovery.  This comes stock on many of their computers.  Installing the most recent version of this software should resolve the issue. Alternatively, uninstalling the software should also fix the issue.

Hopefully useful information: https://www.dell.com/support/article/us/en/04/sln297423/dell-backup-and-recovery-18-overview-and-install?lang=en
</p></details><br>

<details><summary>Block Skyrim SE in your firewall</summary><p><a id=solution-firewall></a>
Skyrim SE has an annoying bug where it can crash when able to connect to the internet.  For some reason, launching the game through MO2 can cause this issue to occur, even if it doesn't occur when the game is launched outside of MO2.  To confirm this is an issue, I suggest you disable your entire internet connection and try again.  Pull the Ethernet cable.  Disable your WiFi antenna.  

If the game launches successfully in that state, block anything remotely related to the game from the internet.  That includes the game itself (SkyrimSE.exe), the Creation Kit (CreationKit.exe), and even SKSE64 (skse64_loader.exe).  You can do this with Windows Firewall.  On Windows 10, you'll want to use the app "Windows Defender Firewall with Advanced Security."
</p></details><br>

<details><summary>Check for pending Windows updates</summary><p><a id=solution-windows-update></a>
Another one where we're not quite sure why it matters.  May be related to the Windows event logging stuff. Install any updates you have pending.</p></details><br>

## The content of &lt;data&gt; does not look valid

When installing a mod, Mod Organizer will try to find the folder that contains the data files for the game. Some mods are not packaged in a way that Mod Organizer can recognise automatically. In this case, a message will be shown that looks like "The content of &lt;data&gt; does not look valid". The message may be different for some games.

<a href="https://user-images.githubusercontent.com/14251494/104821521-77566500-580a-11eb-9545-d8ceaacce8d1.png"><img src="https://user-images.githubusercontent.com/14251494/104821521-77566500-580a-11eb-9545-d8ceaacce8d1.png" width="400">

When this happens, the folder that contains the data files must be located manually. Right-clicking this folder will show a menu that has "Set as &lt;data&gt; directory".

<a href="https://user-images.githubusercontent.com/14251494/104821544-9fde5f00-580a-11eb-8b6f-c9765530bae9.png"><img src="https://user-images.githubusercontent.com/14251494/104821544-9fde5f00-580a-11eb-8b6f-c9765530bae9.png" width="400">

Once the correct data folder has been selected, Mod Organizer will instead say that "The content of &lt;data&gt; looks valid."

<a href="https://user-images.githubusercontent.com/14251494/104821556-b71d4c80-580a-11eb-87e0-9a0aff35e0b4.png"><img src="https://user-images.githubusercontent.com/14251494/104821556-b71d4c80-580a-11eb-87e0-9a0aff35e0b4.png" width="400">

### Finding the correct folder

The correct data folder will contain the files and/or folders that would be copied to game's data folder if the mod was installed manually. In the example below, the folder `Data Files` is the correct one because it contains a folder `Meshes`, which is a folder that is used by the game Morrowind.

<a href="https://user-images.githubusercontent.com/14251494/104821568-cc927680-580a-11eb-9557-a1e59898933f.png"><img src="https://user-images.githubusercontent.com/14251494/104821568-cc927680-580a-11eb-9557-a1e59898933f.png" width="400">

Other mods may have a data folder that is deeper in the hierarchy:

<a href="https://user-images.githubusercontent.com/14251494/104821583-e9c74500-580a-11eb-92df-06bdbe7b0d37.png"><img src="https://user-images.githubusercontent.com/14251494/104821583-e9c74500-580a-11eb-92df-06bdbe7b0d37.png" width="400">

Some mods are not packaged in a way that Mod Organizer can install at all. For example, some mods will provide one data folder, along with multiple secondary folders with alternate versions of data files. In the example below, the main data folder is indicated by an arrow, but there are also several other folders that contain their own data folder.

<a href="https://user-images.githubusercontent.com/14251494/104821592-02cff600-580b-11eb-974d-70999c365819.png"><img src="https://user-images.githubusercontent.com/14251494/104821592-02cff600-580b-11eb-974d-70999c365819.png" width="400">

This type of mod cannot be installed automatically by Mod Organizer. It must be installed manually, although it can still be managed by Mod Organizer. In this particular example, the mod could be first installed by selecting the main `Data Files` folder. Once the mod installed, its content can be opened in Windows Explorer (right-click the mod in the mod list, select _Open in Explorer_) and the content of the downloaded zip file manually extracted in the correct location.

The window also supports creating folders on the fly by right-clicking any existing folder. Files and folders can be moved around the list freely, which allows for setting up the structure within the window, prior to installation. For more complex structures, it is recommended to use Windows Explorer and to manually extract files from the downloaded archive.

There is no real general walkthrough for installing mods that are packaged this way. Each mod is different and must be unpackaged differently. Some mods will provide instructions in a text file inside the downloaded archive or on the website they come from, such as Nexus.


## There are files in your Overwrite mod directory
<a href="https://user-images.githubusercontent.com/14251494/115777185-f7004c80-a382-11eb-9bfc-939b6fe1412c.png"><img src="https://user-images.githubusercontent.com/14251494/115777185-f7004c80-a382-11eb-9bfc-939b6fe1412c.png" width="400" align="right"></a>
The mod list contains a special mod called _Overwrite_. It contains any new file created in the Data folder by the program being run. It will often contain logs or INI files, but it can also have the output of tools like FNIS. Mod Organizer will show a warning in the top right any time there is a file in _overwrite_. The warning is informational, it does not necessarily indicate a problem.

This _Overwrite_ pseudo-mod will always be at the end of the mod list, with the highest priority. It cannot be moved. Therefore, if the same file exists in a mod and in _overwrite_, the latter will always win and will always be used by the game. If the files in _overwrite_ are correct, the warning can be ignored. It is not an error. However, these files can also be moved to a new or existing mod to remove the warning and have more control on their priority.

Since the overwrite mod is always enabled it means that its contents will still be there even if you switch profile, potentially adding files there that were generated for a different set of mods.

If you already have files in overwrite when you generate new ones (like installing a mod from the in game manager), distinguishing which files are from the mod and which were already there can become difficult.

There are several ways to handle files in _overwrite_:

1) Leave the files there and ignore the warning. This can be fine, but some mods may not work properly if some of their files are overridden and new generated files will be hard to distinguish.

2) Move all the files to a new mod. Right-click the _overwrite_ entry in the list, select "Create Mod..." and give it a name. All the files will be moved to that mod, which will appear at the end of the list, just above _overwrite_. The new mod is disabled by default and so should be activated to keep the files visible to the game.

3) Move all the files to an existing mod. Right-click the _overwrite_ entry in the list, select "Move content to Mod..." and select the destination mod. All the files will be moved to that mod.

4) Move files manually to existing mods. Double-click the _overwrite_ entry in the list, it will open a window that shows all files and folders present in _overwrite_. They can be dragged and dropped into existing mods in the list.

5) Delete the files. This is not typically a good solution. The files may be necessary (such as the files created by FNIS) or might be recreated the next time the game or tool is run (such as log files).