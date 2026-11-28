# niubash

[← 返回已收录软件](../README.md#已收录软件) | [查看清单](../bucket/niubash.json)

[niubash](https://github.com/unixwin/niubash) 是 Windows 原生 Bash 兼容 Shell，包含 Unix 命令和 Git。

```powershell
scoop install my/niubash
niu --version
niu                    # 打开交互式 Shell
niu -c "ls -la"        # 执行单条命令
scoop update niubash
```

也可从开始菜单打开「Niubash」。`ls`、`grep` 和 `git` 等命令可在 `niu` 环境中直接使用。

## 备注

- 当前清单只将 `niu.exe` 暴露为命令行入口，避免与 Git Bash 或 MSYS2 的命令冲突。要单独调用包内的 `winuxcmd`，可在安装目录中找到 `winuxcmd\usr\bin\winuxcmd.exe`。
- 常规安装无需管理员权限。上游包未签名，首次运行可能显示 SmartScreen 提示。请先核对软件来源。
- 清单使用上游 tar.gz 包，解压时可还原 Git 和 awk 载荷使用的硬链接，并通过 `extract_dir` 定位带版本号的顶层目录。

## 卸载与残留

```powershell
scoop uninstall niubash
```

- **C 盘文件 · 已确认有残留（使用中产生的数据）**。清单提示检查 niubash 主目录（默认通常是 `%USERPROFILE%`）下的 `.niubashrc`、`.niubash_history` 和 `.niubash` 目录。设置了 `HISTFILE` 时也检查自定义历史文件。
- **注册表 · 尚未验证**。清单未定义应用专用的注册表清理操作。
- 确认配置和命令历史不再需要后，记得先备份，再手动删除。

---

[← 返回已收录软件](../README.md#已收录软件)
