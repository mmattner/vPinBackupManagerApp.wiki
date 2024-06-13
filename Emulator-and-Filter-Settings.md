# <img src="https://github.com/mmattner/vPinBackupManager/blob/master/Help/img/logo.png" width="20" /> Settings Overview
**Emulator and Filter Settings** are used to control finer details of how **VPBM** will search for content for games installed across one or more emulators. When each game is scanned for content a set of filters defined for the game will be iterated over to look for matching content, which will be displayed within **VPBM**, and form the basis of content for backup and restore operations. While a series of built in filters exist, this window is designed to support users adding their own filters to be applied globally for all games of a given emulator type.

These filters are different to the game specific filters that can be created as described in [Selected Game Custom Filters Panel](https://github.com/mmattner/vPinBackupManagerApp/wiki/Selected-Game-Custom-Filters-Panel) as these filters are applied to every game for the specific emulator, or in the case of user added **Pinup Popper** filters, they would be applied to every game in the system.

<img src="https://github.com/mmattner/vPinBackupManager/blob/master/Help/img/emulatorAndFilterSettingsSummary.jpg" width="543" alt="Emulator and Filter Settings Window Summary"/>

There are two main functions of the Emulator and Filter Settings window, they are:
* Viewing all emulators enabled in Pinup Popper Setup, and for non-standard emulators, specifying any built-in emulator templates to apply.
* For each identified emulator, allowing users to view all filters that will be applied and allow them to add additional custom filters to address cases where game content is not correctly being located by built-infilters.

# <img src="https://github.com/mmattner/vPinBackupManager/blob/master/Help/img/logo.png" width="20" /> The Emulator Settings Panel

# <img src="https://github.com/mmattner/vPinBackupManager/blob/master/Help/img/logo.png" width="20" /> The Emulator and Pinup Filters Panel

# <img src="https://github.com/mmattner/vPinBackupManager/blob/master/Help/img/logo.png" width="20" /> The Create/Update Filter Window
The **Create/Update Filter** window is used to either create new, or update existing emulator or Pinup filters. This window is launched from the **Emulator and Filter Settings** window when the user elects to use the **Create Emulator Filter**, **Create Pinup Filter** or **Update Selected Filter buttons**.

The title of the window is updated to reflect the command that launched the window. In the example below, the window was launched as a result of the user pressing the **Create Emulator Filter** button while viewing the Future Pinball emulator.

Fields within the window will be highlighted to mark changes that have been made or invalid field values.
<img src="https://github.com/mmattner/vPinBackupManager/blob/master/Help/img/createUpdateFilter.jpg" width="586" alt="Create/Update Filter"/>

## CSV Filters
CSV filters are designed to operate on CSV files looking for a line within the CSV file matching a given key in supplied column. Ff found the entire line matching the supplied key and column will be extracted when backing up files.

The example below shows a filter designed to extract a line of CSV text from a CSV file identified in the **Filter Path** text field. The filter will look for a line in the CSV file with the games **[GAMECODE]** value in the first column (column 0).

<img src="https://github.com/mmattner/vPinBackupManager/blob/master/Help/img/creatingCSVFilter.gif" width="586" alt="Create CSVFilter"/>

## XML Filters
XML filters are designed to operate on XML files looking for a node within the top level of the XML file matching a given key, if found the entire block corresponding to the top level key will be extracted when backing up files.

The example below shows a filter designed to extract a node from the XML file identified in the **Filter Path** text field. The filter will look for a node within the top level of the XML file which matches a games **[GAMECODE]** value.

<img src="https://github.com/mmattner/vPinBackupManager/blob/master/Help/img/creatingXMLFilter.gif" width="586" alt="Create XML Filter"/>

## Applying/Cancelling Changes to a Filter
Three buttons are available at the bottom of the Create/Update Filter window, that provide the ability to save or forget changes, they are:
* **Revert** - Any changes made since the form was opened are reversed.
* **Save** - Current values are saved and the window is closed - this button is only available if the window contains valid values.
* **Close** - The window is closed with no changes made.
Note that any filter changes applied on this window are only saved back to the parent Emulator and Filter Settings window, changes need to be saved on this page as well for them to be saved and used by the application.

# <img src="https://github.com/mmattner/vPinBackupManager/blob/master/Help/img/logo.png" width="20" /> Applying/Cancelling Emulator and Filter Settings
Two buttons are available at the bottom of the **Emulator and Filter Settings** window, that provide the ability to save or forget changes, they are:
* **Save** - Current values are saved and the window is closed - this button is only available if the window contains valid values.
* **Close** - The window is closed with no changes made.
