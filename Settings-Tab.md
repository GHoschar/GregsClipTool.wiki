All settings are accessible through the Settings Tab. You can find it with the other tabs in the bottom-right region of the GUI.

![Settings Tab](https://github.com/GHoschar/GregsClipTool/blob/main/images/SettingsTab.png)

Click on a group heading to expand or collapse the group.

> **Note:** Settings in textboxes will not apply until you press Enter or exit the textbox.

## Copy Options Group

* **Delimiter** – View and edit the delimiter here. See [[Delimiter]] for full details.  
* **Copy History entry on click** – If checked, clicking a history entry copies it to the clipboard. Otherwise, the entry is just selected.  
* **Cut/Copy in Clip Box without overwrite** – Prevents overwriting the ClipBox when cutting or copying inside it. Useful for clipboard composition workflows.  
* **Allow Action drag & drop reordering** – Enables drag-and-drop sorting of Actions and Action Groups in the [[Actions Box]].

## Window Settings Group

* **Window Position** – Sets where the window appears on screen.  
  - Current position is shown in parentheses  
  - Leave blank for no movement, enter numeric values for a fixed spot, or use these experimental special values:  
    - **X Position Values:**  
      `C` = center, `L` = left edge, `R` = right edge  
      `screen#:value` format allows specific screen selection, e.g.:
        - `1:r` = right side of screen 1
        - `2:l` = left side of screen 2
        - `3:50` = 50 pixels from the left side of screen 3
    - **Y Position Values:**  
      `C` = center, `T` = top, `B` = bottom  

* **Window Size** – Sets the expanded window’s width and height. 
  You can also drag the resizing handle in the bottom right corner of the GUI to resize the window. 
* **Splitter Size** – Thickness of the splitter bars used to resize the ClipBox or Actions Box. `0` hides them.  
* **Current ClipBox Height** – Height of the ClipBox. Also affects the window's collapsed height.  
* **Action Panel Width** – Width of the [[Actions Box]].  
* **Window Background** – Background color. Accepts #RGB, #ARGB, #RRGGBB, or #AARRGGBB.  
* **Always on top** – Keeps the window above others at all times.  
* **Hide Title Status Display** – Hides Delimiter, Top, and Collapse indicators in the [[Title Bar]].  
* **Hide Menu** – Hides the main menu bar. Press Alt to toggle it when hidden.  
* **Hide Clip Label** – Hides the “Current Clipboard Contents” label and metadata.  
* **Hide Actions Label** – Hides the “Actions” label and drag icon in the [[Actions Box]].  
* **Hide Fields Tab** – Hides the [[Fields Tab]].  
* **Hide Clip Details Tab** – Hides the [[Clip Details Tab]].  
  > _**Note:** This feature is still experimental and should remain off for best performance._

## Mouse Hover Settings Group

Controls what happens when your cursor enters or leaves the ClipTool window:

* **Collapse when the mouse leaves window** – Window shrinks automatically when cursor exits  
* **Collapse to Title** – Collapses to title bar only (if enabled with above setting)  
* **Bring to front when mouse enters window** – Raises the window if part of it is visible  
* **Delay before collapsing window** – Time (in seconds) to wait before collapsing  
* **Opacity on mouse enter** – Opacity level when mouse is over the window (0 to 1)  
* **Opacity on mouse leave** – Opacity level when mouse is outside the window (0 to 1)

## Debug Settings Group

* **Hide the System Messages Tab** – Prevents the tab from displaying  
* **Write System Messages to console** – Sends debug info to the PowerShell console  
* **Write System Messages to log file** – Logs debug info to the `/logs` folder
