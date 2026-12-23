# 在 macOS 和 Linux 上从源码运行

[English](https://github.com/tangyoha/telegram_media_downloader/wiki/Source-EN) · [首页](https://github.com/tangyoha/telegram_media_downloader/wiki/Home) · [Windows 免安装包](https://github.com/tangyoha/telegram_media_downloader/wiki/Windows) · [Docker](https://github.com/tangyoha/telegram_media_downloader/wiki/Docker) · [3.0 升级指南](https://github.com/tangyoha/telegram_media_downloader/wiki/Upgrade-3.0)

已下载文件名包含 `-linux-` 或 `-macos-` 的独立包？请按[免安装包教程](https://github.com/tangyoha/telegram_media_downloader/wiki/Native-Packages)操作，包内已包含 Python 和 Rust 引擎。

本页适合希望在本机虚拟环境中运行下载器的用户。普通安装会下载匹配平台的 Rust 引擎和所需的 Python 依赖，项目自带构建好的网页资源。无需先配置 Rust 或 Node.js 工具链。

**已有下载记录、授权或配置时**，先看[升级指南](https://github.com/tangyoha/telegram_media_downloader/wiki/Upgrade-3.0)。保留原工作目录和启动账户，停机后备份配置、进度、授权、密钥、会话和下载目录。请勿把旧配置替换成模板。

## 1. 确认平台和 Python

使用 **CPython 3.11–3.15**。在终端运行以下命令，确认处理器架构和默认解释器版本。

```sh
uname -m
python3 -VV
```

| 平台 | 官方引擎安装包的要求 |
| --- | --- |
| macOS | macOS 11 或更高，Intel x86_64 或 Apple Silicon arm64。所选 Python 版本也需支持你的系统 |
| Linux | x86_64 或 arm64（aarch64），glibc 2.28 或更高。可用 `getconf GNU_LIBC_VERSION` 检查。发布的 Linux wheel 面向 glibc |
| Windows | 支持 x64。直接使用[免安装包](https://github.com/tangyoha/telegram_media_downloader/wiki/Windows)更方便。下方另附源码开发的 PowerShell 命令 |

如果 `python3` 版本不在支持范围，请先安装支持的 CPython，再用对应命令创建虚拟环境，例如 `python3.12 -m venv .venv`。Linux 如提示缺少 `venv`，请安装发行版中与解释器匹配的虚拟环境组件。

## 2. 选择源码版本

下载[正式版 v3.0.1](https://github.com/tangyoha/telegram_media_downloader/releases/tag/v3.0.1) 的[源码 ZIP](https://github.com/tangyoha/telegram_media_downloader/archive/refs/tags/v3.0.1.zip) 并解压，进入包含 `media_downloader.py` 和 `requirements.txt` 的目录。也可以通过 Git 获取同一版本。

```sh
git clone --branch v3.0.1 --depth 1 https://github.com/tangyoha/telegram_media_downloader.git tmd-3.0.1
cd tmd-3.0.1
```

旧版 [v3.0.0 源码](https://github.com/tangyoha/telegram_media_downloader/archive/refs/tags/v3.0.0.zip) 需要手动配置，详见第 4 步。

## 3. 创建虚拟环境并检查运行环境

在选定的项目根目录逐条执行。创建虚拟环境只需一次。安装依赖时需要访问 PyPI 和 GitHub。

```sh
python3 -m venv .venv
. .venv/bin/activate
python --version
python -m pip install -r requirements.txt
python -m pip check
python media_downloader.py --check-runtime
```

- 激活后使用 `python -m pip`，确保安装和运行使用同一个解释器。首次检查前不用填写 Telegram 凭据。
- `--check-runtime` 在临时目录离线检查内置模板、Web 资源、Rust 进程、IPC 通信和加密存储。输出应有 `"ok": true` 和 `"network": false`。检查结束后进程退出，既不会登录也不会生成工作配置。
- 项目通过 [requirements/engine.txt](https://github.com/tangyoha/telegram_media_downloader/blob/v3.0.1/requirements/engine.txt) 锁定引擎。v3.0.1 使用 [tmd-grammers 0.7.0](https://pypi.org/project/tmd-grammers/0.7.0/#files)。其他源码版本以对应版本的依赖文件为准。用户登录、消息读取和媒体传输由 Rust 引擎处理。Bot 使用独立的 Pyrogram 会话，Python 3.15 下 Bot 使用纯 Python 加密实现。

## 4. 按版本准备首次启动

在 v3.0.1 的全新目录中，跳过模板复制，直接执行第 5 步。首次正常启动会创建 `config.yaml` 和 `data.yaml`，启用 Web 并设置随机 8 位管理密码。默认只监听 `127.0.0.1`，优先使用 5000 端口。若首次启动时被占用，程序会选择可用端口并保存到 `web_port`。

已有配置时会保留原文件和管理密码。若发现旧进度或会话却缺少配置，程序会停止自动初始化。找回原配置后再运行。通过 Web 修改管理密码时，v3.0.1 至少需要 8 个字符，v3.0.0 至少需要 12 个字符。

<details>
<summary>仅适用于旧版 v3.0.0 的手动配置</summary>

在**全新安装**的项目根目录复制两个模板。以下命令会跳过已经存在的文件。若已有进度却找不到原配置，请先按[恢复指南](https://github.com/tangyoha/telegram_media_downloader/wiki/Recovery)处理。

```sh
cp -n examples/config.example.yaml config.yaml
cp -n examples/data.example.yaml data.yaml
```

编辑 `config.yaml`，使用下例启用本机管理页。把占位符替换为至少 12 位的独立随机密码。保留 `data.yaml` 的初始内容。

```yaml
chat: []
enable_web: true
web_login_secret: "REPLACE_WITH_A_RANDOM_PRIVATE_PASSWORD"
web_host: 127.0.0.1
web_port: 5000
```

v3.0.0 模板默认关闭 Web。启用后若省略 `web_host`，会监听所有 IPv4 网卡。只在本机使用时请保留上例的回环地址。

</details>

## 5. 启动并下载第一个文件

```sh
python media_downloader.py
```

保持终端打开。v3.0.1 会提示实际 Web 地址和配置文件位置。用浏览器打开该地址，在提示的 `config.yaml` 中查找 `web_login_secret`。设置了 `TMD_CONFIG_DIR` 时也按提示路径查找。终端不会打印密码。使用上例配置的 v3.0.0 请打开 [http://127.0.0.1:5000/](http://127.0.0.1:5000/)。

1. 输入管理密码解锁网页，选择「设置应用凭证」填写自己的 [Telegram API ID 和 API Hash](https://my.telegram.org/apps)。需要代理或从其他机器访问时，先读[网络教程](https://github.com/tangyoha/telegram_media_downloader/wiki/Network)。远程服务器上的 `127.0.0.1` 指向服务器自身，可使用 SSH 隧道连接。
2. 选择扫码或手机号登录，按 Telegram 提示完成验证。查看[第一次下载](https://github.com/tangyoha/telegram_media_downloader/wiki/First-Download)，提交一条有权访问的消息链接。默认文件保存在工作目录的 `downloads/`。
3. 需要停机时，在终端按 `Ctrl+C`，等待保存进度。退出虚拟环境可执行 `deactivate`。下次回到同一项目根目录，用下列命令启动。

```sh
. .venv/bin/activate
python media_downloader.py
```

只需要终端批量任务时，按[配置指南](https://github.com/tangyoha/telegram_media_downloader/wiki/Configuration)填写 API 信息和 `chat` 规则，关闭 Web。首次登录按终端提示操作。Web 与 Bot 均关闭时，程序在队列完成后退出。

## 常见问题

| 现象 | 检查方法 |
| --- | --- |
| 找不到匹配的 `tmd-grammers` 安装包 | 在已激活的环境运行 `python --version`、`python -m pip --version`，核对平台、架构和 Linux 的 glibc 版本。检查所用软件源是否包含锁定的 wheel |
| 已安装但引擎版本不匹配 | 运行 `python -m pip show tmd-grammers`，与本地 `requirements/engine.txt`（v3.0.0 使用 `requirements-rust.txt`）对照。回到同一份源码和虚拟环境重新安装依赖，避免混用不同构建的引擎 |
| 安装 Pyrogram 时连接失败 | 运行依赖含固定版本的 GitHub 源码归档。检查安装环境能否访问 GitHub 和 PyPI。下载器的 Telegram 代理仅在程序运行时使用 |
| 启动后提示配置缺失或无法写入 | 确认当前目录和 `TMD_CONFIG_DIR`，检查文件权限及旧进度。旧版 v3.0.0 需手动创建两个 YAML 文件。另见[恢复指南](https://github.com/tangyoha/telegram_media_downloader/wiki/Recovery) |
| 网页打不开 | 检查 Web 开关、实际端口和监听地址。macOS 上 5000 可能已被其他服务使用。已有配置需手动换端口并重启 |

<details>
<summary>可选：安装命令行入口，或在 Windows 上从源码运行</summary>

在已激活的虚拟环境和项目根目录中安装命令行入口。

```sh
python -m pip install .
telegram-media-downloader --check-runtime
```

在原工作目录运行 `telegram-media-downloader` 即可复用配置。Windows 上若选择从源码运行，在项目根目录打开 PowerShell，使用支持的 CPython。

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python media_downloader.py --check-runtime
```

按第 4 步准备配置，再用 `python media_downloader.py` 启动。Windows 免安装包的自动打开浏览器行为只适用于打包的程序。

</details>

<details>
<summary>开发者：验证尚未发布的引擎 wheel</summary>

使用独立的全新虚拟环境。在第 3 步用以下方式安装候选引擎。先从同一次已审核的[引擎 CI 构建](https://github.com/tangyoha/tmd-grammers/actions/workflows/ci.yml)下载 `tmd-wheels` 和 `tmd-native` 两个产物并解压。按当前源码锁定的版本、操作系统和架构选择 wheel，用 `tmd-native/SHA256SUMS` 核对文件名与 SHA-256。只将通过校验的目标 wheel 放入 `wheelhouse/`。

```sh
python -m pip install -r requirements/runtime.txt
python -m pip install --only-binary=:all: --no-index --find-links=wheelhouse -r requirements/engine.txt
python media_downloader.py --check-runtime
```

切换同版本的候选构建时，清理候选目录中不再使用的 wheel，并在第二条安装命令加上 `--no-cache-dir --force-reinstall`。本地构建 Docker 镜像要选择匹配容器架构的 Linux wheel，再在源码根目录运行 `docker compose build --build-arg TMD_WHEEL_SOURCE=candidate`。测试和前端构建方式见[贡献指南](https://github.com/tangyoha/telegram_media_downloader/blob/master/.github/CONTRIBUTING.md)。

</details>
