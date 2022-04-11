There are several ways to open Edit Action Tab:

* Create a new blank Action with File Menu > New Action.
* Create a [[Favorite|Favorites]] by any of the following methods:
    * Clip Menu > Favorite
	* Click Favorite in the ClipTool group within the [[Actions Box]].
	* History context menu > Favorite Selected
* Modify an existing Action by right clicking the Action button and selecting Edit Action.

![](https://github.com/GHoschar/GregsClipTool/blob/main/images/EditActionTab.png)

Here you can modify the appearance of the button, the group it is in, or change the script that runs when the button is clicked.

# Edit Action Fields

* **Name** - The text displayed on the face of the button.
* **Shortcut** - _NOT IMPLIMENTED AT THIS TIME._ I plan to allow user defined global shortcuts to actions.
* **Group** - Name of the group this action belongs to. If changing the group will leave an empty group, the group will be deleted.
* **Color** - Color of the action button in #RGB, #ARGB, #RRGGBB, or #AARRGGBB format.
* **Width** – Width of the action button. A value of “NaN” (WPF for not a Number) allows the button to stretch the size of the button’s name.
* **Height** – Height of the action button. A value of “NaN” allows the button to stretch the size of the button’s name.
* **Description** – Descriptive text that will be the action button’s ToolTip
* **Script** – PowerShell code to execute when the Action is triggered.

		WARNING!
		Action scripts are executed under your credentials (unless overridden in the script code) 
		and there is no check to be prevent unsafe code from being put in these scripts. 
		Actions can do anything that PowerShell is capable of!

		The actions shipped with Greg’s ClipTool only manipulate the clipboard and the UI.

		YOU ARE RESPONSIBLE FOR THE REPERCUSSIONS OF ACTION SCRIPTS YOU CREATE, MODIFY OR LOAD!

# Edit Action Buttons
* **Copy** - Create a copy of the Action you are editing.
* **Accept** – Apply all changes and close the Edit Actions Tab.
* **⌃** (up arrowhead) - Move the Action forward in the Action Group
* **⌄** (down arrowhead) - Move the Action back in the Action Group
* **Apply** – Apply all changes but leave the Edit Actions Tab open.
* **Close** – Close the Edit Actions Tab without changing the Action.
