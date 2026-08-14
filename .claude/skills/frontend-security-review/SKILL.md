---
name: frontend-security-review
description: Use when reviewing React/TypeScript frontend code for security vulnerabilities — XSS, prototype pollution, insecure token storage, CSRF, dependency risks, exposed secrets. Trigger whenever the user asks for a security review of frontend/client-side code.
---

# Frontend Security Review (TypeScript / React)

Prerequisite: read `/.claude/skills/security-review-overview/SKILL.md` first for the OWASP baseline, severity classification, and CWE referencing format. This file covers vulnerability classes specific to React/TypeScript client-side code.

## 1. Cross-Site Scripting (XSS) — CWE-79

React escapes text content by default — most XSS risk here comes from deliberately opting out of that protection.

```tsx
// ❌ Renders raw HTML — if `comment.body` contains user input, this is stored/reflected XSS
<div dangerouslySetInnerHTML={{ __html: comment.body }} />

// ✅ Default JSX text rendering escapes automatically — prefer this whenever possible
<div>{comment.body}</div>

// ✅ If raw HTML rendering is a genuine requirement (e.g. rich text), sanitize first
import DOMPurify from 'dompurify';
<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(comment.body) }} />
```

Also check for:
- `href` values built from user input without validating scheme (`javascript:` URLs) — validate/allow-list the URL scheme before rendering as a link.
- Any use of `eval()`, `new Function()`, or `setTimeout(stringArg)` with data that traces back to user input.

## 2. Prototype Pollution — CWE-1321

```ts
// ❌ Merging untrusted JSON directly into an object without guarding __proto__/constructor
function merge(target: any, source: any) {
  for (const key in source) target[key] = source[key]; // attacker can set __proto__
}

// ✅ Use a well-maintained, patched merge utility (recent lodash, structuredClone
// for plain data), or explicitly guard dangerous keys
const DANGEROUS_KEYS = ['__proto__', 'constructor', 'prototype'];
function safeMerge(target: any, source: any) {
  for (const key of Object.keys(source)) {
    if (DANGEROUS_KEYS.includes(key)) continue;
    target[key] = source[key];
  }
}
```

Most real-world exposure here comes from vulnerable versions of deep-merge/deep-clone libraries — check §5 (dependency risks) rather than assuming hand-rolled merge code is the only source.

## 3. Insecure Token Storage — CWE-522

```ts
// ❌ JWT/access token in localStorage — readable by any script on the page,
// including one injected via a successful XSS elsewhere
localStorage.setItem('accessToken', token);

// ✅ Preferred: httpOnly, Secure, SameSite cookie set by the server —
// inaccessible to JavaScript entirely, so an XSS bug can't exfiltrate it
// (server sets this via Set-Cookie; nothing to do client-side)
```

If the architecture requires client-readable tokens (e.g. short-lived access token used directly by JS for an API call), keep it short-lived, keep the long-lived refresh token in an httpOnly cookie, and treat any XSS finding as immediately Critical severity given the token exposure it enables.

## 4. CSRF — CWE-352

If using cookie-based auth, CSRF protection is required — a browser will happily attach cookies to a cross-site request.

```ts
// ✅ Send the CSRF token the server issued, alongside the cookie, on state-changing requests
fetch('/api/orders', {
  method: 'POST',
  headers: { 'X-CSRF-Token': csrfToken },
  credentials: 'include',
});
```

Note: this is largely mitigated already if cookies are set with `SameSite=Strict` or `Lax` — check what the backend actually sets (`/.claude/skills/architecture-security-review/SKILL.md` covers the server-side half of this) rather than assuming the frontend alone can fix it.

## 5. Dependency Risks (npm supply chain)

- Run `npm audit` (or equivalent) in CI, same discipline as backend dependency scanning (`/.claude/skills/backend-security-review/SKILL.md` §9).
- Be wary of newly-published or low-download-count packages, especially for anything handling auth, crypto, or data sanitization — prefer established, actively maintained libraries.
- Lockfiles (`package-lock.json`/`pnpm-lock.yaml`) must be committed — floating versions on install make builds non-reproducible and open the door to a compromised transitive dependency being pulled in silently.
- **Dependency confusion / typosquatting** (same class of attack as `/.claude/skills/backend-security-review/SKILL.md` §9's npm-side equivalent): an internal/scoped package name that isn't actually reserved on the public npm registry can be squatted by an attacker and pulled in instead of the intended internal package. Use a scoped, reserved namespace (`@company/*`) for internal packages and confirm the registry configuration doesn't silently fall back to the public registry for that scope. Treat a package's `postinstall`/`preinstall` script as executable code review, not a formality — it runs automatically on every `npm install`, including in CI.

## 6. Secrets in Client Bundle

```ts
// ❌ Any string in frontend source ships to every visitor's browser, readable
// in plain text via browser devtools — this is not a secret once built
const STRIPE_SECRET_KEY = 'sk_live_...';

// ✅ Only ever ship publishable/public keys client-side. Secret keys stay
// server-side, called from the backend, never bundled into frontend code.
const STRIPE_PUBLISHABLE_KEY = 'pk_live_...';
```

Anything prefixed for client exposure by the build tool (e.g. `VITE_*`, `NEXT_PUBLIC_*`) is, by definition, public — treat env vars with those prefixes as never-secret by convention, and flag any secret-looking value using one of those prefixes as a finding.

## 7. Open Redirect

```tsx
// ❌ Redirects to whatever the query param says — usable for phishing
const redirectUrl = new URLSearchParams(location.search).get('redirect');
window.location.href = redirectUrl;

// ✅ Validate against an allow-list of known internal paths
if (redirectUrl && redirectUrl.startsWith('/')) {
  window.location.href = redirectUrl;
}
```

## 8. Clickjacking & Security Headers

These are primarily server-set headers, but flag their absence during a frontend review since the frontend is what they protect — see `/.claude/skills/authentication-session-security-standards/SKILL.md` §5 for how to configure them in Spring Security:
- `X-Frame-Options: DENY` or `Content-Security-Policy: frame-ancestors 'none'` — prevents the app being embedded in a malicious iframe.
- A defined CSP restricting script sources reduces XSS impact even if an injection point is missed elsewhere — check whether one exists at all.
- `Strict-Transport-Security` — prevents downgrade to plain HTTP after the first HTTPS visit.
- `X-Content-Type-Options: nosniff` — stops the browser guessing a response's MIME type, which prevents some content-sniffing-based XSS.
- `Referrer-Policy` — prevents sensitive URL paths/query params leaking to third parties via the `Referer` header on outbound links.

Don't require every header on every response by rote — weigh whether the response is actually browser-rendered.

## 9. `postMessage` Handling (if iframes are used)

```ts
// ❌ Accepts messages from any origin
window.addEventListener('message', (event) => {
  handleMessage(event.data);
});

// ✅ Verify the origin before trusting the message
window.addEventListener('message', (event) => {
  if (event.origin !== 'https://trusted-partner.example.com') return;
  handleMessage(event.data);
});
```

## 10. Never Trust Client-Side Validation Alone

Form validation, disabled buttons, and role-based UI hiding are UX conveniences, not security controls. Every check that matters (permissions, pricing, ownership) must be re-enforced server-side — confirm the corresponding backend check actually exists rather than assuming client-side validation is sufficient on its own.
