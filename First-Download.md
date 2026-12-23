# 第一次下载

[English](https://github.com/tangyoha/telegram_media_downloader/wiki/First-Download-EN) · [安装与升级](https://github.com/tangyoha/telegram_media_downloader/wiki/Home) · [代理和远程访问](https://github.com/tangyoha/telegram_media_downloader/wiki/Network)

只下载一条链接时，保留 `chat: []`，无需配置 Bot 或频道订阅。准备能正常使用的 Telegram 账号和自己的 [API ID、API Hash](https://my.telegram.org/apps)。以下以 [v3.0.1](https://github.com/tangyoha/telegram_media_downloader/releases/tag/v3.0.1) 为例。还未安装请先看[安装指南](https://github.com/tangyoha/telegram_media_downloader/wiki/Home)。

## 1. 打开本机管理页

| 安装方式 | 地址和管理密码 |
| --- | --- |
| [Windows x64](https://github.com/tangyoha/telegram_media_downloader/wiki/Windows) | 解压，双击 `tdl.exe`。浏览器自动打开，密码在旁边的 `config.yaml` |
| [Linux / macOS 独立包](https://github.com/tangyoha/telegram_media_downloader/wiki/Native-Packages) | 在解压后的 `tdl` 目录运行 `./tdl`，打开终端显示的地址，在同目录 `config.yaml` 中查看 `web_login_secret` |
| [源码](https://github.com/tangyoha/telegram_media_downloader/wiki/Source) | 终端显示实际地址和配置文件位置，首次优先使用端口 5000 |
| Docker 快速部署 | 在快速安装目录运行 `docker compose logs --tail=60`，打开日志里的地址。打开 `settings/config.yaml`。权限不足请看 [Docker 教程](https://github.com/tangyoha/telegram_media_downloader/wiki/Docker) |
| v3.0.0 或已有安装 | 使用原配置的地址和密码。Web 默认关闭时按[配置教程](https://github.com/tangyoha/telegram_media_downloader/wiki/Configuration)启用 |

查找 `web_login_secret`。只输入它的值，去掉引号。全新安装 v3.0.1 时会自动生成 8 位随机密码。这个密码解锁下载器，不能代替 Telegram 验证码或两步验证密码。

![本地管理页解锁界面](images/unlock-zh.png)

## 2. 连接 Telegram

看到下面的界面时，点击「设置应用凭证」。在「账号与通用」中填写自己的 API ID 和 API Hash，保存后选择登录方式。已经配置过时可能直接出现二维码。

![首次设置 Telegram 应用凭证](images/setup-zh.png)

- **扫码**。手机 Telegram → 设置 → 设备 → 连接桌面设备，扫描网页二维码，在手机上确认。二维码过期时等待页面刷新。
- **手机号**。输入带国家代码的号码，按 Telegram 提示获取验证码。若启用了两步验证，再输入 Telegram 密码。
- **连接超时**。先检查右上角「代理设置」。连接宿主机代理时，Docker Bridge 和直接运行的地址不同。[查看网络设置](https://github.com/tangyoha/telegram_media_downloader/wiki/Network)

凭据只在自己控制的设备上输入。不要在工单中分享密钥、验证码、二维码、配置文件或会话。

## 3. 下载一条消息

1. 选择「新建任务」→「下载」。
2. 粘贴你有权访问的消息链接，例如 `https://t.me/minios_news/354`。点击「创建任务」。
3. 在列表里选择任务，查看进度与详情。看到「已完成」后打开 `downloads/` 下的对应子目录。默认 Docker 挂载把容器的 `/app/downloads` 映射到宿主机项目的 `downloads/`。

v3.0.1 右上角的语言菜单只影响当前浏览器。选「跟随浏览器」可恢复自动识别。下载器和 Bot 的消息语言在[配置](https://github.com/tangyoha/telegram_media_downloader/wiki/Configuration)中单独设置。

## 4. 下次打开

锁定管理页只会结束本次 Web 会话。保留原配置、工作目录和授权，重启后通常只需重新解锁管理页。若又要求登录 Telegram，先看[授权与进度恢复](https://github.com/tangyoha/telegram_media_downloader/wiki/Recovery)。

[批量下载与过滤](https://github.com/tangyoha/telegram_media_downloader/wiki/Download-Guide) · [用 Bot 操作](https://github.com/tangyoha/telegram_media_downloader/wiki/Bot-Guide) · [更改保存目录](https://github.com/tangyoha/telegram_media_downloader/wiki/Configuration)
