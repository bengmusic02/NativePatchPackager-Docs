# Native Patch Packager 中文使用说明

**Native Patch Packager** 是一款面向 Windows (Win64) 的 Unreal Editor 插件，基于引擎原生 `BuildCookRun` 流程构建经过校验的完整发布包和累积增量补丁，并导出包含完整文件 SHA-256 清单和删除列表的 ZIP64 交付包。

## 核心特性

- **完整安装级 SHA-256 差分**：将组装后的 Archive 与上一交付快照 `BaseInfo.json` 对比，同时涵盖容器、EXE/DLL 和散文件变更，并生成 `Deleted` 删除清单。
- **基线回执与兼容性保护**：在构建完成后写入 `NativePatchPackager.json` 回执，补丁构建前严格校验引擎版本、目标、构建配置、IoStore、压缩和分块选项。
- **流式 ZIP64 与回读校验**：复用引擎内置 `libzip` 与 Windows CNG (`bcrypt.lib`)，支持 4 GiB+ 大文件流式哈希、压缩与解压回读校验。
- **自动安全清理**：交付包提交成功后自动清理临时 `Stage` 与同一原生基线下旧的已验证补丁 `Archive`（拒绝符号链接/联接点，永不删除完整 Release 和 `<项目>/Releases`）。
- **无依赖补丁 CLI 工具**：附带 `Tools/PatchTool.py`（`inspect` / `verify` / `apply`），零外部依赖即可完成本地校验与合并测试。
- **自动化与扩展接口**：提供 `UNativePatchPackagerSubsystem`（Blueprint/Python）、控制台命令、手动导出后命令钩子（如 `rclone` / `aws s3`）以及 4 个 C++ `IModularFeature` 扩展接口。

## 快速上手

1. 将 `NativePatchPackager` 放入 `<项目>/Plugins/NativePatchPackager`。
2. 编译编辑器目标并在插件管理器中启用 **Native Patch Packager**。
3. 打开 **工具 > Native Patch Packager**。
4. 在 **项目设置 > 打包** 中配置目标平台与配置（客户交付请选择 `Shipping`）。
5. **首次完整发布**：`Mode` 选 `Release`，`New Version` 填 `1.0.0`，点击眼睛图标预览 UAT 命令后点击 **Build Release**。
6. **后续增量补丁**：修改内容后，`Mode` 选 `Patch`，保持 `Native Release Version` 为 `1.0.0`，通过 **Snapshot Quick Pick** 选择上一交付快照，递增版本号为 `1.0.1` 并点击 **Build Patch**。
7. 使用 `Tools/PatchTool.py` 验证和合并：
   ```powershell
   python Tools/PatchTool.py verify --distribution "Saved/NativePatchPackager/Patches/1.0.0/1.0.1/Distribution" --previous "Saved/NativePatchPackager/Releases/1.0.0/Distribution/BaseInfo.json"
   python Tools/PatchTool.py apply --install-dir "D:/TestInstall" --distribution "Saved/NativePatchPackager/Patches/1.0.0/1.0.1/Distribution"
   ```

## 更多文档

- [清单 Schema、CLI 与 C++/Python 扩展参考](Docs/ManifestSchema.md)
- [English Documentation](README.md)
