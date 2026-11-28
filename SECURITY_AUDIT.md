# Security review — 2026-11-28

## Verified controls

- Gemini credentials are read from server environment and sent to the provider in a request header; no frontend key configuration exists.
- Security headers include CSP, `X-Content-Type-Options`, `X-Frame-Options`, Referrer-Policy, Permissions-Policy, and Cross-Origin-Resource-Policy.
- Browser API requests are same-origin checked by scheme and host when an Origin header is present.
- Assistant JSON requests require `application/json` and are limited to 12 KiB.
- Assistant and air-quality routes have process-local rate limits.
- Upstream fetches use `AbortSignal.timeout`.
- Static paths are decoded with malformed-encoding handling and resolved under the public directory.
- `.gitignore` excludes `.env`, dependencies, coverage and test artifacts.

## Changes in this release

- Added scheme-aware same-origin validation (host-only comparison previously accepted a different scheme).
- Added explicit JSON content-type enforcement for the assistant endpoint (415 on mismatch).
- Added malformed percent-encoding handling for static paths (400 rather than an unhandled URI error).
- Resolved static paths against the public root and checked the path-separator boundary.
- Replaced unbounded cache growth with expiry cleanup and a 300-entry LRU-style bound.
- Added integration regressions for these request cases.

## Remaining risks / limitations

- Rate limiting and caching are in-memory and reset on restart; they are not shared across instances. The limiter keys on the socket peer address and intentionally does not trust forwarded IP headers.
- Missing Origin headers are permitted for non-browser clients; deployments should retain CSRF-safe application design and avoid adding cookie-authenticated state-changing routes without additional protections.
- Gemini prompt injection cannot be fully prevented by a system prompt. AI output remains untrusted and must not be used as a source of measurements or calculations.
- No dependency audit tool beyond `npm ci`'s built-in audit was separately run; the lockfile currently resolves zero installed packages and npm reported zero vulnerabilities.
- No dedicated secret scanner, DAST scanner, or external penetration test was available/run.
- TLS is expected from the deployment platform/reverse proxy. Trusted proxy configuration is not implemented.

## Test evidence

`test/server.test.js` exercises health, static assets, security headers, invalid assistant payload, fallback, cross-origin rejection, request-size rejection, wrong content type, scheme mismatch, malformed URL encoding, and an encoded traversal attempt.
