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

## List of possible issues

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
Another one where we're not quite sure why it matters.  May be related to the Windows event logging stuff. Install any updates you have pending.  