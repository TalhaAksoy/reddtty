<p align="center">
  <img src="assets/reddtty-logo.png" alt="ReddTTY logo" width="220">
</p>

# ReddTTY

[![Build](https://github.com/TalhaAksoy/reddtty/actions/workflows/build.yml/badge.svg)](https://github.com/TalhaAksoy/reddtty/actions/workflows/build.yml)
[![Release](https://img.shields.io/github/v/release/TalhaAksoy/reddtty?display_name=tag&sort=semver)](https://github.com/TalhaAksoy/reddtty/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## TL;DR

A keyboard-first Reddit reader for the terminal, written in Rust with
[Ratatui](https://ratatui.rs).

- Feeds, post detail, nested comments and an image viewer (Kitty, iTerm2, Sixel, half-blocks)
- Sources: Redlib, Old Reddit HTML, Reddit OAuth or offline demo data
- Local bookmarks, read state and filters; nothing is written to Reddit
- Command palette, mouse support, 8 themes

Press `?` inside the app for all keys, or see [`docs/KEYBINDINGS.md`](docs/KEYBINDINGS.md).

> Not affiliated with Reddit. This project was built with AI assistance.

## Screenshots

![Feed](assets/screenshots/feed.png)

![Post detail and comments](assets/screenshots/post.png)

![Catppuccin Mocha theme](assets/screenshots/theme-mocha.png)

## Install

**Prebuilt binary** from
[Releases](https://github.com/TalhaAksoy/reddtty/releases/latest):

| Platform | File |
|---|---|
| Linux x86_64 (glibc) | `reddtty-linux-x86_64.tar.gz` |
| Linux x86_64 (static, any distro) | `reddtty-linux-x86_64-musl.tar.gz` |
| Linux ARM64 | `reddtty-linux-aarch64.tar.gz` |
| macOS Apple Silicon | `reddtty-darwin-arm64.tar.gz` |
| macOS Intel | `reddtty-darwin-x86_64.tar.gz` |

```bash
tar -xzf reddtty-linux-x86_64.tar.gz
cd reddtty-linux-x86_64
sudo install -m 0755 reddtty /usr/local/bin/reddtty
```

On macOS, if Gatekeeper blocks it: `xattr -d com.apple.quarantine ./reddtty`

**From source** (Rust 1.89+):

```bash
git clone https://github.com/TalhaAksoy/reddtty.git
cd reddtty
cargo install --path .
```

Try it without any setup:

```bash
reddtty --demo
```

## Configuration

On first launch, `reddtty` opens a picker with ready-made configs from
[`configs/`](configs/). You can change it later in the app with `S` (Settings),
no restart needed. Or install one from the repo:

```bash
make configs                              # choose interactively
make configs CONFIG=redlib-zanity.toml    # or pick one directly
```

The config lives at `~/.config/reddtty/config.toml`
(Windows: `%APPDATA%\reddtty\config.toml`). A minimal Redlib setup:

```toml
[general]
theme = "dark"          # dark | light | latte | frappe | macchiato | mocha | high-contrast | mono

[images]
protocol = "auto"       # auto | kitty | iterm2 | sixel | halfblocks | disabled

[provider]
type = "redlib"         # demo | redlib | old-reddit | reddit

[provider.html]
redlib_instance = "https://redlib.zanity.net"
allow_network = true    # HTML sources are off by default
```

Bookmarks, read state and filters are kept in `library.toml` next to the config.
For OAuth and source details see [`docs/API_ACCESS.md`](docs/API_ACCESS.md).

## License

MIT
