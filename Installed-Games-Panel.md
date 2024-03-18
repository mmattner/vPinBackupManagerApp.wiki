# <img src="https://github.com/mmattner/vPinBackupManager/blob/master/Help/img/logo.png" width="20" /> Overview
This panel displays all games that are installed in the Pup database in a sortable table.

<img src="https://github.com/mmattner/vPinBackupManager/blob/master/Help/img/installedGames.jpg" width="360" alt="Installed Games"/>


Entries within this table have a colour coded first column marker used to indicate the status of backups for the corresponding game. Users may select one or more rows in this table to operate on using the buttons seen across the top of the table. The most recently selected row is treated as the primary row selection and information about this row is displayed in other panels within the application.

In the screenshot shown, the first three rows are selected.
* The first row is a game that has been backed up but the backup does not match the game on disk - shown with a red first column marker.
* The second row is a game that has been backed up and the backup matches the game on disk - shown with a green first column marker.
* The third row is a game that has not been backed up - shown with a white first column marker.

Jump straight to [Games List Control Buttons](https://github.com/mmattner/vPinBackupManagerApp/wiki/Installed-Games-Panel#-games-list-control-buttons) if you want to jump straight into using the tool.
![image](https://github.com/mmattner/vPinBackupManagerApp/assets/483200/aa45884c-12ae-4d2d-8ad1-0a9defd3c9c2)

# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Colour Coding Rules
Non backed up games use the default colouring of black text on white rows when unselected and white text on blue rows when selected.
1. The game AC-DC (Stern 2012) Britman 1.01 MOD in the screenshot is an example of an unselected row that has not been backed up.
2. The game AC-DC (Stern 2012) Ninuzzu 1.5 SSF MOD in the screenshot is an example of a selected row that has not been backed up.

Colouring of backed up games reflects the status of the individual backups by comparing the contents of each games backup , to the corresponding files found in the system. A green shading theme is used when the backup content matches the content found on the system, while a red theme is used when there are differences found between the backup file and the content found on the system. The row colours are shaded darker when rows are selected.
1. The game Addams Family, The (Bally 1992) G5k 2.3.1 SSF in the screenshot is an example of an unselected row that has a backup with matching content.
2. The game Addams Family, The (Bally 1992) SG1bsoN 1.0.0 MOD in the screenshot is an example of a selected row that has a backup with matching content.
3. The game Attack from Mars (Bally 1995) G5k 1.1 SSF in the screenshot is an example of an unselected row that has a backup with differing content.
4. The game Attack from Mars (Bally 1995) SG1bson 1.1 MOD in the screenshot is an example of a selected row that has a backup with differing content.
# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Viewing Backup Differences
Hovering over a game marked as not matching the backup (red rows) will provide a tooltip identifying all the differences between the backup file and the files on the system. This allows the user to better understand the inconsistency and determine how to resolve it. In the example the game **Attack from Mars (Bally 1995) G5k 1.1 SSF** is being hovered over (screen capture does not show the pointer icon).
![image](https://github.com/mmattner/vPinBackupManagerApp/assets/483200/5e548828-6395-472e-b304-8594c43998d7)

Changes shown in the tooltip are broken into the following categories:

### Files missing from backup
These are files found on the system (using configured file matching rules) that were not found in the backup file.
### Files only in backup
These are files that exist in the backup file that were not found on the system (using configured file matching rules).
### Files with differences
These are files found to have different content between the system and the backup file.
### Game Details (Database) differs
The backup file contains a copy of all game details found in the PinUp database when it was backed up, this entry is an indication that one or more database entries differ between the system and backup content.
### Game Registry entries differ
Some emulators store information about games in the registry (in particular Visual Pinball/vPinMame) uses the registry to save game settings). These settings are stored in the backup file. This entry is an indication that one or more registry values differ between the system and backup content.
### Game custom file filters differ
This application allows users to define custom file filters to find additional game specific files associated with a game, this is described further in [Custom File Filters](https://github.com/mmattner/vPinBackupManagerApp/wiki/Custom-File-Filters-Panel), however this indication indicates that the custom file filters stored for the current system and game differ from those used when the backup was created.
# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Filtering Games
The Filter by Emulator combo box allows users to filter the games displayed in the game details table.
![image](https://github.com/mmattner/vPinBackupManagerApp/assets/483200/29fb6adf-75a3-45a5-9022-51e0fb773a12)

There are two filtering options available:
1. **Filter on Emulator** allows users to limit displayed games to a single emulator, or all emulators
2. **Only View Games Requiring Action** allows users to hide all games that have matching backups and only show games still requiring action
# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Restoring Deleted Games
Refer to [Restoring Game Backups](https://github.com/mmattner/vPinBackupManagerApp/wiki/Restore-Game-Backups-Form) for details on how to restore previously deleted games from stored backups.
# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Importing New Games
Refer to [Importing New Games](https://github.com/mmattner/vPinBackupManagerApp/wiki/Import-New-Games-Form) for details on how to import new games from out side of the stored backups.
# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Sorting Games
The headings in the game list allow rows to be sorted. Clicking on the headers will adjust row sorting. In this example, rows are being sorted by game name in a descending order.
![image](https://github.com/mmattner/vPinBackupManagerApp/assets/483200/6fb16278-66fc-44a2-9aae-5dcc770f366c)

Sorting can be performed on both the Emulator and Name columns in either an ascending or descending order. As can be seen in the Name column heading, an arrow identifies the sort order being used.
# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Games List Control Buttons
Five buttons residing across the top of the **Installed Games** panel provide the key operations that are perfomed within VPBM, these operations are described below.
![image](https://github.com/mmattner/vPinBackupManagerApp/assets/483200/38e66bec-b1ae-4895-80de-e120fab8351f)
### Backup Games
Pressing this button triggers processing to loop through all selected games and generate new backup files for them, these backup files will be stored within the configured backup directory within a subdirectory based on the games emulator. Backup files contain a full set of fiels and metadata used to restore the game when required, this content includes:
1. All emulator specific game files, such as (for VPX) rom files, backglass and POV files, and (for Future Pinball) BAM config files. These files will vary by emulator.
2. Pinup Pup Packs - for games with pup packs
3. Pinup Player Media - for display within Pinup Popper
4. A game manifest file (**manifest.json**) which identifies and charecterises every file within the backup file
5. A game details file (**gameDetails.json**) which stores every piece of game information found in the Pinup database Games table for the game.
6. A registry settings file (**registrySettings.json**) which stores and game specific emulator registry settings.
7. A custom file paths file (**customFilePaths.json**) which stores filter information to locate and additional 'game specific' emualtor files to be stored.
### Restore Games
Pressing this button triggers processing to loop through all selected games and restoring them to a state consistant with the backup file. This action effectively performs the reverse of the **Backup Selected** button. All game and pinup files are restored, additionally the pinup database is updated to match the stored content and and registry settings defined for the game are also updated.
### Delete Games
Pressing this button deletes the game content, removing the game entirely from the current system for all selected games. Any backup files are NOT deleted meaning that they can be re-imported if required. This is achieved using the **Import/Export -> Import New** menu option. A warning dialog is provided to ensure that users confirm the delete action is required.
### Delete Backups
Pressing this button deletes all selected game backups, however gamre content is left as is.
### Export Backups
This button is only enabled if two pre-conditions are met:
1. An **Export Path** value has been configured in settings to specify where exporeted backups should be placed.
2. An **Export Host Identifier** value has been configured in settings to specify which host to generate exported backups for.
If clicked, existing backups for all selected games will be processed, with new copies made encoded for export to the intended **Export Host Identifier**. Once generated, these exports can be copied onto media and transferred to the export host.
# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Installed Games Context Menu
The five operations provides in the **Games List Control Buttons** section above are also available via a right mouse button context menu within the **Games List** for the row that the mouse button is clicked in. Available context menu items are limited to those relevant to the selected row.

In the image below, the selected row does not have a backup, so the **Restore Game**, **Delete Backup**, and **Export Backup** options are not provided.

In addition to the row based commands, the context menu also provides acces to the and commands from the [Import / Restore Menu](https://github.com/mmattner/vPinBackupManagerWiki/wiki/Import-Restore-Menu).
![image](https://github.com/mmattner/vPinBackupManagerApp/assets/483200/7feb818c-11ad-4abc-a911-4b363e8e23c4)

# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Progress Reporting
Processing triggered by these buttons can take some time, as such a progress bar is displayed across the bottom of the application while operations are occuring as shown below. Note the **Import New** operation does not show progress in this way.
![image](https://github.com/mmattner/vPinBackupManagerApp/assets/483200/4b15e9e5-f60c-4a6b-a9e4-c3f8dd2dec0f)
