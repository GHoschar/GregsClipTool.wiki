# Screen Actions

The **Screen Actions** group allows you to take quick, full-screen screenshots and automatically save them to disk—no third-party tools required.

Screenshots are saved in: `<cliptool root>\private\screen`

Each file is timestamped using the format: `yyyyMMddTHHmmssffff.png`

## Available Actions

**All**  
Captures *all* screens as a single image and saves it to the screen folder.  
Useful for quickly capturing your entire display setup.

**1**  
Captures **Screen 1** (leftmost/topmost screen depending on setup).

**2**  
Captures **Screen 2** (second logical screen based on position).  
If fewer than two screens are detected, this will do nothing.

**folder**  
Opens the `/private/screen` folder in Windows Explorer so you can view or manage your captures.

## Technical Details

All captures are done using built-in PowerShell and `.NET` functions:

- `System.Drawing.Bitmap` is used to render screen bounds
- `CopyFromScreen()` grabs the screen pixels
- The bitmap is saved directly to PNG

> _ClipTool creates the `/private/screen` directory if it doesn’t exist._

## Tips

- These screenshots are **saved automatically**. They do not modify your clipboard.
- You can add more screen buttons (e.g., Screen 3) by duplicating an existing action and adjusting the index.
- Ideal for demo prep, tech support, or personal documentation.
