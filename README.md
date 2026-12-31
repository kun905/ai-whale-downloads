# AI Whale 启动器

用自己的 ChatGPT 账号或 AI Whale 账号启动 Codex，按电脑独立选择计费分组。支持浅色和深色主题。

**[官网下载页](https://sub.aigcwhale.top/launcher-updates/)**　·　**[下载安装版](https://sub.aigcwhale.top/launcher-updates/setup.exe)**　·　**[下载便携版](https://sub.aigcwhale.top/launcher-updates/portable.zip)**　·　[GitHub 备用下载与校验文件](https://github.com/kun905/ai-whale-downloads/releases/latest)

> **当前正式版**　[v0.9.0 安装包和便携包](https://github.com/kun905/ai-whale-downloads/releases/tag/v0.9.0) · [对应的公开源码](https://github.com/kun905/ai-whale-launcher-open/tree/v0.9.0)（AGPL-3.0）
> **本地素材生成视频**　看到「支持本地素材」后，可用首帧、首尾帧或图片、视频和音频组合做全能参考。即使只询价，确认上传后也会将原件转交给 RunningHub。生成费用单独确认。
>
> **Codex 安装与更新**　启动时及每 6 小时检查官方稳定版，首页提示新版。确认后才下载，可延后 24 小时提醒。设置中可单独关闭自动检查。
>
> **AI 视频与生图助手**　支持按设备开放 AI 视频询价、确认提交和断线查单；同时修复部分 Windows 路径和授权文件短暂占用导致的 IMAGE_NOT_CONNECTED。升级后请完全退出 Codex，再从新版启动器打开一次。
>
> **离线中文（实验）**　在「本机工具 → Codex 界面语言」点击「启用简体中文」，保存工作并完全退出 Codex，再从 AI Whale 启动。无法获取远程语言设置时，启动器会尝试加载 Codex 自带的中文翻译。功能默认关闭，可恢复原语言。部分界面可能仍显示英文，登录、对话和生图仍需联网。
>
> v0.4.6 起，检查版本和下载更新优先直连 AI Whale 官网。v0.4.5 及更早版本若连不上 GitHub，请退出旧启动器，从[官网下载页](https://sub.aigcwhale.top/launcher-updates/)手动覆盖安装一次。便携版请完整解压到新文件夹。
>
> 启动 Codex 成功或点击窗口的关闭按钮后，启动器会收起到系统托盘。要完全退出，请右键点击托盘里的鲸鱼图标，选择「退出」。切换账号等操作可以选择立即重启 Codex 或稍后手动重启。
>
> 首次打开时默认使用深色模式，选中左侧蓝色像素标志的 AI Whale 账号。点击右侧 ChatGPT 图标可切换至官方账号。升级会保留已保存的主题和账号选择。

适用于 Windows 10 / 11 x64，需 .NET Framework 4.8 和 [Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/)。安装版可选择启动器的安装路径，建议使用独立的空文件夹。升级会沿用已登记的路径。便携版请将整个 ZIP 解压到新目录，再双击 AIWhaleLauncher.exe。

| 浅色 | 深色 |
| --- | --- |
| ![浅色模式示例](screenshots/relay.png) | ![深色模式示例](screenshots/dark.png) |

图片使用示例数据。实际分组、倍率、账户余额和可用套餐以当前账号为准。

## 第一次使用

1. 没安装 Codex 时，启动器会先显示安装向导。选 Windows 管理的 **MSIX 版**或独立解压的 **便携版**，点「安装 Codex」。下载和解压可查看进度。检测通过后会自动进入账号页。已有 Codex 时可选择程序或文件夹，已有官方 x64 MSIX 文件也可以从本地安装。
2. 选择「官方账号」，点击「添加账号」或「登录并启动 Codex」。在浏览器完成 ChatGPT 授权后，本机会记住这个账号。用「管理」给新增账号设置备注，方便以后选择。
3. 选择「AI Whale 账号」→「使用浏览器登录」，核对本机配对码并确认授权。也可以点「在此窗口登录」，表单下方有「注册新用户」和「忘记密码」入口。首次登录后请点击「选择价格分组」，实际可用分组以账号权限为准。
4. 保存任务并完全退出已运行的 Codex，再点击启动。两种账号共用本机 Codex 目录。切换通道前请确认当前选择和计费方式。
5. 切换分组只影响本机后续请求。充值会打开网站收银台，请确认浏览器登录的是目标账号，付款后回到启动器刷新余额。

**遇到登录问题时**，可点登录窗口上方的「浏览器登录」，沿用本次配对。配对码有效期 5 分钟。网页提示登录时，登录后会继续打开授权页。若配对码不一致，请直接取消。

## 设备管理和隐私

- 站内登录使用 sub.aigcwhale.top 的页面。启动器不保存站内密码。ChatGPT 账号仍通过官方程序打开系统浏览器登录。
- 启动器仅在你授权后用该账号的余额或订阅。通过 AI Whale 发出的请求会经过本站和所选上游，避免发送敏感内容。
- 每台电脑独立授权，有效期 30 天。可以为每台电脑[设置密钥额度](https://sub.aigcwhale.top/keys)，也可以随时[撤销授权](https://sub.aigcwhale.top/launcher)。只核对自己发起的配对请求。
- 安装版和便携版共用当前 Windows 用户的本机设置。设备凭证由 Windows 用户加密保护，复制便携文件夹不会带走登录。卸载前建议撤销设备并注销官方账号。卸载会保留本机账号目录。

## 更新和完整性

默认在启动时及运行期间每 6 小时检查正式版。优先从 AI Whale 官网检查和下载，网络故障时自动尝试 GitHub 备用线路。签名或哈希不匹配时会停止更新。点击「更新并重启」会下载并校验更新清单签名及文件哈希，验证通过后自动安装并重新打开启动器。下载中可取消。

本版没有 Windows Authenticode 代码签名，Windows 可能显示未知发布者。请从本仓库下载，在 PowerShell 中执行 `Get-FileHash -Algorithm SHA256 文件路径`，与发布页的 SHA256SUMS.txt 核对。校验不符请勿运行。

AI Whale 启动器为第三方工具，与 OpenAI 或 Microsoft 无隶属关系。Codex 安装包由 OpenAI 或 Microsoft Store 提供。启动器的安装管理功能部分移植自 [Codex App Manager](https://github.com/Wangnov/Codex-App-Manager)，随启动器提供 MIT 许可。启动器按 AGPL-3.0 发布，部分功能移植自 [Codex++](https://github.com/BigPizzaV3/CodexPlusPlus)，详见[许可与来源](https://github.com/kun905/ai-whale-launcher-open/blob/v0.6.0/NOTICE.md)。

若对话只显示首句或缺少回复，请退出 Codex，在启动器的「本机工具 → 本机对话同步」开启「导入原有记录」并点击「立即同步」。请保留原来的 .codex 目录。
