---
name: spec
description: Interview-driven spec generation. Produces a functional spec (WHAT) and a technical spec (HOW), each with an explicit approval gate, before any code is written.
flags:
  --approve: Skip the interview, only validate and approve the existing spec
  --iterate "<change>": Show a diff preview of the requested change, ask for confirmation, then apply
  --summary: Read only headers + meta.md, produce a ~100 token summary
  --include <url>: Import context from an external issue tracker
  --resume: Resume an interrupted spec session
---

# /spec

Two-phase spec generation for a feature: **functional spec** (product-facing, WHAT) then
**technical spec** (engineering-facing, HOW). Each phase ends in an explicit approval gate —
nothing downstream (`/plan`, `/build`) can run against an unapproved spec.

## Flow

1. **Detect phase** — check `meta.md` / spec folder state: not started, functional in progress,
   functional approved, technical in progress, or fully approved. Resume from there.
2. **Resolve language** — from `meta.md`, else `PROJECT.md`, else default to the repo's dominant language.
3. **Load product context** — read `PROJECT.md` for product vision/goals if present.
4. **Load related-feature context** — if this feature was flagged as related to others during
   project setup, pull in that context so the interview doesn't re-ask settled questions.

### Phase A — Functional spec (`1-functional/spec.md`)

Run a consolidated interview, 4-6 questions, covering:
- Problem statement + expected outcome + business value
- Explicit exclusions (what this feature does NOT do)
- User actions + acceptance criteria
- External dependencies / edge cases
- End-to-end scenarios (only if this is a production-bound feature with e2e testing enabled)

**Hard rule — No-Architecture-Leak**: the functional spec must never name a concrete technology,
service, or vendor (e.g. "a message queue", not "SQS"; "async processing", not a specific product
name). It describes capabilities, not implementation. Run a blocking self-check before showing the
summary — if a concrete technology name leaked in, stop and rewrite in capability terms.

After the interview:
- Run a completeness check — flag any gaps in the data provided.
- Re-check for conflicts with related features already on file (see Conflict Detection below).
- Show a summary of the spec and require explicit approval before moving to Phase B.

### Phase B — Technical spec (`2-technical/spec.md`)

Before starting, if this is a brownfield codebase, enter a read-only exploration mode first —
understand existing patterns and conventions before proposing architecture. Also read the user's
stated technical profile (see Profile Adaptation below).

Generate the technical spec by delegating each decision to the relevant specialized subagent
(see `agents/` — never invent an architecture decision inline; always delegate):

| Decision | Agent |
|---|---|
| Backend architecture | `system-designer` |
| Frontend/web architecture | `frontend-designer` |
| Which managed services to use, and how | `infra-architect` |
| Existing infra instances / reuse | `infra-provisioner` |
| Code snippets per service | `system-designer` (coding mode) |
| Mobile (Android/iOS) | `mobile-implementer` |

**Hard rule — Architect-First**: before writing any "Design Decision" or infra section, you must
invoke `infra-architect`. It is the single source of truth for which managed service fits which
need. Skipping this and guessing a service name yourself is the #1 anti-pattern in this workflow.

**Stack boundaries**: only propose services/technologies listed as approved in the project's
`PROJECT.md` (or the repo's existing stack, in brownfield). Do not suggest ad-hoc infrastructure
choices outside that list — if something's missing, flag it as an open question instead of guessing.

If the spec implies a DB schema change, flag it explicitly as a migration branch.

After drafting:
- Run an OWASP-style security check.
- Run the conflict gate (the most complete of the three — see below); offer `extends` /
  `overrides` / `deprecates` / `false-positive` as resolution options, never block automatically.
- Show a summary and require explicit approval.

### After both approvals

- Compact the working context (the interview + drafts don't need to stay in full going forward).
- Offer `/plan` as the next step.

## Gap detection

After the initial feature description, classify:
- `detected_needs` — what kind of technical need is implied (async, storage, heavy computation,
  external integration, concurrency)
- `gap_questions` — up to 3-5 prioritized questions to close those gaps
- `delegate_to` — whether any need requires consulting `infra-architect` before the question can
  even be phrased correctly

Ask gap questions in product terms, never in implementation jargon (ask "does this need to survive
a restart?", not "do you need at-least-once delivery?").

## Conflict detection

Three checkpoints, all **advisory only** — none of them block, the user always decides how to
annotate a conflict:
1. During context load — relationships flagged when the feature was registered.
2. Mid-draft, functional phase — recheck as content is written.
3. Pre-approval, technical phase — the most complete check, offering extends/overrides/deprecates/
   false-positive resolution.

## Profile adaptation

Adapt interview depth and spec verbosity to the user's stated technical profile:

| Aspect | Technical | Non-technical |
|---|---|---|
| Interview questions | Concrete service/component names | Plain-language ("where does this data come from?") |
| Technical spec | Diagrams, code snippets, TTLs | Plain status statements, no code |
| Exploration mode (brownfield) | Available, user-driven | Skipped — the agent decides |
| Architecture options | Shown, user picks | Recommended option auto-selected |
