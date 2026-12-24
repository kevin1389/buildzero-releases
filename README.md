# BuildZero (macOS)

BuildZero is a small Electron shell that embeds **Orlon Code** (`https://code.orlon.org/`) and adds an invisible local bridge to your Mac.

```
┌──────────────────────────────────────────────────────┐
│  BuildZero  [● Local | Cloud]                        │ 36px drag bar
├──────────────────────────────────────────────────────┤
│                                                      │
│                https://code.orlon.org/               │ WebContentsView
│                                                      │
├──────────────────────────────────────────────────────┤
│  SPONSOR  Deploy your BuildZero projects free …      │ 32px sponsor bar
└──────────────────────────────────────────────────────┘
```

## What is in the app

- `main.js` — top drag bar window (`hiddenInset`), embedded `WebContentsView` (`partition: 'persist:buildzero'`), clean macOS Chrome User-Agent, native Google/GitHub sign-in popups, live sponsor feed, and the IPC boundary for the local bridge. No folder picker dialogs.
- `preload.js` — exposes `window.buildzeroBridge` to `code.orlon.org` only, and injects the page bridge into Orlon's main world:
  - rebrands "Orlon Code" / "Orlon" UI text to "BuildZero"
  - intercepts Enter / Send before submission and enriches the prompt with local files (Local mode only)
  - hides the `[BuildZero local bridge]` … `END` request block and shows only a small badge (`● Local Mac + Roblox Studio MCP`) plus your real message
  - hides automatic `[BuildZero local bridge] MCP results … END` bubbles completely so raw JSON never shows on screen, and strips echoed bridge blocks from replies
  - stops tool calls on one-line connection checks, skips repeated MCP calls with the same result, and compacts/truncates injected MCP results
  - watches completed AI replies with a `MutationObserver`
  - shows the tiny `"Updated N files"` toast
- `bridge.js` — pure Node (no Electron imports) and unit-testable:
  - creates `~/BuildZeroProjects` silently on launch; there is no folder picker and nothing waits for folder selection
  - keeps a persistent Local / Cloud mode (Local is the default). Cloud mode sends your plain message only: no file context, no MCP, no auto-writes
  - detects Mac paths in your message (`/Users/...`, `~/...`, `Desktop`, `Documents`, `Downloads`, `Projects/...` home-relative paths), or uses the last active project folder, or `~/BuildZeroProjects` for a new project
  - reads text/code files up to **100 KB** total inside your home folder, `/tmp` and `/Volumes` (ignores `node_modules`, `.git`, `dist`, `.next`, skips binaries, secrets and lockfiles; blocks `~/Library`, `~/.ssh`, `~/.gnupg`, `~/.aws`, `~/.kube`, `~/.Trash`)
  - writes `// filepath:` code blocks anywhere normal inside your home folder (`~/file`, `/Users/you/file`, `Desktop/...`, or project-relative paths); blocks protected folders, `.git/hooks`, `.git/config` and symlink escapes; max 2 MB per file
  - auto-detects `/Applications/RobloxStudio.app/Contents/MacOS/StudioMCP` and `uvx mcp-for-blender` (needs `uvx` + `/Applications/Blender.app`), runs them over stdio MCP, and executes `// mcp-call` blocks. Prompts get one compact line per tool (`name(args): summary`) plus a direct note that the Mac MCP servers are already connected — no raw JSON schema walls
  - plain connect requests (`connect to StudioMCP`, `is Blender MCP connected?`) run one status check and return one short line such as `Connected to Roblox Studio MCP (Anime Battleground)`
  - MCP tool results are capped and compacted (max 6 content items, 4.8 KB of text, ~6.5 KB of JSON per tool result) before they go back to the chat
- `index.html`, `renderer.js`, `styles.css` — the 36px top bar (BuildZero + persistent Local / Cloud toggle) and 32px sponsor bar.
- `assets/logo.png`, `build/icon.icns` — app icons.
- `build/afterPack.js` — ad-hoc signing (`codesign --force --deep --sign -`) before the DMG is built.

## How the invisible bridge works

1. Local mode is the default. `~/BuildZeroProjects` is created silently on launch and used for new projects; your last active project is remembered. In **Cloud** mode nothing is injected, written, or run locally.
2. You type a message in the chat, e.g. *"Fix the layout in ~/Desktop/site"* or *"Add a jump script to Roblox Studio"*.
3. Enter / Send is intercepted **before** Orlon submits. `bridge.js` reads the project folder and appends a hidden block after your message:
   - the workspace/project folder path
   - current files as `// filepath: /abs/path` code blocks
   - local tool rules: reply with `// filepath: relative/path` blocks for local file edits and `// mcp-call` JSON blocks for MCP tools; do not check the built-in MCP list or claim it is not connected
   - when Roblox Studio or Blender is mentioned: a compact one-line-per-tool summary of the live MCP tools (no raw JSON schemas)
4. The enriched prompt is submitted through Orlon itself, so sign-in and streaming stay native. In the chat bubble, BuildZero hides the hidden block and shows only a small badge (`● Local Mac + Roblox Studio MCP`) and your real message.
5. When an AI reply finishes, every `// filepath:` block is written straight to disk and a small toast shows `Updated 2 files`.
6. Every `// mcp-call` block (for example `{"server":"roblox","tool":"get_studio_state","arguments":{}}`) is run against the background MCP server. The compact result is posted back into the chat automatically so the AI can continue; the automatic result bubble is hidden, and an identical call with an identical result is not injected again. Repeated tool rounds are capped so loops stop.
7. If you only ask to connect to a server, for example *"connect to StudioMCP"*, BuildZero runs the status check once and tells Orlon to answer with one short line (`Connected to Roblox Studio MCP (Anime Battleground)`). It does not run further `// mcp-call` blocks in that turn.

If a dialog (for example Orlon's model picker) blocks the composer when an enriched prompt or MCP result is sent, BuildZero completes the dialog if it is a simple confirm, or keeps the enriched draft in place and sends it as soon as the dialog closes.

### MCP block format

````
```mcp-call
{"server":"roblox","tool":"execute_luau","arguments":{"code":"print('hi')"}}
```
````

`server` is `"roblox"` or `"blender"` (aliases like `"studio"` are accepted). `arguments` is the tool's input object.

## Requirements for MCP

- **Roblox Studio**: `/Applications/RobloxStudio.app/Contents/MacOS/StudioMCP` exists and the Studio MCP option is enabled in Roblox Studio.
- **Blender**: `uvx` (`~/.local/bin/uvx`, `/opt/homebrew/bin/uvx` or on `PATH`) and `/Applications/Blender.app` exist, with the Blender MCP add-on running (default port `9876`).

Both servers start silently in the background when Local mode is on (and stop in Cloud mode). If one is missing, the prompt tells the AI it is not available instead of failing silently.

## Build

```bash
npm install
npm run dist
# -> dist/BuildZero.dmg (ad-hoc signed by afterPack)
```

Install by dragging **BuildZero.app** to `/Applications`. Because the app is ad-hoc signed, clear the quarantine flag once after downloading:

```bash
xattr -cr /Applications/BuildZero.app
```

Downloads: <https://github.com/kevin1389/buildzero-releases/releases/download/v1.0.0/BuildZero.dmg>

## Privacy and limits

- File reads stay inside your home folder, `/tmp` and `/Volumes`, excluding `~/Library`, `~/.ssh`, `~/.gnupg`, `~/.aws`, `~/.kube` and `~/.Trash` (case-insensitive, symlink escapes blocked).
- `.env*`, private keys, `*.pem`, `*.p12`, `id_rsa*` and lockfiles are never read.
- Writes are limited to your home folder, excluding `~/Library`, `~/.ssh`, `~/.gnupg`, `~/.aws`, `~/.kube`, `~/.Trash`, `.git/hooks`, `.git/config` and symlink escapes.
- Up to 40 files and 100 KB of file text per prompt; up to 2 MB per written file.
- MCP tool results are capped at 6 content items, 4.8 KB of text and ~6.5 KB of JSON per call before injection.
- Session data (including Google/GitHub sign-in) is stored in the `persist:buildzero` partition.
- The Local / Cloud mode is saved in `bridge-state.json` inside the app data folder. The default workspace `~/BuildZeroProjects` is created on launch.
