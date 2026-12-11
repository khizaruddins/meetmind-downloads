# MeetMind Desktop downloads

MeetMind records, captures and organises your meetings and screen content.
This repository hosts the official desktop installers. Builds are produced by
CI from [meetmind-desktop](https://github.com/khizaruddins/meetmind-desktop)
and attached to [Releases](https://github.com/khizaruddins/meetmind-downloads/releases).

## Download the latest version

### macOS

| Mac | Download |
|---|---|
| 🍎 Apple Silicon (M1, M2, M3, M4 and later) | [meetmind-macos-arm64.zip](https://github.com/user-attachments/files/36212142/meetmind-macos-arm64.zip) |
| 🍎 Intel | [meetmind-macos-x64.zip](https://github.com/user-attachments/files/36212176/meetmind-macos-x64.zip) |

Not sure which Mac you have? Open  → **About This Mac**: "Chip: Apple M…" means
Apple Silicon, "Processor: Intel…" means Intel. Each zip contains the `.dmg` installer.

Older versions are on the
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

Signed Windows installers and notarized macOS apps don't show an "unknown
publisher" warning. The current macOS build is not notarized yet (see Install).

## Install

**Windows:** run the `.exe` and follow the installer.

**macOS:** unzip the download, open the `.dmg` and drag **MeetMind** into Applications.
The current macOS build is not notarized yet, so the first time you open it macOS
says it can't verify the developer: go to System Settings → Privacy & Security and
click **Open Anyway**. Then allow Screen Recording and Microphone access there.

**Debian/Ubuntu:** `sudo apt install ./MeetMind-Linux-amd64.deb`

**AppImage:** `chmod +x MeetMind-Linux-x86_64.AppImage && ./MeetMind-Linux-x86_64.AppImage`

## Browser extension

Automatic Google Meet detection needs the MeetMind extension for Chrome or Edge.
The desktop app registers itself with the browser when it starts, so install the
app first, then the extension.

## Problems

Report issues in this repository's **Issues** tab and include your OS, the MeetMind
version and what you were doing.
