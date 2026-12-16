# AYHEM Live Federation Topology v1

## Purpose

AYHEM is one multi-repository platform. Its repositories are not independent products; each contributes a bounded capability to the same runtime system. This document records the isolated non-production network topology and its security boundaries.

## Runtime services

| Component | Non-production endpoint | Responsibility |
|---|---|---|
| AYHEM-WEB | https://ayhem-web-nonprod.onrender.com | Authenticated test-only backend-for-frontend; no service credential is bundled into browser code |
| AYHEM-LINK | https://ayhem-link-nonprod.onrender.com | Service identity gateway, fixed route allowlist, server-side credential resolution and trace propagation |
| AYHEM-GUARD | https://ayhem-guard-nonprod.onrender.com | Central fail-closed policy decisions and durable request replay protection |
| AYHEM-MEMORY | https://ayhem-memory-nonprod.onrender.com | Append-only, tenant/subject-scoped memory records with integrity digests and idempotency |
| AYHEM-COGNITION | https://ayhem-cognition-nonprod.onrender.com | Evidence assessment, GUARD authorization and integrity-checked MEMORY retrieval |
| AYHEM-AUTONOMY | https://ayhem-autonomy-nonprod.onrender.com | Guarded task intake, durable PostgreSQL queue and test-only echo worker |

## Request paths

- WEB memory write/read: WEB → LINK → MEMORY → LINK → GUARD.
- WEB cognition assessment: WEB → LINK → COGNITION → LINK → GUARD.
- WEB memory-backed cognition: WEB → LINK → COGNITION → LINK → GUARD and MEMORY; MEMORY separately delegates its read decision to GUARD.
- Autonomy task intake and execution: AUTONOMY → LINK → GUARD, with a fresh authorization decision at intake and again immediately before execution.

Every service-to-service call uses a caller-scoped service identity. LINK does not accept arbitrary destination URLs, and outbound credentials are resolved on the server. Authorization is fail-closed. Tenant and subject scope are derived from authenticated test principals, not caller-supplied request fields.

## Data isolation

The current test deployment uses a dedicated Neon branch, `ayhem-federation-e2e-test-20261216`, with separate test databases for federation tasks, GUARD replay protection and MEMORY records. The configured tenant and subject are synthetic fixtures. No production database URL, production secret or production data is part of this topology.

All Render services in this topology use the free plan in Frankfurt. Automatic deployment is disabled for the service repositories; code changes are kept in draft pull requests pending CI and runtime verification.

## Repository roles

- `AYHEM`: platform identity, architecture manifest and integration documentation.
- `AYHEM_WEB`: user-facing app and non-production BFF.
- `AYHEM-LINK`: service-to-service transport and route enforcement.
- `AYHEM-GUARD`: central authorization and replay protection.
- `AYHEM-MEMORY`: durable memory store.
- `AYHEM-COGNITION`: evidence reasoning and scoped memory retrieval.
- `AYHEM-AUTONOMY`: durable task intake, recovery and guarded execution.
- `astro-blog-starter-template`: starter/template repository, not an independent runtime microservice; it is not deployed as a separate backend.

## Verification state

The six service health endpoints were checked over HTTPS and returned HTTP 200. This proves that the service processes are running, not that every cross-service transaction succeeds. Full memory-write, cognition-read and autonomy-execution self-tests are enabled only in the isolated test environment. Their successful completion must be recorded separately before declaring the federation end-to-end verified.

## Security rules

1. Do not copy any test credential into frontend bundles, documentation, commits or logs.
2. Do not add production URLs or credentials to non-production service configuration.
3. Keep GUARD deny-by-default and require an allow decision before protected reads, writes or task execution.
4. Keep the Autonomy test worker restricted to `diagnostic.echo` until separately reviewed.
5. Do not merge the draft runtime PRs or enable production deployment as part of this test rollout.
