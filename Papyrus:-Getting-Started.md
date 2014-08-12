From scratch, here's what it looks like to get running with compiling custom Papyrus scripts and using them in-game.

##### Initial Setup
1. Install Skyrim on Steam
1. Install [Sublime Text](http://www.sublimetext.com/)
  - Clone [SublimePapyrus](https://github.com/Kapiainen/SublimePapyrus) (You can click the Download ZIP button on the right-hand side)
  - Put the Papyrus folder into %AppData%\Sublime Text 2\Packages
1. Install Creation Kit
  - Steam -> Library -> Tools -> Creation Kit
1. Set Creation Kit Settings in SkyrimEditor.ini
  - `bBlockMessageBoxes=1` (Prevent the annoying error messages on Creation Kit file load)

##### Everyday Setup
After this initial set-up, 
1. Start Creation Kit
1. Double click these files to load and then hit Ok.  Load time will be long, but Creation Kit should not crash.
  - Skyrim.esm
  - Update.esm
  - yourplugin.esp
    - Select your plugin's .esp and Set Active.
    - If you're just getting started, you won't have a .esp, yet.  That's ok.  Click Ok anyway and save it out later.  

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


### More Help
This wiki is meant to focus on SKSE plugins and areas of Creation Kit and Papyrus that are poorly documented.  Papyrus basics are pretty well documented, so it's best to read those tutorials to learn more about Papyrus scripting.  As a start, I recommend these resources:
- [Papyrus for Beginners](http://www.cipscis.com/skyrim/tutorials/beginners.aspx)
- [Papyrus Language Reference](http://www.creationkit.com/Category:Papyrus) = A list of all functions available in Papyrus