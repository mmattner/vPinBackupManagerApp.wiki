
![image](https://github.com/mmattner/vPinBackupManagerApp/assets/483200/5b1dc281-ede1-4e5d-83b8-11f267454b7f)

# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Refresh Menu Option
The **Refresh** menu option performs a full refresh of all data stored within the **VPBM** effectively providing the same effect as re-starting the application.

The **Refresh** menu option will not generally be required to be called but is of use if underlying game files or database settings may have been changed external to **VPBM** while the application is running. An example of this would be the case where Pinup was used to import new games and media without having restarted **VPBM**.

The refresh includes the following items:
* _**Pinup Database**_ <br/>
The underlying Pinup Database is re-queried to get a list of all installed games and enabled emulators. Additionally the database is queried for any configured custom file filters defined for installed games, used to add additional (non-standard) files to the files associated with a game.
* _**Installed Game Files**_ <br/>
The file system is scanned for all game files matching configured file filters. File filters will identify game files in both the games emulator directory and the associated media and Pup Packs folders within the Pinup folder structure.
* _**Installed Game Registry Settings**_ <br/>
For emulators that use the registry to store information - for instance VPX, checks are done of registry settings for the specified game. These settings are extracted and stored, allowing them to be restored as part of the game restoration process.
* _**Game Backups**_ <br/>
The **VPBM** backup folder structures are scanned for game backups. Backups will either match to installed games, and hence show up in the main game list, or not match live games, in which case the **Import** menu contains a **Restore From Backup** option allowing the game to be re-installed should the user wish to.

# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Settings Menu Option
The **Settings** menu option launches a dialog allowing users to adjust common **VPBM** settings. Refer to the **Settings Menu** section within [Application Settings](https://github.com/mmattner/vPinBackupManagerApp/wiki/Application-Settings). Updating settings results in the application restarting to allow setting updates to be reflected.

# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Exit Menu Option
The **Exit** menu option is used to terminate the application. Users can alternatively close the application with the **X** button in the top right corner.