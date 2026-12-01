# wenxi

[← 返回已收录软件](../README.md#已收录软件) | [查看清单](../bucket/wenxi.json)

[文析助手（AsterLink）](https://github.com/z7786/wenxi) 是一款免费、开源的跨平台聚合网盘解析、管理与文件传输应用（基于 Flutter、Gopeed 与 media_kit 构建），支持主流网盘分享链接与口令解析、多账号管理、HTTP / BT / ED2K 文件传输、内置播放及局域网设备互联。

```powershell
scoop install my/wenxi
wenxi
scoop update wenxi
```

从开始菜单打开「文析助手」，或在终端中运行 `wenxi` / `asterlink`。

## 备注

- 要求 Windows 10 或 Windows 11（支持 x64 与 ARM64）；当前清单使用上游便携 ZIP，不运行 `setup.exe` 安装器。
- 网页登录网盘依赖系统已安装的 Microsoft Edge WebView2 Runtime；若系统缺少该组件，请安装后再重启应用，或改用手动登录。
- 上游 Windows 构建尚未做代码签名，首次运行可能出现 Windows SmartScreen 提示，请先核对软件来源后再选择「更多信息 → 仍要运行」。
- 如应用内弹出新版本更新提示，建议不要通过应用内下载覆盖安装，统一使用 `scoop update wenxi` 升级，以保持版本与 `scoop list` 一致（上游 tag 中的构建号 `+N` 在本清单中映射为 `.N`）。

## 卸载与残留

```powershell
scoop uninstall wenxi
```

- **C 盘文件 · 已确认有残留（根据上游源码 `windows/runner/Runner.rc`、`lib/app_services.dart` 与 `lib/platform/windows_webview.dart` 核对）**：
  - `%APPDATA%\com.asterlink\文析助手\AsterLink`（由 `getApplicationSupportDirectory()` 结合 `Runner.rc` 中的 `CompanyName` / `ProductName` 解析并拼接 `AsterLink` 得到）：存放应用设置、已登录网盘账号凭据、收藏与解析历史、Gopeed 加密传输数据库（`gopeed` / `gopeed-*`）、`webview` 登录环境、`downloads` 临时缓存（含局域网与跨网盘中转缓存）、单实例锁 `instance.lock` 及本地日志。
  - `%LOCALAPPDATA%\WenxiAssistant\WebView2`：当主 WebView2 登录环境异常时生成的恢复目录（`login-*`）。
  - `%USERPROFILE%\Downloads\AsterLink`（如未在设置中更改保存位置）：默认下载目录。
- **注册表 · 经核对未发现（基于便携 ZIP 清单与上游源码分析）**。便携 ZIP 不执行官方安装器，不会写入卸载注册表项；核对上游 Windows 源码亦未发现应用主动写入注册表项。
- `%APPDATA%\com.asterlink\文析助手\AsterLink` 包含已登录网盘账号凭据与传输任务记录，确认无其他安装实例在用且不再需要后，请先备份再手动清理上述目录。

---

[← 返回已收录软件](../README.md#已收录软件)
