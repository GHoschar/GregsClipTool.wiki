# 1. Extract files from zip into the folder of your choice. 
You should have the following files:
* GregsClipTool.bat - Batch file that executes the tool cleanly in its own PowerShell Console
* GregsClipTool.ps1 - PowerShell script that is the core of the tool
* GregsClipTool.xaml - XAML file that defines the GUI of the tool
* /actions folder - Stores files for [[Actions]] which can be loaded into ClipTool to expand the tool’s capabilities.

_The three GregsClipTool files (.bat, .ps1, and .xaml) MUST be in the same folder in order to execute correctly._

# 2.	DoubleClick GregsClipTool.bat.
This will open a PowerShell Console that hosts the application and provides information about the execution of tool and the Actions within it. 

Closing the Console window immediately exits GregsClipTool. You can minimize this window to get it out of your way. 
![The GregsClipTool console window](https://github.com/GHoschar/GregsClipTool/blob/main/images/FreshConsole.png)

The Console will take a few seconds to load settings and launch the GUI.

Experienced PowerShell users may optionally execute GregsClipTool.ps1 from PowerShell console or PowerShell ISE. This makes it easier to fiddle under the hood and test [[Actions]] or modifications.

Next step: [[Using the GUI]]
