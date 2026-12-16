# AYHEM Non-Production Live Federation v1

## Purpose

This document records the verified non-production runtime topology for the unified AYHEM platform. The six deployed services are components of one platform, not six unrelated products. All deployments described here are isolated test services and must not be treated as production endpoints.

## Runtime topology

- **AYHEM-WEB** — authenticated backend-for-frontend entry point for synthetic integration checks.
- **AYHEM-LINK** — restricted federation gateway; owns caller authentication, service allowlists, outbound credential resolution, and trace propagation.
- **AYHEM-GUARD** — centralized authorization API with PostgreSQL-backed replay protection and exact-match, fail-closed policies.
- **AYHEM-MEMORY** — append-only memory API backed by the isolated Neon test database; tenant/subject isolation is enforced in PostgreSQL with RLS.
- **AYHEM-COGNITION** — deterministic evidence assessment; obtains memory only through LINK and verifies record integrity before assessment.
- **AYHEM-AUTONOMY** — non-production task intake and durable PostgreSQL worker; requires GUARD authorization before execution.

The live request paths are:

1. WEB → LINK → MEMORY → GUARD → Neon.
2. WEB → LINK → COGNITION → GUARD.
3. COGNITION → LINK → MEMORY → GUARD → Neon.
4. AUTONOMY → LINK → GUARD, with task idempotency and durable queue state in the isolated test database.

## Verified test evidence

- All six HTTP health endpoints returned HTTP 200.
- WEB end-to-end self-test completed a memory append and a cognition assessment successfully.
- LINK end-to-end self-test completed memory write/read and cognition assessment successfully.
- AUTONOMY durable-worker self-test accepted the first synthetic task, recognized the duplicate, and recovered the result from PostgreSQL after restart/redeploy.
- GUARD decisions for the permitted synthetic WEB, COGNITION, and AUTONOMY actions matched the non-production least-privilege policy.
- MEMORY RLS check: the synthetic tenant/subject could see its own records; a different synthetic tenant/subject saw zero records.
- CI and contract workflows passed for the runtime branches in WEB, LINK, GUARD, MEMORY, COGNITION, and AUTONOMY.

## Security and deployment boundary

- Render services are free-tier, non-production test services.
- The Neon branch and databases are isolated test resources.
- Credentials remain in server-side environment variables and are not included in this document or browser bundles.
- GUARD policy version: `ayhem-nonprod-least-privilege-v3`; unspecified actions remain denied.
- No production database, production secret, or production deployment was changed.
- The runtime changes remain in draft pull requests; they have not been merged into the production main branches.

## Repositories that are not separate API services

The root AYHEM repository is the canonical platform/architecture record. The public `astro-blog-starter-template` is a presentation/template asset. Neither should be deployed as an independent authorization or data microservice merely to make the repository count match the service count. Their relationship to the platform is documented through the unified lineage and this runtime topology.

## Operational follow-up

Before promoting any of these components to production, create production-specific service credentials and policies, configure production database grants/RLS independently, complete security review, and approve the corresponding pull requests. Do not reuse the synthetic test identities or test database.
