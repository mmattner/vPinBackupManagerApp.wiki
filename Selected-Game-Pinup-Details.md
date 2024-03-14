# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Overview
The **Selected Game Details** panel provides a read only view of the currently selected games details. This information mirrors the information found within the Pinup Popper Games Manager, but is a read only copy of this information.

Users wishing to modify game data seen in this panel should do this through Pinup Popper as the scope of **VPBM** is limited to the management of game backups rather than editing game data.

The source of information viewed in this panel is determined by the selections made in the [Selected Game Display Control](https://github.com/mmattner/vPinBackupManagerApp/wiki/Selected-Game-Display-Control) panel.

1. If **Disk** is selected, the displayed content is taken from the currently active Pinup Popper database.
2. If **Backup** is selected, the displayed content is taken from the currently games backup file.

![image](https://github.com/mmattner/vPinBackupManagerApp/assets/483200/453556b4-181a-417e-b123-64d7f61a9380)

# <img src="https://github.com/mmattner/vPinBackupManagerApp/assets/483200/a160ecf5-40f2-435f-984f-3d713716f3cf" width="20" /> Backup and Restore of Pinup Details
When Pinup details are found to contain differences between the system and the backup, it is possible to perform a backup or restore of just the Pinup details - saving the need to perform another full game backup or restore.

When differences have been detected, the **Selected Game Pinup Details** panel border is highlighted in an error colour. The examples below show the case where the **Game Theme** and **ROM** values are out of synch.

Depending on whether the current or backup filter variables are being displayed, a **Backup Values** or **Restore Values** button is provided in the top right corner of the panel to allow the selected games Pinup details to be backed up or restored - as seen in the images below.

Pressing **Backup Values** or **Restore Values** button will backup or restore the selected games Pinup details.
![image](https://github.com/mmattner/vPinBackupManagerApp/assets/483200/eecc060e-a6a0-48ca-97ce-18fa81bf0380)
![image](https://github.com/mmattner/vPinBackupManagerApp/assets/483200/ed564bc8-71f7-49ca-839a-392b37a87c21)
