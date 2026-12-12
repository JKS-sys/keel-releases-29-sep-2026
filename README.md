<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/keel-icon-dark.png">
    <img src="assets/keel-icon-light.png" width="128" height="128" alt="Keel app icon: a gold >_ prompt on a rounded square">
  </picture>
</p>
<p align="center">
  <img src="assets/keel-icon-light.png" width="48" height="48" alt="Keel icon, light"> &nbsp; <img src="assets/keel-icon-dark.png" width="48" height="48" alt="Keel icon, dark">
</p>

# Keel — AI Terminal

An AI terminal for macOS, Windows, Linux, ChromeOS and FreeBSD that shows at a glance which commands worked and which failed, with offline AI that is free for everyone.

> ⭐ **If Keel helps you, please give this repository a star** — [★ Star on GitHub](https://github.com/JKS-sys/keel-releases-29-sep-2026) — it is how other people find it, and it tells me what to build next.

**Website:** [ipconfig.co.network](https://ipconfig.co.network) · **App page:** [ipconfig.co.network/keel](https://ipconfig.co.network/keel) · **Releases:** [github.com/JKS-sys/keel-releases-29-sep-2026/releases](https://github.com/JKS-sys/keel-releases-29-sep-2026/releases)

**Latest: [Keel 0.4.13](https://github.com/JKS-sys/keel-releases-29-sep-2026/releases/tag/v0.4.13) — 12-dec-2026** · [release notes](https://ipconfig.co.network/updates/keel/release-notes-0.4.13.md)

## Install

**macOS, Linux, ChromeOS and FreeBSD — with [Pour](https://ipconfig.co.network/pour), in two commands:**

```sh
curl -fsSL https://ipconfig.co.network/pour/install | sh
pour install --cask keel
```

**Windows — with Pour:** download [pour-windows-x86_64.exe](https://ipconfig.co.network/pour/dl/pour-windows-x86_64.exe), then in PowerShell:

```powershell
.\pour-windows-x86_64.exe install --cask keel
```

Pour picks the right installer for your computer, checks its SHA-256 against `latest.json` and keeps Keel up to date with `pour upgrade`.

**Or download it yourself:**

- **macOS** — [Apple silicon](https://github.com/JKS-sys/keel-releases-29-sep-2026/releases/download/v0.4.13/Keel-0.4.13-macos-apple-silicon-12-dec-2026.dmg) · [Intel](https://github.com/JKS-sys/keel-releases-29-sep-2026/releases/download/v0.4.13/Keel-0.4.13-macos-intel-12-dec-2026.dmg): open the DMG and drag Keel to Applications — signed by Jagadeesh Kumar S and notarized by Apple.
- **Windows 10 and 11** — [x64](https://github.com/JKS-sys/keel-releases-29-sep-2026/releases/download/v0.4.13/Keel-0.4.13-windows-x64-12-dec-2026.exe) · [ARM64](https://github.com/JKS-sys/keel-releases-29-sep-2026/releases/download/v0.4.13/Keel-0.4.13-windows-arm64-12-dec-2026.exe). SmartScreen asks once — *More info → Run anyway*.
- **Linux** — [.deb x86_64](https://github.com/JKS-sys/keel-releases-29-sep-2026/releases/download/v0.4.13/Keel-0.4.13-linux-amd64-12-dec-2026.deb) · [.deb ARM64](https://github.com/JKS-sys/keel-releases-29-sep-2026/releases/download/v0.4.13/Keel-0.4.13-linux-arm64-12-dec-2026.deb) · [.rpm x86_64](https://github.com/JKS-sys/keel-releases-29-sep-2026/releases/download/v0.4.13/Keel-0.4.13-linux-x86_64-12-dec-2026.rpm) · [.rpm ARM64](https://github.com/JKS-sys/keel-releases-29-sep-2026/releases/download/v0.4.13/Keel-0.4.13-linux-aarch64-12-dec-2026.rpm) · [AppImage x86_64](https://github.com/JKS-sys/keel-releases-29-sep-2026/releases/download/v0.4.13/Keel-0.4.13-linux-x86_64-12-dec-2026.AppImage) (`chmod +x`, then run it).
- **ChromeOS** — turn on *Settings → About ChromeOS → Developers → Linux development environment*, then install the Linux .deb for your Chromebook (`sudo apt install ./Keel-…deb`), or use Pour in the Linux terminal.
- **FreeBSD 14** — [x86_64 tarball](https://github.com/JKS-sys/keel-releases-29-sep-2026/releases/download/v0.4.13/Keel-0.4.13-freebsd-x86_64-12-dec-2026.tar.gz): `sudo pkg install gtk3 webkit2-gtk_41 libsoup3`, unpack, run `./keel`.
- **Haiku** — not available: the web view library Keel is built on has no Haiku backend yet, so there is no honest way to ship it there.

**No Pour, one line (macOS and Linux):** `curl -fsSL https://ipconfig.co.network/updates/keel/install.sh | bash`

Keel updates itself: every launch checks `https://ipconfig.co.network/updates/keel/latest.json` (and the GitHub releases as a second source), and an update installs from the status bar.

## See it move

Each animation plays right here; click one for the full-quality video with sound.

### The start-up

<a href="assets/demos/startup.mp4"><img src="assets/demos/startup.webp" width="900" alt="Keel — The start-up (animation; click for the video with sound)"></a>

The tile draws itself, sparks fly, "Keel" rises, "An AI terminal" types itself and "By Jagadeesh Kumar S" fades in — then straight to your shell. Any key skips it. · [▶ video with sound](assets/demos/startup.mp4)

### Every command marked, every word coloured

<a href="assets/demos/marks.mp4"><img src="assets/demos/marks.webp" width="900" alt="Keel — Every command marked, every word coloured (animation; click for the video with sound)"></a>

A gold check for a command that worked, a red badge that says why for one that failed — in the gutter, on the scrollbar, on the tab and in the status bar. Numbers, paths, strings, versions and brackets each get their own colour, with no pink anywhere. · [▶ video with sound](assets/demos/marks.mp4)

### Ask for a command

<a href="assets/demos/ai-ask.mp4"><img src="assets/demos/ai-ask.webp" width="900" alt="Keel — Ask for a command (animation; click for the video with sound)"></a>

⌘I (or `# …` at the prompt): describe what you want in plain words and get one exact command back. Nothing runs until you choose Run. · [▶ video with sound](assets/demos/ai-ask.mp4)

### Fix a failed command

<a href="assets/demos/ai-fix.mp4"><img src="assets/demos/ai-fix.webp" width="900" alt="Keel — Fix a failed command (animation; click for the video with sound)"></a>

A command failed: Fix with AI reads the error and suggests the fix. Offline models on your own computer are free for everyone. · [▶ video with sound](assets/demos/ai-fix.mp4)

### Tabs, splits and arranging

<a href="assets/demos/splits.mp4"><img src="assets/demos/splits.webp" width="900" alt="Keel — Tabs, splits and arranging (animation; click for the video with sound)"></a>

Split right and down, then Arrange → Grid, Columns or Rows lays every pane out in one click. Each tab keeps its own colour. · [▶ video with sound](assets/demos/splits.mp4)

### Right-click menus

<a href="assets/demos/menus.mp4"><img src="assets/demos/menus.webp" width="900" alt="Keel — Right-click menus (animation; click for the video with sound)"></a>

Right-click anywhere for a menu that fits what is under the pointer: submenus for Look, Arrange and AI, checkmarks, keyboard shortcuts — and in a small window the menu becomes a drill-down list so nothing is cut off. · [▶ video with sound](assets/demos/menus.mp4)

### The menu-bar quick panel

<a href="assets/demos/quick-panel.mp4"><img src="assets/demos/quick-panel.webp" width="900" alt="Keel — The menu-bar quick panel (animation; click for the video with sound)"></a>

Click Keel’s icon in the menu bar: open windows, recent folders, twelve one-click actions and where Keel lives (Dock, menu bar, both or in the background). · [▶ video with sound](assets/demos/quick-panel.mp4)

### Settings

<a href="assets/demos/settings.mp4"><img src="assets/demos/settings.webp" width="900" alt="Keel — Settings (animation; click for the video with sound)"></a>

Ten pages on an icon rail: Look, Sound & Motion (with every sound and its animation), Terminal, Notifications, Menus & Dock, Account, AI, Keel Pro, Privacy and Updates. · [▶ video with sound](assets/demos/settings.mp4)

### Sign in with an email code

<a href="assets/demos/account.mp4"><img src="assets/demos/account.webp" width="900" alt="Keel — Sign in with an email code (animation; click for the video with sound)"></a>

One account for every ipconfig app: type your email, then the 6-digit code — Keel signs in by itself. Your computers, seats and subscriptions, all in one place. · [▶ video with sound](assets/demos/account.mp4)

### The Owner Panel

<a href="assets/demos/owner.mp4"><img src="assets/demos/owner.webp" width="900" alt="Keel — The Owner Panel (animation; click for the video with sound)"></a>

Always connected to the dashboard: installs, people, codes, subscriptions and crash reports with search, bulk actions and twelve layouts — list, cards, compact, tiles, board, timeline, magazine, masonry, gallery, strip, stack and grouped. · [▶ video with sound](assets/demos/owner.mp4)

### Small windows stay tidy

<a href="assets/demos/small-window.mp4"><img src="assets/demos/small-window.webp" width="900" alt="Keel — Small windows stay tidy (animation; click for the video with sound)"></a>

Shrink the window and nothing overlaps or scrolls sideways: the toolbar wraps, Settings folds its rail into icons, and the terminal reflows. · [▶ video with sound](assets/demos/small-window.mp4)

## Screenshots

<img src="assets/screenshots/shot-terminal.webp" width="900" alt="Keel — The terminal: gold checks for commands that worked, a red badge for the one that failed, and every kind of output in its own colour — branches, paths, versions, times, ok and failed.">

*The terminal: gold checks for commands that worked, a red badge for the one that failed, and every kind of output in its own colour — branches, paths, versions, times, ok and failed.*

<img src="assets/screenshots/shot-ai-ask.webp" width="900" alt="Keel — Ask for a command: the AI card waits at the bottom right while the terminal stays usable.">

*Ask for a command: the AI card waits at the bottom right while the terminal stays usable.*

<img src="assets/screenshots/shot-ai-fix.webp" width="900" alt="Keel — A command failed: Fix with AI suggests the corrected command with Insert, Run and Copy.">

*A command failed: Fix with AI suggests the corrected command with Insert, Run and Copy.*

<img src="assets/screenshots/shot-splits.webp" width="900" alt="Keel — Four panes arranged in a grid, each its own shell, the active one outlined in gold.">

*Four panes arranged in a grid, each its own shell, the active one outlined in gold.*

<img src="assets/screenshots/shot-menu.webp" width="900" alt="Keel — The right-click menu with its Arrange submenu open: Grid, Columns, Rows and Main + side.">

*The right-click menu with its Arrange submenu open: Grid, Columns, Rows and Main + side.*

<img src="assets/screenshots/shot-quick.webp" width="900" alt="Keel — The menu-bar quick panel: windows, recent folders, twelve actions and where Keel lives.">

*The menu-bar quick panel: windows, recent folders, twelve actions and where Keel lives.*

<img src="assets/screenshots/shot-settings-look.webp" width="900" alt="Keel — Settings → Look: themes, transparency, text size and the colours of your output.">

*Settings → Look: themes, transparency, text size and the colours of your output.*

<img src="assets/screenshots/shot-settings-sound.webp" width="900" alt="Keel — Settings → Sound & Motion: Off, Subtle or Lively, thirteen sound sets, and every sound with the animation it plays.">

*Settings → Sound & Motion: Off, Subtle or Lively, thirteen sound sets, and every sound with the animation it plays.*

<img src="assets/screenshots/shot-settings-menus.webp" width="900" alt="Keel — Settings → Menus & Dock: where Keel lives (Dock, menu bar, both or background), right-click menus in Finder, Explorer and Linux file managers.">

*Settings → Menus & Dock: where Keel lives (Dock, menu bar, both or background), right-click menus in Finder, Explorer and Linux file managers.*

<img src="assets/screenshots/shot-account.webp" width="900" alt="Keel — Settings → Account: signed in, Keel Pro, the seats in use, your computers and subscriptions.">

*Settings → Account: signed in, Keel Pro, the seats in use, your computers and subscriptions.*

<img src="assets/screenshots/shot-owner.webp" width="900" alt="Keel — The Owner Panel overview: installs, active computers, Pro, revenue, codes and crash reports, connected to the dashboard.">

*The Owner Panel overview: installs, active computers, Pro, revenue, codes and crash reports, connected to the dashboard.*

<img src="assets/screenshots/shot-owner-cards.webp" width="900" alt="Keel — The Owner Panel’s install list in the cards layout, one of eight.">

*The Owner Panel’s install list in the cards layout, one of eight.*

<img src="assets/screenshots/shot-light.webp" width="900" alt="Keel — The light theme: the same colours, tuned for a bright screen.">

*The light theme: the same colours, tuned for a bright screen.*

<img src="assets/screenshots/shot-small.webp" width="900" alt="Keel — A small window (560 × 380): nothing overlaps and nothing scrolls sideways.">

*A small window (560 × 380): nothing overlaps and nothing scrolls sideways.*

<img src="assets/screenshots/mac-split.webp" width="900" alt="Keel — Keel on the Mac: two panes side by side, each its own shell, the active one marked in gold.">

*Keel on the Mac: two panes side by side, each its own shell, the active one marked in gold.*

<img src="assets/screenshots/mac-light.webp" width="900" alt="Keel — The light theme on the Mac, two tabs, every tab in its own colour.">

*The light theme on the Mac, two tabs, every tab in its own colour.*

<img src="assets/screenshots/mac-dark.webp" width="900" alt="Keel — The dark theme on the Mac: warm black, gold and warm white, straight from the app icon.">

*The dark theme on the Mac: warm black, gold and warm white, straight from the app icon.*

## What's new in 0.4.13

- **Paste and Run** in the terminal's right-click menu, the Edit menu and the command palette (⌥⌘V, Ctrl+Alt+V elsewhere): the clipboard is pasted and Enter pressed. Several lines or a sudo command are shown first, with Run, Run as one line, Paste only and Cancel.
- **Updates now come from Drime** (the owner's storage, Updates/keel/) instead of Cloudflare R2, at the same addresses — https://ipconfig.co.network/updates/keel/… and the Microsoft Store's store/… copies. Resumed downloads still work. `bash update.sh` uploads there through the accounts API and prunes old versions there.
- **Accounts API**: the daily check-in now sends the Mac's serial number, model and chip, so the dashboard counts each computer once (it keeps only the serial's last four). An update that fails to install is reported as an error to the owner panel (not when Keel came from a package manager).
- The private-repo update route uses the new GitHub token.
- **macOS no longer asks for Keel's permissions after an update.** Every release is now checked against the last one's code signature before anything is published, and the release stops if it changed. The release never falls back to an ad-hoc signature (it used to, when signing failed), never makes a second signing certificate once a release exists (a certificate that was merely not yet trusted looked missing), and always picks the same Developer ID. One change is allowed, once: from the self-signed certificate to the Apple Developer ID — macOS asks one last time after that update, and the notes say so.
- **Log Summary** (the new **Log** chip in the status bar, the right-click menu of any command, or the command palette): a donut of the levels, a minimap of where in the log the errors and warnings are, the lines themselves in many colours with a filter for each level and a search box, repeated messages grouped with their count, and Copy Summary (Markdown), Fix with AI and Explain These. A click on a line or on the minimap goes to that line in the terminal.
- **The log box is live**: while a command runs its chips count error, warning, note, success and debug lines — now also in output a program coloured itself (cargo, npm), which was not counted before — with a soft sound at the first error. A line counts once, by the worst thing it says, and "0 errors" is good news; the chips and the summary always show the same numbers.
- **Session Report** (command palette, Tools and Output menus): what worked and what failed in this tab — success rate, time spent running, commands in a row that worked, and the most-failed, slowest and most-run commands; click one to type it again. A small cheer at 10, 25, 50 and 100 in a row.
- **Owner Panel: a world map and more analysis.** Every country shaded by how many computers run Keel (blue → cyan → amber → gold), dots on the busiest, hover for the numbers, click to keep one; top countries and continents with their share; and chips for this week against last week (new and active computers, Pro activations, crashes), how many computers have Pro, how many came back this week, and crash reports per active computer.
- **13 new sounds, each with its own self-drawing animation** (88 in all): the log summary, going to a log line, filtering, the first error of a running command, a log full of errors, a copied summary, the session report, the world map, a country, a growing week, a falling week, the ranking, and a streak.
- **More colour, no pink**: a test runner's PASS and FAIL, a `Label:` at the start of a line, the `:line:column` after a file name, signals (SIGKILL…) and dates in words ("12 Nov 2026") are coloured in every tab and window; the log summary colours numbers, paths, strings, links, flags, versions and brackets by depth.
- **Small windows: nothing overlaps.** In a narrow window the status bar's log chips sat on top of "Fix with AI" and the items on the right were pushed out of sight. Now the result line shortens first and the least important items step aside one by one; tested down to 380 × 300 for the terminal window, the log summary, the session report and the Owner Panel.
- **Faster colouring, a lighter start.** Plain output is coloured up to 2.6 times as fast (wordy output: 3.9 → 10 MB a second; dense logs about a fifth faster) with exactly the same result — a test compares the two on every source file. The window loads 17 KB less script at start: the pictures, the log summary and the world map load only when first needed, and the font and the GPU renderer are fetched alongside the main script instead of after it. Start-up time itself measured the same as before, within the noise of the test.
- FEATURES.md: every feature sorted into Free and Keel Pro, ready for the Keel page on ipconfig.co.network — kept up to date with each change.

## Features

- **See at a glance what worked.** A gold check beside every command that succeeded and a failure badge whose colour and mark say why — a cross for an error, ? for “command not found”, a barred circle for “not allowed”, a square for Ctrl-C — with the exit code and time, in the gutter, on the scrollbar, on the tab and in the status bar.
- **Log box and Log Summary.** While a command runs, chips in the status bar count its error, warning, note, success and debug lines live — also in output the program coloured itself. When it ends, **Log** opens the summary: a donut of the levels, a minimap of where in the log the problems are (click to go there), the lines themselves in many colours with a filter and a search box, messages said more than once grouped with their count, and Copy Summary (Markdown), Fix with AI and Explain These.
- **Session Report.** What worked and what failed in this tab: success rate, time spent running, commands in a row that worked, and the most-failed, slowest and most-run commands — click one to type it again.
- **Offline AI, free for everyone.** Install a model in Settings → AI (a catalogue of 20, from 400 MB up, marked by what fits this computer's memory), or use any GGUF file, folder, Hugging Face link, or an AI app already running here — Ollama, LM Studio, Jan, GPT4All, llama.cpp, LocalAI, vLLM, text-generation-webui, llamafile. Nothing leaves your computer.
- **Ask, Explain, Fix, autocomplete.** Type `# what you want` at the prompt or press ⌘I for one exact command; ⇧⌘E explains; ⇧⌘F fixes a failed command; grey suggestions as you type come from your history, exact completions, then the AI.
- **GitHub Copilot and AI services by URL** (Keel Pro) — OpenAI, Gemini, Groq, Mistral, DeepSeek, OpenRouter or any OpenAI-compatible server.
- **One account for every ipconfig app** — sign in with an emailed 6-digit code (it signs in by itself at the sixth digit) or a password; Pro follows your account to up to two computers, with “Use this computer instead” when every seat is taken, your subscriptions and devices in Settings → Account, and 14 days offline.
- **Lives where you want** — in the Dock, in the menu bar, both, or in the background (Settings → Menus & Dock). While Keel is in the Dock, closing the last window or tab quits it completely.
- **Menu-bar icon** — left click opens a quick panel (windows, recent folders, twelve one-click actions, where Keel lives); right click opens the full menu. The icon itself is animated: it leaps on a left click, breathes on a right click, sweeps when a command finishes in the background and shakes when one fails — each with a soft sound — and a corner badge shows that something is running (a ring) or failed (a dot).
- **Dock menu** — right-click Keel in the Dock: New Window, New Tab, a tab in a folder, run a script, Split Right / Down, Ask AI, Fix, Speed Test, Quick Panel, Gather or Merge windows, Compact / Large Window, Recent Folders, Keel Lives In, AI, Tools, Appearance, Sounds & Animations and More.
- **Right-click in Finder, Explorer and Linux file managers** — twenty actions on files and folders: New Keel Tab / Window Here, Split Here, Run in Keel, Edit in Keel, Git Status, Git History, Git Pull, Run Tests Here, Folder Tree, Count Lines of Code, Serve This Folder on the Web, What Takes Space, List Files, File Info, SHA-256 Checksum, Make Executable, Compress, Ask AI About It, Copy Path (macOS Services, a Windows “Keel” submenu, Nautilus, Caja, Nemo and Dolphin).
- **Desktop notifications** — when a long command finishes or fails while you are elsewhere, when an update is ready, when Pro changes; clicking one brings back the very window it came from.
- **Right-click menus everywhere** — terminal, tabs, marks, links, folders — with submenus, checkmarks and shortcuts; in a small window they turn into a list you drill into.
- **Tabs, splits and windows** — drag a tab out for its own window or onto a terminal to join it as a split; Arrange Panes as a grid, columns, rows or main + side; merge all windows; resize by dragging. Small windows never overlap or scroll sideways.
- **Colour everywhere, no pink** — plain output is coloured for you (numbers, paths, strings, links, errors, versions, dates, sizes, durations, TODOs, ✓ and ✗, `code`, **bold**, table borders, a test runner's PASS and FAIL, `Label:` at the start of a line, the `:line:column` after a file, signals like SIGKILL, dates in words), brackets by depth so pairs match, every tab in its own colour, nine tab hues. Light and dark themes follow your system.
- **Animations and sounds** — 88 sounds in 13 sound sets, every one with its own self-drawing vector animation (85 scenes) — a finished command sounds like what it was: tests, a build, git, a download, an upload, ssh or a long wait; Motion Off, Subtle or Lively, with tiny interface sounds in Lively only.
- **Start-up** — the tile draws itself, sparks fly, "Keel" rises, "An AI terminal" types itself, "By Jagadeesh Kumar S" fades in, with a synthesised chord; any key skips it.
- **Built-in `speed`** — download and upload speed and latency from ipconfig.co.network, in every shell.
- **Owner Panel** (on the owner's computer only), always connected to the ipconfig dashboard: installs, people, devices, activation codes, subscriptions and crash reports — search, bulk actions, export, and twelve layouts — with a **world map** shaded by where Keel is used, top countries and continents with their share, and analysis chips: this week against last week, how many computers have Pro, how many came back, crashes per active computer.
- **Markets** (on the owner's computer): signals with a trade plan, out-of-sample success rates and confidence grades — honest numbers, never a promise.
- **Crash reports** — written to `~/.keel/crashes`; sent only with a yes, and never with a command, output or file name of yours.
- **Every system** — macOS (Apple silicon and Intel), Windows 10/11 (x64 and ARM64), Linux (x86_64 and ARM64: .deb, .rpm, AppImage), ChromeOS (through its Linux environment) and FreeBSD 14.
- **Keel Pro** — ₹20 a month or ₹220 a year, or an activation code. The terminal, the marks and the offline AI are free for good.
- **Updates itself**, checking every download twice (SHA-256 and an Ed25519 signature) before installing it.

---

> ⭐ **If Keel helps you, please give this repository a star** — [★ Star on GitHub](https://github.com/JKS-sys/keel-releases-29-sep-2026) — it is how other people find it, and it tells me what to build next.

Made by Jagadeesh Kumar S, creator · [NewsCraft Studio on YouTube](https://www.youtube.com/@JKS-sys) · [ipconfig.co.network](https://ipconfig.co.network) · Licence: see [LICENSE](LICENSE)