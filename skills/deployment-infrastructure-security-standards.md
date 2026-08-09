---
name: deployment-infrastructure-security-standards
description: Use when writing or reviewing Dockerfiles, docker-compose, Kubernetes manifests, Helm charts, CI/CD pipelines, or cloud IAM configuration — container hardening, RBAC, secrets in images/pipelines, SSRF via cloud metadata endpoints. Trigger whenever the user works on deployment configuration, containerization, or cloud infrastructure-as-code.
---

# Deployment & Infrastructure Security Standards

For application-level secrets management principles (never commit, use a secrets manager, rotation), see `/skills/architecture-security-review.md` §3 — this file covers where those principles get enforced (or violated) in container and deployment configuration specifically.

## 1. Container Image Security

```dockerfile
# ❌ Runs as root — a container escape or RCE in the app runs with root
# privileges inside the container (and a wider blast radius if it escapes further)
FROM eclipse-temurin:21-jre
COPY app.jar /app.jar
ENTRYPOINT ["java", "-jar", "/app.jar"]

# ✅ Dedicated non-root user
FROM eclipse-temurin:21-jre
RUN useradd -r -u 1001 appuser
COPY --chown=appuser:appuser app.jar /app.jar
USER appuser
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

- Run as a non-root user — no exceptions without a documented reason.
- Never bake secrets (API keys, DB passwords, private keys) into an image layer, including in intermediate build stages — a secret in an earlier `RUN`/`COPY` layer persists in the image history even if a later layer removes the file. Use build secrets (`--secret` with BuildKit) or inject at runtime instead.
- Use a minimal base image (distroless, `-jre` not `-jdk` for runtime images) to reduce the attack surface of what's available if the container is compromised.
- Pin base image versions/digests rather than floating `latest` — reproducibility and predictable patching.

## 2. Kubernetes / Container Runtime Hardening

```yaml
# ✅ Pod-level hardening baseline
securityContext:
  runAsNonRoot: true
  readOnlyRootFilesystem: true
  allowPrivilegeEscalation: false
  capabilities:
    drop: ["ALL"]
```

- Drop all Linux capabilities by default, add back only the specific ones a container genuinely needs.
- Avoid `privileged: true` and host filesystem/network/PID mounts unless there's a concrete, documented infrastructure reason — these effectively remove container isolation.
- Set resource requests/limits — an unbounded pod is both a stability risk (`/skills/performance-standards.md` §3) and a denial-of-service vector if compromised (cryptomining, resource exhaustion of the node).
- Network policies: default-deny between namespaces/services, explicit allow rules for actual required traffic — "reachable only inside the cluster" is not itself an authentication control (`/skills/architecture-security-review.md` §1, Boundary 2).

## 3. Kubernetes RBAC

- Service accounts should have the minimum permissions their pod actually needs — avoid binding to `cluster-admin` or broad wildcard (`*`) verbs/resources as a default.
- Don't auto-mount the default service account token into pods that don't need to call the Kubernetes API (`automountServiceAccountToken: false`).
- Review `Role`/`ClusterRole` bindings the same way you'd review an IAM policy — least privilege, not "grant broadly, restrict later" (which rarely happens).

## 4. CI/CD Secrets Exposure

- Secrets used in CI/CD (deploy credentials, registry tokens, signing keys) belong in the CI platform's secret store, never in the pipeline YAML/scripts in plaintext.
- Be deliberate about which pipeline steps/jobs actually need a given secret — a secret exposed to every job in a monorepo pipeline is exposed to every plugin/dependency any of those jobs pull in.
- Fork-triggered pipeline runs (e.g. PRs from external contributors) should not have access to repository secrets by default — a malicious PR that modifies the pipeline itself is a real supply-chain vector.
- Review third-party CI actions/plugins the same way as any dependency (`/skills/backend-security-review.md` §9) — a compromised action with secret access is a direct credential-exfiltration path.

## 5. Cloud IAM and SSRF via Metadata Endpoints

Cloud metadata services (AWS `169.254.169.254`, GCP metadata server, Azure IMDS) serve instance credentials over HTTP with no authentication, reachable only from inside the instance/container — which is exactly what makes them a high-value SSRF target (`/skills/backend-security-review.md` §22). If an attacker can make the application fetch an arbitrary URL, reaching the metadata endpoint can yield temporary cloud credentials for whatever IAM role the instance/pod runs as.

Mitigations, layered:
- **Least-privilege IAM:** the instance/pod's role should have only the permissions the application actually needs — limits the blast radius even if metadata access succeeds.
- **IMDSv2 (AWS)** or equivalent token-based metadata access, which requires a session-oriented request that's harder to trigger via a simple SSRF than IMDSv1's plain GET.
- **Network-level blocking:** block the metadata IP range at the egress/firewall layer for workloads that don't need it, in addition to the application-level SSRF allow-listing in `/skills/backend-security-review.md` §22 — defense in depth, not a substitute for fixing the SSRF itself.
- **Workload identity** (GCP Workload Identity, AWS IRSA) over long-lived static cloud credentials injected as environment variables — narrows what's exposed even if credentials do leak.

Do not access real metadata endpoints during testing/auditing unless explicitly authorized and safely isolated (e.g. a disposable test instance) — treat this the same as any other non-destructive-testing boundary.

## 6. Configuration Exposure

- Debug mode / verbose error pages must be disabled in any environment reachable outside the development team (`/skills/backend-security-review.md` and `/skills/backend-coding-standards.md` §4 on not leaking stack traces).
- Default credentials (database, admin panels, message brokers) must be changed before any non-local deployment — check `docker-compose.yml`/Helm `values.yaml` defaults specifically, since these are the most common place a default credential quietly ships to a real environment.
- Databases, caches, and internal admin interfaces should not be directly reachable from the public internet — only through the application layer, enforced at the network/security-group level, not just by "nobody knows the port."
