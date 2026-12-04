# last30days — note

This folder holds the skill's method (SKILL.md + references), NOT the full
engine. The skill only runs as written with its Python engine installed.

Full install (Claude Code, Codex, Cursor, Gemini CLI, …):

```
npx skills add mvanhorn/last30days-skill -g
```

- Reddit, Hacker News, Polymarket and GitHub work with no key.
- X, YouTube, TikTok and others need keys / a browser session (setup wizard).
- Source: https://github.com/mvanhorn/last30days-skill — MIT, author mvanhorn.
- The `scripts/` (Python engine, ~5 MB) and `assets/` (~14 MB) were
  deliberately not copied here; install from upstream to get them.
