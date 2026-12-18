# AI Whale 启动器

用自己的 ChatGPT 账号或 AI Whale 账号启动 Codex，按电脑独立选择计费分组。支持浅色和深色主题。

**[下载安装版](https://github.com/kun905/ai-whale-downloads/releases/download/v0.1.0/AI-Whale-Launcher-0.1.0-windows-x64-setup.exe)**　·　**[下载便携版](https://github.com/kun905/ai-whale-downloads/releases/download/v0.1.0/AI-Whale-Launcher-0.1.0-windows-x64-portable.zip)**　·　[全部版本与校验文件](https://github.com/kun905/ai-whale-downloads/releases)

适用于 Windows 10 / 11 x64，需 .NET Framework 4.8 和 [Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/)。安装版会添加开始菜单和桌面快捷方式。便携版请将整个 ZIP 解压到新目录，再双击 AIWhaleLauncher.exe。

| 浅色 | 深色 |
| --- | --- |
| ![浅色模式示例](screenshots/relay.png) | ![深色模式示例](screenshots/dark.png) |

图片使用示例数据。实际分组、倍率、账户余额和可用套餐以当前账号为准。

## 第一次使用

1. 打开启动器。未安装 Codex 时，点击「安装 Codex」，按 Microsoft Store 的提示完成安装。部分系统将带有 Codex 的官方桌面端显示为 ChatGPT。
2. 选择「官方账号」时可使用默认目录，也可以添加本机账号备注。每个新备注使用独立的 Codex 目录，首次使用需在官方客户端完成登录。不同版本可能复用官方登录，请核对当前身份和工作区。
3. 选择「AI Whale 账号」时点击登录。在 [AI Whale 控制台](https://sub.aigcwhale.top/launcher) 核对配对码，选择本机分组并确认。AI Whale 启动器不收集你的官方账号密码。
4. 保存任务并完全退出已运行的 Codex，再点击启动。启用 AI Whale 会备份并修改默认 config.toml，同目录的 CLI 和 IDE 也会受影响。你可以在「本机工具」中恢复官方配置。
5. 切换 AI Whale 分组后，下一次请求按新分组计费。进行中的请求继续按原分组结算。充值会打开网站收银台，请确认浏览器登录的是目标账号，付款后回到启动器刷新余额。

## 设备管理和隐私

- 启动器仅在你授权后用该账号的余额或订阅。通过 AI Whale 发出的请求会经过本站和所选上游，避免发送敏感内容。
- 每台电脑独立授权，有效期 30 天。可以为每台电脑[设置密钥额度](https://sub.aigcwhale.top/keys)，也可以随时[撤销授权](https://sub.aigcwhale.top/launcher)。只核对自己发起的配对请求。
- 安装版和便携版共用当前 Windows 用户的本机设置。设备凭证由 Windows 用户加密保护，复制便携文件夹不会带走登录。卸载前建议撤销设备并恢复官方配置。卸载会保留本机账号目录。

## 更新和完整性

启动器在启动后及运行期间每 6 小时检查一次 GitHub 正式版。发现新版时会提示下载，并校验更新清单签名和文件哈希。下载后请退出旧版，再运行安装程序或解压新便携包。

首版没有 Windows Authenticode 代码签名，Windows 可能显示未知发布者。请从本仓库下载，在 PowerShell 中执行 `Get-FileHash -Algorithm SHA256 文件路径`，与发布页的 SHA256SUMS.txt 核对。校验不符请勿运行。

AI Whale 启动器为第三方工具，与 OpenAI 或 Microsoft 无隶属关系。Codex 由官方商店提供，未打包在本仓库中。
