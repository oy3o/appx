## 2024-06-30 - Multi-byte Character Validation Bypass
**Vulnerability:** Minimum length and entropy checks for secrets used byte count (`len()`) instead of character count, allowing short secrets with multi-byte characters to bypass validation.
**Learning:** In Go, `len()` returns the byte count, not the character count. This can lead to security bypasses when calculating lengths or entropy for strings containing non-ASCII characters.
**Prevention:** Always use `utf8.RuneCountInString()` for security-related string length validations and entropy calculations.
