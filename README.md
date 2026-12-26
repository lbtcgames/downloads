# LBTC Games — Downloads

Public build downloads for LBTC Games titles. This repository intentionally contains **no source code** — source lives in private repositories. Binaries are built, smoke-tested and published by each game's private release workflow.

## Available downloads

| Game | Manifest | Releases |
| --- | --- | --- |
| FRONTIER | [`frontier-td/downloads.json`](frontier-td/downloads.json) | [frontier-td-server releases](https://github.com/lbtcgames/downloads/releases?q=frontier-td-server) |

Each `<game>/downloads.json` lists the latest server builds with direct release links, archive sizes and SHA-256 checksums. Release tags are namespaced per game using `<game>-server-v<version>` (for example `frontier-td-server-v0.1.0`).

## Notes

- Download links point at release assets. Server archives are zipped — extract the executable before running it.
- Windows builds are unsigned (SmartScreen may warn on first run). macOS builds are ad-hoc signed; if Gatekeeper quarantines a downloaded archive, run `xattr -dr com.apple.quarantine <extracted-file>`.
- Compiled binaries are provided for running the games and servers. Source code is proprietary; all rights reserved.
