# AI Whale 启动器

用自己的 ChatGPT 账号或 AI Whale 账号启动 Codex，按电脑独立选择计费分组。支持浅色和深色主题。

**[下载安装版](https://github.com/kun905/ai-whale-downloads/releases/download/v0.1.1/AI-Whale-Launcher-0.1.1-windows-x64-setup.exe)**　·　**[下载便携版](https://github.com/kun905/ai-whale-downloads/releases/download/v0.1.1/AI-Whale-Launcher-0.1.1-windows-x64-portable.zip)**　·　[全部版本与校验文件](https://github.com/kun905/ai-whale-downloads/releases)

适用于 Windows 10 / 11 x64，需 .NET Framework 4.8 和 [Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/)。安装版会添加开始菜单和桌面快捷方式。便携版请将整个 ZIP 解压到新目录，再双击 AIWhaleLauncher.exe。

| 浅色 | 深色 |
| --- | --- |
| ![浅色模式示例](screenshots/relay.png) | ![深色模式示例](screenshots/dark.png) |

图片使用示例数据。实际分组、倍率、账户余额和可用套餐以当前账号为准。

## 第一次使用

1. 点击「安装 Codex」或「安装与更新」，选择 Windows 管理的 **MSIX 版**，或独立解压的 **便携版**。也可选择本地官方 x64 MSIX 安装包。安装两种版本后，点「使用」选择下次启动的版本。
2. 选择「官方账号」，点击「添加账号」或「登录并启动 Codex」。在浏览器完成 ChatGPT 授权后，本机会记住这个账号。用「管理」给新增账号设置备注，方便以后选择。
3. 选择「AI Whale 账号」，在 [AI Whale 控制台](https://sub.aigcwhale.top/launcher) 核对配对码并确认。回到启动器选择 GPT Plus 低价、GPT Pro 标准或 GPT Pro 200，实际可用分组以账号权限为准。
4. 保存任务并完全退出已运行的 Codex，再点击启动。官方账号和 AI Whale 各有独立目录，旧配置和历史对话仍留在原目录。用旧版切换过默认配置时，可在「本机工具」中手动恢复。
5. 切换分组只影响本机后续请求。充值会打开网站收银台，请确认浏览器登录的是目标账号，付款后回到启动器刷新余额。

## 设备管理和隐私

- 启动器仅在你授权后用该账号的余额或订阅。通过 AI Whale 发出的请求会经过本站和所选上游，避免发送敏感内容。
- 每台电脑独立授权，有效期 30 天。可以为每台电脑[设置密钥额度](https://sub.aigcwhale.top/keys)，也可以随时[撤销授权](https://sub.aigcwhale.top/launcher)。只核对自己发起的配对请求。
- 安装版和便携版共用当前 Windows 用户的本机设置。设备凭证由 Windows 用户加密保护，复制便携文件夹不会带走登录。卸载前建议撤销设备并注销官方账号。卸载会保留本机账号目录。

## 更新和完整性

启动器在启动后及运行期间每 6 小时检查一次 GitHub 正式版。发现新版时会提示下载，并校验更新清单签名和文件哈希。下载后请退出旧版，再运行安装程序或解压新便携包。

本版没有 Windows Authenticode 代码签名，Windows 可能显示未知发布者。请从本仓库下载，在 PowerShell 中执行 `Get-FileHash -Algorithm SHA256 文件路径`，与发布页的 SHA256SUMS.txt 核对。校验不符请勿运行。

AI Whale 启动器为第三方工具，与 OpenAI 或 Microsoft 无隶属关系。Codex 安装包由 OpenAI 或 Microsoft Store 提供。启动器的安装管理功能部分移植自 [Codex App Manager](https://github.com/Wangnov/Codex-App-Manager)，随启动器提供 MIT 许可。
