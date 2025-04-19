The **Password** action group is more than a set of simple buttons—it’s a modular password generation system that supports:

- Secure passphrase generation (EFF-style)
- Configurable strong password strings
- Dynamic character set customization
- Consistent masking of text using hash-like transformation logic

This group makes use of persistent `$script:` variables to remember your preferences during the session.

> _Note: All outputs are placed in the ClipBox. Use Favorites to preserve any set you create._

## Passphrase Generation

**PassPhrase**  
Generates a multi-word passphrase from the EFF word list (requires `eff_large_wordlist_sans_numbers.txt` in the `/actions` folder).  
If the ClipBox contains a number, that value is used as the word count (max 1024). Default is 6 words.

## Random Password Strings

**PassString**  
Generates a password of mixed character types. Uses current config stored in:  
- `$script:StrongPassSymbols`  
- `$script:StrongPassCaps`  
- `$script:StrongPassLowers`  
- `$script:StrongPassNums`  
If the ClipBox contains a number, that value is used for password length (default is 24).  
Guaranteed to include one character from each defined class if the password is long enough.

**Toggle "Begin w/ Letter"**  
Toggles whether generated PassStrings must start with a letter.

**Show Pass Chars**  
Copies the current character pool (symbols, caps, lowers, nums) to the clipboard.

**Set Pass Chars**  
Splits the current ClipBox content into symbols/caps/lowers/numbers and saves the result as the current character pool.

## Predefined Character Pools

**Default Pass Chars**  
Loads the full 95-character default keyboard set (including space).

**Distinct Pass Chars**  
Loads a curated set of 40 characters that are easily distinguishable.  
*Recommended for long passwords where readability matters.*

**Easy Pass Chars**  
Loads a simplified character set designed to avoid Shift-key use (except for vowels).  
Optimized for mobile or accessibility contexts.

## Masking & Obfuscation

**PassCharMask**  
Applies a consistent, hash-like mask to the current ClipBox text using your configured character pool as a key.  
Supports optional complexity enforcement:
- Guarantees inclusion of at least one uppercase, lowercase, number, and symbol (if the key supports them)
- Produces consistent but non-reversible output

This is ideal for masking sensitive text in a deterministic but secure way. Use it for:
- Generating consistent fake data across test logs
- Sanitizing sensitive values (e.g., usernames or tokens) in logs or datasets
- Creating a strong, policy-compliant password from an easy-to-remember input

> _Tip: You can use the text of your favorite book as a key—just remove whitespace for best results._

## Behind the Scenes

This module uses persistent variables to manage state, including:
- `$script:StrongPassLength`
- `$script:StrongPassBeginLetter`
- Wordlists and character sets loaded only once per session
