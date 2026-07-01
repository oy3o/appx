## 2026-07-01 - Go String Length Security Pitfall
**Vulnerability:** Using `len()` for password length validation allows multi-byte characters to artificially bypass security requirements.
**Learning:** In Go, `len()` returns the byte count, not the character count. Relying on `len()` for minimum length checks allows attackers to use short sequences of multi-byte characters to meet the criteria.
**Prevention:** Always use `utf8.RuneCountInString()` for security-related string length validations.
