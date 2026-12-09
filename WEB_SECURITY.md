# WEB_SECURITY.md — Application Hardening & OWASP Defense Checklist

> **AGENT INSTRUCTION:** Security is non-negotiable. Apply defense-in-depth across forms, API routes, third-party scripts, and HTTP headers before marking Phase 5 complete.

## 1. Input Validation, XSS & Injection Prevention
- **Zero Unsanitized HTML:** Never use `dangerouslySetInnerHTML` unless sanitized first with `DOMPurify`.
- **Schema Validation Everywhere:** Validate and coerce all form inputs, URL query params, and API payloads on both client and server using **Zod** (or Valibot). Reject unexpected fields (`strict()`).
- **Parameterized Queries Only:** Never concatenate user input into SQL, NoSQL, or shell strings.

## 2. Secrets & Environment Hygiene
- **Zero Hardcoded Credentials:** Never commit API keys, database URIs, JWT secrets, or webhook tokens in source files.
- **Client Bundle Boundary:** Only expose non-sensitive public keys via `NEXT_PUBLIC_*` / `VITE_*`. Keep all private keys strictly in server-only runtime variables and verify `.env*` is listed in `.gitignore`.

## 3. HTTP Security Headers & CORS
Configure strict response headers (via `next.config` / middleware / edge server):
- `Content-Security-Policy (CSP)`: Restrict `script-src`, `style-src`, `img-src`, and `connect-src` strictly to trusted domains (self + required CDNs/APIs).
- `Strict-Transport-Security (HSTS)`: `max-age=63072000; includeSubDomains; preload`
- `X-Content-Type-Options`: `nosniff`
- `X-Frame-Options`: `DENY` (or `SAMEORIGIN` if embedding is required)
- `Referrer-Policy`: `strict-origin-when-cross-origin`
- `Permissions-Policy`: Disable unused hardware APIs (`camera=(), microphone=(), geolocation=()`).

## 4. Auth, Rate Limiting & Dependency Safety
- **CSRF & Cookies:** Store session tokens in `HttpOnly`, `Secure`, `SameSite=Lax` (or `Strict`) cookies—never in `localStorage`.
- **Abuse Protection:** Apply IP/token rate limiting and honeypot/bot verification on public contact, waitlist, and auth endpoints.
- **External Links:** Every anchor tag with `target="_blank"` must include `rel="noopener noreferrer"`.
