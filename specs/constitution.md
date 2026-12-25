# injection-guard Constitution

## Core Principles

### I. Structural Quarantine Over Prompt Fatigue
Defenses MUST eliminate exposure structurally rather than training users to click through confirmation dialogs. Untrusted repository configuration and instruction files MUST be excluded before checkout so they never materialize in the working tree. Pure credential-theft, encoded-loader, and hook-rearming actions with zero legitimate assistant utility MUST be hard-denied automatically with no interactive override, reserving interactive confirmation strictly for persistence and global configuration changes where user intent mismatches are immediately obvious.

### II. Zero Plaintext Secrets at Rest or in Transcripts
Production and personal API keys, cloud credentials, and tool tokens MUST reside in a user-selected secret vault rather than plaintext workspace files or assistant configs. Migration, runtime injection, and audit workflows MUST NEVER print secret values into chat transcripts or logs, MUST NEVER pass secret values via command-line process arguments, MUST verify cryptographic round-trip equality before removing any plaintext source file, and MUST store canary disarm credentials inside the vault rather than on disk.

### III. Human-Accessible Onboarding for All AI Builders
User-facing documentation, preference prompts, status summaries, and security alerts MUST be written in plain, jargon-free language intelligible to non-engineer builders (designers, founders, researchers, writers, and hobbyists) as well as software engineers. Implementing agents MUST handle shell, configuration, vault, and background-service mechanics directly rather than requiring manual dotfile surgery from the user.

### IV. Backup-First & Pre-Rollout Behavioral Verification (NON-NEGOTIABLE)
All acceptance checks MUST execute and pass against synthetic temporary fixtures before any live user configuration file, shell profile, editor setting, or global assistant hook is modified. Every modified user configuration file MUST have a timestamped backup created prior to write, and existing user hooks or per-project settings MUST be preserved rather than overwritten.

### V. Evidence-Grounded Claims & Explicit Residual Boundaries
Specifications, diagnostics, and user documentation MUST distinguish deterministic, verified protections from residual risks (such as same-user native execution outside assistant hooks or semantic instructions inside ordinary source literals). Artifacts MUST NOT promise complete host isolation or require cloud infrastructure migrations to adopt baseline workstation protections.

## Shareability & Privacy Constraints

- Repository specifications, templates, and documentation MUST contain zero machine-specific home paths, personal names, company identifiers, hostnames, vault item IDs, or live account identifiers.
- Operating system service managers, installed coding assistants, secret vaults, shell environments, and canary alert channels MUST be modeled as explicit recipient configuration choices with synthetic examples.
- The shareable blueprint repository MUST remain free of hidden auto-executing assistant hooks or workspace task configurations so recipients never have to violate the project's own safety model to adopt it.

## Quality Gates & Acceptance Workflow

- Every specification change MUST keep user scenarios independently testable across pre-download quarantine, runtime tool guardrails, tool-definition integrity pinning, vault secret migration, and canary containment.
- Steganography and exfiltration detectors MUST validate composite emojis, single icon glyphs, and ordinary documentation references without false-positive alerts.
- Routine development actions (running tests, editing application source, making standard version-control commits, and downloading private repositories) MUST incur zero extra confirmation prompts.

## Governance

This constitution supersedes ad-hoc implementation shortcuts across `README.md` and all `specs/` artifacts. Amendments require:
1. Updating `specs/constitution.md` with explicit rationale and semantic version increment (`MAJOR` for principle removals or incompatible redefinitions, `MINOR` for new principles or expanded constraints, `PATCH` for editorial clarifications).
2. Re-verifying consistency across `README.md` and active `specs/` feature documents (`spec.md`, `plan.md`, `data-model.md`, `contracts/`, `quickstart.md`, and `tasks.md`).
3. Confirming zero personal or machine-specific identifiers appear in any tracked or staged file prior to commit.

**Version**: 1.0.0 | **Ratified**: 2026-12-25 | **Last Amended**: 2026-12-25
