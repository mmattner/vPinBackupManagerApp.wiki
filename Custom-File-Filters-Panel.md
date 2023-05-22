# Overview
At times there will be games for which the default file filters do not pick up all associated emulator game content. This may occur because the game uses multiple ROMs (in VPX) or perhaps there are specific library files required for the game (Future Pinball).

The Custom File Filters panel is designed to address this sort of situation by allowing users to add their own additional game specific filters directly targeting these missing files. These filters, once added are stored with the game, both in the backup file and in the Pinup System database.

Custom File Filters are only designed to work within the emulator directory structure, the base emulator directory for the selected game is shown in the Emulator Base Path text field.

As custom file filters are modified, content in the Selected Game Content panel are immediately updated to reflect.

In addition to managing custom filters, the Custom File Filters panel provides a summary of filter varaibles that are available for use. These variables are extracted from table scripts, however for variables other than **[GAMENAME]** a facility is provided for users to override individual variables for a given game. This is provided to handle cases where automatic extraction of variables is not possible, or producing incorrect results.

![image](https://github.com/mmattner/vPinBackupManagerApp/assets/483200/0c7b9e96-42ba-4a3d-b0e8-eecbf919273e)

# Defining a Filter

# Path Variables

# Managing Custom File Filters
hree buttons are provided to allow users to **Create** new, **Update** or **Delete** existing custom filters. These buttons will become available when they are valid to use.

Once defined custom file filters will be considered along with the default file filters for the games emulator and influence which files are considered part of the game.
# Making Custom File Filters Global
Should it be determined that a custom filter should be applied to all games for the current emulator, then the filter should be added globally via the VPBM configuration file, as described in [Application Settings](https://github.com/mmattner/vPinBackupManagerWiki/wiki/Application-Settings).