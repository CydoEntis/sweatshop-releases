# Sweatshop

Downloads for Sweatshop, a desktop app for rage prompting Claude Code and Codex. The source code
is private; this repository only holds the installers.

## Install

Open [the latest release](https://github.com/CydoEntis/sweatshop-releases/releases/latest) and
download the file for your system:

| System | File |
| --- | --- |
| Windows 10 and 11 (64-bit) | `Sweatshop_<version>_x64-setup.exe` |
| Linux, any distribution | `Sweatshop_<version>_amd64.AppImage` (make it executable, then run it) |
| Debian, Ubuntu | `Sweatshop_<version>_amd64.deb` |

Windows warns "Windows protected your PC" the first time, because the installer isn't signed
with a paid certificate. Click **More info**, then **Run anyway**.

Sweatshop needs Claude Code (`claude`) or Codex (`codex`) installed and logged in.

## Updates

Sweatshop checks for updates itself and installs one when you click it (Settings → General →
Updates). Every update is checked against Sweatshop's signing key before it installs.

- **Stable:** the [latest release](https://github.com/CydoEntis/sweatshop-releases/releases/latest).
- **Nightly:** the [`nightly`](https://github.com/CydoEntis/sweatshop-releases/releases/tag/nightly)
  pre-release, rebuilt each night when something changed. Newer, less tested.
