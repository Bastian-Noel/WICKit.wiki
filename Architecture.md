# Architecture

> [!NOTE]
> Condensed from [`docs/ARCHITECTURE.md`](https://github.com/Bastian-Noel/WICKit/blob/main/docs/ARCHITECTURE.md) (French).
> Modules not written yet (video) are marked *planned*.

## Principles

- One **static common library** (`core`) linked into every DLL.
- **One DLL per group of heavy dependencies**: no big library appears in two modules.
- Every DLL exports its own `DllRegisterServer` / `DllUnregisterServer` and registers **only the ticked extensions**
  (read from the install configuration).
- [`formats.toml`](https://github.com/Bastian-Noel/WICKit/blob/main/formats.toml) maps every extension to exactly one
  module; `tools/check_formats.py` enforces it and CMake, the registration code and the app read it.

## Modules

| Module | Formats | Libraries | Status |
|---|---|---|---|
| `core` (static) | | WIL, lcms2, libjpeg-turbo, libspng, minizip-ng | done |
| `img_legacy.dll` | TGA, PCX, XPM, PBM/PGM/PPM/PAM | written in-tree | done |
| `img_web.dll` | WebP, JPEG XL, FLIF | libwebp, libjxl, libflif | done |
| `img_heif.dll` | AVIF, HEIC/HEIF, BPG | libheif (separate `heif.dll`), dav1d plugin; HEVC plugin outside the public package | done (HEVC path pending) |
| `img_raw.dll` | CR2/CR3/CRW, NEF, ARW, ORF, RAF, DNG, RW2, PEF… | LibRaw (LGPL-2.1 option) | done |
| `img_pro.dll` | OpenEXR, JPEG 2000, DPX, Radiance HDR | OpenEXR, OpenJPEG, in-tree | done |
| `img_layers.dll` | PSD/PSB, XCF, KRA, ORA | in-tree, minizip-ng, libspng | done |
| `img_vector.dll` + `vector_worker.exe` | SVG/SVGZ, AI, EPS | resvg, PDFium (`pdfium.dll`), Ghostscript out of process | done |
| `video.dll` | FLV, RealMedia, VOB, IFO, Ogg, VVC, Matroska, WebM, QuickTime… | FFmpeg minimal build | *planned* |
| `video_pro.dll` | BRAW, R3D | proprietary SDKs you download | *planned* |

## Core (`core/`)

- `ComBase`: multi-CLSID class factory, global counters for `DllCanUnloadNow`.
- `ByteReader` / `StreamReader` / `BufferedReader`: bounds-checked reading on `IStream`.
- `Backend`: the interface every format implements (probe, info, decode, embedded thumbnail, metadata blocks, colour
  profile, frame count).
- `WicDecoder<Backend>` / `WicFrame<Backend>`: the generic WIC implementation (`IWICBitmapDecoder`,
  `IWICBitmapFrameDecode`, `IWICBitmapSourceTransform`, `IWICMetadataBlockReader`).
- `registry`, `registration`, `installer`: the registration plan, `install.json`, backup and restore of the registry
  (see [Windows Integration](Windows-Integration)). `wic_inventory` decides the default selection by asking which
  decoder WIC already uses on the machine.
- `side_by_side`: loads external DLLs by **full path** next to the module (`LoadLibraryExW` with a restricted search
  path, plus a `/DELAYLOAD` hook). `SetDllDirectory` and `SetCurrentDirectory` are forbidden: WICKit is a guest in
  other applications' processes.

Technical choices: C++20, WRL + WIL, static CRT (`/MT`), `ThreadingModel=Both`, handlers on `IInitializeWithStream`.
Rust is used only for resvg, through its C API. Release builds use `/O2 /GL /guard:cf`, `/LTCG`, CET, ASLR; dependencies
come from vcpkg (manifest mode, static triplet, overlay ports in `ports/`).

## Command-line tool

`wickit.exe` (`app/`), installed in `C:\Program Files\WICKit\tools`, does all the work; the app only calls it. Every
command accepts `--json` (contract in [`docs/CLI_JSON.md`](https://github.com/Bastian-Noel/WICKit/blob/main/docs/CLI_JSON.md)).

| Command | Purpose |
|---|---|
| `list`, `status`, `doctor` | Inventory, installation state, diagnostics (which decoder WIC chooses for each format) |
| `install`, `uninstall` | Modules and extensions (`--modules`, `--ext +.x,-.y`, `--dry-run`, `--icons`, `--context-menu`, `--all`, `--orphans`) |
| `runtime install` | Copy the runtime (and optionally the app and shortcut) to Program Files |
| `clear-cache` | Clear the thumbnail cache (`--restart-explorer`) |
| `fetch` | Guided download of external components (`fetch --list`) |
| `convert`, `rotate`, `props` | Convert to PNG/JPEG, lossless rotate, show Shell properties |

Dev tools: `wickitprobe.exe` decodes a file through WIC, or directly through a DLL without installing it, and writes a
PNG (`wickitprobe image.webp --out image.png`). `wickitconvert.exe` is the console-less helper behind the context menu.

## The app (`ui/`)

WinUI 3, C#, self-contained .NET and Windows App SDK, published as **one executable** that embeds `package.zip` (the CLI
and the modules) and a `package.json` manifest with a SHA-256 for every file. At launch, if no CLI is found, the package
is extracted to `%TEMP%\WICKit-package-<random>\`, refusing names outside `tools/` and `modules/`, `..`, files missing
from the manifest and wrong hashes; hashes are checked again before every elevated command. The folder is removed on
exit. Logic lives in `ui/src/WICKit.Core` (tested with xunit), the interface in `ui/src/WICKit.App`.

## Runtime layout

```text
C:\Program Files\WICKit\
  WICKit.exe            the app (Installer mode only)
  tools\wickit.exe      the CLI
  modules\img_*.dll     the decoders (+ plugins and pdfium.dll, vector_worker.exe next to them)
  icons\*.ico           icon pack
  install.json          modules, extensions, icons, backed-up keys, version, mode
```

## Repository layout

```text
core/  modules/<module>/  app/wickit/  ui/  ports/  cmake/  tools/  tests/{unit,e2e,fuzz,golden,regression,corpus}  docs/
formats.toml  vcpkg.json  CMakeLists.txt  CMakePresets.json
```

Decisions and their reasons are recorded (in French) in
[`docs/DECISIONS.md`](https://github.com/Bastian-Noel/WICKit/blob/main/docs/DECISIONS.md); per-module notes are in
`docs/notes/`.
