# SendKeys Actions

The **SendKeys Actions** group simulates keyboard input—sending the contents of the ClipBox to the previously active window as if you typed it manually.

This can be useful for:
- Pasting into apps that block traditional clipboard paste (like RDP or restricted consoles)
- Simulating form entry for testing or automation
- Avoiding clipboard overwrite when you need typed input

## Important Caveats

These actions **do not always work**, due to restrictions in the target application or OS-level focus issues.  
To maximize success:

1. Make sure the text you want to send is in the **ClipBox**
2. Click inside the **target application** where you want the text to appear
3. Return to ClipTool and click one of the SendKeys actions
4. Watch the magic… hopefully!

## Available Actions

**Send Clip**  
Sends the ClipBox content as keystrokes, **escaping special characters** like `{}`, `+`, `^`, `%`, `~`, etc.  
These characters are sent as literal text, not interpreted as commands.

**Send Clip `{}`**  
Sends the ClipBox content while preserving any `{}` key sequences.  
Useful if you're trying to send **actual keystroke commands** like `{ENTER}` or `{TAB}` to the target window.

## Technical Notes

- These use `[System.Windows.Forms.SendKeys]::SendWait()` to simulate input
- ClipTool attempts to deactivate its window before sending, allowing the target app to regain focus
- Characters like `+`, `^`, `%`, and `{}` are escaped with `SendKeys`-compatible brackets if needed
- If the ClipTool window is still focused when the action runs, **SendKeys will fail silently**

> _This is a best-effort feature, not a guaranteed automation layer._
