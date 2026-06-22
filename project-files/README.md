# Project-context files

A project-context file is the document that answers "what does an AI need to know about me and this work to be useful from the first message?" You write it once. Then you attach it to a Claude Project, drop it in as a `CLAUDE.md` or `.cursorrules`, or paste it at the top of a conversation. Either way you stop re-explaining your situation every single time.

The trap people fall into is writing a novel. Keep it tight. The model needs the load-bearing facts, not your life story.

Below are three templates for the common cases. Fill in the `[brackets]` and delete anything that does not apply.

---

## Template 1: About me (a personal context doc)

```
# Context about me

Who I am: [name, role, and the one-line version of what I do].
What I am usually trying to do: [the recurring kinds of work you bring to AI].
My audience / stakeholders: [who you are usually writing or deciding for].

How I like to work:
- Tone: [direct / warm / formal].
- Format default: [bullets / short memos / tables] unless I ask otherwise.
- I value: [specific judgment over generic advice / speed / rigour].

Things to know:
- [domain-specific fact 1, e.g. "we operate in regulated healthcare"].
- [constraint, e.g. "I am non-technical - explain code in plain language"].

What I do not want: [pet peeves, e.g. hedging, corporate cliche, padding].
```

When to use it: your reusable personal briefing. Attach it to any general-purpose AI workspace so the model knows you.

---

## Template 2: About this project

```
# Project: [project name]

What it is: [one or two sentences - what this project actually is].
Why it exists: [the problem it solves / the outcome it is chasing].
Current stage: [idea / building / launched / scaling].

Who it is for: [the users or customers].
Who is involved: [key people and their roles, if relevant].

Key facts the model should hold:
- [fact, e.g. "the product is a B2B scheduling tool for clinics"].
- [fact, e.g. "we are pre-revenue, optimising for learning not scale"].
- [constraint, e.g. "anything customer-facing must be GDPR-safe"].

Where things stand: [the current focus or open questions].

When I ask for help, default to: [the lens you usually want, e.g. "what moves us toward our next milestone"].
```

When to use it: one per active project. This is what goes in a Claude Project's knowledge, a `CLAUDE.md`, or a `.cursorrules`.

---

## Template 3: Working agreement (how the model should behave on this project)

```
# How to work with me on [project]

Always:
- [behaviour, e.g. "lead with a recommendation, then the reasoning"].
- [behaviour, e.g. "flag assumptions explicitly"].

Never:
- [anti-pattern, e.g. "invent facts - say 'I do not know' instead"].
- [anti-pattern, e.g. "give me a wall of options with no recommendation"].

When uncertain:
- [what you want, e.g. "state your assumptions and proceed" or "ask me first"].

Definition of good output here: [what 'done well' looks like for this project].
```

When to use it: when the default behaviour keeps missing and you want explicit rules of engagement, not just facts.

---

These pair naturally with a [system prompt](../system-prompts/): the system prompt sets the persona, the project-context file sets the world it operates in.
