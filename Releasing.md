# Releasing

From [`docs/RELEASING.md`](https://github.com/Bastian-Noel/WICKit/blob/main/docs/RELEASING.md) (French).

> [!WARNING]
> The GitHub workflows (`ci.yml`, `release.yml`) had **never run** when this was written. The repository's checklist
> "To check at the first push" lists what to watch (first CI duration, vcpkg cache, ASan runtime, .NET SDK, licence collection…).

## What a release contains

A release is created as a **draft**, marked pre-release (0.x):

| File | Content |
|---|---|
| `WICKit.exe` | The single executable: app + CLI + `release` preset codecs |
| `WICKit-runtime-<version>-x64.zip` | Runtime package: `tools\`, `modules\`, `icons\`, `licenses\`, `LICENSE`, `THIRD_PARTY_NOTICES.md` |
| `exemples-<version>.zip` | The sample-files pack of the Preview page |
| `SHA256SUMS` | SHA-256 of the files above |

Notes are the `## [<version>]` section of `CHANGELOG.md` plus fixed text (hashes, unsigned exe, licences). There is no
code signing; the hash is the verification. The public package contains **no software HEVC decoder**: never publish `full`.

## Steps

1. On `main`, everything merged and CI green.
2. Choose the SemVer number and change it in **one place**: `<Version>` in `ui/Directory.Build.props` (also the CLI and
   package version). Keep `vcpkg.json` `version` aligned.
3. `CHANGELOG.md`: rename `## [Unreleased]` to `## [x.y.z] - YYYY-MM-DD`, open a new empty one, update the compare links.
4. Check `docs/LICENSING.md` § 7 and that `THIRD_PARTY_NOTICES.md` matches the port versions.
5. Commit on `main`, then tag `v<version>` and push the tag:

   ```powershell
   git tag -a v0.3.0 -m "WICKit 0.3.0"
   git push origin v0.3.0
   ```

   The `Release` workflow refuses a tag that differs from `<Version>`, or a version missing from the changelog.
6. The workflow builds the `release` preset, runs the quick tests, gathers licences, publishes the exe, builds the sample
   pack, computes `SHA256SUMS` and creates the **draft** release (files also kept as the `release-assets` artifact for 14 days).
7. Open the draft, read the notes, **download `WICKit.exe` and test it in Windows Sandbox**
   (`tools\sandbox\test-app-install.ps1 -Exe <exe>`: Installer and Portable, uninstall), then *Publish release*.

A dry run without a tag: *Actions › Release › Run workflow* builds everything into the artifact and creates no release.

## Sample-pack download address

The app downloads its sample pack itself, from `SamplesStore.DownloadUrl` and `DownloadSha256`
(`ui/src/WICKit.Core/Samples.cs`). Both are **empty until a release exists**, and the button stays greyed out. After the
first published release, set them (the `https://…/releases/download/v<version>/exemples-<version>.zip` address and its
SHA-256 from `SHA256SUMS`), add a changelog entry and publish the next version.

## After publishing

- Protect `main` (CI required). Dependabot and private vulnerability reporting are intentionally off; vulnerability reports
  go through `SECURITY.md`.
- If a dependency or licence changes: update `docs/LICENSING.md`, then run `tools/collect-licenses.ps1`.
- Licences are not yet embedded in the exe itself (they are in the runtime zip); wiring `licenses\` and `LICENSE` into
  `publish-app.ps1` is remaining work.

See [Licensing](Licensing), [Building from Source](Building-from-Source).
