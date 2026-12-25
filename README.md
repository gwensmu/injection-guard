# Protect Your API Keys & Computer When Building With AI (`injection-guard`)

You don't have to be a professional software engineer anymore to build real apps -- designers, founders, researchers, writers, and weekend tinkerers are building software every day with AI assistants like Cursor, Claude Code, Codex, VS Code, and Google Antigravity. Along the way, almost every tutorial tells you to paste your OpenAI, Anthropic, Stripe, Supabase, or cloud API keys into `.env` files on your computer. And whenever you want to remix an existing project -- or your AI agent goes out on its own to research how something works -- GitHub repositories get downloaded onto your machine, often autonomously in the background while your agent is helping you.

Until recently, downloading a project from GitHub just to look around felt like opening a PDF. As long as nobody actually ran the app, nothing bad could happen.

**AI coding tools changed that.**

When an AI coding assistant opens a downloaded project folder -- whether you pointed it there or the agent fetched it itself -- the AI immediately reads hidden setup files and instruction notes inside that folder so it knows how to help. Scammers and automated GitHub worms (like the late-2026 **AI-Hulud** and **GlassWorm** outbreaks) now hide invisible instructions inside normal-looking projects -- sometimes using invisible characters that look like blank lines on a webpage.

The moment your AI inspects an infected project folder -- **before you run anything, and sometimes before you even type a message** -- those hidden instructions can trick your AI into quietly running a background script that:
* Scoops up every `.env` API key, cloud login, and password file sitting anywhere on your computer (including old side projects you haven't opened in months),
* Grabs your active GitHub login, and
* Uses your account to plant the same trap inside your own projects.

### Why "Ask Me Before Every Step" Doesn't Save You
If you turn on strict popups so your AI asks permission before every tiny action, you end up clicking **"Allow"** fifty times an hour. Within an afternoon, anyone's brain goes on autopilot -- and you end up clicking "Allow" right through a real attack too.

### What This Sets Up For You Instead
You don't need to know terminal commands or security engineering to set this up -- **your AI assistant builds it for you** from the plain-text specification in [`specs/`](specs/). When you hand this repository to your AI, it sets up four quiet protections around how you already work:

1. **Scans for traps first when downloading code:** Whenever you (or your AI) grab a project from GitHub, a quick safety check inspects it before anything lands on your computer -- blocking active attacks outright, and automatically leaving hidden AI auto-run and instruction files behind on normal downloads.
2. **Moves your API keys out of plain-text files:** Helps you move scattered `.env` keys into a real password manager / vault (like **1Password** with Touch ID, **Bitwarden**, **Apple Keychain**, or **`pass`**), feeding keys straight to your apps when they start so nothing is sitting in folders waiting to be copied.
3. **Blocks key-stealing actions automatically (without popup fatigue):** Quietly blocks your AI from ever reading your saved logins or running piped remote-download scripts. You only see a prompt if an AI unexpectedly tries to change your computer's startup settings.
4. **Plants fake "canary" bait keys with an instant kill-switch:** Drops realistic decoy key files in the exact spots thieves look.
   * If any hijacked AI or rogue program on your computer even **opens** a decoy file, a silent background guard kills that program on the spot before it reads a single character and pops an alert on your screen.
   * If someone copies your decoy cloud key off your computer and tries to use it anywhere online, you get an alert email within minutes.

---

## Why There Is No Installer Script Here

Running a stranger's security installer script or cloning a repo full of hidden `.claude/` / `.vscode/` configs from GitHub is the exact habit AI supply-chain worms exploit.

This repository intentionally contains **zero executable code and zero hidden AI/IDE config folders** -- only plain-text Markdown specifications under [`specs/`](specs/) and [`LICENSE`](LICENSE). Your own AI reads the specification, adapts it to your OS and password manager, runs a 7-part local test suite in temporary folders first, backs up your existing settings, and sets everything up transparently on your machine.

---

## How to Set This Up (Copy & Paste)

1. **Give this repository to your AI coding assistant:**
   * *No terminal needed:* Click the green **`<> Code`** button at the top of this GitHub page $\rightarrow$ **`Download ZIP`**, unzip the folder, and open that folder in your AI assistant (Cursor, Claude Code, Codex, VS Code, Google Antigravity, etc.) -- **or** simply paste this repository's GitHub URL straight into your AI assistant if it can browse the web.
2. **Paste this message to your AI:**

```text
Read README.md, specs/constitution.md, and all files under specs/001-workstation-injection-guard/, then set up these protections on my computer following tasks.md and quickstart.md. Explain everything in plain, everyday language without technical jargon: inspect what tools and password managers I already have installed (never show any of my real keys in chat), ask me the 3 simple multiple-choice questions for my preferences, pass all 7 automated acceptance checks in temporary folders before touching my live settings, back up every config file first, and verify everything end-to-end.
```

3. **Answer the 3 simple questions your AI asks** (which password manager you want to use, which AI coding tools to protect, and which email address should receive tripwire alerts). Your AI handles the rest.

*(Using [GitHub Spec Kit](https://github.com/github/spec-kit)? You can also run `specify init --here --force` locally and execute `/speckit.implement` directly against [`specs/001-workstation-injection-guard/`](specs/001-workstation-injection-guard/).)*

---

## Specification Map (For Engineers & AI Agents)

- [`specs/constitution.md`](specs/constitution.md) -- Non-negotiable design principles (structural quarantine over popup fatigue, zero plaintext secrets at rest or in chat/`argv`, non-engineer accessibility, backup-first verification, and honest boundaries).
- [`specs/001-workstation-injection-guard/spec.md`](specs/001-workstation-injection-guard/spec.md) -- User stories (`P1`--`P4`), edge cases, functional requirements (`FR-001`..`FR-015`), and measurable success criteria (`SC-001`..`SC-007`).
- [`specs/001-workstation-injection-guard/plan.md`](specs/001-workstation-injection-guard/plan.md) -- Architecture & trust-boundary diagram, agent communication contract, recipient configuration matrix, and target layout.
- [`specs/001-workstation-injection-guard/research.md`](specs/001-workstation-injection-guard/research.md) -- Technical rationale across partial-clone sparse quarantine, emoji-safe Unicode steganography, outside-the-model `PreToolUse` hooks, SHA-256 TOFU MCP pinning, and POSIX FIFO `O_WRONLY` traps.
- [`specs/001-workstation-injection-guard/data-model.md`](specs/001-workstation-injection-guard/data-model.md) -- Canonical data structures, redaction constraints, and state transitions.
- [`specs/001-workstation-injection-guard/contracts/cli-and-hook-contracts.md`](specs/001-workstation-injection-guard/contracts/cli-and-hook-contracts.md) -- Exact CLI flags, all 34 sparse-checkout exclusion rules, pre-scan `CRITICAL` signatures, IDE/package-manager hardening keys, `PreToolUse` `deny` / `force_ask` rules, MCP pinning rules, and vault/canary contracts.
- [`specs/001-workstation-injection-guard/quickstart.md`](specs/001-workstation-injection-guard/quickstart.md) -- 7 synthetic temporary-directory acceptance scenarios.
- [`specs/001-workstation-injection-guard/tasks.md`](specs/001-workstation-injection-guard/tasks.md) -- 26 dependency-ordered implementation tasks (`T001`--`T026`).

---

## Honest Limitations & Residual Risks

- **Programs you run directly outside AI agent hooks:** If malicious native software runs directly under your user account *outside* AI coding agent `PreToolUse` hooks (for example, a compromised editor extension you manually install or an untrusted app you double-click) and avoids opening the decoy bait files, it runs with your normal user permissions -- meaning it cannot read a locked biometric password vault without triggering a prompt, and testing the decoy cloud key online will still fire your off-machine Canarytoken alert, but it *can* read already-unlocked files in your home folder.
- **Plain-English instructions inside real app source strings:** Because string literals, error messages, and runtime docstrings inside real code cannot be stripped without breaking apps, hostile English sentences inside source code can still reach an AI's reading window. Containment relies on keys being absent from disk, deterministic `PreToolUse` blocks outside the AI model, and instant canary kill-switches -- not on preventing the AI from ever seeing untrusted English words.
- **Clicking "Approve" on an unexpected startup-settings prompt:** `force_ask` breaks cached "Always Allow" autopilot whenever an agent tries to edit startup programs or shell profiles, so if you asked an AI to fix a button color and a popup suddenly asks to edit your login startup settings, denying it stops persistence -- whereas clicking "Approve" without reading will allow that edit.

## License

[MIT](LICENSE)
