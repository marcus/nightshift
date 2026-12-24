---
sidebar_position: 8
title: CLI Reference
---

# CLI Reference

## Core Commands

| Command | Description |
|---------|-------------|
| `nightshift setup` | Guided global configuration |
| `nightshift run` | Execute scheduled tasks |
| `nightshift preview` | Show upcoming runs |
| `nightshift budget` | Check token budget status |
| `nightshift task` | Browse and run tasks |
| `nightshift doctor` | Check environment health |
| `nightshift status` | View run history |
| `nightshift logs` | Stream or export logs |
| `nightshift stats` | Token usage statistics |
| `nightshift daemon` | Background scheduler |

## Run Options

`nightshift run` shows a preflight summary before executing, then prompts for confirmation in interactive terminals.

```bash
nightshift run                          # Preflight + confirm + execute (1 project, 1 task)
nightshift run --yes                    # Skip confirmation
nightshift run --dry-run                # Show preflight, don't execute
nightshift run --max-projects 3         # Process up to 3 projects
nightshift run --max-tasks 2            # Run up to 2 tasks per project
nightshift run --random-task            # Pick a random eligible task
nightshift run --ignore-budget          # Bypass budget limits (use with caution)
nightshift run --project ~/code/myapp   # Target specific project (ignores --max-projects)
nightshift run --task lint-fix          # Run specific task (ignores --max-tasks)
```

| Flag | Default | Description |
|------|---------|-------------|
| `--dry-run` | `false` | Show preflight summary and exit without executing |
| `--yes`, `-y` | `false` | Skip confirmation prompt |
| `--max-projects` | `1` | Max projects to process (ignored when `--project` is set) |
| `--max-tasks` | `1` | Max tasks per project (ignored when `--task` is set) |
| `--random-task` | `false` | Pick a random task from eligible tasks instead of the highest-scored one |
| `--ignore-budget` | `false` | Bypass budget checks with a warning |
| `--project`, `-p` | | Target a specific project directory |
| `--task`, `-t` | | Run a specific task by name |

Non-interactive contexts (daemon, cron, piped output) skip the confirmation prompt automatically.

## Preview Options

```bash
nightshift preview                                             # Default view
nightshift preview -n 3                                        # Next 3 runs
nightshift preview --project ~/code/myapp --task lint-fix      # Preview lint-fix for one project
nightshift preview --long                                      # Show full plan prompts
nightshift preview --explain                                   # Show budget and task-filter diagnostics
nightshift preview --plain                                     # No pager
nightshift preview --json                                      # JSON output with full plan prompts
nightshift preview --write ./dir                               # Write plan prompts to files
```

| Flag | Default | Description |
|------|---------|-------------|
| `--runs`, `-n` | `3` | Number of upcoming runs to preview. Must be a positive integer. |
| `--project`, `-p` | Configured projects or the current directory | Preview only the specified project directory. |
| `--task`, `-t` | Automatic task selection | Preview only the specified task type, such as `lint-fix`. |
| `--long` | `false` | Show full plan prompts in text output. The default text view truncates long prompts. |
| `--explain` | `false` | Show budget and task-filter diagnostics in text output, including task eligibility details such as cost estimates and cooldowns. |
| `--plain` | `false` | Print text output directly without the gum pager. |
| `--json` | `false` | Output JSON with full plan prompts and available diagnostics. |
| `--write` | | Write full plan prompts to files in the specified directory, creating it if needed. |

## Task Commands

```bash
nightshift task list              # All tasks
nightshift task list --category pr
nightshift task list --cost low --json
nightshift task show lint-fix
nightshift task show lint-fix --prompt-only
nightshift task run lint-fix --provider claude
nightshift task run lint-fix --provider codex --dry-run
```

## Budget Commands

```bash
nightshift budget                 # Current status
nightshift budget --provider claude
nightshift budget snapshot --local-only
nightshift budget history -n 10
nightshift budget calibrate
```

## Global Flags

| Flag | Description |
|------|-------------|
| `--verbose` | Verbose output |
| `--provider` | Select provider (claude, codex) |
| `--timeout` | Execution timeout (default 30m) |
