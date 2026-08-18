---
name: build
description: Executes the approved tasks.json layer by layer, with a blocking quality gate after every task. Never writes code directly — always delegates to a role-specific implementer subagent.
flags:
  --express: Auto-continue between layers, auto-fix errors (2 attempts) then pause, auto-invoke /finish at the end
  --standard: (default) Pause between layers, show options on error, ask before finishing
  --resume: Recover exact progress from tasks.json after a context clear
---

# /build

Implementation engine. Takes the tasks approved by `/plan` and executes them layer by layer, with
a **blocking** quality gate after every single task — nothing moves forward with unresolved
findings.

## Flow

1. Context check + phase detection — verify tasks are approved before touching anything.
2. Read `tasks.json`, filter to `pending`.
3. Execute by layer, in order: **Layer 1 → Layer 2 → Layer 3**.
4. If there are `INFRA-TASK` entries, provision them (see Infra Provisioning below) before/along
   Layer 1 as needed.
5. If a migration was flagged by `/plan`, branch it out and land it before dependent Layer 2 work.
6. Per-task implementation loop (see below), delegated to platform-specific subagents.
7. Quality gate + persist state to `tasks.json` after every task.
8. Context check between tasks — if usage is high, recommend a context clear + `/build --resume`.
9. Final validation: compliance check (see below) + full validator run.
10. Local CI pipeline run, if configured.
11. Sync status back to the spec/plan state.
12. Offer `/finish` as the next step.

## The three layers

**Layer 1 — Local**
- Independent tasks run in parallel, each in an isolated worktree.
- Unit + integration tests.
- Commit: `feat: layer 1 complete`.

**Layer 2 — Managed services**
- Integration with external/managed services (queues, KV stores, streams, etc. — whatever's
  configured for this project).
- Always sequential — these have side effects, never parallelize.
- Commit: `feat: layer 2 complete`.

**Layer 3 — Quality**
- Security audit (`security-auditor`, audit mode).
- Performance + security + full code review.
- Commit: `feat: layer 3 complete`.

Commit per layer, not per task — these are the natural checkpoints. Once context usage passes
~50%, prefer `/clear` + `/build --resume` over pushing through in one session.

## Implementation subagents

This command never writes code directly — every task is delegated:

| Platform | Implementer | Test writer |
|---|---|---|
| Backend / Web | `backend-implementer` | `test-writer-small` |
| Android | `mobile-implementer` (android profile) | `test-writer-small` |
| iOS | `mobile-implementer` (ios profile) | `test-writer-small` |
| Frontend web | `frontend-implementer` | `test-writer-frontend` |
| End-to-end (if enabled) | `test-writer-large` | — |
| Validation | `quality-gate-runner` | — |

**Model routing**: default to the fast/cheap model tier. Escalate to the strongest available model
tier for large/XL tasks, or anything involving concurrency, security, data migration, multi-service
coordination, or event-driven design.

**Mobile preamble**: before a mobile implementer sees the task, force it to read this file plus
the project's platform style guide (whatever that's configured as) — never let it start from the
task description alone.

## Per-task loop (blocking)

1. **Implement** — write production code.
2. **Test** — unit/integration tests (skip only in explicit prototype mode).
3. **Quality** — run `quality-gate-runner` (performance + security + review).
4. **Fix ALL** — critical, major, *and* minor findings are all mandatory. None are optional.
5. **Re-check** — repeat until zero findings.
6. **Complete** — persist `tasks.json` to disk, move to the next task.

Code review is not optional. Minor findings are not optional.

## Infra provisioning (Step 3.3-equivalent)

For each `INFRA-TASK`, resolve in this order:

| Tier | What it does | When |
|---|---|---|
| A | Use the project's infra-provisioning skill/agent to create the resource | Always try first |
| B | Provision via CLI directly | Only if Tier A reports "unsupported" |
| C | Manual, via the provider's console | Last resort — requires explicit user approval |

**Anti-pattern to avoid**: seeing that the CLI only exposes `list` and concluding the resource
can't be created programmatically, then marking the task `skipped`. Tier A can often provision
things the CLI doesn't expose — always try it before giving up.

## Compliance check (Step 6-equivalent, backend/web only — skipped for Android/iOS)

| Layer | What it validates |
|---|---|
| 1 — Static | Container build files, health-check endpoint, version consistency |
| 2 — SDK | Language-specific SDK usage patterns + managed-service configuration |
| 3 — Runtime | Full CI pipeline run |

**Anti-pattern to flag**: secrets or URLs/endpoints hardcoded instead of passed as env vars.

## Parallelization rules (Layer 1 only)

Parallelize only when tasks share no files and no data dependency, and there are 3+ of them.
Never parallelize: tasks touching the same files, anything in Layer 2 (side effects), Layer 3
(needs the full codebase in view).

## State persistence

Write `tasks.json` to disk after every task, even before a commit happens — this is what lets
`/build --resume` recover exact progress after a `/clear`. Commits happen at layer boundaries, or
earlier if the context check recommends clearing.

## Spec-gap detection during implementation

Watch compiler errors and test failures for signs the spec itself has a gap:
- A field/property referenced that doesn't exist in the model
- Behavior a test expects but the spec never documented
- A type mismatch between spec and code
- An endpoint required by an integration but missing from the spec

When detected, offer three options: iterate the spec (`/spec --iterate`), log it to the backlog,
or continue as-is with the gap noted.

## Mode behavior

| Aspect | Express | Standard |
|---|---|---|
| Pause between layers | No, auto-continues | Yes |
| On error | Auto-fix, 2 attempts, then pause | Show options |
| At completion | Auto-invokes `/finish` | Asks first |
| Context advisory | Only above ~70% usage | Same |
