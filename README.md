# Homebrew Tap for MOBA TUI

Official Homebrew tap for [MOBA TUI](https://github.com/Eion21/mobatui) — League of Legends and Deadlock builds, runes, and stats in your terminal.

## Install

```bash
brew install --cask eion21/tap/mobatui
```

## Upgrade

```bash
brew upgrade --cask mobatui
```

## Uninstall

```bash
brew uninstall --cask mobatui
```

## macOS first run

Release binaries are not signed or notarized by Apple, so macOS will show a Gatekeeper warning the first time you run `mobatui`. Allow it once from *System Settings → Privacy & Security → "Open Anyway"*. Disabling Gatekeeper is not required.

---

Cask manifests under `Casks/` are maintained via GoReleaser from published releases of [`Eion21/mobatui`](https://github.com/Eion21/mobatui).
