# ai-context-templates

Ready-to-use system prompts and project-context templates so your AI tools arrive pre-briefed.

This is part of the "Working with Generative AI" learning series. The idea is simple: most poor AI output is not a model problem, it is a briefing problem. The model does not know who you are, what you are working on, or what "good" looks like for you. These templates fix that once so you stop re-explaining yourself in every conversation.

## What is in here

| Folder | What it gives you |
|--------|-------------------|
| [system-prompts](system-prompts/) | Role-based system prompts: drop one in and the model takes on a consistent persona and standard |
| [project-files](project-files/) | Project-context doc templates: the "what an AI needs to know about me and this project" document |
| [github-context](github-context/) | How to structure a repo so AI tools can actually navigate it |
| [skills](skills/) | Reusable, named instruction sets you invoke instead of re-explaining a task every time |
| [agents](agents/) | Templates for defining reusable agents and subagents - role, scope, tools, guardrails, handoff |
| [automations](automations/) | Recipes for wiring AI into automated workflows, no-code and code, with human checkpoints |
| [schedules](schedules/) | Patterns for scheduled and recurring AI work that runs on a timer without you |

## Where these go

The "system prompt" and "project context" ideas show up in every major tool, just under different names:

- **Claude Projects**: paste a system prompt into the project's custom instructions, and put your project-context doc in as project knowledge. Every chat in that project inherits both.
- **Cursor**: put project context in a `.cursorrules` file (or the newer rules files) at the root of your repo. Cursor loads it automatically.
- **Claude Code**: put project context in a `CLAUDE.md` file. It is read at the start of every session in that directory.
- **ChatGPT and others**: use custom instructions / a custom GPT for the system prompt, and paste project context at the top of a conversation.

The names differ. The pattern is the same: a stable persona (system prompt) plus stable facts about your world (project context), set once, reused everywhere.

## How to use it

1. Pick a [system prompt](system-prompts/) that matches the role you want the model to play.
2. Fill in the `[bracketed]` blanks with your specifics.
3. Build a [project-context doc](project-files/) for the thing you are working on.
4. If your context lives in a repo, structure it so AI tools can find it - see [github-context](github-context/).

Start with whichever folder matches your most immediate need.
