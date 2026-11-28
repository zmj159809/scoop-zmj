# cloudy

[← 返回已收录软件](../README.md#已收录软件) | [查看清单](../bucket/cloudy.json)

[Cloudy](https://github.com/nya-owo/cloudy)（原名 Cloud-nya）是使用 Go 和 MyGo 原生界面的第三方网易云音乐客户端。

```powershell
scoop install my/cloudy
scoop update cloudy
```

从开始菜单打开「Cloudy」或运行 `cloudy`。打开客户端后可扫码登录。在「设置 → 下载与缓存 → 本地音乐」中添加音乐目录，也可以直接拖入文件或文件夹。

## 备注

- 上游未签名，首次运行可能显示 SmartScreen 提示。请先核对软件来源。
- 建议在「设置 → 关于」关闭应用内自动更新，统一由 Scoop 更新，以保持文件版本和 `scoop list` 一致。
- 清单使用上游可直接解压运行的 tar.gz 更新包。上游另有 EXE 安装器，其安装目录和注册表行为不适用于此清单。

## 卸载与残留

```powershell
scoop uninstall cloudy
```

- **C 盘文件 · 已确认有残留（使用中产生的数据）**。清单提示检查 `%APPDATA%\Cloudy` 的设置和播放数据、`%LOCALAPPDATA%\Cloudy` 的默认缓存，以及自定义缓存和下载目录。
- **注册表 · 尚未验证**。此清单使用便携更新包。登录凭据由系统保存，需要清除时请在卸载前从 Cloudy 退出账号。
- 确认文件不再需要后，记得先备份设置和需要保留的下载歌曲，再手动清理。

---

[← 返回已收录软件](../README.md#已收录软件)
