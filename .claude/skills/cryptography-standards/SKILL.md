---
name: cryptography-standards
description: Use when writing or reviewing code that encrypts, signs, hashes, or generates random values — algorithm/key-size choice, IV/nonce handling, secure randomness. Trigger whenever the user implements encryption, signing, token/ID generation, or reviews code for cryptographic weaknesses. For password hashing specifically, see authentication-session-security-standards §1.
---

# Cryptography Standards

For password hashing specifically, see `/.claude/skills/authentication-session-security-standards/SKILL.md` §1 — this file covers general-purpose encryption, signing, and randomness.

## 1. Don't Write Custom Cryptography

Never design a custom encryption scheme, hashing construction, or "obfuscation" and rely on it for security — use well-reviewed library implementations (JCA/JCE providers, Bouncy Castle, Google Tink) instead. A custom scheme that "looks encrypted" is not evidence it resists a real attacker; cryptography is one of the few areas where "I don't understand exactly why this library's approach is right" is still safer than a bespoke approach you fully understand.

## 2. Secure Randomness

```java
// ❌ java.util.Random is a predictable PRNG — fine for game logic, wrong for
// anything security-sensitive (an attacker who observes some outputs can predict others)
String resetToken = String.valueOf(new Random().nextLong());

// ✅ SecureRandom for anything security-sensitive
SecureRandom secureRandom = new SecureRandom();
byte[] tokenBytes = new byte[32];
secureRandom.nextBytes(tokenBytes);
String resetToken = Base64.getUrlEncoder().withoutPadding().encodeToString(tokenBytes);
```

Use `SecureRandom`, never `java.util.Random` or `Math.random()`, for: password-reset tokens, email-verification codes, MFA codes, session/API-key identifiers, or any other value where predictability lets an attacker guess or brute-force it. Size the random value generously (e.g. 256 bits for tokens) — a "6-digit code" is fine for a rate-limited, short-lived MFA prompt, but not for a long-lived, unthrottled token.

## 3. Symmetric Encryption

```java
// ❌ ECB mode — identical plaintext blocks produce identical ciphertext blocks,
// leaking structure (the classic "ECB penguin" problem)
Cipher.getInstance("AES/ECB/PKCS5Padding");

// ❌ Static or reused IV/nonce with a mode that requires uniqueness — destroys
// the security guarantee, and for GCM specifically, nonce reuse can leak the key
Cipher.getInstance("AES/GCM/NoPadding"); // then reusing the same IV across encryptions

// ✅ AES-GCM (authenticated encryption) with a freshly random IV per encryption
byte[] iv = new byte[12];
new SecureRandom().nextBytes(iv);
Cipher cipher = Cipher.getInstance("AES/GCM/NoPadding");
cipher.init(Cipher.ENCRYPT_MODE, key, new GCMParameterSpec(128, iv));
```

Prefer AES-GCM (authenticated encryption — provides both confidentiality and integrity in one primitive) over AES-CBC/ECB. Never reuse an IV/nonce with the same key. Store the IV alongside the ciphertext (it doesn't need to be secret, just unique).

## 4. Key Management

- Never hard-code encryption/signing keys in source, config files committed to git, or container images — same rule as any secret (`/.claude/skills/architecture-security-review/SKILL.md` §3).
- Use a minimum key size appropriate to the algorithm (AES-256, RSA ≥ 2048 bits — 3072/4096 for longer-lived keys, EC keys on curves like P-256/Ed25519).
- Define a key rotation process — a key that's never rotated stays exposed indefinitely if ever compromised, and a system with no rotation *mechanism* can't respond to a compromise even when one is discovered.
- Separate keys by purpose (a key used for encrypting data at rest shouldn't also be the JWT signing key) — a compromise of one shouldn't automatically compromise the other.

## 5. Algorithm Selection

Don't flag an algorithm as weak just because it's unfamiliar — verify it's actually inappropriate for the use case:

| Purpose | Prefer | Avoid |
|---|---|---|
| Symmetric encryption | AES-GCM | DES, 3DES, AES-ECB |
| Password hashing | bcrypt, Argon2 | MD5, SHA-1, SHA-256 alone (too fast) |
| General-purpose hashing (non-password, e.g. checksums) | SHA-256/SHA-3 | MD5, SHA-1 (collision-broken) |
| Digital signatures | RSA-PSS, ECDSA (P-256+), EdDSA | Weak/short RSA keys, MD5/SHA-1-based signatures |
| TLS | TLS 1.2+ (prefer 1.3) | TLS 1.0/1.1, SSLv3 |

## 6. Data in Transit

Enforce TLS for all network communication carrying sensitive data — internal service-to-service traffic included, not just the public-facing edge (`/.claude/skills/architecture-security-review/SKILL.md` §1, Boundary 2). Verify certificate validation isn't disabled anywhere in HTTP client configuration (a common "fix" for a local dev cert problem that accidentally ships to production and disables verification entirely).
