# GitHub context: structuring a repo so AI can navigate it

If your context lives in a repository - notes, decisions, project docs - AI coding tools can read it. But there is a catch that trips up almost everyone the first time.

## The pointer pattern

Giving an AI tool access to a repo is not the same as telling it what to read. A repo can have a hundred files. Access alone means the model has to guess what is relevant, and it guesses badly. What it actually needs is an explicit pointer: a known file, at a known location, that says "start here, and here is where everything important lives."

That pointer file is the whole trick. AI tools look for it by convention:

- **Claude Code** reads `CLAUDE.md` at the root (and in subdirectories) at the start of every session.
- **Cursor** reads `.cursorrules` (or files under a rules directory) at the repo root.
- **GitHub Copilot** reads `.github/copilot-instructions.md`.

The content of these files matters less than the fact that they exist and point onward. A good pointer file is short and mostly a map.

## What goes in the pointer file

```
# [Repo / project name]

What this repo is: [one line].

## Where things live
- Decisions and why we made them: context/decisions.md
- Glossary of our terms: context/glossary.md
- Active project briefs: projects/<name>/brief.md
- Reference deep-dives: reference/

## How to work in here
- [convention, e.g. "decisions go in decisions.md, newest at the top"].
- [convention, e.g. "do not edit reference/ docs - they are append-only"].

When you need context for a task, read the relevant file above first.
```

When to use it: any repo you want AI tools to treat as a knowledge base. Put this at the root and keep it current.

## Why "just give it access" fails

Three reasons, worth understanding so you do not fight them:

1. **No starting point.** Without a pointer, the model opens whatever looks relevant from the file names. File names lie.
2. **Context budget.** The model cannot read everything every time. The pointer tells it what is worth loading for the task at hand.
3. **Drift.** A pointer file is a single place to keep the map current. Scattered context goes stale invisibly; a map you maintain does not.

## The structure that works

The companion template repo [github-as-kb](https://github.com/sebastianebg/github-as-kb) is a fork-ready version of exactly this: a `context/` folder for decisions, glossary, people, and principles; a `projects/` folder for briefs and status; and a `reference/` folder for deep-dives - all stitched together by a root pointer file. Fork it, fill it in, point your tools at it.

The short version: do not make the AI guess. Give it a map, keep the map honest.
