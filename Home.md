# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> What is Virtual Pinball Backup Manager

Virtual Pinball Backup Manager (**VPBM**) is designed to manage backups of individual Virtual Pinball games within a Pinup System/Baller Installer installation.

**VPBM**currently supports Visual Pinball (VPX) and Future Pinball emulators.
**VPBM** supports backup and restore of a wide range of game related content, including:
* Pinup System specific
  * Pinup database settings
  * Pinup media files
  * Pup Packs
VPX specific
  * B2S (backglass) files
  * B2S settings
  * POV (point-of-view) files
  * Flex DMD/Ultra DMD files and folders
  * VPReg.stg entries
  * Custom user text files
  * VPinMAME ROMs
  * VpinMAME VPMAlias.txt entries
  * VPinMAME altcolor and altsound
  * VPinMAME NVRAM (including offset handling)
  * All stored game specific registry settings found in 'Computer\HKEY_CURRENT_USER\SOFTWARE\Freeware\Visual PinMame'
* Future Pinball specific
  * Game libraries - (via custom filters)

**NOTE: Additional filter rules can be setup by users to include additional content not met by the default rules**

<img src="https://github.com/mmattner/vPinBackupManager/blob/master/Help/img/vpbmFullScreen.jpg" width="840" alt="VPBM"/>


The contents of a games backup can easily be viewed within the application using the tree view, while an integrated **Quick View** bar provides users a quick visual indication of the presence of critical files.

Pinup database game details are displayed, as is Pinup media, in a manner consistent with how media is displayed within Pinup Menu Setup.

**VPBM** is not designed to replace [Pinup System](https://www.nailbuster.com/wikipinup/doku.php?id=start), in fact it depends on it to function - rather it tries to add features that make managing game files and settings easier by providing an individual game backup and support for comparing this backup to the installed game.

**VPBM** has been designed to quickly highlight to users when a games backup has fallen out of synch with the currently installed version of the game, allowing users to use the functions provides to address the inconsistencies.

**VPBM** backup files are encrypted and locked to the machine that they were created on, however a mechanism is provided to export games to a known external system. For infromation on this feature, refer to the **Export Path** and **Export Host Identifier** settings described in [Application Settings](https://github.com/mmattner/vPinBackupManagerApp/wiki/Home/applicationSettings.html). This process does not allow games to be exported and shared universally.

Integrated help is provided, with the various menus and application panels making up the application each having their own help buttons. Quick links to this help is provided below.

## Help Quick Links
* [Application Settings](https://github.com/mmattner/vPinBackupManagerWiki/wiki/Application-Settings)
* [File Menu](https://github.com/mmattner/vPinBackupManagerWiki/wiki/File-Menu)
* [Import / Restore Menu](https://github.com/mmattner/vPinBackupManagerWiki/wiki/Import-Restore-Menu)
* [Help Menu](https://github.com/mmattner/vPinBackupManagerWiki/wiki/Help-Menu)
* [Installed Games Panel](https://github.com/mmattner/vPinBackupManagerApp/wiki/Installed-Games-Panel)
* [Selected Game Display Control Panel](https://github.com/mmattner/vPinBackupManagerApp/wiki/Selected-Game-Display-Control)
* [Selected Game Content Panel](https://github.com/mmattner/vPinBackupManagerApp/wiki/Selected-Game-Content)
* [Selected Game Details Panel](https://github.com/mmattner/vPinBackupManagerApp/wiki/Selected-Game-Details)
* [Selected Game Pinup Media Panel](https://github.com/mmattner/vPinBackupManagerApp/wiki/Selected-Game-Pinup-Media)
* [Filter Variables Panel](https://github.com/mmattner/vPinBackupManagerApp/wiki/Filter-Variables-Panel)
* [Custom File Filters Panel](https://github.com/mmattner/vPinBackupManagerApp/wiki/Custom-File-Filters-Panel)
* [Restore Game Backups Form](https://github.com/mmattner/vPinBackupManagerApp/wiki/Restore-Game-Backups-Form)
* [Import New Games Form](https://github.com/mmattner/vPinBackupManagerApp/wiki/Import-New-Games-Form)

# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Command Line Mode
VPBM provides built in command line support of all major functions. This allows VPBM to be used by tools such as [VPin Studio](https://github.com/syd711/vpin-studio/wiki).

Integrated command line help is available and can be viewed by opening a Command Prompt, navigating to the VPBM folder and running the command: "vPinBackupManager --help".

# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Download & Installation
Download the latest stable release of **VPBM** from the [releases section](https://github.com/mmattner/vPinBackupManagerApp/releases/latest) of the  **VPBM** Github repo.
The self installing MSI is used for a clean installation.

Once installed a self updater will check for available updates upon startup and allow the user to trigger an update (see Updates section below).
# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Installing Updates
**VPBM** contains built in update functionality. At startup, if connected to the internet, **VPBM** searches for any available updates. If an update is found, **VPBM** displays an indication of the update in the status bar.

<img src="https://github.com/mmattner/vPinBackupManager/blob/master/Help/img/applicationUpdate.jpg" width="361.5" alt="update"/>

Clicking on the red text in the status bar will trigger a dialog confirming you wish to proceed with the update and provide two methods of performing the update - automatic and manual.
* An automatic update requires a single button click, but could present issues if Antivirus or Windows Defender block the update zip being downloaded from https://github.com/mmattner/vPinBackupManagerApp/releases/latest.
* A manual update provides the user a set of steps to manually download the update pack and manually check it before performing the update with a supplied install script. To assist with this process the link to https://github.com/mmattner/vPinBackupManagerApp/releases/latest is copied into the clipboard for the user to paste into their browser of choice.

<img src="https://github.com/mmattner/vPinBackupManager/blob/master/Help/img/applicationUpdateConfirmation.jpg" width="364" alt="update confirmation"/>

Clicking Yes launches the auto updater. As per the description the updater will take several minutes to complete (depending on internet speed). During this time **VPBM **will download the appropriate update zip (as found [here](https://github.com/mmattner/vPinBackupManagerApp/releases/latest)) before shutting down, unzipping the update and restarting.
If the user clicks No, they are prevented a dialog containing the steps to perform a manual download (shown below). At this point they can either click OK and ignore the steps, or they can work through the steps to update the application version.

<img src="https://github.com/mmattner/vPinBackupManager/blob/master/Help/img/manualApplicationUpdateSteps.jpg" width="547" alt="update manual steps"/>

# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Bug Tracking & Feature Requests
Users can report bugs or make feature requests on Github using the following [link](https://github.com/mmattner/vPinBackupManagerApp/issues/new).
# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Integrations
## VPin Studio
<img align="left" src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/d1742dff-cf4c-4d7f-a4ea-748437680d15" title="VPin Studio">

**VPBM** is being used by VPin Studio to provide backup and restore functionality.


VPin Studio documentation can be found [here](https://github.com/syd711/vpin-studio/wiki).

VPin Studio can be downloaded [here](https://github.com/mmattner/vPinBackupManagerApp/releases).
