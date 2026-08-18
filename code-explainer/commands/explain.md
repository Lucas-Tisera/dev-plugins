---
name: explain
description: Explains a file, function, selection, or diff — what it does, why it's likely built that way, and what's risky about it. Depth and audience adapt to what you ask for.
flags:
  --deep: Trace call sites and related files before explaining, not just the target itself
  --diff: Treat the target as a diff/PR — explain what changed and why, not just what the code does now
  --eli5: Explain in plain language, no jargon, as if to someone new to the stack
  --for-review: Skip the walkthrough, go straight to risks/smells — for reviewing someone else's PR
---

# /explain

Given a target (a file path, a function/class name, a selected block, or a diff), produce an
explanation calibrated to what was asked — not a maximal, exhaustive breakdown by default.

## Step 1 — Resolve the target

- If given a file path, read the whole file if short; if long, ask which function/section, or
  default to the top-level exports/entry points.
- If given a symbol name (function/class/component), locate its definition first.
- If given a diff or `--diff` is set, get the actual diff (git diff, or the PR's changed hunks),
  not just the final state — the explanation is about the *change*, not just the destination.
- If nothing resolves (ambiguous name, path doesn't exist), say so and ask — don't guess and
  explain the wrong thing.

## Step 2 — Decide explanation depth

Default (no flags): explain the target in isolation — what it does, its inputs/outputs, and the
non-obvious parts. This is the common case: someone wants to understand one piece quickly.

`--deep`: before explaining, trace where this is called from and what it calls into. Useful for
brownfield code where the target's purpose only makes sense in context. Mention the call chain
briefly, then explain the target itself.

`--eli5`: same content, but avoid jargon, define any term that isn't common knowledge outside this
specific stack, and prefer analogies over technical vocabulary. Good for explaining to a
non-technical stakeholder or a very junior dev.

`--for-review`: skip the neutral walkthrough. Go straight to: what could break, what's inconsistent
with the rest of the codebase's conventions, what's untested, and what you'd ask the author. This
is a review lens, not a tutorial lens.

## Step 3 — Structure the explanation

For a **normal target** (function/file/selection):
1. One-sentence summary of what it does.
2. Inputs → outputs / side effects, plainly stated.
3. The non-obvious part — the thing that isn't clear just from reading variable names. This is the
   actual value of the explanation; don't pad with restating obvious lines of code.
4. If something looks fragile, unusual, or worth double-checking, say so explicitly and say why —
   don't bury a real concern inside neutral description.

For a **diff** (`--diff` or a diff was the target):
1. One-sentence summary of the change's intent (inferred from the diff itself — what problem does
   this appear to solve).
2. What actually changed, grouped by concern (e.g. "the retry logic" / "the API contract"), not
   file-by-file — file-by-file walkthroughs bury the point in a long PR.
3. Anything that changed behavior in a way that isn't obvious from the diff alone (e.g. a changed
   default, a removed guard, a new failure mode).
4. Open questions — anything the diff leaves ambiguous that a reviewer would want answered.

## Step 4 — Calibrate to length

Keep it proportional to the target: a 15-line function gets a few sentences, not a page. A
500-line file or a large diff can run longer, but still prioritize — the 20% that's non-obvious or
risky matters more than exhaustively narrating every line. If something is genuinely simple
(e.g. straightforward CRUD), say so briefly instead of manufacturing depth that isn't there.

## What this command deliberately does NOT do

- It doesn't rewrite or refactor the code — that's a separate ask.
- It doesn't assume the code is correct — if something looks like a bug while explaining it, say so
  rather than explaining the bug as if it were intended behavior.
- In `--for-review` mode, it doesn't soften real concerns into vague language ("could potentially
  maybe") — state the concern plainly, with the specific line/pattern that triggered it.
