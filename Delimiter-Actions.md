The **Delimiter Actions** group allows you to quickly change how text is split or parsed within GregsClipTool.  
These settings are used by Actions (like **Split on Delimiter**) and any scripts that rely on `$script:Settings.Delimiter`.

> _These actions update the **Delimiter** field in the [[Settings Tab]] and apply globally._  
> _The current delimiter is also shown on the title bar as **Delim** (unless hidden in settings)._

## Primary Action

**Split on Delimiter**  
Splits the current ClipBox contents using the configured delimiter and adds each result as a separate entry in the [[History Tab]].

This is especially useful when paired with other Actions such as **Join Selected with Delimiter** from the History context menu.  
For example, you can:
- Split a list by comma
- Rejoin it with newline, semicolon, tab, or any other delimiter

## Predefined Delimiter Setters

**Dlm: Space**  
Sets the delimiter to a single space (`" "`).

**Dlm: Tab**  
Sets the delimiter to a tab character (`"\t"`).

**Dlm: Whitespace**  
Sets the delimiter to match **any whitespace**, including spaces, tabs, and newlines (`"\s+"`).

**Dlm: Common**  
Sets the delimiter to split on **semicolon (;), comma (,), or whitespace**.  
Pattern: `\s?[;|,]\s?|\s+`

**Dlm: ":\\s+"**  
Splits on a colon followed by one or more whitespace characters (`":\s+"`).

**Dlm: ", "**  
Splits on comma followed by a space (`, `).

**Dlm: " - "**  
Splits on **space-dash-space** (`" - "`).

**Dlm: "\\?|&"**  
Splits on **question mark or ampersand**, useful for breaking up URL query parameters (`\?|&`).
