This wiki is meant to document areas of Skyrim modding that have very little documentation (SKSE and some areas of Papyrus and Creation Kit).  There are many great resources already available for taking first steps in the Creation Kit.  I highly recommend watching all of the [Official Video Tutorials](http://www.creationkit.com/Video_Tutorials).

Here are a few points that most tutorials don't mention:
- Disable Creation Kit from nagging you with warnings every time you load a .esp.  In SkyrimEditor.ini:
  - `bBlockMessageBoxes=1` (Prevent the annoying error messages on Creation Kit file load)

##### Unofficial Patches
Pretty much everyone has the unofficial patches installed, and you might consider using them as dependencies for your mod because they fix a massive number of bugs in the game and you don't want your mod to rely on those bugs.
1. Install [Nexus Mod Manager](http://www.nexusmods.com/skyrim/mods/modmanager/?)
1. Install patches
  - [Unofficial Skryim Patch](http://www.nexusmods.com/skyrim/mods/19/?)
  - [Unofficial Dawnguard Patch](http://www.nexusmods.com/skyrim/mods/23491/?)
  - [Unofficial Dragonborn Patch](http://www.nexusmods.com/skyrim/mods/31083/?)
  - [Unofficial Hearthfire Patch](http://www.nexusmods.com/skyrim/mods/25127/?)
1. Install [BOSS](http://boss-developers.github.io/)
1. Run BOSS
1. Select the unofficial patches' .esp files when you start Creation Kit.

##### Using Content from the DLCs / Modding the DLCs
To use content from the DLCs or to 
1. Make sure all the DLCs are installed
  - Steam -> Library -> Right click on Skyrim  -> Properties -> DLCs
1. Set Bethesda DLCs to load in Creation Kit
  - In [General] on SkyrmiEditor.ini: 
    - `sLanguage=ENGLISH`
    - `bAllowMultipleMasterLoads=1`
  - In [Archive]:
    - Append onto `SResoruceArchiveList2`: `Dawnguard.bsa, HearthFires.bsa, Dragonborn.bsa`

##### Object Palettes
See the [object palette tutorial](http://www.creationkit.com/Object_Palettes) and download the default palettes at the bottom to get some lists of related that you can access through World -> Object Palette Editing

#### SKSE and Creation Kit Installation
When the Creation Kit is installed, it installs all of the .psc and .pex Papyrus scripts into Skyrim\Data\Scripts.  It will overwrite any existing files, so if you already had SKSE installed then you will need to reinstall it.  
