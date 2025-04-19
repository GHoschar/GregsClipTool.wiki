This page will guide you through extracting, launching, and optionally modifying GregsClipTool. Whether you're a first-time user or a seasoned PowerShell tinkerer, setup only takes a few moments.

# 1. Extract files from the zip into a folder of your choice

You should have the following files:

* `GregsClipTool.bat` — Batch file that executes the tool cleanly in its own PowerShell Console  
* `GregsClipTool.ps1` — PowerShell script that is the core of the tool  
* `GregsClipTool.xaml` — XAML file that defines the GUI of the tool  
* `/actions` folder — Stores files for [[Actions|Actions Box]], which can be loaded into ClipTool to expand the tool’s capabilities.

_The three GregsClipTool files (.bat, .ps1, and .xaml) **must** be in the same folder in order to execute correctly._

# 2. Double-click `GregsClipTool.bat`

This will open a PowerShell Console that hosts the application and provides information about the execution of the tool and its Actions.

**⚠️ Important: Closing the console will immediately terminate GregsClipTool. Minimize it instead.**

![The GregsClipTool console window](https://github.com/GHoschar/GregsClipTool/blob/main/images/FreshConsole.png)

The console may take a few seconds to load settings and launch the GUI.

Experienced PowerShell users may optionally execute `GregsClipTool.ps1` from a PowerShell console or PowerShell ISE. This makes it easier to explore the tool internals and test [[Actions|Actions Box]] or modifications.

**Next step:** [[The GUI]]