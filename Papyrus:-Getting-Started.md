From scratch, here's what it looks like to get running with compiling custom Papyrus scripts and using them in-game.

##### Initial Setup
1. Install [Sublime Text](http://www.sublimetext.com/) (free)
  - Clone [SublimePapyrus](https://github.com/Kapiainen/SublimePapyrus) (You can click the Download ZIP button on the right-hand side)
  - Put the Papyrus folder into %AppData%\Sublime Text 2\Packages
1. That's it!  Just open any .psc Papyrus source file in Skyrim\Data\Scripts\Source.  You can edit the text and then compile it with Control + B.  Or, create new script and save it as a .psc into the same folder.
  - Even when a .psc file is present, Skyrim won't be able to use the script at runtime until you compile it.
  - By default, the Papyrus compiler won't find .psc files in subfolders.  Put them directly into Skyrim\Data\Scripts\Source.

##### SKSE DLL Plugins in Papyrus
To let scripts use your dll plugin's functions you have to create a Papyrus script that matches your C++ declarations of those functions. In the example project we have the function MyTest as a member function of MyPluginScript so we need to make a papyrus script MyPluginScript.psc with the contents `Scriptname MyPluginScript `

`Float Function MyTest() Global Native` Then compile it to create MyPluginScript.pex. Setting it Native means that it is handled to the executable instead of the script engine, and in our case handled by our plugin. All dll plugin scripts will be Native, but they may not be global. 

You can compile the papyrus script and use it in other papyrus scripts without the dll being present (or even existing) and they will compile just fine since Native essentially tells the papyrus compiler to just trust the functions exist and will work. Of course if your dll isn't present or is not working any script that uses your functions will not work in game.

###### Important Plugin Compatibility Issue

It is very important that you create a new script type and do not simply add your functions to an existing papyrus type. Like edits to a record in an esp scripts changed by multiple mods will conflict. To avoid conflicts all vanilla script types should never be changed except by the SKSE team. 

For example if you want to make a plugin that checks if a ReferenceAlias is a quest object (has the quest object box checked in the CK) you might think to do add `Bool Function IsQuestObject()` in ReferenceAlias.psc. Instead you need to make a script file for your plugin and add `Bool Function IsQuestObject(ReferenceAlias toTest)`. Then you never have to worry about conflicting with another mod that has functions that work on ReferenceAlias or future SKSE updates since neither will change your script file.

### More Help
This wiki is meant to focus on SKSE plugins and areas of Creation Kit and Papyrus that are poorly documented.  Papyrus basics are pretty well documented, so it's best to read those tutorials to learn more about Papyrus scripting.  As a start, I recommend these resources:
- [Papyrus for Beginners](http://www.cipscis.com/skyrim/tutorials/beginners.aspx)
- [Papyrus Language Reference](http://www.creationkit.com/Category:Papyrus) = A list of all functions available in Papyrus