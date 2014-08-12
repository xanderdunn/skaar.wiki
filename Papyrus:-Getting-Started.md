From scratch, here's what it looks like to get running with compiling custom Papyrus scripts and using them in-game.

##### Initial Setup
1. Install [Sublime Text](http://www.sublimetext.com/) (free)
  - Clone [SublimePapyrus](https://github.com/Kapiainen/SublimePapyrus) (You can click the Download ZIP button on the right-hand side)
  - Put the Papyrus folder into %AppData%\Sublime Text 2\Packages
1. That's it!  Just open any .psc Papyrus source file in Skyrim\Data\Scripts\Source.  You can edit the text and then compile it with Control + B.  Or, create new script and save it as a .psc into the same folder.
  - Even when a .psc file is present, Skyrim won't be able to use the script at runtime until you compile it.
  - By default, the Papyrus compiler won't find .psc files in subfolders.  Put them directly into Skyrim\Data\Scripts\Source.

### More Help
This wiki is meant to focus on SKSE plugins and areas of Creation Kit and Papyrus that are poorly documented.  Papyrus basics are pretty well documented, so it's best to read those tutorials to learn more about Papyrus scripting.  As a start, I recommend these resources:
- [Papyrus for Beginners](http://www.cipscis.com/skyrim/tutorials/beginners.aspx)
- [Papyrus Language Reference](http://www.creationkit.com/Category:Papyrus) = A list of all functions available in Papyrus