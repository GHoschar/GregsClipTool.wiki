The Actions box is the bottom left of the GUI. It contains buttons that perform various actions when you click them, and collapsible group boxes that contain collections of buttons.

![](https://github.com/GHoschar/GregsClipTool/blob/main/images/GUIActionBox.png)

Drag & drop move indicator:
* The Lock ( 🔒 )  indicates drag and drop is off.
* The Key ( 🔑 ) indicates drag and drop will move Action Buttons and Action Groups within the Actions Box.
* Click the icon to toggle.


**Changes to actions do not be save automatically.** 
To save action changes either: 
 * Use File Menu > Save Actions to save all actions to _DefaultActions.json_. 
 * Right click a group and select Export Group to save all the actions in that group. 

The _DefaultActions.json_ file loads automatically each time GregsClipTool launches. 

To load additional actions, use File Menu > Load Actions.

## Action Buttons
 * Click a button to perform the action defined for the button.
 * Hover over a button to read the descriptive ToolTip.
 * Make new actions on the fly! (File Menu > New Action)
 * Right click an action button for a context menu
    * Edit Action - allows you to modify the button. See [[Editing Actions]] for more information.
    * Remove Action – removes the action from the action box. Be careful not to delete any button you might need later!

Detailed information about specific action buttons is available in the [[Actions]] section.

## Group Boxes
 * Click on the header of a group box to expand or collapse it.
 * Right click a group box for a context menu
    * Export Group – save the actions in the selected group
    * Remove Group – remove the group from the actions box 
![The GregsClipTool Group Box: Expanded (left), Collapsed (middle) and with open Context Menu (right)](https://github.com/GHoschar/GregsClipTool/blob/main/images/GUIGroupBoxes.png)
