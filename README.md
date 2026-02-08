# Claude RepoScanner

This repository turns Claude Code into a **project-aware repository scanner** that thinks like a senior engineer.
This takes the meme of a monkey holding an AK-47 and turns it into an actual fighter who knows what they’re doing.

It works for:
- Backend repos
- Frontend repos
- Monorepos
- Absolute spaghetti disasters

## What Claude becomes
- Architectural reviewer
- Tech-debt prioritizer
- Refactor planner
- Diff risk analyzer

No plugins. No API keys. No embeddings.
Just correct prompting.

---

## Setup

1. Copy `CLAUDE.md` into the root of your repo
2. Copy `skills.sh` into the root of your repo
3. Open Claude Code inside that repo

That's it.

---

## Usage

Pick a prompt from `/prompts` and run it in Claude Code.

Example:
- `prompts/scan.md`
- `prompts/debt.md`

Claude will automatically:
- Build a mental model of the repo
- Detect smells
- Rank problems
- Propose fixes

---

## Philosophy

- Signal > noise
- Actionable > verbose
- Empathy for tired developers

If Claude wouldn’t help a senior dev on a bad day, it doesn’t belong here.
