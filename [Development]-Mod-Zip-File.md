# Mod Zip File Details

This page details what kind of structure the Mod Launcher uses and recognizes for mod zip files. This same structure is also generated and used by the Telltale Script Editor automatically. However, if you are developing a mod file for an unsupported game (or it's unsupported currently by the tools) then this page will help you detail how you should structure the zip file for the Mod Launcher to recognize it.

## Structure

The file structure is very simple but occasionally will have some variances depending on the game it is built for.

**Mod Zip File/...**
- Mod Json File **(.json)**
- Text Files **(.txt)**
- Archive Files **(.ttarch/.ttarch2)**
- Resource Description Files **(.lua/.lenc)**
- etc.

Generally, a mod zip archive will have the files detailed here, but depending on the mod creator they could contain these files, other files, or sometimes not the files listed here at all. The Mod Launcher does not care exactly what type of file is in the archive which makes it flexible in that sense. 

**Each zip archive** is accompanied by a **SINGLE .json file** that the Mod Launcher parses its data from, this .json is **critical** for a mod zip archive as it details exactly what and where files go into a game directory along with other information. The other files in a mod zip archive can vary (some may even not have these files), but generally they will contain what is described.

## Json File

The .json file is the crutch for the Mod Launcher. It details information about the mod, but more importantly, it describes how to place files within a game.

```
{
  "ModJsonFormatVersion": "v1.0"
  "ModDisplayName": "Mod Display Nmae",
  "ModVersion": "1.0",
  "ModAuthor": "Author Name",
  "ModCompatibility": "The_Walking_Dead_Definitive_Edition",
  "ModFiles": [
    "archive1.ttarch2",
    "_resdesc_50_Mod.lua",
    "WDC_pc_WalkingDead401_data_Mod.ttarch2",
    "_resdesc_50_WalkingDead401_Mod.lua"
  ]
  "ModFilesGameDirectory": []
  "ModInfoJson_FilePath": "Path"
  "ModResourcePriority": 700
}
```

- **ModJsonFormatVersion** - 
- **ModDisplayName** - 
- **ModVersion** - 
- **ModAuthor** - 
- **ModCompatibility** - 
- **ModFiles** - 
- **ModFilesGameDirectory** - 
- **ModInfoJson_FilePath** - 
- **ModResourcePriority** - 
