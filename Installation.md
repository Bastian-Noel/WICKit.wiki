# Installation

**Requirements:** Windows 10 or 11, x64 (ARM64 is planned). One administrator prompt is needed to copy the codecs to
`C:\Program Files\WICKit` and register them.

## 1. Download

Download **`WICKit.exe`** from the [latest release](https://github.com/Bastian-Noel/WICKit/releases/latest) and run it.

> [!NOTE]
> The executable is **not code-signed**: the first time, Windows may show a blue SmartScreen warning. Click
> *More info* › *Run anyway*.

### Verify the download (developers, IT)

Download `SHA256SUMS` from the same release and compare it with the file before running it:

```powershell
Get-FileHash .\WICKit.exe -Algorithm SHA256   # must match the WICKit.exe line of SHA256SUMS
```

`WICKit.exe` is the only file you need: it contains the app, the command-line tool and the codecs.

## 2. First launch: the wizard

When no WICKit runtime is installed, the app shows a four-screen wizard before the normal interface:

| Screen | Choice |
|---|---|
| **Welcome** | What WICKit does |
| **Mode** | **Installer** or **Portable** (see below) |
| **Formats** | *Enable the recommended formats*, or *Skip* |
| **Summary** | Lists exactly what will change in Windows, then one administrator prompt does everything, with a progress bar |

Nothing changes in Windows before the Summary. *Portable + Skip* changes nothing at all (no prompt). You can close the
wizard without doing anything, and run it again from the **Status** page.

| Mode | The app | The codecs |
|---|---|---|
| **Portable** | Stays where you put it (Downloads, a USB stick…); it is not installed | Copied to `C:\Program Files\WICKit` |
| **Installer** | Also copied to `C:\Program Files\WICKit`, with a Start menu shortcut | Same |

In both modes the codecs are **always** copied to Program Files and never registered from the folder of the exe: a
folder you can write to without administrator rights must never hold a DLL that Explorer loads. Both modes add an entry
in **Settings › Apps** to uninstall everything. The portable exe writes nothing next to itself; its settings are in
`%LOCALAPPDATA%\WICKit\app-settings.json`.

Formats Windows already handles well are not ticked by default. See [Supported Formats](Supported-Formats) and
[Using the App](Using-the-App).

## Silent install

For deployment tools, no window:

```powershell
.\WICKit.exe --install --silent --modules heif,web --ext +.jxl,-.flif   # add --portable for Portable mode
```

- Without `--modules` / `--ext`, the command-line tool's default selection is used.
- One elevation request (runtime, then formats).
- Exit codes: `0` success, `1` failure, `2` invalid arguments. A summary is appended to `%TEMP%\WICKit-install.log`.

## Update

Run a newer `WICKit.exe`: the **Status** page shows an *Update* action with the installed and the app version side by
side (greyed out when identical). Your format choices are kept. In Installer mode the installed app is replaced too, only
when the exe is newer. An older exe never replaces a newer install; it only warns you. If a copy or registration fails
halfway, files are rolled back (a first install that fails leaves nothing behind).

## Uninstall

- **Settings › Apps › WICKit › Uninstall**, or the app's uninstall action, or from a prompt:

  ```powershell
  & "C:\Program Files\WICKit\tools\wickit.exe" uninstall --all
  ```

- It removes the decoders, restores the registry values it had backed up, removes the Start menu shortcut and the
  folder. DLLs still in use by Explorer are deleted at the next restart (or after restarting Explorer).
  Details: [Windows Integration](Windows-Integration).

## Optional: Ghostscript for EPS

EPS files are rendered by [Ghostscript](https://ghostscript.com/), which WICKit never bundles (AGPL licence): it runs
as a separate program. The **External components** page of the app guides you (opens the official page, detects the
download, checks the signature before running the installer). WICKit requires **version 10.03.1 or later** because of
two known vulnerabilities (CVE-2023-36664, CVE-2024-29510). Until Ghostscript is installed, `.eps` stays off.

## Coming from an old OmniCodec install

WICKit was formerly called OmniCodec. An old install must be **removed with the old version** before installing WICKit.
Registered decoders from another folder with an `install.json` appear on the Status page as a banner offering to remove
the old installation; decoders registered without an `install.json` ("orphans") get a *Clean up* banner
(`wickit uninstall --orphans`).

## Existing installs and several copies

Any WICKit exe launched later (a second portable copy, a newer or older version) finds the existing install through the
Settings › Apps entry and its `install.json`, and behaves as described above: same version shows the state, newer offers
the update, older only warns.
