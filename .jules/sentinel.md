## 2024-06-17 - [Rune Count vs Byte Count for Security Validations]
**Vulnerability:** Minimum password length and entropy calculations were vulnerable to bypass using a smaller number of multi-byte characters, as they used `len()` which returns the byte count instead of character count.
**Learning:** In Go, strings are UTF-8 encoded byte slices. `len(string)` returns the number of bytes, not runes. Multi-byte characters inflate the apparent length, undermining security length and entropy checks.
**Prevention:** Always use `utf8.RuneCountInString(string)` for security-critical length validations and entropy calculations to ensure accurate character counts, preventing multi-byte bypass attacks.
