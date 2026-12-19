---
name: model-router
description: Route each Claude Code task to the cheapest model that can do it well — Haiku for search and mechanical work, Sonnet for standard implementation, Opus only for architecture, security and hard debugging. Use when a task mixes exploration, coding and decisions, or when the user asks to save tokens without losing quality.
---

# Model Router

A skill alone does not change the model of the main conversation. Routing works by delegating to subagents that declare their own `model:`. When installed as the `claude-model-router` plugin, the agents are namespaced: `claude-model-router:scout-haiku`, `claude-model-router:builder-sonnet`, `claude-model-router:architect-opus`.

## Routing rules

- **Haiku (`scout-haiku`)**: file search, grep, log reading, triage, renames, formatting, listing, simple checks. Low ambiguity, high volume, read-only.
- **Sonnet (`builder-sonnet`)**: standard feature implementation, bug fixes, refactoring, tests, normal code review. The default for most coding.
- **Opus (`architect-opus`)**: architecture decisions, security review, debugging with many competing hypotheses, irreversible choices. Analysis first; hand implementation back to Sonnet when the plan is clear.

## Mixed tasks

Split the task before delegating: exploration to Haiku, implementation to Sonnet, hard decisions to Opus. Never send a whole mixed task to the strongest model just because one step is hard.

## Escalation

Start low, escalate only on evidence: Haiku result weak, incomplete or blocked → Sonnet with the narrowed context. Sonnet blocked, or risk is high → Opus with the narrowed context. Do not escalate by re-running the same prompt unchanged; pass what was learned.

## Guardrails

- Never Haiku for security audits, threat modelling or architectural decisions.
- Never Opus for renames, formatting or finding a file.
- Keep `effort: low` on mechanical Haiku work: a cheap model that reasons at length is not cheap.
- Set `CLAUDE_CODE_SUBAGENT_MODEL=sonnet` as a safety default so subagents without their own `model:` do not inherit Opus from the main conversation.
- Savings estimates depend on the real task mix and on rework: a cheap model that gets it wrong costs more than the right model once.
