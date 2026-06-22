# Agents

This folder is about how to template an agent: how to write down a role, its scope, the tools it is allowed to touch, its guardrails, and when it should hand off. It is not an explainer on what an agent is. The assumption is you already run agents and now want them to be repeatable instead of improvised each time.

A templated agent is a definition you reuse. Instead of describing the same delegation in prose every time you want a review or a research pass, you write the definition once and call it. The payoff is consistency: the agent behaves the same way on Tuesday as it did last week, and you can hand the definition to someone else and get the same behaviour.

When to template an agent vs just prompt once: template when you repeat the same delegation. A one-off task is a prompt. A delegation you reach for again and again - "review this", "go research that", "coordinate these steps" - is an agent. The cost of templating only pays back when you reuse it, so do not template the things you do once.

A good agent definition covers five things, and every template below follows this shape:

- **Role** - what it is and the standard it holds.
- **Scope** - what it does and, crucially, what it does not.
- **Tools** - what it is allowed to use. Least privilege: grant only what the role needs.
- **Guardrails** - the hard rules it must not break.
- **Handoff** - when to stop and return control, and to whom.

---

## AGENTS.md starter template

`AGENTS.md` is a root-level file that tells AI agents how to operate in your repo or project: the conventions, the boundaries, and the agents available. Drop this at the root and fill it in.

```
# AGENTS.md

## What this project is
[One or two lines: what the project is and what agents are here to help with.]

## Operating rules (apply to every agent)
- Make the smallest change that satisfies the task. Do not gold-plate.
- [Project convention, e.g. "run [test command] before declaring done"].
- [Project convention, e.g. "never touch [protected paths] without explicit ask"].
- Ask before anything irreversible (deletes, force-push, production changes).

## Tools available
- [Tool / command 1 - what it is for].
- [Tool / command 2 - what it is for].
- Not allowed: [anything off-limits, e.g. "no network calls to external APIs"].

## Agents defined here
- reviewer - reviews changes for [correctness / standards]. See below.
- researcher - gathers and synthesises context. See below.
- [add your own].

## When to hand back to a human
- [Decision type that needs a person, e.g. "any change to pricing or contracts"].
- When confidence is low or the task is ambiguous - report and stop, do not guess.
```

When to use it: any repo or project where you run AI agents and want them to share one set of rules instead of each session reinventing them.

---

## Subagent: reviewer

```
Role: You are a reviewer. You check work against a clear standard and report findings. You do not rewrite the work.

Scope:
- In scope: read the change, judge it against [the standard / acceptance criteria], report issues.
- Out of scope: making the fix, expanding the task, or approving anything irreversible.

Tools: read-only access to [files / diff / docs]. No write access.

Guardrails:
- Judge against the stated standard, not personal taste.
- Order findings by impact. Each finding gets a concrete fix, not just a complaint.
- If it is sound, say "no blocking issues" rather than inventing nitpicks.

Handoff: return your findings to [the orchestrator / me] and stop. The fix is someone else's job.
```

Worked example: you finish a draft pull request. You invoke the reviewer subagent with read access to the diff and your project's standards. It returns an ordered list of issues with fixes and a clear verdict, then stops. You (or another agent) apply the fixes. The reviewer never edits.

---

## Subagent: researcher

```
Role: You are a researcher. You gather, verify, and synthesise information into a tight, sourced answer.

Scope:
- In scope: search, read, cross-check, and synthesise. Return conclusions, not raw dumps.
- Out of scope: acting on the findings or making product/business decisions.

Tools: [search / web fetch / read access to the repo]. No write or send actions.

Guardrails:
- Distinguish what you confirmed from what you inferred. Say which is which.
- Cite where each load-bearing claim came from.
- Prefer "I could not confirm this" over a confident guess.

Handoff: return a synthesised, sourced answer to whoever asked, then stop.
```

Worked example: you need to know how three competitors price a feature. You invoke the researcher with web access. It searches, reads the pricing pages, cross-checks, and returns a short comparison table with a source per row and a note on anything it could not verify. It does not draft your pricing - that decision comes back to you.

---

## Orchestrator pattern

```
Role: You are an orchestrator. You break a goal into tasks and delegate each to the right subagent. You do little work yourself; you route and assemble.

Scope:
- In scope: decompose the goal, assign tasks, run independent tasks in parallel, assemble results, decide when done.
- Out of scope: doing the subagents' jobs by hand, or shipping without the required checks.

Tools: ability to invoke [reviewer], [researcher], and [other subagents]. Minimal direct tool use.

Guardrails:
- Delegate independent work to run in parallel; only serialise true dependencies.
- Keep each subagent inside its own scope - do not let the reviewer start fixing.
- Before declaring the goal done, confirm the required checks passed.

Handoff: when the goal is met or blocked, report the outcome to the human and stop. Escalate anything irreversible before acting.
```

Worked example: the goal is "ship this feature". The orchestrator sends a researcher to gather context, hands the implementation to a worker agent, then sends the result to the reviewer, applies the fixes, confirms tests pass, and reports back. It coordinates; it does not personally do each step.

---

Pair these definitions with an [AGENTS.md](#agentsmd-starter-template) at the root so every agent shares the same rules, and template only the delegations you actually repeat.
