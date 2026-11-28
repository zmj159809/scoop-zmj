# elyoffice

[← 返回已收录软件](../README.md#已收录软件) | [查看清单](../bucket/elyoffice.json)

[ElyOffice](https://office.elygpui.com)（[GitHub 仓库](https://github.com/ELY-Open-Source/ElyOffice)）是基于 Rust 与 GPUI 开发的离线优先桌面办公与效率套件，集成 ElyDoc（文档）、ElyTable（表格）、ElyShow（演示）、ElyPDF（PDF）、ElyMail（邮件）、ElyTree（Git 客户端）与 ElyMark（Markdown 笔记）七款应用。

```powershell
scoop install my/elyoffice
ely-doc
scoop update elyoffice
```

安装后可从开始菜单打开「ElyDoc」「ElyTable」「ElyShow」「ElyPDF」「ElyMail」「ElyTree」「ElyMark」，也可在终端直接运行 `ely-doc`、`ely-table`、`ely-show`、`ely-pdf`、`ely-mail`、`ely-tree` 或 `ely-mark`。

## 备注

- 当前清单使用上游 x64 安装包解包运行，上游未提供 Windows 原生 ARM64 构建；Windows ARM64 设备需依赖系统 x64 模拟支持。
- 上游安装包未作代码签名，首次运行可能出现 SmartScreen 提示，请先核对软件来源。
- 建议关闭应用内自动更新（如有），统一通过 `scoop update elyoffice` 升级。清单通过 `#/dl.7z` 直接解包共享目录结构，并在 `post_install` 中仅校验并移除安装包内的 `$PLUGINSDIR` 与只含 `uninstall.exe` 的 NSIS 临时目录。

## 卸载与残留

```powershell
scoop uninstall elyoffice
```

- **C 盘文件 · 已确认有残留（本机与上游说明）**。本机核查已存在 `%LOCALAPPDATA%\ElyOffice` 目录；另据上游仓库讨论说明，配置及邮件等本地数据也会保存在 `%APPDATA%\ElyOffice` 下。常规卸载仅移除 Scoop 版本目录与快捷方式，上述目录会在卸载后保留。
- **注册表 · 经核对未发现（Scoop 解包模式下）**。本清单不执行 NSIS 官方安装程序，不会写入安装器卸载项；本机核查 `HKCU\Software` 也未发现 `Ely*` 专用注册表项。
- 确认无其他安装实例在用且应用配置、缓存与邮件等本地数据不再需要后，请先备份再手动清理上述目录；若有自定义工作或文档目录，请一并核对。

---

[← 返回已收录软件](../README.md#已收录软件)
