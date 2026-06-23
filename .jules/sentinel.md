## 2026-06-23 - Fix password length check vulnerability
**Vulnerability:** Multi-byte characters (like Chinese or emojis) use multiple bytes. Using `len()` bypasses the minimum length and entropy checks as it returns the byte count.
**Learning:** In Go, `len()` returns the byte count, not the character count, which allows short multi-byte passwords to satisfy length rules.
**Prevention:** Always use `utf8.RuneCountInString()` for security-related length validations instead of `len()`.
