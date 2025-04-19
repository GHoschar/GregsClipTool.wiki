The Current Clipboard Contents, also referred to as the Current Clip Box or ClipBox, is the white box at the top of the GUI which stretches all the way from left to right. This box displays any text currently in the clipboard and updates automatically whenever you cut or copy text from another application. (GregsClipTool does not track cut/copied files, pictures, etc. at this time and the ClipBox will not show non-text clipboard activity.)
 
![](https://github.com/GHoschar/GregsClipTool/blob/main/images/GUICurrentClipBox.png)

You can directly edit text in this box. When the ClipBox loses keyboard focus, it will update the clipboard with any changes that you have made. The easiest way to commit the update is to press Tab after editing.

## ⚠️ WARNING!
Be careful about clipping private info when sharing your screen! Even if you clip from a password field that only shows *******, **ClipTool will show it in plain text in the ClipBox.** 
* Minimize ClipTool, collapse it to the title bar, or move it to another screen. 
* Make sure to Remove or Clear sensitive [[History|History Tab]] entries. 

## Current Clipboard Contents Label
The ClipBox label shows some metadata about the contents. You may hide this label in the [[Settings Tab]].

![](https://github.com/GHoschar/GregsClipTool/blob/main/images/GUI-CCB-Whitespace-Indicator.png) 

* Lines: count of how many lines are in the clipboard 
* Words: count of how many words are in the clipboard 
* Characters: count of how many characters are in the clipboard 
* White space trim indicator/button: 
   * __ (underscores on pink background) indicate that the the current clip has white space characters at the beginning or end
   * ⎵ (bottom square bracket) indicates that there is NO white space at the beginning or end of the current clip 
   * Click the button to trim any white space characters from the beginning and end of the current clip. Clicking this icon also [[sanitizes|Sanitize Action]] the clip.
