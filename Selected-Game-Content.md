# Overview
The Selected Game Content panel provides a read only view of game files and related content that make up a game and its settings. This content includes:

1. All emulator defined game files, as dictated by configured gamer filters. Examples includes game/table files, as well as B2S and POV files, VPinMAME ROM, and alt colour/sound files or BAM game config files.
2. Any Pup Pack content for the game from within the Pinup System PupVideo directory.
3. Any Pinup Popper frontend game media files found in the Pinup System POPMedia directory structure.
4. For emulators that make use of registry settings to store game information, a set of registry values used by the game.

As mentioned above, this information is read only and allows users to see what values have been found (when viewing current game content) or what values have been stored in the backup file (when viewing backup game content).

The source of information viewed in this panel is determined by the selections made in the [Selected Game Display Control](https://github.com/mmattner/vPinBackupManagerApp/wiki/selectedGameDisplayControl.html) panel.

1. If Disk is selected, the displayed content is taken from the currently active Pinup Popper database.
2. If Backup is selected, the displayed content is taken from the currently games backup file.

There are two components that make up this panel, these are listed here and described in further detail below.
# Quick View Status Strip
# Tree View
