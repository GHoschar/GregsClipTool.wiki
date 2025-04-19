The **Pick Actions** group turns your ClipBox into a weighted random selector.  
Ideal for:
- Random loot or encounter tables
- Weighted probability experiments
- Decision-making where some outcomes are more likely than others
- Creative inspiration (e.g., character traits, writing prompts)

> _PickTool uses a simple format to assign weights to list entries, then selects from them using a fair roll._

## How It Works

You build a list in the ClipBox like this:  
  `apple`  
  `banana 3`  
  `cherry 2`  

This creates a pool with:
- 1 chance to pick apple
- 3 chances to pick banana
- 2 chances to pick cherry

Then you click **Pick**, and one entry is chosen at random according to those weights and placed in the ClipBox.

## Available Actions

**Init PickTool**  
Initializes the `PickTool` object and clears any previous state.  
Called automatically by other PickTool actions if needed. You can also click it directly to reset.

**Clip to List**  
Parses the current ClipBox contents and loads it as a new pick list.  
Existing list (if any) is replaced.

**Pick**  
Randomly selects one item from the current pick list based on weights and copies it to the ClipBox.

**View Lists**  
Displays the active pick list(s) and the computed weights for each entry.  
Useful for debugging or confirming your input was parsed as expected.

**PickTool Help**  
Displays an in-app help popup explaining PickTool usage, formatting rules, and example lists.

## Formatting Tips

- Each line = one entry (default weight is 1)
- Duplicate lines increase weight
- Add a number at the end to set a weight directly
  - e.g., `dragon 10`
- You can mix:  
  `cat`  
  `dog 3`  
  `mouse 1`

**Caveats:**
- `-` and `.` are *not* parsed as part of weights (e.g., `dog -2` is seen as `dog -` with weight 2)
- Input like `3.14` becomes `"3."` with weight 14

## Behind the Scenes

PickTool uses a global `$PickTool` object to store its state.  
It supports multiple lists (though the default flow only uses the most recent one) and stores each with:
- A `map` of entries and their weights
- A `total` for efficient random roll range

You can re-trigger `Init PickTool` at any time to clear lists or reset state.

This module was designed for flexibility with minimal input.  
Great for scripting, creative projects, or wherever you need a touch of chance.
