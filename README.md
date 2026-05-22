# homebrew-yarm

Homebrew tap for [yarm](https://github.com/M4cs/yarm) — uniform window corner radius for macOS Tahoe.

## Install

Until a tagged release exists, install from `main`:

```sh
brew tap M4cs/yarm
brew install --HEAD yarm
yarm install && yarm start
```

Once `v0.1.0` is tagged in the main repo, `brew install yarm` (without `--HEAD`) will work too.

## Requirements

- macOS **Tahoe** (26.x) on **Apple Silicon**
- **SIP disabled** (`csrutil disable` from Recovery)
- Xcode Command Line Tools and a Rust toolchain (`rustup`)

⚠️ **yarm injects an unsigned dylib into every GUI app you launch.** Read [the main README](https://github.com/M4cs/yarm#readme) before installing — there are real failure modes (crash loops, memory leaks under heavy load) and the recovery path is `launchctl unsetenv DYLD_INSERT_LIBRARIES`.

## Upgrading

```sh
brew update
brew upgrade yarm
```

## Updating this formula

This repo is the brew-facing copy. The canonical Formula lives in [M4cs/yarm](https://github.com/M4cs/yarm/blob/main/Formula/yarm.rb). On a new release:

1. In the main repo: `git tag vX.Y.Z && git push --tags`. CI builds a release tarball and prints an updated `url` / `sha256` / `version` stanza.
2. Paste those three lines into `Formula/yarm.rb` here (uncomment if first release).
3. `git commit -am "yarm vX.Y.Z" && git push`.
