
![image](https://github.com/mmattner/vPinBackupManagerApp/assets/483200/1ccf22f9-0660-4566-98d0-f94b0438772f)

# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Overview
<a href="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/fb07c185-cf32-4574-82b7-5e6ac7c4feba"><img align="right" src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/e7d2b351-dcb3-4d7d-817e-a415f29b381b" title="click to expand"></a>
The **Selected Game Content** panel provides a read only view of game files and related content that make up a game and its settings. This content includes:

1. All emulator defined game files, as dictated by configured gamer filters. Examples includes game/table files, as well as B2S and POV files, VPinMAME ROM, and alt colour/sound files or BAM game config files.
2. Any Pup Pack content for the game from within the Pinup System PupVideo directory.
3. Any Pinup Popper frontend game media files found in the Pinup System POPMedia directory structure.
4. For emulators that make use of registry settings to store game information, a set of registry values used by the game.

As mentioned above, this information is read only and allows users to see what values have been found (when viewing current game content) or what values have been stored in the backup file (when viewing backup game content).

The source of information viewed in this panel is determined by the selections made in the [Selected Game Display Control](https://github.com/mmattner/vPinBackupManagerApp/wiki/Selected-Game-Display-Control) panel.

1. If **Disk** is selected, the displayed content is taken from the currently active Pinup Popper database.
2. If **Backup** is selected, the displayed content is taken from the currently games backup file.

There are two components that make up this panel, these are listed here and described in further detail below.
# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Quick View Status Strip
The Quick View Status Strip is shown as a strip of traffic light coloured rectangles across the top of the **Selected Game Content** panel.

![image](https://github.com/mmattner/vPinBackupManagerApp/assets/483200/0f417cb2-2d05-491e-b48f-a4d9182a3f0c)

This status strip provides a very quick to view indication of the presence or not of key game files. The makeup of the status panels shown in this strip will vary by emulator and is driven by emulator configuration. The colour of each status panel in the strip provides an indication of the game files status, the colours are:

1. A red status panel indicates the corresponding file is marked as mandatory and was not found. Failure to supply this file will result in the game not running or being significantly limited.
2. A green status panel indicates that the file was found.
3. A yellow status panel indicates the file was not found, however the file is not marked as mandatory.

Hovering the mouse over a status panel will provide a description of the file it represents, and for files that were found, will provide the file name for quick reference.

For files that were found a single click will expand the tree view below to navigate to the file that has been clicked on.
# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Tree View

![image](https://github.com/mmattner/vPinBackupManagerApp/assets/483200/131f48d9-54aa-49e6-96d5-d5ff7aae6e3c)

The Tree View is the large "Windows Explorer" like control that dominates the **Selected Game Content** panel.

The tree view provides a complete tree-view representation of all content found for the game. Depending in what game content has been found, the tree-view may have 3 base nodes representing:

1. The game emulator - containing all game emulator specific files
2. Pinup system - containing Pup Pack content and POP media files that were found
3. Registry settings - containing details of game specific registry settings.

Expanding the tree and navigating to a file item will show the full path to the file on either the file system (when **Current** is selected in the [Selected Game Display Control](https://github.com/mmattner/vPinBackupManagerApp/wiki/Selected-Game-Display-Control) panel) or within the backup file. Double clicking on a file entry will attempt to open the file using the default Windows application associated with the file.

Contents of the registry node (if present) provides a quick way of viewing current registry settings for the game.