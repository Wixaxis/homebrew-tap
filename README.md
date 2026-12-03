# Lepik for macOS

Lepik is an agent-operated CAD workspace for making printable parts.
These preview builds require an Apple Silicon Mac.

## Install with Homebrew

```sh
brew install --cask wixaxis/tap/lepik
```

Open Lepik from Applications or run `lepik --help` in your terminal.
Use **Check for Updates** in Lepik, or run
`brew upgrade --cask --greedy wixaxis/tap/lepik` to update through Homebrew.

## Direct download

Download the `-arm64.zip` asset from the [latest release](https://github.com/Wixaxis/homebrew-tap/releases/latest).
Unzip it, move Lepik to Applications, and use **Check for Updates** inside
Lepik for future releases.

Starting with 0.2.2, releases are signed with Developer ID and notarized by Apple.

Each release includes the OCCT source and materials for relinking the
bundled geometry helper. The app includes third-party notices.
