# User Prov Actions

The **User Prov Actions** group includes a single Action that started it all:  
a quick transformer for user provisioning data that evolved into the full GregsClipTool experience.

This Action was originally used in day-to-day identity management workflows to extract and format identity strings from messy copy-pasted blocks.

## Action: `ID__1st__Lst +`

Generates a formatted `ID_First_Last` style string from a pasted provisioning blob, and logs useful fragments to History.

### What It Does:

Given a string like: `john doe (928472)`  

It will:
- Normalize casing (`John Doe`)
- Extract:
  - First name: `John`
  - Last name: `Doe`
  - Profile ID: `928472`
- Save all of these values into the **History**
- Place this formatted value in the clipboard: `928472_John_Doe`

### Output History Entries:  
  `928472`  
  `John`  
  `Doe`  
  `John Doe`  

These entries can then be reused, favorited, or modified on demand.

## Use Case

Ideal for IT pros or helpdesk analysts processing user provisioning forms or ServiceNow records.  
Instead of rewriting fields manually, this action does the dirty work with a single click.

## Technical Details

- Uses PowerShell's `TextInfo.ToTitleCase()` for clean name formatting
- Looks for:
  - At least three segments
  - A numeric ID as the **last word** (with or without parentheses)
- Returns nothing if these conditions aren’t met

> _Tip: You can build your own variants of this using it as a template!_

## Origin Note

This Action was derived from Greg’s original `Convert-SecFormClipboard` PowerShell script, run hundreds of times a week in a console window, until Greg built ClipTool to make it better.

> GregsClipTool began here, with the idea:  
> “Why am I typing this a hundred times a day when a button could do it?”
