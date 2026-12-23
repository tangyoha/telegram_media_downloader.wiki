# Linux 和 macOS 免安装包

[English](https://github.com/tangyoha/telegram_media_downloader/wiki/Native-Packages-EN) · [首页](https://github.com/tangyoha/telegram_media_downloader/wiki/Home) · [Windows](https://github.com/tangyoha/telegram_media_downloader/wiki/Windows) · [升级与回滚](https://github.com/tangyoha/telegram_media_downloader/wiki/Upgrade-3.0)

压缩包包含 Python、Rust 下载引擎和网页资源。解压后在终端运行 `./tdl`，再用浏览器操作。已有安装请先看本页的[迁移说明](#迁移已有安装)。

## 1. 找到适用的包

从[正式版 v3.0.1](https://github.com/tangyoha/telegram_media_downloader/releases/tag/v3.0.1) 下载下表中的一个压缩包和配套的 [SHA256SUMS](https://github.com/tangyoha/telegram_media_downloader/releases/download/v3.0.1/SHA256SUMS) 校验文件。

| 系统 | 处理器 | 下载 |
| --- | --- | --- |
| Linux | x86_64 | [telegram-media-downloader-3.0.1-linux-x64.tar.gz](https://github.com/tangyoha/telegram_media_downloader/releases/download/v3.0.1/telegram-media-downloader-3.0.1-linux-x64.tar.gz) |
| Linux | aarch64 或 arm64 | [telegram-media-downloader-3.0.1-linux-arm64.tar.gz](https://github.com/tangyoha/telegram_media_downloader/releases/download/v3.0.1/telegram-media-downloader-3.0.1-linux-arm64.tar.gz) |
| macOS | Intel | [telegram-media-downloader-3.0.1-macos-x64.tar.gz](https://github.com/tangyoha/telegram_media_downloader/releases/download/v3.0.1/telegram-media-downloader-3.0.1-macos-x64.tar.gz) |
| macOS | Apple 芯片 | [telegram-media-downloader-3.0.1-macos-arm64.tar.gz](https://github.com/tangyoha/telegram_media_downloader/releases/download/v3.0.1/telegram-media-downloader-3.0.1-macos-arm64.tar.gz) |

Linux 可运行 `uname -m` 查看架构，运行 `getconf GNU_LIBC_VERSION` 确认 glibc 为 2.28 或更高版本。Mac 请在「关于本机」查看芯片。当前 macOS 包未经 Apple Developer ID 签名或公证。若系统阻止启动，可用[源码安装](https://github.com/tangyoha/telegram_media_downloader/wiki/Source)。

> [正式版 v3.0.0](https://github.com/tangyoha/telegram_media_downloader/releases/tag/v3.0.0) 只发布了 Windows 独立包。要在 Mac 或 Linux 上使用该正式版，请选[源码安装](https://github.com/tangyoha/telegram_media_downloader/wiki/Source)或 [Docker](https://github.com/tangyoha/telegram_media_downloader/wiki/Docker)。

## 2. 校验、解压、启动

将选好的压缩包和同一次构建的 `SHA256SUMS` 放在新的可写目录。在该目录打开终端，把第一行改为实际文件名。下面仅校验选中的文件。

```sh
archive='telegram-media-downloader-3.0.1-linux-x64.tar.gz'
if command -v sha256sum >/dev/null; then
  sha256sum "$archive"
else
  shasum -a 256 "$archive"
fi
awk -v file="$archive" '$2 == file {print $1, $2}' SHA256SUMS
```

确认输出两行，文件名和 64 位摘要完全相同。找不到对应条目、出现重复条目或校验不一致时，请停止并重新下载。确认目录中没有旧的 `tdl/` 后执行以下命令。

```sh
tar -xzf "$archive" && cd tdl && ./tdl --check-runtime
```

看到 `"ok": true` 和 `"network": false` 表示离线检查通过。保留整个 `tdl/` 目录，包括 `_internal/`、执行权限和符号链接。在同一终端启动程序。

```sh
./tdl
```

## 3. 打开管理页

1. 保留终端窗口，手动打开终端显示的地址。远程服务器请用 [SSH 隧道](https://github.com/tangyoha/telegram_media_downloader/wiki/Network)。
2. 在全新目录首次启动时，v3.0.1 会在 `tdl` 目录创建 `config.yaml` 和 `data.yaml`。用 `config.yaml` 中 `web_login_secret` 的 8 位随机密码解锁。已有配置沿用原密码。
3. 按[第一次下载](https://github.com/tangyoha/telegram_media_downloader/wiki/First-Download)登录并创建任务。默认文件保存在 `tdl/downloads/`。下次进入同一 `tdl` 目录运行 `./tdl` 即可。

## 迁移已有安装

先停旧程序，按[升级清单](https://github.com/tangyoha/telegram_media_downloader/wiki/Upgrade-3.0)备份。将新包解压到另一个目录，完成离线检查。首次正常启动前，将迁移后的配置、进度和 `sessions/` 放到新程序旁。保留原下载目录及隐藏断点。继续使用原系统账户、授权目录和配对密钥，保留自定义的 `TMD_CONFIG_DIR`、`TMD_PROFILE_DIR` 和 `TMD_KEY_FILE`。

确认账号、保存路径和一次小文件下载正常，再更新 systemd 或 launchd 的程序路径与工作目录。不要让新旧程序同时写入一份数据。[恢复与故障排查](https://github.com/tangyoha/telegram_media_downloader/wiki/Recovery)
