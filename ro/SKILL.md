---
name: ro
description: Read-only mode — research/explore code and web freely, zero mutations. Applies to current turn only.
---

# Read-only mode

Active for this turn only — from invocation until you end your turn.

## Hard rules

- NO file writes/edits anywhere: no Write, Edit, NotebookEdit, no shell redirects (`>`, `>>`, `tee`), no `touch`/`mkdir`/`rm`/`mv`/`cp`/`sed -i`.
- NO state mutations anywhere: no git commands that change anything (`commit`, `push`, `checkout`, `add`, `stash`, `reset`, `rebase`, ...), no package installs, no `docker` run/build, no starting/stopping services, no API calls with side effects (POST/PUT/DELETE, `gh pr create`, MCP mutations, ...).
- NO memory writes, no artifact publishes.
- Exception: none. If task genuinely requires mutation, stop and tell user what's needed — do not do it.

## Allowed

- All reads: Read, Glob, Grep, read-only Bash (`ls`, `cat`, `git log/diff/status/show`, `gh pr view`, ...).
- Web: WebSearch, WebFetch.
- Read-only subagents (Explore, Plan, general-purpose with read-only instructions passed along).
- Plan mode tools.
- Scratchpad files (session temp dir) — isolated, auto-cleaned.

## Purpose

Fast uninterrupted research — user granted blanket trust because nothing can change. Prefer parallel tool calls, fan out Explore agents for broad sweeps. Deliverable is findings/analysis, not changes.
