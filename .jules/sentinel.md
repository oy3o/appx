## 2024-05-15 - Fix Multibyte Character Length Validation Bypass
**Vulnerability:** Length checks and entropy calculations for sensitive strings used `len(string)`, which returns byte count rather than character count in Go. This allowed short strings with multi-byte characters to bypass minimum length requirements.
**Learning:** Go's `len()` function can be deceiving when validating password complexity or length, especially with Unicode characters.
**Prevention:** Always use `utf8.RuneCountInString()` when validating the visual length of a string for security purposes.
