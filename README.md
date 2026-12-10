# MeetMind Desktop downloads

MeetMind records, captures and organises your meetings and screen content.
This repository hosts the official desktop installers. Builds are produced by
CI from [meetmind-desktop](https://github.com/khizaruddins/meetmind-desktop)
and attached to [Releases](https://github.com/khizaruddins/meetmind-downloads/releases).

## Download the latest version

| Platform | Download |
|---|---|
| 🪟 Windows 10/11 (x64) | [MeetMind-Windows-x64-Setup.exe](https://github.com/khizaruddins/meetmind-downloads/releases/latest/download/MeetMind-Windows-x64-Setup.exe) |
| 🍎 macOS, Apple Silicon (M1 and later) | [MeetMind-macOS-arm64.dmg](https://github.com/khizaruddins/meetmind-downloads/releases/latest/download/MeetMind-macOS-arm64.dmg) |
| 🍎 macOS, Intel | [MeetMind-macOS-x64.dmg](https://github.com/khizaruddins/meetmind-downloads/releases/latest/download/MeetMind-macOS-x64.dmg) |
| 🐧 Linux, Debian/Ubuntu 22.04 | [MeetMind-Linux-amd64.deb](https://github.com/khizaruddins/meetmind-downloads/releases/latest/download/MeetMind-Linux-amd64.deb) |
| 🐧 Linux, any distro | [MeetMind-Linux-x86_64.AppImage](https://github.com/khizaruddins/meetmind-downloads/releases/latest/download/MeetMind-Linux-x86_64.AppImage) |

These links always point at the newest published release. Older versions are on the
[Releases page](https://github.com/khizaruddins/meetmind-downloads/releases).

Installed apps update themselves: MeetMind checks for a new version at start-up and
offers to install it.

## Verify your download

Each release includes `SHA256SUMS.txt`.

```sh
# macOS / Linux
shasum -a 256 -c SHA256SUMS.txt --ignore-missing

# Windows (PowerShell)
Get-FileHash .\MeetMind-Windows-x64-Setup.exe -Algorithm SHA256
```

Compare the printed hash with the line for your file in `SHA256SUMS.txt`.

Windows installers are signed, and macOS apps are signed with a Developer ID and
notarized by Apple, so neither should show an "unknown publisher" warning. If you
see one, don't run the file, and report it in Issues.

## Install

**Windows:** run the `.exe` and follow the installer.

**macOS:** open the `.dmg` and drag **MeetMind** into Applications. On first use,
allow Screen Recording and Microphone access in System Settings → Privacy & Security.

**Debian/Ubuntu:** `sudo apt install ./MeetMind-Linux-amd64.deb`

**AppImage:** `chmod +x MeetMind-Linux-x86_64.AppImage && ./MeetMind-Linux-x86_64.AppImage`

## Browser extension

Automatic Google Meet detection needs the MeetMind extension for Chrome or Edge.
The desktop app registers itself with the browser when it starts, so install the
app first, then the extension.

## Problems

Report issues in this repository's **Issues** tab and include your OS, the MeetMind
version (Settings → About) and what you were doing.
