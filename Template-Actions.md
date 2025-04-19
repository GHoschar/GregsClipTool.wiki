# Template Actions

The **Template Actions** group supports field-based data substitution and lightweight templating.

These Actions are still experimental, but they provide the groundwork for:
- Parsing name/value pairs into structured fields
- Replacing placeholders in text (or scripts) with those values
- Exporting/importing field data for reuse

Fields are managed via the **Fields Tab**, where each row has a:
- **Name** – a string to match
- **Value** – a substitution to insert
- **Comments** – optional notes or usage hints

## Current Actions

**Init-TemplateField**  
Populates the field list with a test entry using `Initialize-TemplateValue`.  
Use this to verify field parsing is working as expected.

**new field**  
Adds a test field object manually using `[pscustomobject]`.

**Set-TemplateValue**  
Programmatically sets a field value.  
Supports comments via the `-comments` parameter.

**Get-TemplateField**  
Retrieves a field by name and logs the result.  
Useful for debugging and scripting conditional logic.

**Log Item Count**  
Outputs the current number of field entries to the system log.

**Clip to Fields**  
Parses the current ClipBox contents into fields using `Read-TemplateValues`.  
Expected format: `name=value` (one per line)

**Export Fields**  
Saves the current Fields Tab content to `fields.csv` in the ClipTool app path.  
Useful for backing up or editing fields externally.

**Import Fields**  
Loads `fields.csv` from disk and populates the Fields Tab.  
Overwrites matching entries and adds new ones.

## Example Use Case

Imagine you often use templated text like:  
`Hello {{Name}}, your support ticket {{TicketID}} is being processed.`

With Template Actions, you could:
1. Populate `Name` and `TicketID` in the Fields Tab
2. Write an Action to replace those tags with the field values
3. Reuse that Action anytime with different input sets

## Notes and Future Plans

- Currently, **Parse Template Values** is not implemented.
- No built-in tag syntax or live substitution is finalized.
- These features may evolve into a richer field-based processing system for:
  - Batch clip generation
  - Auto-filling forms or scripts
  - Generating text for emails, tickets, etc.

> See the [[Fields Tab]] wiki page for more about working with template fields.

## CSV Export Format

Exported CSV contains:
- `Name` – Field key
- `Value` – Substitution content
- `Comments` – (optional)

You can edit this CSV externally and re-import it to reload saved fields.

## Pro Tip

Use template fields to create **parameterized clip macros**—for instance, a “quick reply” email body with customizable client names or project info.
