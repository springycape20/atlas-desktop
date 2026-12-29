# ATLAS

Official Windows installers, documentation links, and update feed for **ATLAS** (current release: **v0.17.1**).

- **Website:** https://atlasapp.net.co/
- **Latest download (Windows 10/11 x64):** [ATLAS 0.17.1](https://github.com/springycape20/atlas-desktop/releases/latest)
- **Privacy & data handling:** [docs/PRIVACY.md](docs/PRIVACY.md)
- **Licensing scope:** [LICENSING.md](LICENSING.md)

## Changes in 0.17.1

- **Settings returns you to your page:** opening Settings from the menu while on Companion or Teamwork, then closing it, took you to Chat. You now stay on the page you were on.

## Changes in 0.17.0

- **PC control:** Ask for something on your PC and ATLAS does it on screen, step by step, with its own amber cursor. Your pointer stays where you left it and you can keep working. A small control bar shows each step, with Pause, Stop and a box for new instructions.
- **Permission modes:** Auto, Manual, Accept edits, Plan and Bypass permissions, beside the message box. Bypass still refuses commands and file changes it can see reach outside your project folder or into Windows. It checks the text of a command and is not a sandbox.
- **PC tasks:** Teach ATLAS a task once and ask for it by name, or put it in a routine. See what ATLAS did with before and after pictures, and undo file changes in the project folder.
- **Hyperion (Pro):** Missions, security checks, hackathon tools, evidence, controls and usage. Colab now lives here: use the switch at the top of the menu to move between Themis, your chats, and Hyperion.
- **Companion:** Share your screen with sound, ask “what’s this?”, or say “do that for me”. The chat fills the page, and Recent activity is a pop-out.
- **Voice:** Voice input works again; it failed to start in 0.16. You can also keep a conversation going hands-free and talk over ATLAS to interrupt it.
- **Morning briefing:** A routine that tells you about your next events, unread email, reminders and the news. Calendar and mailbox are optional and read-only.
- **Optional Gemini features:** Let Gemini control your PC, or go live while it watches a shared window. Both are off until you add your own key. **With a free key, Google may use your screen and voice to train its AI, and people may look at them.**
- **Easier to start and use:** Setup asks what you want to do first, a Simple layout shortens the menu, and ATLAS says so when an AI account needs signing in again.
- **Clearer errors:** A lost connection, a busy AI service, an expired sign-in or a chat that is too long is explained in plain words.
- **Lower memory use** at startup, readable light theme throughout, and chats that stay at the latest message.
- **Security updates:** Electron 45.8.2 with a newer Chromium, and updated `ws`, `hono` and MCP SDK.
- **Early features:** the Gemini options have not been tried with Google’s real service, the briefing has not been tried with a real mailbox, and hands-free conversation has not been tried with a real microphone and speakers. Control of a PC has been tested with Codex and Claude, and partly with Gemini’s own app.

## What is ATLAS?

ATLAS is a local Windows desktop workspace for **Codex**, **Claude Code**, optional **Gemini (`agy acp`)**, and optional **local or custom models**: Ollama, LM Studio and llama.cpp on your PC, or any OpenAI-compatible service with your own API key.

- **Intelligent Task-Aware Auto-Routing:** Automatically classifies prompts across 9 local categories (`bug_debug`, `code_edit`, `refactor_multifile`, `architecture_plan`, `code_review_audit`, `frontend_ui_visual`, `large_context_synthesis`, `writing_docs`, `quick_qa`) with complexity scoring, installed-provider filtering, opt-in Gemini auto-routing, session stickiness, catalog-backed **Fast / Balanced / Strong** tiers, auto-effort scaling, per-model cooldown step-down, local outcome learning (`routing-outcomes.json`), workflow benchmark feedback, optional loopback local classification, inline routing pills, and 1-click **Retry stronger** — while manual overrides, project pins, and custom intent routing rules always win.
- **Live Split-Screen Compare & One-Click Second Opinion:** Compare Codex and Claude side by side in Free core (`Compare` toggle or `/compare [prompt]`), run 3-way Trio Compare with Gemini in Pro, commit your preferred reply with **Continue with this reply**, or cross-check any Assistant turn in one click with strictly read-only **Second opinion ▾**.
- **Unified Assistant, `/` Slash Commands & In-App Command Editor:** Chat with your AI providers in one workspace, switch providers/models/effort inline, create/edit/preview custom Markdown prompt commands (`$ARGUMENTS`) right inside ATLAS (`/commands`) with starter templates (`/review`, `/commit`, `/explain`, `/test-plan`), and access discovered provider skills.
- **Connections Hub (Shared MCP):** Manage local stdio and remote Streamable HTTP MCP servers in one place (**Tasks → Connect → Connections** or `/connections`) with Windows DPAPI (`safeStorage`) encrypted credentials, one-click **MCP Config Import** (Claude Desktop, Cursor, Windsurf), per-tool approval rules (`ask` / `allow-chat` / `deny` with read-only/destructive badges), an in-memory redacted **MCP Call Inspector Drawer**, 8 curated presets, Global/Project scopes, and per-chat active toggles.
- **Auto-Detect Local Models (`/local`):** Probe standard loopback ports for running Ollama (`11434`), LM Studio (`1234`), and llama.cpp (`8080`) servers on explicit click and switch local models inline via `/local` or `/model`.
- **PR / Branch Review Mode & Recurring Local Automations:** Run strictly read-only structured reviews (**Blocker / Warning / Suggestion**) on local Git branches or explicitly loaded GitHub PRs via local `gh` CLI in **Review Center** (with confirmation-gated comment posting), and schedule opt-in zero-AI-token local Git/project checks (**Scheduled checks**) surfaced directly in **Activity**.
- **Colab & 3-LLM Trio Mode (Pro):** Let models build, check, and review each other's work in isolated Git worktrees with task-aware automatic role assignment, optional per-stage model/effort routing, automated checks before review, dispute rulings, and 2- or 3-lane Workflow Graphs.
- **Project Context, Onboarding & Privacy Controls:** Live 4-step Activity onboarding checklist, optional read-only Markdown / Obsidian vault references, per-chat context toggles, fresh preview receipts before sending, project editor, interactive PowerShell terminals, Git panel, and sandboxed local previews.
- **My Work & Shared Teamwork (Pro):** Project boards, reusable Board Templates (**Release Checklist**, **Bug & Incident Triage**, **Feature Sprint**), owner board archive/restore/permanent delete, permanent deleted-task purge, protected drafts, account-bound invitations, and 5-second zero-ciphertext revision-ping sync.
- **Companion Texts First & Browses While You Watch (new in 0.16.1):** Save a goal, such as a game you are making or a job you are looking for, and a daily **Opportunity scout** messages you with places to promote it, events, game jams or matching job openings. A new **Browser** tab shows the Companion searching and filling in forms live; it asks before every submit, apply, send or pay click, never types passwords or card numbers, and **Take over** or **Stop** hands control back at any time. Works with Codex, Claude Code and Gemini.
- **Your Own Models (new in 0.16.0, free):** Connect Assistant and Companion to a model server on your PC, your network, or an internet service with your own API key (OpenRouter, Groq, Mistral and others). Servers off your PC need your consent for that exact address, internet servers must use HTTPS, keys stay in Windows encrypted storage and only go to the server they were saved for, and ATLAS asks before sending text that looks like a password or key.
- **Companion (new in 0.15.0):** A Companion page and quick-ask overlay (optional global hotkey) with chat threads, local memories, reminders, scheduled routines with safety and approval rules, and optional screen sharing and voice. Companion runs through your installed provider CLIs, a local model, opt-in Gemini, or the OpenAI Responses API with your own OpenAI API key (kept in Windows secure storage); see [docs/PRIVACY.md](docs/PRIVACY.md).
- **Optional Local Voice:** Local Whisper speech recognition and Windows speech (spoken replies, wake-word, and follow-up listening all start off on new installations).

## Accounts, Pricing & Licensing

- **ATLAS Account:** Signing in to a free ATLAS account is required to open the desktop workspace.
- **Free Core:** Assistant chat, Companion, intelligent task-aware auto-routing, 2-way Split-Screen Compare, Second Opinion, intent routing rules, `/` slash commands & editor, Connections Hub (importer, per-tool approvals, Call Inspector), local and custom model connections with your own API key, local model auto-detect, PR/Branch review, Scheduled checks, project tools, terminals, Git/diff review, local voice, and read-only Markdown vault context are included free.
- **ATLAS Pro (Optional):** **A$10/month** or **A$90/year** (25% annual savings) via Stripe hosted checkout unlocks **Hyperion** (missions, security checks and hackathon tools), **Colab** (including 3-LLM Trio Compare & Trio Colab), **Parallel runs**, **Workflow benchmarks**, **My Work**, and **Teamwork / Shared Teamwork**. Cancel anytime via **Account → Manage subscription**.
- **Bring Your Own AI Accounts:** ATLAS does not resell or mark up AI tokens; Codex, Claude Code, and Gemini usage remain under your own provider accounts and terms.
- **Source & Licence:** Ongoing development is maintained in a private repository. Previously distributed MIT-covered software retains its MIT permissions; see [LICENSING.md](LICENSING.md) and the third-party notices bundled with every installer.

## Install & Setup

1. Download **ATLAS-Setup-0.17.1.exe** from [Releases](https://github.com/springycape20/atlas-desktop/releases/latest) (Windows 10/11 x64).
2. Run the installer — it installs per-user without admin elevation and lets you **choose any installation folder** (defaulting to `%LOCALAPPDATA%\Programs\atlas-local-desktop`).
   - *Unsigned installer note:* Windows installers are currently unsigned. If Windows SmartScreen warns you, choose **More info → Run anyway** (only run installers downloaded from this repository's Releases page).
3. Sign in or create an ATLAS account, then click **Install and sign in** under **Settings → Provider accounts** for **Codex**, **Claude Code**, and/or optional **Gemini** (`agy`) CLIs (or connect a local loopback model server).

### Updating

Open **Settings → App updates** to check, download, and install new releases. Both stable (`latest.yml`) and beta (`beta.yml`) channels receive `v0.17.1`.

## Support, Privacy & Security

- Report bugs and feature requests in [GitHub Issues](https://github.com/springycape20/atlas-desktop/issues) (use **Settings → Help → Bug report builder** in-app to prepare a redacted local report first).
- Review privacy, billing, and account-deletion details in [docs/PRIVACY.md](docs/PRIVACY.md).
- Report security vulnerabilities privately via [GitHub Security Advisories](https://github.com/springycape20/atlas-desktop/security/advisories/new).
- Never post passwords, API keys, chats, or private diagnostics in public issues.

*Independent software built by springycape20. Not affiliated with OpenAI, Anthropic, or Google.*
