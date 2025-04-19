GregsClipTool ships with an assortment of prebuilt Actions to help you get started quickly.

These Actions cover everything from basic text manipulation to advanced transforms, and they can serve as both tools and templates for creating your own.

To load additional Actions, use **File Menu > Load Actions** and browse to the desired `.json` file.

> ⚠️ **WARNING**  
> Action scripts are executed under your credentials (unless explicitly overridden in the script code).  
> There is no safeguard to prevent unsafe code from being placed in these scripts.  
> Actions can do **anything** PowerShell is capable of.  
> 
> The Actions bundled with GregsClipTool only manipulate the clipboard and user interface.
> 
> **YOU ARE RESPONSIBLE FOR THE REPERCUSSIONS OF ACTION SCRIPTS YOU CREATE, MODIFY, OR LOAD.**
>
> By using Greg’s ClipTool or loading any Action into it, you acknowledge that you do so at 
> your own risk and accept full responsibility for any effects it may have on your system.

## Bundled Actions

Below are the prepackaged Action groups included with ClipTool:

* [[Default Actions]] – Three Actions available in the ClipTool group when no `DefaultActions.json` file is found (hardcoded fallback)
* [[Char Actions]] – Generates frequently used special characters or strings
* [[ClipFont Actions]] – Changes the font in the ClipBox
* [[Codecs Actions]] – Encode or decode text (Base64, URL, etc.)
* [[Common Actions]] – Frequently used clipboard transforms (`common.json`)
* [[Date/Time Actions]] – Inserts timestamps or formats dates
* [[Delimiter Actions]] – Sets common delimiters and includes an Action to trigger “Split on Delimiter”
* [[Expanded ClipTool Actions]] – Alternative to defaults: shorter button names and additional ClipTool group Actions (`cliptool.json`)
* [[Hash Actions]] – Generates hashes (MD5, SHA, etc.)
* [[Multiline Actions]] – Transforms multiline content (e.g., first/last lines)
* [[Password Actions]] – Generates passwords and passphrases
* [[Pick Actions]] – Chooses values from a weighted list
* [[Screen Actions]] – Quick fire screen capture via PoSh for all screens or a specific screen, and an action to open the destination folder.
* [[SendKeys Actions]] – Sends simulated keystrokes to external windows (may not work in all applications)
* [[Template Actions]] – *WIP* Actions that populate from [[Fields Tab]] entries
* [[User Prov Actions]] – A sample from the script that started it all. Provided for reference

> _Many of these links are placeholders for now._  
Pages for individual Action groups will be added over time.  
For now, you can explore the `.json` files in the `/actions` folder directly to understand each Action’s logic.
