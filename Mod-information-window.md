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