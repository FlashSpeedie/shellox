<img src="docs/images/icon.png" width="88" alt="Shellox icon">

# Shellox

A fast terminal that draws with your graphics card.

> **Based on [Alacritty](https://github.com/alacritty/alacritty) by Joe Wilm, Christian Duerr and contributors** (Apache-2.0 or MIT). They wrote almost all of this code. Shellox is a rebranded copy with its own name, icon, colours and settings file. See [NOTICE.md](NOTICE.md).

![Shellox with coloured output](docs/images/main.png)

![Searching the scrollback](docs/images/search.png)

## What it does

- Runs PowerShell, Command Prompt, WSL or any other shell
- Search old output with `Ctrl+Shift+F`
- Bigger or smaller text with `Ctrl` and `+` or `-`
- Keyboard-only selection (vi mode) with `Ctrl+Shift+Space`
- Settings reload as soon as you save the file

## Install on Windows

Download `shellox-windows-x64.zip` from [Releases](https://github.com/FlashSpeedie/shellox/releases), unzip it and run `shellox.exe`. It is not code-signed, so Windows may warn you the first time. Needs Windows 10 (1809) or newer and OpenGL.

Settings go in `%APPDATA%\shellox\shellox.toml`. You have to create it yourself:

```toml
[font]
size = 13

[terminal.shell]
program = "powershell.exe"
args = ["-NoLogo"]
```

Every option is listed in [extra/man/shellox.5.scd](extra/man/shellox.5.scd).

## Build it yourself

You need [Rust](https://rustup.rs) and, on Windows, the Visual Studio C++ build tools.

```
git clone https://github.com/FlashSpeedie/shellox
cd shellox
cargo build --release
cargo test --workspace
```

## Honest limits

- No tabs and no split panes. Alacritty leaves those out on purpose, and so does Shellox.
- Settings are a text file. There is no settings window.
- Only tested on Windows 11. The Linux and macOS code is still here, but was not tried.
- `shellox -e` joins its arguments without quotes, so a path with spaces needs its own quotes.

## Licence

Apache-2.0 or MIT, the same as the original. See [LICENSE-APACHE](LICENSE-APACHE) and [LICENSE-MIT](LICENSE-MIT).
