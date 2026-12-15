# RECKON

**Autonomous Open-Source Recon & Strike Workbench** — a lightweight, RAM-aware Rust terminal workbench (`ratatui`) for scouting uncontested GitHub issues, generating structured battle plans, executing isolated worktree patches, and verifying fixes before PR review.

## Architecture
- **Scout:** Filters open GitHub issues (`-linked:pr no:assignee` + GraphQL cross-reference checks) to surface uncontested bugs.
- **Major (Planner):** Generates targeted `BATTLE_PLAN.md` specifications with exact file paths, root-cause notes, and verification commands.
- **Foot Soldier (Executor):** Applies indentation-tolerant `SEARCH`/`REPLACE` patches inside isolated `git worktree` environments via OpenRouter (`meta/muse-ember-1.1:free` default) or local `llama.cpp` servers.
- **Sergeant (Auditor):** Verifies test execution and `git diff` cleanliness before marking a mission `READY_FOR_PR`.

## Quick Start (Linux x86_64)

1. Download `reckon-v0.1.0-linux-x86_64.tar.gz` from [Releases](https://github.com/Shaenpai24/reckon/releases) and extract it:
   `tar -xzf reckon-v0.1.0-linux-x86_64.tar.gz && cd reckon-v0.1.0-linux-x86_64`
2. Authenticate GitHub CLI (`gh auth login`) and export your OpenRouter API key:
   `export OPENROUTER_API_KEY="sk-or-v1-..." && export RECKON_REPOS="tracel-ai/burn,raysan5/raylib" && ./reckon`

## Controls
- `s` — Scout open issues
- `m` — Generate Battle Plan (Major)
- `t` — Execute patch & test loop (Foot Soldier)
- `d` — Toggle Battle Plan / Git Diff view
- `p` — Submit Pull Request
- `x` — Scrap mission & clean worktree
- `Tab` / `j` / `k` — Navigate panes & scroll

## License
Copyright (c) 2026 Chukkala Venkata Shashank (`@Shaenpai24`). All Rights Reserved.
