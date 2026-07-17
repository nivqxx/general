# Claude Code Tips - Undiscovered Features

- **`/btw`** — ask a quick side question without interrupting your current task
- **`Esc+Esc`** — rewind conversation AND code to any previous checkpoint
- **`!command`** — run shell commands directly without Claude interpreting them
- **`Ctrl+S`** — stash/restore your in-progress prompt
- **`.claude/rules/*.md`** — path-scoped instructions that only load for matching files
- **`@file` in CLAUDE.md** — import other files into your instructions dynamically
- **`/context`** — see exactly what's loaded and how many tokens it costs
- **`/goal`** — Claude loops autonomously until a condition you set is met
- **`/loop`** — run recurring checks with smart auto-pacing
- **Routines** — schedule cron jobs that fire into sessions automatically
- **PR babysitting** — Claude watches your PR, auto-fixes CI failures and responds to reviews
- **Worktree isolation** — parallel agents work on separate git branches without conflicts
- **Workflows** — fan out dozens of agents for massive parallel tasks
- **Hooks** — trigger shell commands on events (edits, tool calls, session start)
- **`--max-turns` / `--max-budget-usd`** — cap runaway loops by turns or dollar spend
