This page attempts to document the current state of MO2's game support and known issues that are specific to certain games.

The following games are [fully](#full-and-basic-support) supported:
* Skyrim Special Edition
* Skyrim
* Skyrim VR
* [Oblivion](#oblivion)
* Morrowind
* Fallout 4
* Fallout 4 VR
* Fallout 3
* Fallout New Vegas
* Tale of Two Wastelands

The following games have [basic support](#full-and-basic-support) from MO2:

  - Cyberpunk 2077
  - Darkest Dungeon
  - Dark Messiah of Might & Magic
  - Dark Souls
  - Dragon Age: Origins
  - Dungeon Siege II
  - Kerbal Space Program
  - Kingdom Come Deliverance
  - Mirror's Edge
  - Mount & Blade II: Bannerlord
  - No Man's Sky
  - STALKER Anomaly
  - Stardew Valley
  - The Binding of Isaac: Rebirth
  - The Witcher 3: Wild Hunt
  - Valheim
  - Zeus and Poseidon

### Oblivion

To use OBSE in conjunction with MO2 you need to follow these steps: https://github.com/ModOrganizer2/modorganizer/wiki/Running-Oblivion-OBSE-with-MO2

### Full and basic support

MO2 was initially made to support Bethesda games such as Skyrim or Fallout, thus a lots of MO2 features are Bethesda-oriented. Since version 2.4.0, MO2 introduced basic support for other games. This support might still be limited but we are working on improving it! If you'd like to see a new game supported, hop on our [Discord server](https://discord.gg/j7zYEwRshA).

With basic support you should expect MO2 simply placing files from inside mods into a specific folder virtually. Mo2 will only show conflicts between files if the files actually overlap, many games use different folders for each mod, which means that no conflicts will show up in mo2. 
Also in some games that require files to be placed on top level of the game folder, mO2 might have problems virtualizing dll files and executables due to limitations of the VFS.

Some of the games will have some additional features implemented, like mod validity recognition, simple installer support for simple archives and save game listing. If the game requires patching, or uses some sort of plugin system that isn't the bethesda one, you should not expect any support for it.