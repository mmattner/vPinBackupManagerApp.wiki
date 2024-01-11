# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> What is Virtual Pinball Backup Manager

**VPBM** currently supports Visual Pinball (VPX) and Future Pinball emulators.

**VPBM** supports backup and restore of a wide range of game related content, including:
* Game files
* Game specific Pup Packs
* Game specific Pinup media files
* Game specific Pinup database settings
* VPX Specific
    * B2S (backglass) files
    * Game specific B2S settings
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
* **NOTE: Additional filter rules can be setup by users to include additional content not met by the default rules**

The contents of a games backup can easily be viewed within the application using the tree view, while an integrated Quick View bar provides users a quick visual indication of the presence of critical files.

Pinup database game details are displayed, as is Pinup media, in a manner consistent with how media is displayed within Pinup Menu Setup.

**VPBM** is not designed to replace [Pinup System](https://www.nailbuster.com/wikipinup/doku.php?id=start), in fact it depends on it to function - rather it tries to add features that make managing game files and settings easier by providing an individual game backup and support for comparing this backup to the installed game.

**VPBM** has been designed to quickly highlight to users when a games backup has fallen out of synch with the currently installed version of the game, allowing users to use the functions provides to address the inconsistencies.

**VPBM** backup files are encrypted and locked to the machine that they were created on, however a mechanism is provided to export games to a known external system. For infromation on this feature, refer to the Export Path and Export Host Identifier settings described at [Application Settings](https://github.com/mmattner/vPinBackupManagerApp/wiki/Home/applicationSettings.html). This process does not allow games to be exported and shared universally.

Integrated help is provided, with the various menus and application panels making up the application each having their own help buttons. Quick links to this help is provided below.
