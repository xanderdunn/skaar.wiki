1. Download the [SKSE installer](http://skse.silverlock.org/) and install it.  This will put all of SKSE's runtime files into the right place.
1. Download the [SKSE archive](http://skse.silverlock.org/).  Copy all the files from the archive's Data\Scripts\Source to your computer's Skyrim\Data\Scripts\Source\ folder.  This puts all of SKSE's source Papyrus files where the Papyrus compiler can find them.  
1. Download and install [Microsoft Visual Studio Express 2013](http://www.visualstudio.com/en-us/downloads/download-visual-studio-vs#DownloadFamilies_2) (free)
  - If you're on Windows 7, get [Visual Studio Express 2010](http://www.visualstudio.com/en-us/downloads/download-visual-studio-vs#DownloadFamilies_4)
1. Download the [example project](https://github.com/alexdunn/skaar/releases/tag/plugin1), which is a minimal, yet complete Visual Studio project with everything required to build an example plugin.  
  - This project was created using Visual Studio 2010 on Windows 7.  It should work the same for newer versions of Visual Studio, but someone who has Windows 8 and Visual Studio 2013 can Edit this page with their experiences.
1. Open the .sln file included in the example project and right click on plugin_example in the left-hand pane -> Build.  You should see at the end that "3 succeeded, 0 failed."  This should build the resulting plugin_example.dll straight into your Skyrim\Data\SKSE\plugins\ folder so that after every build you can immediately start Skyrim to test your changes.
1. Copy the plugin_example project's plugin_example\scripts\MyPluginScript.psc into your Skyrim\Data\Scripts\Source\ folder.  This file tells Papyrus about the `MyTest()` function that's defined in MyPlugin.cpp.

That's it!  SKSE will now load your plugin the next time you start the SKSE Skyrim Loader and you can now use the `MyTest()` Papyrus function anywhere you want in any Papyrus script.  Also notice that after running Skyrim, you'll see MyPluginScript.log appear in My Games\Skyrim\SKSE\.  Every call to `_Message()` in your plugin will output to this file.

Look at the SKSE section on the [[Home]] page for tutorials in your next steps with SKSE.