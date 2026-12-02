<p align="center">
  <a href="https://irori.app"><img src="banner.png" alt="Irori: every game you own, around one fire" width="840"></a>
</p>

An *irori* (囲炉裏) is the sunken hearth of a Japanese house, where everyone gathers. Irori is a native Rust game launcher rendered with GPUI for Linux, macOS, and Windows. It brings together Epic Games, GOG, Amazon Games, ZOOM Platform, itch.io, Steam, Battle.net, EA app, Ubisoft Connect, Rockstar Games Launcher, Microsoft Store, PC Recompilations, emulators, eXo collections, and added games in one library without shipping an embedded browser.

<p align="center">
  <a href="https://irori.app"><b>Website</b></a> ·
  <a href="https://github.com/irori-app/irori#download"><b>Download</b></a> ·
  <a href="https://github.com/irori-app/irori"><b>Source</b></a> ·
  <a href="https://discord.gg/SxqY7ExZxY"><b>Discord</b></a> ·
  <a href="https://github.com/irori-app/irori/blob/main/docs/FEATURES.md"><b>Full Features</b></a> ·
  <a href="https://github.com/irori-app/irori/issues"><b>Report a problem</b></a>
</p>

<picture>
  <source media="(prefers-color-scheme: light)" srcset="library-light.webp">
  <img src="library-dark.webp" alt="Irori library showing games across stores, collection tabs, and pinned sidebar groups">
</picture>

## Quick install

Linux (auto-detects `apt`, `dnf`, `zypper`, and `pacman`, or installs to `~/.local` on SteamOS, Bazzite, Fedora Atomic, and NixOS):

```bash
curl -fsSL https://packages.irori.app/install.sh | sh
```

Direct downloads: [Linux AppImage](https://packages.irori.app/download/linux-appimage/) · [Linux Flatpak](https://packages.irori.app/download/linux-flatpak/) · [Windows Setup](https://packages.irori.app/download/windows-setup/) · [Windows Portable](https://packages.irori.app/download/windows-portable/) · [macOS Apple silicon](https://packages.irori.app/download/macos-arm64/) · [macOS Intel](https://packages.irori.app/download/macos-x86_64/) · [All packages and checksums](https://github.com/irori-app/irori#download)

## Join the community

Get setup help, share your library, test nightlies and suggest features on the [Irori Discord](https://discord.gg/SxqY7ExZxY), or follow [@irorilauncher on X](https://x.com/irorilauncher) for release news.

## What Irori includes

- Native Rust protocols for Epic Games, GOG, and Amazon Games with cloud saves, delta updates, repair, and checkpointed downloads, plus direct HTTPS and BitTorrent downloads with live speed and peer progress.
- Per-game Wine, Proton, umu, DXVK, and VKD3D-Proton management on Linux, alongside Wine, CrossOver, and Game Porting Toolkit on macOS.
- A dedicated PC Recompilations library to install, update, and launch native N64, GameCube, PS1, and Xbox 360 recompilation projects.
- Built-in News and Deals views with curated feeds, custom RSS and Atom sources, inline YouTube previews, and cross-store price tracking with wishlist alerts.
- A visual MangoHud editor, one-click OptiScaler, ReShade, RenoDX, and Special K controls, and one-click Ludusavi save backups and restores.
- Emulator setup for RetroArch, DuckStation, PCSX2, Dolphin, PPSSPP, Flathub emulators, and eXo collections, checking local BIOS files without downloading copyrighted files.
- Controller-first Big Picture mode with 7 themes, an on-screen keyboard, 17-button remapping, and automatic launch inside Steam Deck Game Mode.
- One-click library import from Heroic, Lutris, Bottles, Faugus, and Playnite, with zero telemetry, analytics, or remote crash reports.

Irori is free software under the GPL-3.0. It is developed independently and is not affiliated with any of the stores it supports.
