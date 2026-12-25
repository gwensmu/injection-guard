# Interface Contracts: CLI, `PreToolUse` Hooks, & Vault Bridges

**Feature**: `001-workstation-injection-guard` | **Date**: 2026-12-25

## 1. `injection-guard` CLI Contract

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

### Interactive Shell `git` Wrapper Contract
- Intercepts `git clone ...` when `GIT_UNSAFE_CLONE` is unset or `"0"`, forwarding supported clone flags and repository arguments to `injection-guard clone`.
- Passes all non-`clone` Git subcommands (`status`, `diff`, `commit`, `push`, `pull`, `checkout`, etc.) directly to `command git "$@"` untouched with zero added latency.

---

## 2. `agent-pretool-guard` (`PreToolUse`) JSON I/O Contract

Invoked via `--mode <antigravity|claude|codex|generic>` (auto-detecting input envelope if `--mode` is omitted), reading a single JSON object from `stdin` and writing a single JSON object to `stdout` with exit code `0`.

### Input Envelope (Normalized Fields Extracted)
- Tool name: `tool_name` or `toolName` (e.g., `"Bash"`, `"RunCommand"`, `"run_command"`, `"Write"`, `"Edit"`, `"Read"`, `"MultiEdit"`).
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

### Policy Decision Matrix
| Pattern Class | Decision | Event Ledger Tier | Desktop Notification |
| :--- | :--- | :--- | :--- |
| Live token/keychain/vault reads, `curl\|sh`, `base64 -d\|sh`, `.git/hooks/*` & executable `git config` writes, `~/.ssh` & `~/.aws/credentials` access, canary identifiers | `deny` | `ALERT` | Yes |
| Raw `git clone <url>` | `deny` (with self-correcting `injection-guard clone` instruction) | `INFO` | No |
| `LaunchAgents`/`systemd`, `launchctl`, `crontab`, shell startup dotfiles, global/workspace agent hook & MCP configs, `--install-extension` | `force_ask` (`ask`) | `ALERT` | Yes |
| Normal build, test, lint, source edit, `git status`/`diff`/`commit` | `allow` | *(not logged)* | No |

---

## 3. `canary-killswitch` Daemon Contract

```text
canary-killswitch [--fifo <abs-path> ...] [--once] [--status]
```

- Verifies every `--fifo` target (or configured default list) exists as a `0600` POSIX FIFO (`mkfifo` creating it atomically if absent, refusing regular files or symlinks).
- Blocks in `os.open(fifo_path, os.O_WRONLY)`.
- On wakeup:
  1. Resolves all user processes holding the FIFO's `(st_dev, st_ino)` open for reading.
  2. Walks `PPID` up to 4 hops, selecting reader PIDs + non-protected CLI agent/subshell ancestors and excluding `CanaryTripwireConfig.protected_process_names`.
  3. Issues `os.kill(pid, signal.SIGKILL)` to every target PID, appends a `GuardrailPolicyEvent` (`tier: "ALERT"`, `decision: "sigkill"`), triggers an OS alert banner, and re-arms unless `--once` was passed (used by automated tests).

---

## 4. Vault Migration & Lazy Runtime Bridge Contracts

### `migrate-to-vault`
```text
migrate-to-vault --plan [--root <dir> ...]
migrate-to-vault --apply --vault <vault-name> [--root <dir> ...]
```
- `--plan` (default if no mode flag supplied): strictly read-only; stdout contains **only** file paths, line counts, key names, and `"SECRET"` vs `"NON_SECRET_LITERAL"` tags (`0` secret characters).
- `--apply`: writes vault entries via `stdin` JSON payload, reads back every created reference in memory to assert SHA-256 digest equality before writing `.env.<vault>` templates and unlinking untracked plaintext files.

### `vault-mcp-bridge`
```text
vault-mcp-bridge --url <https-mcp-endpoint> --secret-ref <vault-uri> [--header Authorization] [--prefix "Bearer "]
```
- Speaks line-delimited JSON-RPC 2.0 over `stdin`/`stdout` (MCP stdio transport).
- Defers resolving `--secret-ref` until the first outbound JSON-RPC message arrives (avoiding startup biometric storms across idle MCP servers), caches the token in process memory only, handles both `application/json` and `text/event-stream` (SSE) responses, and strips auth headers on any cross-origin HTTP redirect (`301`/`302`/`303`/`307`/`308`).
