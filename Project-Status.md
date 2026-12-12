# Project Status

**Version 0.3.0, pre-release.** Last verified state from [`docs/PROGRESS.md`](https://github.com/Bastian-Noel/WICKit/blob/main/docs/PROGRESS.md)
(2026-12-12).

<p align="center">
  <img src="https://raw.githubusercontent.com/Bastian-Noel/WICKit/main/assets/readme/formats.svg" alt="Formats supported by WICKit">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Bastian-Noel/WICKit/main/assets/readme/roadmap.svg" alt="WICKit roadmap">
</p>

## Done

- **WIC core** and generic decoder, registration with registry backup and restore.
- **Seven image modules, 36 formats**: legacy, web, heif, raw, pro, layers, vector ([Supported Formats](Supported-Formats)).
- **Metadata** (EXIF/XMP/IPTC where the format has them), **fast reduction** and **embedded thumbnails**.
- **CLI** (`list`, `status`, `doctor`, `install`, `uninstall`, `runtime install`, `clear-cache`, `fetch`, `convert`,
  `rotate`, `props`), all with `--json`.
- **App** `WICKit.exe`: first-run wizard, Status, Formats, Icons and preview, External components, Settings;
  single-file packaging; Portable and Installer modes; silent install; update and rollback.
- **Optional icon pack**, **Convert to PNG / JPEG** context menu, Ghostscript guided install (10.03.1 minimum).
- **Tests**: unit, end-to-end, registration, fuzzing for every backend, ASan, Windows Sandbox ([Quality and Security](Quality-and-Security)).

## In progress / needs validation

- **Explorer thumbnails and the Details pane on real machines**: automated tests cannot see them; the manual checklist
  is [`docs/MANUAL_TESTS.md`](https://github.com/Bastian-Noel/WICKit/blob/main/docs/MANUAL_TESTS.md). No legacy format
  has been tested on real-world files yet (a corpus is still to be built).
- **The app on real machines**: tested mostly in Windows Sandbox and on screen in development.
- **HEVC through the Windows decoder** for HEIC/HEIF/BPG in the public package (the software HEVC path is excluded for patent reasons).
- Arbitration between Windows' WebP decoder and a forced WICKit one: **not verified**.
- **Long fuzzing** (one hour per decoder) is defined but not yet recorded as completed for every format.
- CI and release workflows have **never run** yet (written before the first push).

## Planned

- **Video** thumbnails and properties (`video` module, FFmpeg minimal build): not started.
- **Blackmagic RAW** and **RED** (proprietary SDKs you download).
- **WIC encoders**, full HDR handling, **ARM64**.
- Prebuilt dependency bundles to speed up building from source.
- Known gaps: PSD CMYK/Lab/multichannel, OpenEXR deep images, DPX log-to-linear, XPM full colour-name table, FLIF
  metadata, animation delays/loops (animations are exposed as frames), a software-free HEVC path.
- Code signing: **not planned** (project decision, 2026-12-12); verify `SHA256SUMS` instead.

## Known limits (summary)

- WebP reads the whole file into memory (512 MB max); JPEG XL applies only the global 100-megapixel limit.
- PDFium (AI files) runs inside the host process, without a time limit.
- The decoders return 32-bit BGRA for legacy formats, so Explorer shows a colour depth of 32 for a 24-bit TGA.
- SVG: a Rust panic in resvg would stop the host process.

See [Roadmap](Roadmap) for the milestones and the [Changelog](https://github.com/Bastian-Noel/WICKit/blob/main/CHANGELOG.md).
