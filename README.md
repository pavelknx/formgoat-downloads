# FormGoat — desktop downloads

Public builds of the **FormGoat DS-160** desktop app.
Product page: https://formgoat.ai/ds-160

Binaries are attached to [Releases](../../releases) — this repository stores no
source code.

## Windows

Published in the Microsoft Store:
https://apps.microsoft.com/detail/9N49QLNMB6V5

## macOS

Download the build for your Mac from the latest release:

| File | For |
|---|---|
| `…-macOS-arm64-AppleSilicon.dmg` | Apple Silicon (M1 and later) |
| `…-macOS-x64-Intel.dmg` | Intel |

The macOS build is not notarized, so on first launch Gatekeeper will warn that
the developer cannot be verified. Open it via right-click → **Open**, or clear
the quarantine flag:

```bash
xattr -d com.apple.quarantine "/Applications/FormGoat.app"
```
