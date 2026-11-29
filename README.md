<div align="center">

# Gcode — Native AI Coding Agent

**A fast, native desktop AI chat and coding agent for Linux.**  
Built from the ground up in **C++20 + Qt 6 / QML** — zero Electron, zero browser-wrapper bloat, full coding workspace in one window.

[![Latest Release](https://img.shields.io/github/v/release/Nicbos/Gcode?display_name=tag&style=flat-square)](https://github.com/Nicbos/Gcode/releases/latest)
[![Platform](https://img.shields.io/badge/Linux-x86__64%20AppImage-2563eb?style=flat-square)](https://github.com/Nicbos/Gcode/releases/latest)
[![Built with](https://img.shields.io/badge/C%2B%2B20-Qt%206%20%2F%20QML-41cd52?style=flat-square)](#open-source-components--license)
[![Terminal](https://img.shields.io/badge/Terminal-libghostty--vt-7c3aed?style=flat-square)](#all-in-one-workspace)
[![Issues](https://img.shields.io/github/issues/Nicbos/Gcode?style=flat-square)](https://github.com/Nicbos/Gcode/issues)

[Download](#download--install-linux) · [Benchmarks](#benchmarks) · [Features](#features) · [Security & SSH](#sandbox-internet-control--remote-ssh) · [Issues](https://github.com/Nicbos/Gcode/issues)

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.png">
    <img alt="Gcode desktop AI coding agent workspace (dark and light themes)" src="assets/hero-dark.png" width="100%">
  </picture>
</p>

> **Releases & Issues repository.** Prebuilt binaries are published in [Releases](https://github.com/Nicbos/Gcode/releases). Use [Issues](https://github.com/Nicbos/Gcode/issues) to report bugs or request features.

---

## At a Glance

| **26/26 Solved, 2.4× Cheaper** | **Native C++20 / Qt 6** | **`libghostty-vt` Terminal** | **Sandboxed & Local-First** |
| :--- | :--- | :--- | :--- |
| **26/26 tasks** on `GLM 5.3` in **81 s** at **$0.056/task** — **2.4× cheaper**, **2.6× fewer input tokens** and **1.6× fewer steps** than Claude Code (52/52 runs across two models) | Zero Electron. Smooth continuous text streaming, incremental Markdown, instant startup | 10 MB output flood in **1.8 s** (11 ms max UI stall), **0% CPU** across 20 idle tabs | `bubblewrap` sandbox + Internet toggle + SSH via isolated `ssh-agent` (never mounts `~/.ssh`) |

---

## Why Gcode?

Even on a high-end workstation with **48 GB of RAM and a fast CPU**, Electron-based AI clients and IDEs routinely stutter when scrolling long conversations, streaming code blocks, or rendering large Markdown files — because every token triggers Chromium DOM reflows and JavaScript garbage-collection pauses.

On the other hand, terminal-only CLIs are fast but lack inline diffs, visual browser automation, and a cohesive workspace UI. **Gcode gives you both:** true native desktop speed (C++20 + GPU-accelerated Qt 6 scene graph) with deep, token-efficient agent tooling.

| | **Gcode (Native C++ / Qt 6)** | **Electron AI IDEs / Clients** | **CLI Coding Agents** |
| :--- | :--- | :--- | :--- |
| **Runtime** | Native C++20 + Qt 6 / QML | Chromium + Node.js | Terminal only |
| **Streaming UX** | Smooth continuous reveal + incremental Markdown | Jittery token chunks / DOM reflows | Raw terminal scroll |
| **Context compaction** | Live visible progress in chat (not a black box) | Hidden or opaque | Hidden or manual |
| **Built-in terminal** | `libghostty-vt` (multi-tab, OSC 133 blocks) | xterm.js | External terminal |
| **Multi-language nav** | Universal Ctags repo map + `outline` + LSP | LSP / grep | Grep / partial AST |
| **Steps per task** (26-task suite, GLM 5.3) | **8.2** | — | 12.8–13.4 |
| **Images in the loop** | `read_file` hands PNG/JPEG/WebP/GIF to a vision model | Varies | Varies |
| **Deep inspection** | `probe`, `analyze`, `trace_value`, failure snapshots | Basic read/grep | Basic read/grep |
| **Isolation** | `bubblewrap` sandbox + Internet toggle + Git worktrees | Usually unsandboxed | Varies |
| **Remote & GitHub** | Built-in SSH servers (isolated `ssh-agent`) + GitHub PRs | Extensions | Manual CLI |
| **Providers** | Any API key + URL (auto-detected) | Often vendor-locked | Varies |

---

## Benchmarks

### How to read this benchmark

Public leaderboards mix tasks of very different difficulty, so a score mostly tells you whether the model could solve the task at all. The harness around the model barely shows. This benchmark measures the harness, not the model. The 26 tasks are medium: current frontier models solve them nearly every time (4 feature and debugging jobs in real projects, 9 bug hunts with hidden tests that a naive fix fails). When every agent solves the task, what is left is the harness's part: how many steps it needs, how many tokens it reads, what that costs and how long it takes. A task that a model solves half the time adds noise, not information. A hard suite like Terminal-Bench is a model benchmark: running it through four harnesses costs a lot and still does not tell you which harness is better. Every task is run twice per agent and model; one task whose environment failed for all four agents is excluded.

**Where the tasks come from.** Not "read a 5,000-line file and change two lines". The four project tasks are real work from my own projects and from open-source repositories: a CSV export feature in a Django app, a live HTTP service to debug, a CLI tool to fix, a download script. The bug hunts are planted defects with hidden test suites that a naive fix does not pass. A harness either does such a task in a few clean steps or spends a dozen round trips on it.

**Two notes.** ZCode is the GLM vendor's own harness, and it lost to everyone here on GLM 5.3 and on DeepSeek alike. One reason is structural: it has no background-process tools, so a dev server it starts is waited on until the command timeout. We did not rerun those runs. That is the harness's problem, and it is what this suite is for. We also ran spot checks on top models (Gemini 4 Carbon, GPT 6.2 Sol) and saw the same picture: Gcode needs the fewest steps and tokens. A full 208-run sweep on those models was too expensive for a one-person project, so the tables below show the two models we could afford to run properly.

### 26-Task Medium Suite: Four Agents, Two Models (Nov 29, 2026)

26 engineering tasks — 4 features in real projects (`ep-sales-csv`, `orders-live`, `youtube-dl-4`, `thefuck-4`) and 9 bug hunts with hidden tests — each run twice per agent, 208 valid runs in total. Same model and pricing for every agent in a round, `medium` reasoning effort.

**GLM 5.3** (list price, `$1.40/1M` uncached input, `$0.26/1M` cached, `$4.40/1M` output):

| Agent | Solved | Mean Time | Mean Steps | Input Tokens | Output Tokens | Cost / Task¹ | Total (26 Tasks) |
| :--- | :---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Gcode** | **26/26 (100%)** | **81 s** | **8.2** | **137,100** | **2,640** | **$0.0563** | **$1.4644** |
| Claude Code | 26/26 (100%) | 128 s | 13.4 | 355,500 | 4,210 | $0.1345 | $3.4959 |
| opencode | 24/26 | 163 s | 12.8 | 318,300 | 5,992 | $0.1302 | $3.3848 |
| ZCode | 24/26 | 173 s | 13.2 | 398,500 | 4,672 | $0.1505 | $3.9133 |

**DeepSeek Flash** (`deepseek-flash`, list price `$0.30/1M` uncached input, `$0.006/1M` cached, `$1.20/1M` output):

| Agent | Solved | Mean Time | Mean Steps | Input Tokens | Output Tokens | Cost / Task¹ | Total (26 Tasks) |
| :--- | :---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Gcode** | **26/26 (100%)** | 66 s | **8.6** | **150,600** | **4,013** | **$0.0092** | **$0.2368** |
| opencode | **26/26 (100%)** | **63 s** | 10.7 | 194,500 | 4,127 | $0.0104 | $0.2728 |
| Claude Code | **26/26 (100%)** | 67 s | 10.3 | 288,000 | 5,414 | $0.0148 | $0.3822 |
| ZCode | 25/26 | 85 s | 12.6 | 430,100 | 5,970 | $0.0194 | $0.5060 |

¹ Every agent billed at the same cache share (94.2% on GLM 5.3, 92.3% on DeepSeek Flash); at its own cache share Gcode paid $0.0655 per GLM task against Claude Code's $0.1320. All prices are list prices with no marketplace discount: DeepSeek Flash at its full-day rate, GLM 5.3 before the Surplus Intelligence discount.

**What it shows:**
- **52/52 runs solved** across both models (Claude Code 52/52, opencode 50/52, ZCode 49/52).
- **Cheapest on both models**: 2.4× cheaper than Claude Code on GLM 5.3 with **2.6× fewer input tokens**; on DeepSeek Flash the lowest cost and **2.9× fewer input tokens than ZCode**.
- **Fewest steps everywhere** (8.2–8.6 against 10.3–13.4): batched LSP checks for all files edited in a step, one-command server smoke tests and edit matching that tolerates indentation drift cut the edit → check → fix round trips.
- On the four real projects alone (GLM 5.3): **177 s and $0.15 per task** against 254–387 s and $0.33–0.36 for the others.

**Real projects vs bug hunts** (GLM 5.3, 8 and 18 runs per agent):

| Task kind | Agent | Solved | Mean Time | Mean Steps | Cost / Task |
| :--- | :--- | :---: | ---: | ---: | ---: |
| Real project (feature, debug, live service) | **Gcode** | **8/8** | **177 s** | **16.0** | **$0.1526** |
| | Claude Code | 8/8 | 254 s | 26.9 | $0.3284 |
| | opencode | 7/8 | 372 s | 22.6 | $0.3384 |
| | ZCode | 7/8 | 387 s | 25.1 | $0.3591 |
| Bug hunt (hidden tests) | **Gcode** | **18/18** | **43 s** | **4.8** | **$0.0135** |
| | Claude Code | 18/18 | 62 s | 7.4 | $0.0482 |
| | opencode | 17/18 | 69 s | 8.4 | $0.0376 |
| | ZCode | 17/18 | 72 s | 7.9 | $0.0578 |

<details>
<summary><b>Earlier benchmarks: GLM 5.4 head-to-head (4 tasks), 5-agent multi-model suite, token efficiency vs ZCode</b></summary>

#### Head-to-Head on `zai:glm-5.4` (`effort=low`, Nov 2026)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/bench-glm54-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/bench-glm54-light.svg">
    <img alt="Gcode vs Claude Code, ZCode, opencode benchmark on zai:glm-5.4" src="assets/bench-glm54-dark.svg" width="100%">
  </picture>
</p>

Four real-world engineering tasks (`ep-sales-csv`, `orders-live`, `youtube-dl-4`, `thefuck-4`) run under identical conditions with the same model and pricing (`$1.40/1M` uncached input, `$0.26/1M` cached input, `$4.40/1M` output):

| Agent | Solved | Mean Time | Mean Steps | Input Tokens (cached) | Output Tokens | API Requests | Cost / Task | Total (4 Tasks) |
| :--- | :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Gcode** | **4/4 (100%)** | **87 s** | **9.0** | **188,260** (88%) | **3,124** | **41** | **$0.0884** | **$0.3538** |
| ZCode | 4/4 (100%) | 131 s | 13.8 | 443,955 (92%) | 4,359 | 59 | $0.1751 | $0.7004 |
| Claude Code | 3/4 | 125 s | — | 403,288 (92%) | 4,403 | 51 | $0.1610 | $0.6440 |
| opencode | 3/4 | 217 s | 16.8 | 289,275 (90%) | 4,558 | 71 | $0.1282 | $0.5130 |

**Why Gcode wins on speed and cost:**
- **1.5×–2.5× faster** (`ep-sales-csv`: 231 s, `orders-live`: 72 s, `youtube-dl-4`: 25 s, `thefuck-4`: 20 s) with the fewest steps (`9.0`) and API requests (`41`).
- **~2× cheaper** than ZCode and Claude Code with **2.1×–2.4× fewer input tokens** — driven by a compact, cache-friendly prompt prefix, batched file reads, and dedicated background process tools (`process_start` / `process_stop`) that avoid 120 s shell timeouts.

#### Multi-Model Five-Agent Suite (4 Private Tasks with Hidden Tests)
Tasks never seen in training data: `shortener` (build from `SPEC.md`, 47 hidden API tests), `ep-sales-csv` (feature in a real Django app, 475 + 11 hidden tests), `ts-money` (fix 34 `tsc` errors across 9 files + hidden tests, no `any`/`@ts-ignore`), and `orders-live` (debug a live HTTP service on 70 assertions).

**Gcode was the only agent to solve 100% across all four tested models (28/28 runs total).**

**GLM 5.3 Flash** (2 repeats per task, 8 runs per agent):
| Agent | Solved | Mean Time | Mean Cost |
| :--- | :---: | :---: | :---: |
| **Gcode** | **8/8 (100%)** | **330 s** | **$0.00061** |
| ZCode | 7/8 | 413 s | $0.00090 |
| opencode | 7/8 | 476 s | $0.00073 |
| Claude Code | 7/8 | 424 s | $0.00280 |
| aider | 4/8 | 145 s | $0.00026 |

**GLM 5.3** (2 repeats per task, 8 runs per agent):
| Agent | Solved | Mean Time | Mean Cost |
| :--- | :---: | :---: | :---: |
| **Gcode** | **8/8 (100%)** | 377 s | **$0.00096** |
| ZCode | 8/8 (100%) | 312 s | $0.00128 |
| Claude Code | 8/8 (100%) | 543 s | $0.00198 |
| opencode | 6/8 | 415 s | $0.00145 |
| aider | 6/8 | 132 s | $0.00002 |

*(DeepSeek V4.1 Flash: Gcode **8/8**, mean time cut from **472 s → 354 s** after batching improvements, **24/24** across all three models. Qwen 3.8 Flash: **4/4**.)*

#### Speed & Token Efficiency (Same Model: GLM 5.3 Flash)
| Benchmark | **Gcode** | **ZCode** | Advantage |
| :--- | :--- | :--- | :--- |
| **Precise codebase questions (16)** | **16/16** · **23 s** · **15k input tokens** | 16/16 · 58 s · 157k tokens | **2.5× faster, 10× fewer tokens** |
| **Vague change requests in Django (12)** | **96–98%** · **68 s** · **270k tokens** | 100% · 401 s · 1M tokens | **~6× faster, ~3.7× fewer tokens** |

</details>

### Native Speed & Zero-Lag UI

Gcode is architected so the UI stays responsive even during heavy streaming, massive diffs, and long sessions:

- **Zero Chromium, zero JS GC pauses** — compiled C++20 driving Qt 6's hardware-accelerated QML scene graph instead of a bundled browser engine.
- **Incremental Markdown & row-level updates** — streaming tokens restyle only the newly arrived characters and update only the changed row in the list model (verified linear-time incremental styling, no full-thread re-layouts).
- **Fluid continuous streaming** — smooth text reveal rather than jerky token-by-token jumping.
- **Built-in `libghostty-vt` terminal** (measured offscreen with software renderer):
  - **10 MB output flood** (`yes | head -n 5000000`): finishes in **1.8 s**, max UI event-loop stall **11 ms**.
  - **50 MB file `cat`**: finishes in **0.6 s**, max UI stall **12 ms**.
  - **20 idle shell tabs**: **0% measurable CPU** over 10 s.

<!-- TODO: Add cold-start time, RSS memory comparison, and UI GIFs/screenshots from release AppImage -->

---

## Features

### Agent Speed & Multi-Language Navigation
- **Parallel tool execution** — batches multiple tool calls in a single turn (file reads, searches, multi-hunk `edit_file` calls) to cut round-trips and wall-clock time.
- **Universal repository map & `outline`** — powered by **Universal Ctags**, giving the agent a compact structural map of symbols across **all major programming languages** (C/C++, Python, JS/TS, Rust, Go, Java, QML, and dozens more) without wasting tokens on full-file reads.
- **LSP integration** — real-time diagnostics immediately after edits plus `definition` and `references` tools.
- **Parallel background subagents (`agent`)** — run up to 3 concurrent background agents (`explore`, `general`, or custom `.gcode/agents/*.md` / `.claude/agents/*.md`) with live log viewing; writer agents work in isolated Git worktrees with a one-click **Merge** button.
- **Transparent context compaction** — long conversations compact automatically with **live visible progress** directly in the chat, never a silent black box.
- **Fewer steps by design** — every file edited in one step is checked on its language server *together* (an interface change and its callers produce no transient cross-file errors); dev-server smoke tests run as one self-cleaning command instead of a background-server round trip; edits that differ only in indentation or blank lines still apply (re-indented, when the match is unique).
- **A prompt that stays cacheable** — the tool list is chosen once per folder (language servers present, Python, GitHub origin) and frozen for the chat, so the prompt prefix is byte-identical: **88–91% of input tokens are cache hits** in the suites above.
- **Runaway-reasoning breaker** (`GCODE_THINK_CAP`) — a step that has produced only reasoning past the cap is aborted once and asked again with a short steering note; the unfinished message is dropped so the prompt cache survives. Off by default.

### Deep Inspection & Safe Editing
- **`probe`** — run targeted, sandboxed inspections to verify runtime or library behavior instead of guessing.
- **`analyze`** — execute read-only Python analysis scripts over your repository with a strict read-only guarantee.
- **`trace_value`** — trace values and data flow across Python codebases.
- **Failure snapshots & automatic checks** — captures rich context when commands fail and automatically runs your project's build/lint/test checks after edits.
- **Guarded edits & instant revert** — read-before-write checks, changed-since-read protection, degenerate-rewrite guards, inline `+N / -M` diffs, and instant revert snapshots.
- **Images as pictures** — `read_file` on a PNG, JPEG, WebP or GIF (a project file, a screenshot the agent wrote to its `/tmp`, or one you attached) sends the picture to a vision model instead of dumping bytes; a text-only model gets a note instead.

### Sandbox, Internet Control & Remote SSH
- **`bubblewrap` sandbox + Internet toggle** — agent commands run sandboxed by default with per-chat toggles for **Sandbox** and **Internet** access (plus an opt-in non-sandboxed mode in Settings). API keys and proxy credentials are automatically stripped from tool environments.
- **Remote SSH servers (`Settings → Servers`)** — add your VPS, staging boxes, or home machines so the agent can run `ssh`, `scp`, and `rsync` **even from inside the sandbox**. Your `~/.ssh` folder and private keys are never mounted into the sandbox: Gcode runs its own isolated `ssh-agent` and exposes only its socket for the explicitly configured hosts.

### Built-in GitHub Integration
- **Local-only credentials** — connect a GitHub token in **Settings → GitHub** (saved locally with `chmod 600`, never passed to the model, and redacted from all tool output).
- **One-click Push & Pull Requests** — **Push** (never `--force`) and **Open PR** right in the Worktree header, with HTTPS push handled via `GIT_ASKPASS`.
- **`github` tool** — `push`, `create_pr`, `comment`, `create_issue`, `checks`, and guarded REST API access (admin and destructive endpoints are blocked).

### All-in-One Workspace
- **Native terminal (`libghostty-vt`)** — multi-tab shell bound to each chat, OSC 133 command blocks with green/red exit-code gutters, scrollback search (`Ctrl+Shift+F`), right-click *Send to chat*, and read-only `terminal_read` for the agent (passwords typed with `echo off` are automatically redacted).
- **Fast embedded browser (CDP)** — built-in Qt WebEngine browser driven via Chrome DevTools Protocol for fast DOM-level inspection and interaction rather than slow screenshot-only clicking *(actively expanding — interactive element-picking mode coming soon)*.
- **Background processes & dev servers** — start, monitor, and stop long-running servers with automatic port detection and forwarding.
- **Git worktrees, MCP, Web search & Project rules** — isolate parallel tasks in Git worktrees, expose Gcode's own tools to other clients over MCP, search the web, and auto-load `AGENTS.md` project instructions.

### Bring Your Own API Key (BYOK)
- **Zero vendor lock-in** — paste any API key and base URL; Gcode automatically detects the provider and fetches all available models.
- **Full local control** — favourite models, per-model `reasoning_effort`, detailed local token/cost logs, and optional startup update notifications from GitHub Releases.

## About the Project

Gcode is a free project by one person. I built it for myself. Every harness I tried did one thing well and missed another: one had the diff UI, another the fast search, a third the sandbox, and none had all of it in one fast, tidy app. It is also a way to show what I can do. It costs nothing, it keeps growing, and I find its bugs and rough edges by using it every day.

**The idea: spend tokens only on what you need.** Many of us do not need automations, skills or a plugin ecosystem on every request. In other agents they are always in the prompt and always billed. The Claude desktop app spends about 18k tokens before your first word, roughly 4× Gcode's first request, and that overhead comes back on every turn of a long chat. With Gcode you can run a cheaper model on the same work, or pay for a better one just to discuss architecture. Subscriptions are often the better deal today, but they tie you to one vendor. With a local model, fewer tokens per task means better results. And when you want to try a new model, you pay for your task, not for a prompt you never asked for.

**What is not here yet.** No skills, no plugins, no connecting third-party MCP servers (Gcode serves its own tools over MCP). I will add them. In my experience they help in narrow cases: a private MCP for an internal service, a skill that strips the AI tone from text. In everyday work, frontend included, even a top Claude model with plugins does not do good work because of a plugin. A person still has to review and steer everything the model does. So the priority here is speed and a lean prompt.

**Where it is behind.** Polished corners, platforms other than Linux, and the breadth of features a team can ship. It is one developer. If something is missing or broken, an [issue](https://github.com/Nicbos/Gcode/issues) tells me what to fix next.

---

## Download & Install (Linux)

1. Download `Gcode-x86_64.AppImage` and `SHA256SUMS.txt` from the [latest release](https://github.com/Nicbos/Gcode/releases/latest).
2. Verify the checksum (recommended):
   ```bash
   sha256sum -c SHA256SUMS.txt
   ```
3. Make it executable and launch:
   ```bash
   chmod +x Gcode-x86_64.AppImage
   ./Gcode-x86_64.AppImage
   ```

### Requirements & Tips

- **System:** 64-bit Linux (`x86_64`), glibc 2.39+ (Ubuntu 24.04+, Debian 13+, Fedora 40+, Arch Linux, or equivalent).
- **No FUSE 2?** Run with `APPIMAGE_EXTRACT_AND_RUN=1 ./Gcode-x86_64.AppImage`.
- **Sandbox:** Install `bubblewrap` (e.g. `sudo apt install bubblewrap`) for sandboxed agent commands, or toggle Sandbox off in **Settings**.
- **Recommended extras:** `universal-ctags` (enables multi-language repository maps and `outline`) and OpenSSH (`ssh`, `ssh-agent` for remote servers).

---

## Open-Source Components & License

Gcode is proprietary software — see [LICENSE](LICENSE) for full terms.

**Built with Qt 6 (LGPLv3).** Gcode dynamically links against Qt 6 libraries bundled inside the AppImage. It also uses:

- **Qt 6** — LGPLv3 ([qt.io](https://www.qt.io/))
- **KDE Frameworks** (`KF6SyntaxHighlighting`, `KF6Pty`, `KF6CoreAddons`, `KF6I18n`) — MIT / LGPLv2.1+
- **libghostty-vt** — MIT ([ghostty.org](https://ghostty.org/))
- **Inter** and **JetBrains Mono** fonts — SIL Open Font License 1.1
