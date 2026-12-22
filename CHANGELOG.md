# Changelog

Public release history for the Cordy family of products. Each product has its
own section, newest version first.

[README.md](README.md) lists the downloads of each product's most recent
release. Versions listed here without a download are part of the product's
history, published for reference.

Dates are the release dates recorded by each product. 中文版本见
[CHANGELOG.zh-CN.md](CHANGELOG.zh-CN.md)。

## Cordy Desktop

### 0.6.11 — 2026-12-22

- This release is for Windows (x64) and for macOS on Apple Silicon (arm64). On Linux, keep using 0.5.3.
- On macOS nothing changes from 0.6.10. On Windows it is the first package since 0.6.8, and the next three changes are new there.
- Workspaces and notes from 0.5.3 and 0.5.4 open again: versions 0.6.4 to 0.6.8 stopped on "Workspace data needs recovery". They are converted on the first launch, and the original files are kept next to the new ones. If you are on that screen now, choose Restore backup after updating.
- A workspace's notes can be exported to a zip larger than 4 GB in total or with more than 65,535 files. A single attached file of 4 GB or more is still refused.
- Pressing Escape inside a submenu closes the whole menu. The left arrow key still goes back one level.
- The Windows installer is still not code-signed, so Windows SmartScreen shows a warning on first run.
- The macOS app is signed ad-hoc, without an Apple certificate, and is not notarized. macOS blocks the first launch of each new version until you allow it in System Settings; see the macOS install guide.
- The macOS signature changes with every version, so after updating macOS may ask for permission to use the saved-password key in your keychain. If you refuse, saved browser passwords cannot be opened, but they are not deleted.

### 0.6.10 — 2026-12-22

- This release is for macOS on Apple Silicon (arm64) only. On Windows, keep using 0.6.8; on Linux, keep using 0.5.3.
- Closing a terminal tab or pane on macOS now warns when a command is still running in it, including a background job, and names the command. An idle shell still closes without a prompt.
- The macOS app now has Cordy's icon instead of Electron's default icon.
- The app is signed ad-hoc, without an Apple certificate, and is not notarized. macOS blocks the first launch of each new version until you allow it in System Settings; see the macOS install guide.
- The signature changes with every version, so after updating macOS may ask for permission to use the saved-password key in your keychain. If you refuse, saved browser passwords cannot be opened, but they are not deleted.

### 0.6.9 — 2026-12-22

- This release is for macOS on Apple Silicon (arm64) only. On Windows, keep using 0.6.8; on Linux, keep using 0.5.3.
- It is the first macOS package since 0.5.3, so it also brings the changes listed under 0.5.4 to 0.6.8 to the Mac.
- Workspaces and notes from 0.5.3 and 0.5.4 are converted on the first launch, and the original files are kept next to the new ones.
- A workspace's notes can be exported to a zip larger than 4 GB in total or with more than 65,535 files. A single attached file of 4 GB or more is still refused.
- Pressing Escape inside a submenu closes the whole menu. The left arrow key still goes back one level.
- The app is signed ad-hoc, without an Apple certificate, and is not notarized. macOS blocks the first launch until you allow it in System Settings; see the macOS install guide.
- The signature differs from 0.5.3, so macOS may ask for permission to use the saved-password key in your keychain. If you refuse, saved browser passwords cannot be opened, but they are not deleted.
- Closing a terminal tab on macOS does not warn that a command is still running.

### 0.6.8 — 2026-12-09

- This release is for Windows (x64) only. There are no macOS or Linux packages for 0.6.8; on those platforms, keep using 0.5.3.
- Pop-out workspace fixes: live terminal output, resync, and exit events now route directly to the window hosting each workspace so popped-out terminals keep streaming continuously without leaking bytes across windows; pop-out windows wait for layout hydration before mounting the workspace surface and release parked runtimes after unmount so docking back preserves all running tabs, split panes, and sessions intact.
- Multi-window and durability hardening: host-targeted embedded browser requests, scoped pop-out layout hydration, unsaved-work checks and flushes across all pop-out windows on app restart/close/archive, cross-window focus routing (including dock-back while primary is suspended to tray), quit-time pop-out geometry persistence, and cross-window appearance/shortcut/bookmark sync.
- Terminal, notes, runtime, and security hardening: in-band RIS terminal snapshot reset, replay-backlog guard while hidden, runtime-crash auto-recovery during bootstrap, `NotePane` flush cache sync so reopening notes never reverts saved edits, timed-out runtime shutdown recovery, ConPTY exit output draining, monotonic lag ledger, terminal dimension bounds, Windows `.cmd`/`.bat` `call` wrapping for spaced paths with quoted arguments, pre-`dom-ready` `<webview>` security guards, dangling-symlink containment, UNC copy/move fixes, and Git/search/agent edge-case fixes.
- The Windows installer is still not code-signed, so Windows SmartScreen shows an "unrecognised app" warning on first run.

### 0.6.7 — 2026-12-09

- This release is for Windows (x64) only. There are no macOS or Linux packages for 0.6.7; on those platforms, keep using 0.5.3.
- Pop-out workspace windows: pop any workspace out into its own standalone window from the workspace surface header or sidebar row (hover action and right-click menu), with an always-on-top pin toggle, a dock-back control, a compact placeholder in the main canvas keeping terminals/agents/notes under one live owner, click-to-focus from the sidebar, clean dock-back on window close without interrupting running sessions, and cross-restart persistence of window bounds and always-on-top preferences.
- App-wide running status has moved from the top-bar summary chip to native OS taskbar overlay count badges on Windows (rendered at native DPI with compact framing) and Dock count badges on macOS.
- Fixes: embedded browser panes defer cold webview mounting while hidden and recover from blank surfaces on reveal or reload; plain `Ctrl+C` selection copy in terminal panes now routes through the retrying `writeClipboard` path.
- The Windows installer is still not code-signed, so Windows SmartScreen shows an "unrecognised app" warning on first run.

### 0.6.6 — 2026-12-09

- This release is for Windows (x64) only. There are no macOS or Linux packages for 0.6.6; on those platforms, keep using 0.5.3.
- Running status indicators are now clearly distinguished across all three levels: Workspace rows display only their own current running status icon, Project headers show a compact outlined total of all running workspaces in that project, and the top bar summarizes active projects and total running sessions across all projects with a per-project breakdown on hover.
- Reliability hardening across the local runtime, app lifecycle, Git, browser vault, and terminal sessions: safer process-tree cleanup and atomic terminal exit output flushing; more resilient agent supervision without idle-timer starvation or quiet-session resync storms; hardened quit, relaunch, close-to-tray suspend, and transient storage-recovery handling; exclusive idle locking for clearing stale Git `index.lock` files and ordered Git event flushing after window restore; deduplicated browser site permission prompts and in-page origin verification before filling saved passwords; and preserved cold-start terminal scrollback, background-tab resource cleanup, pinned split-pane exit protection, and reliable live agent state synchronization.
- The Windows installer is still not code-signed, so Windows SmartScreen shows an "unrecognised app" warning on first run.

### 0.6.5 — 2026-12-08

- This release is for Windows (x64) only. There are no macOS or Linux packages for 0.6.5; on those platforms, keep using 0.5.3.
- Every built-in CLI agent preset now displays its own brand icon across the preset bar, tabs, and settings, and Terminal preset settings include per-preset reset buttons plus a one-click Reset Defaults action.
- The performance monitor now separates Cordy itself from running Agents & shells across the top-bar chip (defaulting to Cordy Mem · Agent Mem · CPU), compact popover, and detailed dialog, with clearer GPU system-memory labeling.
- Manually stopping or exiting an agent launched from a preset tab no longer clears the terminal; normal-buffer history stays in scrollback while exiting alternate screen and resetting TUI input modes before returning to a fresh shell.
- Fixes: hidden terminal panes no longer refit against collapsed layouts on cold start, eliminating residual history, character overlap, and tiny-console warnings on startup; terminal clipboard writes (OSC 52 and Ctrl+Shift+C) now retry briefly on transient Windows clipboard lock contention so copying text in TUI agents such as Antigravity (`agy`) reliably replaces prior clipboard contents.
- The Windows installer is still not code-signed, so Windows SmartScreen shows an "unrecognised app" warning on first run.

### 0.6.4 — 2026-12-07

- This release is for Windows (x64) only. There are no macOS or Linux packages for 0.6.4; on those platforms, keep using 0.5.3.
- 20 built-in CLI agent presets out of the box, including Amp, Antigravity (`agy`), Aider, Cline, Continue, Goose, Kilo Code, OpenCode, Qwen Code, Auggie, Droid, and Vibe alongside Claude Code, Codex, Cursor, Gemini, and Copilot.
- Pin projects to the top of the sidebar and reorder them by dragging, via the right-click menu, or with keyboard shortcuts; working-tab counts now appear on the top bar, project headers, Workspace rows, and the Workspaces overview, and clicking the top-bar chip jumps straight to a working session.
- The performance monitor now includes a per-agent Trace view tracking terminal throughput, frame rates, backlog pressure, resyncs, and mode-guard activity.
- Links in notes, Markdown previews, and terminals now open in the built-in browser by default (Shift+click still uses your system browser). Cold startup, the local runtime, project search (virtualized for large result sets), and note validation are substantially faster.
- Fixes: choosing Keep Running in the quit confirmation keeps Cordy running in the tray instead of closing the app; note TODO blocks can now be dragged and reordered; long-running TUI agents (such as Amp) no longer freeze the UI or stall on background startup animations before accepting input; terminal mouse and focus escape sequences no longer leak into shell prompts; hardened quit, layout save, and workspace path boundaries.
- Automatic one-way upgrade for legacy v2 / pre-0.5.4 profiles has been retired.
- The Windows installer is still not code-signed, so Windows SmartScreen shows an "unrecognised app" warning on first run.

### 0.6.3 — 2026-11-30

- This release is for Windows (x64) only. There are no macOS or Linux packages for 0.6.3; on those platforms, keep using 0.5.3.
- Deleting a project or a Workspace from the sidebar now archives it, after a confirmation, with Undo. Archive, at the bottom of the sidebar, restores a project or a Workspace with its notes, attachments, tabs and layout, and is the only place to delete one permanently. Files on disk are never touched.
- After an update, the first launch shows what changed since the version you last saw. The full changelog is in About, the command palette and the tray menu.
- The hover buttons of a split pane show tooltips, and an unnamed pane no longer draws its status icon over its terminal's first line.
- Fixes: the taskbar badge and tray dot now stop as soon as an agent finishes, instead of about two seconds later; upgrading into the same folder no longer unpins Cordy from the taskbar and the Start menu (from this version's installer on); links a terminal program prints as hyperlinks open on a click without a "potentially dangerous" prompt; clicking a Workspace's name in the collapsed sidebar opens it.
- The Windows installer is still not code-signed, so Windows SmartScreen shows an "unrecognised app" warning on first run.

### 0.6.2 — 2026-11-29

- This release is for Windows (x64) only. There are no macOS or Linux packages for 0.6.2; on those platforms, keep using 0.5.3.
- Session status reaches the taskbar and the tray: the taskbar button shows the status of the terminal tab in front (a turning badge while it works, a progress bar when a program reports progress), and the tray menu opens with a "Waiting for you" section. Tabs, panes, the sidebar and the Workspaces overview share one status icon, and live states keep moving even with Windows animation effects off.
- Pin workspaces to the top of the sidebar and put them in your own order by dragging, with Alt+Shift+Up/Down, or from the right-click menu; Ctrl+1…9 follow that order.
- Markdown files in a repository open as a preview, with Source and Split views, a rich-text Edit view that asks first when saving would rewrite lines, and export to HTML, PDF, rich text or a note.
- The panes of a split tab can be named; images in notes can be viewed, zoomed, copied and saved; the Files tree creates and renames entries in place.
- Git: the Changes panel shows the running operation with Cancel, offers Clear stale lock for a left-over `index.lock`, names the cause of a failure, and moves discarded untracked files to the Recycle Bin. Closing a workspace, quitting and restarting ask before losing work.
- Fixes: typing after a click on a note's task checkbox; Discard dropping staged changes; Stage all on thousands of files; projects opened at a folder inside a repository; diffs under some Git settings; hunk actions on Windows line endings; the Changes panel not updating while an agent writes; a terminal that missed output.
- The Windows installer is still not code-signed, so Windows SmartScreen shows an "unrecognised app" warning on first run.

### 0.6.1 — 2026-10-27

- This release is for Windows (x64) only. There are no macOS or Linux packages for 0.6.1; on those platforms, keep using 0.5.3.
- The interface is available in nine languages: English, Simplified and Traditional Chinese, Japanese, Korean, French, German, Spanish and Brazilian Portuguese. Cordy follows the system language by default; choose another under Settings > General > Language.
- In notes, list items can hold images, files, code blocks and most other blocks, as in Notion; images and videos can be resized by dragging either side; "Copy image" and "Copy file" put a media block on the clipboard.
- The command palette shows when there are more results: the next row peeks out at the bottom, the edges fade, and the arrow keys scroll one row early.
- Runtime status moved from the pill in the bottom-right corner into the performance chip at the top left; its panel has a Runtime section with Restart runtime.
- Fixes: buttons at the top left of the window no longer act as part of the title bar; files that differ only in line endings no longer show as changed in the Changes tab count and the Files tree once the Changes panel has checked them; typing `3. ` starts a numbered list at 3; dragging a media block shows a preview and works from its handle again; an empty note no longer shows its hint inside a new list item.
- The Windows installer is still not code-signed, so Windows SmartScreen shows an "unrecognised app" warning on first run.

### 0.6.0 — 2026-10-22

- This release is for Windows (x64) only. There are no macOS or Linux packages for 0.6.0; on those platforms, keep using 0.5.3.
- Notes draw Mermaid diagrams: a code block in the Mermaid language shows its diagram, and each diagram block switches between Code, Preview and Split.
- Terminal programs that report their status through the Program Status Protocol (OSC 7501), such as Claude Code 2.1.295 or later, show on their tab whether they are working, need your approval, have a question, finished or failed, in any terminal tab. Their notifications follow that status and carry the workspace name.
- Cordy no longer adds hook settings to Claude Code. Older Claude Code versions still run: started from the Claude Code agent preset, they get the status Cordy reads from the screen, as other agents do; started by hand in a plain tab, they show no status.
- Cordy now runs on Electron 45 (Chromium 156). Saved browser passwords keep working without conversion.
- Fixes: pasting over a selection that starts in an empty paragraph now inserts the pasted content instead of only removing the selection.
- The Windows installer is still not code-signed, so Windows SmartScreen shows an "unrecognised app" warning on first run.

### 0.5.5 — 2026-10-15

- This release is for Windows (x64) only. There are no macOS or Linux packages for 0.5.5; on those platforms, keep using 0.5.3.
- Notes are now a block editor: type `/` to insert headings, lists and task lists, callouts, code blocks, toggles, tables, columns, tabs, equations, a table of contents, and image, video, audio and file attachments; drag any block by its handle; paste Markdown and it becomes blocks. Existing notes are converted on first launch, and each original is kept as a backup. Going back to 0.5.4 after the conversion is not supported.
- A note can be exported as a `.zip` in Notion's Markdown layout, and a Notion export or a Markdown file can be imported into a note. Each note has its own font, small text, full width and table-of-contents options, and a floating outline of its headings.
- Panes in a tab can be arranged from a grip: preset layouts, docking along an edge, moving and swapping.
- The Changes panel shows image diffs, gives merge conflicts their own group with "Mark resolved", and adds Stage all / Unstage all / Discard all actions; diffs wrap long lines by default, and a half-written commit message survives switching panels.
- The file tree follows the active editor, can be filtered by name, shows symlinks, dims git-ignored entries and joins single-child folder chains into one row. It and the Changes panel keep up while coding agents write many files.
- Fixes: no blank rows after dragging a terminal tab into a split; Open in → Terminal works on Windows; a new commit always appears in the Graph; saving a file no longer fails now and then while Git counts changed lines; a fault in one note or pane no longer blanks the whole window; switches read correctly in dark themes.
- The Windows installer is still not code-signed, so Windows SmartScreen shows an "unrecognised app" warning on first run.

### 0.5.4 — 2026-09-27

- This release is for Windows (x64) only. There are no macOS or Linux packages for 0.5.4; on those platforms, keep using 0.5.3.
- Cordy no longer creates or manages git worktrees: every workspace works in its project's own checkout. For a separate checkout, run `git worktree add` yourself and add that folder as its own project. Worktree workspaces from an earlier version are converted on first launch: they switch to the project's own checkout, the worktree folder on disk is left untouched, and the previous data file is kept as a backup next to the new one.
- Images, SVG, video and audio files open in a preview tab instead of the text editor.
- The Changes panel gets a keyboard-driven branch picker and Publish Branch for a branch with no upstream, and asks before a Pull or a checkout that would affect unsaved drafts or running agents.
- Git Fetch, Pull and Push now say what happened, including why they failed. Stage, unstage and discard now touch only the file you clicked; a file name containing characters such as `[` could previously affect other files too.
- The file tree supports multi-select, drag to move, cut / copy / paste, pasting files copied in File Explorer, and moves deleted files to the Recycle Bin. It now shows everything except `.git`, and says so when a very large folder is only partly listed.
- Terminal tabs can be dragged to reorder them, merged into another tab's split, or split back out; there are next / previous tab commands; text copied by terminal programs such as Claude Code or Codex reaches the system clipboard; and restarting an exited shell keeps what it printed.
- The performance monitor opens from the command palette, and the diagnostics export now lists recent process crashes.
- Privacy and security: a crashed browser tab's page title no longer ends up in diagnostics exports; coding agents only start inside a project folder; page scripts can no longer copy arbitrary files into a workspace; and repository files can no longer replace the app window.
- Many fixes to editing, notes, shortcuts and workspace switching. Electron is updated to 42.11.8.
- Cordy Desktop is proprietary software from 0.5.4 on. Versions 0.5.3 and earlier remain under the MIT license.
- The Windows installer is still not code-signed, so Windows SmartScreen shows an "unrecognised app" warning on first run.

### 0.5.3 — 2026-09-17

- Added native macOS (Apple Silicon) and Linux (x86_64 and arm64) packages, in the same install channels Windows already has: `.dmg`/`.zip` on macOS and `.AppImage`/`.deb` on Linux, installable side by side with independent data.
- macOS terminals and coding-agent launches now start reliably when Cordy is opened from Finder.
- Restarting the background runtime now leaves terminals usable and shows accurate agent status, instead of leaving stale "running" agents behind.
- A terminal-creation timeout no longer leaves a hidden shell process running in the background.
- Cmd+Q now quits Cordy properly on macOS even while a coding agent's terminal UI has focus.
- The Windows installer is still not code-signed, so Windows SmartScreen shows an "unrecognised app" warning on first run.
- The macOS build uses a local development signing identity and is not notarized.
- Linux sandboxed startup and AppImage mounting on an ordinary desktop have not been fully verified.

### 0.5.2 — 2026-09-15

- A new keyboard shortcut, Ctrl+Alt+T, opens a new terminal tab, pairing with the existing Ctrl+Alt+W that closes one.
- When a terminal's shell exits normally (typing `exit`, or Ctrl+D / Ctrl+C), its tab now closes automatically, matching Windows Terminal and VS Code.
- If a shell crashes or is closed unexpectedly, its tab now stays open with the exit status shown and Restart / Close options, instead of going stale silently.
- Pinned terminal tabs are never closed automatically, and quitting Cordy with "Stop all sessions" no longer risks closing tabs on the way out.

### 0.5.1 — 2026-09-14

- The performance indicator and its overview now show memory, GPU, CPU and process count as independent, toggleable readings instead of one combined figure you had to do arithmetic on.
- The process overview is now a single table of the heaviest processes, each colour-matched to its line on the memory chart, with a total row and a separate row for the runtime, shells and agents.

### 0.5.0 — 2026-09-14

- Keyboard shortcuts (switch, jump, close and duplicate workspace, TUI zoom, and more) now work immediately when Cordy opens, instead of only after clicking into a terminal or switching workspaces once.
- The file editor now soft-wraps long lines to fit the pane width, for every file type.
- The General settings page now uses the same layout and styling as the other settings pages.
- A diff tab opened from Git History now shows its file's own icon instead of a generic one.
- The performance indicator now shows GPU process memory separately from the rest of the app's memory.
- The Windows installer is still not code-signed, so Windows SmartScreen shows an "unrecognised app" warning on first run (choose "More info → Run anyway").
- The detailed performance monitor's Workload view remains Windows-only; macOS and Linux show the app memory total alone.

### 0.4.0 — 2026-09-12

- The terminal now supports the keyboard protocols that CLIs like Claude Code and Codex rely on, so Shift+Enter (and Ctrl+J in Codex) insert a newline instead of submitting the message.
- A TUI that requests mouse input now receives clicks, drags and hover directly; select text yourself with Shift+drag (Option also forces a selection on macOS).
- The compact performance overview is back: clicking the CPU/memory indicator opens live charts, the six heaviest processes, and a workload total, with a link through to the full monitor.
- The toolbar's editor button now opens your default editor in a single click, with a separate menu to switch editors.
- Fixed a terminal tab opened right after startup occasionally missing the very first output of its session.
- Fixed the quit confirmation window, shown when Cordy is closed to the tray, not filling its own window.
- Importing passwords from CSV now opens the file picker in your configured downloads folder.
- The Windows installer remains uncertified, still triggering the SmartScreen warning on first run, and the performance monitor's Workload view remains Windows-only.

### 0.3.0 — 2026-09-04

- Cordy ships its first installer: a Windows installer attached to this release. (macOS and Linux packages build from the same pipeline but have seen far less real-world use.)
- Importing a repository and creating a workspace are now single-keystroke actions.
- Terminal presets can now be split-launched: right-click a preset to open its agent beside your current tab instead of replacing it.
- A full performance monitor now shows exactly which half of Cordy — the app itself, or the coding-agent workload — is using memory, down to the process.
- Settings can now list and select from the shells actually installed on your machine (PowerShell 7, Command Prompt, Git Bash, each WSL distribution, or a custom command).
- Project-wide search arrives in the side panel, with case-sensitivity, whole-word and regex options.
- File icons now appear everywhere files are listed, with a choice of icon themes including a colored, brand-accurate set.
- The Files and Git side panels no longer freeze the app while a coding agent writes many files, and the Git panel now reliably lists every untracked file.
- The Windows installer is not code-signed, so Windows SmartScreen shows an "unrecognised app" warning on first run; the performance monitor's Workload view is Windows-only.

### 0.2.0 — 2026-08-12

- Every workspace now has a built-in browser pane you can open beside the terminal, with tabs, navigation controls and a bookmarks bar.
- Coding agents can now use that browser too, either the built-in pane or a real Chrome session connected through the Cordy for Chrome extension, with an explicit pairing approval step.
- Launching a coding agent now opens a supervised terminal tab with a visible status badge (working / waiting / exited / failed), instead of running invisibly.
- The commit history view now expands each commit to its changed files, with syntax-highlighted diffs and infinite scrolling through history.
- New diagnostics tools let you export a time-scoped log bundle and see a breakdown of disk usage, with one-click cache cleanup.
- Cordy now auto-detects the code editor installed on your machine instead of erroring until one is configured.
- Fixed passwords typed into the built-in browser being readable back through an agent's browser tool; credential fields are now excluded from that read path.
- Fixed opening a URL in the built-in browser failing silently when the browser had already normalized the address.

### 0.1.3 — 2026-07-15

- Fixed three distinct Chinese IME character-loss bugs in the terminal, including one where already-typed text before a composition could be silently truncated.
- Voice-dictation tools that paste without a simulated keyboard can now paste into terminals again.
- Fully quitting and reopening Cordy no longer corrupts a restored terminal's display.
- The Source Control view now reliably stays in sync with your working tree after staging, discarding or pulling changes.
- Added Zen Mode, a Commit Graph tab, git status indicators in the file tree, and renamable terminal tabs.
- Added local, on-device crash and log diagnostics, never uploaded anywhere.
- This is a source-only release, like 0.1.2 and 0.1.1: no packaged installer is attached.

### 0.1.2 — 2026-07-12

- Restoring Cordy, from the tray or a reload, now returns to the workspace you actually left active, instead of always the most recently created one.
- Chinese IME input in terminals is reliable again for long sentences, with the candidate window staying in place.
- Switching back to a terminal no longer briefly shows a stale, cursor-less frame.
- Windows terminals now run on the modern, Microsoft-signed Windows Terminal engine, so tools like Codex correctly detect light vs. dark themes.
- This is a source-only release, like 0.1.1: no packaged installer is attached.

### 0.1.1 — 2026-07-11

- Fixed duplicated shell startup output appearing after reopening the window or restoring from the tray.
- Full-screen terminal UIs (an editor, a monitor, a coding agent) are now correctly rebuilt after a reload or tray restore, instead of only redrawing on their next update.
- This is a source-only release: no packaged installer is attached while the packaging pipeline is paused.

### 0.1.0 — 2026-07-11

- First public release of Cordy, a local-first personal AI coding workbench for Windows, macOS and Linux.
- Launch and supervise multiple CLI coding agents (Claude Code, Codex, Cursor Agent, Gemini CLI, OpenCode and others) side by side, each in its own isolated, Git-worktree-backed workspace.
- A background runtime keeps terminals, TUIs and running agents alive across app reloads, window crashes, and closing to the tray on Windows.
- Includes a command palette, a Files/editor panel, a Git panel with hunk-level staging, per-workspace notebooks, and custom themes.
- Live status monitoring, per-agent diff aggregation, and notifications tell you when an agent finishes or needs attention.
- Everything is stored locally on your machine; Cordy does not store, proxy or read your agents' prompts or responses, and does not embed its own chatbot.
- This is a source-only release: no packaged installer is attached.
- No code-signing certificate yet, so Windows SmartScreen and macOS Gatekeeper will warn on first launch; there is no auto-update; and full-screen terminal UIs redraw on their next update rather than being perfectly restored after a reload.

## Cordy for Chrome

### 2.6.0 — 2026-10-28

- New: Notes. The side panel has a Notes tab, and a button there opens the same note as its own page in a new tab. Both show the same note, and an edit in one shows up in the other within about a second.
- The note editor works in blocks: type `/` at the start of a line or after a space to add headings, bulleted, numbered and task lists, quotes, callouts, toggles, columns, tables, code with syntax highlighting, Mermaid diagrams, equations, bookmarks, and images, videos, audio and files. Drag a block to move it.
- Copy and paste Markdown, and import or export a Notion-style Markdown zip from the note's menu.
- Your note and its attachments are stored only on your device and are never sent anywhere. Delete All under Settings → Data Management now deletes the note too; data backups don't include it, so export the note first if you want to keep it.
- Long lists and tables in the in-page result card (for example a summary or an explanation) now appear more smoothly while they are written.
- Scrollable lists such as the command palette, Dashboard search and the @ mention picker now show when there is more below, and the arrow keys keep the highlighted item in view.
- The `.zip` attached to this release is published so the package can be verified. Install Cordy from the Chrome Web Store, the only supported way to install it.

### 2.5.7 — 2026-10-19

- You can import your OneTab data: in Collections, choose the HTML file OneTab exports, or paste the text it exports. Each OneTab group becomes a collection and keeps its original date.
- Added "Save all open windows here" to Collections in the side panel and the Dashboard: each open window is saved as its own collection (incognito windows are skipped).
- Opening Collections when the browser starts is now optional and off by default, so it no longer gets in the way of another New Tab extension. Turn it on in Settings → General → Startup.
- In the collections, Read Later, history, tabs and bookmarks lists, a row's buttons now appear over the row when you hover it, so titles and addresses are no longer cut short.
- Translating with a cloud AI model now sends the whole text in one request when it fits the model, keeps blank lines, and asks before splitting a very long text. The translation appears smoothly, and reloading or closing the page stops it right away. Gemini Nano translation in the translation workbench now works.
- Cordy now gets each AI model's context size and output limit from public model catalogs, so newer models show correct limits. The privacy policy describes these downloads; they include no keys or personal data.
- Fixed Full Sync of Chrome bookmarks failing when a folder holds about 100 or more bookmarks.
- The `.zip` attached to this release is published so the package can be verified. Install Cordy from the Chrome Web Store, the only supported way to install it.

### 2.5.6 — 2026-10-15

- Added a Permissions tab in Settings that lists every optional permission Cordy can ask for: website access, local AI runtimes (localhost), bookmarks, browsing history, and clearing browsing data. Each one shows its current status with a button to grant or revoke it. The Text Selection Menu setting now offers a "Grant website access" button right where it says access is needed.
- The selection menu on web pages uses icon buttons with a label on hover, and tooltips inside web pages now actually appear, including on the floating result card.
- Fixed the first result card not appearing when you right-click translate, explain, or summarize on a page where Cordy had not loaded yet.
- The floating result card streams more smoothly and uses much less CPU while an answer streams and while you drag it.
- Translating with a cloud or local AI model now sends one request per paragraph instead of one per line, streams the translation in, and keeps the original line breaks. The source and translation panes each have their own copy button.
- In the side panel's Collections, the Select toggle sits on the count row with a compact icon bar below it, ticking checkboxes no longer lags, and the copy-links menu and drag handle have tooltips.
- In right-to-left languages such as Arabic, the Dashboard sidebar now sits on the right and no longer covers the page.
- Updated the AI SDK, the provider integrations, React, and other underlying libraries.
- The `.zip` attached to this release is published so the package can be verified. Install Cordy from the Chrome Web Store, the only supported way to install it.

### 2.5.5 — 2026-09-24

- Fixed importing and syncing bookmarks from your browser into Cordy, which failed in versions 2.5.2 through 2.5.4. Manual and automatic sync now run through one background process; if the bookmarks permission is missing, Cordy says so and lets you grant it and retry, and the list refreshes as soon as a sync finishes.
- Fixed a blank side panel after restoring data: an open side panel now reloads itself once the restore completes.
- Fixed the "Open AI Settings" button on the floating result card being blocked by Chrome (`ERR_BLOCKED_BY_CLIENT`) when a feature such as translation had no model configured. It now opens the AI settings page, or switches to it if it is already open.
- The output language setting now applies to explanations, page and selection summaries, slash commands, and conversation summaries; a language you name in the request itself takes precedence. Chrome's built-in AI answers in the requested language (English, Japanese, Spanish, German, or French) and tells you plainly when a language, including Chinese, is not supported, instead of silently answering in English.
- Added four AI providers: DeepSeek, Qwen (Alibaba Cloud Model Studio), Groq, and Mistral. A custom OpenAI-compatible service no longer becomes unusable when its model catalog check fails; the models you entered manually keep working.
- Added a built-in Release notes page, reachable from the Dashboard sidebar (which also shows your current version) and from the side panel settings, with a link to each version's public release, starting with this one. After an update, Cordy shows an "Updated to" notice you can open or dismiss.
- The Tabs and Collections toolbars in the side panel stay on a single row in every language, and chat history cards no longer show overlapping dates, titles, and buttons.
- The `.zip` attached to this release is published so the package can be verified. Install Cordy from the Chrome Web Store, the only supported way to install it.

### 2.5.4 — 2026-09-16

- Updated the bundled privacy policy (English and Chinese) to more clearly distinguish local browsing data you have on your device from content you explicitly attach with @ mentions or that AI tools retrieve, including tab and bookmark titles, URLs, and visit times pulled into history-based context.
- Removed outdated descriptions of AI bookmark tagging and categorization, and removed the incorrect claim that history and tab data never leave your device.
- Clarified how API keys authenticate your requests to an AI provider, what data-use consent applies when using cloud AI, and the difference between on-device inference and AI running on a runtime endpoint you configure yourself.
- This is the version currently published on the Chrome Web Store. Install it from there.

### 2.5.3 — 2026-09-16

- Removed the custom New Tab page (its clock, wallpaper, and quick links), keeping the extension focused on its core productivity features.
- Moved search back to the Dashboard with its own navigation entry restored; you can still scope a search to bookmarks, history, open tabs, read-later items, or collections, and general web search continues to use your default search engine.
- Search results now open in a new tab, or bring an existing matching tab into focus, while the Dashboard search page stays open for further searching.
- Removing the New Tab feature does not delete any wallpaper or preference data you had previously saved.
- Updated the Chrome Web Store listing and screenshots to remove New Tab promotional material.

### 2.4.4 — 2026-09-10

- Redesigned the sidebar navigation: it keeps a fixed, predictable order and clearly highlights the page you're on, with more compact icons and spacing.
- The active navigation item is now visually connected to its page's toolbar with a continuous highlight line.
- Fixed a glitch where dismissing a tooltip could briefly make the page layout jump.
- The Current / History / Read Later / Collections tabs moved to the right side of the page toolbar, with their counts shown as numbers next to the icons.
- Added full appearance settings to both the side panel and the dashboard: choose a light, dark, or system theme, and pick from eight built-in themes (including Catppuccin, Nord, and Dracula) plus four fonts, all synced across the extension and available offline.
- Your chosen font applies to interface text and content while code stays in a monospace font; new-tab wallpaper settings remain independently configurable.
- Added contextual help for the new appearance settings and a way to reset only appearance, with support for all 12 languages and narrow window layouts.

### 2.4.3 — 2026-09-08

- Data cleanup tools no longer delete your bookmarks: both full and selective cleanup now leave bookmark data and your Chrome bookmarks untouched; deleting API keys remains a separate, explicit choice.
- Fixed incorrect coloring on destructive action buttons, and you can now clean up application data even when you have no chat messages yet.
- Reorganized the sidebar's bookmark tools into clearer Refresh, View, and More buttons, moving sorting and collapse options into menus.
- The command palette now follows your light, dark, or system theme and shows Cordy's logo in its search bar.
- Added page headings to Overview, Search, AI Management, Browsing History, Read Later, Bookmarks, and Settings for easier orientation.
- Redesigned AI provider settings around a searchable list of providers with one editor open at a time, plus a separate tab for choosing which model handles each feature, with contextual help throughout.
- You can now generate and compare multiple answer versions for a single message, and branch a conversation by continuing from an earlier answer or editing a previous prompt, without losing the original thread.
- Translation settings (runtime, source/target languages, last-used models) now persist across sessions; long translations are no longer cut off partway through, and failures now explain which part of the text failed.

### 2.4.2 — 2026-09-04

- Important: this version requires Chrome 148 or later (previously 142), because it relies on Chrome's built-in AI features that only fully work starting in Chrome 148; Chrome 142–147 can no longer install or update the extension.
- Unified the model picker used across the dashboard, side panel settings, translation, and chat composer into one consistent picker, with clearer provider status indicators and pricing now shown correctly in USD per million tokens.
- Translation: identical source and target languages now pass text through unchanged instead of being rejected or unnecessarily billed to a cloud or local model; the translation workbench also gained a swap button and a resizable side-by-side view.
- Bookmarks: a small toolbar badge now shows whether the current page is already saved; the bookmarks sidebar gained a proper tree view that stays smooth with large libraries, and the collections start page loads noticeably faster.
- Data management: automatic cleanup now defaults to "notify only" instead of silently deleting data, and can be turned off; "Delete all data" now actually deletes everything it claims to, with API keys as a separate opt-in checkbox, and deleting a bookmark always removes it from Chrome too.
- Chat: your messages now render exactly as typed, the "clear" command resets the view without jumping around, and several cases where a message chain or attachment could silently vanish or hang are fixed.
- Security: after you revoke a site's permission, any of Cordy's scripts still running on already-open tabs of that site immediately lose access to cloud AI, page content, and text-to-speech; dead-link checking no longer contacts sites you haven't granted access to.
- Reduced the install size from roughly 50MB to 32MB, and fixed several local audio and AI playback issues, including a voice pack file that had been silently rejected.

### 2.4.1 — 2026-08-13

- Fixed a serious bug where the offline "clean up dead links" tool could end up with every bookmark in your library pre-selected for deletion, including live links it simply couldn't reach at that moment; now only bookmarks confirmed to be genuinely dead are pre-selected, and everything else stays visible and can still be removed individually.
- Fixed backup restore being completely broken for any backup that included chat history — restoring now actually works.
- Fixed the duplicate-bookmark cleanup step, which previously could not be used at all, and would otherwise have removed every copy of a duplicate instead of keeping one.
- Security: bookmarks, browsing history, and open tabs could previously be read by a script on any page you had granted access to — even without opening Cordy's command palette, and even after you'd revoked that site's access if a script was already running there. Both gaps are closed: reading now requires you to have just opened the palette, and access ends immediately when you revoke a site's permission.
- Security: closed a way a malicious page or a bookmark title could smuggle instructions past Cordy's "untrusted content" boundary, and restricted which browser addresses and windows Cordy's tools are allowed to open or focus.
- Fixed switching AI models mid-conversation silently shrinking the available context window, which could cause part of what you sent to be dropped without warning.
- Editing a previously saved tab now actually works (it had shown a "coming soon" message since it was first added), and batch actions in Collections and Read Later are now reachable from the interface.
- Translated roughly 5,500 previously English-only interface strings across all 12 supported languages, and added proper right-to-left layout support for Arabic.

### 2.4.0 — 2026-08-12

- Removed AI-powered bookmark tagging, categorization, and the "Insights" summary feature; your existing bookmarks and tags are unaffected, but new AI tags or summaries can no longer be generated from this version onward.
- Removed the experimental cross-device "browser connector" companion feature entirely; it never shipped in a stable release, so most users will not notice any difference.
- As a result, Cordy no longer requests the "communicate with native applications," "show notifications," or "debug this browser" permissions, shrinking the install-time permission prompt.
- Bookmarks: the list now supports checkbox multi-select with bulk rename, move, tag, and delete; column sorting; and a full folder-path column. "Open all" gained current-window, new-window, and tab-group options with a confirmation for large batches, and bookmark icons now load instantly from Chrome itself.
- Collections (saved groups of tabs) gained pinning, archiving, duplicate removal, paste-to-import, four copy formats, and the option to reopen automatically when the browser starts.
- Browsing history is now grouped by day (Today, Yesterday, older dates) with quick filters for the last 3, 7, or 30 days, or a custom range — the same filter was added to conversation history.
- Added a single-turn mode toggle for chat, so a conversation can skip carrying forward earlier context when you want a clean, one-off exchange.
- Refreshed the visual design with a unified icon-button style, a simplified two-group sidebar, and a redesigned date-range picker.

### 2.3.3 — 2026-07-16

- Restructured the Settings page for clearer organization, and added local, exportable logs so you can see what happened during a session.
- Chat now shows a context-usage ring so you can see how much of the model's context window a conversation is using, and conversations are automatically named after your first message.
- Reopening or switching back to a chat panel no longer drops its context, and messages interrupted mid-reply are now clearly marked as incomplete instead of looking finished.
- Text-to-speech playback speed is now kept within a sane range and takes effect immediately when changed.
- Bookmarks gained AI-generated tags and summaries, plus new domain and grid view layouts.
- Site-access permissions are now requested only when needed rather than granted automatically at install, and several inaccuracies in the bundled privacy policy were corrected.
- Completed translations for the context-usage ring, bookmarks, settings, and other recently added features across all 12 supported languages.

### 2.3.2 — 2026-07-12

- Rebuilt the chat engine end to end: branching a conversation, by editing a past message or continuing from an earlier answer, is now handled correctly everywhere, and having the same conversation open in two windows no longer corrupts message order.
- Stopping a reply partway through no longer discards it — the partial answer is saved, and tool actions you declined now show as declined instead of appearing to hang or silently succeed.
- Opening a chat with hundreds of past messages is noticeably faster, with older messages loaded in on demand.
- Before anything is sent to a cloud AI provider for the first time, you'll see a one-time consent prompt explaining what will be shared, which you can withdraw at any time from Settings → Data & Privacy.
- Site permissions are now optional: after upgrading, in-page features like the text-selection assistant need to be re-enabled once from Settings → General (the side panel is unaffected); the text-selection popup can also be turned off entirely.
- Local AI and text-to-speech fixes: a crash affecting certain emoji or foreign-language text is fixed, downloading a local AI model can now be cancelled cleanly, and the Hindi local voice pack has been removed — Hindi text now uses your system's voice instead.
- Reduced the extension's install size from about 97MB to 25.5MB.
- Browsing history, read-later, favorites, and conversation history are now part of the main dashboard, and bookmarks gained a real folder tree you can reorganize by dragging.

### 2.3.1 — 2026-06-24

- Page content and text you select on a page are now always treated as untrusted input before being sent to the AI, closing a way malicious page content could hijack the assistant's instructions.
- Added a master switch to disable the AI's ability to use browser tools (like opening tabs) entirely, and turned on manual approval by default for any tool action that writes data or does something sensitive.
- Added one-click "collect all tabs" — save every open tab and close them at once, with restoring a tab removing it from the saved list — available from the toolbar icon's right-click menu or a keyboard shortcut.
- Added full-text search across your conversation history, and quick AI actions you can run directly from an open tab.
- Added a per-conversation token-usage view, and translation results can now be compared side by side across multiple runs.
- History and bookmark access are now requested only when needed instead of required at install, and a backup file now has to match the expected format and version before it can be imported.
- Performance: on-page text-selection features unload after a minute of inactivity to save memory, streaming replies keep the extension active so long conversations no longer fail with a fetch error, and reply text now streams in noticeably smoother instead of in stuttering bursts.
- Fixed several rough edges, including switching conversation tabs with a touchpad and a text-selection menu that could get stuck if dismissed and reopened quickly.

### 2.3.0 — 2026-06-15

- You can now bring browser content into a chat by typing @ and picking an open tab, bookmark, or history entry; the referenced page's content is automatically pulled in as context for the AI.
- Added a dedicated Translation page in the dashboard: choose source and target languages and a default, local, or cloud translation engine, translate long text in chunks with live streaming output, and stop, retry, copy, or clear at any time.
- Chat context is now assembled based on an actual token budget rather than a fixed number of past messages, so more relevant history fits without exceeding the model's limit; a banner now tells you when older messages had to be left out, and long conversations can be automatically compressed into a summary (with an undo option) to save space.
- Added support for connecting to AI models running on your own machine or network (Ollama, LM Studio, llama.cpp, vLLM, LocalAI, or any OpenAI-compatible endpoint), shown as its own category alongside Chrome's built-in AI and in-browser models.
- Added two new cloud AI providers (Vercel AI Gateway and Volcano Engine's Ark platform) and cloud text-to-speech through Volcano Engine's voice synthesis service, with its own voice library and preview.
- Rebuilt the command palette with better search ranking, recent-history suggestions, and tab navigation, plus an inline confirmation step before destructive actions.
- Browsing history in the tabs panel is now deduplicated and sorted by how frequently and recently you visit each page, instead of a flat list capped at 200 raw entries, and bookmarks now sync automatically into the dashboard.
- Performance: the assistant's on-page interface now loads as a separate, smaller bundle so ordinary page loads are faster; opening a conversation with hundreds of messages is faster; and a reply in progress can now survive the extension's background process restarting instead of getting stuck.

## CordyAI

### 0.5.0 — 2026-07-16

- End-to-end image input with photo picker, camera, and share-to-app integration, plus vision model capability checking
- Voice input with editable transcripts
- Real-time Markdown rendering during response streaming
- Dynamic model catalog with pricing and token usage analytics
- Support for OpenRouter reasoning models and Anthropic prompt caching
- Generations continue across conversation, provider, or model switches
- Enhanced security: attachments excluded from backup, iOS file encryption at rest, sensitive header redaction, and encrypted credential storage
- This is a changelog-only release; no public build is available for download

## Tabmori

_No public release yet._
