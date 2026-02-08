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

## Quick Start (about 5 minutes)

1. Copy the required files into the root of your project:
	- `CLAUDE.md`
	- `skills.sh`
	- `prompts/`
	Your project should resemble:
	```
	your-project/
	├── src/
	├── package.json
	├── CLAUDE.md
	├── skills.sh
	└── prompts/
	```
2. Open Claude Code in that project directory. It will automatically read `CLAUDE.md` (role and rules) and `skills.sh` (structured reasoning). No additional setup is required.
3. Run the first scan:
	- Open `prompts/scan.md`
	- Copy its contents into Claude Code
	- Run it
	Claude will map the repository, build a mental model, and surface architectural and code smells. This step only reports findings; it does not apply fixes.
4. Review the results: expect a high-level understanding of the repo, specific problem areas, and references to files or folders. If anything is unclear, ask Claude to restate a finding in simpler terms.
5. Continue the workflow (recommended order):
	- `prompts/summary.md` → explain what the repo does
	- `prompts/debt.md` → prioritize what matters most
	- `prompts/refactor.md` → propose focused fixes
	- `prompts/diff-review.md` → analyze a git diff or PR

---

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
