All settings are accessible through the Settings Tab. You can find it with the other tabs in the bottom right region of the GUI.

![](https://github.com/GHoschar/GregsClipTool/blob/main/images/SettingsTab.png)

Click on group headings to expand or collapse the group.

Settings in textboxes will not change until you press Enter or exit the textbox.

# Copy Options Group

* Delimiter - View and edit the delimiter here. See [[Delimiter]] for details about the many ways to use delimiters in GregsClipTool
* Copy History entry on click - If checked, clicking a history entry will copy it to the clipboard. Otherwise the entry will only be selected.
* Cut/Copy in Clip Box without overwrite - If checked, cutting or copying text inside the ClipBox will NOT overwrite the current ClipBox. This allows you to copy and paste within the ClipBox without it suddenly changing. In most cases this is the desired effect, but the option is here in case someone needs to toggle it.
* Allow Action drag & drop reordering - If checked, you may reorder Actions and Action Groups in the Actions Box by drag and drop.

# Window Settings Group

* Window Position - The x and y “dock” position of the GUI window. The window will move to this position when started or when the File Menu > Return to Dock command executes.

	The current window position shows in parenthesis at the end of the label for reference.

	The values can be blank for no automatic changes, numeric for a static dock location or may have special values to dock on a specific screen or at screen edges (experimental!)

	X Position Special Values:
	* C – horizontal center of the screen
	* L – left side of the screen
	* R – right side of the screen.
	* [screen #]:[value] – take that position on a specific screen. Examples:
		* “1:r” = right side of screen 1
		* “2:l” = left side of screen 2
		* “3:50” = 50 pixels from the left side of screen 3
	Y Position Special Values:
   * B – Bottom of the screen
   * C – Vertical center of the screen
   * T – Top of the screen

* Window Size - The horizontal and vertical size of the window when expanded. Does not account for minimized or maximized status.

	You can also drag the resizing handle in the bottom right corner of the GUI to resize the window.

* Splitter Size - The splitter bars may be dragged to quickly adjust the size of the ClipBox or Actions Box. Use this field to adjust the width/height of the splitter bars between GUI regions. Make it larger if you have trouble grabbing the splitters or make it 0 if you don’t want to see or interact with them.

* Current ClipBox Height - Height in of the Current Clipboard Contents box. This also determines how tall the window is when it collapses to ClipBox
	This can also be changed by dragging the horizontal splitter bar at the bottom of the ClipBox.

* Action Panel Width - Width of the Actions box. This can also be changed by dragging the vertical splitter bar between the Actions box and the Tabs.

* Window Background - Color of the GUI Window background. Supports #RGB, #ARGB, #RRGGBB, and #AARRGGBB formats.

* Always on top - If checked, Greg’s ClipTool will always be on top of other windows. See also Bring to front when mouse enters window setting in the Mouse Hover Settings Group below.

* Hide Title Status Display - If checked, the Delim, Top, and Collapse indicators do not display in the [[Title Bar]].

* Hide Menu - Allows the Main Menu to collapse. When enabled, pressing the Alt key will toggle the Main Menu Bar.

* Hide Clip Label - If checked, the “Current Clipboard Contents” label and indicators following it will not display.

* Hide Actions Label - If checked, the “Actions” label and drag&drop indicator in the [[Actions Box]] will not display.

* Hide Fields Tab - If Checked, the [[Fields Tab]] will not display.

* Hide Clip Details Tab - If checked, the [[Clip Details Tab]] will not display. **This feature is still experimental and should remain off for best performance.**

# Mouse Hover Settings Group

These settings control what happens when the mouse cursor enter or leaves the GUI window.

* Collapse when the mouse leaves window - If checked, the GUI will collapse when the mouse cursor leaves the GUI and expand when the cursor reenters the window.

	The window will collapse to the bottom of the ClipBox unless Collapse to Title is also checked.

* Collapse to Title - If checked AND Collapse when mouse leaves window is checked, the window will collapse to just the title bar when the mouse leaves.

* Bring to front when mouse enters window - If checked, the window will come to the front when the mouse cursor moves over a visible part of it. The window must be at least partially visible for it to work.

	If you want the window to always be on top, use the Always on top setting in the Window Settings Group.

* Delay before collapsing window - The length of time (in seconds) before the window will collapse when the mouse leaves. If the cursor comes back within the window before the time elapses, the window will not collapse.

* Opacity on mouse enter - Decimal value from 0 to 1 that determines how opaque the window is when the mouse cursor is hovering over it. 1 = 100% opaque. (#ARGB window background may allow see through backgrounds even when opacity is 1.)

* Opacity on mouse leave - Decimal value from 0 to 1 that determines how opaque the window is when the mouse cursor is outside the window. Ignores Delay before collapsing. 1 = 100% opaque. (#ARGB window background may allow see through backgrounds even when opacity is 1.)

# Debug Settings Group

* Hide the System Messages Tab - If checked, the System Messages Tab is not visible.
* Write System Messages to console - If checked, System messages will appear in the console window.
* Write System Messages to log file - If checked, System messages are written to a file in the /logs folder.
