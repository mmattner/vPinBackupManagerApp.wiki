![image](https://github.com/mmattner/vPinBackupManagerApp/assets/483200/602aa57a-d35b-4d79-971a-9319df3b2161)

# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Overview
Functionality exists to import new games into the system. This allows game backups, not currently stored by VPBM to be copied to VPBMs backup folder structure, and to be restored from there - effectively performing an install of the games. Imported backups cannot already reside in the VPBMs backup folder structure, these backups can be restored using the [Restore Game Backups](https://github.com/mmattner/vPinBackupManagerApp/wiki/Restore-Game-Backups-Form) functionality, found in the [Import Menu](https://github.com/mmattner/vPinBackupManagerApp/wiki/Import-Menu).
# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> How to Import New Games
New games can be imported in one of two ways:

## Import Games Using Import Menu
The following steps are used to import new games using menu options.
1. Select the **Import New Games** option from the [Import Menu](https://github.com/mmattner/vPinBackupManagerApp/wiki/Import-Menu).
2. In the resulting **Import Pinball Backups** dialog, select one or more backups to restore.
3. Press the **Open** button to trigger the import.
![image](https://github.com/mmattner/vPinBackupManagerApp/assets/483200/9f758b24-20b7-4820-8763-48342083098a)

## Import Games By Dragging Files into Games List
The following steps are used to drag and drop.
1. Use the Windows File Explorer to locate the backup file(s) to import and select them.
2. Drag the files onto the VPBMs Installed Games List (as highlighted in red) and drop them to trigger the import.
![image](https://github.com/mmattner/vPinBackupManagerApp/assets/483200/d35bcf22-3465-4c0d-a8f4-3510ec8d0d50)

# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" />  What Happens During an Import
The import process adds one step to the process performed by the [Restore Game Backups](https://github.com/mmattner/vPinBackupManagerApp/wiki/Restore-Game-Backups-Form) functionality, in that prior to the game being restored it is copied into the appropriate backup folder. As such, the full import process is:

1. Select the files to import.
2. Validate the files and copy the valid backups to the appropriate backup folder, based on emulator and game name extracted from the file.
3. Restore the game to disk.

_WARNING: Should the imported game correspond to a game already found in the Pinup System database, the game will be copied into the backup directory, but not restored - this allows VPBM to highlight any differences between the imported backup and the game as installed as is described in [Installed Games](https://github.com/mmattner/vPinBackupManagerApp/wiki/Installed-Games-Panel)._