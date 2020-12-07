# Installing a Mod

This is a tutorial on how to install a mod using the launcher. ***SPOILERS: It's really simple.*** 

For this tutorial, I will be using the [Graphic Black Disabler for S4](https://github.com/changemymindpls/TTDS-GraphicBlackDisabler) as an example.

## Step 1: Downloading a Mod

**Once again, I am using the [Graphic Black Disabler for S4](https://github.com/changemymindpls/TTDS-GraphicBlackDisabler) as an example.** 

Typically where you get a mod for the given game can vary vastly. Generally, the mods that me (changemymindpls) and droyti put out are on GitHub since we like to share our source code on how we accomplish projects. 

In the case of this mod "[Graphic Black Disabler for S4](https://github.com/changemymindpls/TTDS-GraphicBlackDisabler)" which is on GitHub, you would download only the first zip file uploaded to the repository (not the source code).

![Screenshot 1](https://github.com/Telltale-Modding-Group/TelltaleModLauncher/blob/main/screenshots/mod-install-tut/1-download.png)

At the time of writing (V0.6.0 for the mod launcher), if you wish to double check, mod zip files should look like the following.

![Screenshot 2](https://github.com/Telltale-Modding-Group/TelltaleModLauncher/blob/main/screenshots/mod-install-tut/1_1archive.png)

The folder of the mod and inside the folder should be contents like shown here.

![Screenshot 3](https://github.com/Telltale-Modding-Group/TelltaleModLauncher/blob/main/screenshots/mod-install-tut/1_2archive.png)

Mod files should contain the following...
- **.json** - information about the mod. This is **CRITICAL** for the mod launcher as it also details the files associated with the mod and uses that to keep track of files and know what to remove when removing a mod.
- **.lua** - lua resource description scripts that describe where the mod archives will be placed and loaded in when playing the game
- **.ttarch** - the main archive files themselves containing the necessary data or scripts associated with the mod.

On occasion, some mods could contain extra files necessary for the mod. Generally, however, they should all be found in the contents of the mod zip file here and the launcher will handle everything.

## Step 2: Installing the Mod

NOTE: For this step I will assume that the mod launcher is set up and ready to go for the given game that you wish to mod. In this example, we are using **The Walking Dead Telltale Definitive Series** as the game we wish to mod.

Simply open the launcher and click the '+' icon to add a mod to the game as shown below.

![Screenshot 3](https://github.com/Telltale-Modding-Group/TelltaleModLauncher/blob/main/screenshots/mod-install-tut/2-open.png)

Once you've clicked the plus icon it will ask you to locate the zip file of the mod you wish to add. Once again in this example, we want to install the [Graphic Black Disabler for S4](https://github.com/changemymindpls/TTDS-GraphicBlackDisabler) for the Definitive Series, so locate the zip file to add it.

![Screenshot 4](https://github.com/Telltale-Modding-Group/TelltaleModLauncher/blob/main/screenshots/mod-install-tut/3-locateandadd.png)

Once it has been added, the mod should show up on the list view as seen below (It may take a second depending on how large the mod is)

![Screenshot 5](https://github.com/Telltale-Modding-Group/TelltaleModLauncher/blob/main/screenshots/mod-install-tut/4-done.png)

## Finished!

Just like that, we've installed the [Graphic Black Disabler for S4](https://github.com/changemymindpls/TTDS-GraphicBlackDisabler) for the Definitive Series! 

It's very simple and this process applies to any other mods that are [supported](https://github.com/Telltale-Modding-Group/TelltaleModLauncher/wiki/Supported-Mods) by the Mod Launcher. 

If you wish to remove the mod you simply select the mod in the list view and click the '-' icon to remove the mod.