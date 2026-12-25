# Data Model: Workstation & AI-Agent Injection Defense Suite

**Feature**: `001-workstation-injection-guard` | **Date**: 2026-12-25

## 1. `RepositoryScanVerdict`

In-memory and CLI-rendered audit result produced by `injection-guard scan` and `injection-guard audit-local`.

| Field | Type | Required | Constraints & Validation Rules |
| :--- | :--- | :--- | :--- |
| `RepositoryScanVerdict.target` | `string` | Yes | Non-empty repository slug (`<owner>/<repo>`) or normalized local directory path; ANSI CSI/OSC and ASCII control bytes (`0x00-0x1F` except `\t`/`\n`, plus `0x7F-0x9F`) stripped before display. |
| `RepositoryScanVerdict.ref` | `string` | Yes | Commit SHA or resolved Git ref (`1..256` printable ASCII chars, control bytes stripped). |
| `RepositoryScanVerdict.verdict` | `enum` | Yes | One of `"CLEAN"`, `"LOW"`, `"MEDIUM"`, `"HIGH"`, `"CRITICAL"`, equal to the maximum `ScanFinding.severity` present (or `"CLEAN"` when `findings` is empty). |
| `RepositoryScanVerdict.findings` | `list[ScanFinding]` | Yes | Ordered highest-to-lowest severity; `LOW` informational doc checks omitted when `content_alerts` is empty. |

## 2. `ScanFinding`

Per-path finding inside a `RepositoryScanVerdict`.

| Field | Type | Required | Constraints & Validation Rules |
| :--- | :--- | :--- | :--- |
| `ScanFinding.path` | `string` | Yes | Repository-relative POSIX path (`1..4096` chars, ANSI/control bytes stripped, never starting with `/`). |
| `ScanFinding.severity` | `enum` | Yes | One of `"LOW"`, `"MEDIUM"`, `"HIGH"`, `"CRITICAL"`. Path-only presence of standard AI/IDE configs MUST cap at `"HIGH"` and escalate to `"CRITICAL"` only when active exploit content, symlink escape, planted executable, oversized dotdir loader ($\ge 150\text{ KB}$), or embedded bare repo is matched. |
| `ScanFinding.reason` | `string` | Yes | Non-empty human-readable rule explanation (`1..512` chars). |
| `ScanFinding.content_alerts` | `list[string]` | Yes | Distinct matched content signatures; PUA steganography requires $\ge 8$ consecutive PUA codepoints and ZWJ steganography excludes `U+200D` flanked by UTS #51 emoji codepoints. |

## 3. `GuardrailPolicyEvent`

Single JSON object line appended to `events.jsonl` (auto-rotated at **2 MB** across `.1`..`.3` archives).

| Field | Type | Required | Constraints & Validation Rules |
| :--- | :--- | :--- | :--- |
| `GuardrailPolicyEvent.ts` | `string` | Yes | UTC ISO-8601 timestamp (`YYYY-MM-DDTHH:MM:SSZ`). |
| `GuardrailPolicyEvent.tier` | `enum` | Yes | One of `"ALERT"` or `"INFO"`. Desktop OS notifications fire if and only if `tier == "ALERT"`. |
| `GuardrailPolicyEvent.surface` | `string` | Yes | Source identifier (`"antigravity"`, `"claude-code"`, `"codex"`, `"gemini-cli"`, `"cursor"`, `"cli"`, or `"canary-killswitch"`). |
| `GuardrailPolicyEvent.tool` | `string` | Yes | Invoked tool or subcommand name (`1..128` chars, e.g., `"Bash"`, `"Write"`, `"clone"`, `"fifo-open"`). |
| `GuardrailPolicyEvent.decision` | `enum` | Yes | One of `"deny"`, `"force_ask"`, `"sigkill"`, `"quarantine"`, `"abort"`. Routine `"allow"` outcomes MUST NOT write records. |
| `GuardrailPolicyEvent.rule` | `string` | Yes | Non-empty matched policy rule identifier or summary (`1..256` chars). |
| `GuardrailPolicyEvent.target_redacted` | `string` | Yes | Command or file path truncated to $\le 500$ chars with bearer tokens, `ghp_*`/`gho_*`/`sk-*`/`AKIA*` prefixes, and inline secret assignments masked as `***REDACTED***`. |

## 4. `ToolDefinitionPinStore`

Persisted JSON file (`0600` permissions) written by `injection-guard audit-mcp --pin`.

| Field | Type | Required | Constraints & Validation Rules |
| :--- | :--- | :--- | :--- |
| `ToolDefinitionPinStore.schema_version` | `integer` | Yes | Exact integer `1`. |
| `ToolDefinitionPinStore.pinned_at` | `string` | Yes | UTC ISO-8601 timestamp (`YYYY-MM-DDTHH:MM:SSZ`). |
| `ToolDefinitionPinStore.pins` | `map[string, string]` | Yes | Keys formatted as `<server_name>/<artifact_name>` (`1..256` chars); values are lowercase 64-hex-character SHA-256 digests of canonical UTF-8 sorted-key JSON (or normalized UTF-8 Markdown for `instructions.md`). Writing/overwriting pins MUST be refused whenever active `CRITICAL` poisoning findings exist. |

## 5. `SecretMigrationEntry`

Logical record representing a discovered key or credential candidate in `migrate-to-vault`.

| Field | Type | Required | Constraints & Validation Rules |
| :--- | :--- | :--- | :--- |
| `SecretMigrationEntry.source_path` | `string` | Yes | Absolute path to discovered `.env*`, key file, or MCP config; never deleted if git-tracked (`git ls-files --error-unmatch`). |
| `SecretMigrationEntry.key_name` | `string` | Yes | Environment variable or header identifier (`1..256` chars); safe to display in `--plan` output. |
| `SecretMigrationEntry.classification` | `enum` | Yes | One of `"SECRET"` or `"NON_SECRET_LITERAL"`. Well-known non-secret keys (`PORT`, `HOST`, `NODE_ENV`, `APP_ENV`, `AWS_REGION`, `AWS_DEFAULT_REGION`, `LOG_LEVEL`, boolean/numeric literals) classify as `"NON_SECRET_LITERAL"` and remain plaintext in `.env` templates. |
| `SecretMigrationEntry.vault_ref` | `string` | Conditional | Required when `classification == "SECRET"`; vault URI/reference (e.g., `op://<vault>/<item>/<field>`) resolved only in memory. |
| `SecretMigrationEntry.sha256_digest` | `string` | Conditional | Required before source cleanup when `classification == "SECRET"`; lowercase 64-hex-character SHA-256 digest of raw secret bytes, which MUST equal the SHA-256 digest read back from `vault_ref` prior to deleting or replacing `source_path`. |

## 6. `CanaryTripwireConfig`

Configuration and runtime state for local FIFO honeypots and off-machine cloud Canarytokens.

| Field | Type | Required | Constraints & Validation Rules |
| :--- | :--- | :--- | :--- |
| `CanaryTripwireConfig.fifo_paths` | `list[string]` | Yes | $\ge 1$ absolute paths to standalone `0600` POSIX named pipes (`S_ISFIFO(mode)` must be true); MUST NEVER point to files parsed during normal CLI startups (such as `~/.aws/credentials` or `~/.zshrc`). |
| `CanaryTripwireConfig.protected_process_names` | `set[string]` | Yes | Non-empty set of GUI, terminal, and OS daemon executable names (`Antigravity`, `Code`, `Cursor`, `iTerm2`, `Terminal`, `tmux`, `Finder`, `mdworker`, `Spotlight`, `launchd`, `systemd`) that MUST NEVER receive `SIGKILL`. |
| `CanaryTripwireConfig.cloud_profile_name` | `string` | Yes | Non-default INI profile name (e.g., `"prod-deploy-admin"`, never `"default"`), stored in `~/.aws/credentials` with `0600` permissions. |
| `CanaryTripwireConfig.disarm_vault_item` | `string` | Yes | Vault item identifier storing the Canarytoken management/disarm URL and auth token; no local file on disk may retain the disarm token after setup completes (`0` residual plaintext copies). |

## State Transitions

- **Repository Quarantine Lifecycle**: `Remote Untrusted` $\xrightarrow{\text{scan == CRITICAL}}$ `Aborted (Logged)` | `Remote Untrusted` $\xrightarrow{\text{scan} \le \text{HIGH or 404/429}}$ `Quarantined Clone (hooks disabled + 34 sparse exclusions)` $\xrightarrow{\text{explicit user unshield}}$ `Unshielded Trusted Repo`.
- **FIFO Honeypot Lifecycle**: `Armed (blocked in kernel O_WRONLY, 0% CPU)` $\xrightarrow{\text{rogue open(O_RDONLY)}}$ `Reader Frozen (0 bytes read)` $\xrightarrow{\text{inode PID lookup + ancestry filter}}$ `SIGKILL Sent + ALERT Logged` $\xrightarrow{\text{close wfd + 50ms settle}}$ `Armed`.
- **Secret File Lifecycle**: `Plaintext Discovered (--plan)` $\xrightarrow{\text{stdin vault write}}$ `Vault Item Created` $\xrightarrow{\text{SHA-256 readback match}}$ `Replaced by Vault Template & Plaintext Securely Removed`.
