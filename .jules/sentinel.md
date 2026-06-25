## 2024-05-18 - Missing Security Headers
**Vulnerability:** The HTTP service lacks fundamental security headers, such as `Strict-Transport-Security` (HSTS), `X-Content-Type-Options` (nosniff), and `X-Frame-Options` (DENY/SAMEORIGIN), exposing clients to downgrade attacks, MIME-type sniffing, and clickjacking respectively.
**Learning:** Production HTTP services need a defense-in-depth approach at the boundary. While TLS protects transit, the browser needs explicit instructions to enforce secure behavior.
**Prevention:** Automatically inject industry-standard security headers via middleware before the request reaches the business handler, ensuring uniform protection across all endpoints.
