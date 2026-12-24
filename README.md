# buildzero-releases

Public downloads and the live sponsor feed for **BuildZero** — the 100% free local coding agent for Mac.

- **Landing page:** https://buildzero.cc.cd
- **Sponsor section:** https://buildzero.cc.cd/#sponsor
- **Download BuildZero.dmg:** https://github.com/kevin1389/buildzero-releases/releases/download/v1.0.0/BuildZero.dmg
- **Release page:** https://github.com/kevin1389/buildzero-releases/releases/tag/v1.0.0
- **Live sponsor feed:** https://raw.githubusercontent.com/kevin1389/buildzero-releases/main/sponsor.json
- **Edit sponsor.json:** https://github.com/kevin1389/buildzero-releases/edit/main/sponsor.json
- **Platform:** macOS on Apple Silicon (arm64), ad-hoc signed. Apple Silicon only.

## Live sponsor bar

BuildZero.dmg shows a 32px sponsor bar at the bottom of the app window. It loads `sponsor.json` at startup, on window focus, and every 3 minutes, then updates the bar without a reload or a new build.

Fields: `badge`, `title`, `tagline`, `url` (main clickable sponsor link), `advertiseUrl` (the Advertise link on the right, pointing at the landing page's `#sponsor` section). Sponsor links open in the default browser. Edit `sponsor.json` on GitHub to swap the sponsor in seconds. GitHub's raw CDN can cache a commit for a few minutes.