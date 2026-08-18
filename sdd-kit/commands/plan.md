---
name: plan
description: Converts an approved technical spec into an ordered, layered task list (tasks.json) that /build can execute. INFERRED — reconstructed from what /build expects as input, not from an original source. Verify against the real command before relying on this in production.
---

# /plan

> **Note**: this command is reconstructed from what `/build` expects to consume, not from an
> original spec of `/plan` itself. Treat the task breakdown format below as a reasonable default,
> not a verified spec — adjust once you have the real thing.

## Purpose

Take the approved technical spec (`2-technical/spec.md`) and break it into a `tasks.json` task
list that `/build` can execute layer by layer.

## Flow

1. **Precondition check** — refuse to run unless the technical spec is marked approved. No
   planning against a draft.
2. **Read the technical spec** — extract the architecture decisions, service/infra needs, and
   per-platform work implied.
3. **Break into tasks**, each tagged with:
   - `id`
   - `layer` (`1-local`, `2-managed-services`, `3-quality`) — matches the layers `/build` executes
   - `type` — `INFRA-TASK` (provisioning a managed service) vs. a normal implementation task
   - `platform` — backend / web / android / ios
   - `depends_on` — other task ids, if any
   - `parallelizable` — true only if it shares no files and no data dependency with other Layer-1
     tasks
4. **Order tasks**: Layer 1 (local, independent-where-possible) → Layer 2 (managed service
   integration, always sequential — these have side effects) → Layer 3 (quality: security,
   performance, review).
5. **Flag migrations** — if any task implies a schema change, mark it and require it lands before
   dependent Layer 2 tasks.
6. Write `tasks.json` to disk, all tasks `status: pending`.
7. Offer `/build` as the next step.

## Notes carried over from `/build`'s expectations

- `/build` filters `tasks.json` for `pending` tasks, so `/plan` should be safe to re-run with
  `--iterate` to add tasks without disturbing completed ones.
- INFRA-TASKs are consumed by `/build` Step 3.3 in a 3-tier order (managed skill → CLI → manual)
  — so `/plan` just needs to mark them as `INFRA-TASK`, not resolve how they'll be provisioned.
