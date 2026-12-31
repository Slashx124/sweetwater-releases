# Sweetwater Launcher & GitHub Releases

The Sweetwater Launcher (`launcher/Sweetwater.Launcher.csproj`) is a standalone self-contained Windows x64 `.NET 10` WinForms application modeled on the FUNNER! launcher architecture. Releases are published to the private GitHub repository `Slashx124/sweetwater-releases`.

## Release Assets (`v<major>.<minor>.<patch>`)

Each GitHub Release contains three assets:

| Asset | Role |
|---|---|
| `Sweetwater.zip` | Portable Sweetwater game build (`leviathan.exe`, `start.json`, `play.json`, `scene.json`, `shaders/`, `characters/`, `startup/`, `ui/`, runtime DLLs) |
| `SweetwaterLauncher.exe` | Self-contained Windows x64 launcher stamped with the release version |
| `manifest.json` | Release version, tag, and SHA-256 digests for `Sweetwater.zip` and `SweetwaterLauncher.exe` |

## Safe Self-Update & Game-Update Guarantees

- **Launcher update:** Downloads to `SweetwaterLauncher.new.exe.part` (or archive if zipped), flushes to disk, verifies SHA-256 and Windows PE header (and finishes full extraction if zipped), writes `update-launcher.cmd` that waits for the exiting launcher **PID** to terminate, atomically swaps the executable with lock retries, confirms the new file exists, and only then relaunches `SweetwaterLauncher.exe`.
- **Game update:** Checks if `Game\leviathan.exe` is running, downloads `Sweetwater.zip.part` completely, verifies SHA-256, extracts with zip-slip protection into `Game.next`, verifies `leviathan.exe`, `start.json`, and `play.json`, atomically swaps `Game` via `Game.previous` with rollback on failure, deletes `Game.previous`, and writes `version.txt`.

## Private Repository Token

The launcher looks for a fine-grained GitHub personal access token (`Slashx124/sweetwater-releases`, **Contents: Read-only**) in order:

1. `SWEETWATER_GITHUB_TOKEN` environment variable.
2. `%AppData%\Sweetwater\Launcher\token.txt` (can also be entered directly via **Set GitHub Token** in the launcher UI).
3. Optional release-time `EmbeddedToken.Value` (always empty in version control).

## Publishing a Sweetwater Release

Bump `publish/version.txt` (or pass `-Version X.Y.Z`) and run:

```powershell
.\publish\Publish-Sweetwater.ps1 -Notes "What changed."
```

Use `-DryRun` to stage `Sweetwater.zip`, `SweetwaterLauncher.exe`, and `manifest.json` under `dist\release\v<version>\` without uploading to GitHub.
