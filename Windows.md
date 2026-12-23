# 在 Windows x64 上使用免安装包

[English](https://github.com/tangyoha/telegram_media_downloader/wiki/Windows-EN) · [首页](https://github.com/tangyoha/telegram_media_downloader/wiki/Home) · [源码安装](https://github.com/tangyoha/telegram_media_downloader/wiki/Source) · [3.0 升级指南](https://github.com/tangyoha/telegram_media_downloader/wiki/Upgrade-3.0)

免安装包已包含 Python 运行环境、Rust 下载引擎和网页资源。使用 64 位 x86 Windows 即可，无需单独安装 Python 或 Rust。

**已有配置、下载进度或登录记录？** 请先停机并按[升级指南](https://github.com/tangyoha/telegram_media_downloader/wiki/Upgrade-3.0)备份。继续使用原 Windows 账户。下方步骤适用于全新安装 v3.0.1。旧版 v3.0.0 的手动配置见文末。

## 1. 下载并校验 ZIP

从[正式版 v3.0.1](https://github.com/tangyoha/telegram_media_downloader/releases/tag/v3.0.1)下载 [Windows x64 压缩包](https://github.com/tangyoha/telegram_media_downloader/releases/download/v3.0.1/telegram-media-downloader-3.0.1-windows-x64.zip) 和 [SHA256SUMS](https://github.com/tangyoha/telegram_media_downloader/releases/download/v3.0.1/SHA256SUMS)，保存在同一目录。保留原文件名，注意浏览器可能添加 `(1)` 或 `.txt` 后缀。

在该目录打开 PowerShell，执行以下命令。它会计算 ZIP 的 SHA-256，并与校验文件中的摘要和文件名一起比对。

```powershell
$zip = 'telegram-media-downloader-3.0.1-windows-x64.zip'
$hash = (Get-FileHash -LiteralPath $zip -Algorithm SHA256 -ErrorAction Stop).Hash
$entry = @(Get-Content -LiteralPath .\SHA256SUMS -ErrorAction Stop | Where-Object { $_.EndsWith("  $zip") })
if ($entry.Count -eq 1 -and $entry[0] -eq "$hash  $zip") { 'SHA-256 OK' } else { throw 'SHA-256 mismatch' }
```

看到 `SHA-256 OK` 再解压。若报错，检查目录、原始文件名和版本是否一致。仍不匹配时停止使用该压缩包，从同一发布页重新下载两份文件。

## 2. 完整解压并检查程序

在资源管理器中选择「全部解压」，选择一个当前账户可写的新目录。打开解压后的 `tdl` 文件夹。将 `tdl.exe`、`_internal` 和模板文件保留在一起。不要在 ZIP 中直接启动，也不要单独移动 `tdl.exe`。

如需先做离线检查，在包含 `tdl.exe` 的目录打开 PowerShell 并运行以下命令。

```powershell
.\tdl.exe --check-runtime
```

返回结果应包含 `"ok": true` 和 `"network": false`。此检查使用临时目录验证模板、网页资源、Rust 进程、IPC 通信及加密存储。它不会登录 Telegram，也不会生成你的工作配置。

## 3. 启动 v3.0.1

1. 完整解压后，双击 `tdl` 文件夹里的 `tdl.exe`。程序会在同一目录生成 `config.yaml` 和 `data.yaml`，启动本机 Web 服务并尝试自动打开浏览器。
2. 用文本编辑器在 `tdl.exe` 旁的 `config.yaml` 中找到 `web_login_secret`。把引号内的随机 8 位密码输入管理页。终端仅提示访问地址和配置文件位置，密码不会打印在终端。
3. 若浏览器没有打开，手动访问终端显示的地址。新安装优先使用 `127.0.0.1:5000`，首次启动时端口被占用会选择可用端口，并记入 `web_port`。

已有 `config.yaml` 时，程序保留现有配置与密码。v3.0.1 通过网页修改管理密码时至少需要 8 个字符。若检测到旧进度或会话却找不到配置，请先恢复原文件，勿删除会话来重新初始化。

## 4. 登录并验证第一次下载

点击网页上的「设置应用凭证」，在「账号与通用」中填写自己的 [Telegram API ID 和 API Hash](https://my.telegram.org/apps)。需要代理时先看[网络设置](https://github.com/tangyoha/telegram_media_downloader/wiki/Network)。扫码登录可在手机 Telegram 中选择「设置 → 设备 → 连接桌面设备」，也可以按页面提示使用手机号。仅通过网页下载无需创建 Bot。

按[第一次下载](https://github.com/tangyoha/telegram_media_downloader/wiki/First-Download)提交一条有权访问的小文件链接。默认保存位置为工作目录下的 `downloads`。锁定管理页或关闭浏览器后，下载器仍可运行。要停机，在程序终端按 `Ctrl+C`，等待保存完进度再关闭窗口。

## 常见问题

| 现象 | 处理方法 |
| --- | --- |
| 窗口打开后很快消失 | 在 `tdl` 目录打开 PowerShell，执行 `.\tdl.exe` 查看提示。检查 YAML、写权限和 `_internal` 是否完整。关闭 Web 和 Bot 时，批量任务结束后正常退出 |
| 网页可访问但 Telegram 无法连接 | 运行检查和管理页仅验证本机组件，另行核对 API 信息、代理与网络 |
| 更新后提示账号不匹配或找不到配置 | 检查是否使用原 Windows 账户、原配置和会话目录，按[恢复指南](https://github.com/tangyoha/telegram_media_downloader/wiki/Recovery)处理 |
| 想按频道、时间或文件类型下载 | 查看[配置指南](https://github.com/tangyoha/telegram_media_downloader/wiki/Configuration)和[下载任务](https://github.com/tangyoha/telegram_media_downloader/wiki/Download-Guide) |

反馈问题时提供版本、错误代码和打码后的提示。切勿发送完整配置、二维码、验证码或会话文件。

<details>
<summary>仅适用于旧版 v3.0.0 的手动配置</summary>

从[旧版 v3.0.0](https://github.com/tangyoha/telegram_media_downloader/releases/tag/v3.0.0)下载 [Windows x64 压缩包](https://github.com/tangyoha/telegram_media_downloader/releases/download/v3.0.0/telegram-media-downloader-3.0.0-windows-x64.zip) 和 [SHA256SUMS](https://github.com/tangyoha/telegram_media_downloader/releases/download/v3.0.0/SHA256SUMS)，保存在同一目录。保留原文件名，注意浏览器可能添加 `(1)` 或 `.txt` 后缀。

将第 1 步的 `$zip` 改成 `telegram-media-downloader-3.0.0-windows-x64.zip`，按第 1、2 步校验、解压，然后用以下步骤替代第 3 步。

1. 在 `tdl` 目录复制 `config.example.yaml` 和 `data.example.yaml`，将副本命名为 `config.yaml` 和 `data.yaml`。开启资源管理器的「文件扩展名」显示，确认文件名没有多出的 `.txt`。保留 `data.yaml` 的初始内容。
2. 用文本编辑器打开 `config.yaml`。新安装可以用下例替换模板内容。把占位符改成至少 12 位的独立随机管理密码，勿使用 Telegram 两步验证密码。此例只允许本机连接，不会自动读取频道历史。

```yaml
chat: []
enable_web: true
web_login_secret: "REPLACE_WITH_A_RANDOM_PRIVATE_PASSWORD"
web_host: 127.0.0.1
web_port: 5000
```

3. 保存后，在同一目录的 PowerShell 中启动 v3.0.0。

```powershell
.\tdl.exe
```

保持终端打开，手动访问 [http://127.0.0.1:5000/](http://127.0.0.1:5000/)，使用刚设置的管理密码解锁。若端口已被占用，停机后修改 `web_port`，重启并在浏览器使用相同端口。然后按第 4 步登录。

</details>
