# <img src="https://github.com/mmattner/vPinBackupManager/blob/master/Help/img/logo.png" width="20" /> Overview
This panel displays all games that are installed in the Pup database in a sortable table.

<img src="https://github.com/mmattner/vPinBackupManager/blob/master/Help/img/installedGames.jpg" width="360" alt="Installed Games"/>


Entries within this table have a colour coded first column marker used to indicate the status of backups for the corresponding game. Users may select one or more rows in this table to operate on using the buttons seen across the top of the table. The most recently selected row is treated as the primary row selection and information about this row is displayed in other panels within the application.

In the screenshot shown, the first three rows are selected.
* The first row is a game that has been backed up but the backup does not match the game on disk - shown with a red first column marker.
* The second row is a game that has been backed up and the backup matches the game on disk - shown with a green first column marker.
* The third row is a game that has not been backed up - shown with a white first column marker.

Jump straight to [Games List Control Buttons](https://github.com/mmattner/vPinBackupManagerApp/wiki/Installed-Games-Panel#-games-list-control-buttons) if you want to jump straight into using the tool.


# <img src="https://github.com/mmattner/vPinBackupManager/blob/master/Help/img/logo.png" width="20" /> Viewing Backup Differences
Hovering over a game marked as not matching the backup (first column marker shown in red) will provide a tooltip identifying all the differences between the backup file and the files currently installed. This allows the user to better understand the inconsistency and determine how to resolve it.

In the example below, the game <strong>007 Goldeneye (Sega 1996) VPinWorkshop 1.0 Mod VR</strong> is being hovered over (screen capture does not show the pointer icon) and shows that the POV file has differences and that several Pinup Database entries differ also.
<img src="https://github.com/mmattner/vPinBackupManager/blob/master/Help/img/gameDifferencesTooltip.jpg" width="360" alt="Game Difference Tooltip"/>


Changes shown in the tooltip are broken into the following categories:

* **Selected Game Filter Variables**: Custom filter variable (overrides) created by the user differ between the live system and backup. Management of the selected games filter variables are discussed in [Selected Game Filter Variables](https://github.com/mmattner/vPinBackupManagerApp/wiki/Installed-Games-Panel/selectedGameFilterVariables.html).

* **Selected Game Custom Path Filters**: Custom path filters created by the user differ between the live system and backup. Management of the selected games custom filters is discussed in [Selected Game Custom Filters](https://github.com/mmattner/vPinBackupManagerApp/wiki/Installed-Games-Panel/selectedGameCustomFilters.html).

* **Selected Game Content**: Game content such as game files or game related entries in merged files (such as B2STableSettings.xml) differ between the live system and backup.

* **Selected Game Pinup Details**: Pinup database values for the game differ between the live system and backup.

* **Selected Game Registry Content**: Game specific registry settings differ between the live system and backup.


The tooltip will describe the nature of the differences between the live system and backup for each difference.

The [Selected Game Content](https://github.com/mmattner/vPinBackupManagerApp/wiki/Installed-Games-Panel/selectedGameContent.html) and [Selected Game Details](https://github.com/mmattner/vPinBackupManagerApp/wiki/Installed-Games-Panel/selectedGameDetails.html) panels can be used to investigate further the differences identified for the selected game.


# <img src="https://github.com/mmattner/vPinBackupManager/blob/master/Help/img/logo.png" width="20" /> Filtering Games
The Filter by Emulator combo box allows users to filter the games displayed in the game details table.

There are two filters available:
1. **Emulator**: allows users to limit displayed games based on the emulator that game is using.
2. **Game Status**: allows users to limit displayed games based on the games relationship to its backup.
<img src="https://github.com/mmattner/vPinBackupManager/blob/master/Help/img/filteringGames.gif" width="360" alt="Filtering Games">