# injection-guard recipe

A plain-text blueprint you hand to your own AI coding assistant (Claude Code, Cursor, Codex, VS Code, Google Antigravity, etc.) to protect your API keys and computer against prompt-injection worms, poisoned GitHub repos, and MCP rug-pulls -- **without daily permission-popup fatigue**.

Built for anyone building with AI -- whether you're a software engineer or a designer, founder, researcher, or tinkerer with `.env` keys on your laptop and autonomous agents pulling code from GitHub on your behalf.

## Why There Is No Installer Script Here

Running a stranger's security script or cloning a repo full of hidden `.claude/` / `.vscode/` configs from GitHub is the exact habit AI supply-chain worms exploit.

This repository intentionally contains **zero executable code and zero hidden config files** -- only `[RECIPE.md](RECIPE.md)`, the structured specification under `[specs/](specs/)`, and `[LICENSE](LICENSE)`. Your own AI reads the specification, adapts it to your OS and password manager (1Password, Bitwarden, Apple Keychain, `pass`, `age`, etc.), runs a 7-part local test suite, backs up your settings, and sets it up transparently on your machine.

## Quick Start

1. Read the 2-minute overview at the top of **[RECIPE.md](RECIPE.md)** and save `RECIPE.md` to your computer.
2. Point your AI coding assistant at `RECIPE.md` and paste:

```text
Read RECIPE.md and set up these protections on my computer. Explain everything in plain, everyday language without technical jargon: check what tools and password managers I already have installed (never show any of my real keys in chat), ask me a few simple multiple-choice questions for my preferences, back up my existing settings first, and build and test everything for me.
```

3. Answer the 3 preference questions your AI asks.

*(Optional extra caution before handing any downloaded file to an AI: `LC_ALL=C tr -cd '\11\12\15\40-\176' < RECIPE.md > RECIPE.clean.md` strips all non-ASCII / invisible characters.)*

## What Your AI Builds From `RECIPE.md`

- **Pre-clone trap scanner & "never-grab" Git quarantine (`injection-guard`):** Scans GitHub repos via read-only REST API before cloning and uses blobless `sparse-checkout` rules so hidden AI hooks and auto-run configs never materialize on disk -- even when an autonomous agent clones a repo in the background.
- **Vault-backed `.env` & MCP secret migration:** Moves scattered plaintext API keys behind biometric/vault unlock so nothing sits in project folders waiting to be scraped.
- **Zero-fatigue `PreToolUse` guard & MCP schema pinning:** Silently blocks credential-theft commands, piped remote-script loaders, `.git/hooks` re-arming, and mutated MCP tool descriptions while letting normal coding run uninterrupted.
- **Dual-layer canary tripwires:** Plants an off-box cloud Canarytoken decoy plus local zero-CPU FIFO honeypot files that `SIGKILL` any rogue process the instant it opens a bait file (0 bytes leaked).

## License

[MIT](LICENSE)
