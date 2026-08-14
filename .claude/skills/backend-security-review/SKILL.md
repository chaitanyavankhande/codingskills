---
name: backend-security-review
description: Use when reviewing Java/Kotlin/Groovy or Spring Boot backend code for security vulnerabilities — insecure deserialization, SpEL injection, actuator exposure, Spring Security misconfiguration, SQL/LDAP/command/template injection, CSRF, path traversal, file upload/download, log injection, open redirect, ReDoS, SSRF, HTTP parameter pollution, unsafe consumption of third-party API/webhook responses, dependency CVEs. Trigger whenever the user asks for a security review of backend/API code.
---

# Backend Security Review (Java / Kotlin / Groovy / Spring)

Prerequisite: read `/.claude/skills/security-review-overview/SKILL.md` first for the OWASP baseline, severity classification, and CWE referencing format. This file covers vulnerability classes specific to the Spring Boot/JVM stack.

## 1. SQL / JPQL Injection (CWE-89)

```java
// ❌ String concatenation — injectable
String jpql = "SELECT u FROM User u WHERE u.email = '" + email + "'";
entityManager.createQuery(jpql).getResultList();

// ✅ Parameterized query
entityManager.createQuery("SELECT u FROM User u WHERE u.email = :email")
    .setParameter("email", email)
    .getResultList();
```

Applies equally to native queries (`@Query(nativeQuery = true)`) and `JdbcTemplate` — always use `?`/named parameters, never string-build SQL from request input. `Specification`/`Criteria` API and Spring Data derived queries are safe by construction.

## 2. SpEL Injection (CWE-94)

Spring Expression Language evaluates strings as code — if user input reaches a SpEL context, it's remote code execution, not just data exposure.

```java
// ❌ User input flows into a SpEL-evaluated context
@PreAuthorize("#userId == authentication.principal.id or " + userSuppliedCondition)

// ✅ Never build SpEL expressions from user input. Keep expressions static,
// pass data as method arguments instead.
@PreAuthorize("#userId == authentication.principal.id")
```

Also watch for `SpelExpressionParser().parseExpression(userInput)` used anywhere for "dynamic rules" — this is the same class of risk as `eval()`. If dynamic evaluation is a genuine requirement, use a restricted `SimpleEvaluationContext`, never the full `StandardEvaluationContext`, and never with unsanitized input.

## 3. Insecure Deserialization (CWE-502)

```java
// ❌ Java native deserialization of untrusted input — classic RCE vector
ObjectInputStream ois = new ObjectInputStream(untrustedInputStream);
ois.readObject();

// ✅ Don't deserialize untrusted data with native Java serialization at all.
// For JSON, restrict Jackson polymorphic deserialization:
@JsonTypeInfo(use = JsonTypeInfo.Id.NAME) // not CLASS — avoid arbitrary class instantiation
```

If Jackson polymorphic typing (`@JsonTypeInfo(use = Id.CLASS)`) is unavoidable, use a strict allow-list `PolymorphicTypeValidator` — never accept an attacker-controlled class name unchecked.

The same class of risk applies to any format, not just Java-native serialization: SnakeYAML's default `Constructor` can instantiate arbitrary types from YAML content (use `SafeConstructor`/`new Yaml(new SafeConstructor())`), and XML deserialization via XStream/JAXB has had comparable arbitrary-type-instantiation CVEs — check the library version and configuration, not just "is YAML/XML used."

## 4. Actuator Endpoint Exposure

Spring Boot Actuator endpoints (`/actuator/env`, `/actuator/heapdump`, `/actuator/beans`) can leak configuration, environment variables (including secrets), and full heap dumps if left open.

```yaml
# ❌ Exposes everything, no auth
management.endpoints.web.exposure.include: "*"

# ✅ Expose only what's needed, and secure it
management.endpoints.web.exposure.include: health,info
management.endpoint.health.show-details: when-authorized
```

`/actuator/health` and `/actuator/info` are typically safe to expose publicly for load-balancer checks; anything beyond that (`env`, `heapdump`, `beans`, `mappings`) should require authentication or be firewalled entirely from public access.

## 5. Spring Security Misconfiguration

Common findings:

```java
// ❌ Disables CSRF globally without justification — dangerous for
// browser-session-based auth flows (fine ONLY for stateless token-based APIs)
http.csrf(csrf -> csrf.disable());

// ❌ Overly broad permitAll — check every permitAll for actual intent
http.authorizeHttpRequests(auth -> auth
    .requestMatchers("/api/**").permitAll()  // did they mean to open the whole API?
);

// ✅ Explicit, minimal permitAll surface, CSRF handled deliberately
http.authorizeHttpRequests(auth -> auth
    .requestMatchers("/api/public/**").permitAll()
    .anyRequest().authenticated()
);
```

Also check: CORS configuration (`allowedOrigins("*")` combined with `allowCredentials(true)` is invalid and a red flag if present), and that method-level `@PreAuthorize`/`@Secured` checks actually exist on sensitive endpoints — not just relying on URL-pattern-based rules that a new controller could accidentally bypass.

```java
// ❌ Looks like it validates origins, but reflecting the request's Origin back
// unconditionally is functionally identical to allowedOrigins("*") + credentials —
// a literal-"*" check alone won't catch this pattern
@Bean
CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration config = new CorsConfiguration();
    config.setAllowedOriginPatterns(List.of("*")); // reflects any Origin sent
    config.setAllowCredentials(true);
    ...
}

// ✅ Explicit allow-list, not a pattern that matches everything
config.setAllowedOrigins(List.of("https://app.example.com", "https://admin.example.com"));
config.setAllowCredentials(true);
```

`allowedOriginPatterns` (or hand-rolled code that reflects the `Origin` header into `Access-Control-Allow-Origin`) is the pattern to specifically look for — it doesn't contain a literal `"*"` string anywhere, so a naive text search for wildcard CORS misses it, but it grants exactly the same cross-origin credentialed access to any site on the internet.

## 6. Broken Access Control / IDOR (CWE-639, CWE-862)

```java
// ❌ No ownership check — any authenticated user can read any order by guessing IDs
@GetMapping("/orders/{id}")
public OrderResponse getOrder(@PathVariable Long id) {
    return orderRepository.findById(id).map(OrderResponse::from).orElseThrow();
}

// ✅ Verify the resource belongs to the requesting principal
@GetMapping("/orders/{id}")
public OrderResponse getOrder(@PathVariable Long id, @AuthenticationPrincipal UserDetails principal) {
    var order = orderRepository.findById(id).orElseThrow(() -> new OrderNotFoundException(id));
    if (!order.belongsTo(principal.getUsername())) {
        throw new AccessDeniedException("Not authorized for this order");
    }
    return OrderResponse.from(order);
}
```

This is the single most common backend finding in practice — check every endpoint that takes an ID whether it verifies the caller actually owns/may access that resource.

## 7. Mass Assignment

```java
// ❌ Binding the full entity directly — a client can set fields like `role` or
// `isAdmin` that were never meant to be client-settable
@PostMapping
public User createUser(@RequestBody User user) {
    return userRepository.save(user);
}

// ✅ A dedicated request DTO only exposes fields that should be client-settable
// (this is also why /.claude/skills/backend-coding-standards/SKILL.md §3 mandates DTOs, not entities, at the boundary)
@PostMapping
public UserResponse createUser(@RequestBody @Valid CreateUserRequest request) {
    var user = new User(request.name(), request.email()); // role defaults server-side
    return UserResponse.from(userRepository.save(user));
}
```

## 8. Groovy-Specific Risks

- **Dynamic script evaluation** (`GroovyShell().evaluate(userInput)`) is direct remote code execution if any part of the evaluated string is user-influenced — treat identically to SpEL injection (§2). Avoid entirely for anything touching user input; if scripting is a genuine product requirement, sandbox it heavily and treat it as a Critical-risk surface requiring dedicated design review.
- **GString injection** — string interpolation in Groovy (`"SELECT * FROM users WHERE name='${name}'"`) is exactly as unsafe as Java string concatenation for SQL (§1) — same fix, parameterized queries.

## 9. Dependency CVEs (CWE-1104 / A06)

- Run dependency scanning (OWASP Dependency-Check, Snyk, or GitHub Dependabot) as part of CI, not as an ad-hoc manual step.
- Flag any dependency with a known Critical/High CVE and no available patch as a blocker, not a "note for later."
- Pin Spring Boot/Spring Security to a currently-patched minor version — security patches in this ecosystem are frequent and matter.

**Dependency confusion / substitution attacks** are a distinct risk from a CVE in a legitimate dependency — this is an attacker getting a *malicious* package resolved and pulled in instead of the intended one:

```xml
<!-- ❌ An internal/private artifact name (com.company:internal-utils) resolved
     from a repository configuration that also checks public Maven Central —
     if no same-named public package exists yet, an attacker can publish one
     with a higher version number and have it win resolution -->
<dependency>
    <groupId>com.company</groupId>
    <artifactId>internal-utils</artifactId>
</dependency>
```

- Internal/private artifact groupIds/namespaces should resolve only from a private, authenticated repository — never fall through to a public repository as a secondary source for a name that's meant to be internal-only.
- Pin exact versions (or use a lockfile-equivalent/dependency-verification metadata) rather than version ranges, so a newly-published malicious version can't be silently pulled in on the next build.
- Be wary of a new dependency that's a near-identical name to a well-known package (typosquatting) — verify the actual maintainer/publisher and download count before adding it, same diligence as `/.claude/skills/backend-coding-standards/SKILL.md` §13.

## 10. Sensitive Data Exposure

- Cross-check DTOs (`/.claude/skills/backend-coding-standards/SKILL.md` §3) for accidentally-included sensitive fields — password hashes, internal IDs, other users' data — leaking through a `UserResponse` because someone mapped the whole entity instead of explicit fields.
- Check logs (`/.claude/skills/backend-coding-standards/SKILL.md` §7) for tokens, passwords, or full card numbers ending up in `INFO`/`DEBUG` output via a naive `toString()` on an entity.

## 11. XML External Entity (XXE) — if XML Parsing Is Used

```java
// ✅ Disable external entity resolution on any XML parser handling untrusted input
DocumentBuilderFactory dbf = DocumentBuilderFactory.newInstance();
dbf.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true);
dbf.setXIncludeAware(false);
dbf.setExpandEntityReferences(false);
```

This applies to any XML parsing boundary, including SOAP integrations — see `/.claude/skills/soap-integration-standards/SKILL.md` §2.

## 12. CSRF (CWE-352)

Determine the authentication mechanism first — this decides whether CSRF is even relevant.

```java
// ❌ Disabling CSRF without checking how the app authenticates
http.csrf(csrf -> csrf.disable());
```

For cookie/session-based authentication, CSRF protection is required — a browser attaches cookies to cross-site requests automatically. Spring Security's CSRF protection is on by default; keep it enabled and confirm the token is actually wired into forms/AJAX calls. For a stateless bearer-token API (`Authorization: Bearer ...`, no cookie involved), disabling CSRF is legitimate — don't flag it automatically without confirming there's no cookie-based session alongside it. Also check `SameSite` cookie policy (`/.claude/skills/authentication-session-security-standards/SKILL.md` §4) as a complementary control, not a replacement.

## 13. Path Traversal (CWE-22)

```java
// ❌ Attacker-controlled filename used directly — "../../etc/passwd" escapes the intended directory
File file = new File(uploadDir, request.getParameter("filename"));

// ✅ Resolve against a fixed base directory and verify the result stays inside it
Path base = Paths.get(uploadDir).toAbsolutePath().normalize();
Path resolved = base.resolve(filename).normalize();
if (!resolved.startsWith(base)) {
    throw new InvalidFileNameException(filename);
}
```

Audit every `Paths.get`/`new File`/`Files.readAllBytes`/`Files.copy`/`Files.move` call that incorporates request input — check for `../`, encoded traversal (`%2e%2e%2f`), absolute paths, and symlinks, not just a literal `../` string filter. Applies especially to download, upload, archive-extraction, and report/export endpoints.

## 14. File Upload

```java
// ❌ Extension check alone — "shell.php.jpg" or a renamed executable both pass this
if (!filename.endsWith(".jpg") && !filename.endsWith(".png")) {
    throw new InvalidFileException();
}

// ✅ Validate actual content, not just the claimed name/extension
byte[] header = Arrays.copyOf(fileBytes, 8);
if (!isValidImageMagicBytes(header)) {
    throw new InvalidFileException();
}
```

Never trust an extension or client-supplied `Content-Type` alone — validate magic bytes/file signature. Store uploads outside the webroot (or in object storage) so an uploaded file can't be directly executed by the server. Enforce a file size limit. Guard against archive bombs and **ZIP Slip** (a malicious archive entry named `../../etc/cron.d/x` escaping the extraction directory — apply the same path-containment check as §13 to every extracted entry path). Be aware image/document parsers themselves have had RCE-class CVEs (ImageIO, PDF libraries) — keep them patched, same as any dependency (§9).

## 15. File Download / Content-Disposition

Every download endpoint needs the same authorization check as any other resource access (§6, IDOR) — a download URL is not itself an access control. Also check:

```java
// ❌ Reflecting a filename into the header unescaped enables header/response injection
response.setHeader("Content-Disposition", "attachment; filename=" + userSuppliedName);

// ✅ Sanitize/encode the filename before placing it in a header
response.setHeader("Content-Disposition",
    ContentDisposition.attachment().filename(sanitize(userSuppliedName)).build().toString());
```

Serve user-uploaded content (especially HTML/SVG, which can carry embedded scripts) with `Content-Disposition: attachment` and a locked-down `Content-Type` rather than letting the browser render it inline from the application's own origin — otherwise a malicious upload becomes stored XSS on your domain.

## 16. Command Injection (CWE-78)

```java
// ❌ User input concatenated into a shell command
Runtime.getRuntime().exec("convert " + userFileName + " output.png");

// ✅ Avoid shell invocation entirely where possible; if unavoidable, pass arguments
// as a list (no shell interpolation) and validate against a strict allow-list
ProcessBuilder pb = new ProcessBuilder("convert", validatedFileName, "output.png");
```

Trace whether any attacker-controlled string reaches `Runtime.exec`, `ProcessBuilder`, or a library that shells out internally (some image/document/archive tools do). Prefer a pure-Java library over shelling out at all when one exists.

## 17. LDAP Injection (CWE-90)

```java
// ❌ String-built LDAP filter — attacker input can alter filter logic (e.g. "*)(uid=*))(|(uid=*")
String filter = "(uid=" + username + ")";

// ✅ Use the LDAP API's parameterized filter support
LdapQuery query = LdapQueryBuilder.query().where("uid").is(username);
```

Applies to both search filters and dynamically constructed distinguished names (DNs) — escape/parameterize both.

## 18. Template Injection (Server-Side)

```java
// ❌ User input becomes template syntax, not template data — attacker-controlled
// expression evaluation, not just data substitution
String template = "Hello " + userInput;
templateEngine.process(template, context);

// ✅ User input is always template DATA, substituted into a fixed template
templateEngine.process("greeting", context); // context has variable "name" = userInput
```

Applies to Thymeleaf, FreeMarker, Velocity, and Groovy templates (also see §8 for Groovy-specific dynamic evaluation). The distinguishing question: does attacker input ever become part of the template *source* (directly interpolated into the template string itself), or does it only ever populate a variable inside a template whose structure is fixed by the application? Only the former is template injection.

## 19. Log Injection / Log Forging (CWE-117)

```java
// ❌ Unsanitized user input in a log line — a newline in `username` lets an
// attacker forge fake log entries, and control characters can corrupt log parsing
log.info("Login attempt for user: {}", username);

// ✅ Most structured logging encoders (JSON via logstash-logback-encoder) already
// escape control characters/newlines per field — confirm the encoder in use does this,
// or strip/escape newlines explicitly if logging raw text lines
```

Beyond forgery, check that request input logged for debugging doesn't include tokens, passwords, or `Authorization` headers (same rule as `/.claude/skills/backend-coding-standards/SKILL.md` §7) — a common way secrets leak is a blanket "log the request" debug statement added during troubleshooting and never removed.

## 20. Open Redirect (CWE-601)

```java
// ❌ Redirects to whatever the client asked for — usable for phishing
// ("click this link to our real domain" that then bounces to an attacker site)
@GetMapping("/redirect")
public RedirectView redirect(@RequestParam String url) {
    return new RedirectView(url);
}

// ✅ Validate against an allow-list of known internal paths/hosts
@GetMapping("/redirect")
public RedirectView redirect(@RequestParam String path) {
    if (!path.startsWith("/") || path.startsWith("//")) {
        throw new InvalidRedirectException(path);
    }
    return new RedirectView(path);
}
```

`//evil.com` and `/\evil.com` are both browser-interpreted as protocol-relative external redirects despite starting with `/` — a naive `startsWith("/")` check alone is insufficient. Pay particular attention to login flows, OAuth/OIDC callback redirects (`/.claude/skills/authentication-session-security-standards/SKILL.md` §6), and password-reset flows. Frontend-side open redirect handling is covered in `/.claude/skills/frontend-security-review/SKILL.md` §7.

## 21. Regex Denial of Service (ReDoS) (CWE-1333)

```java
// ❌ Nested quantifiers/ambiguous alternation on attacker-controlled input —
// catastrophic backtracking can make this take exponential time on a crafted string
Pattern.matches("^(a+)+$", userInput);

// ✅ Avoid nested/overlapping quantifiers on untrusted input; prefer possessive
// quantifiers or an explicit length cap before regex evaluation
if (userInput.length() > MAX_LENGTH) throw new InvalidInputException();
Pattern.matches("^a++$", userInput);
```

Any regex applied to attacker-controlled input (validation patterns, search/filter, custom parsers) is a candidate — nested quantifiers (`(a+)+`), repeated groups, and complex alternation are the patterns to look for. Cap input length before regex evaluation as a cheap first line of defense regardless.

## 22. SSRF — Code-Level (CWE-918)

```java
// ❌ Server fetches whatever URL the client supplies — can reach internal
// services, cloud metadata endpoints, or loopback addresses
@PostMapping("/preview")
public String preview(@RequestParam String url) {
    return restTemplate.getForObject(url, String.class);
}

// ✅ Validate the destination against an allow-list before fetching;
// resolve DNS once and reuse the resolved IP to avoid TOCTOU/DNS-rebinding
if (!allowedHosts.contains(URI.create(url).getHost())) {
    throw new DisallowedUrlException(url);
}
```

Check every `RestTemplate`/`WebClient`/raw `HttpClient`/`URL.openStream()` call for a URL that traces back to request input — directly (a "fetch this URL" feature) or indirectly (image/URL-preview fetching, PDF generation pulling remote resources, webhook target URLs, "import from URL" features). Block loopback, link-local, and private IP ranges at the network/validation layer, not just by string-matching `localhost`. For the cloud-metadata-endpoint-specific angle and network-level mitigations, see `/.claude/skills/deployment-infrastructure-security-standards/SKILL.md` §5.

## 23. HTTP Parameter Pollution (HPP)

```java
// ❌ A request arriving as ?role=user&role=admin — which value does this bind to?
// Spring's @RequestParam binds the FIRST occurrence by default, but an upstream
// proxy/WAF/cache may inspect (or a downstream service may bind) the LAST —
// a mismatch between layers is exactly what an attacker exploits
@GetMapping("/profile")
public ProfileResponse getProfile(@RequestParam String role) { ... }

// ✅ Explicitly bind and validate as a single expected value; if multiple values
// are ever legitimate, bind as a List and validate the full set deliberately
// rather than relying on "whichever one the framework happens to pick"
@GetMapping("/profile")
public ProfileResponse getProfile(@RequestParam @Pattern(regexp = "user|admin|guest") String role) {
    // still re-verify authorization server-side regardless of what this claims (§6)
}
```

The risk isn't the duplicate parameter itself — it's that different layers in the request path (CDN/WAF, reverse proxy, Spring's `HandlerMethodArgumentResolver`, and any downstream service the request is forwarded to) can each pick a *different* one of the duplicated values, so a check performed against one layer's interpretation doesn't hold for another's. This matters most on authorization-relevant parameters (role, tenant ID, amount) and anywhere a WAF rule is expected to inspect the "real" value. Prefer rejecting duplicate parameters outright for security-sensitive fields over relying on a specific binding order.

## 24. Unsafe Consumption of Third-Party APIs and Webhook Payloads

Input validation discipline (this file, throughout) is usually framed around *inbound requests from users* — but a response from a third-party API, a webhook payload, or data pulled from an external feed is exactly as untrusted, and is easy to forget precisely because the call was initiated by your own server.

```java
// ❌ Trusting a third-party response's shape and following a URL/redirect
// it contains without the same scrutiny given to user input
var response = restClient.get().uri(partnerApiUrl).retrieve().body(PartnerResponse.class);
imageService.fetch(response.thumbnailUrl()); // SSRF if the partner (or a compromised
                                              // partner account/MITM) controls this URL

// ✅ Treat third-party response fields the same as any other untrusted input —
// validate shape/type/range, and re-apply the SSRF allow-list (§22) to any URL
// received from a third party, not just URLs supplied directly by the end user
if (!allowedThumbnailHosts.contains(URI.create(response.thumbnailUrl()).getHost())) {
    throw new DisallowedUrlException(response.thumbnailUrl());
}
```

Concretely: validate/deserialize third-party responses against a strict expected schema (don't trust an undocumented extra field to be harmless — see insecure deserialization, §3), re-apply SSRF/path-traversal allow-listing to any URL or file path *received from* a third party (not just ones supplied directly by an end user — a compromised or malicious upstream partner is the same threat model), and apply the same signature/authenticity verification to inbound webhooks as `/.claude/skills/webhook-standards/SKILL.md` §2 specifies before acting on their contents. A dependency on a third party doesn't relocate the trust boundary — it just moves who's on the other side of it (see `/.claude/skills/architecture-security-review/SKILL.md` §1).
