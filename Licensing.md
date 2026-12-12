# Licensing

*This page is a summary, not legal advice. Full audit: [`docs/LICENSING.md`](https://github.com/Bastian-Noel/WICKit/blob/main/docs/LICENSING.md) (French).*

## WICKit itself

WICKit's own code (`core/`, `modules/`, `app/`, `ui/`, `tools/`, `tests/`, documentation) is free software under the
**GNU General Public License, version 3 or (at your option) any later version**:
[`LICENSE`](https://github.com/Bastian-Noel/WICKit/blob/main/LICENSE).

Anyone who redistributes a WICKit binary must be able to provide the corresponding source (this repository at that
version, including `ports/` and patches) and keep the licence notices.

## Exception for the Microsoft components

The app contains the Microsoft Windows App SDK, WinUI 3 and the .NET runtime, whose licence terms are Microsoft's. An
**additional permission under GPL section 7** allows WICKit to be combined and conveyed with them, provided you comply with
the GPL for WICKit itself and with those terms for the Microsoft components:
[`LICENSE-EXCEPTION.md`](https://github.com/Bastian-Noel/WICKit/blob/main/LICENSE-EXCEPTION.md).

## Third-party libraries

All libraries shipped in the public package have GPL-3.0-compatible licences (MIT, BSD, Zlib, Apache-2.0, LGPL).
Full list with versions and obligations: [`THIRD_PARTY_NOTICES.md`](https://github.com/Bastian-Noel/WICKit/blob/main/THIRD_PARTY_NOTICES.md).
Points worth knowing:

| Component | Licence | Note |
|---|---|---|
| LibRaw (RAW) | LGPL-2.1 option (not CDDL-1.0) | CDDL is not GPL-compatible, so the LGPL-2.1 option is the one invoked |
| libheif | LGPL-3.0 | Separate DLL (`heif.dll`); patches published in `ports/libheif` |
| libwebp, libjxl, OpenEXR, OpenJPEG, dav1d… | BSD / Apache-2.0 / MIT | Notices shipped |
| PDFium | BSD-3 + others | Separate DLL; its licence folder is shipped |
| resvg | MIT (of MIT or Apache-2.0) | |
| **Ghostscript** | AGPL-3.0 | **Never shipped**: you install it, WICKit runs it as a separate program |
| Blackmagic RAW and RED SDKs | Proprietary | Planned; you download them yourself |

## What each package contains

| Package | Distributable? |
|---|---|
| `release` (public) | **Yes**: the published package |
| `dev` (Debug, ASan, fuzzers) | No: depends on Debug runtimes, for development |
| `full` (software HEVC, encoders) | **Not published**: HEVC is patent-encumbered; building it is at your own risk |

## Patents

HEIC, HEIF and BPG use HEVC, covered by patent pools. The public package ships no software HEVC decoder; these formats
are enabled only when a decoder is present. AV1/AVIF, WebP, JPEG XL, JPEG 2000, OpenEXR and FLIF are published under
royalty-free licences or patent promises.

## Logos and trademarks

The format logos were created by the author of WICKit and are published under the project's licence. Format names and
brands they evoke belong to their owners.

Contributing code? See [Contributing](Contributing). Releasing? See [Releasing](Releasing).
