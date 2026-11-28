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

| **Faster & ~2× Cheaper** | **Native C++20 / Qt 6** | **`libghostty-vt` Terminal** | **Sandboxed & Local-First** |
| :--- | :--- | :--- | :--- |
| **4/4 solved** on `GLM 5.4` in **87 s** (**$0.088/task**) — **1.5–2.5× faster** and **~2× cheaper** than ZCode & Claude Code | Zero Electron. Smooth continuous text streaming, incremental Markdown, instant startup | 10 MB output flood in **1.8 s** (11 ms max UI stall), **0% CPU** across 20 idle tabs | `bubblewrap` sandbox + Internet toggle + SSH via isolated `ssh-agent` (never mounts `~/.ssh`) |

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
| **Deep inspection** | `probe`, `analyze`, `trace_value`, failure snapshots | Basic read/grep | Basic read/grep |
| **Isolation** | `bubblewrap` sandbox + Internet toggle + Git worktrees | Usually unsandboxed | Varies |
| **Remote & GitHub** | Built-in SSH servers (isolated `ssh-agent`) + GitHub PRs | Extensions | Manual CLI |
| **Providers** | Any API key + URL (auto-detected) | Often vendor-locked | Varies |

---

## Benchmarks

### Head-to-Head on `zai:glm-5.4` (`effort=low`, Nov 2026)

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

<details>
<summary><b>More benchmarks: 5-agent multi-model suite (28/28 solved) &amp; token efficiency vs ZCode</b></summary>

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

### Deep Inspection & Safe Editing
- **`probe`** — run targeted, sandboxed inspections to verify runtime or library behavior instead of guessing.
- **`analyze`** — execute read-only Python analysis scripts over your repository with a strict read-only guarantee.
- **`trace_value`** — trace values and data flow across Python codebases.
- **Failure snapshots & automatic checks** — captures rich context when commands fail and automatically runs your project's build/lint/test checks after edits.
- **Guarded edits & instant revert** — read-before-write checks, changed-since-read protection, degenerate-rewrite guards, inline `+N / -M` diffs, and instant revert snapshots.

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
- **Git worktrees, MCP, Web search & Project rules** — isolate parallel tasks in Git worktrees, connect Model Context Protocol servers, search the web, and auto-load `AGENTS.md` project instructions.

### Bring Your Own API Key (BYOK)
- **Zero vendor lock-in** — paste any API key and base URL; Gcode automatically detects the provider and fetches all available models.
- **Full local control** — favourite models, per-model `reasoning_effort`, detailed local token/cost logs, and optional startup update notifications from GitHub Releases.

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
