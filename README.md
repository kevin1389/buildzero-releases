# BuildZero release assets

This repository holds the compiled BuildZero installers, auto-update metadata (`latest*.yml`, `.blockmap` files) and the live sponsor feed (`sponsor.json`). It contains no source code.

Users download and update BuildZero only through <https://buildzero.me>:

- Website and downloads: <https://buildzero.me/>
- macOS one-line installer: `curl -fsSL https://buildzero.me/install.sh | bash`
- Update manifest: <https://buildzero.me/updates.json>
- Sponsor feed: <https://buildzero.me/sponsor.json>

`sponsor.json` drives the sponsor strip in the app (badge, title, tagline, url, advertiseUrl). The app reads it through `https://buildzero.me/sponsor.json`, which proxies this repository's `sponsor.json`.
