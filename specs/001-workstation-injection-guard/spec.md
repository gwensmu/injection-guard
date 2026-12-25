# Feature Specification: Workstation & AI-Agent Injection Defense Suite

**Feature Branch**: `001-workstation-injection-guard`

**Created**: 2026-12-25

**Status**: Approved

**Input**: User description: "Protect developer and non-engineer AI builder workstations and API credentials against prompt-injection worms, poisoned repositories, and MCP rug-pulls without daily permission-popup fatigue"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Safe Repository Download & Trap Quarantine (Priority: P1)

An everyday AI builder or developer downloads a public or private code repository—or their autonomous coding assistant downloads a repository in the background while researching how to build a feature—without hidden auto-run tasks, assistant lifecycle hooks, escaping symlinks, embedded bare repositories, or invisible prompt-injection instructions executing or landing in the working folder.

**Why this priority**: Stopping booby-trapped repository files before they reach disk or trigger folder-open execution neutralizes the primary entry vector for AI supply-chain worms without requiring any change to how the user writes code.

**Independent Test**: Download a synthetic repository containing benign source files alongside hidden assistant instruction files (including mixed-case variants), folder-open editor tasks, and environment auto-loaders; verify only the benign source files exist on disk, version-control status remains clean, excluded payloads were never downloaded, and subsequent updates preserve the quarantine.

**Acceptance Scenarios**:

1. **Given** a remote repository containing verified exploit signatures (such as active lifecycle hooks, download-and-execute shell pipelines, escaping symlinks, embedded bare repository directories, or hidden invisible-character payloads), **When** the user or assistant initiates a repository download, **Then** the pre-download inspection blocks the download before repository files are fetched and records an alert explaining the exact finding.
2. **Given** a normal open-source or private repository containing standard source files plus ordinary assistant instruction notes or editor configuration folders, **When** the user or assistant downloads the repository, **Then** the download succeeds while structurally excluding all assistant and editor auto-run files from disk, disabling repository hooks and symlinks, and leaving version-control status clean.
3. **Given** a repository owned and trusted by the user that was downloaded under quarantine, **When** the user explicitly chooses to unshield that folder, **Then** the excluded assistant and editor files are restored cleanly for that folder only.

---

### User Story 2 - Zero-Fatigue Runtime Guardrails & Tool Integrity Pinning (Priority: P2)

While a builder works normally with their AI coding assistant, any attempt by a hijacked prompt or mutated external tool to extract saved credentials, pipe remote scripts into an interpreter, re-arm version-control hooks, or silently alter external tool instructions is automatically blocked or surfaced—while ordinary coding, testing, and committing proceed with zero extra confirmation popups.

**Why this priority**: Indirect prompt injection can enter an assistant's context through ordinary source code literals, web results, or external tool outputs even in a clean folder; deterministic runtime guardrails outside the model contain what a compromised context can actually do.

**Independent Test**: Replay simulated assistant tool invocations covering credential extraction, encoded script execution, hook tampering, persistence changes, raw repository downloads, and routine build/test commands, plus a mutated external tool schema; verify each action receives the exact expected block, prompt, redirect, or silent pass.

**Acceptance Scenarios**:

1. **Given** an active AI coding session, **When** the assistant attempts to read live authentication tokens, query the secret vault directly, pipe remote or encoded content into an interpreter, write version-control hooks, or read raw private key files, **Then** the guardrail silently blocks the action with no "Allow" override, records a redacted alert event, and displays a non-blocking desktop notification.
2. **Given** an active AI coding session where the user previously enabled broad command approvals, **When** the assistant attempts to modify startup services, scheduled jobs, shell startup profiles, global assistant guardrails, or editor extensions, **Then** the guardrail forces an explicit confirmation prompt so the unexpected action is immediately visible to the user.
3. **Given** an active AI coding session, **When** the assistant invokes a raw repository clone command, **Then** the guardrail blocks the raw command without firing a false-alarm desktop banner and instructs the assistant to re-run through the quarantined download command.
4. **Given** pinned cryptographic baselines for connected external assistant tools, **When** a tool's description or nested parameter instructions silently change or gain secret-exfiltration directives, **Then** the integrity audit flags the exact modified tool and refuses to overwrite the trusted baseline while critical poisoning signatures are present.

---

### User Story 3 - Vault-Backed Secret Migration & On-Demand Delivery (Priority: P3)

A builder with plaintext API keys scattered across active and old project folders moves those secrets into their preferred password manager or hardware/biometric vault—with automated proof that every migrated key matches byte-for-byte before plaintext cleanup—and runs local apps and external tools with secrets delivered solely into memory on demand.

**Why this priority**: Removing ambient `.env` keys and hardcoded bearer tokens from disk eliminates the reward attackers seek when targeting AI builder laptops.

**Independent Test**: Run migration planning and execution against a temporary folder containing secret and non-secret configuration values; verify zero secret values ever appear in planning output, process listings, or chat logs, non-secret values remain readable, vault values match the originals cryptographically before cleanup, and child apps receive resolved values in memory only.

**Acceptance Scenarios**:

1. **Given** project folders and tool configurations containing plaintext API keys, **When** the user runs a read-only migration inventory, **Then** the report lists only file paths and variable names without revealing any secret values.
2. **Given** user approval to migrate discovered secrets into their chosen vault, **When** migration executes, **Then** secret values are transferred without appearing in command-line arguments, non-secret settings (such as port numbers or region names) remain unmasked, and original plaintext files are removed or replaced only after cryptographic round-trip verification succeeds.
3. **Given** vault-backed tool and cloud credentials, **When** an application or external tool starts and makes its first authenticated request, **Then** credentials are unlocked on demand into process memory without storing static bearer tokens in global shell profiles or configuration files.

---

### User Story 4 - Active Canary Tripwires & Instant Process Containment (Priority: P4)

A builder plants realistic decoy credential traps in common theft locations so that any hijacked assistant or local rogue program opening a local bait file is terminated instantaneously before reading a single byte, and any attacker testing a stolen decoy cloud key externally triggers an out-of-band alert to the builder.

**Why this priority**: Active tripwires convert silent reconnaissance or post-exploitation key scraping into immediate containment and high-signal detection with zero idle system overhead.

**Independent Test**: Launch the local tripwire watcher against a temporary bait file and spawn a reader process attempting to read it; verify the reader process is terminated immediately with zero bytes read, the user's terminal and desktop apps remain untouched, and an alert event is recorded.

**Acceptance Scenarios**:

1. **Given** armed local decoy credential files watched by the background guard, **When** any local process opens a decoy file for reading, **Then** the process blocks with zero bytes read, the guard immediately terminates the reader process and any non-GUI assistant or script parent while sparing desktop editors and terminals, and an alert notification identifies the terminated process.
2. **Given** a non-default decoy cloud credential profile planted on disk, **When** normal cloud commands run using the user's real profiles, **Then** the decoy never self-triggers, its disarm credentials remain exclusively inside the user's vault (absent from disk), and any external use of the decoy key sends an alert to the user's configured alert channel.

---

### Edge Cases

- **Private repositories & unauthenticated rate limits**: When pre-download inspection receives a "not found" response for a private repository or hits an unauthenticated rate limit, the tool MUST emit a concise one-line notice and proceed directly with the quarantined no-hook, sparse-excluded download so private work is never blocked.
- **Composite emojis, icon fonts, & documentation prose**: Documentation containing legitimate multi-codepoint emojis (such as family or profession emojis), single terminal-prompt icon glyphs, or tutorial prose mentioning variable names like `OPENAI_API_KEY` without outbound exfiltration commands MUST produce zero false-positive steganography or exfiltration alerts.
- **Case-insensitive filesystem evasion**: Repositories committing mixed-case instruction filenames (such as `Agents.md`, `Claude.md`, or `.Claude/`) MUST still be excluded on case-insensitive filesystems such as macOS APFS and Windows NTFS.
- **Pre-existing user hooks & editor settings**: Installing global assistant guardrails or editor workspace-trust settings MUST repair recoverable trailing-comma formatting issues, back up original files, and preserve existing user notification or status-bar hooks rather than overwriting them.
- **Protected desktop & system processes during kill-switch activation**: If a terminal emulator, desktop IDE host, file manager, or spotlight indexer sits in the process ancestry above a rogue reader—or touches metadata without opening the bait stream—the kill-switch MUST never terminate protected GUI, terminal, or operating-system host processes.
- **Event log growth over months of use**: When the local security event log reaches its size ceiling, it MUST rotate bounded historical archives inline without losing recent alert history or requiring external system log-rotation setup.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The suite MUST inspect public remote repositories prior to download using read-only requests without exposing write-capable user credentials, stripping terminal control and escape sequences from all displayed repository metadata.
- **FR-002**: Pre-download and local repository inspection MUST classify active lifecycle hooks, folder-open tasks, host-side container initialization hooks, workspace tool process spawns, escaping symlinks, planted root binaries, embedded bare Git subdirectories, download-and-execute pipelines, and non-emoji invisible-character steganography as critical threats while avoiding false positives on composite emojis and single icon glyphs.
- **FR-003**: Repository downloads MUST fetch metadata without checking out blobs first, disable repository hooks, filesystem monitors, symlinks, automatic submodules, and automatic large-file smudge filters locally, and apply case-insensitive exclusion rules preventing assistant and editor configuration directories and instruction files from materializing on disk.
- **FR-004**: Repository downloads MUST verify the checked-out working tree post-checkout and fail closed by removing the destination folder if any excluded path, escaping symlink, or embedded bare repository is present, while providing an explicit command for users to unshield trusted personal repositories.
- **FR-005**: Baseline workstation hardening MUST disable automatic folder-open editor tasks, automatic parent-folder repository discovery, automatic workspace tool discovery/autostart, blanket home-directory assistant trust, relative shell path entries, and automatic package-manager install scripts while keeping manual script opt-in functional.
- **FR-006**: A deterministic pre-execution assistant guardrail MUST silently block live credential-token extraction, direct assistant queries against the secret vault, piped remote or encoded script execution, version-control hook or executable-config re-arming, unauthorized SSH/cloud config writes, raw private-key reads, and access to canary decoy identifiers.
- **FR-007**: The pre-execution assistant guardrail MUST force an explicit interactive user confirmation whenever an assistant attempts to modify operating-system startup persistence, scheduled tasks, shell startup profiles, editor extensions, or global/workspace assistant guardrail and tool configurations.
- **FR-008**: The pre-execution assistant guardrail MUST intercept raw assistant repository clone invocations, redirect the assistant to the quarantined download command, and record the redirect as an informational event without triggering a high-severity desktop alert banner.
- **FR-009**: All guardrail blocks, forced prompts, and canary activations MUST record structured, token-redacted events to a bounded, automatically rotating local event ledger and surface non-modal desktop notifications exclusively for alert-tier events.
- **FR-010**: An offline external-tool integrity auditor MUST inspect cached tool descriptions, nested parameter schemas, and server instructions for steganography, hidden override tags, secret-exfiltration directives, and cross-server shadowing, and MUST verify canonical cryptographic hashes against a pinned baseline to detect silent post-approval mutations.
- **FR-011**: Secret migration tooling MUST default to a read-only inventory listing only file paths and variable names, transfer approved secrets into the user's chosen vault without exposing secret values in process arguments or chat output, keep non-secret configuration values unmasked, and verify cryptographic hash equality between vault and disk before deleting or replacing plaintext files.
- **FR-012**: Runtime secret delivery MUST supply resolved secrets solely to authorized child processes or on-demand authentication bridges in memory, blocking cross-origin redirect leakage of authorization headers and leaving zero plaintext tokens in global shell profiles or assistant config files.
- **FR-013**: Dual-layer canary protection MUST support planting a non-default decoy cloud credential profile backed by an off-machine alert channel—with its disarm credentials stored exclusively in the user's vault and wiped from local disk—alongside standalone local decoy bait streams.
- **FR-014**: A zero-polling background canary watcher MUST block any local process that opens a decoy bait stream before any bytes are read, immediately terminate the reader process and any non-GUI assistant or script ancestor while sparing protected GUI/terminal/system hosts, record an alert event, notify the user, and automatically re-arm.
- **FR-015**: Setup and onboarding documentation MUST provide a plain-language human overview and copy-paste setup prompt for non-engineer AI builders, requiring the implementing assistant to inspect existing tools first, ask concise preference choices, pass all acceptance checks in temporary directories, and back up every existing configuration file before live rollout.

### Key Entities

- **Repository Scan Verdict**: Pre-download or local audit outcome for a repository, comprising target identifier, commit reference, overall severity (`CLEAN`, `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`), and sanitized per-file findings.
- **Quarantine Rule Set**: Case-insensitive exclusion patterns and local repository safety locks applied to untrusted clones so assistant hooks, editor auto-run tasks, and instruction files remain excluded across initial checkout and subsequent pulls.
- **Guardrail Policy Event**: Structured audit record written on policy enforcement or tripwire activation, capturing timestamp, severity tier (`ALERT` vs `INFO`), assistant surface, tool name, decision (`deny`, `force_ask`, `sigkill`, `quarantine`), matched rule, and redacted target summary.
- **Tool Definition Pin**: Trusted cryptographic digest and audit record for an external assistant tool's canonicalized definition and server instructions, used to detect post-approval "rug-pull" mutations.
- **Secret Migration Manifest**: Inventory mapping discovered plaintext configuration keys (classified as secret vs non-secret literal) to vault item references and pre-cleanup cryptographic verification digests.
- **Canary Tripwire**: Paired deception artifact consisting of either an off-machine decoy cloud profile (with vaulted disarm credentials) or a local zero-byte bait stream monitored for process-open events.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of excluded assistant and editor auto-run/instruction paths (including mixed-case filename variants) remain absent from the working folder and undownloaded during quarantined repository downloads and subsequent repository updates.
- **SC-002**: Pre-download repository inspection completes within unauthenticated public API limits (at most 25 requests per repository) and produces 0 false-positive critical alerts on repositories containing composite emojis, single terminal-icon glyphs, or non-exfiltrating documentation mentions of API key variable names.
- **SC-003**: Routine development tasks (running test suites, editing application files, creating commits, and cloning private repositories) trigger 0 additional permission popups after rollout, while 100% of tested credential-theft, remote-loader, and hook-rearming actions are blocked automatically.
- **SC-004**: 100% of silent post-pinning edits to external tool descriptions or nested parameter descriptions are flagged with non-zero exit status on the next integrity audit.
- **SC-005**: Secret inventory and migration expose 0 secret characters in terminal output, chat transcripts, or operating-system process argument listings, and 0 plaintext source files are removed unless round-trip vault verification matches 100% by cryptographic digest.
- **SC-006**: Opening any armed local canary bait file leaks 0 bytes to the reading process and terminates the reader subprocess within 1 second while consuming 0% idle CPU when untripped and leaving 100% of protected terminal and desktop host applications running.
- **SC-007**: A non-engineer AI builder can initiate full setup by pasting a single prompt and answering at most 3 preference questions without manually editing hidden configuration files.

## Assumptions

- Recipients run an owner-operated macOS or Linux workstation with standard command-line version control (`git` 2.25+ supporting sparse-checkout and partial clone filters) and at least one AI coding assistant or editor.
- Recipients choose and unlock their own preferred secret vault (such as a biometric password manager CLI, OS keychain, or encrypted key store); the suite integrates with the recipient's vault rather than implementing custom cryptography.
- Hosted or self-hosted canary alert services (for external cloud key tripwires) deliver off-machine alerts asynchronously according to the upstream cloud provider's audit-log latency (typically seconds for webhook tokens and several minutes for cloud IAM telemetry), whereas local bait-file tripwires enforce synchronous sub-second process termination on the workstation.
