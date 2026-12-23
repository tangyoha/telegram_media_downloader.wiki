# 连接 Telegram、访问管理页和排查 403

[首页](https://github.com/tangyoha/telegram_media_downloader/wiki/Home) · [English](https://github.com/tangyoha/telegram_media_downloader/wiki/Network-EN) · [Docker 安装](https://github.com/tangyoha/telegram_media_downloader/wiki/Docker)

先看失败发生在哪一步。浏览器访问管理页和下载器访问 Telegram 使用各自的网络设置。

| 现象 | 从哪里查起 |
| --- | --- |
| 浏览器打不开或返回 403 | 先确认下面的管理页地址、端口和访问方式 |
| 管理页能打开，扫码、登录或下载超时 | 检查「代理设置」中下载器连接 Telegram 的地址 |
| `docker compose pull` 或构建时下载依赖失败 | 检查 Docker Desktop、Docker 守护进程或构建环境的联网设置 |
| 只有 rclone 上传失败 | 检查 rclone 的远端配置和进程环境。它不会自动采用 Telegram 代理 |

## 先从下载器所在设备打开网页

`127.0.0.1` 指向发起连接的设备或容器自己。在手机打开这个地址只会访问手机。`0.0.0.0` 是监听地址，请勿把它填进浏览器。

| 运行方式 | 浏览器地址和换端口的方法 |
| --- | --- |
| Windows、macOS 或 Linux 直接运行 3.0.1 | 先看启动终端的 `Web:` 地址。新安装默认仅本机访问。首次生成配置时若 5000 已被占用，例如 macOS 上已有其他服务，程序会选一个可用端口并保存。已有配置继续使用原端口 |
| 3.0.1 Docker Bridge，包括快速启动 | 默认 [http://127.0.0.1:5000/](http://127.0.0.1:5000/)。在宿主机项目目录的 `.env` 设 `TMD_WEB_PORT=15000`，重新执行原 Compose 的 `up -d --no-build`，再访问 [http://127.0.0.1:15000/](http://127.0.0.1:15000/)。Docker 发布端口冲突时需要手动换端口 |
| v3.0.0 原生或 Docker Host，以及已有的 Host 安装 | 确认 `enable_web: true` 并配置管理密码。本机访问建议 `web_host: 127.0.0.1`。端口设为 `web_port: 15000` 时重启下载器，再用浏览器访问 15000 |

**Bridge 的内外端口可以不同**。例如宿主机发布 15000，容器仍保留 `web_host: 0.0.0.0` 和 `web_port: 5000`。使用原有自定义容器端口时，`.env` 中的 `TMD_WEB_INTERNAL_PORT` 必须与 `web_port` 相同。保留 Compose 在宿主机的 `127.0.0.1` 绑定，使用更新的 Docker Engine，参阅 [Docker 端口发布说明](https://docs.docker.com/engine/network/port-publishing/#publishing-ports)。

在正确的管理页地址后加 `/api/health`，例如 [http://127.0.0.1:5000/api/health](http://127.0.0.1:5000/api/health)。看到 `{"ok":true}` 表示浏览器已连上 Web 服务。是否登录 Telegram 请在管理页确认。

## Telegram 代理应该填什么

能直连就选「直接连接」。需要代理时，在登录页打开「代理设置」，或进入「设置 → 网络代理」。选协议，分别填主机名和实际端口。主机名栏只填地址，去掉 `http://` 等前缀。保存后按页面提示重启。

| 代理实际运行在哪里 | 在下载器中填写的主机名 |
| --- | --- |
| 原生 Windows、macOS 或 Linux，与下载器同一台电脑 | `127.0.0.1`，前提是代理监听该地址 |
| Docker Desktop 的宿主机，下载器用 Bridge | `host.docker.internal`，详见 [Docker Desktop 宿主机访问](https://docs.docker.com/desktop/features/networking/networking-how-tos/#i-want-to-connect-from-a-container-to-a-service-on-the-host) |
| 原生 Linux 宿主机，下载器用 Bridge | 先启用下文的网关映射，再填 `host.docker.internal` |
| Docker Host 模式的宿主机 | 可用宿主机上实际能连通的 `127.0.0.1` 和代理端口 |
| 同一 Docker 网络中的其他代理容器 | 填代理服务名和容器内部端口 |
| 代理在笔记本，下载器在 NAS 或另一台服务器 | 填笔记本的实际内网 IP，例如 `192.168.1.20`，确保代理允许该设备连接 |

例如，在 Docker Desktop 的 Bridge 容器里使用电脑上的 SOCKS5 代理，若代理实际监听 7897，选择 `socks5`、主机 `host.docker.internal`、端口 `7897`。这里的 7897 是代理端口，与管理页端口无关。

**原生 Linux Bridge** 可在正在使用的 Compose 文件中找到服务 `telegram_media_downloader` 下的这行注释，去掉开头的 `#`，与 `environment` 保持同级。

```yaml
extra_hosts: ["host.docker.internal:host-gateway"]
```

使用原 Compose 文件重新执行 `up -d --no-build`。单文件快速启动使用 `docker compose up -d --no-build`，源码项目使用 `docker compose --project-directory . -f docker/quick.yaml up -d --no-build`。网关映射只解决主机名解析。代理还需监听容器能到达的宿主机接口，并用防火墙限制来源。不要向公网开放代理。

登录、下载、重连和 Bot 共用 Telegram 代理。支持 `socks5`、`socks4` 和 `http`（CONNECT）。更换服务器后重新填写需要的认证信息，SOCKS4 只支持用户 ID。手动切回直连时同时检查 `proxy` 和旧的 `py_proxy`，避免残留或冲突。详见[配置说明](https://github.com/tangyoha/telegram_media_downloader/wiki/Configuration)。

## 从另一台设备访问

### 服务器或 NAS 优先用 SSH 隧道

保留服务器本机访问限制。假设服务器的管理页地址是 `http://127.0.0.1:5000/`，在**你自己的电脑**执行以下命令，将 `user@server` 换成 SSH 用户和服务器地址。

```sh
ssh -N -L 127.0.0.1:5000:127.0.0.1:5000 user@server
```

保持 SSH 连接，在自己电脑的浏览器访问 [http://127.0.0.1:5000/](http://127.0.0.1:5000/)。如果服务器对外提供的本机端口是 15000，命令两处 5000 和浏览器地址都改成 15000。Bridge 按宿主机发布的端口填写。只改隧道一端可能触发 403。

### 可信局域网直接访问

使用原生运行或 Host 网络。限制防火墙只允许可信设备，再设置 `web_host: 0.0.0.0` 并重启。在另一台设备用宿主机实际的私有 IPv4 地址，例如 `http://192.168.1.7:5000/`。直接 HTTP 的局域网检查接受 `10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`，请使用数字 IP。

**HTTP 会明文传输管理密码、验证码和会话信息。** 不要把管理端口暴露到公网。3.0.1 Bridge 只支持本机访问，远程管理可沿用 SSH。需要 Host 部署时，3.0.1 源码提供独立的 `docker/host.yaml`，它使用单文件挂载。已有快速安装切换前请先备份并核对目录挂载，见 [Docker 指南](https://github.com/tangyoha/telegram_media_downloader/wiki/Docker)。

### 已有 HTTPS 反向代理

适用于原生运行或 Host 网络。下面假设代理与下载器同机，代理通过 IPv4 回环连接上游，域名由你控制且已配置有效的 HTTPS 证书。停机后将这些字段合并到原配置中，保留 Web 开关和管理密码。

```yaml
web_host: 127.0.0.1
web_port: 5000
web_public_origin: https://downloads.example.org
web_trusted_proxies: ["127.0.0.1/32"]
```

将示例域名替换为实际域名。`web_public_origin` 只含 `https://`、主机和非默认端口，末尾不加路径或斜杠。代理须覆盖上游请求的 `Host` 为同一外部主机及非默认端口，并覆盖 `X-Forwarded-Proto` 为 `https`。只信任实际连接下载器的代理地址，勿信任整个局域网。重启后仅通过该 HTTPS 地址访问，直接 HTTP 请求会被拒绝。

## 遇到 403 怎么查

| 现象 | 处理方式 |
| --- | --- |
| v3.0.0 映射容器端口后出现 `invalid_origin` | 使用匹配该版本的 Host 配置。旧版还会检查来源是否为回环，只把两个端口改成相同可能仍失败 |
| 3.0.1 Bridge 返回 `invalid_origin` | 核对浏览器用的是 `127.0.0.1` 或 `localhost` 与宿主机发布端口。`TMD_WEB_PUBLISHED_PORT` 必须与宿主机发布端口一致。容器需有唯一的私有 IPv4 默认网关，只接受回环或该网关的连接。保留本机端口绑定，勿混加 HTTPS 代理字段 |
| 直接 HTTP 或 HTTPS 被拒绝 | 直接 HTTP 不接受 `Forwarded` 或 `X-Forwarded-*` 头。HTTPS 检查代理实际来源、浏览器地址、`Host` 和 `X-Forwarded-Proto` 是否一致 |
| 出现 `cross_site` 或 `csrf` | 用正确地址直接打开一个新标签页，重新载入并解锁。避免在不同端口、域名或内嵌页面间复用旧会话 |

保留来源和 CSRF 校验。排查 Web 访问问题无需重置 Telegram 会话。反馈问题时只提供版本、部署方式、脱敏后的端口和错误代码，遮盖密钥、二维码、密码、验证码、令牌和私有链接。
