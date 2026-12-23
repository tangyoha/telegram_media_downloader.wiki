# 恢复下载与排查故障

[English](https://github.com/tangyoha/telegram_media_downloader/wiki/Recovery-EN) · [首页](https://github.com/tangyoha/telegram_media_downloader/wiki/Home) · [3.0 升级指南](https://github.com/tangyoha/telegram_media_downloader/wiki/Upgrade-3.0) · [配置](https://github.com/tangyoha/telegram_media_downloader/wiki/Configuration) · [下载任务](https://github.com/tangyoha/telegram_media_downloader/wiki/Download-Guide)

完整的平台升级流程见 [3.0 升级指南](https://github.com/tangyoha/telegram_media_downloader/wiki/Upgrade-3.0)。这里处理升级、断电或重启后最常见的问题。Docker Bridge 的说明适用于 3.0.1。已有 3.0.0 Host 部署沿用原网络和挂载。

## 先保护还能恢复的内容

出现异常时，记录任务类型、错误代码、原始保存位置和版本。需要改文件或恢复备份时先停机。**同一份配置和授权只运行一个实例。** 不要先删会话、清空重试列表或重新发送。

| 需要保留 | 用途 |
| --- | --- |
| `config.yaml`、`data.yaml` | 频道规则、下一读取位置和未完成消息 ID。使用 `TMD_CONFIG_DIR` 时检查指定目录 |
| 用户授权和配对密钥 | Windows 继续使用原 Windows 账户。Unix 同时保留授权目录和对应密钥。Docker 对应 `/state` 与 `/keys` |
| `sessions/` 整个目录 | Bot 会话、投递记录、监听规则和可恢复的 Web 任务。Docker 对应 `/app/sessions`。保留 `user-v2.db` 和数据库辅助文件 |
| 原下载目录 | 已完成的文件、部分下载和隐藏的 `.tdl-*` 文件。Docker 默认是 `/app/downloads` |
| Compose 项目和自定义挂载 | 保留原项目名、目录、Compose 文件和环境设置。不要执行 `docker compose down -v`，它会删除项目卷 |

尽量使用同一次停机备份。只恢复旧进度可能再次读到已处理消息。如果异常涉及转发或重传，恢复旧账本前先核对目标中实际收到的消息。

## 找回管理密码或打开正确的页面

- **3.0.1 全新安装**。各平台首次正常启动会生成两个 YAML 文件和随机 8 位 Web 管理密码。在工作目录的 `config.yaml` 中查看 `web_login_secret`，Docker 快速部署查看宿主机的 `./settings/config.yaml`。Web 改密最少 8 个字符。已有用户的管理密码保持不变。
- **旧版 3.0.0**。首次安装使用模板并手动设置管理密码，Web 改密最少 12 个字符。管理密码和 Telegram 两步验证密码分开使用。
- **浏览器没有打开**。3.0.1 Windows 免安装包会尝试自动打开浏览器。若需手动访问，原生或源码新安装使用 `127.0.0.1`，优先端口为 5000。若首次启动时端口被占用，以启动提示和 `web_port` 为准。Docker Bridge 查看宿主机的发布端口。
- **检测到旧数据但缺少配置**。3.0.1 发现旧进度、Bot 配置或非空会话目录时，会停止自动初始化。检查工作目录、配置目录和挂载，从备份找回原文件。已有空白或损坏的 `config.yaml` 也不会被自动替换。请勿通过删除旧数据来重新生成密码。

## 重启后任务去哪了

| 原任务 | 重启后怎么处理 |
| --- | --- |
| Web 新建的单条本地下载，中断时仍在进行或排队 | 使用同一账号、会话目录和下载目录启动。程序会重新读取消息，Rust 校验已下载分片后继续。旧版本未登记的任务需重新提交一次链接 |
| 单独暂停，或全局暂停时尚未完成的 Web 单条下载 | 重启后显示为单项暂停，逐项点「继续」。已停止或完成的任务不会重新启动 |
| 开启了网盘上传 | 不自动重放 Web 下载。先查本地和网盘是否已有文件，再决定是否重试 |
| `config.yaml` 批量任务 | 按各频道的读取位置和 `data.yaml` 重试列表处理，见下一节 |
| Bot 下载、Web 范围任务、一次性转发或重传 | 不适用 Web 单条本地下载的自动恢复规则。先核对已有结果和投递记录，再决定是否重新提交 |
| 持续监听 | 规则和读取位置单独保存。检查账号、授权、源与目标、过滤条件及是否形成循环 |

**「继续」「重试」「移除」有什么区别？** 暂停任务用「继续」。下载失败时，先处理原因，再使用任务提供的「重试」。确认不再需要该任务时才移除记录。移除任务不会删除已经下载的文件。

### 提示无法自动恢复

- `recovery_changed` 表示恢复条件发生了变化。核对源频道、标题、消息内容、附件名称和大小，再检查 `save_path`、实际挂载、目录与文件命名规则、`date_format`、`enable_download_txt`、`media_types`、`file_formats` 以及网盘开关。确认当前目标路径符合预期后再重试。
- `recovery_limit` 表示启动时任务已满。等待其他任务完成再重试。
- `recovery_storage` 表示恢复状态写入失败。检查磁盘剩余空间、会话目录写权限和卷挂载。保留原数据库。

## 游标前进了，为什么还少文件

`last_read_message_id` 表示下一轮包含的起点。程序先保存 `data.yaml` 的重试列表，再更新 `config.yaml` 中的读取位置。**单看游标或进度条无法证明所有文件已保存。**

假设某个频道读取了 100、101、102 三条消息，101 下载失败，其余已处理。下一次起点可以是 103，而 101 留在同一频道的重试列表。下面只是两份文件的对应片段，勿粘贴覆盖现有进度。

**config.yaml**

```yaml
chat:
  - chat_id: example_channel
    last_read_message_id: 103
```

**data.yaml**

```yaml
chat:
  - chat_id: example_channel
    ids_to_retry: [101]
```

1. 对照两份文件中的 `chat_id`，确认没有切换来源或用模板覆盖进度。起点之前的重试 ID 单独读取，起点及之后的交给正常扫描。不要把整个频道的游标改回零来处理一条失败消息。
2. 如果显示跳过，检查来源权限、消息是否还存在、`media_types`、`file_formats` 和该频道的 `download_filter`。`limit` 限制读取的历史消息数，匹配的文件可能更少。
3. 老配置使用顶层 `chat_id` 时，先核对原来的范围、过滤条件、目标和重试 ID，再迁移到对应 `chat` 条目。不能同时配置顶层 `chat_id` 和非空的 `chat` 列表。多频道时，非空的顶层 `ids_to_retry` 必须归入正确的 `data.yaml` 频道条目。来源不明时先找原始备份。

## 目标可能已经收到消息

| 现象 | 建议操作 |
| --- | --- |
| `operation_payload_mismatch` | 本次未再次发送。核对源消息、目标、话题、发送方式和文字是否改变。保留账本及重传用的本地副本 |
| 频道改名后无法复用回执 | 只有已确认、能验证同一内容的投递才可复用。旧账本首次遇到路径冲突时，先核实并恢复原路径，再使用相同的内容和发送方式核对 |
| 发送结果不明或中断 | 先在目标中核对消息、相册成员和时间。无法确认时保留未决记录，避免盲目重发。不要清空 `user-v2.db` 绕过防重 |
| 正文或说明过长 | 按实际发送账号核对原文、格式实体和追加内容的总长度。复制或重传超限时会报错 |
| 撤权再授权后监听暂停 | 检查规则是否形成转发环。涉及的规则暂停并保留读取位置。Bot 使用 `/stop` 移除冲突规则，再重启或重新注册。含日期字样的旧条件可能已被改写，需对照原文手动校正 |

**上传后本地文件还在**。从 3.0.0 起默认保留 Telegram 重传副本。旧版本省略 `after_upload_telegram_delete` 时可能会清理。如需延续清理行为，显式使用 YAML 布尔值 `true`。即使已确认上传，缺少身份凭证的旧文件仍会保留。网盘清理使用独立的 `upload_drive.after_upload_file_delete`。rclone 无法核对同名文件时也会保留本地副本。见 [rclone](https://github.com/tangyoha/telegram_media_downloader/wiki/如何使用Rclone上传网盘)。

**Bot 直接收到同名附件**。遇到同名、同大小的文件时，程序先下载到私有临时目录逐块比较。内容相同才跳过，冲突时会报错并保留旧文件。

## Docker 持久化与写入故障

### 容器重建后要求重新登录

先确认原 Compose 项目名和三个卷的挂载。默认位置为 `/state/profile`、`/keys/profile.key` 和 `/app/sessions`。找回配对的原授权和密钥。切换到新目录、新项目名或另一组卷时，程序可能只看到空目录。

### YAML 写入被中断

单文件挂载中断时，`/state` 可能留有私有的 `.yaml-*.pending` 恢复记录。容器入口会先尝试恢复。遇到 `yaml_recovery_required` 或人工编辑冲突，停机后一起备份原文件和恢复记录，核对挂载、权限及差异。不要直接删除恢复记录或把它公开。

若仍使用两个单文件挂载，需要原子替换时，先停机并将两个 YAML 一起迁入宿主机 `settings/`。将 Compose 的两条单文件挂载替换为 `./settings:/app/settings`，保留其他挂载。给服务设置 `TMD_CONFIG_DIR=/app/settings`。终端登录参数同步改为 `--config /app/settings/config.yaml`。已使用该目录挂载的3.0.1 快速部署无需重复迁移。

### 下载完成后无法生成最终文件

先检查磁盘空间和目录写权限。Linux 优先使用禁止覆盖的原子改名。挂载不支持时，下载及摘要文件可改用同目录硬链接。提交过程中断电后，发现多个链接时先停机核对文件身份和摘要，勿直接覆盖或续写。

如果两种操作都不支持，先备份并规划迁移旧文件及断点，再启用可选的命名卷。它会将 `/app/downloads` 改为独立卷，旧目录不会自动迁入。单文件安装将 [3.0.1 卷配置](https://raw.githubusercontent.com/tangyoha/telegram_media_downloader/v3.0.1/docker/media.yaml)（[3.0.0 旧版](https://raw.githubusercontent.com/tangyoha/telegram_media_downloader/v3.0.0/docker-compose.media.yaml)）另存为 `docker-compose.yaml` 同目录下的 `docker-compose.media.yaml`。以下只检查配置。

```sh
docker compose -f docker-compose.yaml -f docker-compose.media.yaml config --quiet
```

使用完整的 3.0.1 源码时，在项目根目录沿用原来的主文件，在其后加上 `-f docker/media.yaml`。例如，快速启动版可用 `docker compose --project-directory . -f docker/quick.yaml -f docker/media.yaml config --quiet` 检查。后续管理命令也要保留这组参数。具体步骤见 [Docker 教程](https://github.com/tangyoha/telegram_media_downloader/wiki/Docker)。

## 升级后无法启动或访问

- **检测到旧用户会话**。停机备份后移开旧的 `media_downloader.session` 及其 `-wal`、`-shm`、`-journal` 辅助文件，保留 Bot 会话和原账本，再登录用户账号。`telegram_user_id` 可限定账号。出现 `account_mismatch` 时核对当前账号、绑定与配置。
- **配置不兼容**。已识别的旧 `download_engine` 和 `telegram_backend` 值可保留，用户操作仍由 Rust 负责。将 `telegram_schedule: legacy` 改为 `priority` 或 `single`。详见[配置指南](https://github.com/tangyoha/telegram_media_downloader/wiki/Configuration)。
- **管理页 403**。v3.0.0 使用 Host 网络。3.0.1 发布镜像已支持 Bridge。核对本机地址、外部端口和容器内监听设置。见[网络教程](https://github.com/tangyoha/telegram_media_downloader/wiki/Network)。
- **判断故障位置**。`--check-runtime` 在临时目录离线检查模板、Web 资源、Rust 进程、IPC 和加密存储。`/api/health` 仅验证 Web 可达。两者通过后，仍需核对自己的配置、Telegram 登录和一次实际小文件下载。

反馈问题时附上应用版本、平台、部署方式、错误代码及脱敏后的现象。不要附上真实配置、验证码、二维码、会话、密钥、恢复记录或私有链接。
