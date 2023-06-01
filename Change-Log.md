
Note this change log takes effect from version 1.3 when VPBM became publicly available.
# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Version 1.13
* Added support for backup/restore of B2STableSettings.xml entries.
* Fixed bug identifying if VPX tables have 'user text' or VPReg.stg content.
# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Version 1.12
* Fixed bug preventing command line export using supplied export host ID.
# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Version 1.11
* Fixed bug restoring games with "'" in the gamename or gamefilename.
* Reworked Import (both from file explorer and from drag and drop into game list) to provide progress in status bar as files are processed.
* Reworked Restore Deleted game to provide progress in status bar.
# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Version 1.10
* Modified TreeView to prevent attempts to open VPReg.stg and NVRAM files.
* Modified TreeView to only show game specific content from VPMAlias.txt files.
* Modified File Filter Panel to allow VPReg settings to be shown.
* Fixed NVRAM deletes to also delete bookmark files when deleting a NVRAM with offset.
* Modified location of temporary file extracts from backup to avoid overwriting manifest generated content.
* Updated Filter Variables Panel to only show errors for missing variables if they are expected.
* Refined import rules to ensure imports are prohibited if game with matching details is already installed.
# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Version 1.9
* Split Filter Variable display and modification into its own Filter Variables panel.
* Removed duplicate filter variable code.
* Added filter variable tool tips.
* Updated Help pages.
# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Version 1.8
* Provided command line options to support updating.
* Added additional command line options.
# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Version 1.7
* Added built in updater.
* Added multiple command line options.
# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Version 1.6
* Added initial command line mode
* Added ability to manuially set various game code values
* Added support for other game codes
# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Version 1.5
Fixes to address :
* Better validation of date/time fields (DateAdded, DateUpdated, and DateFileUpdated) and backup/restore these values
* Allow VPBM to launch without Pinup Popper database located and let use fix issue using Settings form
* Reordered change log entries
# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Version 1.4
Fixes identified from public release:
* Corrected filter searching for Pup Packs to search in PUPVideos rather than PUPVideo
* Added additional error checking of config file (vPinBackupManager.json) and report to user via message popups
* Support for backup/restore/export of games with trailing spaces
* Sanitise stack traces to limit paths to applicable blocks
* Added change log (this file)
# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Version 1.3
Initial public release, including backup encryption tied to target hos* t