
![image](https://github.com/mmattner/vPinBackupManagerApp/assets/483200/71052695-8e74-4191-a0be-37b5a5f2f4ce)

# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Settings Overview
Settings are used to control finer details of how **VPBM** will operate. There are multiple ways of modifying settings targeting different experience levels.<br/>
Most users will be able to do everything that they requireusing the **File->Settings menu** which provides an integrated GUI to set the majority of application settings. This option is also the only way to add an Export Host Identifier to allow backups to be encoded for export to an alternate host. (_All backups are encoded to be only readable on the machine they were created on - but it is possibly to export these backups to be readable on another machine, using this setting._)<br/>
More experienced users have the ability to edit the configuration file directly using a text editor, while more advanced users are able to configure additional advanced filters to control the file matches assigned to each game. 
# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Settings Menu
The **Settings** menu option found in the **File** menu provides a easy to use method for changing basic application settings. As can be seen in the screenshot, the Settings form provides integrated tips and information about the settings that are available for update, these will be discussed in more details below.
The **Reset** button can be used to revert available settings back to the default values.
The **Save** button can be used to save settings changes that have been made. Performing a save will restart the system so that the settings changes can take effect. The **Save** button is only enabled when there are valid changes to save. Values which have changed are shaded with a yellow background to highlight the proposed changes to the user.

The following values can be set:
* _**Visual Pinball Base Path**_<br/>
This value is stored in the settings file as **VpinballBasePath** and represents the base of the Pinup Popper "Baller Installer" installation. Baller Installer installs all emulators plus the Pinup System software in a common base directory, which by default is **C:\\vPinball**. This value should only need to change if the Baller Installer installation path was altered.
* _**Pinup Popper Install Path**_<br/>
This value is stored in the settings file as **Pinup/PinupDir** and represents the installed location of Pinup Popper. In a normal Baller Installer install, this sits inside **Visual Pinball Base Path**. This value can be relative to **Visual Pinball Base Path** (if it resides inside) or stored as an absolute path. The value will be saved as a relative value if it is inside **Visual Pinball Base Path**.
* _**Backup Path**_<br/>
This value is stored in the settings file as **BackupPath** and represents the path that backups will be stored in. By default it is set to sit inside the **VpinballBasePath**, however in normally operation this is unlikely as backups will generally be stored on a separate disk, or even network drive. Example values for this include: **D:\\backups** and **\\mynetworkserver\\C$\\pinballBackups**, where the first example uses a backup folder on the D drive, and the second option connects to a network drive.
* _**Export Path**_<br/>
This optional value is stored in the settings file as **ExportPath**. Only use this field if **VPBM** is being used to generate backups for a second 'target' machine. When this is the case a directory structure is setup to mimic the BackupPath structure, however all backups stored here are encoded for the target machine. Example values for this include: **D:\\exports** and **\\mynetworkserver\\C$\\pinballExports**, where the first example uses an export folder on the D drive, and the second option connects to a network drive.
The **ExportPath** is only of use if an explicit Export Host Identifier value has been set.
* **Export Host Identifier**<br/>
This optional value is not stored in the settings file. Only use this field if **VPBM** is being used to generate backups for a second 'target' machine. The value used to populate this field is a code representing the host machine for which exported backups will be generated. To obtain the code to use to support exporting of backups to a given host, a copy of **VPBM** must be installed on the intended target host (which is required to process backups regardless). Open the VPBM instance on the other host and open the corresponding **Settings** dialog (this dialog). Once on the **Settings** dialog, select and copy the (green) **This Host Identifier** text value and copy this text to this machine (via email, USB, or similar means). The value obtained can then be pasted into the **Export Host Identifier** text field to specify this host as the target of export files.
The **Export Host Identifier** will be shown shaded red if the current value is determined to be invalid. To test how this setting works, copy the local host identifier into the export host identifier and confirm that the created file can be opened on this machine.<br/>
**WARNING: Updating the Export Host Identifier value will result in all existing export files being deleted as they will not be valid with a new Export Host Identifier.**<br/>
* _**This Host Identifier**_<br/>
This value provides a read only view of the current machines host identifier which can be copied into another **VPBM** instances **Export Host Identifier** field. All games backed up by **VPBM** on this machine will use this host identifier to lock the backup files. Any backups imported to this machine from other machines must be encoded with this identifier to allow them to be extracted.
* _**Logging Level**_<br/>
Provides the ability to alter the level of log detail produced. There are 6 levels available, in order from most granular to least, they are: Verbose, Debug, Information, Warning, Error, Fatal. The default level of Information is generally a suitable level to use, Verbose, or Debug would generally only be used by developers, while setting logging to Warning, Error, Fatal will reduce logging to only log in cases where abnormal events have occurred.
* _**Log Rotation Size (Mb)**_<br/>
All log files are rotated daily. This value allows users to rotate logs based on the size of the log, such that when logs reach the specified size, the active log file is stored and a new log file initiated. A value of 0 indicates that no size based rotation will take place. Any other value indicates the size (in Mb) at which the log will be rotated. A maximum value of 200 is allowed.

# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Editing Settings File Manually
<img align="right" src="https://github.com/mmattner/vPinBackupManagerWiki/assets/483200/90431346-db8a-4495-9ccb-615da37054a3">
The process for manually editing settings is simple, open the file vPinBackupManager.json located in the VPBM installation directory using your preferred text editor and edit the appropriate files discussed above.<br/> 
**WARNING: The Name values within the Emulators and Pinup blocks must not be altered as this is designed to match values stored within Pinup System.** <br/>
The basic content of a VPBM settings file is:

* _**VpinballBasePath**_ <br/>
This value corresponds to the value _**Visual Pinball Base Path**_ described in [VPinball Paths](https://github.com/mmattner/vPinBackupManagerApp/wiki/Application-Settings#vpinball-paths)
* _**BackupPath**_<br/>
This value corresponds to the value **Backup Path** described in [VPBM Backup Management](https://github.com/mmattner/vPinBackupManagerApp/wiki/Application-Settings#vpbm-backup-management)
* _**ExportPath**_<br/>
This value corresponds to the value **Export Path** described in [VPBM Export Management](https://github.com/mmattner/vPinBackupManagerApp/wiki/Application-Settings#vpbm-export-management)
* _**Emulators**_<br/>
The emulators block contains a list of all supported emulators, identified by the name of the emulator - as it is stored within the **Emulator Setup** page of the **Pinup Popper Setup** application shown [here](https://www.nailbuster.com/wikipinup/doku.php?id=getting_started).
While each emulator block only contains the emulator name empty by default, the blocks are designed to allow additional advanced settings to be added as needed. Refer to [Advanced Settings](https://github.com/mmattner/vPinBackupManagerApp/wiki/Application-Settings#-advanced-settings) below for additional settings that can be added here.
* _**Pinup**_<br/>
The Pinup block, is provided to explicitly define the location of the Pinup System application. Like each emulator block, the Pinup block is designed o allow additional advanced settings to be added as needed. Refer to [Advanced Settings](https://github.com/mmattner/vPinBackupManagerApp/wiki/Application-Settings#-advanced-settings) below for additional settings that can be added here.
The **PinupDir** value may be absolute or relative (the default), when set to relative, the path is relative to the value of **VpinballBasePath**.
* _**LogLevel**_<br/>
Provides the ability to alter the level of log detail produced. There are 6 levels available, in order from most granular to least, they are: Verbose, Debug, Information, Warning, Error, Fatal. The default level of Information is generally a suitable level to use, Verbose, or Debug would generally only be used by developers, while setting logging to Warning, Error, Fatal will reduce logging to only log in cases where abnormal events have occurred.

# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Advanced Settings
Advanced settings are only intended to be updated by users with an advanced knowledge of VPBM configuration, and allow a mechanism to add new global filtering rules for emulators.
By default, each emulator configuration in the Emulators configuration block contains only a Name value, providing a way for VPBM to identify the pinball emulators that it supports, similarly the Pinup configuration block contains only a PinupDir value indicating the location of the base Pinup System directory.
Advanced users can add configuration elements to these configuration blocks to alter the way the VPBM manages the backup/restore process. The core function performed by VPBM is to search for all files associated with an individual game and package these files up into a standalone game backup, this process is driven by a set of filters defined for each emulator type and pinup system which are used to identify files that match individual games.
The following built-in filters exist by default for VPBM.
### **Visual Pinball X**
* **Path**=_Tables, **Filters**=[GAMENAME].vpx
* **Path**=_Tables, **Filters**=[GAMENAME].directb2s
* **Path**=_Tables, **Filters**=[GAMENAME].pov
* **Path**=_Tables, **Filters**=[GAMECODE].UltraDMD
* **Path**=_Tables\B2STableSettings.xml, **Filters**=[GAMECODE], **Type**=XML Lookup
* **Path**=_VPinMAME\VPMAlias.txt, **Filters**=/0/[GAMECODE], **Type**=CSV Lookup
* **Path**=_VPinMAME\altcolor, **Filters**=[GAMECODE]
* **Path**=_VPinMAME\altsound, **Filters**=[GAMECODE]
* **Path**=_VPinMAME\nvram, **Filters**=[GAMECODE].nvram, [GAMECODE].nv
* **Path**=_VPinMAME\roms, **Filters**=@[GAMECODE].zip
* **Path**=_User\VPReg.stg, **Filters**=[GAMEVRREGCODE] **Type**=VPREG Lookup
* **Path**=User, **Filters**=[USERTXT]

### **Future Pinball**
* **Path**=Tables, **Filters**=[GAMENAME].fpt
* **Path**=BAM\cfg, **Filters**=[GAMENAME].cfg

### **Pinup System**
* **Path**=PUPVideo, **Filters**=[GAMECODE]
* **Path**=POPMedia\[POPPERMEDIADIR]\Audio, **Filters**=[GAMENAME].*
* **Path**=POPMedia\[POPPERMEDIADIR]\AudioLaunch, **Filters**=[GAMENAME].*
* **Path**=POPMedia\[POPPERMEDIADIR]\Backglass, **Filters**=[GAMENAME].*
* **Path**=POPMedia\[POPPERMEDIADIR]\DMD, **Filters**=[GAMENAME].*
* **Path**=POPMedia\[POPPERMEDIADIR]\GameHelp, **Filters**=[GAMENAME].*
* **Path**=POPMedia\[POPPERMEDIADIR]\GameInfo, **Filters**=[GAMENAME].*
* **Path**=POPMedia\[POPPERMEDIADIR]\Loading, **Filters**=[GAMENAME].*, [GAMENAME]01(SCREEN0).*, [GAMENAME]01(SCREEN1).*, "[GAMENAME]01(SCREEN2).*, [GAMENAME]01(SCREEN3).*, [GAMENAME]01(SCREEN5).*
* **Path**=POPMedia\[POPPERMEDIADIR]\Menu, **Filters**=[GAMENAME].*
* **Path**=POPMedia\[POPPERMEDIADIR]\Other2, **Filters**=[GAMENAME].*
* **Path**=POPMedia\[POPPERMEDIADIR]\Playfield, **Filters**=[GAMENAME].*
* **Path**=POPMedia\[POPPERMEDIADIR]\Topper, **Filters**=[GAMENAME].*
* **Path**=POPMedia\[POPPERMEDIADIR]\Wheel, **Filters**=[GAMENAME].*
