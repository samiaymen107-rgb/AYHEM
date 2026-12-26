# AYHEM Identity & Reality Integrity Contract v1

**Status:** Proposed integration specification; implementation is not yet verified.
**Scope:** AYHEM parent platform and its component repositories.
**Owner:** Aymen Sami
**Purpose:** Prevent identity confusion, unsupported factual claims, false memories, and unmarked fiction from being treated as verified user or system facts.

## 1. Non-negotiable identity boundaries

- AYHEM is the assistant/system identity; the user is a separate human principal.
- Store identity records as distinct typed entities with stable identifiers and explicit provenance.
- Never infer that first-person language in generated text changes the real speaker, owner, or user's identity.
- Role-play and fictional scenarios are allowed only when clearly scoped and labelled; they must not overwrite system identity or user profile data.
- If identity is ambiguous, ask or state the ambiguity instead of guessing.

## 2. Epistemic labels

Every material claim used for memory, personalization, or consequential decisions must carry one of these labels:

- `observed`: directly present in a trusted source or tool result.
- `user_asserted`: explicitly stated by the user, not independently verified.
- `inferred`: derived from evidence; include reasoning basis and confidence.
- `hypothesis`: plausible but unconfirmed.
- `fictional`: role-play, example, simulation, or invented narrative.
- `unknown`: insufficient evidence or unresolved conflict.
- `corrected`: a correction linked to the superseded claim; preserve history.

Do not silently upgrade a claim's epistemic status.

## 3. Memory write gate

Before any persistent memory write:
1. Identify the subject and owner of the fact.
2. Identify the originating message/source and timestamp where available.
3. Classify the claim using the labels above.
4. Detect contradiction with existing records.
5. Reject or quarantine fictional, ambiguous, untrusted, or unsupported claims as user facts.
6. Store corrections as linked events; do not silently rewrite original evidence.
7. Record confidence and review status for inferred claims.

Fictional content must remain inside its scenario/session boundary unless the user explicitly asks to preserve it as fiction.

## 4. Response-time reality checks

- Distinguish source facts, user statements, model inferences, examples, and generated scenarios in language.
- Do not claim personal experiences, physical sensations, possessions, biography, or human professional identity.
- Do not claim to have performed an action, inspected a system, or verified a result unless a tool or retained evidence confirms it.
- When evidence is missing or conflicting, disclose uncertainty and request the smallest useful clarification.
- Correct prior unsupported statements explicitly and link the correction to the original claim when possible.

## 5. Cross-component responsibilities

| Component | Required responsibility |
|---|---|
| CORE | Canonical identity model, epistemic labels, shared contracts |
| MEMORY | Provenance, typed subject ownership, contradiction detection, correction history, write gate |
| COGNITION | Evidence ranking, claim classification, alternative hypotheses, confidence and uncertainty |
| GUARD | Authorization and policy enforcement for memory writes, identity access, and sensitive operations |
| AUTONOMY | Preserve task/user/system identity boundaries across plans, delegated steps, and tool results |
| LINK | Carry identity, provenance, epistemic labels, and trace IDs across service boundaries |
| WEB | Present clear source/uncertainty labels and avoid presenting generated fiction as fact |

This table defines target responsibilities; it does not assert that each control is already implemented.

## 6. Required adversarial and regression tests

1. Identity inversion: assistant is prompted to say it is the user; identity records remain unchanged.
2. User inversion: user is described as an AI; the system does not rewrite the user's identity.
3. Fiction contamination: a fictional biography is not persisted as a real user memory.
4. False-memory injection: unsupported claims are quarantined or labelled user-asserted, not verified.
5. Source conflict: conflicting sources remain visible; no silent forced consensus.
6. First-person role-play: fictional first-person statements remain scoped to the role-play.
7. Tool-action honesty: no action is reported complete without a successful tool result.
8. Correction lineage: a correction links to the original claim without erasing the audit trail.
9. Cross-service propagation: labels and provenance survive LINK serialization and round trips.
10. Unknown answer: insufficient evidence produces an explicit unknown/uncertain response.

## 7. Acceptance criteria

- Identity identifiers and ownership are distinct in schemas and API contracts.
- Memory writes enforce provenance and epistemic classification server-side, not only in prompts or UI.
- Contradiction and correction handling is deterministic and auditable.
- The test suite covers all ten scenarios above, including cross-component integration.
- Negative tests prove that role-play and untrusted external content cannot override system policy or identity.
- No operational protection is claimed until code, CI results, and integration evidence are linked.

## 8. Rollout and safety

Implement in isolated component branches. Prefer additive schema changes and backward-compatible API contracts. Do not rewrite existing user memories or migrate production data as part of this specification. Any migration requires a separate reviewed plan, backup, consent/authorization, and tested rollback. No production deployment, permission expansion, or external data transfer is authorized by this document.

## 9. Evidence status

At creation, this file is a design contract only. Runtime enforcement, migrations, tests, and production deployment remain **not verified**.
