## 2024-05-18 - Multi-byte string length validation bypass
**Vulnerability:** Weak credential validation allowed short passwords containing multi-byte characters (like Chinese or emojis) to pass length and entropy checks because `len()` checks byte length instead of character length.
**Learning:** In Go, `len(string)` returns the number of bytes, not runes. This causes strings with multi-byte characters to incorrectly bypass minimum length checks and artificially inflate Shannon entropy calculations.
**Prevention:** Always use `utf8.RuneCountInString()` or a custom rune counting loop for security-related validations involving string length or entropy calculations to ensure accurate checks across all character sets.
