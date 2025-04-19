The Default Actions are preloaded into the ClipTool group when no `DefaultActions.json` file is found.  
They offer quick access to core features and help introduce new users to the capabilities of GregsClipTool.

These Actions are included in the default configuration but can be removed or replaced by user-defined Actions.  
Once saved, your custom configuration will override the fallback.

## Available Default Actions

* **+ / – (Expand / Collapse All Groups)**  
  Toggles all Action Groups open or closed, except the ClipTool group itself.  
  The icon updates to reflect the current state.

* **Favorite**  
  Creates a new Action Button containing the current clipboard content.  
  Clicking the resulting Favorite will instantly paste that content back into the clipboard.  
  This is a fast way to save frequently used phrases or templates.

* **Clear All**  
  Clears the following:
  - The ClipBox (Current Clipboard Contents)
  - Clipboard History
  - Field entries in the [[Fields Tab]]
  - System Messages (if enabled)

---

> _If no `DefaultActions.json` is found at startup, these Actions will be automatically restored._
