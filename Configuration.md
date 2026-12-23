# 配置下载器

[English](https://github.com/tangyoha/telegram_media_downloader/wiki/Configuration-EN) · [首页](https://github.com/tangyoha/telegram_media_downloader/wiki/Home) · [下载任务](https://github.com/tangyoha/telegram_media_downloader/wiki/Download-Guide) · [网络](https://github.com/tangyoha/telegram_media_downloader/wiki/Network) · [升级与恢复](https://github.com/tangyoha/telegram_media_downloader/wiki/Recovery)

想用浏览器贴链接下载，先完成第 1 步。要让程序启动后自动读频道，再添加第 2 步的规则。其余配置按需选用。本文适用于 **v3.0.1**，也保留了 v3.0.0 的手动设置方法。

## 1. 让浏览器可以登录

先看你安装的版本。**v3.0.1 全新安装可以直接启动，不必先复制模板。** 已有配置、管理密码和读取进度会保留。升级时请看 [3.0 升级指南](https://github.com/tangyoha/telegram_media_downloader/wiki/Upgrade-3.0)。

| 版本 | 首次运行与管理密码 |
| --- | --- |
| v3.0.1，新安装 | 各平台首次正常启动会生成 `config.yaml`、`data.yaml` 和随机 8 位管理密码，开启 Web，保留空的 `chat` 列表。修改管理密码时，Web 界面要求至少 8 个字符 |
| v3.0.0 | 首次安装时，把[最小模板](https://github.com/tangyoha/telegram_media_downloader/blob/v3.0.0/examples/config.example.yaml)和[进度模板](https://github.com/tangyoha/telegram_media_downloader/blob/v3.0.0/examples/data.example.yaml)分别保存为 `config.yaml` 和 `data.yaml`。Windows 包已附带模板。手动开启 Web 并设置独立密码。通过 Web 改密时至少 12 个字符 |

v3.0.1 的初始管理密码在 `config.yaml` 的 `web_login_secret` 中。普通安装查看工作目录，Docker 快速部署查看宿主机的 `./settings/config.yaml`。原生或源码新安装仅监听 `127.0.0.1`，优先使用 5000 端口，若端口已占用则选择可用端口。以实际启动地址为准。[Windows 免安装包](https://github.com/tangyoha/telegram_media_downloader/wiki/Windows) 正常启动时会尝试自动打开浏览器，配置文件默认在 `tdl.exe` 旁。请勿分享该文件或包含密码的截图。

### 编辑已有设置

按需从[完整模板](https://github.com/tangyoha/telegram_media_downloader/blob/v3.0.1/examples/config.full.example.yaml)复制选项，保留已生成的密码与端口。

- `config.yaml` 保存设置和各频道的读取位置。`data.yaml` 保存重试记录。两个文件都要能写入。指定 `TMD_CONFIG_DIR` 后，程序会从该目录读取这两个文件。
- 手工编辑前先停机。同一级键只写一次，用空格缩进，布尔值写成不带引号的 `true` 或 `false`。本页的示例可合并到原配置，请替换已有的同名项。
- 在 Web 的「设置」中只会保存显式修改，未填写的默认值不会自动写回。密钥输入框留空会保留原值。若提示配置已改变，重新载入再编辑。若提示重启，请重启下载器。

### 手动启用 v3.0.0 管理页

下面的示例适合直接运行或使用 **v3.0.0 Host 网络**，仅允许本机访问。把占位符换成至少 12 位的独立随机管理密码，勿使用 Telegram 两步验证密码。

```yaml
chat: []
enable_web: true
web_login_secret: "REPLACE_WITH_A_RANDOM_PRIVATE_PASSWORD"
web_host: 127.0.0.1
web_port: 5000
```

v3.0.0 模板默认关闭 Web。启用后，省略 `web_host` 会监听 `0.0.0.0`。按上例配置时，本机打开 [http://127.0.0.1:5000/](http://127.0.0.1:5000/)，在「设置」填入自己的 [API ID 和 API Hash](https://my.telegram.org/apps)，按提示扫码或用手机号登录。锁定网页只结束当前浏览器的管理会话。

**v3.0.1 Docker Bridge 模式**自动生成的配置使用 `web_host: 0.0.0.0`。若沿用上例，需同步改为该值。保留容器内的 `web_port: 5000`，通过项目 `.env` 的 `TMD_WEB_PORT` 选择本机端口。Compose 只向宿主机回环地址发布。此模式不随 3.0.0 镜像提供。详见 [Docker](https://github.com/tangyoha/telegram_media_downloader/wiki/Docker) 和[网络设置](https://github.com/tangyoha/telegram_media_downloader/wiki/Network)。

| 想完成的操作 | 配置方法 |
| --- | --- |
| 仅在浏览器中下载 | 保留 `chat: []`，登录后新建任务。无需 Bot |
| 只跑终端批量任务 | 关闭 Web，填写 `api_id`、`api_hash` 和频道规则，首次启动按提示登录。未启用 Bot 时，队列完成后进程退出 |
| 固定登录账号 | `telegram_user_id` 填正整数用户 ID。程序会与既有绑定一起核对 |
| 允许 Bot 收链接 | 设置 `bot_token`、`api_id` 和 `api_hash`。默认允许登录用户，按需用 `allowed_user_ids` 列表授权其他用户 |
| 通过代理连接 Telegram | 省略 `proxy` 或设为 `null` 可直连，先确认旧字段 `py_proxy` 未另行指定。代理填 `scheme`、`hostname`、`port`，支持 `socks5`、`socks4`、`http`（CONNECT）。按需填 `username` 和 `password`，SOCKS4 仅支持用户 ID |

登录、下载、重连与 [Bot](https://github.com/tangyoha/telegram_media_downloader/wiki/Bot-Guide) 共用 Telegram 代理。浏览器远程访问使用独立的网络设置。SSH 隧道、可信局域网和 HTTPS 反向代理的 `web_public_origin`、`web_trusted_proxies` 见[网络教程](https://github.com/tangyoha/telegram_media_downloader/wiki/Network)。

## 2. 先用一条消息验证批量规则

用下面的列表替换 `chat: []`。示例只读取 [MiniOS News 的第 354 条消息](https://t.me/minios_news/354)，只下载文档。可换成你有权访问的频道和消息号。

```yaml
chat:
  - chat_id: minios_news
    last_read_message_id: 354
    end_message_id: 354
    limit: 1
media_types: [document]
file_formats:
  document: [all]
```

| 每条 `chat` 规则中的字段 | 如何使用 |
| --- | --- |
| `chat_id` | 公开用户名、带符号的数字 ID 或收藏夹 `me`。同一来源只写一次 |
| `last_read_message_id` | 本轮从该消息号开始，包含起点。程序完成处理后会写入下一读取位置。不要在每次运行前重置 |
| `end_message_id` | 包含终点，`0` 表示读到最新消息 |
| `limit` | 本轮最多读取多少条历史消息，`0` 表示不设条数上限。过滤后实际下载的文件数可能更少 |
| `download_filter` | 该频道的[过滤表达式](https://github.com/tangyoha/telegram_media_downloader/wiki/Download-Guide#写一个过滤条件)，例如 `"id > 0"` |
| `upload_telegram_chat_id` | 可选的 Telegram 目标会话。媒体先下载后重传，纯文字按复制处理。先核对目标和发送权限 |

确认下载位置及进度后再扩大范围。查看[下载教程](https://github.com/tangyoha/telegram_media_downloader/wiki/Download-Guide)了解单条链接、Bot 和监听。已处理消息与失败重试分别记录，详见[恢复指南](https://github.com/tangyoha/telegram_media_downloader/wiki/Recovery)。

## 3. 只保留需要的媒体

省略 `media_types` 时，默认包含 `audio`（音频）、`photo`（照片）、`video`（视频）、`document`（文件）、`voice`（语音）和 `video_note`（视频留言）。下面的规则只保留三种媒体，并进一步筛选格式。

```yaml
media_types: [audio, video, document]
file_formats:
  audio: [mp3, m4a]
  video: [mp4, mkv]
  document: [pdf, zip]
```

- `file_formats` 只筛选 `audio`、`video`、`document`。启用的类型省略格式时默认接受全部。显式配置请给非空列表，放行所有格式用 `[all]`。网页编辑时可用逗号或空格分隔，`all` 单独使用。
- 扩展名按 Telegram 的原始文件名匹配，忽略大小写和前导点。也接受 MIME 子类型。没有扩展名时可识别部分常用别名，例如 `audio/mpeg` 对应 `mp3`。修改输出文件名不改变格式匹配。
- 旧教程中的 `animation` 不在六种可选类型中。GIF 若作为普通文件发送，可按 `document` 筛选。旧字段 `drop_no_audio_video` 只为兼容保留，下载和转发均不会自动排除无声视频。
- `enable_download_txt: true` 会将纯文字消息另存为 UTF-8 的 `消息号.txt`。媒体说明不会单独保存成文字文件。

## 4. 决定文件放在哪里

```yaml
save_path: ./downloads
file_path_prefix: [chat_title, media_datetime, media_type]
file_name_prefix: [message_id, file_name]
file_name_prefix_split: " - "
date_format: "%Y_%m"
enable_download_txt: false
```

例如，频道 `Example` 第 42 条消息中的 `notes.pdf`，消息日期为 2026 年 5 月，按上例会保存为 `downloads/Example/2026_05/document/42 - notes.pdf`。

| 字段 | 选择与默认值 |
| --- | --- |
| `save_path` | 默认是工作目录中的 `downloads`。Docker 中对应 `/app/downloads`，宿主机实际位置由挂载决定 |
| `file_path_prefix` | 按列表顺序建立子目录。默认 `[chat_title, media_datetime]`，可加入 `media_type`，设为 `[]` 可直接放在保存根目录 |
| `file_name_prefix` | 可按顺序组合 `message_id`、`file_name` 和 `caption`。默认前两项，缺少内容时跳过，最终为空则使用消息号。语音、视频留言和纯文字另有命名规则 |
| `file_name_prefix_split` | 名称各部分之间默认使用 `" - "` |
| `date_format` | 默认 `"%Y_%m"`。按日分目录可用 `"%Y-%m-%d"`。参见 [Python 日期格式](https://docs.python.org/zh-cn/3/library/datetime.html#strftime-and-strptime-format-codes) |
| `hide_file_name` | 默认 `false`。开启后隐藏进度展示中的文件名，磁盘文件仍使用上面的规则 |

多个频道保存到同一目录时容易重名。建议保留频道目录和消息号。存在未完成任务时，先读[恢复指南](https://github.com/tangyoha/telegram_media_downloader/wiki/Recovery)，再调整路径、媒体和命名设置。

## 5. 理解排队和连接数

**每次下载一个文件，就绪任务按文件轮流处理。** A 是普通下载，B 是下载后重传。两边都有文件就绪时，可能依次处理 `A1 → B1 → A2 → B2`。若 B1 仍在上传、B2 尚未就绪，A 可继续下载下一份文件。

新任务不会打断正在下载文件的本轮重试。手动暂停生效后，其他任务可以接手，继续时重新排队。直接复制和原样转发不占下载位置。重传相册时，文件依次下载，收齐后按相册发送。

一般可省略以下旧版限额，使用自动调度。要减少提前排队的文件和连接数，可采用这组示例。

```yaml
telegram_schedule: priority
max_download_task: 2
max_concurrent_transmissions: 4
```

| 字段 | 实际限制 |
| --- | --- |
| `telegram_schedule` | 默认 `priority`，每个任务最多提前排 4 个文件。`single` 最多提前排 1 个 |
| `max_download_task` | 每个任务提前排队的文件数，不含正在下载的文件。须为正整数，超过所选调度上限时按上限计算 |
| `max_concurrent_transmissions` | Rust 引擎的连接数，默认及上限为 8。须为正整数，提高它不会增加同时下载的文件数 |
| `start_timeout` | 引擎启动等待时间，默认 60 秒，使用正整数 |

## 6. 设置转发、网盘与语言

- `telegram_forward_mode` 默认 `copy`，可选原样转发 `forward`。需要下载后重传时，在对应 `chat` 规则设置 `upload_telegram_chat_id`。`forward_limit` 默认每分钟最多 33 次发送调用，须为正整数。
- 向 Telegram 重传后默认保留本地文件。仅在明确需要清理时使用 `after_upload_telegram_delete: true`，确认发送成功且文件身份通过核对后才清理。
- 网盘使用独立的 `upload_drive`。先按 [rclone 教程](https://github.com/tangyoha/telegram_media_downloader/wiki/如何使用Rclone上传网盘)配置远端并检查 `rclone_path`。另一种适配器 `aligo` 需额外安装。准备好远端后再启用以下示例。

```yaml
upload_drive:
  enable_upload_file: true
  upload_adapter: rclone
  remote_dir: "drive:telegram"
  before_upload_file_zip: false
  after_upload_file_delete: false
```

`before_upload_file_zip` 开启时在独立临时目录压缩。`after_upload_file_delete` 默认关闭，开启后仅在网盘上传成功且本地文件未改变时清理。rclone 无法核对同名文件时会保留本地副本。开启网盘上传后，Web 单条下载不会在重启时自动重放。

`language` 控制下载器与 Bot 的消息，支持 `EN`、`ZH`、`RU`、`UA`，默认 `EN`。`log_level` 控制文件日志级别，默认 `INFO`。**后续源码**提供独立的 Web 界面语言选择，可跟随浏览器或选择简体中文、英语、俄语、乌克兰语，偏好保存在当前浏览器。
