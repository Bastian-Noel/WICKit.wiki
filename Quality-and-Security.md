# Quality and Security

File Explorer, Photos and Office load WICKit's decoders **automatically for every file they display**, including files
downloaded and never opened on purpose. A memory bug in a decoder could be reachable by simply browsing to a folder.
So every decoder is treated as an attack surface that parses untrusted input. (Source:
[`SECURITY.md`](https://github.com/Bastian-Noel/WICKit/blob/main/SECURITY.md).)

## What is in place

| Measure | Detail |
|---|---|
| **Fuzzing** | A libFuzzer target for **every backend** (bytes in, pixels and metadata out). Crashes become regression files (`tests/regression/`). Run for 20 s in the `full` level and for 1 h each in `long` |
| **AddressSanitizer** | The whole test suite of the `dev` preset runs with ASan |
| **Bounds-checked parsing** | `ByteReader`, `StreamReader`, `std::span` for all in-tree parsing; sizes in headers are never trusted; per-format allocation bounds; zip bombs bounded (KRA, ORA) |
| **100-megapixel limit** | Applied to every decoder |
| **No side effects at open** | `Initialize` reads only the header; decoding at first `CopyPixels`; no UI, no network, no exception through COM |
| **Safe DLL loading** | External DLLs loaded by full path next to the module; `SetDllDirectory`, current directory and environment plugin folders are not used (libheif's `LIBHEIF_PLUGIN_PATH` is patched out) |
| **Ghostscript out of process** | `vector_worker.exe` with `-dSAFER`, 10 s limit, memory cap, Windows job object (kill on close); version ≥ 10.03.1; no temporary file |
| **SVG** | External resources (files, URLs) never read (`<image>` accepts `data:` URLs only) |
| **Installer** | Codecs copied to Program Files, never registered from a user-writable folder; embedded package extracted with name and SHA-256 checks, repeated before each elevated command |
| **Pinned dependencies** | vcpkg baseline, SHA-512 of downloaded sources, audited in [`docs/LICENSING.md`](https://github.com/Bastian-Noel/WICKit/blob/main/docs/LICENSING.md) |

## Test levels

Run with `tools\build.ps1 -Tests <level>` (details on [Testing](Testing)):

| Level | Content | When | Count and time (measured 2026-12-12, 16 cores, 7 image modules) |
|---|---|---|---|
| `quick` | unit + end-to-end + registration, no fuzz | after each build | 27 tests, ≈ 2 min 15 |
| `full` | `quick` + 20 s of fuzzing per decoder | before merging | 51 tests, ≈ 2 min 30 |
| `long` | fuzzing only, 3600 s each | end of a milestone, or nightly | ≈ 1 h × (fuzz targets / parallel tests) |

## Windows Sandbox tests

Anything that registers real codecs runs in **Windows Sandbox**, never on a development machine:

- **Registration test** (`tools/sandbox/test-registration.ps1`): real registration and uninstall, WIC chooses WICKit's
  decoders (pixels identical), Windows' own formats left intact, registry identical after uninstall. Last recorded run
  (2026-12-10, all seven modules plus the HEVC plugin): **299 / 299 checks**.
- **App install test** (`tools/sandbox/test-app-install.ps1`): Installer and Portable modes, silent install, shortcut,
  uninstall, clean `%TEMP%`. Last recorded run: **69 / 69 checks** in 92 s (2026-12-12, `release` package with the seven image modules: install in both modes, icons, Convert to PNG/JPEG, property columns, uninstall).

## Known limits

- PDFium (AI files) runs inside the host process, without a time limit.
- FLIF is off by default: the format and library are abandoned.
- Some libraries (e.g. libjxl) rely on the global pixel limit instead of a memory budget.
- The executable is **not code-signed**: verify `SHA256SUMS` of each release.
- Explorer behaviour on real machines and one-hour fuzzing runs for every format are not yet complete ([Project Status](Project-Status)).

## Reporting a vulnerability

> [!IMPORTANT]
> **Do not put any detail of a vulnerability in a public issue.** Open an issue titled **"Security contact request"** with
> no technical detail; the maintainer will reply there with a private way to send the report.

Please include the affected format and module (`img_web`, `img_raw`…), the WICKit version, a minimal file (or the fuzzer
artifact) and what you observed (crash, hang, memory use, information leak).

- Goal: acknowledgement within **7 days**, a fix and an advisory within **90 days**, with credit if wanted.
- In scope: a crash, out-of-bounds read, unbounded allocation or hang on a crafted file; installer issues (privilege
  escalation, DLL planting, unsafe extraction).
- Supported versions: the latest release only (0.x).

See also [Contributing](Contributing).
