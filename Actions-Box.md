The Actions box is located at the bottom left of the GUI. It contains buttons that perform various actions when clicked, organized into collapsible group boxes.

![Actions Box](https://github.com/GHoschar/GregsClipTool/blob/main/images/GUIActionBox.png)

### Drag & Drop Move Indicator

This icon appears to the right of the Actions Box label. You can hide or display the label in [[Settings Tab]] → Window → **Hide Action Label**.

**Click the icon to toggle between modes:**

* 🔒 **Lock** – Drag and drop is disabled  
* 🔑 **Key** – Drag and drop is enabled, allowing you to reorder buttons or move them between groups

The [[Edit Action Tab]] dialog also allows you to move buttons between groups or adjust their order within a group.

### Saving Your Actions

**Changes to actions are not saved automatically.** To preserve your changes:

* Use **File Menu > Save Actions** to save everything to `_DefaultActions.json_`  
* Or right-click a group and select **Export Group** to save only that group

The `_DefaultActions.json_` file is loaded automatically when GregsClipTool starts.

To load additional action sets later, use **File Menu > Load Actions**.

## Action Buttons

* Click a button to run its assigned action  
* Hover to view its tooltip  
* Create new buttons via [[File Menu]] → **New Action**  
* Right-click a button for the context menu:
   * **Edit Action** – Modify the button (see [[Edit Action Tab]])  
   * **Remove Action** – Delete the button (be careful not to remove one you still use!)

See [[Prepackaged Actions]] for more info about specific built-in and custom buttons.

## Group Boxes

* Click a group box header to expand or collapse it  
* Right-click a group box for options:
   * **Export Group** – Save all actions in this group  
   * **Remove Group** – Delete the group and its actions

![The GregsClipTool Group Box: Expanded (left), Collapsed (middle) and with open Context Menu (right)](https://github.com/GHoschar/GregsClipTool/blob/main/images/GUIGroupBoxes.png)
