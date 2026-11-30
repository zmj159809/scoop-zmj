# sshairy

[← 返回已收录软件](../README.md#已收录软件) | [查看清单](../bucket/sshairy.json)

[Sshairy](https://github.com/Marchen-orz/sshairy) 是基于 Dart 与 Flutter 构建的轻量原生 SSH 客户端，集成分屏终端、双栏 SFTP 文件传输、端口转发、服务器状态监控，以及内置 AI 助手 Airy、手机互联（Device Link）与 MCP 工具接入能力。

```powershell
scoop install my/sshairy
sshairy
scoop update sshairy
```

从开始菜单打开「Sshairy」或运行 `sshairy`。下载地址末尾的 `#/sshairy.exe` 用于让 Scoop 固定本地文件名。

## 备注

- 仅提供 Windows x64 便携启动器（基于 .NET Framework 4.x 封装），首次运行会将应用本体解压至 `%LOCALAPPDATA%\sshairy\portable` 下的版本子目录并复用该副本；上游另有独立的 `setup.exe`（Inno Setup）当前用户安装器，其安装目录与卸载条目不适用于此清单。
- 上游桌面构建尚未做代码签名，首次运行可能出现 Windows SmartScreen 提示，请先核对软件来源后再选择「更多信息 → 仍要运行」。
- 应用启动及运行期间会向 GitHub Releases 检查新版本并弹出更新提示；建议不要通过应用内更新器下载安装，统一使用 `scoop update sshairy` 升级，以保持本地文件版本与 `scoop list` 一致。

## 卸载与残留

```powershell
scoop uninstall sshairy
```

- **C 盘文件 · 已确认有残留（根据上游源码核对）**：
  - `%APPDATA%\dev.sshairy\Sshairy`：存放主机与本地终端配置、命令片段、应用设置与快照、`logs` 诊断日志、`mcp-audit` 审计日志、单实例锁文件（`instance.lock` / `instance.port`），以及基于 Windows DPAPI 加密保存主机密码、私钥密码、AI/翻译 API Key 与 MCP 令牌的 `flutter_secure_storage.dat`。
  - `%LOCALAPPDATA%\sshairy\portable`：便携启动器首次启动及每次更新后解压并缓存的应用运行副本（按版本、架构与载荷哈希分子目录保存），不会随 `scoop uninstall sshairy` 自动清理。
  - 若曾在设置中一键接入外部 MCP 客户端（如 Claude Code、Codex、Zcode、DeepSeek Harness、Antigravity），还会在对应用户目录（如 `%USERPROFILE%\.claude`、`%USERPROFILE%\.codex`、`%USERPROFILE%\.zcode`、`%USERPROFILE%\.dsh`、`%USERPROFILE%\.gemini\config`）写入 `sshairy` 配置块与 `skills\sshairy\SKILL.md`；若曾在应用内下载更新包，文件会保存在用户下载目录。
- **注册表 · 经核对未发现（基于当前源码与便携清单分析）**。此清单使用便携单文件，不执行官方 Inno Setup 安装器，因此不会写入安装器的 `Uninstall` 注册表项；核对上游源码亦未发现应用主动写入注册表的逻辑，敏感凭据保存在上述 `%APPDATA%\dev.sshairy\Sshairy\flutter_secure_storage.dat` 中。
- 确认无其他安装实例在用且主机配置、凭据与日志不再需要后，请先备份 `%APPDATA%\dev.sshairy\Sshairy`（含加密凭据与快照），再手动删除上述目录，并按需移除外部 MCP 客户端配置中的 `sshairy` 条目。

---

[← 返回已收录软件](../README.md#已收录软件)
