This is a list of hang-ups that I've overcome that I'm hoping others can search through to find a solution to their own problem.  Probably all of these things can be found scattered around the web, but it helps me to have them in one place.

- You've loaded a cell but your render window is completely grey
  - Double click on object in the right-hand of the Cell View window to focus on it
- Loading a certain .esp causes Creation Kit to crash
  - You are probably not loading that .esp's corresponding .bsa file.  Look to see if that mod came with a .bsa file.  Make sure it's not only installed in the Skyrim Data folder, but also listed in the SkyrimEditor.ini file like the DLC's .bsa files as shown in [[Papyrus: Getting Started]].
- You try to duplicate a World Space
  - This will either cause Creation Kit to crash or do nothing.  It's not something it can do.  You'll have to start a new World Space
- You're unable to select something in the render window
  - Select the objects in the way and press 1 to make them invisible
- You hear water splashing sounds everywhere you walk in your World Space
  - Decrease the Water Height in the settings for your World Space
- Creation Kit crashes every time you try to edit or add a script to an object
  - You've added a .bsa file to the SkyrimEditor.ini load list, but you didn't unpack the BSA's script source files into Skyrim\Data\Scripts\Source.  See [[Tools]] to extract a BSA.
- Creation Kit crashes every now and then and you're losing progress.  
  - It's normal for Creation Kit to crash maybe once per hour.  It's simply an unstable tool.  You should go to Creation Kit's preferences and turn on Auto save.  These saves will be put in Skyrim\Data\backups as .bak files.  When Creation Kit crashes, just change the file extension on the most recent one to .esp and it will work fine.
- The voiceovers you apply to an actor's text are not working.  
  - You need to apply a Voice to the actor (Female, Male)
- Pressing Ok in the Quest editing menu does nothing.  
  - When you first create a Quest, fill in nothing but the ID, press OK to save it, and then open it again.  Now you'll be able to edit and save any further changes.