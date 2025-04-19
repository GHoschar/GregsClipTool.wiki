The **Hash Actions** group generates cryptographic hashes from the current ClipBox content.

All output is plain hex (no hyphens), using UTF-8 encoding for input text.

> _These Actions are useful for verifying content integrity, generating deterministic IDs, or prepping values for APIs and stored keys._

## Available Hash Actions

**MD5**  
Generates an MD5 hash.  
Fast, compact, and still widely used for legacy systems and quick equality checks.

**RIPEMD160**  
Generates a RIPEMD-160 hash.  
Less common, but supported natively in .NET for niche use cases.

**SHA1**  
Generates a SHA-1 hash.  
Deprecated for security purposes in most contexts, but still useful for checksums and archival tasks.

**SHA256**  
Generates a SHA-256 hash.  
A secure and widely recommended option for modern systems.

**SHA384**  
Generates a SHA-384 hash.  
Strikes a balance between speed and strength for some security-sensitive workflows.

**SHA512**  
Generates a SHA-512 hash.  
The strongest output length supported natively, useful for maximum entropy hashing.

> _All hash outputs are stripped of their default hyphen separators for easier use in APIs and matching formats._
