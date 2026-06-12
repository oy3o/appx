## 2024-06-12 - Fix multi-byte character bypass in secret length and entropy checks
**Vulnerability:** Length and entropy checks used `len(string)`, which counts bytes instead of characters. This allowed a single multi-byte character (like an emoji) to bypass the minimum length requirement.
**Learning:** In Go, `len()` returns the byte count, not the character count. For security validations, always calculate the total rune count.
**Prevention:** Use `utf8.RuneCountInString` for any security validations relying on string length.
