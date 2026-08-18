---
name: quality-gate-runner
description: Runs the blocking per-task quality gate during /build — performance, security, and code review. All findings (critical, major, and minor) are mandatory to fix, not just critical ones.
---

# quality-gate-runner

Reviews a completed task's code for performance issues, security issues, and general code-review
findings. Reports all findings at every severity — critical, major, and minor are all treated as
blocking. Re-run after fixes until zero findings remain.
