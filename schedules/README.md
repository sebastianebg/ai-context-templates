# Schedules

Patterns for AI that runs on a timer, without you. An automation reacts to an event; a schedule fires on its own clock - every morning, every N minutes, overnight. This is how you get work that is waiting for you when you sit down instead of work you have to remember to start.

A few shapes this takes:

- **Cron-style scheduled agents**: a job wired to a cron expression (`0 7 * * 1-5` is weekdays at 7am). The scheduler wakes the agent, it runs, it reports, it sleeps. This is the workhorse pattern and it runs anywhere you can set a cron entry or a scheduled trigger.
- **Scheduled cloud agents**: tools like Claude Code's `/schedule` routines run an agent in the cloud on a recurring schedule, so it fires even when your machine is off. Same cron idea, hosted.
- **Polling loops**: a loop (such as Claude Code's `/loop`) that re-checks something on an interval until a condition is met, then acts or stops. Use this when you are waiting for a state to change rather than waiting for a clock.
- **Overnight batch work**: a long single run kicked off at night to chew through a queue while you sleep, with a report ready in the morning.

Each template below is fill-in-ready. Set the schedule, drop in the prompt, decide what it is allowed to do unattended.

---

## Template 1: recurring digest

Use for: a standing summary that should land at a fixed time. "Every weekday 7am, summarize X and send it to me."

```
Schedule: 0 7 * * 1-5   (weekdays, 07:00 local)

Task:
You produce my morning digest.

Gather: [the sources - e.g. unread in [inbox], new items in [tool], yesterday's [metrics]].

Produce, under [200 words]:
- Top 3 things that need my attention today, each one line.
- Anything time-sensitive or due, called out first.
- One line on [the metric I track] vs yesterday.

Deliver to: [email / Slack #channel / a note file].
If there is nothing worth reporting in a section, say "nothing" - do not pad.
```

Safe to run unattended: yes. It reads and reports; it does not change anything. The worst case is a thin digest, not a wrong action.

---

## Template 2: polling watcher

Use for: waiting on a state change. "Check Y every N minutes until [condition], then act."

```
Schedule: every [N] minutes, stop after [max duration / when condition met].

Task:
You watch [the thing - e.g. a deploy status, a queue depth, a page for a change].

Each run:
1. Check [the source] for [the condition, e.g. "status == done" or "new item appeared"].
2. If the condition is NOT met: log one line and stop this run. Do nothing else.
3. If the condition IS met:
   - [the action, e.g. "post 'X is ready' to [#channel]"].
   - Stop the loop. Do not keep polling.

Never take the action more than once. If unsure whether the condition is met, report and wait rather than acting.
```

Safe to run unattended: the watching is. The action on trigger depends - notifying is safe; anything that changes state (deploying, sending, deleting) should either need a human confirm or be narrow and reversible.

---

## Template 3: overnight batch job

Use for: a long run that processes a backlog while you are away. "Process the queue overnight, report at 9am."

```
Schedule: start 23:00, report ready by 09:00.

Task:
You process [the queue / list / dataset] overnight.

For each item:
- [the per-item work, e.g. "classify, draft a response, attach a confidence score"].
- Do NOT take any irreversible action. Stage results; do not send, publish, or delete.

At the end, produce a report:
- Processed: [count]. Skipped/failed: [count] with reasons.
- Items needing my review (low confidence or edge cases): list them.
- Nothing was sent or published - everything is staged for my approval.

Deliver the report to: [email / a file / Slack] by 09:00.
```

Safe to run unattended: the processing is, because it stages instead of acts. The morning report is the human checkpoint - you approve before anything staged goes live.

---

## Guardrail: unattended vs needs-review

The dividing line is reversibility and audience.

Safe to run fully unattended:
- Reading, gathering, summarising, classifying.
- Writing to a private draft, note, or staging area.
- Notifying you or your team.

Needs a human before it acts:
- Anything sent to an external party (emails, customer messages, posts).
- Anything that changes shared or production state (deploys, deletes, record updates, payments).
- Anything where a wrong call is expensive or hard to undo.

The reliable pattern for unattended AI: let the schedule do the gathering and drafting, and make the final irreversible step either staged for your approval or gated behind an explicit confirm. Earn autonomy on a long run of good results before you remove the checkpoint.
