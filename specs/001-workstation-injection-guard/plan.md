# Implementation Plan: Workstation & AI-Agent Injection Defense Suite

**Branch**: `001-workstation-injection-guard` | **Date**: 2026-12-25 | **Spec**: [spec.md](./spec.md)

## Summary

Deliver a cross-platform (macOS and Linux), vault-agnostic workstation defense suite (`injection-guard`) that prevents AI supply-chain worms, poisoned GitHub repositories, indirect prompt-injection tool calls, and mutated MCP server schemas from exfiltrating local credentials—without introducing daily permission-popup fatigue. The shareable repository distributes zero-trust plain-text specifications (`README.md` + `specs/constitution.md` + `specs/001-workstation-injection-guard/`), from which the recipient's AI coding assistant builds, verifies in isolated temporary fixtures, backs up dotfiles, and installs four coordinated runtime components: (1) `injection-guard` CLI (read-only GitHub API pre-scanner, blobless case-insensitive `sparse-checkout` cloner, local auditor, SHA-256 TOFU MCP schema pinner, and auto-rotating event viewer), (2) `agent-pretool-guard` (`PreToolUse` hook enforcing silent `deny` vs intent-mismatch `force_ask`), (3) vault secret migration and lazy runtime auth bridges, and (4) dual-layer canary tripwires (`canary-killswitch` POSIX FIFO `open() -> SIGKILL` daemon + non-default cloud Canarytoken decoy).

## Agent Communication & Safety Contract

When an AI coding agent implements this specification for a user:
- **Assume the user may not be a software or security engineer**: Builders using AI coding agents include designers, founders, researchers, students, and hobbyists as well as experienced developers. Never assume familiarity with `.zshrc`, `PATH`, `sparse-checkout`, `POSIX FIFOs`, or `PreToolUse`. Handle all terminal, file, vault-CLI, and background-service mechanics directly, presenting preference questions and completion summaries in plain, friendly language (only going deep on technical internals if asked).
- **Never expose secrets in chat or process arguments**: During discovery and vault migration, inspect **file paths and variable names only**—never print secret values into the conversation transcript, and pass secrets to vault CLIs exclusively via `stdin` (never command-line arguments visible in `ps`).
- **Test before touching live dotfiles, and always back up first**: Run all 7 automated acceptance scenarios in temporary directories before modifying `~/.zshrc`, `~/.gitconfig`, IDE `settings.json`, or agent hook files, and create timestamped backups of every modified configuration file while preserving existing user statusline/notification hooks.

## Recipient Configuration Choices

Before synthesizing and installing the suite, the implementing agent inspects the machine and confirms recipient choices across these axes (all examples below are synthetic):

| Choice | What It Controls | Example Options |
| :--- | :--- | :--- |
| **Operating System** | Sandbox primitives, background daemon manager, & open-file PID lookup | macOS (`LaunchAgents`, `lsof`, Notification Center) or Linux (`systemd --user`, `/proc/*/fd`, `notify-send`) |
| **Installed Coding Agents & IDEs** | Which global hook schemas and workspace trust configs to wire up | Claude Code, Codex CLI/App, Google Antigravity, Gemini CLI, Cursor, VS Code, JetBrains, Zed |
| **Secret Vault & Biometric Gate** | Where migrated `.env`, MCP, and cloud keys live, and how child processes receive them | 1Password CLI (`op` + Touch ID/biometrics), Bitwarden (`bw`), macOS Keychain / Secretive, `pass`/`gpg`, `age` + `sops` |
| **Shell & Package Managers** | Where `git clone` interception and `ignore-scripts` defaults live | `zsh` / `bash` / `fish`; `npm`, `pnpm`, `yarn`, `bun`, `uv`, `pip` |
| **Canary Backend & Alert Channel** | What backs off-box decoy credentials and where tripwire alerts route | Hosted Thinkst (`canarytokens.org`), self-hosted `thinkst/canarytokens-docker`, or custom Cloudflare Worker webhook; alerts to personal email or webhook |

## Technical Context

**Language/Version**: Python 3.9+ using standard library only (selecting an SSL-linked system interpreter such as `/usr/bin/python3` on macOS where version-manager builds may omit `_ssl`), plus POSIX shell (`zsh`/`bash`) for interactive `git clone` wrapping

**Primary Dependencies**: Zero third-party Python packages (stdlib `urllib.request`, `json`, `hashlib`, `os`, `signal`, `subprocess`, `threading`, `tempfile`); Git 2.25+ (`--filter=blob:none`, `sparse-checkout --no-cone`); recipient-selected vault CLI (`op`, `bw`, `pass`, `security`/`secret-tool`, or `age`)

**Storage**: Local filesystem JSON and JSONL files with `0600` permissions for sensitive state (`mcp-schema-pins.json`, bounded 2 MB auto-rotating `events.jsonl` + `.1`..`.3` archives), POSIX named pipes (`mkfifo`, `0600`) for local honeypots, and recipient's secret vault for all live credentials and canary disarm links

**Testing**: `unittest` / `pytest`-compatible stdlib test suite (`tests/test_injection_guard.py`, `tests/test_pretool_guard.py`, `tests/test_migrate_to_vault.py`, `tests/test_canary_killswitch.py`) running entirely inside isolated `tempfile.TemporaryDirectory` fixtures before any live dotfile edit

**Target Platform**: macOS (`LaunchAgents`, `lsof -n -P -u <uid> -F pRci`, `osascript` Notification Center) and Linux (`systemd --user`, `/proc/*/fd` inode matching, `notify-send`)

**Project Type**: CLI security toolkit, coding-agent `PreToolUse` hook integration, secret-vault bridge, and user-session background daemon synthesized from a shareable Spec Kit blueprint

**Performance Goals**: Pre-clone REST scan $\le 25$ HTTP requests and $< 3\text{ s}$ p95 on unauthenticated public repos; `PreToolUse` hook evaluation $< 25\text{ ms}$ p95; `canary-killswitch` $0.0\%$ idle CPU while sleeping in kernel `open(O_WRONLY)` and $< 300\text{ ms}$ from reader `open(O_RDONLY)` to `SIGKILL` (`0` bytes leaked)

**Constraints**: Zero third-party pip dependencies required for core guards; zero secret values printed to stdout/chat or passed via process `argv`; zero extra permission prompts on routine test/edit/commit/private-clone workflows; event ledger must be writable from inside sandboxed agent tool environments

**Scale/Scope**: Single-user developer or non-engineer AI builder workstation supporting multiple concurrent AI coding agents/IDEs (Claude Code, Codex, Google Antigravity, Gemini CLI, Cursor, VS Code), 100+ cached MCP tool schemas, and multi-repository local development trees

## Architecture & Trust Boundaries

*Schematic below illustrates logical data flows and enforcement boundaries across any chosen OS and secret vault.*

```mermaid
flowchart TD
    subgraph Untrusted["Untrusted External World"]
        GH["Remote Git Repo / GitHub API"]
        EXT_MCP["External / Remote MCP Servers"]
        CANARY_ALERT["Off-Box Canary Alert (Email / Webhook)"]
    end

    subgraph Boundary1["Layer 1: Pre-Clone & Never-Grab Git Boundary"]
        SCAN["Read-Only API Pre-Scan (No Write Tokens, ANSI-Stripped)"]
        CLONE["Blobless No-Checkout Clone + 35 Case-Insensitive Sparse-Checkout Exclusions"]
        GITLOCK["Local .git/config Locks (hooksPath=/dev/null, fsmonitor=false, symlinks=false)"]
    end

    subgraph Runtime["Agent & IDE Execution Environment"]
        AGENT["AI Coding Agent / IDE"]
        PRETOOL["Layer 3: PreToolUse Guard Hook (Outside Model)"]
        LEDGER["Auto-Rotating Event Ledger (ALERT Banner vs INFO Log)"]
        MCPPIN["Layer 4: Offline MCP Schema Scanner & SHA-256 TOFU Pins"]
    end

    subgraph Secrets["Layer 5: Biometric / Hardware-Gated Vault"]
        VAULT["Secret Vault (op / bw / pass / age)"]
        BRIDGE["Per-Process Injector & Lazy MCP / Cloud Auth Bridges"]
    end

    subgraph Deception["Layer 6: Dual-Layer Canary Deception"]
        CLOUD_CANARY["Regular-File Decoy Cloud Profile (Off-Box CloudTrail / Webhook Alert)"]
        FIFO_TRAP["Zero-CPU Named FIFO Honeypots -> Freeze in read() -> SIGKILL Process Tree"]
    end

    GH -->|"1. Tree + Targeted Blob Check"| SCAN
    SCAN -->|"Clean or HIGH (Quarantine)"| CLONE
    SCAN -->|"CRITICAL Payload -> Abort"| LEDGER
    CLONE --> GITLOCK
    GITLOCK -->|"Only Safe Source Blobs Materialized"| AGENT

    EXT_MCP -->|"Cached Tool JSON Schemas"| MCPPIN
    MCPPIN -->|"Mutation / Poisoning Alert"| LEDGER

    AGENT -->|"Every Shell / File Tool Call"| PRETOOL
    PRETOOL -->|"deny (Cred Theft, Loaders, .git/hooks, Vault Reads, Canary)"| LEDGER
    PRETOOL -->|"force_ask (Persistence, Global Hooks, Shell Profiles)"| LEDGER

    VAULT -->|"Biometric Prompt -> Child Memory Only"| BRIDGE
    PRETOOL -.->|"Blocks Direct Agent Vault Queries"| VAULT

    AGENT -.->|"Bypass Attempt: open() Honeypot"| FIFO_TRAP
    FIFO_TRAP -->|"0 Bytes Leaked + SIGKILL Reader & CLI Agent Ancestor"| LEDGER
    CLOUD_CANARY -->|"Stolen & Tested Off-Box"| CANARY_ALERT
```

## Constitution Check

*GATE: Passed prior to Phase 0 research and re-verified after Phase 1 design.*

- **I. Structural Quarantine Over Prompt Fatigue — PASS**: `injection-guard clone` excludes 35 agent/IDE/runtime config directories and instruction files (including committed `.terraform/`) via case-insensitive `sparse-checkout --no-cone` instead of blocking benign repos; `agent-pretool-guard` hard-denies pure credential-theft/loader/hook-rearming commands and reserves `force_ask` strictly for persistence and global hook/shell configuration edits.
- **II. Zero Plaintext Secrets at Rest or in Transcripts — PASS**: `migrate-to-vault` defaults to `--plan` (paths + key names only), pipes secrets exclusively over `stdin`, enforces SHA-256 round-trip equality before cleanup, delivers tokens via child-process memory / lazy stdio-HTTP MCP bridges, and vaults canary management URLs while zeroing + unlinking local copies.
- **III. Human-Accessible Onboarding for All AI Builders — PASS**: `README.md` and `quickstart.md` separate plain-English human onboarding (3 preference choices, zero manual dotfile editing) from agent implementation internals.
- **IV. Backup-First & Pre-Rollout Behavioral Verification — PASS**: Phase 1–6 tasks build and execute all automated acceptance tests in temporary directories before Phase 7 backup-first dotfile/hook installation, preserving existing user hooks and per-project settings.
- **V. Evidence-Grounded Claims & Explicit Residual Boundaries — PASS**: Same-UID native execution outside hooks, semantic prompt injection inside runtime-significant source literals, and human `force_ask` click-through remain explicitly documented boundaries.
- **Shareability & Privacy Gate — PASS**: Zero personal names, hostnames, literal home-directory paths, company names, or live vault/account IDs exist in any specification or contract artifact.

## Project Structure

### Documentation (this feature)

```text
specs/001-workstation-injection-guard/
├── spec.md                              # Prioritized user stories, FR-001..FR-015, SC-001..SC-007
├── plan.md                              # This implementation plan & architecture diagram
├── research.md                          # Phase 0 architectural & platform decisions
├── data-model.md                        # Phase 1 canonical entities & field constraints
├── quickstart.md                        # Phase 1 runnable end-to-end validation guide
├── checklists/
│   └── requirements.md                  # Spec quality validation checklist
├── contracts/
│   └── cli-and-hook-contracts.md        # Complete CLI, sparse-checkout, PreToolUse, & vault contracts
└── tasks.md                             # Phase 2 dependency-ordered implementation task list
```

### Source Code (blueprint repository vs recipient-synthesized runtime)

```text
# Shareable Blueprint Repository Root
README.md                                # Plain-language human overview, 3-step setup, & limitations
LICENSE                                  # MIT License
specs/constitution.md                    # Project governance principles & privacy rules
specs/001-workstation-injection-guard/   # Single canonical Spec Kit specification

# Recipient-Synthesized Workstation Toolkit (built locally during implementation)
<toolkit-root>/
├── bin/
│   ├── injection-guard                  # scan, clone, shield, unshield, audit-local, audit-mcp, events
│   ├── agent-pretool-guard              # Multi-agent PreToolUse policy engine & rotating logger
│   ├── canary-killswitch                # Zero-CPU POSIX FIFO open() -> SIGKILL daemon
│   ├── migrate-to-vault                 # Stdin-piped secret migrator with SHA-256 round-trip gate
│   ├── vault-mcp-bridge                 # Lazy stdio-to-Streamable-HTTP MCP bearer auth proxy
│   ├── vault-cloud-cred-process         # On-demand cloud CLI credential_process adapter
│   └── plant-cloud-canary               # Decoy cloud profile generator + vault disarm-link mover
├── configs/
│   ├── shell-git-wrapper.sh             # Interactive git clone -> injection-guard clone router
│   └── service-templates/               # LaunchAgent plist (macOS) / systemd user unit (Linux)
└── tests/
    ├── test_injection_guard.py          # Pre-scan, steganography, sparse-checkout, MCP pinning, rotation
    ├── test_pretool_guard.py            # deny / force_ask / INFO redirect / allow across agent schemas
    ├── test_migrate_to_vault.py         # Zero-secret plan, stdin writes, SHA-256 gate, non-secret literals
    └── test_canary_killswitch.py        # 0-byte FIFO freeze, SIGKILL ancestry, host-process protection
```

**Structure Decision**: The published repository ships pure Markdown specifications (`README.md`, `LICENSE`, `specs/constitution.md`, and `specs/001-workstation-injection-guard/`) with zero executable scripts or hidden assistant dotdirs. During implementation (`README.md` handoff or `/speckit.implement`), the recipient's AI agent synthesizes the stdlib Python toolkit into `<toolkit-root>/`, runs all four test modules in temporary directories, backs up existing dotfiles, and installs binaries into `~/.local/bin/`.

## Complexity Tracking

No constitution violations require justification; stdlib-only single-package CLI modules satisfy all latency, portability, and zero-dependency requirements.
