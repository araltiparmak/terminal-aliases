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

## How It Fits Together

Your shell sources `aliases` once at startup; `ua` pulls this repo and sources it again. Most aliases are plain shortcuts. A few run scripts from [claude-harness](https://github.com/araltiparmak/claude-harness), so those need that repo cloned to `~/dev/claude-harness`.

```mermaid
flowchart LR
  zshrc["~/.zshrc"] -- "source" --> aliases["<b>aliases</b><br/>this repo"]
  ua["ua"] -. "git pull +<br/>re-source" .-> aliases

  aliases -- "defines" --> short
  aliases -- "calls scripts in" --> harness

  subgraph short["Shortcuts"]
    direction TB
    s1["git<br/>gs · gp · gps · gm"]
    s2["packages<br/>pnpm · npm · yarn"]
    s3["infra<br/>terraform · terragrunt"]
    s4["tools<br/>docker · mise · make · gradle"]
  end

  subgraph harness["~/dev/claude-harness"]
    direction TB
    cra["<b>cra</b><br/>skills/dev/react-app/cra.sh"]
    us["<b>us</b><br/>scripts/update/update.sh"]
    ar["<b>auto-review</b><br/>scripts/auto-review/auto-review.py"]
    wl["<b>worklog</b><br/>skills/worklog/worklog.py"]
    el["<b>eliminate</b><br/>skills/eliminate/eliminate.py"]
  end

  classDef entry fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
  classDef core fill:#fef3c7,stroke:#d97706,color:#78350f
  classDef item fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef ext fill:#dcfce7,stroke:#16a34a,color:#14532d
  class zshrc,ua entry
  class aliases core
  class s1,s2,s3,s4 item
  class cra,us,ar,wl,el ext
  style short fill:#94a3b81f,stroke:#94a3b8
  style harness fill:#22c55e1f,stroke:#16a34a
```

## Available Categories

- **General**: Navigate directories, edit config files
- **Claude**: Launch Claude Code, update skills (`us`), review waiting pull requests (`auto-review`), work report (`worklog`), trim what loads into Claude's context (`eliminate`)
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

## Claude Code helpers (`us`, `auto-review`, `worklog`, `eliminate`)

These aliases run scripts from [claude-harness](https://github.com/araltiparmak/claude-harness), so clone that repo to `~/dev/claude-harness` too.

| Alias | Script | What it does |
|---|---|---|
| `us` | `scripts/update/update.sh` | Pulls claude-harness and the other skill repos, and links the skills into `~/.claude/skills` |
| `auto-review` | `scripts/auto-review/auto-review.py` | Reviews the open pull requests that wait for you as a code owner and **posts the review or approval from your account**. Add `--dry-run` to only print it, or `start`, `stop`, `status` for the scheduled job |
| `worklog` | `skills/worklog/worklog.py report` | Writes this month's report of your Claude Code work and opens it. Add `last-month` or a first day (`YYYY-MM-DD`) for another period |
| `eliminate` | `skills/eliminate/eliminate.py` | Lists the plugins, MCP servers and skills that load into each session, with their token cost, so you can pick what to remove |

## 📜 License

MIT