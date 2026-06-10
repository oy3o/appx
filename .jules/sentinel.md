## 2026-06-10 - Multi-byte Character Bypass in Length and Entropy Checks
**Vulnerability:** Security checks (like minimum length and entropy) were using byte length (`len()`) instead of actual character length (`utf8.RuneCountInString()`), allowing short strings with multi-byte characters (e.g., Chinese) to bypass minimum length checks.
**Learning:** In Go, `len()` returns the number of bytes, not the number of characters (runes). When validating security rules like minimum length or calculating entropy, using `len()` can lead to security bypasses for non-ASCII inputs.
**Prevention:** Always use `utf8.RuneCountInString()` when validating the character length of a string for security purposes to prevent multi-byte characters from circumventing complexity or minimum length rules.
