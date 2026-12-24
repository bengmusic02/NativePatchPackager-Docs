# Native Patch Packager

**Native Patch Packager** is a Windows (Win64) Unreal Editor plugin that builds verified full releases and cumulative delta patches using Unreal Engine's native `BuildCookRun` pipeline, then exports SHA-256-verified ZIP64 distribution packages with full installation manifests and explicit deletion lists.

## Why Use Native Patch Packager?

While Unreal's built-in Project Launcher creates raw native patch containers (`*_P.pak/.utoc/.ucas`), its archive still bundles the entire original game installation. Native Patch Packager bridges the gap between native cooking and real-world patch delivery:

- **Full-Installation SHA-256 Diffing**: Compares the assembled archive against the previous delivered `BaseInfo.json` snapshot, capturing changed containers, executables, DLLs, and loose files while recording removed files in `Deleted`.
- **Immutable Baseline Protection**: Writes validated build receipts (`NativePatchPackager.json`) and verifies engine version, target, build configuration, IoStore, compression, and chunk settings before allowing patch creation.
- **Streaming ZIP64 & Read-Back Verification**: Uses engine-bundled `libzip` and Windows CNG (`bcrypt.lib`) to hash, compress, and verify multi-GiB containers without buffering whole files in memory.
- **Automatic Disk Cleanup**: Safely removes temporary `Stage/` folders and older verified patch `Archive/` directories after a successful commit (refusing symlinks/junctions and never touching full Release archives or `<Project>/Releases`).
- **Quick Version Controls**: Two-, three-, or four-segment numeric increment buttons and snapshot-based reset.
- **Zero-Dependency CLI Tool**: Includes `Tools/PatchTool.py` (`inspect`, `verify`, `apply`) to test and apply distributions end-to-end without any external service.
- **CI/CD & Extension Ready**: Exposes `UNativePatchPackagerSubsystem` (Blueprint/Python), console commands, manual Post-Export hooks (`rclone`, `aws s3`, custom scripts), and four `IModularFeature` C++ extension interfaces.

## Supported Platforms & Requirements

- **Development (Editor) Platform**: Windows (Win64)
- **Target Build Platform**: Windows (Win64) Game targets (C++ and Blueprint-only projects; Shipping or Development configurations)
- **Not Supported**: Dedicated Server, Client-only targets, HTTP chunk install data, macOS/Linux Editor

## Quick Start

1. Place `NativePatchPackager` under `<YourProject>/Plugins/NativePatchPackager`.
2. Build your Editor target and enable **Native Patch Packager** in the Plugins window.
3. Open **Tools > Native Patch Packager**.
4. Configure **Project Settings > Packaging** (select Shipping for customer builds, enable Pak or IoStore).
5. **First Release**: Set **Mode** to `Release`, **New Version** to `1.0.0`, click the eye icon to preview the UAT command, and click **Build Release**.
6. **Delta Patch**: Modify and save project content, set **Mode** to `Patch`, keep **Native Release Version** set to `1.0.0`, pick the previous snapshot from **Snapshot Quick Pick** (or `Previous Delivered BaseInfo`), increment **New Version** to `1.0.1`, and click **Build Patch**.
7. **Verify & Apply Locally**:
   ```powershell
   python Tools/PatchTool.py verify --distribution "Saved/NativePatchPackager/Patches/1.0.0/1.0.1/Distribution" --previous "Saved/NativePatchPackager/Releases/1.0.0/Distribution/BaseInfo.json"
   python Tools/PatchTool.py apply --install-dir "D:/TestInstall" --distribution "Saved/NativePatchPackager/Patches/1.0.0/1.0.1/Distribution"
   ```

## Console Commands

```text
NativePatchPackager.Build [exit]
NativePatchPackager.Export <completed-build-directory> [exit]
NativePatchPackager.PostExport <distribution-directory> [exit]
NativePatchPackager.Deliver <provider-args...> [exit]
NativePatchPackager.Cancel
```

When `exit` is passed, inspect the log for `NATIVE_PATCH_PACKAGER_RESULT=SUCCESS` or `FAILURE`.

## Documentation

- [Manifest Schema, CLI & Extension API Reference](Docs/ManifestSchema.md)
- [中文使用说明](README.zh-CN.md)

## Third-Party Notices

- `libzip` (BSD 3-Clause) — see the installed plugin's `Resources/ThirdPartyNotices/libzip_LICENSE.txt`
- `zlib` (zlib License) — see the installed plugin's `Resources/ThirdPartyNotices/madler_zlib.license`
- Hashing uses the native Windows Cryptography Next Generation (`bcrypt.lib`) API.

## Customer Support

Report questions or bugs through [GitHub Issues](https://github.com/bengmusic02/NativePatchPackager-Docs/issues). Include the plugin version, Unreal Engine version, target platform, steps to reproduce, and relevant redacted logs. Do not post license keys, private project data, or credentials. This repository contains documentation only, not the commercial plugin source or distribution.
