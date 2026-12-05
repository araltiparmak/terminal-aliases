# 🚀 Terminal Aliases

> Life is short. Type less, do more.

A collection of time-saving terminal shortcuts for developers who value their most precious resources - ⌛ time and 🧠 willpower.

## Why Aliases?

As developers, we type the same long commands hundreds of times each day:

```
git status                 → gs
docker compose up          → dcu
terraform plan             → tp
```

**Result**: Less typing, more creating. Save minutes every day and preserve your mental willpower for problems that actually matter.

## Quick Setup

1. Clone this repository to your preferred location:

```bash
# Choose a location that works for you:
git clone https://github.com/araltiparmak/terminal-aliases.git PATH_TO_REPO

# Example:
# git clone https://github.com/araltiparmak/terminal-aliases.git ~/dev/terminal-aliases
```

2. Add to your shell config, replacing `PATH_TO_REPO` with your actual path:

**Zsh/Bash** (in `.zshrc`, `.bashrc`, or `.bash_profile`):

```bash
source PATH_TO_REPO/aliases

# Example:
# source ~/dev/terminal-aliases/aliases
```

## Available Categories

- **General**: Navigate directories, edit config files
- **Claude**: Launch Claude Code, update skills (`us`), work report (`worklog`), trim what loads into Claude's context (`eliminate`)
- **Git**: Streamline your git workflow
- **Package Managers**: Run yarn/npm/pnpm commands faster
- **Terraform / Terragrunt**: Infrastructure as code shortcuts
- **Docker**: Manage containers and images quickly
- **mise**: Install and pin tool versions (`mi`, `mu`)
- **Java / Gradle**: Common JVM build commands
- **Special Functions**: `mc` (mkdir + cd), `ij` (open a folder in IntelliJ IDEA, defaults to `.`), `ua` (pull latest aliases and re-source), `bu` (update Homebrew and mise tools, then clean up), `ports` (list processes listening on a port)

## React Scaffolding (`cra`)

`cra <kebab-case-name>` scaffolds a new React + Vite + TS + Tailwind v4 project at `~/dev/<name>` using pnpm, wires up a `@/` import alias, pins a free dev-server port, and makes the initial commit.

**Requirements:**

- Node 24.x
- pnpm, pinned to major version 10 via corepack (handled automatically by the script)

```bash
cra my-new-app
```

The script lives in the `react-app` skill of [claude-harness](https://github.com/araltiparmak/claude-harness) at `skills/dev/react-app/cra.sh`, so clone that repo to `~/dev/claude-harness` too. Run `cra --help` for details.

## Claude Code helpers (`us`, `worklog`, `eliminate`)

These aliases run scripts from [claude-harness](https://github.com/araltiparmak/claude-harness), so clone that repo to `~/dev/claude-harness` too.

| Alias | Script | What it does |
|---|---|---|
| `us` | `scripts/update/update.sh` | Pulls claude-harness and the other skill repos, and links the skills into `~/.claude/skills` |
| `worklog` | `skills/worklog/worklog.py report` | Writes this month's report of your Claude Code work and opens it. Add `last-month` or a first day (`YYYY-MM-DD`) for another period |
| `eliminate` | `skills/eliminate/eliminate.py` | Lists the plugins, MCP servers and skills that load into each session, with their token cost, so you can pick what to remove |

## 📜 License

MIT