# 在 Telegram 私聊里控制下载器

[Wiki 首页](https://github.com/tangyoha/telegram_media_downloader/wiki/Home) · [English](https://github.com/tangyoha/telegram_media_downloader/wiki/Bot-Guide-EN)

如果只想在浏览器粘贴一条链接，直接看[下载指南](https://github.com/tangyoha/telegram_media_downloader/wiki/Download-Guide)。Bot 适合在手机上给正在运行的下载器发指令。文件保存在运行下载器的设备上。

## 第一次连接自己的 Bot

1. 先在下载器里用自己的 API ID 和 API Hash [登录 Telegram 用户账号](https://github.com/tangyoha/telegram_media_downloader/wiki/First-Download)。这个账号负责读取链接、下载频道历史和发送转发消息。Bot 单独接收命令和直接发给它的附件。
2. 在 Telegram 打开 [@BotFather](https://t.me/BotFather)，发送 `/newbot`，按提示选择显示名和用户名，私下保存它返回的令牌。**令牌只填入自己的下载器**。不要把令牌、API Hash、登录码或会话文件发给 Bot、群聊或公开的故障报告。
3. 在「设置 → Bot 与转发」打开「启用 Bot」，填入令牌。首次使用先留空「允许操作的用户 ID」。点「保存更改」并重启下载器。只从 Web 或 Bot 下单可保持频道任务列表为空。
4. 用**登录下载器的同一个账号**私聊刚创建的机器人，发送 `/start` 或 `/help`。看到帮助列表说明已连接。之后的命令都发给这个机器人，BotFather 只负责管理机器人。群里的命令不会被处理。

不用 Web 时，停机后编辑 `config.yaml`。保留自己的 `api_id`、`api_hash`、登录设置和已有任务，在顶层设置以下两项。将占位文字换成自己的令牌，已有同名字段就修改原值。保存后启动下载器。

```yaml
bot_token: "REPLACE_WITH_YOUR_OWN_BOT_TOKEN"
allowed_user_ids: []
```

## 先查一条，再下载

每次只发送一条命令。以下示例用公开频道的消息说明格式。示例附件可能很大，建议先换成你有权保存的小文件。

| 发给自己的 Bot | 预期结果 |
| --- | --- |
| `/get_info https://t.me/minios_news/354` | 查看会话 ID、消息 ID、媒体类型和大小等信息 |
| `https://t.me/minios_news/354` | 下载这条消息中的附件。单独发送链接，不附加说明 |
| 直接发送或转发一个媒体附件给 Bot | 下载 Bot 收到的附件。请确认你愿意把附件交给这个 Bot |
| `/download https://t.me/minios_news 354 354` | 两端 ID 相同，只检查这一条 |
| `/set_language zh` | 改变下载器和 Bot 的提示语言。可选 `zh`、`en`、`ru`、`ua`，Web 界面语言单独设置 |

查看 Bot 的进度回复。完成后到下载器的保存目录找文件，默认在工作目录的 `downloads/` 下。Web 已启用时也可以在任务列表查看进度。

## 批量下载和筛选

先发第一行检查语法。确认来源和范围后，再单独发第二行创建下载任务。

```text
/add_filter media_type == 'document' and file_size <= 20MB
/download https://t.me/minios_news 350 354 media_type == 'document' and file_size <= 20MB
```

- **每次都写条件**。`/add_filter` 只检查表达式，不保存也不下载。实际条件直接写在命令末尾，不加最外层引号或方括号。更多示例见[下载指南](https://github.com/tangyoha/telegram_media_downloader/wiki/Download-Guide)。
- **起止 ID 都包含**。`350 354` 会检查这段范围，`350 0` 会一直读到本轮最新消息。第一次不要用 `1 0`，它可能读取整个频道。
- **私有频道**可以用该频道中复制的消息链接作为来源，保留 `/c/` 和完整路径。范围仍由后面的两个 ID 决定。下载器登录的账号必须能访问该频道。
- **论坛**中，频道根链接覆盖所有话题。把某个话题中的消息链接作为 `/download` 或 `/forward` 的来源，会将范围限制在该话题。单独发送同一链接只下载对应的消息。批量命令不接受带 `?comment=` 的链接。

## 进阶操作 · 转发历史、监听和评论

> **以下命令会用已登录的用户账号实际发消息，发送命令后没有 Web 的二次确认。** 请先确认来源允许分享、目标允许发言。先试一个自己控制的目标，核对结果后再扩大范围。不能转发受保护的内容或把 Bot 设为目标。

下面是命令模板。把 `<来源>`、`<目标>` 换成不同的完整频道或群组链接，把 `<目标帖子>` 换成开通评论的频道帖子链接，去掉尖括号。`42` 是示例来源消息 ID，两处都要替换。每次只选择需要的一行。

```text
/forward <来源> <目标> 42 42
/listen_forward <来源> <目标> media_type == 'photo'
/forward_to_comments <来源> <目标帖子> 42 42
```

- `/forward` 发送已有消息，两个 ID 后可以追加过滤条件。账号本人可把目标填成 `me`，先发到自己的收藏夹。默认 `copy` 复制消息并隐藏转发来源，`forward` 保留转发来源。在「Bot 与转发」或 `telegram_forward_mode` 修改默认方式。
- `/listen_forward` 不填起止 ID。新规则从当前最新消息之后开始，上例只转发之后的照片。重启后按保存位置继续。监听来源不能用单个论坛话题链接。监听整个论坛时，重启后规则可能暂停，核实范围后重新发送相同命令可保留原位置。避免同时在 Web 建相同规则或形成循环。
- `/forward_to_comments` 把来源消息发到目标帖子的关联讨论区。目标应是帖子本身的链接，例如 `https://t.me/频道用户名/帖子ID`。需要能在讨论组发言。两个来源 ID 后也可加过滤条件。

## 如何停下

私聊发送 `/stop`，选择下载、转发或监听转发，再选任务编号。选「全部」会停止该菜单列出的所有同类任务。按钮过期就重新发 `/stop`。**停止监听会删除这条规则**，已发消息保留。更改监听过滤条件或方式前，先停止旧规则。新规则从重新注册时开始，期间漏掉的历史可用明确范围补发。Web 创建的监听在 Web 详情里停止。

## 谁可以操作

默认只有登录账号本人能用。确需共享时，在「允许操作的用户 ID」中填入核实过的 Telegram **用户数字 ID**，多人用英文逗号分隔，保存并重启。不要填群号、手机号或 Bot 令牌。

- 额外授权的用户可以通过你的登录账号操作它可访问的群组和频道，包括请求转发。列表不会把权限限制到某一个频道。只授权可信的人。
- 只有本人能通过这些命令访问用户私聊和自己的收藏夹。Telegram 登录通知账号 `777000` 被排除。额外用户只能停止自己的 Bot 任务，账号本人可以停止所有人的 Bot 任务。
- 撤权时从列表移除用户并重启。该用户的监听规则会保留但不运行，重新授权前请核对旧规则。需要永久移除时，趁规则仍可见先用 `/stop` 清理。

## 没有回复或结果不确定

检查下载器是否还在运行、Telegram 用户是否已登录、私聊对象和发送账号是否正确。更换机器人后若出现 `bot_identity_mismatch`，请先核对令牌和原 Bot 会话身份。转发结果不确定时，先检查目标会话，保留投递记录，避免重复发送。

[配置说明](https://github.com/tangyoha/telegram_media_downloader/wiki/Configuration) · [重启与恢复](https://github.com/tangyoha/telegram_media_downloader/wiki/Recovery)
