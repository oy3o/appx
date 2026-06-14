## 2024-05-18 - Optimize string writing in HTTP handlers
**Learning:** Writing string literals to `http.ResponseWriter` via `w.Write([]byte("string"))` causes unnecessary heap allocations because casting a string to a byte slice creates a new copy of the data. Since `http.ResponseWriter` handles strings efficiently when using `io.WriteString`, the latter skips the allocation.
**Action:** Use `io.WriteString(w, "string")` whenever writing string literals directly to `http.ResponseWriter` in Go to avoid heap allocations, particularly in high-frequency endpoints like health checks.
