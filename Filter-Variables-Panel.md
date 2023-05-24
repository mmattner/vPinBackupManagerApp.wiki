# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Overview
**File Filters** make use of common game values representing items such as the games filename, or the game name itself (often its **ROM** name in VPX), or associated text files. To save the user having to manual enter these values, a series of variables are provided that can be included in either the **Path** or **File Filter** values on the [Custom File Filters](https://github.com/mmattner/vPinBackupManagerApp/wiki/Custom-File-Filters-Panel) panel.

Because these variables are extracted from game scripts, and game scripts are completely freeform, at times it is not possible to automatically extract values. The **Filter Variables Panel** addresses this issue by providing a facility to allow some filter variables to be manually overridden.

This panel serves two purposes - to display the current extracted values of various variables and provide context to users modifying custom file filters, and to allow users to override specific variables when appropriate.

When modifying custom file filters, double clicking on a variable label (such as **[GAMENAME]**) will copy the text and allow it to be pasted into filter text fields.

![image](https://github.com/mmattner/vPinBackupManagerApp/assets/483200/2143ce18-0201-475b-b2b0-c9596d3d6f38)

# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Filter Variable Summary
Not all filter variables can be edited by the user (for instance **[GAMENAME]**). Additionally, some variables are only valid for specific emulators. Only filter variables valid for the currently selected games emulator are displayed.

Not all games contain all filter variables. When no evidence can be found in game scripts of a variable being required, it is greyed out in the **File Variables Panel**. An example of this is **[VPREGCODE]** in the provided image. Even when a variable is greyed out, should the user detect that it is required, an override can still be applied by ticking the associated checkbox.

A summary of available filter variables is provided below:


# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Overriding Filter Variables
Functionality is provided to allow users to modify the value used for several variables. This would usually be done to correct parsing errors or populate values that couldnt be extracted.

Variables that can be overidden have a checkbox available to mark them as being overidden. When initially enabling an override, the value used for the override matches the current extracted value. USers are then able to modify the value in the text field.

Color coding is used to highlight missing expected values (red) and values that need to be commited (yellow) by pressing the **Update** button.

Color coding is used to highlight missing expected values (red) and values that need to be commited (yellow) by pressing the **Update** button.

In the provided screenshot, the value for **[GAMECODE]** is being overidden but the value is yet to be committed.