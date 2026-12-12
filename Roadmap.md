# Roadmap

From [`docs/ROADMAP.md`](https://github.com/Bastian-Noel/WICKit/blob/main/docs/ROADMAP.md) (French) and
[`docs/PROGRESS.md`](https://github.com/Bastian-Noel/WICKit/blob/main/docs/PROGRESS.md). Milestones were planned up front;
the order of delivery changed along the way (the app and the vector/layers modules arrived earlier than planned), so
read the status column, not the numbers.

| Milestone | Content | Status |
|---|---|---|
| **0** | Repository, CMake/vcpkg presets, `core`, `wickitprobe`, `check_formats.py`, CI | Done (CI written, never run) |
| **1** | `img_legacy`, `img_web`; registration; CLI install/uninstall/doctor | Done |
| **2** | `img_heif`, `img_raw`, `img_pro` | Done (HEVC path for HEIC/HEIF/BPG pending) |
| **3** | `video`; WinUI 3 app; runtime in Program Files + Apps entry; `clear-cache`; icon pack; dependency bundles | App, runtime, `clear-cache` and icon pack done; **`video` not started**; bundles not published |
| **4** | Windows HEVC plugin (Media Foundation); `img_layers`, `img_vector` + worker; `video_pro`; guided SDK download (`wickit fetch`) | Layers, vector and `fetch` done; HEVC plugin and `video_pro` not done |
| **5** | WIC encoders, complete HDR, animations, ARM64, long fuzzing | Not started |

## Next

1. **Video** thumbnails and properties (`video` module): the main missing feature.
2. **HEVC through Windows' decoder**, so that HEIC/HEIF/BPG work in the public package.
3. Validation of Explorer behaviour on real machines (manual checklist), and the first published release.
4. **Blackmagic RAW and RED** (user-downloaded SDKs), then WIC encoders, ARM64, long fuzzing.

## Target formats not planned

AFPHOTO is a closed format and is not planned.

Track progress on the [Project Status](Project-Status) page.
