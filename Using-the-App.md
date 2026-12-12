# Using the App

`WICKit.exe` is a WinUI 3 app (Mica, light and dark themes following Windows). Every action goes through the
command-line tool `wickit.exe`, so the app and the [CLI](Architecture#command-line-tool) behave identically.

> [!NOTE]
> The app's pages were written and checked on screen mostly in development builds and in Windows Sandbox; broad testing
> on real machines is still ahead ([Project Status](Project-Status)).

## Status

The summary page: installed or not, mode (Installer or Portable), version, number of active formats.

- **Install / Update** with the installed version and the exe's version side by side.
- **Uninstall**, and **thumbnails** actions (clear the thumbnail cache).
- At most a few banners: old installations to remove, orphan decoders to clean up, "a newer version is installed".
- **Microsoft Store extensions.** Lists the known extensions (HEIF, HEVC, AV1, WebP, RAW, VP9, Web Media, MPEG-2…):
  *Get in the Store* when missing, *Uninstall…* when present, with a confirmation that says what will stop working.
  HEVC is advised (needed for HEIC); the HEIF extension is only useful together with HEVC; the video ones let you play
  videos in Films & TV. *Uninstall all* removes only the image extensions WICKit replaces completely, never the video
  extensions nor HEVC.
- **Re-run the wizard** from here.

## Formats

Choose by **family** (module) or by **extension**, generated from `formats.toml`.

- **Cards or List** display (remembered); a **search** box expands matching cards and highlights the extension.
- A card switch ticks everything except what Windows already handles and what the project does not recommend. Those
  can still be ticked by hand: this **replaces** Windows' decoder for that extension.
- **Apply (N)** shows a dialog: *Apply*, *Revert to installed state*, *Close*.
- A puzzle-piece badge marks formats needing an external component (EPS needs Ghostscript; red when missing, green when
  present). Ticking one offers *Enable the rest without EPS* or *Install Ghostscript*; EPS is remembered and a banner
  offers to enable it once Ghostscript is detected.

## Icons and preview

- **Icon pack** (opt-in): file-type icons for formats that have none. A switch, the choice *Only if the file has no
  icon* or *Also replace the icon of applications*, the full extension list to tick or untick, and one *Apply*
  (one administrator prompt). Icons only show where Windows has no thumbnail (Details and List views, small icons).
  See [Windows Integration](Windows-Integration#icon-pack).
- **Preview** shows a real Explorer view (`IExplorerBrowser`, thumbnail mode) of a folder, in before/after mode, using
  `wickit clear-cache` to refresh thumbnails.
- **Sample files**: the app can download a pack of sample files. The download address is **not set until the first
  release is published**; until then the button is greyed with an explanation. The pack is checked against a SHA-256
  before use.

## External components

For things WICKit does not ship: **Ghostscript** now (EPS); HEVC and the Blackmagic RAW and RED SDKs are planned to use
the same page. It opens the official download page ("Open in browser" or "Copy link"), watches your Downloads folder
(finished download, stable size), accepts a drag-and-drop or *Choose the file…*, verifies the signature, then enables
the format. *Skip* is always possible. CLI equivalent: `wickit fetch <sdk>`.

## Settings

- **Context menu "Convert to PNG / JPEG"** on image files of the installed formats (opt-in, see
  [How It Works](How-It-Works#convert-to-png--jpeg)).
- Other options of the app (stored in `%LOCALAPPDATA%\WICKit\app-settings.json`).

## Silent mode

`WICKit.exe --install --silent …` runs without a window ([Installation](Installation#silent-install)).
