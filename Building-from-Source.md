# Building from Source

## Prerequisites

- Windows 10/11 x64
- **Visual Studio 2022 Build Tools** (C++ workload, with CMake, Ninja and vcpkg)
- Git, **Python 3.11+**
- **Rust** (for resvg; only needed when the `vector` module is built)
- **.NET SDK 10** (for the app)

`tools\build.ps1` checks the prerequisites and offers to install missing ones through `winget`. Dependencies are built by
vcpkg (manifest mode, static triplet; overlay ports for libbpg, libflif, resvg, pdfium-binaries… are in
[`ports/`](https://github.com/Bastian-Noel/WICKit/tree/main/ports)).

## Build

```powershell
git clone https://github.com/Bastian-Noel/WICKit.git
cd WICKit
$env:VCPKG_ROOT = "C:\path\to\vcpkg"     # or use the vcpkg bundled with Visual Studio
.\tools\build.ps1 -Preset dev                # Debug + ASan + fuzzers, then quick tests
.\tools\build.ps1 -Preset release -Tests none
```

The result is a package in `out/<preset>/package/`.

## Presets

| Preset | Content |
|---|---|
| `dev` | Debug, AddressSanitizer, fuzzers, all image modules, software HEVC |
| `release` | All public modules, no software HEVC, no proprietary SDK: **the published package** |
| `full` | `release` + software HEVC and encoders (patent-encumbered; build at your own risk, never published) |
| `minimal` | `core` + `legacy` + `web` (fast validation) |

## Modules and options

Build only what you touch: `.\tools\build.ps1 -Preset dev -Modules raw`.

CMake options: `WICKIT_MODULE_HEIF`, `_WEB`, `_RAW`, `_PRO`, `_LAYERS`, `_LEGACY`, `_VECTOR`, `_VIDEO`, `_VIDEO_PRO`,
`WICKIT_HEVC_SOFTWARE`, `WICKIT_ENCODERS`, `WICKIT_FUZZERS`, and `WICKIT_FUZZ_SECONDS` (default 20). Each option enables the
matching vcpkg feature.

`build.ps1` parameters: `-Preset`, `-Modules`, `-WithHevc`, `-WithEncoders`, `-NoBundle`, `-Arch x64|arm64`, `-Tests
quick|full|long|none` ([Testing](Testing)), `-BuildRoot`, `-Jobs`.

> [!NOTE]
> `-Arch arm64` and `-InstallMissing` have not been tested.

## Speeding it up

- **vcpkg binary cache** (`VCPKG_BINARY_SOURCES`): a local folder by default, a NuGet feed optional; the first build
  compiles every dependency (FFmpeg, libjxl, OpenEXR, resvg through cargo…) and takes a long time, later ones reuse the cache.
- Ninja, parallel compilation, precompiled headers for `core`.
- **Prebuilt dependency bundles** are planned but **not published yet**.
- Deep folders: MSVC may fail on paths over ~250 characters; use a short build root: `-BuildRoot C:\b\wickit`.

## Publishing the app (single `WICKit.exe`)

From a `release` package:

```powershell
.\ui\tools\publish-app.ps1 -Package out\release\package
```

It zips `tools\wickit.exe` and `modules\*` into `package.zip`, writes `package.json` (version, SHA-256 of every file), then
runs `dotnet publish` as a single self-contained file. It refuses a package built with ASan (the `dev` preset) unless you
pass `-AllowAsan` (local tests), and launches the exe to check that its window appears.

Details: [`docs/BUILD.md`](https://github.com/Bastian-Noel/WICKit/blob/main/docs/BUILD.md) (French). Next:
[Testing](Testing), [Contributing](Contributing).
