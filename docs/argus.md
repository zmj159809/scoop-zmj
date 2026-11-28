# argus

[← 返回已收录软件](../README.md#已收录软件) | [查看清单](../bucket/argus.json)

[Argus](https://github.com/Ray-lea/Argus) 可查看进程、性能、历史记录、文件锁、网络连接、服务和启动项，也可在托盘、桌面或任务栏显示监控信息。

```powershell
scoop install my/argus
scoop update argus
```

从开始菜单打开「Argus」或运行 `argus`。默认用 `Ctrl+Alt+Esc` 显示或隐藏窗口。

## 备注

- 当前清单使用 x64 便携版，要求 Windows 10 22H2（build 19045）或 Windows 11，以及支持 DirectX 11 的显卡。Windows ARM64 上的运行依赖 x64 模拟支持。
- 两个 Argus 版本共用账户下的配置和历史记录。若曾手动启用特权服务、PawnIO 或任务管理器替换，请在卸载前通过 Argus 设置关闭并移除。升级后特权服务副本未同步时，在「设置 → 权限 → 特权服务」中更新。
- 下载地址末尾的 `#/argus.exe` 用于让 Scoop 固定本地文件名。

## 卸载与残留

```powershell
scoop uninstall argus
```

- **C 盘文件 · 已确认有残留（使用中产生的数据）**。清单提示检查 `%APPDATA%\dev.argus.taskmanager` 的设置、界面偏好，以及 `%LOCALAPPDATA%\dev.argus.taskmanager` 的日志和历史记录。如修改过历史记录路径，也检查自定义位置。
- **注册表 · 尚未验证**。便携清单不执行安装器，也不自动启用任务管理器替换。手动开启系统集成的情况请优先通过应用设置还原。
- 两个版本都不再使用且确认数据不再需要后，记得先备份，再手动清理上述文件。

---

[← 返回已收录软件](../README.md#已收录软件)
