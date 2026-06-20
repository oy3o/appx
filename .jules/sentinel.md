## 2026-06-20 - Fix Multi-byte Character Bypass in Secret Length Validation
**Vulnerability:** The secret strength checker used `len()` to validate password length and calculate entropy, which returns the byte count instead of the character count.
**Learning:** In Go, multi-byte characters (like emojis or Chinese characters) take up multiple bytes. Using `len()` allows an attacker to bypass length requirements by supplying fewer multi-byte characters.
**Prevention:** Always use `utf8.RuneCountInString()` for security-related length validations and Shannon entropy calculations to ensure accurate rune counts.
