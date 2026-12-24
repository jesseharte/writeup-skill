# writeup

A [Claude Code](https://claude.com/claude-code) skill that researches a question on the web with parallel subagents and condenses the findings into a short, sourced Markdown writeup.

## Install

```bash
git clone https://github.com/jesseharte/writeup-skill.git ~/.claude/skills/writeup
```

## Use

```
/writeup "How should we evaluate a RAG system in production?" words=800 sources=20 max_age=2y
```

Only the question is required. [SKILL.md](SKILL.md) lists all parameters and their defaults.

## How it works

1. Splits the question into independent angles.
2. Researches the angles in parallel and records every source in notes.
3. Has a separate subagent write the text within the word budget, with numbered citations.
4. Checks word count, source count, dates and citations.

The writeup goes to `writeups/<slug>.md` in the current directory, with the research notes next to it.

## Companion skill

The writing step reads style rules from a separate skill at `~/.claude/skills/english/SKILL.md`, which is not included here. Provide your own, or remove the references to it from `SKILL.md`.
