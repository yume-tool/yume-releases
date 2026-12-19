<div align="center">

# Yume

**让 CHUNITHM PC 的启动、练习和游玩辅助更顺手**

[下载最新版本](https://github.com/yume-tool/yume-releases/releases/latest) · [查看全部版本](https://github.com/yume-tool/yume-releases/releases) · [报告问题](https://github.com/yume-tool/yume-releases/issues/new/choose)

面向 Windows 10 / 11 x64 的本地桌面工具

</div>

## 下载

前往[最新版本](https://github.com/yume-tool/yume-releases/releases/latest)，普通玩家只需要选择以下其中一种。

| 文件 | 适合场景 |
| --- | --- |
| `Yume-<版本>-win-x64-Setup.exe` | **安装版，推荐大多数玩家使用**。支持安装、覆盖更新和桌面快捷方式。 |
| `Yume-<版本>-win-x64.zip` | **便携版**。完整解压到合适的目录后运行 `Yume.exe`。 |

同一版本页面提供的 `.sha256` 文件可以用来核对下载完整性。

页面中还会出现 `native-*`、`runtime-*`、`shell-*`、`web-*` 和 `release-manifest.*` 等拆分资源。这些文件由更新程序使用，普通玩家不需要单独下载、解压或组合它们。

## Yume 能做什么

- **启动游戏**　管理多个游戏目录和启动配置，从启动台直接进入游戏。
- **曲中练习**　按需使用跳转、循环、变速、延迟调整和练习控制。
- **游玩辅助**　查看练习状态、判定反馈和偏差结果，让调整过程更直观。
- **本地运行**　配置和日志保存在本机，不依赖在线服务器才能使用。

## 快速开始

1. 下载并安装 Yume，或解压便携版。
2. 打开 Yume，在「启动台」选择游戏的 `bin` 目录。
3. 根据需要启用模块，然后启动游戏。

Yume 不包含游戏本体、游戏资源或第三方启动组件。请先准备好自己已有的游戏环境，并确认其中包含 `chusanApp.exe` 和可用的启动配置。

## 使用说明

- 选曲、游玩和结算仍通过实体手台操作。
- 键盘主要用于 Yume 桌面端和游戏内面板。默认 `F2` 收起或展开面板，`F1` 隐藏或恢复面板内容。
- Yume 的设置和日志默认保存在 `%LOCALAPPDATA%\Yume`，覆盖更新会保留已有设置。
- 如果系统没有可用的 WebView2 运行环境，Yume 会在启动时提示安装或修复。

## 遇到问题

请优先在 Yume 的「诊断」页导出自动脱敏的反馈包，然后[创建 Issue](https://github.com/yume-tool/yume-releases/issues/new/choose)。尽量附上以下信息。

- Yume 版本和游戏版本。
- 可以稳定复现的操作步骤。
- 预期结果和实际结果。
- 截图、错误信息或诊断反馈包。

请不要上传游戏本体、账号信息、密钥、完整私人配置或未脱敏的日志。Issue 中缺少信息时，我们会再向你询问。

## 其他交流

也可以加入官方 QQ 测试群 **1138899732**。如果问题涉及启动失败、面板不显示或异常退出，建议同时提供诊断反馈包。

<div align="center">

Yume 目前处于持续完善中，感谢每一份实际体验和反馈。

</div>
