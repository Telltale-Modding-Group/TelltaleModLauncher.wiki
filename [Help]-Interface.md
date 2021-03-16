# Interface 
As of the alpha releases, there are likely bugs to be found. If you come across an issue please go [here](https://github.com/Telltale-Modding-Group/TelltaleModLauncher/wiki/%5BHelp%5D---Reporting-an-Issue-or-Bug) and read the instructions on how to post us an issue to help us out.

The Game Versions currently supported by the launcher are
- The Walking Dead Telltale Definitive Series
- Other

**The Creator Dependencies are not required to use the application and don't have to be set.**

## Launcher Menu

This is the main menu for launching the currently selected game version. You can also swap the currently selected game version for another using the dropdown. In addition to that, it also notes how many mods you currently have installed.

If your game is not setup properly, these options will be greyed out and will require you to setup the game properly (this should have been configured in the Setup Wizard upon starting the application. However, you can also configure these options in the settings tab.)

## Mod Manager Menu

This is the main menu for managing the mods for your selected game version.

The top caption in the window indicates what version you currently have selected.

The Mod List is the largest part of the Mod Manager menu, here you can view and manage your mods. You can also right-click on a mod to view/remove.

Below the Mod List contains functions for the Mod Manager from left to right.
- **Plus Icon** is for adding mods (mod files are .zip files)
- **Minus Icon** is for removing a mod (a mod must be selected in order for you to remove one)
- **Eye Icon** is for viewing the contents/properties of the mod.
- **Trash Icon** is for purging/removing all of the mods that are currently found in the directory. Clicking this will warn you if you wish to perform the action.

Double-clicking (or right-clicking) on a selected mod will bring up a "View Mod" window which reveals the contents and properties of the mod. In the View Mod window, you can also read .txt files by double-clicking (or right-clicking).

## Create Menu

**DISCLAIMER - IN THE NEXT RELEASE V0.7.0 THIS TAB WILL BE REMOVED AS IT'S NO LONGER NECESSARY. CREATION FUNCTIONALITY IS MOVING TO THE [TELLTALE SCRIPT EDITOR](https://github.com/Telltale-Modding-Group/Telltale-Script-Editor)**

This menu is a hub to launch the mod creator tools. **These creator tools have not been implemented yet.**
- **Script Mod** opens the editor for creating scripting mods.
- **Audio Mod** opens the editor for creating sound mods.
- **Texture Mod** opens the editor for creating texture mods.
- **View Archive** opens the editor for viewing TTARCH2 archive contents.

## Settings Menu

This menu contains the settings for the application

### Application Settings

This section contains settings for the application itself

- **Default Game Version** specifies the default game that you want the launcher to select and boot with the next time you open the application.
- **Light Theme** changes the default UI theme in the application to a lighter theme

### Game Settings

This section contains settings for your current game version that has been selected through the Launcher menu.

- **Current Game:** notes the game version you currently have selected through the Launcher menu.
- **Game Directory Executable** is the location of the game executable (.exe) for your game version.
- **Game Mods Directory** is the location of your mods folder for your game version. This is where the mod manager manages looks and manages your mods for your selected game version.
- **ttarchexe Game Enum** is the value used for the 'ttarchext' application for extracting and rebuilding game archives.

### Creator Dependencies

This section contains settings for the mod creator tools.
These are not required for the application to function (the creator tools have not been implemented yet)

- **ttarchxe Executable Path** contains the location for the ttarchext application.
- **Lua Compiler Executable  Path** contains the location for the lua compiler application.
- **Lua Decompiler Executable Path** contains the location for the lua decompiler application.