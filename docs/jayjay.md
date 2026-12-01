# jayjay

[← 返回已收录软件](../README.md#已收录软件) | [查看清单](../bucket/jayjay.json)

[JayJay](https://github.com/hewigovens/jayjay)（主页：[jayjay.hewig.dev](https://jayjay.hewig.dev)）是面向 Jujutsu（`jj`）的原生图形界面客户端，Windows 端基于 Rust 与 GPUI 构建，支持变更 DAG 图、并排与统一差异对比、interdiff、按区块代码审阅、提交拆分与合并冲突编辑器，并附带 `jayjay` 命令行入口。

```powershell
scoop install my/jayjay
jayjay --version
jayjay .
scoop update jayjay
```

从开始菜单打开「JayJay」（`jayjay-gpui.exe`），或在终端中运行 `jayjay` 打开当前仓库、查看 `jayjay config` 配置提示或执行 `jayjay review` 等子命令。

## 备注

- 要求 Windows 10（1903 及以上）或 Windows 11（x64 与 ARM64），且需要可用的 Direct3D 11 图形驱动。
- 便携压缩包内不包含 `jj` 本体，请提前单独安装 Jujutsu（如 `scoop install jj` 或 `winget install jj-vcs.jj`）并确保 `jj.exe` 位于 `PATH` 中；Git 及可选的 `gh`、`glab`、AI 工具亦需自行安装并完成认证。
- 上游 Windows 便携版目前为 beta 测试构建且尚未进行代码签名，首次运行可能触发 SmartScreen 提示，请先核对软件来源后再放行。
- Windows 便携版不带内置自动更新，请统一通过 `scoop update jayjay` 升级；另注意上游应用本体与打包代码采用 BSL-1.1 协议（将于 2030-03-23 转为 Apache-2.0），核心 Rust crates 采用 Apache-2.0 协议。

## 卸载与残留

```powershell
scoop uninstall jayjay
```

- **C 盘文件 · 已确认有残留（根据上游源码 `crates/jayjay-primitives/src/app_dirs.rs`、`log_file.rs` 与 `dist/windows/README.txt` 核对）**：
  - `%APPDATA%\hewig\jayjay\config`：存放应用配置文件 `config.toml` 与最近打开的仓库列表。
  - `%APPDATA%\hewig\jayjay\data`：存放滚动运行日志（`logs\jayjay.log` / `jayjay.1.log`）等应用数据。
  - `%LOCALAPPDATA%\hewig\jayjay\cache`：存放应用缓存。
  - 如曾按 `jayjay config` 输出手动修改 Jujutsu 用户配置（例如 `%APPDATA%\jj\config.toml`），卸载后不会自动还原。
- **注册表 · 经核对未发现（基于便携 ZIP 清单与上游源码分析）**。便携 ZIP 不运行安装器，`cli_install.rs` 仅支持 Linux，核对 Windows 相关源码未发现主动写入注册表项。
- 确认无其他安装实例在用且配置与日志不再需要后，请先备份 `%APPDATA%\hewig\jayjay\config` 再手动删除上述目录，并按需还原 `jj` 配置。

---

[← 返回已收录软件](../README.md#已收录软件)
