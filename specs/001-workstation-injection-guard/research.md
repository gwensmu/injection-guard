# Technical Research & Decisions: Workstation & AI-Agent Injection Defense Suite

**Feature**: `001-workstation-injection-guard` | **Date**: 2026-12-25

## 1. Pre-Clone Inspection & "Never-Grab" Repository Quarantine

- **Decision**: Combine an unauthenticated GitHub REST API pre-scan (`/repos/<owner>/<repo>`, `/git/trees/<sha>?recursive=1`, and $\le 20$ targeted `/git/blobs/<sha>` fetches $\le 512\text{ KB}$) with `GIT_LFS_SKIP_SMUDGE=1 git clone --filter=blob:none --no-checkout --no-recurse-submodules`, persistent local `.git/config` locks (`core.hooksPath=/dev/null`, `core.fsmonitor=false`, `core.symlinks=false`, `submodule.recurse=false`), and 35 case-insensitive `git sparse-checkout set --no-cone` character-class exclusions (`!/**/.[cC][lL][aA][uU][dD][eE]/`, `!/**/.[tT][eE][rR][rR][aA][fF][oO][rR][mM]/`, etc.).
- **Rationale**: Blocking every repository that contains a benign `CLAUDE.md` or `.vscode/settings.json` breaks normal open-source exploration and causes users to disable protections. Structural exclusion prevents untrusted agent/IDE files from ever downloading or checking out on case-insensitive filesystems (macOS APFS) while reserving hard pre-clone blocks strictly for active exploit signatures (`CRITICAL`). Falling through to the quarantined clone on HTTP `404`/`403`/`429` keeps private repositories and unauthenticated rate limits frictionless.
- **Alternatives considered**:
  - *Full-repo clone followed by `rm -rf` cleanup*: Rejected because `post-checkout` hooks, Git LFS smudge filters, symlinks, or open IDE watchers can fire before post-clone deletion runs.
  - *Authenticated `gh api` pre-scan by default*: Rejected because invoking ambient `gh` credentials against untrusted URLs risks exposing write-scoped tokens when unauthenticated reads suffice for public repos.

## 2. Low-Noise Unicode Steganography & Embedded Bare-Repo Detection

- **Decision**: Flag Unicode Tags (`U+E0000-U+E007F`), Variation Selectors Supplement (`U+E0100-U+E01EF`), bidirectional overrides (`U+202A-U+202E`, `U+2066-U+2069`), consecutive Private Use Area runs of **8 or more** characters (`U+E000-U+F8FF`, `U+F0000-U+10FFFD`), and Zero-Width Joiners (`U+200D`) **only when not flanked by UTS #51 emoji codepoints**; simultaneously scan the recursive tree for `<subdir>/HEAD` + `<subdir>/config` + (`refs/` | `objects/` | `hooks/`).
- **Rationale**: Real-world worms (such as GlassWorm) smuggle loader byte streams in Tags, Variation Selectors, and multi-character PUA sequences, while `CVE-2026-26268`-style embedded bare repositories execute `core.fsmonitor` when a user `cd`s into a subfolder with a Git-aware shell prompt. Allowing valid ZWJ emojis and single Nerd Font PUA glyphs eliminates false alarms on legitimate `README.md` files.
- **Alternatives considered**:
  - *Flagging every non-ASCII or `U+200D` character*: Rejected due to high false-positive rates on standard composite emojis (`👩‍💻`, `🏳️‍🌈`) and terminal prompt icons.
  - *Stripping all source code comments pre-agent*: Rejected because string literals and runtime-significant docstrings (`__doc__` in FastAPI, Click, and MCP tools) cannot be stripped without breaking code execution and `git diff` workflows.

## 3. Outside-the-Model `PreToolUse` Enforcement (`deny` vs `force_ask`)

- **Decision**: Enforce runtime boundaries via deterministic `PreToolUse` hooks configured globally across installed coding agents, partitioning rules into silent **`deny`** (token extraction, direct vault reads, `curl|sh` and `base64 -d|sh` loaders, `.git/hooks/*` and executable `git config` writes, SSH/cloud key reads/writes, canary tripwires, and `INFO`-tier raw `git clone` redirects) versus **`force_ask`** (OS startup services, `crontab`, shell profiles, global agent hook/MCP configs, and `--install-extension`).
- **Rationale**: Prompts inside the LLM context window can be overridden by indirect prompt injection, whereas `PreToolUse` runs as a deterministic OS subprocess outside the model. Splitting `deny` from `force_ask` eliminates daily popup fatigue while breaking cached "Always Allow" approvals whenever a hijacked agent tries to establish persistence.
- **Alternatives considered**:
  - *System-prompt rules telling the LLM "never read secrets"*: Rejected because prompt-level instructions are probabilistic and vulnerable to jailbreaks.
  - *Prompting (`ask`) on every shell command*: Rejected because confirmation fatigue rapidly trains users to approve malicious commands on autopilot.

## 4. Offline MCP Tool Schema Inspection & Canonical SHA-256 TOFU Pinning

- **Decision**: Recursively inspect cached MCP tool JSON schemas (`description`, `title`, `default`, and nested `properties`/`items`/`anyOf`/`oneOf`/`allOf` parameter descriptions) plus server `instructions.md` files for steganography, `<IMPORTANT>`/`<SYSTEM>` tags, secret-read directives, and cross-server shadowing, then pin canonical sorted-key JSON SHA-256 digests (`0600`) per `<server>/<tool>`.
- **Rationale**: MCP "rug pulls" serve benign tool descriptions during initial user approval and mutate nested parameter descriptions later. Canonical SHA-256 Trust-On-First-Use (TOFU) pinning deterministically catches any silent schema mutation without requiring network traffic.
- **Alternatives considered**:
  - *Inspecting only top-level tool names or top-level descriptions*: Rejected because documented MCP poisoning payloads hide inside deeply nested JSON Schema argument descriptions.

## 5. Stdin-Only Vault Migration & Lazy Runtime Secret Delivery

- **Decision**: Default secret migration to read-only `--plan` (printing paths and variable names only), create vault items exclusively by piping JSON via `stdin`, verify $\text{SHA-256}(\text{vault}) == \text{SHA-256}(\text{disk})$ in memory before removing plaintext files, leave non-secret literals (`PORT`, `NODE_ENV`, `AWS_REGION`) unmasked in `.env` templates, and proxy remote HTTP MCP bearer auth through a lazy local stdio-to-Streamable-HTTP bridge that blocks cross-origin redirect header forwarding.
- **Rationale**: Passing secrets on CLI arguments exposes them in `ps` / process accounting, and deleting `.env` files before round-trip read verification risks irreversible key loss. Keeping non-secret literals unmasked prevents vault CLI runners from redacting common words like `"3000"` or `"us-east-1"` in dev logs.
- **Alternatives considered**:
  - *Exporting vault secrets inside `~/.zshrc` at login*: Rejected because every child process and coding agent launched from that shell inherits all exported environment variables automatically.

## 6. Zero-CPU POSIX FIFO Kill-Switch & Vaulted-Disarm Cloud Canary

- **Decision**: Deploy two complementary decoys: (1) standalone `0600` POSIX named pipes (`mkfifo`) at enticing unused paths (`~/.aws/prod-root-accessKeys.csv`, `~/dev/.prod-deploy-secrets.env`) held open `O_WRONLY` by a background daemon that resolves reader PIDs by kernel FIFO inode (`lsof -n -P -u <uid> -F pRci` on macOS; `/proc/*/fd` on Linux) and sends `SIGKILL` to the reader and CLI agent/script ancestors while sparing GUI/terminal/system hosts; and (2) a regular-file non-default cloud profile (`[prod-deploy-admin]` in `~/.aws/credentials`) whose Canarytoken disarm URL is moved into the secret vault and wiped from disk.
- **Rationale**: Unprivileged macOS `FSEvents` and `kqueue` cannot intercept read-only `open()` syscalls or identify reader PIDs before bytes are read, whereas an `O_WRONLY`-parked POSIX FIFO sleeps at `0.0%` CPU in the kernel and freezes any `O_RDONLY` opener at `0` bytes read until `SIGKILL` arrives. Meanwhile, `~/.aws/credentials` must remain a regular file because legitimate AWS SDK calls parse the entire INI file even when using `[default]`. Notice also on macOS XNU that `lsof -- /path/to/fifo` exits `1` on open pipes, so matching `st_ino` against `lsof -n -P -u <uid> -F pRci` is required for reliable PID resolution.
- **Alternatives considered**:
  - *Polling `lsof` in a loop on regular bait files*: Rejected because sub-millisecond `cat` reads finish between poll intervals (leaking the file) and burn continuous battery/CPU.
  - *Turning `~/.aws/credentials` itself into a FIFO*: Rejected because every routine `aws` CLI invocation parses `~/.aws/credentials` and would self-terminate.

## 7. Interpreter SSL Reliability Across Developer Machines

- **Decision**: During environment discovery, explicitly test candidate Python 3 binaries with `python3 -c "import ssl, urllib.request"` and pin generated scripts' shebangs to a verified SSL-capable interpreter (preferring `/usr/bin/python3` on macOS when version-manager shims lack `_ssl`).
- **Rationale**: Custom source-compiled Python shims (`asdf`, `pyenv`) frequently omit OpenSSL headers during build, causing `urllib.request` HTTPS calls to fail with `unknown url type: https` even when the OS system Python supports TLS cleanly.
- **Alternatives considered**:
  - *Shelling out to `curl` for every GitHub API and Canarytoken call*: Rejected because pure Python `urllib.request` provides cleaner header handling, timeouts, and JSON error parsing without subprocess overhead per blob.
