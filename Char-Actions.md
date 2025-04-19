The **Char Actions** group contains quick actions for generating frequently used characters and simple text elements.

These include various horizontal rule styles, common symbolic characters, and utility characters like non-breaking spaces.

## Available Char Actions

**HR_**  
Generates a horizontal rule using underscores `_`.  
If the current clip starts with a number, that number defines the length of the rule. Otherwise, defaults to 74 characters.

**HR-**  
Same as above, but uses minus signs `-`.

**HR=**  
Same as above, but uses equal signs `=`.

**HR**  
Flexible horizontal rule. Uses the *last character* of the current clip as the symbol, and the *first number* (if any) as the length.  
If no number is found, defaults to 74 characters.  
If the clip is empty, uses `_` as the symbol.  
Examples:
- `"11+"` → `"+++++++++++"` (11 plus signs)
- `"5"` → `"55555"` (5 fives)
- `"&"` → 74 ampersands
- `""` (empty) → 74 underscores

**NBSP**  
Sets the clipboard to a non-breaking space (`&nbsp;`).  
Useful when pasting into web editors or needing layout control without line breaks.

**✓**  
Sets the clipboard to a simple checkmark character (`✓`).  
A fast way to paste it into forms, notes, or labels without hunting Unicode.

> _Tip: All Char Actions instantly overwrite the clipboard with their result._
