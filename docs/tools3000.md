# tools3000

[← 返回已收录软件](../README.md#已收录软件) | [查看清单](../bucket/tools3000.json)

[Tools3000](https://github.com/yuan278501381/Tools3000) 是基于 C++20 与 Rust 的轻量原生 Windows 桌面效率工具集，集成文件/应用/书签即时搜索、空格预览、剪贴板历史、文本扩展、文件锁定解锁、滚动截图与离线 OCR、自动缩放录屏、全局鼠标手势和 Picasa 风格看图等功能。

```powershell
scoop install my/tools3000
scoop update tools3000
```

从开始菜单打开「Tools3000」或运行 `tools3000`，也可在终端使用 `tools3000-cli`。

## 备注

- 要求 Windows 10 / 11 / Server（x64），界面依赖系统 Microsoft Edge WebView2 Runtime。
- 清单通过 `persist` 持久化 `.tools3000` 目录（位于 `<Scoop 根目录>\persist\tools3000`），`config.json`、日志、统计数据、剪贴板历史、离线 OCR 模型与 WebView2 运行数据均保存在该持久化目录中，不会写入系统用户目录，升级时自动保留。
- 建议关闭应用内自动更新，统一通过 `scoop update tools3000` 升级。首次运行若出现 SmartScreen 提示，请先核对软件来源。

## 卸载与残留

```powershell
scoop uninstall tools3000
```

- **C 盘文件 · 经核对未发现（便携模式下）**。核对上游文档与便携包结构，便携模式仅读写程序目录下的持久化数据目录，不写入 `%LOCALAPPDATA%\Tools3000`。常规卸载默认保留 `<Scoop 根目录>\persist\tools3000`（Scoop 装在默认路径 `%USERPROFILE%\scoop` 时位于 C 盘，装在其他盘时位于对应盘符；可用 `scoop uninstall --purge tools3000` 清理）。若曾在非便携模式下运行过独立版本，也请检查 `%LOCALAPPDATA%\Tools3000`。
- **注册表 · 尚未验证**。便携清单不执行官方安装程序，也不主动写入安装器注册表项；但若在软件设置中手动开启了开机自启或 File Locksmith 右键菜单等系统集成，卸载前请先在应用设置中关闭。
- 确认无其他安装实例在用且数据不再需要后，请先备份配置、剪贴板与统计数据，再手动清理上述目录。

---

[← 返回已收录软件](../README.md#已收录软件)
