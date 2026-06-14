## 2024-05-15 - Multi-byte character bypass in password checks
**Vulnerability:** Length and entropy checks for passwords used `len()` which returns byte count instead of rune count. This allowed users to bypass the minimum length requirement using multi-byte emojis (e.g. `ab😀😀` has 10 bytes but only 4 characters).
**Learning:** Go treats strings as read-only slices of bytes, meaning `len()` counts bytes, not characters. Unicode characters can take up to 4 bytes each, creating a severe vulnerability in security validations relying on `len()`.
**Prevention:** Always use `utf8.RuneCountInString()` when validating the physical character length of strings for security constraints (like password policies or Shannon entropy).
