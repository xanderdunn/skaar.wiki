1. Download the [SKSE installer](http://skse.silverlock.org/) and install it.  This will put all of SKSE's runtime files into the right place.
1. Download the [SKSE archive](http://skse.silverlock.org/).  Copy all the files from the archive's Data\Scripts\Source to your computer's Skyrim\Data\Scripts\Source\ folder.  This puts all of SKSE's source Papyrus files where the Papyrus compiler can find them.  
1. Download and install [Microsoft Visual Studio Express 2013 for Windows Desktop](http://www.visualstudio.com/downloads/download-visual-studio-vs#d-express-windows-desktop) (free)
1. Download the [example project](https://github.com/alexdunn/skaar/releases/tag/plugin1), which is a minimal, yet complete Visual Studio project with everything required to build an example plugin.  
  - This project was created using Visual Studio 2010 on Windows 7.  It should work the same for newer versions of Visual Studio, but someone who has Windows 8 and Visual Studio 2013 can Edit this page with their experiences.
1. Open the .sln file included in the example project and right click on plugin_example in the left-hand pane -> Build.  You should see at the end that "3 succeeded, 0 failed."  This should build the resulting plugin_example.dll straight into your Skyrim\Data\SKSE\plugins\ folder so that after every build you can immediately start Skyrim to test your changes.
1. Copy the plugin_example project's plugin_example\scripts\MyPluginScript.psc into your Skyrim\Data\Scripts\Source\ folder.  This file tells Papyrus about the `MyTest()` function that's defined in MyPlugin.cpp.  Last, you'll need to compile that script so Skyrim can use it at runtime.  See [[Papyrus: Getting Started]].
  - Each time you had a function to your SKSE plugin that you want to be able to access in Papyrus, you'll have to declare that function in a .psc script like this one so that Papyrus knows it exists.

That's it!  SKSE will now load your plugin the next time you start the SKSE Skyrim Loader and you can now use the `MyTest()` Papyrus function anywhere you want in any Papyrus script.  
As an example, in your Papyrus script you could do:
```lua
import MyPlugin

Debug.Notification("My SKSE function returned " + MyTest())
```
This will return the value of the `MyTest()` function and display it at the top of the screen in Skyrim when your Papyrus script gets activated.

Also notice that after running Skyrim with your SKSE plugin, you'll see MyPluginScript.log appear in My Games\Skyrim\SKSE\.  Every call to `_Message()` in your plugin will output to this file.

Now it's time for you to start putting in your code.  Go to the `MyTest()` implementation in MyPlugin.cpp.  Currently, you can see the implementation does nothing more than a log output with `_MESSAGE()` and `return 3.3`.  Replace this with what you want to do.

Look at the SKSE section on the [[Home]] page for tutorials in your next steps with SKSE.