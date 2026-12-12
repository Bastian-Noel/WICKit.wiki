<p align="center">
  <img src="https://raw.githubusercontent.com/Bastian-Noel/WICKit/main/assets/readme/banner.png" alt="WICKit banner">
</p>

# WICKit

**Native Windows support for the image formats Windows does not open.** WICKit adds WIC decoders, so that HEIC/AVIF,
WebP, JPEG XL, camera RAW, OpenEXR, PSD, SVG, TGA and many more show up as **thumbnails and metadata in File Explorer**
and open in **Photos, Paint, Office** and any other WIC-based application. It never replaces what Windows already
handles well (JPEG, PNG…): every format it adds is optional, and uninstalling restores the registry exactly as it was.

> [!NOTE]
> **Version 0.3.0, pre-release.** Decoders for 36 image formats are written and tested (unit, end-to-end, fuzzing,
> Windows Sandbox). Explorer thumbnails still need broader validation on real machines, and video thumbnails are not
> written yet. See [Project Status](Project-Status).

<p align="center">
  <img src="https://raw.githubusercontent.com/Bastian-Noel/WICKit/main/assets/readme/status.svg" alt="WICKit status">
</p>

## Where to go

| | Page | What you find there |
|---|---|---|
| 🚀 **Get started** | [Installation](Installation) | Download, first-run wizard, silent install, update, uninstall |
| | [Using the App](Using-the-App) | The pages of `WICKit.exe`: Status, Formats, Icons and preview, External components, Settings |
| | [Supported Formats](Supported-Formats) | Every format and extension, what works for each, what needs Ghostscript or HEVC |
| | [Troubleshooting and FAQ](Troubleshooting-and-FAQ) | Thumbnails not showing, SmartScreen, HEIC, why not JPEG/PNG |
| ⚙️ **How it works** | [How It Works](How-It-Works) | WIC, thumbnails, fast reduction, metadata, conversion, in plain language |
| | [Architecture](Architecture) | Modules, core library, CLI, app, package layout |
| | [Windows Integration](Windows-Integration) | What is written in the registry and how uninstall restores it |
| 📊 **Project** | [Project Status](Project-Status) | What is done, in progress and planned |
| | [Roadmap](Roadmap) | Milestones, video next |
| | [Quality and Security](Quality-and-Security) | Fuzzing, AddressSanitizer, test levels, Sandbox tests, vulnerability reporting |
| | [Changelog](https://github.com/Bastian-Noel/WICKit/blob/main/CHANGELOG.md) | Release notes (in the repository) |
| 🛠️ **Develop** | [Building from Source](Building-from-Source) | Prerequisites, presets, modules, publishing the app |
| | [Testing](Testing) | Test levels, labels, Windows Sandbox |
| | [Contributing](Contributing) | Ground rules, adding a format, pull requests |
| | [Releasing](Releasing) | Tag, workflow, checks before publishing |
| | [Licensing](Licensing) | GPL-3.0-or-later, the Microsoft components exception, third-party libraries |

## In one minute

1. Download `WICKit.exe` from the [latest release](https://github.com/Bastian-Noel/WICKit/releases/latest) and check its
   SHA-256 (the executable is not code-signed).
2. Run it: the wizard offers **Installer** or **Portable** mode and the recommended formats (one administrator prompt).
3. Open a folder with a WebP, JPEG XL, PSD or TGA file in File Explorer: thumbnails and the Details pane should appear
   (HEIC needs an HEVC decoder, see [Supported Formats](Supported-Formats)).

Prefer a command line? `WICKit.exe --install --silent`, or `wickit.exe` for everything else. See [Installation](Installation).

---

*The detailed engineering documentation in the repository (`docs/`) is written in French; these wiki pages are the
English summary. Source of truth for formats: [`formats.toml`](https://github.com/Bastian-Noel/WICKit/blob/main/formats.toml).*
