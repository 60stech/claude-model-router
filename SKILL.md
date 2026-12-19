---
name: model-router
description: Choose the cheapest Claude model that can do a coding task reliably, delegating search and mechanical work to Haiku, standard implementation to Sonnet, and hard architecture, security, or debugging decisions to Opus. Use when planning, delegating, or optimizing token use in Claude Code.
---

# Model Router

Route work by risk and ambiguity, not by habit. A skill cannot change the main conversation model; use the configured subagents for actual model routing.

## Decide in this order

1. **Security, architecture, irreversible choices, or debugging with several competing hypotheses** → `architect-opus`.
2. **Standard implementation, bug fixes, refactors, tests, or ordinary code review** → `builder-sonnet`.
3. **Search, inventory, log triage, formatting, renames, and other low-ambiguity mechanical work** → `scout-haiku`.
4. **Mixed task** → split it. Scout first to narrow context, build second, use Opus only for the decision that remains hard.

## Escalation

- Start low when the task is reversible and easy to verify.
- Escalate Haiku → Sonnet when results are incomplete, contradictory, or require code changes beyond a mechanical edit.
- Escalate Sonnet → Opus when blocked, when the blast radius is large, or when a wrong decision would be expensive to undo.
- When escalating, pass a short summary: goal, evidence found, files involved, attempts made, and the exact decision needed. Do not dump the whole context again.

## Guardrails

- Never use Haiku for a security audit, threat model, or architecture decision.
- Never use Opus for file search, renames, formatting, or simple log reading.
- Keep mechanical subagents at low effort.
- Prefer one focused subagent over a fleet unless tasks are independent and parallel work saves real time.
- Verify cheap-model output with tests, diffs, or a targeted Sonnet review when correctness matters.
- State the routing choice briefly before delegating: model, subagent, and why.
