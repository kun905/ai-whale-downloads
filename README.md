# AI Whale 启动器

用自己的 ChatGPT 账号或 AI Whale 账号启动 Codex，按电脑独立选择计费分组。支持浅色和深色主题。

**[下载安装版](https://github.com/kun905/ai-whale-downloads/releases/download/v0.1.4/AI-Whale-Launcher-0.1.4-windows-x64-setup.exe)**　·　**[下载便携版](https://github.com/kun905/ai-whale-downloads/releases/download/v0.1.4/AI-Whale-Launcher-0.1.4-windows-x64-portable.zip)**　·　[全部版本与校验文件](https://github.com/kun905/ai-whale-downloads/releases)

> **当前正式版**　[v0.1.4 安装包和便携包](https://github.com/kun905/ai-whale-downloads/releases/tag/v0.1.4) · [对应的公开源码](https://github.com/kun905/ai-whale-launcher-open/tree/v0.1.4)（AGPL-3.0）
> 正式版默认同步本机对话和项目文件夹。升级后完全退出 Codex，通过启动器再打开即可补回已有对话的项目归属。可在「本机工具 → 本机对话同步」单独关闭项目同步。原目录只读，不复制项目文件或授予信任。如需隔离，请在首次启动前关闭总开关。续聊上下文会发给所选服务商。从测试版升级后请打开正式版快捷方式，原账号和设置会保留。

适用于 Windows 10 / 11 x64，需 .NET Framework 4.8 和 [Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/)。安装版可选择启动器的安装路径，建议使用独立的空文件夹。升级会沿用已登记的路径。便携版请将整个 ZIP 解压到新目录，再双击 AIWhaleLauncher.exe。

| 浅色 | 深色 |
| --- | --- |
| ![浅色模式示例](screenshots/relay.png) | ![深色模式示例](screenshots/dark.png) |

图片使用示例数据。实际分组、倍率、账户余额和可用套餐以当前账号为准。

## 第一次使用

1. 没安装 Codex 时，启动器会先显示安装向导。选 Windows 管理的 **MSIX 版**或独立解压的 **便携版**，点「安装 Codex」。下载和解压可查看进度。检测通过后会自动进入账号页。已有 Codex 时可选择程序或文件夹，已有官方 x64 MSIX 文件也可以从本地安装。
2. 选择「官方账号」，点击「添加账号」或「登录并启动 Codex」。在浏览器完成 ChatGPT 授权后，本机会记住这个账号。用「管理」给新增账号设置备注，方便以后选择。
3. 选择「AI Whale 账号」→「在此窗口登录」，在本站的私密登录窗口输入中转站邮箱和密码。完成验证，核对窗口上方的配对码，再确认授权。登录后在启动器选择 GPT Plus 低价、GPT Pro 标准或 GPT Pro 200，实际可用分组以账号权限为准。
4. 保存任务并完全退出已运行的 Codex，再点击启动。官方账号和 AI Whale 各有独立目录，旧配置和历史对话仍留在原目录。用旧版切换过默认配置时，可在「本机工具」中手动恢复。
5. 切换分组只影响本机后续请求。充值会打开网站收银台，请确认浏览器登录的是目标账号，付款后回到启动器刷新余额。

**遇到登录问题时**，可点登录窗口上方的「浏览器登录」，沿用本次配对。配对码有效期 5 分钟。网页提示登录时，登录后会继续打开授权页。若配对码不一致，请直接取消。

## 设备管理和隐私

- 站内登录使用 sub.aigcwhale.top 的页面。启动器不保存站内密码。ChatGPT 账号仍通过官方程序打开系统浏览器登录。
- 启动器仅在你授权后用该账号的余额或订阅。通过 AI Whale 发出的请求会经过本站和所选上游，避免发送敏感内容。
- 每台电脑独立授权，有效期 30 天。可以为每台电脑[设置密钥额度](https://sub.aigcwhale.top/keys)，也可以随时[撤销授权](https://sub.aigcwhale.top/launcher)。只核对自己发起的配对请求。
- 安装版和便携版共用当前 Windows 用户的本机设置。设备凭证由 Windows 用户加密保护，复制便携文件夹不会带走登录。卸载前建议撤销设备并注销官方账号。卸载会保留本机账号目录。

## 更新和完整性

启动器在启动后及运行期间每 6 小时检查一次 GitHub 正式版。发现新版时会提示下载，并校验更新清单签名和文件哈希。下载后请退出旧版，再运行安装程序或解压新便携包。

本版没有 Windows Authenticode 代码签名，Windows 可能显示未知发布者。请从本仓库下载，在 PowerShell 中执行 `Get-FileHash -Algorithm SHA256 文件路径`，与发布页的 SHA256SUMS.txt 核对。校验不符请勿运行。

AI Whale 启动器为第三方工具，与 OpenAI 或 Microsoft 无隶属关系。Codex 安装包由 OpenAI 或 Microsoft Store 提供。启动器的安装管理功能部分移植自 [Codex App Manager](https://github.com/Wangnov/Codex-App-Manager)，随启动器提供 MIT 许可。启动器按 AGPL-3.0 发布，部分功能移植自 [Codex++](https://github.com/BigPizzaV3/CodexPlusPlus)，详见[许可与来源](https://github.com/kun905/ai-whale-launcher-open/blob/v0.1.4/NOTICE.md)。

若对话只显示首句或缺少回复，请退出 Codex，在启动器的「本机工具 → 本机对话同步」开启「导入原有记录」并点击「立即同步」。请保留原来的 .codex 目录。
