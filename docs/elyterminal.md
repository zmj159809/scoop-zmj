# elyterminal

[← 返回已收录软件](../README.md#已收录软件) | [查看清单](../bucket/elyterminal.json)

[ELYTerminal](https://github.com/ELY-Open-Source/ELYTerminal) 是基于 Rust、GPUI 与 Ely 组件开发的跨平台终端模拟器，集成会话分组、分栏窗格、Shell 集成、文件树与 Git 面板，并支持 Kitty 图形协议及 `elyterminal ctl` 命令行控制。

```powershell
scoop install my/elyterminal
elyterminal
elyterminal -d D:\project
scoop update elyterminal
```

从开始菜单打开「ELYTerminal」或运行 `elyterminal`。包内随附运行所需的 `conpty.dll`、`OpenConsole.exe` 与 `OpenConsoleProxy.dll`。

## 备注

- 要求 Windows 10 或更高版本（x64），或 Windows 11（ARM64）。上游构建未做代码签名，首次运行可能出现 SmartScreen 提示，请先核对软件来源。
- 建议在「设置 → 终端」关闭「自动检查更新」，避免应用内更新直接替换 Scoop 版本目录中的文件，统一通过 `scoop update elyterminal` 升级。
- 若需通过 `elyterminal ctl` 读取或控制运行中的会话，需在「设置 → 终端」开启「命令行控制」；由于 Windows 发布版为 GUI 子系统程序，调用 `elyterminal ctl` 时请配合管道或重定向查看输出（例如 `elyterminal ctl sessions | Out-Host`）。
- 若在「设置 → 终端」手动启用了「资源管理器菜单」或「默认终端」，卸载或跨版本升级前建议先在应用设置中移除或还原。

## 卸载与残留

```powershell
scoop uninstall elyterminal
```

- **C 盘文件 · 已确认有残留（根据上游源码与文档）**。程序在 `%APPDATA%\ELYTerminal` 保存 `settings.json`、`sessions.json`（以及开启命令行控制时写入的 `control` 端口/令牌文件），并在 `%LOCALAPPDATA%\ELYTerminal` 写入 `shell-integration` 集成脚本与 `updates` 更新下载缓存；这些数据在卸载后保留。
- **注册表 · 已确认有残留（仅当在设置中手动启用系统集成时）**。便携 ZIP 清单不执行官方安装程序，默认不写入注册表；若曾在「设置 → 终端」手动添加「资源管理器菜单」，会写入 `HKCU\Software\Classes\Directory\shell\ELYTerminal`、`HKCU\Software\Classes\Directory\Background\shell\ELYTerminal` 并修改 `HKCU\Environment` 的 `Path`；若曾设为「默认终端」，会写入 `HKCU\Console\%%Startup`（`DelegationConsole`、`DelegationTerminal`）及 `HKCU\Software\Classes\CLSID` / `Interface` 下的相关 COM 注册项（可在设置中移除或还原）。
- 确认无其他安装实例在用且配置与会话记录不再需要后，请先备份上述文件，再手动清理。

---

[← 返回已收录软件](../README.md#已收录软件)
