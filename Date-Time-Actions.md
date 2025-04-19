The **Date/Time Actions** group provides fast ways to work with common date calculations and conversions.  
Perfect for administrators, report writers, or anyone needing quick transformations of date-related values.

## Available Date/Time Actions

**Now + 180**  
Calculates the date 180 days from today.  
Formats it using the system culture’s short date string (e.g., `MM/DD/YYYY`).

**Now + X**  
Reads a number from the clipboard and adds that number of days to today’s date.  
If the clipboard doesn't contain a valid number, today's date is returned instead.

Examples:
- `Clipboard = "10"` → Adds 10 days → `"9/20/2020"`
- `Clipboard = "10 seconds"` → ignores non-numeric portion and adds 10 _days_ → `"9/20/2020"`

**FileTime**  
Converts a Windows FileTime value (like those found in Active Directory) to a human-readable date and time.

Example:
- Clipboard = `"132393959138697588"`  
- Result = `"07/16/2020 13:58:33"`

**TimeSpan**  
Converts a number of **milliseconds** into a human-readable time span using `[TimeSpan]`.  
Great for decoding uptime metrics or durations from logs.

Example:
- Clipboard = `"86400000"`  
- Result = `"1.00:00:00"` (1 day)
