<h1 align="center">
  <img align="top" width="44" src="https://raw.githubusercontent.com/TerminusDeus/dezor-linux-release/refs/heads/main/assets/logo44.png">
  <span>Dezor Linux Releases</span>
</h1>


<p align="center">
  <a href="https://github.com/TerminusDeus/dezor-linux-release/releases/latest" target="_blank"><img alt="release" src="https://img.shields.io/github/v/release/TerminusDeus/dezor-linux-release?label=release&labelColor=%231e1e2e&color=%2300D4AA"></a>
  <span> </span>
  <a href="https://github.com/TerminusDeus/dezor-linux-release/actions/workflows/release.yml" target="_blank"><img alt="downloads" src="https://img.shields.io/github/actions/workflow/status/TerminusDeus/dezor-linux-release/release.yml?branch=main&labelColor=%231e1e2e&color=%2300D4AA"></a>
  <span> </span>
</p>

## Overview

GitHub Action to fetch the latest **Dezor** Linux `x86_64` AppImage build and create a release.

## Why?

Dezor on Linux:
- ❌ Doesn't auto-update
- ❌ Doesn't provide a fixed versioned download URL
- ✅ Has a direct download link for each Linux `x86_64` AppImage release

This makes it hard for Linux users to keep Dezor up to date, so this action solves that by:
- Fetching the latest version from the AUR `dezor` package metadata
- Checking if that version already exists as a GitHub release
- If not, validating the download endpoint, downloading the AppImage, generating a SHA256 checksum, and publishing a release

Linux users can then update via GitHub releases, scripts, or AppImage managers using a consistent URL.

## Available Downloads

Each release includes:
- **x86_64 (AMD/Intel AppImage)**: `Dezor-<VERSION>-x86_64.AppImage`
- **SHA256 checksum**: `Dezor-<VERSION>-x86_64.AppImage.sha256`

> Only Linux `x86_64` AppImage builds are published. ARM64 and ARMv7 are not supported.

## Install with `bin`

Install and track the latest Dezor AppImage via the [`bin`](https://github.com/marcosnils/bin) CLI:

```bash
bin install -a https://github.com/TerminusDeus/dezor-linux-release
```

## Setup Auto Updates with Gear Lever

To automate updates for your Dezor AppImage on Linux, use [Gear Lever](https://github.com/mijorus/gearlever). It supports update sources like GitHub releases and static URLs.

- **x86_64 (AppImage)**
  ```
  https://github.com/TerminusDeus/dezor-linux-release/releases/download/*/Dezor-*-x86_64.AppImage
  ```

This URL will allow automatic fetching of the latest releases. For more detailed instructions, refer to the [update guide](https://mijorus.it/posts/gearlever/update-url-info/).

## Linux Runtime Notes

- The AppImage is `x86_64` only.
- AppImage support requires `libfuse2` on many distributions (e.g. `sudo apt install libfuse2`).
- If FUSE is unavailable, run it with `--appimage-extract-and-run`.
- If you encounter sandbox issues on some distributions, launch with `--no-sandbox`.

## 📅 Release Status
- **⏳ Last Released On**: 2026-12-28 09:23:12 UTC
- **🔄 Last Run**: 2026-12-30 23:24:23 UTC
