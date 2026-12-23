# 下载一条消息、批量筛选和转发

[Wiki 首页](https://github.com/tangyoha/telegram_media_downloader/wiki/Home) · [English](https://github.com/tangyoha/telegram_media_downloader/wiki/Download-Guide-EN)

已登录 Telegram 就可以在 Web 操作，无需创建 Bot。还没登录？先看[第一次下载](https://github.com/tangyoha/telegram_media_downloader/wiki/First-Download)。想从手机发命令，请看 [Bot 指南](https://github.com/tangyoha/telegram_media_downloader/wiki/Bot-Guide)。

| 想做的事 | 在 Web 中选择 | 何时执行 |
| --- | --- | --- |
| 保存一条消息里的附件 | 新建任务 → 下载 | 提交后排队 |
| 筛选一段频道历史 | 设置 → 频道任务 | 下次启动下载器时 |
| 把已有消息发往另一个会话 | 新建任务 → 转发 | 确认后发送 |
| 持续转发之后的新消息 | 新建任务 → 监听转发 | 注册成功后持续检查 |

## 先下载一条

1. 在 Telegram 中找一条你有权保存的小附件，选择「复制消息链接」。例如 `https://t.me/minios_news/354` 中，`minios_news` 是频道，`354` 是消息 ID。这个示例里的文件可能很大。
2. 在「新建任务 → 下载」粘贴完整链接，点「创建任务」。也可以分别填写频道用户名和消息 ID。只下载这一条可保留 `chat: []`。
3. 点开任务查看进度。完成后到**运行下载器的设备**上找文件。默认在工作目录的 `downloads/` 下，按会话标题和年月分目录。使用 Docker 时查看映射到 `/app/downloads` 的宿主机目录或卷。

私有频道请保留链接中的 `/c/`。论坛消息可用 `https://t.me/频道用户名/话题ID/消息ID`。一条链接只定位一个消息 ID，相册里的其他附件可能有各自的 ID。邀请链接、频道首页和带 `?comment=` 的评论链接不能直接用于这个输入框。要下载评论附件，可复制讨论组中那条消息本身的链接。

## 批量读取一段历史

假设要检查 `minios_news` 的第 350 至 354 号消息，只保存不超过 20 MB 的文档。以下两种方法任选一种。

**用 Web 设置**

1. 打开「设置 → 频道任务 → 添加频道」，填写 `minios_news`，起始 ID 填 `350`，结束 ID 填 `354`。已有这个频道就编辑原规则。
2. 在「过滤规则」填入 `media_type == 'document' and file_size <= 20MB`。只保存到本机时留空「上传目标」，并确认没有启用网盘上传。
3. 点「添加」或「应用」，再点「保存更改」。重启下载器后查看任务列表。刷新浏览器不会启动扫描。

**直接改 YAML**

停机并备份 `config.yaml` 和 `data.yaml`。用下面的内容替换空的 `chat: []`。已有其他频道时只在原列表增加一项，保留原配置和进度。保存后启动下载器。

```yaml
chat:
  - chat_id: minios_news
    last_read_message_id: 350
    end_message_id: 354
    download_filter: "media_type == 'document' and file_size <= 20MB"
```

- **首尾都算在内**。两个 ID 都填 `354` 就只检查一条。结束 ID 留空或在 YAML 中写 `0` 会读到本轮最新消息。它不会持续监听。
- **按消息计数**。`limit: 5` 限制本轮读取的消息数。文字、已删除的 ID 和不符合条件的附件都可能让实际文件数少于预期。
- **进度会保存**。下载器会更新下一次读取的起点，并在 `data.yaml` 记录待重试的 ID。过滤跳过的消息也会推进进度。放宽筛选后想补一条，可直接提交那条链接。批量补扫前先备份记录，再明确调整起点和终点。
- **频道标识**可以是公开用户名、带符号的会话数字 ID，或表示自己收藏夹的 `me`。私有链接中 `/c/` 后的数字不能原样当作完整会话 ID。已配置 Bot 时可用 `/get_info` 查询。

## 写一个过滤条件

条件成立才保留该条消息。先用很小的范围试跑。「设置 → 下载与筛选」中的媒体类型和格式也会限制下载。例如某个 MP4 作为文件上传时，Telegram 可能将它标成 `document`。

| 筛选目的 | 在 Web 的「过滤规则」中填写 |
| --- | --- |
| 只要照片或视频 | `media_type == 'photo' or media_type == 'video'` |
| 视频或文档，且不超过 20 MB | `(media_type == 'video' or media_type == 'document') and file_size <= 20MB` |
| 说明文字含 #release，可跨行 | `caption == r'(?s).*#release.*'` |
| 原文件名以 .pdf 结尾，忽略大小写 | `file_name == r'(?i).*\.pdf'` |
| 只要 2025 年 1 月发送的消息 | `message_date >= 2025-01-01 and message_date < 2025-02-01` |
| 只要论坛中话题 ID 为 41 的消息 | `topic_id == 41` |

文本用英文单引号，数字和日期不加引号。大小用整数紧接 `B`、`KB`、`MB`、`GB` 或 `TB`，每级相差 1024 倍。日期按下载器进程所在时区计算，容器时区可能和电脑不同。正则表达式匹配整个字段，匹配中间一段时在两侧加 `.*`。写进 YAML 时可用 `download_filter: >-`，下一行缩进两个空格写表达式，保留正则里的反斜杠。

还可以比较 `id`、`media_width`、`media_height`、`media_duration`、`sender_id` 或 `reply_to_message_id`。部分消息缺少这些信息。已启用 Bot 时，先用 `/get_info` 查看实际字段，再用 `/add_filter` 检查语法。

## 进阶操作 · 把消息发到别处

> **这些操作会以已登录的 Telegram 账号实际发送消息。** 请先确认有权分享内容，目标允许发言，并用自己控制的测试会话试一条。受保护的内容不能转发。

- **转发历史**。选「新建任务 → 转发」，来源和目标填不同的用户名或会话 ID。起始 ID 填一条已核对的消息，结束留空只发这一条。要发一段时填不小于起点的正整数，包含首尾。选「复制消息」隐藏转发来源或「原样转发」保留来源，再点「核对转发 → 确认转发」。
- **监听新消息**。选「新建任务 → 监听转发」，填写来源、目标和方式，核对后点「开启监听」。新规则从当前最新消息之后开始，重启会按保存的位置继续。可在任务详情中暂停，或用「停止监听」移除 Web 规则。已发送的消息会保留。
- **先下载再上传**。在频道任务填「上传目标」或设置该项的 `upload_telegram_chat_id`，下次启动便会按频道规则重新上传到 Telegram。默认保留本地副本。只想复制或转发时用前两项即可。

Web 的转发和监听表单没有过滤框，频道里的 `download_filter` 只影响那条频道规则。需要筛选后直接转发时用 [Bot 命令](https://github.com/tangyoha/telegram_media_downloader/wiki/Bot-Guide)。避免重复创建同一条监听，或设置 A → B → A 的循环。

## 查找遗漏的文件

先核对登录账号能否打开原消息，再检查消息 ID、过滤条件、媒体类型和保存目录。多个就绪任务按文件轮流下载，排队时可以等待当前文件处理完。看到投递状态不确定或重复保护提示时，先查看目标会话，保留原记录，避免反复提交。

[保存目录、命名和格式](https://github.com/tangyoha/telegram_media_downloader/wiki/Configuration) · [重启与恢复](https://github.com/tangyoha/telegram_media_downloader/wiki/Recovery)
