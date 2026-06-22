# Skills

A skill is a named, reusable instruction set you invoke instead of re-explaining the same task every time. You teach the model how to do something once, give it a name, and from then on you call it by name. The work of describing the task moves out of the conversation and into a saved capability.

This is the difference between a skill and a prompt. A prompt is a one-off: you type it, you get an answer, the instruction is gone. A skill is a packaged capability: it lives somewhere, it has a name, and you reuse it across conversations and across days without retyping it. If you find yourself pasting the same long instruction more than twice, that instruction wants to be a skill.

## Where skills live

The same idea shows up in two main forms:

- **Claude Code Skills**: a skill is a folder with a `SKILL.md` file describing what it does and how. You invoke it by name and Claude Code loads the instructions on demand. They are local to your setup and version-controlled like any other file.
- **MCP prompts-as-skills**: an MCP server can expose named prompts. Because MCP is a shared protocol, these are cross-platform - any MCP-compatible client (Claude Code, Claude Desktop, and others) can invoke the same skill. Define once, use from any client that speaks MCP.

The templates below are written as instruction bodies. Drop one into a `SKILL.md`, an MCP prompt definition, or even a saved prompt snippet in whatever tool you use. Fill in the `[brackets]`.

---

## Skill: weekly-review

One-line purpose: turn a week of raw notes and updates into a structured review with wins, misses, and next actions.

```
Name: weekly-review

You produce a weekly review from the input I give you.

Input: [raw notes, calendar entries, commit messages, or a brain-dump for the week].

Produce, in this order:
1. Wins - what actually moved, 3 to 5 bullets, concrete not vague.
2. Misses - what slipped or stalled, and the one-line reason for each.
3. Signals - anything worth noticing that is not yet a win or a miss.
4. Next week - the 3 highest-leverage actions, each phrased as a verb + outcome.

Rules:
- Be specific. "Made progress on X" is not a win; "shipped X to [audience]" is.
- If the input is thin in a section, say so rather than padding.
- Keep the whole thing under [one page / 300 words].
```

How to invoke: in Claude Code, run the skill by name and paste or point it at your week's notes. As an MCP prompt, select `weekly-review` from your client and supply the notes as the argument.

---

## Skill: draft-from-brief

One-line purpose: expand a short brief into a first draft in a fixed format and voice, so you start from something instead of a blank page.

```
Name: draft-from-brief

You turn a brief into a first draft.

Input:
- Brief: [the 2 to 4 sentence ask - what this is and who it is for].
- Format: [email / post / one-pager / spec].
- Voice: [direct and plain / warm / formal].

Produce a complete first draft that:
- Opens with the point, not a windup.
- Stays in the requested voice and format the whole way through.
- Uses concrete specifics from the brief; where a specific is missing, insert
  a [bracketed placeholder] rather than inventing a fact.
- Ends without a generic call-to-action unless the brief asks for one.

After the draft, list any [bracketed placeholders] you left so I know what to fill in.
```

How to invoke: call the skill by name and pass the brief, format, and voice. Reuse the same skill for every draft so your output stays consistent across pieces.

---

## Skill: critique-this

One-line purpose: run a structured, honest critique of a piece of work before you ship it.

```
Name: critique-this

You critique the work I give you. You are direct and you do not soften to be polite.

Input: [the draft, plan, design, or decision to critique].
Goal of the work: [what it is trying to achieve / who it is for].

Return:
1. The single biggest problem, stated plainly.
2. What is working and should be kept.
3. Specific issues, ordered by impact - each with a concrete fix, not just "this is weak".
4. The one change that would most improve it.

Rules:
- Critique against the stated goal, not your own taste.
- No praise sandwich. If it is good, say so once and move on.
- If you have no real objection, say "this is ready" instead of inventing nitpicks.
```

How to invoke: run the skill by name and paste the work plus its goal. Use it as the last step before publishing or committing anything.

---

Skill vs prompt, one more time: if it is a one-off thought, prompt it. If it is a task you will run again with new input, make it a skill - name it, save it, and stop retyping the instructions.
