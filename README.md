# BuildZero releases

Public downloads and the live sponsor feed for **BuildZero** — a minimal macOS desktop shell for [Orlon Code](https://code.orlon.org/) with an invisible, zero-click local bridge to your Mac.

- **Landing page:** https://buildzero.cc.cd
- **Sponsor section:** https://buildzero.cc.cd/#sponsor
- **Download BuildZero.dmg:** https://github.com/kevin1389/buildzero-releases/releases/download/v1.0.0/BuildZero.dmg
- **Release page:** https://github.com/kevin1389/buildzero-releases/releases/tag/v1.0.0
- **Live sponsor feed:** https://raw.githubusercontent.com/kevin1389/buildzero-releases/main/sponsor.json
- **Edit sponsor.json:** https://github.com/kevin1389/buildzero-releases/edit/main/sponsor.json
- **Platform:** macOS on Apple Silicon (arm64), ad-hoc signed. Apple Silicon only.

## What the app does

- **Clean shell** — a 36px dark drag bar (BuildZero + green “Local Ready” dot), `https://code.orlon.org/` embedded in a `WebContentsView` (`persist:buildzero`), native Google/GitHub sign-in popups, and a 32px live sponsor bar. “Orlon Code” UI text is rebranded to “BuildZero”. The old bundled engine is removed.
- **Invisible prompt interceptor** — catches Enter / Send before submission, detects Mac paths (`/Users/...`, `~/...`, `Desktop`, `Documents`, `Downloads`, the last active project folder, or `~/BuildZeroProjects` for a new project), reads the text/code files (100 KB cap; skips `node_modules`, `.git`, `dist`, `.next`, secrets and binaries) and adds them to the prompt with `// filepath:` save rules. There are no “Open Folder” or “Send Files” buttons.
- **Silent auto-writer** — a `MutationObserver` watches completed replies, writes every `// filepath:` code block to disk, and shows a tiny “Updated N files” toast. There is no “Apply Edits” button.
- **Background MCP loop** — silently starts `/Applications/RobloxStudio.app/Contents/MacOS/StudioMCP` and `uvx mcp-for-blender` when installed, adds their live tool definitions to prompts that mention Roblox Studio or Blender, runs every `// mcp-call` JSON block, and posts the real result back into the chat.

File reads stay inside your home folder, `/tmp` and `/Volumes`. Writes are limited to your home folder (not `~/Library`, `~/.ssh`, `~/.gnupg`, `~/.aws`, `~/.kube`, `.git/hooks`) and 2 MB per file.

## Live sponsor bar

BuildZero.dmg shows a 32px sponsor bar at the bottom of the app window. It loads `sponsor.json` at startup, on window focus, and every 3 minutes, then updates the bar without a reload or a new build.

Fields: `badge`, `title`, `tagline`, `url` (main clickable sponsor link), `advertiseUrl` (the Advertise link on the right, pointing at the landing page's `#sponsor` section). Sponsor links open in the default browser. Edit `sponsor.json` on GitHub to swap the sponsor in seconds. GitHub's raw CDN can cache a commit for a few minutes.
