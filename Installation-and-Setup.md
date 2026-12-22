**English** · [Español](Installation-and-Setup-es)

# Installation & Setup

## System Requirements

| Requirement | Minimum |
|---|---|
| **Operating system** | Windows 10 (64-bit) or later |
| **Architecture** | x64 |
| **Processor** | Dual-core 2 GHz or equivalent |
| **Memory** | 2 GB |
| **Disk space** | ~150 MB |
| **Runtime** | None (self-contained build) |
| **Privileges** | Standard user |

---

## Install

1. Download the latest installer from [Releases](https://github.com/CyberGems/CyberPDF/releases/latest).
2. Run `CyberPDF-Setup-{version}.exe`. It needs no administrator rights and offers to set CyberPDF as your default PDF reader (checked by default).
3. Launch CyberPDF. The published build is self-contained, so no .NET runtime is needed.

---

## Portable build

Download `CyberPDF-v{version}-Portable-win-x64.zip`, extract it to any folder and run `CyberPDF.exe`. The publish ships an empty `portable.marker` file: settings, highlights and logs are stored beside the executable, so the folder travels on a USB drive. Delete that file (or use the installer) for a per-user install, where data lives in `%LOCALAPPDATA%\CyberPDF`.

---

## Windows SmartScreen

Windows may warn the first time you run the installer because the app is not code-signed yet. This is expected for an unsigned hobby app. Verify the SHA-256 checksum in the release notes, inspect the public source if you want, and see the [code signing policy](https://github.com/CyberGems/.github/blob/main/CODE_SIGNING.md). When Smart App Control is on, Windows refuses unsigned programs.

---

## First run

On the first launch, CyberPDF opens a three-step welcome guide:

1. **Welcome**: choose one of the six interface languages, the theme and the accent tint (ten tints sharing one card)
2. **Setup**: set CyberPDF as the default PDF reader, and choose whether to restore the previous session and remember the page and zoom of each document
3. **Ready**: quick tips for tabs and text search (`Ctrl+F`), highlights and bookmarks, and the background tray

Use **Skip**, the close button or `Esc` to finish early; existing profiles skip the guide automatically. Every choice can be changed later in Settings (`Ctrl+,`), whose header search field (`Ctrl+F`) finds options by name, description, section or label. To reopen the guide, use **Settings → General → Welcome guide → Show welcome guide**.

After setup, open a PDF with `Ctrl+O`, drag it into the window or pass a path on the command line.
