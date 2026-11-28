# arke

[← 返回已收录软件](../README.md#已收录软件) | [查看清单](../bucket/arke.json)

[Arke](https://github.com/Koimsurai/Arke) 是基于 Rust 与 GPUI 开发的 Windows 文件管理器，支持全盘即时索引搜索（可选 NTFS MFT / USN 日志后台服务）、大目录秒开、进程隔离的 Shell 扩展以及 SFTP / WebDAV 远程位置。

```powershell
scoop install my/arke
arke
scoop update arke
```

从开始菜单打开「Arke」或运行 `arke`。下载地址末尾的 `#/arke.exe` 用于让 Scoop 固定本地文件名。

## 备注

- 要求 Windows 10 或 Windows 11，提供 x64 与 ARM64 便携单文件；上游另有独立安装包，其「设置 → 应用」安装条目不适用于此清单。
- 上游构建尚未代码签名，首次运行可能出现 SmartScreen 提示，请先核对软件来源。
- 建议关闭应用内更新检查，统一通过 `scoop update arke` 升级，以保持文件版本与 `scoop list` 一致。
- 仅当在应用内开启后台索引服务（Settings → Search → Live updates）时才会申请管理员权限。若曾启用「Open folders in Arke」默认文件夹接管，卸载前请先在设置中关闭或运行 `arke --restore-explorer` 恢复原有文件夹打开方式。

## 卸载与残留

```powershell
scoop uninstall arke
```

- **C 盘文件 · 已确认有残留（根据上游文档）**。程序在 `%APPDATA%\Arke` 保存应用配置与文件夹接管备份 `folder-handler-backup.json`，并在 `%LOCALAPPDATA%\Arke` 保存搜索索引、`arke.log` 日志和更新下载缓存；若在应用设置中开启了开机启动或开始菜单快捷方式，会在对应用户目录生成快捷方式。若勾选记住 SFTP / WebDAV 密码，凭据保存在 Windows 凭据管理器。
- **注册表 · 已确认有残留（仅当在设置中手动启用可选功能时）**。便携清单不执行官方安装程序，默认不写入注册表；若手动启用了「Open folders in Arke」，会在 `HKCU\Software\Classes` 写入 `Folder` 的 `open`/`explore` 动词（及可选的 `Win+E` 处理项）；若手动安装了后台索引服务，Windows 会在 `HKLM\SYSTEM\CurrentControlSet\Services\ArkeIndex` 注册服务项。
- 卸载前建议先在 Arke 设置中关闭已启用的服务与文件夹接管（或先运行 `arke --restore-explorer`；也可按上游文档说明先运行 `arke --uninstall --keep-settings` 移除服务与集成但保留 exe 由 Scoop 卸载）。确认不再需要后，先备份配置再手动清理上述目录与凭据。

---

[← 返回已收录软件](../README.md#已收录软件)
