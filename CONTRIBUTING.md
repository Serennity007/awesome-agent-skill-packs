# Contributing

One skill repository or official catalog per pull request. Describe the concrete job it performs, supported agent runtimes (Claude Code, Codex, Cursor, OpenCode, Gemini CLI, etc.) and whether it can execute shell commands or modify files. Link the canonical public repository. Edit `data/catalog.json`, then run:

```bash
python scripts/build.py
python scripts/build.py --check
python -m unittest discover -s tests -v
```

`README.md` and `README.zh-CN.md` are generated; do not edit them by hand. Prompt dumps, jailbreaks and unverifiable star-farmed repositories are out of scope. Read bundled scripts before recommending installation.
