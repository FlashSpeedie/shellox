# Credits

Shellox is a modified copy of **Alacritty** by Joe Wilm, Christian Duerr and the Alacritty project contributors.

- Original project: https://github.com/alacritty/alacritty
- Version used: v0.17.0 (commit 94e7c887)
- Licence: Apache-2.0 or MIT, as in the original. Both files are kept here unchanged.

What was changed for Shellox (January 2027):

- The program crate `alacritty` became `shellox`: new name, icon, window title, settings path and `SHELLOX_` environment variables.
- New default colours.
- macOS, Linux packaging and installer files were removed, because they were not tested.
- The library crates (`alacritty_terminal`, `alacritty_config`, `alacritty_config_derive`) and the terminfo entry keep their original names.
- The original README and changelog are kept in `docs/`.

The original authors did not make and do not endorse Shellox. Please do not send them Shellox bug reports.
