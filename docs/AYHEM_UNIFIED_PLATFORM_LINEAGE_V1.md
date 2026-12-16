# AYHEM Unified Platform Lineage and Architecture v1

**Status:** Documentation baseline  
**Canonical parent repository:** `samiaymen107-rgb/AYHEM`  
**Scope:** AYHEM and its coordinated repository family

## 1. Canonical system identity

AYHEM is one unified AI/knowledge platform and the parent product identity. Its repositories are coordinated engineering components with bounded responsibilities. Repository separation is an architectural organization choice; it does not, by itself, establish separate product identity, independent origin, or lack of technical relationship.

This document records the intended system relationship. It does not claim that every component is deployed, production-ready, or feature-complete.

## 2. Repository map

| Repository | Role within AYHEM |
|---|---|
| `AYHEM` | Parent identity, vision, architecture, principles, and canonical system documentation |
| `AYHEM_WEB` | Web application, user-facing interface, current edge integration, and application tests |
| `AYHEM-MEMORY` | Durable structured memory, provenance, versioning, and storage boundary |
| `AYHEM-COGNITION` | Evidence-aware retrieval, analysis, inference records, and reasoning orchestration |
| `AYHEM-AUTONOMY` | Policy-governed planning, task orchestration, scheduling, and execution tracking |
| `AYHEM-GUARD` | Security, privacy, governance, identity validation, and authorization contracts |
| `AYHEM-LINK` | Versioned API/event contracts, service interoperability, trace and compatibility conventions |
| `astro-blog-starter-template` | Supporting presentation and project information website |

## 3. Architectural relationships

- The parent AYHEM repository is the canonical source for product identity and system-level architecture.
- AYHEM_WEB is the user-facing application and current integration surface.
- MEMORY owns its data model and storage boundary; other services must use versioned interfaces rather than directly accessing its database.
- COGNITION consumes information through the defined service interfaces and preserves evidence and provenance.
- AUTONOMY coordinates work under explicit policy, approval, audit, and rollback constraints; it does not grant itself authority.
- GUARD defines security and authorization boundaries that protected operations must respect.
- LINK defines the contracts and interoperability conventions connecting the service family.
- The presentation website supports the same product identity; it is not a separate AI product.

The detailed service-specific README files and versioned contracts remain authoritative for implementation details. This system map does not override them.

## 4. Historical interpretation of repository creation

The five specialized repositories—`AYHEM-MEMORY`, `AYHEM-COGNITION`, `AYHEM-AUTONOMY`, `AYHEM-GUARD`, and `AYHEM-LINK`—were created as separately organized repositories in November 2026 as part of the architectural decomposition of the AYHEM system.

Their repository creation dates describe when those repository containers were created. They do not, by themselves, establish when AYHEM began, when a capability was first conceived, or when all related engineering work began.

Any more specific claim about code ancestry, prior implementation, or the origin date of an individual capability must be supported by verifiable commits, pull requests, archived documentation, or other contemporaneous records. This document does not rewrite Git history, manufacture ancestry, or imply a shared commit where none is evidenced.

## 5. Evidence and evaluation guidance

When explaining AYHEM to a technical reviewer or licensing evaluator, assess the platform as one coordinated multi-repository system and provide repository-specific evidence:

1. Parent architecture and product identity in this repository.
2. Actual commits and pull requests showing the evolution and extraction of specialized boundaries.
3. Cross-repository references, versioned contracts, dependency declarations, and integration tests.
4. The responsibility and implementation status recorded in each component repository.
5. Clear separation between implemented, tested, proposed, and deployed capabilities.

A repository relationship is not proven by naming alone. It should be corroborated by actual interface contracts, code references, tests, and development history. Conversely, a later repository creation date alone is not sufficient to conclude that the component is an unrelated independent product.

## 6. Non-goals and integrity rules

- Do not rewrite commit timestamps or Git history to influence an evaluation.
- Do not claim that a component predates its verifiable evidence.
- Do not claim production deployment or complete functionality from documentation alone.
- Do not expose secrets, personal data, or production records as lineage evidence.
- Do not merge repositories merely to make the repository list look unified.
- Do not alter production data, credentials, or deployment configuration as part of this documentation change.

## 7. Maintenance

Update this map when repository responsibilities or service contracts materially change. Changes should be reviewed alongside the relevant component README and contract tests.

**Canonical statement:** AYHEM is one unified platform developed through a coordinated multi-repository architecture. Its repositories are interconnected components of the same system, not independent products.
