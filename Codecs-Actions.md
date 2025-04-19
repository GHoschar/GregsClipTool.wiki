The **Codecs Actions** group provides a set of powerful transformations and encoding tools.  
These are ideal for developers, web admins, script writers, and anyone working with text formats or raw data.

All actions operate on the current contents of the ClipBox and overwrite the clipboard with the result.

> _Note: Several of these actions require proper formatting in the input text. Invalid input (e.g., malformed Base64 or non-URL-safe characters) may cause an error or return no result._

## Available Codecs Actions

**Rough Bytes**  
Creates a side-by-side list showing each character in the clip and its byte value.  
Useful for debugging encoding issues or inspecting invisible characters.

**Hex View**  
Displays a clean hexadecimal breakdown of the clip's contents.  
Uses a helper function (`Convert-BytesToHexView`) to format the output in a grid-style byte view.

**HTML Encode / Decode**  
Encodes or decodes the current clip using standard HTML entities.  
- `&` → `&amp;` (encode)  
- `&lt;` → `<` (decode)

**URL Encode / Decode**  
Encodes or decodes the current clip using standard URL escaping.  
- `space` → `%20`  
- `%3A` → `:` (decode)

**Regex Escape / Unescape**  
Escapes or unescapes characters in the clip for safe use in regular expressions.  
- `.` → `\.` (escape)  
- `\.` → `.` (unescape)

**Base64 Encode / Decode**  
Converts the clip to or from a Base64 string using Unicode encoding.  
- Ideal for converting strings to encoded tokens and back again.

**Full URI**  
Parses a full URI into its component parts and adds each segment to the clipboard history.  
Includes:
- Scheme, host, port, path, segments  
- Query parameters, parsed and listed individually

**Simple URI**  
A lighter version of the **Full URI** parser.  
Includes host, path, and query parameters but skips segments, user info, and detailed port metadata.

> _The URI actions do not modify the ClipBox; they instead populate the [[History Tab]] with parsed components._
