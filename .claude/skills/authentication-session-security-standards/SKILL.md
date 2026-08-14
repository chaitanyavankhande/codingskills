---
name: authentication-session-security-standards
description: Use when writing or reviewing login, session, token, cookie, or OAuth/OIDC code — password hashing, brute-force/enumeration protection, MFA, session fixation, JWT validation, cookie flags, security headers, OAuth/OIDC flow security. Trigger whenever the user implements or reviews authentication, login, logout, password reset, session handling, JWT issuance/validation, or an OAuth/OIDC integration.
---

# Authentication & Session Security Standards

For the design-level view (identity provider choice, RBAC/ABAC model, token lifecycle policy), see `/.claude/skills/architecture-security-review/SKILL.md` §2 — this file covers implementation-level correctness. For general injection/access-control vulnerability classes, see `/.claude/skills/backend-security-review/SKILL.md`.

## 1. Password Handling

```java
// ❌ Reversible or weak hashing
String hash = DigestUtils.md5Hex(password); // fast hash, crackable at scale, no salt

// ✅ Adaptive, salted hashing via Spring Security's provided encoder
@Bean
PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder(); // or Argon2PasswordEncoder for new systems
}
```

Never store plaintext or reversibly-encrypted passwords. Use `BCryptPasswordEncoder` or `Argon2PasswordEncoder`, never a fast general-purpose hash (MD5, SHA-256 alone) — those are designed to be fast, which is exactly wrong for password hashing. Confirm the encoder is actually wired into `AuthenticationProvider`/`UserDetailsService`, not just present as an unused bean.

## 2. Brute Force and Enumeration Protection

- Rate-limit and/or lock out after repeated failed login attempts, scoped per-account and per-IP (a per-IP-only limit doesn't stop distributed credential stuffing; per-account-only doesn't stop a single attacker rotating IPs).
- Return the **same response** (timing and message) for "user doesn't exist" and "wrong password" on login — a different response for each is a username enumeration oracle.
- Apply the same non-distinguishing response to password-reset and registration flows ("if that email exists, we sent a link" regardless of whether it actually does).

## 3. Session Management

- **Session fixation:** regenerate the session ID on privilege change (login, especially) — Spring Security's `sessionFixation().migrateSession()` (the default) handles this; confirm it hasn't been overridden to `none`.
- **Session invalidation:** logout must actually invalidate the server-side session, not just clear a client-side cookie — confirm `SecurityContextLogoutHandler`/session invalidation runs.
- **Concurrent session policy:** decide deliberately whether multiple concurrent sessions per user are allowed; if not, enforce via `maximumSessions(1)`.
- **Deactivation:** when an account is disabled/deleted, existing sessions and outstanding tokens should stop working promptly, not silently remain valid until natural expiry.
- **Remember-me:** if used, the persistent token must be a securely random, hashed-at-rest, single-use-per-login value — not a predictable or reversible encoding of the username.

## 4. Cookie Security

Every session/auth-related cookie needs these flags set deliberately, not left at framework defaults without checking:

| Flag | Purpose |
|---|---|
| `Secure` | Never sent over plain HTTP |
| `HttpOnly` | Not readable via `document.cookie` — blocks token exfiltration via XSS (`/.claude/skills/frontend-security-review/SKILL.md` §3) |
| `SameSite=Strict` or `Lax` | Not automatically attached to cross-site requests — primary CSRF mitigation (`/.claude/skills/backend-security-review/SKILL.md` §12) |
| `Domain` / `Path` | Scoped as narrowly as the use case allows — an overly broad `Domain` leaks the cookie to sibling subdomains |
| `Expiration` | Session cookies expire with the session; persistent cookies (remember-me) have an explicit, bounded lifetime |

```java
ResponseCookie cookie = ResponseCookie.from("session", token)
    .httpOnly(true)
    .secure(true)
    .sameSite("Strict")
    .path("/")
    .maxAge(Duration.ofHours(1))
    .build();
```

## 5. Security Headers (Spring Security Configuration)

Set deliberately, not left at whatever the framework/proxy defaults to — see `/.claude/skills/frontend-security-review/SKILL.md` §8 for why these matter from the browser's side:

```java
http.headers(headers -> headers
    .contentSecurityPolicy(csp -> csp.policyDirectives("default-src 'self'"))
    .httpStrictTransportSecurity(hsts -> hsts.includeSubDomains(true).maxAgeInSeconds(31536000))
    .frameOptions(frame -> frame.deny())
    .contentTypeOptions(Customizer.withDefaults()) // X-Content-Type-Options: nosniff
    .referrerPolicy(policy -> policy.policy(ReferrerPolicy.STRICT_ORIGIN_WHEN_CROSS_ORIGIN))
);
```

Don't require every header on every response by rote — a machine-to-machine JSON API that's never rendered by a browser has a different calculus than a page the browser directly renders. Confirm intent rather than flagging absence automatically.

## 6. JWT / Token Security

Do not treat JWT usage itself as a finding — audit the validation logic specifically:

```java
// ❌ Missing/weak checks — accepts unsigned tokens, ignores expiration, trusts any issuer
JwtParser parser = Jwts.parserBuilder().build();

// ✅ Explicit algorithm, signature key, issuer, audience, and expiration all enforced
JwtParser parser = Jwts.parserBuilder()
    .setSigningKey(publicKey)
    .requireIssuer(expectedIssuer)
    .requireAudience(expectedAudience)
    .build(); // rejects unsigned ("alg: none"), expired, wrong-issuer, wrong-audience tokens
```

Check specifically for these dangerous assumptions:

```text
alg from the token header is trusted (attacker sets "alg: none" or switches RS256→HS256,
    signing with the public key as an HMAC secret)          → pin the expected algorithm explicitly
expired token still accepted                                 → verify exp
token issued by the wrong issuer accepted                    → verify iss
token intended for a different audience accepted              → verify aud
a role/claim inside the JWT is trusted for authorization
    without also verifying the subject may act on this
    specific resource                                         → see IDOR, /.claude/skills/backend-security-review/SKILL.md §6
no revocation path for a compromised/logged-out token          → short expiry + refresh-token rotation,
                                                                  or a server-side denylist for the rare
                                                                  cases that need immediate revocation
```

Store tokens client-side per `/.claude/skills/frontend-security-review/SKILL.md` §3 (httpOnly cookie preferred over `localStorage`). Rotate refresh tokens on use (detect reuse of an already-rotated refresh token as a signal of theft).

## 7. Multi-Factor Authentication

Where MFA is implemented, verify: the second factor is actually required (not bypassable by omitting the parameter), verification codes are single-use and short-lived, and codes are generated with a cryptographically secure random source (`/.claude/skills/cryptography-standards/SKILL.md` §2) rather than a predictable sequence.

## 8. OAuth / OIDC Flow Security

- **Redirect URI validation:** the authorization server must validate the `redirect_uri` against an exact, pre-registered allow-list — not a prefix/substring match, which an attacker can bypass with a crafted path.
- **State parameter:** required and validated on callback — prevents CSRF against the OAuth flow itself.
- **Nonce (OIDC):** required and validated for ID tokens — prevents replay of a stolen ID token.
- **PKCE:** required for public clients (SPAs, mobile) — prevents authorization-code interception/injection attacks.
- **Token audience/issuer:** validate on every token received from the provider, same as §6.
- **Authorization code reuse:** the authorization server must reject a code that's already been exchanged — a reused code accepted again indicates a replay vulnerability.
- **Account linking:** if the app links an OAuth identity to an existing account (e.g. by matching email), verify the email is actually confirmed by the provider — an unverified email claim can let an attacker link to/take over an arbitrary existing account.

Do not assume using a standard, well-known provider (Google, Auth0, Okta) automatically makes the *application's* integration of it secure — the flow above is implemented in application code and is where most real-world OAuth vulnerabilities actually live.
