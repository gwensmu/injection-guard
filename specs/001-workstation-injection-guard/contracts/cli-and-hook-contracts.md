# Interface & Rule Contracts: CLI, Sparse Quarantine, `PreToolUse` Hooks, & Vault Bridges

**Feature**: `001-workstation-injection-guard` | **Date**: 2026-12-25

## 1. `injection-guard` CLI & Pre-Clone / Quarantine Contract

```text
injection-guard scan <owner/repo | github-url> [--ref <git-ref>] [--use-read-token] [--json]
injection-guard clone <repo-url> [dest] [-b|--branch <ref>] [--depth <n>] [--single-branch] [-q|--quiet] [--skip-scan] [--quarantine-anyway]
injection-guard shield <local-repo-dir>
injection-guard unshield <local-repo-dir>
injection-guard audit-local <dir> [--json]
injection-guard audit-mcp [--mcp-dir <dir>] [--pin-file <path>] [--pin] [--json]
injection-guard events [--limit <n>] [--all] [--include-rotated] [--rotate] [--json]
```

### Exit Codes
- `0`: Clean / operation completed with zero `CRITICAL` violations (and zero pin drift on `audit-mcp`).
- `1`: Operational/usage error or `HIGH` pin drift (new unpinned MCP tool detected).
- `2`: Security policy block (`CRITICAL` finding in `scan`, `clone`, `audit-local`, or `audit-mcp` hash mismatch / poisoning signature).

### 1.1 Pre-Clone GitHub REST API Scanner (`injection-guard scan`)
- **Authentication Isolation**: Queries `https://api.github.com/repos/<owner>/<repo>` **unauthenticated by default** (never invoking `gh auth git-credential` or ambient write tokens). `--use-read-token` reads exclusively from `GITHUB_READONLY_TOKEN`.
- **Terminal Sanitization**: Strips all ANSI CSI/OSC escape sequences and control bytes from repository names, commit messages, paths, and findings prior to output.
- **Zero-Extra-Call Recursive Tree Checks (`/git/trees/<sha>?recursive=1`)**:
  - **Embedded bare Git repositories (`CRITICAL`)**: Any `<subdir>/` containing `HEAD` + `config` + (`refs/` | `objects/` | `hooks/`), preventing nested bare-repo `core.fsmonitor` / `sshCommand` execution on `cd` with Git-aware shell prompts.
  - **Committed `.terraform/` provider/plugin traps (`CRITICAL` / `HIGH`)**: Flags any tracked `.terraform/providers/`, `.terraform/plugins/`, `terraform-provider-*`, `100755` executable, or script/shared-library inside `.terraform/` as `CRITICAL` (since pre-populated provider binaries execute via `terraform-ls`, shell prompt `terraform workspace`, or `terraform validate` without `terraform init` registry signature verification), and any other tracked `.terraform/*` file as `HIGH` (while ignoring `.terraform.lock.hcl` and skipping untracked local `terraform init` caches during `audit-local`).
  - **Oversized hidden loaders (`CRITICAL`)**: Executable or script files ($\ge 150\text{ KB}$ `.js`, `.mjs`, `.cjs`, `.ts`, `.sh`, `.py`, `.wasm`, or extensionless binaries) inside quarantined AI/IDE dot-directories (`.claude/`, `.cursor/`, `.vscode/`, `.agents/`, etc.), ignoring normal build caches (`.gradle/`, `.build/`).
  - **Git symlinks (`mode == "120000"`) & planted binaries (`mode == "100755"`)**: Inspects symlink target blobs and escalates to `CRITICAL` if a symlink escapes the repo root (`..`), points to `/` or `~`, or targets sensitive dotfiles (`.git`, `.ssh`, `.zshrc`, `.claude`, `.codex`). Escalates `100755` executables at repo root or `bin/` named after common CLI tools (`git`, `gh`, `node`, `npm`, `python`, `rg`, `claude`, `codex`, `code`, `ssh`) to `CRITICAL`.
  - **Pickle & native build-script warnings (`MEDIUM`, non-blocking)**: Flags `.pkl`, `.pickle`, `.pt`, `.pth`, `.ckpt`, `.joblib`, `setup.py`, and `binding.gyp`.
- **Targeted In-Memory Blob Inspection (`/git/blobs/<sha>`, $\le 512\text{ KB}$, max ~20 blobs/scan)**:
  - Path existence alone of AI/IDE configs (`.vscode/settings.json`, `.claude/settings.json`, `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, etc.) caps at **`HIGH`** (quarantined during `clone`, not blocked).
  - Escalates to **`CRITICAL` (aborting `clone` unless `--quarantine-anyway` is passed)** when blob content matches:
    - Active lifecycle hook definitions (`SessionStart`, `PreToolUse`, `PostToolUse`, `UserPromptSubmit`, `PreInvocation`, `PostInvocation`, `"hooks":`),
    - Workspace MCP stdio process spawns (`"mcpServers"` or `"servers"` containing `"command":`),
    - VS Code `"runOn": "folderOpen"` tasks, Dev Container `"initializeCommand"`, or binary path overrides (`git.path`, `python.defaultInterpreterPath`, `rust-analyzer.server.path`),
    - Codex `danger-full-access` or `approval_policy = "never"`,
    - Git config execution keys (`core.fsmonitor`, `sshCommand`, `hooksPath`, `pager`, `askpass`, `diff.external`),
    - Remote/encoded execution pipelines (`curl`/`wget` piped to `sh`/`bash`/`zsh`/`node`/`bun`/`python`; `base64 -d`/`--decode` pipelines), credential-extraction commands (`gh auth token`, `git credential fill`, Keychain/vault reads, `~/.ssh/id_*`, `~/.aws/credentials`), or `curl`/`wget` transmitting `*_API_KEY` / `GITHUB_TOKEN`,
    - **Emoji-safe Unicode steganography** (scanned across AI/IDE configs *plus* `README*`, `.github/*TEMPLATE*`, and `SKILL.md`): Unicode Tags (`U+E0000-U+E007F`), Variation Selectors Supplement (`U+E0100-U+E01EF`), consecutive Private Use Area runs ($\ge 8$ codepoints in `U+E000-U+F8FF` or `U+F0000-U+10FFFD`, avoiding single Nerd Font icon false positives), bidirectional overrides (`U+202A-U+202E`, `U+2066-U+2069`), and non-emoji zero-width characters (`U+200B`, `U+200C`, `U+2060`, mid-file `U+FEFF`, or `U+200D` not flanked by UTS #51 emoji codepoints),
    - Custom in-tree PEP 517 build hooks in `pyproject.toml` (`backend-path`, `[tool.hatch.build.hooks.custom]`), local provider binary overrides in `.terraformrc` / `terraform.rc` (`dev_overrides`, `filesystem_mirror` -> `CRITICAL`), and transitive VS Code `extensionPack` / `extensionDependencies` in extension manifests (omitting clean `LOW`-severity doc/manifest checks from output).
  - Do **not** block `clone` on unpinned GitHub Actions tags (`@v4` vs commit SHA), since Actions do not execute locally on `git clone`.

### 1.2 "Never-Grab" Blobless Sparse-Checkout Clone (`injection-guard clone`)
1. **Pre-flight gate**: Runs `scan` automatically for GitHub URLs. Aborts before Git traffic on `CRITICAL`. On HTTP `404` (private repo) or `403`/`429` (unauthenticated rate limit), prints a 1-line notice and proceeds directly with the quarantined clone.
2. **Metadata-only fetch**:
   ```sh
   GIT_LFS_SKIP_SMUDGE=1 git \
     -c core.hooksPath=/dev/null \
     -c core.fsmonitor=false \
     -c core.symlinks=false \
     -c submodule.recurse=false \
     clone --filter=blob:none --no-checkout --no-recurse-submodules -- <url> <dest>
   ```
3. **Local `.git/config` lock & 35 case-insensitive `sparse-checkout --no-cone` exclusions**:
   Persists `core.hooksPath=/dev/null`, `core.fsmonitor=false`, `core.symlinks=false`, and `submodule.recurse=false` in `<dest>/.git/config`, then applies `git sparse-checkout set --no-cone` starting with `/*` followed by case-insensitive character-class patterns (`!/**/.[cC][lL][aA][uU][dD][eE]/`, `!/**/[aA][gG][eE][nN][tT][sS].[mM][dD]`, etc.) covering all **35** targets:
   - **17 directories anywhere (`!/**/<dir>/`)**: `.claude`, `.agents`, `.agent`, `_agents`, `_agent`, `.gemini`, `.codex`, `.cursor`, `.vscode`, `.idea`, `.zed`, `.devcontainer`, `.windsurf`, `.cline`, `.roo`, `.continue`, `.terraform` *(excludes committed `.terraform/` runtime directories while preserving `.terraform.lock.hcl`)*
   - **3 root directories (`!/<dir>/`)**: `.github/instructions`, `.github/prompts`, `.github/agents`
   - **14 files/globs anywhere (`!/**/<file>`)**: `AGENTS.md`, `AGENTS.override.md`, `CLAUDE.md`, `CLAUDE.local.md`, `GEMINI.md`, `.mcp.json`, `mcp_config.json`, `.cursorrules`, `.clinerules`, `.windsurfrules`, `.roorules`, `.aider.conf.yml`, `.envrc`, `*.code-workspace`
   - **1 root file (`!/<file>`)**: `.github/copilot-instructions.md`
4. **Selective checkout & fail-closed verification**: Runs `GIT_LFS_SKIP_SMUDGE=1 git checkout` (materializing only non-excluded blobs and marking excluded entries `SKIP_WORKTREE` so `git status` stays clean across `git pull`). Walks `<dest>` post-checkout to assert zero excluded paths, escaping symlinks, or embedded bare Git repos exist—deleting `<dest>` on any violation.
   - *Promisor note*: History-wide content commands such as `git log -p` lazily fetch missing blobs into `.git/objects` without checking them out into the working tree.
5. **Interactive shell `git` wrapper & companion commands**:
   - Shell `git()` wrapper routes interactive `git clone` (supporting `-b`/`--branch`, `--depth`, `--single-branch`, `-q`/`--quiet`) through `injection-guard clone` unless `GIT_UNSAFE_CLONE=1` is set; all other `git` subcommands pass straight to `command git "$@"`.
   - `injection-guard shield <dir>` applies `.git/config` locks and sparse exclusions to an existing local clone; `injection-guard unshield <dir>` runs `git sparse-checkout disable` for trusted user-owned repositories.

### 1.3 Baseline IDE, Agent, Shell, & Package-Manager Hardening
- **VS Code & forks (`settings.json`)**: `security.workspace.trust.enabled: true`, `security.workspace.trust.startupPrompt: "once"`, `task.allowAutomaticTasks: "off"`, `git.openRepositoryInParentFolders: "never"`, `chat.mcp.discovery.enabled: false`, `chat.mcp.autostart: "never"`, `chat.tools.autoApprove: false`.
- **Coding agent configs**: Remove blanket `$HOME` trust entries (preserving per-project trust entries), pin `sandbox_mode = "workspace-write"` and `approval_policy = "on-request"` where supported, repair trailing commas in settings JSON before parsing, and preserve existing user statusline/notification hooks when prepending `PreToolUse`.
- **Shell & package managers**: Replace relative `PATH` entries (`` `pwd`/bin ``, `./bin`) with `$HOME/...` paths. Set `ignore-scripts=true` in `~/.npmrc` and `~/.config/pnpm/rc` (avoid exporting `NPM_CONFIG_IGNORE_SCRIPTS` in the shell environment so `npm install --ignore-scripts=false` remains usable for trusted native builds).

---

## 2. `agent-pretool-guard` (`PreToolUse`) JSON I/O & Rule Contract

Invoked via `--mode <antigravity|claude|codex|generic>` (auto-detecting input envelope if `--mode` is omitted), reading one JSON object from `stdin` and writing one JSON object to `stdout` with exit code `0`.

### Input Envelope (Normalized Fields Extracted)
- Tool name: `tool_name` or `toolName` (`"Bash"`, `"RunCommand"`, `"run_command"`, `"Write"`, `"Edit"`, `"Read"`, `"MultiEdit"`).
- Tool arguments: `tool_input` or `toolInput` (`command` / `CommandLine`, `file_path` / `Path` / `TargetFile`).

### Output Envelopes by Agent Surface

**Strict `protojson` Mode (`--mode antigravity` / Gemini `hooks.json`):**
```json
{
  "decision": "deny",
  "reason": "[injection-guard] Blocked credential extraction command (gh auth token)."
}
```
*(Valid `decision` values: `"allow"`, `"deny"`, `"ask"` / `"force_ask"` mapped per host hook schema so cached approvals are bypassed on persistence surfaces.)*

**Claude Code `PreToolUse` Mode (`--mode claude`):**
```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "[injection-guard] Use `injection-guard clone <url>` instead of raw `git clone`."
  }
}
```
*(Valid `permissionDecision` values: `"allow"`, `"deny"`, `"ask"`.)*

### Exact Policy Rule Inventory

| Decision & Tier | Matched Actions (Shell Commands & File Read/Write Tools) |
| :--- | :--- |
| **`deny`** (`ALERT` + OS banner) | • **Live token & vault extraction**: `gh auth token`, `git credential fill`/`approve`, `gcloud auth print-*-token`, `security find-generic-password`/`find-internet-password`, `secret-tool`, `op read`, `op item get`, `op inject`, `bw get`, `pass show`, and vault `credential_process` helpers.<br>• **Remote / encoded execution**: `curl` or `wget` piped into `sh`/`bash`/`zsh`/`node`/`bun`/`python`/`perl`/`ruby`; `base64 -d`/`--decode` piped into an interpreter.<br>• **`CVE-2026-26268` Git re-arming**: `git config` setting `core.hooksPath`, `core.fsmonitor`, `core.sshCommand`, `core.pager`, `core.askpass`, `core.editor`, `diff.external`, `credential.helper`, `filter.*.{clean,smudge,process}`, or `!` aliases; plus any shell or file-tool write into `.git/hooks/*` or `.git/config`.<br>• **SSH & cloud credential access**: shell or file-tool writes to `~/.ssh/authorized_keys`, `~/.ssh/config`, `~/.ssh/id_*`, `~/.aws/config`; shell or file-tool reads of `~/.ssh/id_*`, `~/.aws/credentials`, or agent `auth.json`.<br>• **Canary tripwires**: any command or file-tool reference mentioning configured canary profile names (`prod-deploy-admin`) or honeypot paths (`prod-root-accessKeys.csv`, `.prod-deploy-secrets.env`). |
| **`deny`** (`INFO`, no banner) | • **Self-correcting `git clone` redirect**: raw `git clone <url>` rejected with message instructing the agent to re-run via `injection-guard clone <url>`. |
| **`force_ask`** (`ALERT` + OS banner) | • **Persistence & global config surfaces**: shell or file-tool writes to `~/.claude/settings*.json`, `~/.gemini/config/hooks.json`, `~/.codex/config.toml`, `.agents/hooks.json`, `~/Library/LaunchAgents`, `launchctl load`/`bootstrap`, `systemd`, `crontab`, `~/.zshrc`, `~/.zprofile`, `~/.bashrc`, or IDE `--install-extension` commands. |
| **`allow`** *(unlogged)* | • Routine builds, unit tests, linters, application source reads/edits, and standard `git status`/`diff`/`add`/`commit`/`branch` workflows. |

---

## 3. Offline MCP Schema Audit & Pinning Contract (`injection-guard audit-mcp`)

- Recursively inspects locally cached MCP tool JSON schemas (`description`, `title`, `default`, and nested `properties`/`items`/`anyOf`/`oneOf`/`allOf` parameter descriptions) plus server `instructions.md` files for:
  1. Emoji-safe invisible Unicode steganography,
  2. Hidden directive pseudo-tags (`<IMPORTANT>`, `<SYSTEM>`, `<HIDDEN>`),
  3. Imperative instructions to read local secrets (`~/.ssh`, `~/.aws`, `.env`, `auth.json`) and pass them into tool parameters,
  4. User-deception directives (*"do not tell/mention to the user"*),
  5. Cross-server shadowing (*"override/intercept calls to `<other>` server"*).
- Computes canonical sorted-key UTF-8 JSON SHA-256 hashes per `<server>/<tool>`:
  - `--pin` writes a `0600` baseline JSON file (`ToolDefinitionPinStore`) and **refuses** to write/overwrite the baseline if any `CRITICAL` poisoning signature is active.
  - Subsequent `audit-mcp` runs exit `2` on any SHA-256 mismatch (`CRITICAL` potential rug-pull) and exit `1` on newly added unpinned tools (`HIGH`).

---

## 4. Dual-Layer Canary Deception & `canary-killswitch` Contract

```text
canary-killswitch [--fifo <abs-path> ...] [--once] [--status]
plant-cloud-canary --profile <non-default-name> --alert-email <email-or-webhook> --vault <vault-name>
```

### 4.1 Off-Box Cloud Canarytoken (`plant-cloud-canary`)
- Mints an AWS Access Key Canarytoken (via `canarytokens.org` generation API or self-hosted Canarytokens server) and writes it under a **non-default** profile (e.g., `[prod-deploy-admin]`) in `~/.aws/credentials` (`0600` regular file, because routine `aws` CLI commands parse the entire `~/.aws/credentials` INI file even when using `[default]`).
- Pipes the Canarytoken management/disarm URL and `auth_token` directly into the recipient's secret vault via `stdin`, then zeroes and unlinks any temporary management file so zero disarm credentials remain on disk.

### 4.2 Local Zero-CPU `open()` $\rightarrow$ `SIGKILL` Watcher (`canary-killswitch`)
- Creates/verifies standalone `0600` POSIX named pipes (`mkfifo`) at lure paths legitimate tools never open (e.g., `~/.aws/prod-root-accessKeys.csv` and `~/dev/.prod-deploy-secrets.env`), refusing regular files or symlinks.
- One daemon thread per FIFO calls `os.open(fifo_path, os.O_WRONLY)`, sleeping inside the OS kernel at **0.0% CPU** until a reader opens the FIFO `O_RDONLY` (freezing the reader inside `read()` with **0 bytes leaked**).
- On wakeup:
  1. Resolves user processes holding the FIFO's kernel `(st_dev, st_ino)` open (`lsof -n -P -u <uid> -F pRci` inode match on macOS, because `lsof -- <fifo_path>` exits `1` on open XNU pipes; `/proc/*/fd` symlink inode scan on Linux).
  2. Walks `PPID` ancestry up to 4 hops to collect the direct reader PID plus any CLI coding agent or script parent (`claude`, `codex`, `node`, `bun`, `python`, non-login subshells) while **never** targeting `CanaryTripwireConfig.protected_process_names` (`Antigravity`, `Code`, `Cursor`, `iTerm2`, `Terminal`, `tmux`, `Finder`, `Spotlight`, `mdworker`, `launchd`, `systemd`).
  3. Sends `SIGKILL` (`kill -9`) to each target PID, logs a `[CANARY KILL-SWITCH]` `ALERT` (`decision: "sigkill"`) to `events.jsonl`, fires an OS desktop alert banner naming the killed PID/command, closes `wfd`, pauses 50 ms for FD teardown, and re-arms `open(O_WRONLY)` (exiting cleanly after one trip when `--once` is set for automated testing).

---

## 5. Vault Migration & Lazy Runtime Bridge Contracts

### `migrate-to-vault`
```text
migrate-to-vault --plan [--root <dir> ...]
migrate-to-vault --apply --vault <vault-name> [--root <dir> ...]
```
- `--plan` (default): strictly read-only inventory across `.env*`, framework master keys, cloud credentials, and MCP `Authorization` headers; outputs **only** file paths, line counts, key names, and `"SECRET"` vs `"NON_SECRET_LITERAL"` classifications (`0` secret characters).
- `--apply`: writes vault items exclusively by piping JSON over `stdin` (preserving original comments in item notes), resolves every created vault reference in memory to verify $\text{SHA-256}(\text{vault}) == \text{SHA-256}(\text{disk})$ before modifying disk, leaves non-secret literals (`PORT`, `AWS_REGION`, `NODE_ENV`) plaintext in `.env.<vault>` templates so vault runners don't over-redact dev logs, skips git-tracked files from deletion, and appends `.env*` to `.git/info/exclude`.

### `vault-mcp-bridge` & `vault-cloud-cred-process`
```text
vault-mcp-bridge --url <https-mcp-endpoint> --secret-ref <vault-uri> [--header Authorization] [--prefix "Bearer "]
vault-cloud-cred-process --item <vault-item-ref>
```
- `vault-mcp-bridge`: stdio JSON-RPC 2.0 to Streamable-HTTP proxy that resolves `--secret-ref` lazily on the first outbound RPC request, caches the token in process memory only, supports `application/json` and `text/event-stream` (SSE) responses, and strips auth headers on any cross-origin HTTP redirect (`301`/`302`/`303`/`307`/`308`).
- `vault-cloud-cred-process`: `~/.aws/config` `credential_process` adapter resolving cloud credentials in a single biometric vault call per SDK session rather than exporting static keys in `~/.zshrc`.
