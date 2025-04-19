The **Multiline Actions** group provides tools to manipulate each line of the ClipBox individually.  
These are ideal for working with structured or messy text, especially during cleaning, analysis, or prep for spreadsheets and forms.

> _Unless otherwise noted, these Actions operate line-by-line and return a full reconstructed clip._

## Word-Level Filters

**First word**  
Keeps only the first word from each line.

**-First word**  
Removes the first word from each line, preserving the remainder.

**-Last word**  
Removes the last word from each line, preserving everything before it.

## Line Structure

**Trim Lines**  
Trims leading and trailing whitespace from every line and **removes blank lines** entirely.  
This is useful for condensing and cleaning up spaced-out lists or logs.

**Sort Lines**  
Sorts the lines in alphabetical order (case-sensitive).  
Can help with deduplication, scanning for duplicates, or organizing name lists.

## Split and Combine

**Split Lines**  
Splits the clip into individual lines and adds them as separate entries in the [[History Tab]].

**Split Lns/Dlm**  
Splits the clip on either **line breaks** or the current **delimiter**.  
Great for transforming complex pasted lists or logs into manageable chunks.

**QA Split**  
Parses a clip in `Question: ... Answer: ...` format.  
Adds each **question** and **answer** as separate entries in the [[History Tab]].  
Useful for surveys, knowledgebase prep, or learning content structuring.

**1 Line w/Dlm**  
Joins all lines into a **single line**, using the current delimiter between them.  
Excellent for reformatting structured text for CSV or single-field forms.
