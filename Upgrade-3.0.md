# 升级到 3.0.1

[English](https://github.com/tangyoha/telegram_media_downloader/wiki/Upgrade-3.0-EN) · [Windows](#windows) · [macOS](#macos) · [Linux](#linux) · [Docker](#docker) · [验收](#验收) · [回滚](#回滚)

本页介绍如何从 2.x 或 3.0.0 升级到[正式版 3.0.1](https://github.com/tangyoha/telegram_media_downloader/releases/tag/v3.0.1)。已在使用 3.x 的用户也可以用这份清单迁移。**先停旧程序，先备份，再改副本。** 不要在原目录解压覆盖，也不要让两个实例共用一份可写数据。

| 你现在的情况 | 需要重新登录吗 |
| --- | --- |
| 2.x 使用 Pyrogram 登录个人账号 | 需要。3.0 改用 Rust，旧用户会话不能导入。保留 Bot 会话 |
| 3.x 原机升级，系统账户、授权和配对密钥齐全 | 通常不用。保留原有授权、`sessions/` 和配置 |
| 更换操作系统或 Windows 用户 | 请在新环境独立登录。不要复制授权后同时运行两份客户端 |

> **已有用户不要用全新安装步骤替代迁移。** 3.0.1 的自动初始化只适用于全新目录。已配置的密码、订阅和下载路径不会自动迁移到另一个空目录。

## 先做一份能还原的备份

1. 记下原版本、启动命令、运行用户、工作目录和最近一条成功下载的消息 ID。先暂停任务或等当前文件结束，再按 Ctrl+C 正常退出，或停止原服务。Docker 在原项目目录执行 `docker compose stop`。原来指定过 `-p`、`--project-directory` 或 `-f` 时，每条 Compose 命令都要带上相同参数。
2. 复制下面的内容到**项目和公开仓库之外**的私有位置。检查副本可以读取。使用自定义存储路径时备份真实目标，包含隐藏文件。
3. 在**迁移副本**的 `sessions/` 内，仅把下列旧个人账号文件移到备份区。没有的文件跳过。保留 `media_downloader_bot.session` 和其他 Bot 文件。即使只剩一个旧的辅助文件，3.0 也会阻止启动。

```text
media_downloader.session
media_downloader.session-wal
media_downloader.session-shm
media_downloader.session-journal
```

| 内容 | 要保留的文件和目录 |
| --- | --- |
| 配置与进度 | `config.yaml`、`data.yaml`、存在时的 `bot.yaml`、`.env`。保留 `chat`、`last_read_message_id` 和 `ids_to_retry` |
| 账号与任务 | 整个 `sessions/`，包含 Bot 会话、监听规则、Web 任务和 3.x 的 `user-v2.db`。另存上面列出的旧文件 |
| 下载与续传 | 实际的 `save_path`（默认 `downloads/`）、`temp/`、隐藏的 `.tdl-*` 断点和摘要。保留原目录层级 |
| 自定义项 | 服务定义、Compose 文件、挂载清单、rclone 配置和外接存储路径。凭据不要贴进 Issue |
| 已有 3.x 授权 | Windows 保留 `%USERPROFILE%\.telegram_media_downloader\default`，由同一 Windows 用户使用 `grammers.dpapi`。macOS/Linux 默认在 `~/.telegram_media_downloader/default`，分别保护 `grammers.vault` 和配对的 `profile.key`。自定义时检查 `TMD_PROFILE_DIR` 和 `TMD_KEY_FILE`。Docker 见下文 |

**已有 3.x 账号绑定但当前环境缺少授权时**，程序会阻止普通首次登录。请先恢复原授权和密钥。更换系统或 Windows 用户时，使用匹配环境的 SDK 显式登录原账号（例如在装好相同依赖的环境运行 `python -m tmd_grammers.login --config config.yaml`），成功后再启动下载器。不要为了重新扫码删除 `sessions/user-v2.db`。

## 迁移配置

在原配置的副本上逐项修改。不要整份复制示例覆盖原文件，也不要把已有频道改成 `chat: []`。启动前检查原有转发目标和自动任务，登录后它们可能立即运行。

- **登录**。保留有效的 `api_id` 和 `api_hash`。首次登录使用本人 [Telegram 应用凭据](https://my.telegram.org/apps)。若保留了示例占位值，先删掉这两个占位字段或换成自己的值。启用 Web 时需有独立的 `web_login_secret`。3.0.0 通过界面设置新密码要求至少 12 个字符，3.0.1 改为至少 8 个字符。程序不会强制更换已有密码。
- **本机 Web**。Windows、macOS、Linux、源码和 Host 网络部署可用 `enable_web: true`、`web_host: 127.0.0.1` 和 `web_port: 5000`。只通过本机或 SSH 隧道访问。3.0.1 Bridge 的容器内监听地址不同，见[网络指南](https://github.com/tangyoha/telegram_media_downloader/wiki/Network)。
- **旧字段**。把 `telegram_schedule: legacy` 改为 `priority` 或 `single`。`download_engine` 和 `telegram_backend` 的旧兼容值可以保留，个人账号仍使用 Rust。`proxy` 与 `py_proxy` 冲突时只保留一份正确配置。
- **保留文件**。重新上传至 Telegram 成功后，3.0 默认保留本地副本。需要清理时再明确设置 `after_upload_telegram_delete: true`。网盘清理是另一个开关。新旧版本行为见[恢复指南](https://github.com/tangyoha/telegram_media_downloader/wiki/Recovery)。
- **后台运行**。只跑终端批处理或 Bot 的用户可保留 `enable_web: false`。第一次先在可交互的终端完成授权，确认成功再恢复后台服务。

## Windows

1. 从[发布页](https://github.com/tangyoha/telegram_media_downloader/releases/tag/v3.0.1)下载 Windows x64 ZIP 和 `SHA256SUMS`，按 [Windows 校验说明](https://github.com/tangyoha/telegram_media_downloader/wiki/Windows)核对，解压到新的可写目录。保留整个 `tdl` 目录和 `_internal`。
2. 将迁移后的配置和 `sessions/` 放在新 `tdl.exe` 旁。沿用原下载目录或复制完整下载树。Windows 原先用源码的用户也可以迁到此包。
3. 用原 Windows 账户在新 `tdl` 目录打开 PowerShell。先检查，再运行。

```powershell
.\tdl.exe --check-runtime
.\tdl.exe
```

4. 3.0.1 会尝试自动打开本机管理页，若未打开可手动访问配置中的地址。需要排查错误时保留 PowerShell 窗口。完成[验收](#验收)再更新快捷方式或计划任务。

## macOS

**使用 3.0.1 独立包时**，请在首次启动前按[独立包迁移步骤](https://github.com/tangyoha/telegram_media_downloader/wiki/Native-Packages#迁移已有安装)恢复配置和数据。以下命令适用于 v3.0.1 正式版源码。

下载 [3.0.1 源码](https://github.com/tangyoha/telegram_media_downloader/archive/refs/tags/v3.0.1.zip) 并解压到新目录。当前用户需安装兼容的 CPython 3.11–3.15，支持 Apple Silicon 和 Intel。把迁移副本放在 `media_downloader.py` 旁。以原用户进入新目录执行以下命令。

```sh
python3 --version
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python media_downloader.py --check-runtime
.venv/bin/python media_downloader.py
```

若 5000 已被占用，在配置中选空闲的 `web_port`，浏览器同步换端口。使用 launchd 时，验收后再修改启动路径、解释器和工作目录。保持原用户与 HOME。

## Linux

**使用 3.0.1 独立包时**，请在首次启动前按[独立包迁移步骤](https://github.com/tangyoha/telegram_media_downloader/wiki/Native-Packages#迁移已有安装)恢复配置和数据。以下命令适用于 v3.0.1 正式版源码。

下载同一份[源码](https://github.com/tangyoha/telegram_media_downloader/archive/refs/tags/v3.0.1.zip)，支持 x86_64 或 arm64、glibc 2.28+。先停止旧的 systemd 服务、计划任务或终端进程。用实际运行服务的账户进入新目录，放好配置副本、会话和下载树。虚拟环境需使用 CPython 3.11–3.15。

```sh
python3 --version
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python media_downloader.py --check-runtime
.venv/bin/python media_downloader.py
```

原来使用 systemd 时，验收后同步 `User`、`WorkingDirectory`、`ExecStart` 和自定义授权路径。不要先用 root 登录再切回普通用户。在远端管理时从自己的电脑建立 [SSH 隧道](https://github.com/tangyoha/telegram_media_downloader/wiki/Network)。

## Docker

**3.0.0 升级到 3.0.1**。先按上文停机备份，包括 `/state`、`/keys`、`/app/sessions` 对应的卷。保留原项目名、卷名、绑定目录、`TMD_CONFIG_DIR` 和网络模式。原先使用 `network_mode: host` 时，继续使用原 `web_port`。只需把原服务的镜像行改为 `image: tangyoha/telegram_media_downloader:3.0.1`，然后跳到下面的「拉取和启动」。不要用新安装的 `docker/quick.yaml` 覆盖原部署。

### 从 2.x 迁移

**先确认真实挂载。** [2.2.6 示例](https://github.com/tangyoha/telegram_media_downloader/blob/v2.2.6/docker-compose.yaml)将 `./sessions` 绑定到 `/app/sessions`，[3.0.0 示例](https://github.com/tangyoha/telegram_media_downloader/blob/v3.0.0/docker-compose.yaml)改用命名卷。直接替换文件可能让原 Bot 会话从容器中消失。

1. 在原目录记下 Compose 项目名、服务名、旧镜像标签和实际镜像 ID，保留旧镜像以便回滚。停机后备份主机目录和卷。若旧版本只在容器内保存了 `/app/bot.yaml`，重建前先从已停止的旧容器复制出来，检查后再放到新版的 `/app/sessions/bot.yaml`。
2. 在原 Compose 文件副本里合并匹配原网络的 3.0.1 配置，参照 [Bridge](https://github.com/tangyoha/telegram_media_downloader/blob/v3.0.1/docker-compose.yaml) 或 [Host](https://github.com/tangyoha/telegram_media_downloader/blob/v3.0.1/docker/host.yaml)。保留项目名、原目录和自定义绑定。增加并持久化 `state:/state`、`keys:/keys`，保留 `/app/sessions` 的数据来源。对应命名卷要在文件顶层的 `volumes` 声明。不要执行 `docker compose down -v`。
3. 原来使用 `./sessions` 时，最简单的做法是**继续使用原绑定**，仅移开上文列出的旧个人会话。若确实要迁入新卷，先备份，使用空的目标卷，按下文可选步骤复制。不能让两个挂载同时指向 `/app/sessions`。
4. 原来用 Host 时保留 `network_mode: host`，直接使用 `web_port`，省略 `ports`。原来用 Bridge 时，沿用宿主机端口，例如在 `.env` 设置 `TMD_WEB_PORT=8050`。照 3.0.1 的 Bridge 示例配置回环绑定与端口环境变量。启用 Web 时在容器内设 `web_host: 0.0.0.0`，`web_port` 与 `TMD_WEB_INTERNAL_PORT` 一致，默认 5000。详见[网络说明](https://github.com/tangyoha/telegram_media_downloader/wiki/Network)。

### 拉取和启动

在原项目目录、使用原项目名逐条执行。镜像应固定为 `tangyoha/telegram_media_downloader:3.0.1`。

```sh
docker compose config --quiet
docker compose pull telegram_media_downloader
docker compose run --rm --no-deps telegram_media_downloader python media_downloader.py --check-runtime
```

<details>
<summary>可选，复制已清理的旧 sessions 目录到新空卷</summary>

仅当新版已选 `sessions:/app/sessions`、旧目录仍是 `./sessions`、旧服务已停止时执行。下面的命令以只读方式挂载旧目录，目标非空会停止。先核对工作目录和卷名。执行失败时检查原因，切勿清空原卷。

```sh
test -d "$PWD/sessions" &&
docker compose run --rm --no-deps -v "$PWD/sessions:/old:ro" telegram_media_downloader sh -ec '
  test -d /old
  entries=$(ls -A /app/sessions)
  test -z "$entries"
  cp -a /old/. /app/sessions/
'
```

</details>

使用 Web 的用户可以直接启动。仅终端登录且尚未授权时，先运行 `docker compose run --rm --no-deps telegram_media_downloader python -m tmd_grammers.login --config config.yaml`。若配置目录为 `/app/settings`，将参数改为 `--config /app/settings/config.yaml`。

```sh
docker compose up -d --no-build
docker compose ps -a
docker compose logs --tail=60 telegram_media_downloader
```

## 验收

- `--check-runtime` 应返回 `"ok": true` 和 `"network": false`。它离线检查安装，不会验证你实际的配置和 Telegram 连接。
- 确认打开的是原来的 Telegram 账号，新授权只做一次。核对频道游标、重试列表、下载路径和 Bot 权限。若仍有旧日期过滤规则，请逐项复核。
- [用一条有权访问的小消息](https://github.com/tangyoha/telegram_media_downloader/wiki/First-Download)验证文件大小与保存路径。若有自动转发，先核对目标和历史发送记录，避免重复投递。
- 正常停机并重启。Web 管理页可能需要重新解锁，Telegram 不应再次要求扫码。若要求重登，先核对系统用户、配置目录、三个卷及密钥。

## 回滚

停止 3.0 并保留本次运行的配置、账本和新增文件。启用**升级前的备份副本**及对应的旧程序、虚拟环境或镜像，恢复原目录、旧个人会话、挂载和服务定义。不要让 2.x 直接写入 3.0 的新数据库。核对迁移后已完成的下载和外发记录，处理游标差异后再恢复自动任务。旧 Telegram 授权若已失效，按旧版支持的方式重新登录。

[排查恢复问题](https://github.com/tangyoha/telegram_media_downloader/wiki/Recovery) · [配置参考](https://github.com/tangyoha/telegram_media_downloader/wiki/Configuration) · [回到目录](https://github.com/tangyoha/telegram_media_downloader/wiki/Home)
