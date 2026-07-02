## 2024-07-02 - [Go String Length Validation Bypass]
**Vulnerability:** Multi-byte characters bypassing password minimum length and entropy checks due to the use of len() which counts bytes instead of characters.
**Learning:** In Go, len() returns the byte count, not the character count. A user can use emojis or other multi-byte UTF-8 characters to bypass complexity rules (e.g., a1😀😀 evaluates to 10 bytes but is only 4 characters).
**Prevention:** For security-related validations like minimum length checks or Shannon entropy calculations, always calculate the total rune count (e.g., using utf8.RuneCountInString) to prevent multi-byte characters from bypassing complexity rules.
