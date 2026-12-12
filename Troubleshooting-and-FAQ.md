# Troubleshooting and FAQ

## Thumbnails do not appear or look stale

Explorer keeps a thumbnail cache, so files seen before the install may keep a generic icon.

1. In the app, use the **thumbnails** action on the Status page, or run:

   ```powershell
   & "C:\Program Files\WICKit\tools\wickit.exe" clear-cache --restart-explorer
   ```

2. If it is still wrong, restart Explorer (or sign out and in). DLLs in use are only released then.
3. Check what is going on: `wickit doctor` and the **Status** / **Formats** pages show which decoder WIC actually picks
   for each extension.
4. Make sure the extension is ticked in **Formats** and that the view is not set to *List* or *Details* with small
   icons (thumbnails only show in medium/large icon views).

## Explorer thumbnails are not guaranteed yet

Decoders are tested thoroughly (unit, end-to-end, fuzzing, Windows Sandbox), but Explorer thumbnails still need broader
manual validation on real machines. If you see something wrong, please [open an issue](https://github.com/Bastian-Noel/WICKit/issues)
with the format and, if you may share it, a small sample file.

## Why isn't JPEG or PNG handled by WICKit?

Windows already handles them well. WICKit never replaces what Windows does well: every format it adds is optional, and an
extension that Windows already decodes is not ticked unless you force it.

## HEIC files show nothing

HEIC/HEIF (and BPG) use HEVC, which is patent-encumbered. The public package ships **no software HEVC decoder**, so
`.heic`, `.hif`, `.heif` and `.bpg` are neither ticked nor registered. The plan is to use the HEVC decoder that Windows
can install from the Microsoft Store (**HEVC Video Extensions**); that integration is not finished. AVIF does not need
HEVC and works. See [Supported Formats](Supported-Formats).

## EPS files show nothing

EPS needs [Ghostscript](https://ghostscript.com/) 10.03.1 or later, installed separately. Use the **External components**
page.

## SmartScreen warns when I run WICKit.exe

The executable is **not code-signed** (a project decision). Click *More info* › *Run anyway* after verifying the hash:

```powershell
Get-FileHash .\WICKit.exe -Algorithm SHA256
```

Compare with the line for `WICKit.exe` in the `SHA256SUMS` file of the same release.

## I had OmniCodec installed

Remove the old install with the old version first, then install WICKit. The Status page also offers to remove an old
installation or clean up orphan decoders. See [Installation](Installation#coming-from-an-old-omnicodec-install).

## Windows already decodes my RAW / WebP files: nothing is ticked

Intentional. Microsoft's Raw Image Extension, the DNG decoder or the WebP extension already claim those extensions on
your machine. You can force an extension in **Formats**; it then replaces Windows' decoder for that extension. How WIC
arbitrates when the Windows WebP decoder works and WICKit's is forced has **not been verified** on a real machine.

## The file type has no icon

Icons are an opt-in pack ([Using the App](Using-the-App#icons-and-preview)); they never replace an existing icon unless
you ask.

## "Rotate" in Explorer does nothing for my RAW file

Microsoft does not document what Explorer's rotate command uses, and WICKit's formats have no WIC encoders. Use
`wickit rotate` (lossless, only for TIFF-structured photos such as NEF, ARW, DNG, PEF). See
[How It Works](How-It-Works#lossless-rotate).

## How do I uninstall?

**Settings › Apps › WICKit**, or `wickit uninstall --all`. Registry values are restored. See [Installation](Installation#uninstall).

## Where are the logs?

Silent install: `%TEMP%\WICKit-install.log`. App settings: `%LOCALAPPDATA%\WICKit\app-settings.json`.

## Where do I report a bug or a vulnerability?

Bugs: [GitHub issues](https://github.com/Bastian-Noel/WICKit/issues). Vulnerabilities: never in a public issue, see
[Quality and Security](Quality-and-Security#reporting-a-vulnerability).
