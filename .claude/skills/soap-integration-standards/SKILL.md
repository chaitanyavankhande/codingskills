---
name: soap-integration-standards
description: Use when integrating with or exposing a SOAP/WSDL web service — XML schema contracts, SOAP faults, XML parser security. Trigger whenever the user works with a .wsdl file, JAX-WS/Spring-WS code, or integrates with a legacy SOAP-based external system.
---

# SOAP Integration Standards

Use SOAP only when the external contract or ecosystem requires it (a legacy partner/enterprise system, an existing WSDL you must integrate with) — not for new internal APIs, where REST (`/.claude/skills/api-design-standards/SKILL.md`) or gRPC (`/.claude/skills/grpc-standards/SKILL.md`) fit better.

## 1. Contract Discipline

Follow the WSDL and its associated XML Schema (XSD) as the source of truth for the contract, the same way `/.claude/skills/api-design-standards/SKILL.md` treats an OpenAPI spec — generate client/server stubs from the WSDL (JAX-WS `wsimport`, Spring-WS) rather than hand-writing XML (de)serialization, which drifts from the contract over time.

- Treat contract compatibility with the same discipline as `/.claude/skills/api-design-standards/SKILL.md` §10 — additive, optional-element changes are safe; changing an element's type, cardinality, or removing an element breaks existing clients.
- Follow SOAP Fault semantics for error responses (`<soap:Fault>` with `faultcode`/`faultstring`/`detail`) rather than inventing a custom error envelope — consuming systems in this ecosystem expect standard fault handling.

## 2. XML Parser Security (XXE)

SOAP is XML end-to-end, which makes XML External Entity (XXE) injection a first-class risk on every parsing boundary — see `/.claude/skills/backend-security-review/SKILL.md` §11 for the specific parser configuration to disable external entity resolution. This applies to the SOAP envelope parser itself, not just application-level XML fields — confirm the SOAP stack's underlying XML parser (JAXB, the servlet container's XML processing) has secure defaults, don't assume it.

## 3. Authentication and Signing

Follow whatever the partner's WSDL/contract specifies — WS-Security (UsernameToken, X.509 signing) is common in enterprise SOAP integrations. Don't downgrade a specified signing/encryption requirement for convenience; if the contract requires message-level signing, transport-level TLS alone is not equivalent (it protects the transport hop, not the message if it passes through an intermediary).

## 4. Integration Boundary Isolation

Keep SOAP-specific code (generated stubs, XML marshalling, fault handling) behind an application-owned adapter/port, the same pattern as any third-party integration (`/.claude/skills/backend-coding-standards/SKILL.md` and the Adapter entry in `/.claude/skills/code-review-standards/SKILL.md` §3) — don't let generated SOAP client types leak into business logic or API DTOs. This keeps the rest of the application unaware it's talking to a SOAP backend at all, and makes replacing or versioning the integration a contained change.

```java
// ✅ Business logic depends on an interface; SOAP specifics live only in the adapter
interface LegacyInventorySystem {
    StockLevel checkStock(String sku);
}

class SoapInventoryAdapter implements LegacyInventorySystem {
    private final InventoryServicePortType soapClient; // generated stub, stays here only
    public StockLevel checkStock(String sku) { /* SOAP call + fault handling + mapping */ }
}
```
