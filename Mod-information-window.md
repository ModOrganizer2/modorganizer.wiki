The mod information window is opened by double-clicking a mod in the list. It has several tabs that display information about the currently selected mod and its relationship with other mods. At the bottom left of the window are two buttons  _Next_ and _Previous_ that can be used to navigate the mods in the list without having to reopen the window. The information entered in the window is typically saved automatically, except for the editors for text files and INI files, which have their own dedicated save button.

## Tabs
<img src="https://user-images.githubusercontent.com/14251494/60926010-31aef880-a273-11e9-8285-67de909f0df8.png">

Some tabs are displayed with grey text. This is to signal that these tabs are empty of information. In this example, the mod has no INI files, images, conflicts or notes. These tabs can be selected regardless, but will not contain useful information.

## Text and INI Files
<a href="https://user-images.githubusercontent.com/14251494/60925740-89009900-a272-11e9-9fd8-a8714ee488a2.png"><img src="https://user-images.githubusercontent.com/14251494/60925740-89009900-a272-11e9-9fd8-a8714ee488a2.png" width="400" align="right"></a>
Both the Text and INI Files tabs are similar: they show text files in a list on the left and clicking them shows their content in the editor on the right. Text files are any files ending with `.txt`, while INI files end in `.ini` or `.cfg`.

Once a file is loaded in the editor, it can be modified. Click the save button above the editor or press Ctrl+S to save the modifications. Attempting to close the window without saving the file will show a confirmation.

Next to the save button is a toggle for word wrap. When on, lines that extend past the width of the editor will be wrapped to the next line. When off, a horizontal scrollbar will be shown instead. There is also an _Open in Explorer_ button, which will open Windows Explorer and navigate to the file. The text next to this button shows the path to the file.

Below the file list is a _filter_. It can be used to filter items in the list by name.

## Images
<a href="https://user-images.githubusercontent.com/14251494/60926540-d5e56f00-a274-11e9-8cbe-cacbb2d69e39.png"><img src="https://user-images.githubusercontent.com/14251494/60926540-d5e56f00-a274-11e9-8cbe-cacbb2d69e39.png" width="400" align="right"></a>
This tab shows all the images present in the mod in a list on the left. Clicking an image in the list will display it on the right. The intent of this tab is to show images like screenshots or documentation, although it will display any kind of image file.

The list can be resized by moving the handle just to the right of it. Resizing the list will also resize the thumbnails so they are always square. Below the list is a checkbox to show `.dds` files. These are typically textures provided by the mod. This checkbox is unchecked by default because some mods can have thousands of those textures, which would flood the list. At the bottom of this section is a _filter_, which can be used to filter the images by name.

A larger version of the selected image is displayed on the right. Above the image is an _Open in Explorer_ button, which opens Windows Explorer and navigates to the file. Next to the button is the path to the file, followed by its dimensions in pixels.

## Optional ESPs
<a href="https://user-images.githubusercontent.com/14251494/60926828-c0247980-a275-11e9-9831-7a105fb483ec.png"><img src="https://user-images.githubusercontent.com/14251494/60926828-c0247980-a275-11e9-9831-7a105fb483ec.png" width="400" align="right"></a>
Mods can have a variety of _plugins_, usually with the extension `.esp`, `.esm` or `.esl`. The game will only recognize these plugins if they are in the root folder of the mod. If they are in a subfolder, they will not be used by the game. Therefore, Mod Organizer can move these files in and out of the root as a way of enabling and disabling these plugins.

The list on the right captioned _Available ESPs_ shows all the plugins that are in the root folder of the mod. These plugins can be disabled by selecting them and clicking the arrow pointing to the left. Once disabled, the plugin will appear in the list to the left, captioned _Optional ESPs_. These plugins will not be used by the game.

When a plugin is disabled, the file is moved to a new folder named `optional` in the mod's root folder. If the plugin is then enabled again, the file will be moved back to the root folder. Therefore, after moving plugins back and forth, an empty `optional` folder may be left in the mod's root folder. This is normal and the folder can be deleted.

If a plugin is already in a subfolder when the mod information window is opened, Mod Organizer will remember that folder as long as the window stays open. If the plugin is activated, it will be moved to the root folder. If it is then disabled again, it will be moved back to its original folder, _not_ `optional`. However, if the plugin is activated and the mod information window is closed, that information is lost. Reopening the window and disabling the plugin will move it to the `optional` folder.

## Conflicts
<a href="https://user-images.githubusercontent.com/14251494/60927449-febb3380-a277-11e9-9de3-7780ba1e7552.png"><img src="https://user-images.githubusercontent.com/14251494/60927449-febb3380-a277-11e9-9de3-7780ba1e7552.png" width="400"></a>

The _Conflicts_ tab has two sub-tabs: _General_ and _Advanced_. Both are used to display conflicting files between the selected mod and other mods. Conflicts are not necessarily a problem, but they may indicate an incompatibility between two mods. When the same file is present in two or more mods, the _priority_ column of these mods in the main list determines which mod wins.

### General
<a href="https://user-images.githubusercontent.com/14251494/60927345-95d3bb80-a277-11e9-9545-6e9e6ead5825.png"><img src="https://user-images.githubusercontent.com/14251494/60927345-95d3bb80-a277-11e9-9545-6e9e6ead5825.png" width="400" align="right"></a>

The _General_ tab shows three lists:

 - The top list shows files from this mod that also exist in other mods that have a _lower_ priority. When the game looks for these files, it will use those provided by this mod. The second column, _Overwritten Mods_, shows all the other mods that contain the same file, but were ignored because their priority is lower.

 - The middle list shows the opposite: it shows the files from this mod that also exist in other mods with a _higher_ priority. When the game looks for these files, it will _not_ use the files from this mod. Instead, the game will use the file provided by the mod mentioned in the second column, _Providing Mod_.

 - The bottom list shows files in this mod that do not conflict at all. When the game looks for these files, this mod will provide them.

The number of files in each of these lists is displayed in a box to the right. These lists can also be collapsed by clicking their caption. The arrow icon will change depending on whether the list is collapsed or not.

### Advanced
<a href="https://user-images.githubusercontent.com/14251494/60928498-b3a31f80-a27b-11e9-93db-a60d80a45bcc.png"><img src="https://user-images.githubusercontent.com/14251494/60928498-b3a31f80-a27b-11e9-93db-a60d80a45bcc.png" width="400" align="right"></a>

The _Advanced_ tab shows only one list with three columns. The list contains all the files that exist in this mod, regardless of whether they are used by the game or not. The first column lists all the mods that provide the same file, but are _lower_ in priority. The last column lists all the mods that provide the same file, but are _higher_ in priority. The middle column shows the file name.

At the bottom are a few options. If _Show files that have no conflicts_ is unchecked, files that only exist in this mod will not be visible, since they do not conflict with anything. The other options determine whether all the mods involved in the conflict should be displayed, or only the nearest mods. For example, if two other mods provide the same file, but both are lower in priority, the nearest mod is the one that has the highest priority. If the option is checked, only the nearest mod is displayed in the first or third columns.

There is also a _filter_ at the bottom right which filters files on all three columns.

## Categories
<a href="https://user-images.githubusercontent.com/14251494/60929259-9754b200-a27e-11e9-95ed-8dc3a689faea.png"><img src="https://user-images.githubusercontent.com/14251494/60929259-9754b200-a27e-11e9-95ed-8dc3a689faea.png" width="400" align="right"></a>

Mods can be assigned _categories_ which can be displayed in a column as well as used by filters in the main mod list. A mod can have multiple categories, but can only have one _primary_ category. The primary category can be selected in  a list at the bottom of the mod information window that contains all the selected categories. It is shown in the main mod list under the _Category_ column.

If all the categories for a mod are unchecked, the mod cannot have a primary category, the list at the bottom will be disabled and the column for that mod in the main list will be empty.