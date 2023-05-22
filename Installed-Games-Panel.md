# Overview

# Colour Coding Rules

# Viewing Backup Differences

# Filtering Games

# Restoring Deleted Games

# Importing New Games

# Sorting Games
The headings in the game list allow rows to be sorted. Clicking on the headers will adjust row sorting. In this example, rows are being sorted by game name in a descending order.
![image](https://github.com/mmattner/vPinBackupManagerApp/assets/483200/6fb16278-66fc-44a2-9aae-5dcc770f366c)
Sorting can be performed on both the Emulator and Name columns in either an ascending or descending order. As can be seen in the Name column heading, an arrow identifies the sort order being used.
# Games List Control Buttons
Five buttons residing across the top of the **Installed Games** panel provide the key operations that are perfomed within VPBM, these operations are described below.
![image](https://github.com/mmattner/vPinBackupManagerApp/assets/483200/6257a197-a379-4821-a1e7-332506a3660b)
## Backup Game
Pressing this button triggers processing to loop through all selected games and generate new backup files for them, these backup files will be stored within the configured backup directory within a subdirectory based on the games emulator. Backup files contain a full set of fiels and metadata used to restore the game when required, this content includes:
1. All emulator specific game files, such as (for VPX) rom files, backglass and POV files, and (for Future Pinball) BAM config files. These files will vary by emulator.
2. Pinup Pup Packs - for games with pup packs
3. Pinup Player Media - for display within Pinup Popper
4. A game manifest file (**manifest.json**) which identifies and charecterises every file within the backup file
5. A game details file (**gameDetails.json**) which stores every piece of game information found in the Pinup database Games table for the game.
6. A registry settings file (**registrySettings.json**) which stores and game specific emulator registry settings.
7. A custom file paths file (**customFilePaths.json**) which stores filter information to locate and additional 'game specific' emualtor files to be stored.
## Restore Game
Pressing this button triggers processing to loop through all selected games and restoring them to a state consistant with the backup file. This action effectively performs the reverse of the **Backup Selected** button. All game and pinup files are restored, additionally the pinup database is updated to match the stored content and and registry settings defined for the game are also updated.
## Delete Game
Pressing this button deletes the game content, removing the game entirely from the current system for all selected games. Any backup files are NOT deleted meaning that they can be re-imported if required. This is achieved using the **Import/Export -> Import New** menu option. A warning dialog is provided to ensure that users confirm the delete action is required.
## Delete Backup
Pressing this button deletes all selected game backups, however gamre content is left as is.
## Export Backup
This button is only enabled if two pre-conditions are met:
1. An **Export Path** value has been configured in settings to specify where exporeted backups should be placed.
2. An **Export Host Identifier** value has been configured in settings to specify which host to generate exported backups for.
If clicked, existing backups for all selected games will be processed, with new copies made encoded for export to the intended **Export Host Identifier**. Once generated, these exports can be copied onto media and transferred to the export host.
# Progress Reporting
Processing triggered by these buttons can take some time, as such a progress bar is displayed across the bottom of the application while operations are occuring as shown below. Note the **Import New** operation does not show progress in this way.
![image](https://github.com/mmattner/vPinBackupManagerApp/assets/483200/4b15e9e5-f60c-4a6b-a9e4-c3f8dd2dec0f)
