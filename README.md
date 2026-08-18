# code-plugins

A Claude Code plugin marketplace with two plugins:

- **[sdd-kit](./sdd-kit)** — a spec-driven development workflow (`/spec` → `/plan` → `/build`) with
  layered execution and blocking quality gates.
- **[code-explainer](./code-explainer)** — a single command (`/explain`) that explains a file,
  function, selection, or diff at a depth and lens (walkthrough, ELI5, or review) that adapts to
  what you ask for.

## Quick start

```bash
# 1. Register this repo as a marketplace
/plugin marketplace add <your-username>/code-plugins

# 2. Install whichever plugin(s) you want, globally (available in every project)
claude plugin install sdd-kit@lucas-plugins --scope user
claude plugin install code-explainer@lucas-plugins --scope user

# 3. Verify
/plugin list
```

> The marketplace's internal name is `lucas-plugins` (set in
> [`.claude-plugin/marketplace.json`](./.claude-plugin/marketplace.json)) — that's the name to use
> after the `@` when installing, regardless of what this repo is called on GitHub.

## What's in each plugin

### sdd-kit

Three commands, meant to be run in order on a feature:

| Command  | Does                                                                                                                                                                                                           |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/spec`  | Two-gate spec process: a functional spec (capabilities only, no tech names) and a technical spec (architecture, delegated to specialized subagents), each requiring explicit approval before moving on.        |
| `/plan`  | Converts an approved technical spec into an ordered, layered task list (`tasks.json`). _Reconstructed from what `/build` expects as input — see the note in [`commands/plan.md`](./sdd-kit/commands/plan.md)._ |
| `/build` | Executes tasks layer by layer (local → managed services → quality), with a blocking quality gate — critical, major, and minor findings all mandatory — after every single task.                                |

The stack it targets isn't hardcoded — each project declares its own approved services in a
`PROJECT.md` (see [`PROJECT.md.example`](./sdd-kit/PROJECT.md.example)), and the plugin's
`infra-architect` subagent only picks from that list.

Full design notes: [`sdd-kit/README.md`](./sdd-kit/README.md).

### code-explainer

One command:

| Command    | Does                                                                                                                            |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `/explain` | Explains a file, function, selection, or diff — what it does, why it's likely built that way, and what's worth double-checking. |

Flags: `--deep` (trace call sites before explaining), `--diff` (explain a change, not just a
state), `--eli5` (plain language, no jargon), `--for-review` (skip the walkthrough, go straight to
risks and smells).

## Repo structure

```
code-plugins/
├── .claude-plugin/
│   └── marketplace.json       ← catalog: lists both plugins below
├── sdd-kit/
│   ├── .claude-plugin/plugin.json
│   ├── commands/               (spec.md, plan.md, build.md)
│   ├── agents/                 (role-based subagents)
│   ├── PROJECT.md.example
│   └── README.md
└── code-explainer/
    ├── .claude-plugin/plugin.json
    ├── commands/                (explain.md)
    └── agents/                  (code-archaeologist.md)
```

## License

MIT — use, fork, adapt freely.
