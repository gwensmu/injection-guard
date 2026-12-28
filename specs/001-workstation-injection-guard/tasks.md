---
description: "Task list for Workstation & AI-Agent Injection Defense Suite implementation"
---

# Tasks: Workstation & AI-Agent Injection Defense Suite

**Input**: Design documents from `/specs/001-workstation-injection-guard/`

**Prerequisites**: [plan.md](./plan.md) (required), [spec.md](./spec.md) (required for user stories), [research.md](./research.md), [data-model.md](./data-model.md), [contracts/cli-and-hook-contracts.md](./contracts/cli-and-hook-contracts.md)

**Tests**: Included across all four user stories because the project constitution (`IV. Backup-First & Pre-Rollout Behavioral Verification`) mandates automated temporary-fixture verification before modifying live user dotfiles.

**Organization**: Tasks are grouped by user story (`US1`..`US4`) so each protection layer can be implemented, tested, and verified independently prior to backup-first workstation rollout.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (distinct files, no incomplete dependencies)
- **[Story]**: Maps task to User Story (`[US1]`, `[US2]`, `[US3]`, `[US4]`)
- Exact file paths included in every task description (`<toolkit-root>/...` denotes the recipient's local synthesis directory)

---

## Phase 1: Setup (Environment Discovery & Workspace Scaffolding)

**Purpose**: Read-only machine inspection, plain-language preference confirmation (`FR-015`, `SC-007`), and isolated synthesis directory initialization.

- [ ] T001 Inspect host OS, shell, `git` version ($\ge 2.25$), SSL-capable `python3` interpreter (`import ssl`), installed coding assistants/IDEs, and installed secret-vault CLIs without reading or printing secret values, recording verified capabilities in `<toolkit-root>/configs/detected-env.json`
- [ ] T002 Present plain-language onboarding summary and collect the 3 recipient choices (secret vault CLI, coding assistants/IDEs to protect, and canary alert channel/decoy paths) into `<toolkit-root>/configs/recipient-choices.json`
- [ ] T003 [P] Create local synthesis directory layout (`<toolkit-root>/bin/`, `<toolkit-root>/configs/service-templates/`, `<toolkit-root>/tests/`) with SSL-verified Python shebang header template in `<toolkit-root>/configs/shebang.txt`

---

## Phase 2: Foundational (Shared Telemetry, Sanitization, & Backup Primitives)

**Purpose**: Core shared event ledger, ANSI/token sanitization, and timestamped config-backup utilities required by all user stories (`FR-009`, `FR-015`).

**⚠️ CRITICAL**: Complete Phase 2 before starting User Story phases.

- [ ] T004 Implement ANSI CSI/OSC control-byte sanitizer and inline credential redactor (`ghp_*`, `gho_*`, `sk-*`, `AKIA*`, bearer tokens) in `<toolkit-root>/bin/guard_common.py` enforcing `data-model.md` constraints for `GuardrailPolicyEvent.target_redacted`
- [ ] T005 Implement bounded 2 MB inline auto-rotating JSONL event writer (`.1`..`.3`) and alert-only OS desktop notifier (`osascript` on macOS / `notify-send` on Linux) in `<toolkit-root>/bin/guard_common.py` enforcing `data-model.md` constraints for `GuardrailPolicyEvent.ts`, `data-model.md` constraints for `GuardrailPolicyEvent.tier`, `data-model.md` constraints for `GuardrailPolicyEvent.surface`, `data-model.md` constraints for `GuardrailPolicyEvent.tool`, `data-model.md` constraints for `GuardrailPolicyEvent.decision`, and `data-model.md` constraints for `GuardrailPolicyEvent.rule`
- [ ] T006 [P] Implement timestamped dotfile backup and trailing-comma-tolerant JSON/TOML config merger preserving existing user hooks in `<toolkit-root>/bin/backup_and_merge.py`

**Checkpoint**: Shared sanitization, rotating event telemetry, and backup-first config merger ready.

---

## Phase 3: User Story 1 - Safe Repository Download & Trap Quarantine (Priority: P1) 🎯 MVP

**Goal**: Inspect remote repositories read-only before download and enforce blobless, hook-disabled, case-insensitive `sparse-checkout` quarantine on every repository clone (`FR-001`..`FR-005`, `SC-001`, `SC-002`).

**Independent Test**: Run `pytest` / `unittest` on `<toolkit-root>/tests/test_injection_guard.py` verifying Scenario 1 (never-grab clone + infected `git pull`) and Scenario 2 (emoji-safe Unicode steganography + embedded bare-repo detection) inside `tempfile.TemporaryDirectory`.

### Tests for User Story 1

- [ ] T007 [P] [US1] Write synthetic partial-clone, mixed-case `sparse-checkout`, infected `git pull`, `unshield`, emoji-safe Unicode steganography, and embedded bare-repo tests in `<toolkit-root>/tests/test_injection_guard.py`

### Implementation for User Story 1

- [ ] T008 [US1] Implement unauthenticated GitHub REST API pre-scanner (`scan`) and local tree auditor (`audit-local`) with embedded bare-repo, oversized dotdir loader, symlink-escape, planted-binary, and emoji-safe Unicode steganography detectors in `<toolkit-root>/bin/injection-guard`, enforcing `data-model.md` constraints for `RepositoryScanVerdict.target`, `data-model.md` constraints for `RepositoryScanVerdict.ref`, `data-model.md` constraints for `RepositoryScanVerdict.verdict`, `data-model.md` constraints for `RepositoryScanVerdict.findings`, `data-model.md` constraints for `ScanFinding.path`, `data-model.md` constraints for `ScanFinding.severity`, `data-model.md` constraints for `ScanFinding.reason`, and `data-model.md` constraints for `ScanFinding.content_alerts`
- [ ] T009 [US1] Implement blobless no-checkout cloner (`clone`) with HTTP `404`/`403`/`429` private-repo fallthrough, `.git/config` safety locks, 35 case-insensitive `sparse-checkout --no-cone` exclusion patterns (including `.terraform/` while preserving `.terraform.lock.hcl`), fail-closed post-checkout tree verification, plus `shield` and `unshield` subcommands in `<toolkit-root>/bin/injection-guard`
- [ ] T010 [P] [US1] Implement interactive `git()` shell wrapper routing `git clone` (with `GIT_UNSAFE_CLONE=1` escape hatch) to `injection-guard clone` in `<toolkit-root>/configs/shell-git-wrapper.sh`
- [ ] T011 [P] [US1] Implement baseline IDE Workspace Trust, parent-folder Git disablement, relative-`PATH` cleanup, and `npm`/`pnpm` `ignore-scripts=true` profile generator in `<toolkit-root>/bin/apply_baseline_hardening.py`

**Checkpoint**: User Story 1 independently functional and verified against temporary Git repositories.

---

## Phase 4: User Story 2 - Zero-Fatigue Runtime Guardrails & Tool Integrity Pinning (Priority: P2)

**Goal**: Enforce outside-the-model `PreToolUse` `deny` / `force_ask` / `INFO`-redirect boundaries across installed coding assistants and detect MCP tool schema poisoning or post-approval rug-pulls via SHA-256 TOFU pinning (`FR-006`..`FR-010`, `SC-003`, `SC-004`).

**Independent Test**: Run `<toolkit-root>/tests/test_pretool_guard.py` and MCP pinning tests in `<toolkit-root>/tests/test_injection_guard.py` verifying Scenarios 3, 4, and 5 across all configured agent hook schemas.

### Tests for User Story 2

- [ ] T012 [P] [US2] Write `PreToolUse` policy decision matrix tests (`deny`, `force_ask`, `INFO` `git clone` redirect, silent `allow`, and 2 MB inline log auto-rotation) across `protojson` and `hookSpecificOutput` envelopes in `<toolkit-root>/tests/test_pretool_guard.py`
- [ ] T013 [P] [US2] Add offline MCP nested-schema poisoning, cross-server shadowing, and SHA-256 mutation detection tests to `<toolkit-root>/tests/test_injection_guard.py`

### Implementation for User Story 2

- [ ] T014 [US2] Implement `PreToolUse` policy engine (`deny` for token/vault extraction, piped/base64 loaders, `CVE-2026-26268` `.git/hooks` & executable `git config` writes, SSH/cloud key access, and canary tripwires; `INFO` redirect for raw `git clone`; `force_ask` for OS persistence, shell profiles, global hooks, and `--install-extension`) in `<toolkit-root>/bin/agent-pretool-guard`
- [ ] T015 [US2] Implement `audit-mcp` recursive JSON Schema / `instructions.md` poisoning scanner and canonical SHA-256 TOFU pin store (`0600`) plus `events` log viewer/rotator subcommands in `<toolkit-root>/bin/injection-guard`, enforcing `data-model.md` constraints for `ToolDefinitionPinStore.schema_version`, `data-model.md` constraints for `ToolDefinitionPinStore.pinned_at`, and `data-model.md` constraints for `ToolDefinitionPinStore.pins`

**Checkpoint**: User Stories 1 and 2 pass all synthetic CLI, hook-envelope, rotation, and MCP rug-pull tests.

---

## Phase 5: User Story 3 - Vault-Backed Secret Migration & On-Demand Delivery (Priority: P3)

**Goal**: Inventory and migrate scattered plaintext `.env*`, cloud, and MCP bearer tokens into the recipient's chosen secret vault via `stdin` with SHA-256 round-trip verification and zero-plaintext runtime delivery (`FR-011`, `FR-012`, `SC-005`).

**Independent Test**: Run `<toolkit-root>/tests/test_migrate_to_vault.py` confirming `--plan` emits zero secret bytes, non-secret literals remain plaintext, vault writes use `stdin` only, SHA-256 mismatches abort cleanup, and `vault-mcp-bridge` strips auth headers on cross-origin redirects.

### Tests for User Story 3

- [ ] T016 [P] [US3] Write zero-leak `--plan` output, non-secret literal classification, `stdin`-only vault write, SHA-256 mismatch abort, git-tracked file skip, and cross-origin MCP redirect stripping tests in `<toolkit-root>/tests/test_migrate_to_vault.py`

### Implementation for User Story 3

- [ ] T017 [US3] Implement read-only `--plan` scanner and `--apply` `stdin`-piped vault migrator with in-memory SHA-256 round-trip verification and `.git/info/exclude` updates in `<toolkit-root>/bin/migrate-to-vault`, enforcing `data-model.md` constraints for `SecretMigrationEntry.source_path`, `data-model.md` constraints for `SecretMigrationEntry.key_name`, `data-model.md` constraints for `SecretMigrationEntry.classification`, `data-model.md` constraints for `SecretMigrationEntry.vault_ref`, and `data-model.md` constraints for `SecretMigrationEntry.sha256_digest`
- [ ] T018 [P] [US3] Implement lazy stdio-to-Streamable-HTTP MCP bearer auth proxy supporting JSON + SSE responses and blocking cross-origin redirect header forwarding in `<toolkit-root>/bin/vault-mcp-bridge`
- [ ] T019 [P] [US3] Implement on-demand cloud CLI `credential_process` helper resolving vault credentials into session memory in `<toolkit-root>/bin/vault-cloud-cred-process`

**Checkpoint**: Secret migration and lazy runtime bridges verified in isolated fixtures with zero plaintext exposure.

---

## Phase 6: User Story 4 - Active Canary Tripwires & Instant Process Containment (Priority: P4)

**Goal**: Arm zero-CPU POSIX FIFO honeypots that freeze and `SIGKILL` any local reader process with 0 bytes leaked while sparing GUI/terminal hosts, alongside a non-default cloud Canarytoken decoy whose disarm link is vaulted and wiped from disk (`FR-013`, `FR-014`, `SC-006`).

**Independent Test**: Run `<toolkit-root>/tests/test_canary_killswitch.py` verifying a spawned reader process opening a temporary FIFO exits via `SIGKILL` (`-9` or `137`) with `""` stdout while the test runner survives and `events.jsonl` logs `decision: "sigkill"`.

### Tests for User Story 4

- [ ] T020 [P] [US4] Write zero-byte FIFO freeze, kernel-inode reader PID lookup, ancestry filtering (sparing protected GUI/terminal hosts), `SIGKILL` containment, and vaulted-disarm-wipe tests in `<toolkit-root>/tests/test_canary_killswitch.py`

### Implementation for User Story 4

- [ ] T021 [US4] Implement multi-FIFO `O_WRONLY` zero-CPU watcher, kernel-inode reader resolver (`lsof -n -P -u <uid> -F pRci` on macOS / `/proc/*/fd` on Linux), `PPID` ancestry filter, and `SIGKILL` dispatcher in `<toolkit-root>/bin/canary-killswitch`, enforcing `data-model.md` constraints for `CanaryTripwireConfig.fifo_paths` and `data-model.md` constraints for `CanaryTripwireConfig.protected_process_names`
- [ ] T022 [P] [US4] Implement non-default cloud Canarytoken generator and `stdin` vault disarm-URL mover (zeroing and unlinking any temporary management JSON) in `<toolkit-root>/bin/plant-cloud-canary`, enforcing `data-model.md` constraints for `CanaryTripwireConfig.cloud_profile_name` and `data-model.md` constraints for `CanaryTripwireConfig.disarm_vault_item`
- [ ] T023 [P] [US4] Create user-session service templates for `canary-killswitch` (`LaunchAgent` plist for macOS and `systemd --user` unit for Linux) in `<toolkit-root>/configs/service-templates/`

**Checkpoint**: All 4 User Stories implemented and passing synthetic test suites prior to touching live dotfiles.

---

## Phase 7: Polish, Backup-First Live Rollout, & End-to-End Verification

**Purpose**: Execute full pre-rollout test gate, create timestamped backups, wire chosen live assistant/IDE/service hooks, and report plain-language verification status (`Constitution IV`, `FR-015`).

- [ ] T024 Execute complete temporary-fixture test suite (`<toolkit-root>/tests/test_*.py`) verifying all 7 `quickstart.md` scenarios pass before any home-directory modification
- [ ] T025 Create timestamped backups via `<toolkit-root>/bin/backup_and_merge.py` and install binaries into `~/.local/bin/`, shell `git clone` wrapper, IDE/package-manager baseline hardening, global `PreToolUse` hooks, initial `audit-mcp --pin` baseline, armed `canary-killswitch` background service, and non-default cloud canary decoy
- [ ] T026 Verify live end-to-end workstation paths (interactive `git clone` routing, live `PreToolUse` block/allow behavior, active `canary-killswitch` daemon status, and `injection-guard events` health) and present a plain-language completion summary listing active protections, backup locations, `unshield` usage, and residual boundaries

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1 (Setup)**: Starts immediately; read-only inspection + 3 recipient preference questions.
- **Phase 2 (Foundational)**: Depends on Phase 1; provides shared sanitization, rotating JSONL telemetry, and backup-first config merging that block Phases 3–7.
- **Phases 3–6 (User Stories `US1`..`US4`)**: All depend on Phase 2 completion; can execute sequentially in priority order (`P1` $\rightarrow$ `P2` $\rightarrow$ `P3` $\rightarrow$ `P4`) or in parallel across separate files.
- **Phase 7 (Rollout & Verification)**: Depends on all selected User Stories passing temporary-fixture tests (`T024` gates `T025`).

### User Story Dependencies

- **US1 (P1 — Pre-Clone & Quarantine)**: Independent after Phase 2; delivers immediate repository-download protection as standalone MVP.
- **US2 (P2 — Runtime `PreToolUse` & MCP Pinning)**: Independent of US3/US4; extends `<toolkit-root>/bin/injection-guard` with `audit-mcp` and `events` while adding standalone `<toolkit-root>/bin/agent-pretool-guard`.
- **US3 (P3 — Vault Secret Migration & Bridges)**: Completely independent of US1/US2/US4 (`migrate-to-vault`, `vault-mcp-bridge`, `vault-cloud-cred-process`).
- **US4 (P4 — Canary Tripwires & `SIGKILL` Watcher)**: Uses Phase 2 telemetry and the recipient's vault from Phase 1; independent of US1/US2 codebase modules.

### Parallel Opportunities

- Within Phase 3 (`US1`): `T010` (`shell-git-wrapper.sh`) and `T011` (`apply_baseline_hardening.py`) run in parallel with `T008`–`T009`.
- Within Phase 4 (`US2`): `T012` and `T013` run in parallel; `T014` (`agent-pretool-guard`) and `T015` (`audit-mcp`) touch separate binaries and can run in parallel.
- Within Phase 5 (`US3`): `T018` (`vault-mcp-bridge`) and `T019` (`vault-cloud-cred-process`) run in parallel alongside `T017` (`migrate-to-vault`).
- Within Phase 6 (`US4`): `T022` (`plant-cloud-canary`) and `T023` (`service-templates/`) run in parallel alongside `T021` (`canary-killswitch`).

---

## Parallel Example: User Story 3 & User Story 4

```bash
# Once Phase 2 (Foundational) completes, independent binaries can be built in parallel:
Task: "T018 [P] [US3] Implement lazy stdio-to-Streamable-HTTP MCP bearer auth proxy in <toolkit-root>/bin/vault-mcp-bridge"
Task: "T019 [P] [US3] Implement on-demand cloud CLI credential_process helper in <toolkit-root>/bin/vault-cloud-cred-process"
Task: "T021 [US4] Implement multi-FIFO O_WRONLY zero-CPU watcher and SIGKILL dispatcher in <toolkit-root>/bin/canary-killswitch"
Task: "T022 [P] [US4] Implement non-default cloud Canarytoken generator and vault disarm-URL mover in <toolkit-root>/bin/plant-cloud-canary"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1 (Discovery & 3 Questions) + Phase 2 (Sanitizer, Rotating Telemetry, Backup Merger).
2. Complete Phase 3 (`US1` — Pre-Clone API Scanner + Never-Grab Sparse-Checkout Cloner + Baseline Hardening).
3. Validate `test_injection_guard.py` in temporary directories before enabling the `git clone` wrapper.

### Full Defense-in-Depth Delivery

1. Complete Phases 1–6 inside `<toolkit-root>/` without touching live home-directory dotfiles.
2. Run `T024` full synthetic acceptance suite (all 7 scenarios in `quickstart.md`).
3. Execute `T025` backup-first rollout and `T026` live end-to-end verification.
