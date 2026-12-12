<!-- i18n: language-switcher -->
[English](README.md) | [日本語](README.ja.md)

# Ayame Editor

*日本語版: [README.ja.md](README.ja.md)*

A fast desktop text editor for huge files.

Runs on macOS, Windows, and Linux.

## Features

- View, search, and edit huge files without loading the whole file into memory.
- Supports UTF-8, UTF-16LE/BE (with or without a BOM), Shift_JIS, EUC-JP,
  ISO-2022-JP, and ASCII.
- Run search, replace, sort, folder grep, and file splitting from the GUI.
- Use CLI commands such as `stat`, `head`, `tail`, `line`, `lines`, `search`,
  `sort`, `replace`, `case`, `grep-lines`, `split`, `group`, `top`, `distinct`,
  `gen`, `serve`, `gui`, `cache`, `update`, and `remove`.
- Includes tabs, rectangular selection, multi-cursor editing, and tail-follow mode.
- Customizable themes, fonts, wrapping, whitespace display, and key bindings.

## Install

Download the build for your OS from the
[latest release](https://github.com/ayame-editor/ayame-editor/releases/latest).

- macOS: `Ayame.app`
- Windows: `ayame-*.exe`
- Linux: single executable

You can also install from the terminal.

Scoop users can install from this repository bucket:

```powershell
scoop bucket add ayame-editor https://github.com/ayame-editor/ayame-editor
scoop install ayame
```

macOS:

```sh
curl -fsSL https://raw.githubusercontent.com/ayame-editor/ayame-editor/main/scripts/install.sh | sh
```

Windows (PowerShell):

```powershell
pwsh -NoProfile -Command "irm https://raw.githubusercontent.com/ayame-editor/ayame-editor/main/scripts/install.ps1 | iex"
```

Linux:

```sh
curl -fsSL https://raw.githubusercontent.com/ayame-editor/ayame-editor/main/scripts/install.sh | sh
```

Update later with `ayame update`. Remove a standalone install with
`ayame remove --yes`. Nix-managed binaries should be updated or removed through
Nix instead of self-modifying `/nix/store`.

Homebrew tap templates are in `packaging/homebrew/` for publishing
`brew install --cask ayame-editor/tap/ayame` and `brew install ayame-editor/tap/ayame`.

## Sister Project

[ayame-diff](https://github.com/ayame-editor/ayame-diff) handles text, sorted-text,
CSV/TSV, directory, archive, binary, and three-way comparisons from its CLI or
GUI. Use Ayame Editor to open and edit huge files, and ayame-diff to compare them.

## More

The docs site includes the user guide, full CLI reference, architecture notes,
default shortcuts, install notes, build steps, and Linux runtime packages:
[docs site](https://ayame-editor.github.io/ayame-editor/).
Project participation is governed by the [Code of Conduct](CODE_OF_CONDUCT.md).

For files where a single wrong byte is unacceptable, see the
[data integrity guarantees](docs/DATA_INTEGRITY.md) — the correctness promises
(byte-exact save, crash recovery, encoding round-trips) and the tests that
verify each one.

## Release verification

Releases are not code-signed, so Windows SmartScreen or macOS Gatekeeper may
warn on first run. Verify downloads with the `.sha256` files or `SHA256SUMS`
published with each release; releases made after v0.10.3 also carry a GitHub
build attestation (`gh attestation verify`, see
[docs/PACKAGING.md](docs/PACKAGING.md#verifying-a-build)).

Ayame does not upload opened document contents or telemetry. Its optional and
configured network behavior, including GitHub release checks and downloads, is
documented in the [privacy policy](PRIVACY.md).

## License

0BSD. You can use, copy, modify, and distribute this project for almost any purpose.
