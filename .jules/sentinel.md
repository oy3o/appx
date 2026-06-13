
## 2024-05-18 - [Authentication Bypass via Byte Length Verification]
**Vulnerability:** A minimum password length check and complexity entropy checks could be bypassed by submitting multi-byte characters (like Chinese characters or emojis) because `len(s)` in Go returns the byte count, not the character length.
**Learning:** In Go, string operations inherently use byte slices. Multi-byte utf-8 sequences will inflate the reported length of a string, allowing users to bypass a minimum character count by using fewer characters. Additionally, calculating Shannon entropy on the byte level mathematically overstates the complexity of these passwords.
**Prevention:** Always use `utf8.RuneCountInString` or track manual iterations of `utf8.DecodeRuneInString` when verifying password length requirements or performing security calculations that rely on character counts.
