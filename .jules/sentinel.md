## 2026-06-16 - [Fix multi-byte character bypass in password strength checking]
**Vulnerability:** Length checks and Shannon entropy calculations used `len()` which evaluates byte length, allowing short passwords with multi-byte characters (like emojis or Chinese characters) to bypass minimum length and complexity rules.
**Learning:** In Go, `len(string)` returns the byte count, not the character count. Security validations relying on string lengths must be character-aware to avoid bypasses, especially when dealing with non-ASCII inputs.
**Prevention:** Always use `utf8.RuneCountInString` or compute total runes manually during iteration for security-related length and entropy checks to prevent multi-byte character bypasses.
