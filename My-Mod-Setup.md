1. Create testing save games
   - [ ] Inside the Whiterun temple basement where all the smoke is
   - [ ] Whiterun outdoor plains in day-time with water, grass, sky, and distant mountains
   - [ ] Whiterun outdoor plains during a thunderstorm
   - [ ] Whiterun outdoor plains in night-time
   - [ ] Screenshot-able save game where a lot of sky, distant areas, water, and grass are visible in the current view
   - [ ] Store these on a thumb drive
1. Skyrim fresh install with high resolution texture pack DLC and all settings maxed-out
   - [ ] Update Windows
   - [ ] Update DirectX 9
   - [ ] Update NVIDIA driver.  Don’t use NVIDIA 320.xx drivers.  User earlier or later.
   - [ ] Install Skyrim with all DLCs
   - [ ] Install Creation Kit and set auto save to 1 minute
   - [ ] Install [TES5Edit](https://www.nexusmods.com/skyrim/mods/25859)
   - [ ] Install [WryeBash](https://www.nexusmods.com/skyrim/mods/1840/)
   - [ ] Install [Nexus Mod Manager](http://www.nexusmods.com/skyrim/mods/modmanager/?) and select all the DLCs
   - [ ] Install [SKSE](http://skse.silverlock.org/)
   - [ ] [LOOT](http://loot.github.io/) = Included in Mod Organizer
   - [ ] Test
1. NVIDIA Settings
   - [ ] Enable [GeForce Experience in-game FPS counter](https://www.geforce.com/whats-new/articles/geforce-experience-2-1-released)
   - [ ] Run the [Widescreen Fixer](https://www.widescreenfixer.org/) to fix Skyrim's menus
     - Use [GPUz](http://www.techpowerup.com/gpuz/) to test that PCIe 3.0 is actually active
   - [ ] Apply registry tweaks to disable the [Powermizer](http://forum.notebookreview.com/gaming-software-graphics-cards/261929-disable-powermizer-tested.html)
   - [ ] NVIDIA Inspector
     - Are there are settings for power saving?  Disable it.
     - Are there any settings for the boost?  Disable it.
   - [ ] Test
1. Install Early Requirements
   - [ ] [SKSE](http://skse.silverlock.org/)
     - [ ] Add Data\SKSE\skse.ini to enable memory improvements: 
       ```
       [Display]
       iTintTextureResolution=2048

       [General]
       ClearInvalidRegistrations=1

       [Memory]
       DefaultHeapInitialAllocMB= <default heap initial allocation size in megabytes, vanilla size is 512>, maybe use 768
       ScrapHeapSizeMB= <scrap heap size in megabytes, vanilla size is 256>, maybe use 256
       ```
   - [ ] [TES5Edit on Bethesda's DLCs](https://www.youtube.com/watch?v=fw3g_N1jcZQ)
   - [ ] [ENBoost](https://www.nexusmods.com/skyrim/mods/73618/) = Better use of game memory
1. Install Bug Fixes and Realism Fixes
   - [ ] [Unofficial Skryim Legendary Patch](https://www.nexusmods.com/skyrim/mods/71214)
   - [ ] [Unofficial High Resolution Patch](http://www.nexusmods.com/skyrim/mods/31255/?)
   - [ ] [Realistic Ragdolls and Force](http://www.nexusmods.com/skyrim/mods/601/?)
   - [ ] [Brawl Bugs Patch](http://www.nexusmods.com/skyrim/mods/24020/?)
   - [ ] [Dead Body Collision Fix](http://www.nexusmods.com/skyrim/mods/30947/?)
   - [ ] [KenMod - Skip Bethesda Intro](http://www.nexusmods.com/skyrim/mods/100/?)
   - [ ] [Fires Hurt](http://www.nexusmods.com/skyrim/mods/28202/?)
   - [ ] [Smarter Combat Music](http://www.nexusmods.com/skyrim/mods/51617/?tab=2&navtag=http%3A%2F%2Fwww.nexusmods.com%2Fskyrim%2Fajax%2Fmodfiles%2F%3Fid%3D51617&pUp=1) = Combat music doesn't give away that an NPC has spotted you.  
   - [ ] [Smoking Torches](http://www.nexusmods.com/skyrim/mods/34981/?)
   - [ ] [Acquisitive Soul Gems](https://www.nexusmods.com/skyrim/mods/65975/)
   - [ ] Sounds of Skyrim ([The Wilds](http://www.nexusmods.com/skyrim/mods/10886/?), [The Dungeons](http://www.nexusmods.com/skyrim/mods/8601/?), [Civilization](http://www.nexusmods.com/skyrim/mods/20193/?))
   - [ ] [Female Vampires Have Fangs](http://www.nexusmods.com/skyrim/mods/22522/?)
   - [ ] [Multiple Lyncanthropy Regift](http://www.nexusmods.com/skyrim/mods/23421/?)
   - [ ] [Realistic Crime Radius](http://www.nexusmods.com/skyrim/mods/8078/?)
   - [ ] [Blacksmithforge Water Fix](http://www.nexusmods.com/skyrim/mods/18818/?)
   - [ ] [Burn Freeze Shock Effects](http://www.nexusmods.com/skyrim/mods/14692/?)
   - [ ] [Deadly Spell Impacts](http://www.nexusmods.com/skyrim/mods/2947/?)
   - [ ] [Spells will Give Off Light](http://www.nexusmods.com/skyrim/mods/8479/?)
   - [ ] [Enhanced Blood Textures](http://www.nexusmods.com/skyrim/mods/60/?)
   - [ ] [Training Dummies Provide XP](http://www.nexusmods.com/skyrim/mods/26491/?)
   - [ ] [Run for your lives](http://www.nexusmods.com/skyrim/mods/23906/?)
   - [ ] [No More Glowing Edges](http://www.nexusmods.com/skyrim/mods/34981/?)
   - [ ] [Magical College of Winterhold](https://www.nexusmods.com/skyrim/mods/83280?tab=description)
   - [ ] [Immersive Citizens Overhaul](https://www.nexusmods.com/skyrim/mods/65013/)
   - [ ] Run LOOT and Test
1. UI
   - [ ] [SkyUI](http://www.nexusmods.com/skyrim/mods/3863/?)
   - [ ] [iHUD](http://www.nexusmods.com/skyrim/mods/3222/?)
   - [ ] [Better Dialogue Controls](http://www.nexusmods.com/skyrim/mods/27371/?)
   - [ ] [Better Message Box Controls](http://www.nexusmods.com/skyrim/mods/28170/?t)
   - [ ] [Another Sorting Mod](http://www.nexusmods.com/skyrim/mods/32145/?tab=2&navtag=http%3A%2F%2Fwww.nexusmods.com%2Fskyrim%2Fajax%2Fmodfiles%2F%3Fid%3D32145&pUp=1) + [Organized Books](http://www.nexusmods.com/skyrim/mods/26913/?)
   - [ ] [Vendor Sale Delay - GONE](http://www.nexusmods.com/skyrim/mods/34224/?)
   - [ ] [More Hotkeys Please](http://www.nexusmods.com/skyrim/mods/23416/?)
     - Be wary of this when associating hotkeys with user-enchanted items.  It doesn't load the user enchanted item this way.
   - [ ] [Loadout](http://www.nexusmods.com/skyrim/mods/34593/?)
   - [ ] [Known Spells](http://www.nexusmods.com/skyrim/mods/22562/?)
   - [ ] [Save Hotkey ArchMod](http://www.nexusmods.com/skyrim/mods/17329/?)
   - [ ] [A Quality World Map - With Roads](http://www.nexusmods.com/skyrim/mods/4929/?)
1. Final clean-up and performance tuning
   - [ ] [Merge plugins](https://www.nexusmods.com/skyrim/mods/69905)
   - [ ] Create a Wrye Bash [Bashed Patch](http://wiki.step-project.com/Bashed_Patch)
1. Game Balance
   - [ ] [Requiem](http://www.nexusmods.com/skyrim/mods/19281/?) = Harder at higher levels, rebalanced potions, re-order perk tree, Carry weight made more difficult, Enchantment balanced, item weight balanced, rebalanced lock picking
     - [ ] [Patches](https://www.nexusmods.com/skyrim/mods/61621/)
   - [ ] Run LOOT and Test
   - [ ] Backup the Skyrim installation
1. ENB + Basic Improved Visuals
   - [ ] [Climates of Tamriel](http://www.nexusmods.com/skyrim/mods/17802/?) (Base File, Dawnguard Patch, Dragonborn Patch, Sounds Overhauls)
   - [ ] [Realistic Lighting Overhaul](http://www.nexusmods.com/skyrim/mods/30450/?), excluding weather module
   - [ ] [RealVision ENB](http://www.nexusmods.com/skyrim/mods/30936/?), including skyrim.ini and skyrimprefs.ini file
   - Other ENB to consider
     - [Saraan Suum ENB](http://www.nexusmods.com/skyrim/mods/43765/?)
     - [TV ENB](http://www.nexusmods.com/skyrim/mods/11930/?) = Adaptive to location.  Forests are greener and tundra is bluer.
     - [Seasons of Skyrim](http://www.nexusmods.com/skyrim/mods/23812/?)
     - [Project ENB](http://www.nexusmods.com/skyrim/mods/20781/?)
     - [Poupori ENB](http://www.nexusmods.com/skyrim/mods/41470/?tab=2&navtag=http%3A%2F%2Fwww.nexusmods.com%2Fskyrim%2Fajax%2Fmodfiles%2F%3Fid%3D41470&pUp=1)
     - [Somber Dreams ENB](http://www.nexusmods.com/skyrim/mods/54362/?)
   - [ ] Disable Anti-Aliasing and Ambient Occlusion in the game settings menu and NVIDIA settings panel
1. If the minimum FPS is still above 40, install Improved Textures
    - [ ] [Ruins Clutter Improved](http://www.nexusmods.com/skyrim/mods/14227/?)
    - [ ] [Sky Falls and Sky Mills](http://www.nexusmods.com/skyrim/mods/40564/?)
    - [ ] [Static Mesh Improvement Mod](http://www.nexusmods.com/skyrim/mods/8655/?)
    - [ ] [Skyrim HD - 2K Textures](http://www.nexusmods.com/skyrim/mods/607/?) - Skyrim HD v1_5 FULL (Landscape, Dungeons, Towns, Misc, Riften)
    - [ ] [Vivid Landscapes - All in One](https://www.nexusmods.com/skyrim/mods/49344/)
    - [ ] [Detailed Rugs](http://www.nexusmods.com/skyrim/mods/29608/?)
    - [ ] Run LOOT and Test
1. If the minimum FPS is still above 40, install further improved textures
    - [ ] [Skyrim Flora Overhaul](http://www.nexusmods.com/skyrim/mods/141/?) (Base File, Diverse Pine Colors, Diverse Aspen Colors)
    - [ ] [Natural Grass Texture Floor](http://www.nexusmods.com/skyrim/mods/30164/?#)
    - [ ] [Tree Variation](http://www.nexusmods.com/skyrim/mods/3812/?)
    - [ ] [High Definition Ivy](http://www.nexusmods.com/skyrim/mods/30971/?)
    - [ ] [Realistic Water 2](http://www.nexusmods.com/skyrim/mods/41076/?)
    - [ ] [Watercolor for ENB and Watercolor 2](http://www.nexusmods.com/skyrim/mods/48938/?)
    - [ ] [Dust Effects](http://www.nexusmods.com/skyrim/mods/44201/?) = Smoother, more realistic dust
    - [ ] [Realistic Smoke and Embers](http://www.nexusmods.com/skyrim/mods/836/?)
    - [ ] [Warpaint and Dirt](http://www.nexusmods.com/skyrim/mods/29977/?) = Greatly improved face warpaint
    - [ ] [Immersive Soul Gems](http://www.nexusmods.com/skyrim/mods/48785/?) = Beautiful soul gem textures
    - [ ] [Visible Windows](http://www.nexusmods.com/skyrim/mods/6971/?) = Smoother, more realistic looking windows
    - [ ] [Real Clouds](http://www.nexusmods.com/skyrim/mods/39450/?).  Be very cautious.  There isn't 
    - [ ] [True Storms](https://www.nexusmods.com/skyrimspecialedition/mods/2472/)
    - [ ] [2X Clothing Remix](https://www.nexusmods.com/skyrim/mods/5603/?)
    - [ ] Run LOOT and Test
1. Gameplay Settings
    - [ ] Disable fast travel (Requiem does this)
    - [ ] Disable compass
    - [ ] Disable cross hairs
    - [ ] Disable map markers
    - [ ] NVIDIA Inspector: Limit the FPS to 60
1. Content
    - [ ] [Quests](http://www.tesgeneral.com/#!quests-and-lands/cv6f)
    - [ ] [Temple of Kruziik](https://www.nexusmods.com/skyrim/mods/68605/)
    - [ ] [Wheeze's Dungeon Pack 1](https://www.nexusmods.com/skyrim/mods/13128/)
    - [ ] [Heimfeigr](https://www.nexusmods.com/skyrim/mods/42616)
    - [ ] [Orvar's Tomb](https://www.nexusmods.com/skyrim/mods/57221)
    - [ ] [Haafinheim](https://www.nexusmods.com/skyrim/mods/63559)
    - [ ] [ThirteenOranges Mods](http://steamcommunity.com/sharedfiles/filedetails/?id=122036928)
    - [ ] [SWIFT - Wayshrines](https://www.nexusmods.com/skyrim/mods/64201/) = Lore friendly teleportation with a quest
    - [ ] [The Paarthurnax Dilemma](https://www.nexusmods.com/skyrim/mods/18465/) = Change the Blades main quest
    - [ ] [Dragon Carved Set](https://www.nexusmods.com/skyrim/mods/66130/)
    - [ ] [Dreamborne](https://www.nexusmods.com/skyrim/mods/79826/)
##### Mods to Consider
  - [Flawless Widescreen](https://www.flawlesswidescreen.org/) = Try if you have any problems with Skyrim across all your screens
  - [People are Strangers](http://www.nexusmods.com/skyrim/mods/56744/?)
  - [2X Clothing Re-Mix](http://www.nexusmods.com/skyrim/mods/5603/?) Do I not already have a clothing texture mod?
  - Immersive Citizens = NPCs have intelligent lives and react as expected to combat
  - Immersive Music

##### Performance
  - [ ] Create a Based Patch
  - Follow [this](http://www.nexusmods.com/skyrim/articles/801/?) guide
##### Rejected/Not Needed
- [Lush Trees and Grass](http://www.nexusmods.com/skyrim/mods/3288/?)
- Don’t use STEP because it is simply too large and therefore too bloated.
- Helix does not work with more recent versions of ENB because the fake video card option was removed.
- [Mods to avoid](http://www.reddit.com/r/skyrimmods/comments/1xo2in/big_list_of_mods_to_avoid_and_alternatives/)
- [Mods made obsolete by the Unofficial Patches](http://afkmods.iguanadons.net/index.php?/topic/3636-mods-made-obsolete-by-unofficial-patches/)
- Mod Organizer = Not compatible with Creation Kit
- Follow the tips in this [Performance Guide](http://www.nexusmods.com/skyrim/mods/50244/?)
##### Test Procedure
1. What To Do
   - Take a screenshot immediately after each load and record the initial FPS
   - Use FRAPS to log FPS to file
   - Use a Windows tool to log CPU and GPU loads
   - Look at the game map
   - Cast some fireball spells
2. What to look for
   - Everything feels smooth
   - FPS doesn't go below 40
   - Look at GPU load, CPU load, and FPS together.  Is the CPU or GPU under greater stress?