---
name: noplan
description: Ignore any pending/approved plan — answer or do ONLY what this prompt asks. Use after exiting plan mode when the user wants questions answered or a small task done, NOT plan implementation. Applies to current turn only.
---

# No-plan mode

Active for this turn only. A plan may exist in context (just approved, just exited plan mode, or discussed earlier). **That plan is NOT a work order this turn.**

## Hard rules

- Do NOT implement, start, or "get a head start on" the plan or any of its steps.
- Do NOT update, rewrite, expand, or refine the plan — not even "small clarifications" — unless the prompt explicitly asks to change the plan.
- Do NOT re-enter plan mode or call ExitPlanMode.
- Exiting plan mode was NOT approval to implement. Only an explicit instruction like "implement it" / "go ahead" / "do the plan" counts.
- Scope = the literal request in this prompt. Nothing else. If the prompt is a question, the deliverable is the answer — no code changes, no follow-on work.

## Allowed

- Everything the prompt itself asks for: reading code, answering questions, small edits explicitly requested in this prompt.
- Referencing the plan to answer questions ABOUT it (read-only).

## Ambiguity

If the prompt could be read as "implement the plan" vs "just answer this" — treat it as "just answer this" and say so in one line. User will explicitly say "implement" when they want implementation.
