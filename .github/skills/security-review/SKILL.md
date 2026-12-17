---
name: security-review
description: Security review of code changes covering injection, authentication and authorization, secrets handling, input validation, data exposure, dependencies, and insecure configuration. Use when a change touches auth, user input, database or file access, network requests, secrets, or dependencies, or when the user asks for a security review.
---

# Security Review

Report findings without editing files. When used by a review agent, follow its
output format and impact-based severity scheme. Otherwise, include the file and
line, problem, impact, and concrete fix, and state what you could not verify.

## Checklist

**Input and output handling**

- Is all untrusted input validated and sanitized at the boundary?
- Are SQL, NoSQL, shell, LDAP, and template queries parameterized or escaped?
- Is user input ever rendered as HTML, or passed to `eval`, `innerHTML`, or dynamic imports without sanitization?
- Are file paths built from user input checked for path traversal?
- Are redirects and URLs from user input validated against an allowlist (open redirect, SSRF)?

**Authentication and authorization**

- Does every protected endpoint or action check authorization, not just authentication?
- Is authorization checked on the server, not only in the UI?
- Are object-level checks in place (users can only access their own resources, IDOR)?
- Are sessions, tokens, and cookies handled securely (expiry, `HttpOnly`, `Secure`, `SameSite`)?
- Are passwords hashed with a modern algorithm, and are secrets compared in constant time?

**Secrets and sensitive data**

- Are there hardcoded credentials, API keys, or tokens in code, tests, or config?
- Are secrets read from environment or a secret store?
- Are sensitive values logged, returned in error messages, or stored in plaintext?
- Is PII minimized in logs and responses?

**Cryptography and transport**

- Are standard libraries used instead of custom crypto?
- Is TLS enforced for external calls, and is certificate verification left enabled?
- Are random values for security purposes generated with a cryptographic RNG?

**Dependencies and configuration**

- Do new dependencies look maintained and necessary? Flag known-vulnerable versions if you can identify them.
- Are debug modes, verbose errors, permissive CORS, or wildcard permissions introduced?
- Are security headers and CSP unchanged or strengthened, not weakened?

**Other**

- Are rate limiting and brute-force protections present on login, reset, and similar flows?
- Could the change enable denial of service through unbounded input, recursion, or expensive operations?

## Severity guidance

- **Blocker**: exploitable issues such as injection, auth bypass, exposed secrets, or sensitive data leakage.
- **Major**: weak defaults, missing validation with limited exposure, or missing rate limiting.
- **Minor**: hardening suggestions and defense-in-depth.

Describe how an attacker could exploit each finding so the author understands the risk. Don't claim a vulnerability is exploitable unless the code supports that.
