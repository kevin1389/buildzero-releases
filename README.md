# BuildZero (macOS)

BuildZero is a small Electron shell that embeds **Orlon Code** (`https://code.orlon.org/`) and adds a silent local bridge to your Mac. One universal build runs on Apple Silicon (arm64, M1–M4) and Intel (x64) MacBooks.

```
┌──────────────────────────────────────────────────────┐
│  BuildZero  (● Local ▾)                              │ 36px drag bar
├──────────────────────────────────────────────────────┤
│                https://code.orlon.org/               │ WebContentsView
├──────────────────────────────────────────────────────┤
│  SPONSOR  Deploy your BuildZero projects free …      │ 32px sponsor bar
└──────────────────────────────────────────────────────┘
```

## Download and install (v1.0.0)

- **BuildZero.dmg** — universal macOS build (Apple Silicon arm64 + Intel x64), 225,213,560 bytes (~225 MB)
- **SHA-256:** `90bf1122041323da0749577bb3f9b776d740b485c2563a3ccd9aa13ecc6b47b6`
- **Download:** <https://github.com/kevin1389/buildzero-releases/releases/download/v1.0.0/BuildZero.dmg>

One-line Terminal installer (downloads the DMG, verifies SHA-256, mounts it, copies `BuildZero.app` to `/Applications`, cleans up the mount and temporary DMG, clears quarantine with `xattr -cr`, and opens the app):

```bash
curl -fsSL https://buildzero.cc.cd/install.sh | bash
```

Or install by dragging **BuildZero.app** to `/Applications` from the DMG. Because the app is ad-hoc signed, clear the quarantine flag once after downloading:

```bash
xattr -cr /Applications/BuildZero.app
```

## What is in the app

- `main.js` — top drag bar window (`hiddenInset`), embedded `WebContentsView` (`partition: 'persist:buildzero'`), clean macOS Chrome User-Agent, native Google/GitHub sign-in popups, live sponsor feed, and the IPC boundary for the local bridge. No folder picker dialogs. Local bridge data lives in `~/.buildzero/` on this Mac.
- `preload.js` — exposes `window.buildzeroBridge` to `code.orlon.org` only, and injects a silent network bridge into the page's main world:
  - reads outgoing prompt requests (direct `fetch`/XHR and Orlon's `/engine/worker.js` worker route) and adds hidden local file/MCP context to `text` before the request is processed
  - never touches the composer, sent message bubbles, scroll position, or focus; no badges, toasts, editor swaps, or automatic second messages
  - cleans hidden bridge blocks from session responses and event streams so history stays clean
  - hides raw `// mcp-call` and `read-file` blocks with CSS only
  - watches completed AI replies passively: `// filepath:` blocks are written silently, `// read-file:` blocks are read from the Mac silently, and `// mcp-call` blocks run silently in the background; results are queued for the next Local prompt
- `bridge.js` — pure Node and unit-testable:
  - creates `~/BuildZeroProjects` silently on launch; no folder picker
  - **full Mac file access:** reads and writes text/code files across normal Mac user paths: `/Users/...`, `~/`, `Desktop`, `Documents`, `Downloads`, `Projects`, `~/Library`, hidden folders, `/tmp`, `/Volumes`, and project folders. Core system folders stay blocked: `/System`, `/Library/Apple`, `/bin`, `/sbin`, `/usr`, `/dev`, `/etc`, `/private/etc` (and symlinks into them)
  - writes `// filepath:` blocks with relative paths (inside the current project), home-relative paths, `~/...`, or absolute paths; max 2 MB per file; folders are created automatically
  - reads files mentioned in the user's message and handles `// read-file: <path>` blocks from replies; up to 24 KB per requested file and 60 KB queued for the next prompt
  - the Local prompt header tells the model not to use bash/terminal to test `/Users/...` or `~/...` in its Linux container, and that BuildZero writes `// filepath: <path>` blocks to the real Mac disk after the reply
  - **generic stdio MCP manager:** JSON-RPC over stdio for any local MCP server (initialize, tools/list, tools/call), newline or Content-Length framing, persistent child process. Discovers servers from `/Applications` and `~/Applications` apps with `mcp` in the name, Claude Desktop/Code, Cursor, Windsurf, `~/.config/mcp/servers.json`, `~/.buildzero/mcp-servers.json`, `BUILDZERO_MCP_SERVERS`, commands and paths mentioned in chat, and the npx/uvx catalog (`filesystem`, `git`, `fetch`, `time`, `memory`, `sequential thinking`, `everything`, `playwright`, `chrome devtools`). JSON configs are re-read on each prompt
  - `// mcp-call` blocks run silently; tool results are capped and compacted (max 6 content items, 4.8 KB of text, ~6.5 KB of JSON) and added to the next Local prompt
  - **local persistence in `~/.buildzero/`** (override with `BUILDZERO_DATA_DIR`): `state.json` (mode `0600`) stores Local/Cloud mode (default Local), saved MCP configs, active server, active session, last project, history, and queued MCP/read results. Older `bridge-state.json` data is moved to `state.json`
- `index.html`, `renderer.js`, `styles.css` — the 36px top bar (BuildZero + persistent Local / Cloud dropdown pill; default Local) and 32px sponsor bar. Clicking the pill opens a native menu; the choice is saved in `~/.buildzero/state.json`.
- `assets/logo.png`, `build/icon.icns` — app icons.
- `build/afterPack.js` — ad-hoc signing (`codesign --force --deep --sign -`) of the final app before the DMG is built; temporary universal architecture slices are skipped so the universal merge succeeds.

## How the silent bridge works

1. Local mode is the default. `~/BuildZeroProjects` is created silently on launch; your last active project is remembered in `~/.buildzero/`. In **Cloud** mode nothing is added, written, or run locally.
2. Right before an outgoing Orlon prompt request (page network or engine worker) reaches the server, the page bridge asks `bridge.js` (over IPC) for local context and replaces only `body.text`. Only Orlon hosts and local servers are rewritten.
3. Local context includes the workspace path, current files as `// filepath: /abs/path` blocks, the explicit Mac read/write header (`// filepath:` writes and `// read-file:` requests), MCP tool rules, compact tool summaries, and results from MCP calls and `// read-file:` requests made in the previous turn.
4. The chat UI keeps showing the text you typed. It gets no DOM edits, no badge, and no toast. Session history responses are cleaned before the UI reads them.
5. When an AI reply finishes, every `// filepath:` block is written straight to disk silently (no toast), and every `// read-file: <path>` request is read from the Mac and added to hidden context on your next message.
6. Every `// mcp-call` block runs silently against the matching background MCP server. The result is stored locally and added to hidden context on your next message. BuildZero never sends a second automatic message and never stops Orlon's turn.
7. Plain connect requests such as `connect to filesystem MCP` run one status check and put the short result in the hidden context.

### MCP block format

````
```mcp-call
{"server":"alpha","tool":"echo","arguments":{"message":"hi"}}
```
````

`server` is optional. With `server`, use any server id or display name from your configs, `/Applications`, the catalog, or a path/name mentioned in chat. `arguments` is the tool's input object.

### Custom stdio MCP config

Put this in `~/.buildzero/mcp-servers.json` (or in any Claude/Cursor MCP config file):

```json
{
  "mcpServers": {
    "my-server": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-everything"],
      "env": { "MY_TOKEN": "${MY_TOKEN}" },
      "cwd": "~/Projects/my-server"
    }
  }
}
```

## Privacy and limits

- File reads and writes work across normal Mac paths. Core system folders are blocked: `/System`, `/Library/Apple`, `/bin`, `/sbin`, `/usr`, `/dev`, `/etc`, `/private/etc` (and symlinks into them).
- Binary files are skipped when reading; up to 40 files and 100 KB of file text per prompt; up to 2 MB per written file.
- MCP tool results are capped at 6 content items, 4.8 KB of text and ~6.5 KB of JSON per call.
- Session data (including Google/GitHub sign-in) is stored in the `persist:buildzero` partition.
- MCP configs, active server/session state, and project/file history are stored only on this Mac in `~/.buildzero/`. Local / Cloud mode is saved in `~/.buildzero/state.json`. The default workspace `~/BuildZeroProjects` is created on launch.

## Build

```bash
npm install
npm run dist
# -> dist/BuildZero.dmg (universal arm64 + x64, ad-hoc signed by afterPack)
```

`build.mac.target` builds `dmg` with `"arch": ["universal"]`. The `afterPack` hook skips the temporary per-architecture copies and signs the final merged universal app.

## Links

- Landing page: https://buildzero.cc.cd
- Install Guide: https://buildzero.cc.cd/#install
- Installer script: https://buildzero.cc.cd/install.sh
- Sponsor page: https://buildzero.cc.cd/#sponsor
- Edit sponsor.json: https://github.com/kevin1389/buildzero-releases/edit/main/sponsor.json
