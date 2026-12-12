# Packaging

Ayame's GitHub Releases remain the source of truth. Package manager manifests
should point at those release assets and their checksums.

## Scoop

This repository can be used directly as a Scoop bucket:

```powershell
scoop bucket add ayame-editor https://github.com/ayame-editor/ayame-editor
scoop install ayame
scoop update ayame
```

The manifest is [bucket/ayame.json](https://github.com/ayame-editor/ayame-editor/blob/main/bucket/ayame.json).
For a dedicated bucket later, copy it into `ayame-editor/scoop-bucket`.

## Homebrew

Homebrew tap files are staged under `packaging/homebrew/`:

- `Casks/ayame.rb` installs the macOS `Ayame.app`.
- `Formula/ayame.rb` installs the `ayame` CLI on macOS and Linux.

Publish them from a tap repository such as `ayame-editor/homebrew-tap`:

```sh
mkdir -p Casks Formula
cp /path/to/ayame-editor/packaging/homebrew/Casks/ayame.rb Casks/
cp /path/to/ayame-editor/packaging/homebrew/Formula/ayame.rb Formula/
```

Expected user commands after publishing:

```sh
brew install --cask ayame-editor/tap/ayame
brew install ayame-editor/tap/ayame
brew upgrade ayame
```


## Soar (Linux)

[Soar](https://soar.qaidvoid.dev/) installs the Linux release binary straight
from GitHub Releases, so this repository carries no recipe for it. Replace
`<version>` with a release such as `0.10.3`:

```sh
soar add https://github.com/ayame-editor/ayame-editor/releases/download/v<version>/ayame-v<version>-linux-x86_64 --name ayame
soar update ayame
```

Soar remembers the release URL and treats the project's newest GitHub release
as the update source. Set `GITHUB_TOKEN` if the unauthenticated rate limit
(60 requests an hour) gets in the way.

## Winget (Windows)

`packaging/winget/` holds the three-file manifest for
[`microsoft/winget-pkgs`](https://github.com/microsoft/winget-pkgs) (identifier
`AyameEditor.Ayame`, a `portable` install of the release `.exe` that depends on
the WebView2 runtime). `cargo xtask release` keeps it on the latest release
together with the Scoop and Homebrew manifests.

Publishing is a pull request to `winget-pkgs` from your own fork, so it is not
automated here. `winget` and `wingetcreate` run on Windows only.

First submission (the package does not exist in `winget-pkgs` yet), from a
Windows shell at the repository root:

```powershell
winget validate --manifest packaging\winget
wingetcreate submit packaging\winget
```

`wingetcreate submit` asks you to sign in to GitHub, forks `winget-pkgs`, and
opens the pull request. Without Windows, copy the three files to
`manifests/a/AyameEditor/Ayame/<version>/` in your own fork and open the PR by
hand. Moderators review the first submission manually, and the pipeline
installs the package in a sandbox, so expect a few days.

Later versions use `wingetcreate update`, which rewrites the manifest from the
new release:

```powershell
wingetcreate update AyameEditor.Ayame --version <version> `
  --urls https://github.com/ayame-editor/ayame-editor/releases/download/v<version>/ayame-v<version>-windows-x86_64.exe `
  --submit
```

The manifest passes the official JSON schemas (1.28.0) but has not been run
through `winget validate` yet. Once published, users run `winget install
AyameEditor.Ayame` and `winget upgrade AyameEditor.Ayame`.

## Verifying a build

Releases are not code-signed, but the release workflow attaches a GitHub build
provenance attestation to each binary (the Linux executable and the macOS and
Windows archives). It proves the file was built by this repository's release
workflow from the tagged commit. With the GitHub CLI:

```sh
gh attestation verify ayame-v<version>-linux-x86_64 --repo ayame-editor/ayame-editor
```

Attestations start with the first release made after v0.10.3.

## Keeping the manifests current

The Scoop manifest, Homebrew formula and cask pin a version and the checksums
of that release's assets, so they can only be written after the Release
workflow has published them. `cargo xtask release` does this itself once the
workflow succeeds: it rewrites the three files from the release's
`SHA256SUMS`, commits `chore(packaging): install vX.Y.Z` and pushes it. To redo
or repair it by hand:

```sh
cargo xtask packaging --tag vX.Y.Z   # defaults to the workspace version
```

## Self-Update Policy

`ayame update` is for standalone installs. If Ayame detects a package-manager
install, it refuses to modify it and points users at the manager-native command:

- Homebrew: `brew upgrade ayame`
- Scoop: `scoop update ayame`
- Nix: update through the Nix profile or flake that provides Ayame

The same rule applies to `ayame remove`: package-manager installs should be
removed with `brew uninstall`, `scoop uninstall`, or Nix.

Source builds include self-update support by default. A server-only deployment
can omit the TLS, checksum, and archive stack:

```sh
cargo build --release --locked -p ayame-cli --no-default-features
```

In that build, `ayame update` and `ayame remove` remain recognizable commands
but explain that package-manager management or a rebuild with
`--features self-update` is required.

## Release Signing

`ayame update` walks a chain of three: an Ed25519 signature vouches for the
`.sha256` checksum file, the checksum vouches for the artifact, and only then
is anything installed. Without the signature the checksum proves nothing —
whoever can replace a release asset can replace its checksum too.

The key pair is generated once and lives in two places:

```sh
cargo xtask keygen
```

- the **private** half becomes the `AYAME_UPDATE_SIGNING_KEY` repository
  secret, used only by the release workflow's signing step
- the **public** half becomes the `AYAME_UPDATE_PUBKEY` repository variable,
  which is baked into release builds at compile time

Both must be set together, and the release workflow refuses either half alone:
a public key without the secret ships builds that refuse every update, and a
secret without the public key ships signatures no build verifies. The second
case prints the value to configure, since a public key is safe to log — or run
it locally:

```sh
AYAME_UPDATE_SIGNING_KEY=... cargo xtask pubkey
```

Beyond that, `cargo xtask sign` refuses if the two halves do not match, and a
malformed `AYAME_UPDATE_PUBKEY` fails the build rather than the update.

A build with no `AYAME_UPDATE_PUBKEY` — a local build, or a fork's — keeps the
previous checksum-only behaviour and says so when it updates. A build *with*
the key installs signed releases only: a missing or unmatched `.sha256.sig` is
a hard failure, never a fallback.

To rotate, run `cargo xtask keygen` again and update both settings. Keep the
old key working until every shipped build that trusts it has been superseded.

Releases published before signing existed carry no `.sha256.sig`, so a signed
build refuses them. That includes `--version`: rolling a v0.10.0 or later build
back to v0.9.0 or earlier with `ayame update --version v0.9.0` exits non-zero
with "release v0.9.0 is not signed" and installs nothing. This is the policy
working, not a bug — there is deliberately no flag to bypass it, because a flag
that installs unverified artifacts is the thing the signature is there to
prevent. Roll back by downloading that release's artifact by hand.
