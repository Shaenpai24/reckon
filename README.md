<div align="center">

# RECKON

**Autonomous, token-efficient GitHub issue solver in a cross-platform Rust TUI.**

Scout uncontested issues, generate a surgical battle plan, verify patches inside an isolated `git worktree` against real test suites, and open clean PRs—without a $20/month IDE subscription.

[![Release](https://img.shields.io/github/v/release/Shaenpai24/reckon?style=flat-square&color=e63946)](https://github.com/Shaenpai24/reckon/releases)
[![Platforms](https://img.shields.io/badge/platform-Linux%20%7C%20macOS%20%7C%20Windows-1d3557?style=flat-square)](https://github.com/Shaenpai24/reckon/releases/latest)
[![Telemetry](https://img.shields.io/badge/telemetry-zero-2a9d8f?style=flat-square)](#security--zero-telemetry)

</div>

---

## Why RECKON?

Most autonomous coding agents dump entire repositories into expensive frontier models, burn **150K–300K+ tokens** per bug in aimless loops, and still open broken PRs on issues someone else already claimed.

RECKON replaces blind agent loops with a **deterministic, human-in-the-loop pipeline**:

| Feature | Standard Coding Agents | RECKON |
| :--- | :--- | :--- |
| **Issue Selection** | Blindly picks already-claimed issues | Queries GitHub GraphQL (`-linked:pr`) to surface **uncontested** issues |
| **Token Footprint** | ~150K–300K+ tokens (full file rewrites) | **~4 API calls (~17K prompt / <2K output tokens)** via targeted context & `SEARCH/REPLACE` diffs |
| **Verification** | Trusts LLM output blindly | Runs actual repo test suites (`cargo test`, `pytest`, etc.) inside an isolated **`git worktree`** |
| **Human Control** | Black-box execution | Interactive TUI gate with syntax-colored diffs before any PR is created |
| **Model Cost** | Requires paid subscriptions | Built for **free API tiers** (OpenRouter, Groq) and **local `llama.cpp`** servers |

---

## How the Pipeline Works

RECKON separates planning, execution, and verification into distinct stages so small or free models stay accurate:

1. **Scout** — Fetches open issues on a target repository and filters out issues with linked PRs so your effort is never wasted.
2. **Major (`m` — Planner)** — Reads the issue thread and relevant source files to write an explicit, step-by-step `BATTLE_PLAN.md` before touching code.
3. **Foot Soldier (`t` — Executor)** — Spins up an isolated `git worktree`, applies minimal `SEARCH`/`REPLACE` patches, and runs the project's test suite. If tests fail, compiler/test errors are fed back for self-healing retries.
4. **Sergeant (Auditor)** — Reviews the final diff for cleanliness and presents a colorized diff preview in the TUI for your final approval before opening a PR via `gh`.

---

## Quickstart

### 1. Prerequisites
* [`git`](https://git-scm.com/)
* [GitHub CLI (`gh`)](https://cli.github.com/) authenticated via `gh auth login`
* An API key from **OpenRouter** (free tier supported), **Groq**, **Gemini**, or a local **`llama.cpp`** endpoint

### 2. Install (`v0.2.2`)

#### Linux (`x86_64`)
```bash
curl -fL https://github.com/Shaenpai24/reckon/releases/download/v0.2.2/reckon-v0.2.2-linux-x86_64.tar.gz -o reckon.tar.gz
tar -xzf reckon.tar.gz
cd reckon-v0.2.2-linux-x86_64
chmod +x reckon
```

#### macOS (`Apple Silicon / arm64`)
```bash
curl -fL https://github.com/Shaenpai24/reckon/releases/download/v0.2.2/reckon-v0.2.2-macos-arm64.tar.gz -o reckon.tar.gz
tar -xzf reckon.tar.gz
cd reckon-v0.2.2-macos-arm64
chmod +x reckon
```

#### Windows (`x86_64` PowerShell)
```powershell
Invoke-WebRequest -Uri "https://github.com/Shaenpai24/reckon/releases/download/v0.2.2/reckon-v0.2.2-windows-x86_64.zip" -OutFile "reckon.zip"
Expand-Archive -Path "reckon.zip" -DestinationPath "." -Force
cd reckon-v0.2.2-windows-x86_64
```

> **Note:** Keep the `prompts/` directory alongside the `reckon` binary (or place both in a dedicated folder added to your `PATH`).

### 3. Launch & Configure
Run `./reckon` (`.\reckon.exe` on Windows) inside or outside any repository. On first launch, RECKON opens an interactive provider setup screen to configure your endpoint and model.

---

## TUI Controls

| Key | Action |
| :--- | :--- |
| `↑` / `↓` or `j` / `k` | Navigate scouted issues |
| `m` | **Major:** Generate `BATTLE_PLAN.md` for the selected issue |
| `t` | **Foot Soldier:** Apply patch in isolated worktree & run test suite |
| `Enter` / `Tab` | Inspect colorized diff & verification logs |
| `q` | Quit RECKON |

---

## Security & Zero Telemetry

Because RECKON handles LLM API keys and local repositories, security is verifiable directly from the CLI:

* **Zero Telemetry:** RECKON collects no analytics, usage metrics, or crash reports. Outbound requests go strictly to GitHub (`gh`) and your configured LLM provider.
* **Hardened Key Storage:** Choose **memory-only session keys** (never written to disk) or local config storage locked down with **`0600` permissions** (`0700` parent directory) on Unix and user-profile ACLs on Windows.
* **Built-in Security Audit:** Run `reckon --audit` at any time to inspect active endpoints, config file paths, and filesystem permission modes.

---

## Roadmap

* [ ] Multi-provider rate-limit rotation & automatic fallback queues
* [ ] Repo-level symbol indexing for even smaller prompt footprints
* [ ] Homebrew tap & WinGet manifest for one-line package manager installs
* [ ] Optional batch-queue mode with configurable token budgets
