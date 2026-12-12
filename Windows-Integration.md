# Windows Integration

What WICKit writes into Windows, and how uninstall puts it back. Registry values were taken from Microsoft
documentation and verified; they are listed in
[`docs/WINDOWS_REFERENCE.md`](https://github.com/Bastian-Noel/WICKit/blob/main/docs/WINDOWS_REFERENCE.md).

## Files

Always `C:\Program Files\WICKit\` (see [Architecture](Architecture#runtime-layout)): never a user-writable folder.

## Registration of a decoder (per decoder)

| Where | What |
|---|---|
| `HKCR\CLSID\{decoder}` | `InprocServer32` (full path, `ThreadingModel=Both`), `FriendlyName`, `Author`, `Vendor`, `Version`, `ContainerFormat`, `FileExtensions`, `MimeTypes`, `SupportsAnimation`, `SupportsMultiframe`, `SupportsLossless` |
| subkeys `Formats`, `Patterns` | Pixel formats the decoder can return; detection patterns (`Position`, `Length`, `Pattern`, `Mask`, `EndOfStream`) |
| `HKCR\CLSID\{7ED96837-96F0-4812-B211-F13C24117ED3}\Instance\{decoder}` | The WIC decoder category |

Each decoder and container GUID is generated once in `formats.toml` and never changed.

## Registration per extension

| Where | What |
|---|---|
| `HKCR\.ext` | `Content Type`, `PerceivedType` |
| `HKCR\.ext\ShellEx\{E357FCCD-A995-4576-B01F-234630154E96}` | Thumbnail provider: Windows' own photo provider (WICKit writes no thumbnail handler for images) |
| `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\PropertySystem\PropertyHandlers\.ext` | Windows' photo property handler |
| `HKLM\…\Explorer\KindMap` | `picture` |
| `HKCR\SystemFileAssociations\.ext` | `FullDetails`, `PreviewDetails`, `InfoTip`, `ExtendedTileInfo` property lists (image formats only) |

After installing or uninstalling, `SHChangeNotify(SHCNE_ASSOCCHANGED, …)` is sent.

## What is never touched

- Extensions you did not tick.
- Formats Windows already decodes (unless you force them; the default selection comes from asking WIC which decoder
  already starts on this machine).
- `UserChoice` and file associations: the program that opens a file stays the same.

## Backup and restore

- Every existing value is **saved before** WICKit writes an extension key, in `install.json` (alongside the modules,
  extensions, version and mode). Keys created by WICKit are removed entirely; values are restored on uninstall, *only if
  they have not changed since* (if another program rewrote a value, its value is left).
- If a copy or registration fails midway, files are rolled back (a failed first install leaves nothing behind).
- **Uninstall** (`uninstall --all`, or Settings › Apps) removes decoders, registry values, shortcut, icon pack, context-menu
  verbs and the folder; locked DLLs are removed after a restart or after restarting Explorer. This was checked in
  Windows Sandbox: the registry is identical to its state before installing.

## Icon pack

Opt-in (`install --icons`, removed by `uninstall --icons`). For each installed extension:

- `HKCR\WICKit.<ext>` (WICKit's own key): friendly name and `DefaultIcon` = full path of the `.ico`;
- `HKCR\.<ext>\OpenWithProgids` gets `WICKit.<ext>`; `HKCR\.<ext>` default value = `WICKit.<ext>` (both saved and
  restored like any extension value).

An existing icon is **never replaced** unless you ask: the icon is provided only if Windows has no default icon and no
program is associated. Skipped extensions are reported (`has_icon`, `associated`).

The *replace* option (`--replace-icons`) rewrites only the `DefaultIcon` value of the effective ProgID (saved exactly,
restored on uninstall); `UserChoice` and the association are never written. Limits: the icon is shared by every extension
of that ProgID; per-user icons in `HKCU\Software\Classes` win (extension skipped); programs without a writable
`DefaultIcon` are skipped; if the program updates and rewrites its icon, ours disappears. Icons only show where Windows
has no thumbnail; they never replace a thumbnail.

## Context menu

`install --context-menu`: per extension, `HKCR\SystemFileAssociations\<ext>\shell\WICKit.ConvertPng` and
`…\WICKit.ConvertJpeg` (`MUIVerb`, `Icon`, `command` running `tools\wickitconvert.exe`). WICKit's keys are removed
entirely; `SystemFileAssociations\<ext>` or `shell` keys created for it are removed when empty.

## Uninstall entry

Settings › Apps entry, with `UninstallString` = `tools\wickit.exe uninstall --all --elevate`, in both modes (it is saved in
`install.json`). A Start menu shortcut `WICKit.lnk` (all users) in Installer mode.

## DLL loading rules

Heavy external DLLs (libheif, PDFium, plugins) are `/DELAYLOAD`ed and loaded by full path next to the module. No
`SetDllDirectory`, no current-directory change, no search of the environment's plugin path.

## Windows rules WICKit follows

Handlers on `IInitializeWithStream` with process isolation kept; no UI or network in a handler; every failure is a clean
`HRESULT`; 64-bit builds for Explorer; responses fast because Explorer waits.

## Still to observe on real machines

Explorer rendering in all sizes and dark theme, `SHChangeNotify` without restarting Explorer, an extension already
associated with another program, Windows Search indexing, and the placement of the context-menu verbs on Windows 11 are
tracked in [`docs/MANUAL_TESTS.md`](https://github.com/Bastian-Noel/WICKit/blob/main/docs/MANUAL_TESTS.md).
