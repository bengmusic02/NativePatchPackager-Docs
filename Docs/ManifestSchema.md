# Manifest Schema & Extension Reference

## Distribution Directory Layout

Every successful export writes an atomic `Distribution/` folder containing:

| File | Description |
| --- | --- |
| `Release.zip` / `Patch.zip` | Streaming ZIP64 archive containing all files (Release) or changed/added files only (Patch). |
| `FullRepair.zip` | Optional complete-installation archive when `Generate Full Repair Package` is enabled in Patch mode. |
| `BaseInfo.json` | Complete target installation snapshot used as the input for the next patch's delta calculation. |
| `PatchInfo.json` | Package metadata including version, base version, executable identity, archive hash, and payload list. |
| `PatchManifest.json` | Complete installation file map (SHA-256 + byte size) and explicit `Deleted` list. |

All relative paths use lowercase POSIX forward slashes (`/`). Symlinks, junctions, Windows device names, traversal segments (`..`), and excluded patterns are rejected.

## `PatchInfo.json`

```json
{
  "GameId": "MyGame",
  "TargetType": "Default",
  "CurrentVersion": "1.0.1",
  "BaseVersion": "1.0.0",
  "NativeBaseVersion": "1.0.0",
  "PatchType": "Delta",
  "BuildType": "Patch",
  "ExpectedExecutable": "MyGame.exe",
  "ExecutableHash": "<64-char-lowercase-sha256>",
  "ReleaseNotes": "Bug fixes and asset updates",
  "CreatedAt": "2026-12-24T12:00:00.000Z",
  "ZipFileName": "Patch.zip",
  "ZipHash": "<64-char-lowercase-sha256>",
  "PayloadFiles": ["mygame/content/paks/pakchunk0-windows_p.pak"],
  "FullZipFileName": "FullRepair.zip",
  "FullZipHash": "<64-char-lowercase-sha256>",
  "FullZipFileSize": 320145920
}
```

## `PatchManifest.json`

```json
{
  "GameId": "MyGame",
  "ClientType": "Default",
  "Version": "1.0.1",
  "BaseVersion": "1.0.0",
  "CreatedAt": "2026-12-24T12:00:00.000Z",
  "FileCount": 42,
  "TotalSize": 320145920,
  "Files": {
    "mygame.exe": {
      "Hash": "<64-char-lowercase-sha256>",
      "Size": 102400000
    }
  },
  "Deleted": [
    "mygame/content/paks/old_obsolete_p.pak"
  ]
}
```

## `BaseInfo.json`

Stores `GameId`, `ClientType`, `Version`, `ExecutableName`, `NativeBaseVersion`, `CreatedAt`, `Compatibility`, and `Files`. Keep every delivered `BaseInfo.json` so subsequent patches compute exact additions, updates, and deletions.

## `NativePatchPackager.json` (Build Receipt)

Written to both `<OutputDir>/NativePatchPackager.json` and (for Releases) `<Project>/Releases/<Version>/Windows/NativePatchPackager.json`. Records `Compatibility` (engine version, project name, target, configuration, IoStore, chunks, compression) and optional `Extensions` JSON persisted by `INativePatchPostArchiveHook` plugins.

## Applying & Verifying with `Tools/PatchTool.py`

No third-party Python packages are required (Python 3.9+ stdlib only):

```powershell
# Inspect summary and savings
python Tools/PatchTool.py inspect --distribution "Saved/NativePatchPackager/Patches/1.0.0/1.0.1/Distribution"

# Verify archive hashes, entry integrity, and diff against previous snapshot
python Tools/PatchTool.py verify --distribution "Saved/NativePatchPackager/Patches/1.0.0/1.0.1/Distribution" --previous "Saved/NativePatchPackager/Releases/1.0.0/Distribution/BaseInfo.json"

# Apply a release or patch safely with backup and full post-apply verification
python Tools/PatchTool.py apply --install-dir "D:/TestInstall" --distribution "Saved/NativePatchPackager/Patches/1.0.0/1.0.1/Distribution" --backup-dir "D:/TestBackup"
```

## Blueprint / Python Automation (`UNativePatchPackagerSubsystem`)

```python
import unreal

sub = unreal.get_editor_subsystem(unreal.NativePatchPackagerSubsystem)
settings = sub.get_settings()
settings.mode = unreal.NativePatchPackagingMode.RELEASE
settings.version = "1.0.0"
sub.start_build(False)
```

## C++ Extension Interfaces (`IModularFeature`)

Include `INativePatchPackagerExtensions.h` and register implementations with `IModularFeatures::Get().RegisterModularFeature(...)`:

- `INativePatchIdentityProvider` — Override default `GameId`, enforce identity rules, add channel presets.
- `INativePatchExclusionProvider` — Append custom exclusion rules safely copied to worker threads.
- `INativePatchPostArchiveHook` — Validate build inputs, persist receipt metadata, and stage extra files after UAT archiving and before hashing.
- `INativePatchDeliveryProvider` — Add custom upload/delivery UI rows, toolbar actions, and console delivery commands.
