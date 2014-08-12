1. Download the [SKSE installer](http://skse.silverlock.org/) and install it.  This will put all of SKSE's runtime files into the right place.
1. Download the [SKSE archive](http://skse.silverlock.org/).  Copy all the files from the archive's Data\Scripts\Source to your computer's Skyrim\Data\Scripts\Source\ folder.  This puts all of SKSE's source Papyrus files where the Papyrus compiler can find them.  
1. Download and install [Microsoft Visual Studio Express 2013](http://www.visualstudio.com/en-us/downloads/download-visual-studio-vs#DownloadFamilies_2) (free)
  - If you're on Windows 7, get [Visual Studio Express 2010](http://www.visualstudio.com/en-us/downloads/download-visual-studio-vs#DownloadFamilies_4)
1. Download the [example project](), which is a minimal, yet complete Visual Studio project with everything required to build an example plugin.  
  - This project was created using Visual Studio 2010 on Windows 7.  It should work the same for newer versions of Visual Studio, but someone who has Windows 8 and Visual Studio 2013 can Edit this page with their experiences.
1. Open the .sln file included in the example project and right click on plugin_example in the left-hand pane -> Build.  You should see at the end that "3 succeeded, 0 failed."
1. Open up the project folder to skse\Debug and copy the plugin_example.dll into your Skyrim\Data\SKSE\plugins\ folder.  (You may have to create this folder).
1. 

TODO
- Set the skse target to build plugin_example.dll into the Skyrim Data directory for easy testing
- Reorganize the project's folder structure so that plugin_example is at top level and skse is below it
- Add the script to the project