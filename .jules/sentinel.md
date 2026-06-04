## 2025-02-23 - Inaccurate Entropy Calculation for Multi-Byte Strings
**Vulnerability:** The Shannon entropy calculation for secret strings (used to evaluate password strength) used the byte length `len(s)` instead of the rune count `utf8.RuneCountInString` as the total length denominator.
**Learning:** For multi-byte strings (like Unicode passwords), `len(s)` overestimates the length, which artificially lowers the calculated entropy value and could potentially flag strong passwords as weak, or vice versa, leading to incorrect security enforcement.
**Prevention:** Always use a total rune counter or `utf8.RuneCountInString` when calculating probabilities or character distributions for strings that may contain multi-byte characters in Go.
