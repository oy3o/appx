## 2024-05-24 - [Bypass of password length limits via multi-byte characters]
**Vulnerability:** Minimum length constraints for secrets were using `len()`, which calculates byte count rather than character count, allowing multi-byte character strings to bypass length limits.
**Learning:** In Go, `len()` returns the byte count. For security-related validations like password minimum length checks, multi-byte characters can artificially inflate the byte count and bypass complexity rules if rune counts aren't used.
**Prevention:** Always calculate the total rune count (e.g., using `utf8.RuneCountInString`) instead of `len()` for string length validation to prevent multi-byte characters from bypassing limits.
