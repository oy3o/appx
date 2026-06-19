
## 2025-01-30 - Multi-Byte Length Bypass in Security Checks
**Vulnerability:** Security checks (password minimum length and Shannon entropy calculation) used `len(s)` which counts bytes instead of characters. A 3-character Chinese string (9 bytes) could bypass an 8-character length limit.
**Learning:** In Go, strings are UTF-8 encoded byte slices. Standard `len()` returns byte count, which allows multi-byte strings to appear longer than their actual character count to validation logic.
**Prevention:** Always use `utf8.RuneCountInString()` for security-related length validations, complexity rules, and entropy calculations to accurately measure character count.
