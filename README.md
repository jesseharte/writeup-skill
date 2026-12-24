# writeup

A [Claude Code](https://claude.com/claude-code) skill that researches a question on the web with parallel subagents and condenses the findings into a short, sourced Markdown writeup.

## Install

```bash
git clone https://github.com/jesseharte/writeup-skill.git ~/.claude/skills/writeup
```

## Use

```
/writeup "Do four-day work weeks affect productivity?"
/writeup "What caused the 1973 oil crisis?" words=800 sources=15 max_age=none
/writeup "How should we evaluate a RAG system in production?" max_age=1y audience="senior engineers"
```

Only the question is required. [SKILL.md](SKILL.md) lists all parameters and their defaults.

## How it works

1. Splits the question into independent angles.
2. Researches the angles in parallel and records every source in notes.
3. Has a separate subagent write the text within the word budget, with numbered citations.
4. Checks word count, source count, dates and citations.

The writeup goes to `writeups/<slug>.md` in the current directory, with the research notes next to it.

## License

[MIT](LICENSE)
