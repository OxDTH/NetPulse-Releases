<p align="center">
  <img src="source.svg" alt="NetPulse Logo" width="96" height="96">
</p>

<h1 align="center">NetPulse</h1>

<p align="center">
  Lightweight desktop network monitor for tracking live download/upload speeds, per-app bandwidth, and historical data usage.
</p>

## Download

Grab the latest installer from the [Releases](https://github.com/OxDTH/NetPulse-Releases/releases/latest) page.

| Platform                                 | Requirements    | Status / Installer                 |
| ---------------------------------------- | --------------- | ---------------------------------- |
| **macOS** (Apple Silicon)                | macOS 11.0+     | `NetPulse_<version>_aarch64.dmg`   |
| **Windows** (x64)                        | Windows 10 / 11 | `NetPulse_<version>_x64-setup.exe` |
| **macOS** (Intel)                        | Coming soon     | Work in progress                   |
| **Linux** (Ubuntu, Debian, Fedora, etc.) | Coming soon     | Work in progress                   |

### Install

- **macOS:** Open the `.dmg` file and drag **NetPulse** into your **Applications** folder.
- **Windows:** Run the `-setup.exe` installer and follow the prompts.

## Screenshots

| Usage History                                    | Settings                                           |
| ------------------------------------------------ | -------------------------------------------------- |
| ![NetPulse History tab](screenshots/history.png) | ![NetPulse Settings tab](screenshots/settings.png) |

<p align="center">
  <img alt="NetPulse Mini Widget" src="screenshots/widget.png" width="250">
</p>

## Features

- **Live Monitoring:** Real-time download/upload speeds, full-width sparkline graph, session total, and active adapter status.
- **Per-App Breakdown:** Live bandwidth and session totals per application with native app icons.
- **Usage History:** Daily and monthly usage charts with Today, 7 / 30 / 90 days, This Month, All Time, custom date picker, and app search.
- **Tray & Mini Widget:** Optional live speed readout in the menu bar or system tray and a compact floating mini widget.
- **Themes & Units:** System, Light, and Dark themes with a quick header toggle, plus selectable data units (`Auto`, `TB`, `GB`, `MB`, `B`).
- **Controls:** Manual or automatic network adapter selection, launch at sign-in, and one-click usage data reset.
- **Auto-Updates:** Signed in-app updates fetched directly from this repository.

## Updating

NetPulse checks for updates automatically from the latest release. You can also check manually under **Settings → About → Check for updates**.

## Coming Soon

- **Linux support** across popular distributions such as Ubuntu, Debian, Fedora, and more (work in progress)
- **macOS Intel builds** (work in progress)
- More improvements and features in future updates

## Release Artifacts

Each release includes:

- `NetPulse_<version>_aarch64.dmg` — macOS installer
- `NetPulse_<version>_x64-setup.exe` — Windows NSIS installer
- `NetPulse.app.tar.gz` — macOS auto-updater archive
- `latest.json` — Signed update manifest
