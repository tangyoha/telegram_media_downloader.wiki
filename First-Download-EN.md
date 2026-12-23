# First download

[中文](https://github.com/tangyoha/telegram_media_downloader/wiki/First-Download) · [Installation and upgrades](https://github.com/tangyoha/telegram_media_downloader/wiki/Home) · [Networking](https://github.com/tangyoha/telegram_media_downloader/wiki/Network-EN)

For one message, leave `chat: []` in place. You can skip bots and channel subscriptions. Have a working Telegram account and your [API ID and API Hash](https://my.telegram.org/apps) ready. This guide covers [v3.0.1](https://github.com/tangyoha/telegram_media_downloader/releases/tag/v3.0.1). If you need to install it, start with [installation](https://github.com/tangyoha/telegram_media_downloader/wiki/Home).

## 1. Open the local web app

| Setup | Where to find the address and password |
| --- | --- |
| [Windows x64](https://github.com/tangyoha/telegram_media_downloader/wiki/Windows-EN) | Extract the ZIP and double-click `tdl.exe`. The browser opens automatically. Look in `config.yaml` next to the executable |
| [Linux or macOS archive](https://github.com/tangyoha/telegram_media_downloader/wiki/Native-Packages-EN) | In the extracted `tdl` folder, run `./tdl`. Open the printed URL and use `web_login_secret` in the adjacent `config.yaml` |
| [Source](https://github.com/tangyoha/telegram_media_downloader/wiki/Source-EN) | Read the URL and configuration path in the terminal. Setup tries port 5000 first |
| Docker quick setup | Run `docker compose logs --tail=60` in your quick setup directory and open the URL shown. Read `settings/config.yaml`. See [Docker](https://github.com/tangyoha/telegram_media_downloader/wiki/Docker-English) for file permissions |
| v3.0.0 or an existing setup | Use the configured address and password. If the web app is off, [enable it first](https://github.com/tangyoha/telegram_media_downloader/wiki/Configuration-EN) |

Find `web_login_secret`. Enter just its value without quotation marks. Version 3.0.1 generates a random eight-character password on a fresh install. This unlocks the web app. Telegram may ask for a separate verification code and two-step password.

![Unlocking the local web app](images/unlock-en.png)

> **The v3.0.0 release uses Chinese controls.** Look for 解锁 (Unlock), 设置应用凭证 (Set up API credentials) and 账号与通用 (Account & general). For a download, select 新建任务 → 下载 → 创建任务 (New task → Download → Create task).

## 2. Connect Telegram

Select **Set up API credentials**. Enter your own API ID and API Hash under **Account & general**. Save, then choose a sign-in method. If credentials are already present, a QR code may appear immediately.

![Setting up Telegram API credentials](images/setup-en.png)

- **QR code**. On your phone, go to Telegram → Settings → Devices → Link Desktop Device. Scan the code and confirm on your phone. If the code expires, wait for it to refresh.
- **Phone**. Include the country code. Enter the verification code from the channel Telegram specifies, followed by your Telegram two-step password if enabled.
- **Timeout**. Check the proxy settings at the top right. The host proxy address depends on how Docker is networked. [See examples](https://github.com/tangyoha/telegram_media_downloader/wiki/Network-EN).

Only enter credentials on a device you control. Keep keys, codes, QR images, configuration and session files out of support tickets.

## 3. Download one message

1. Select **New task → Download**.
2. Paste a message link you can access, such as `https://t.me/minios_news/354`. Select **Create task**.
3. Select the task to see progress and details. When its status is **Completed**, open the matching subfolder of `downloads/`. The default Docker mount maps `/app/downloads` to the project's `downloads/` directory on the host.

In v3.0.1, the language menu changes the current browser only. Choose **Use browser language** to restore automatic detection. [Downloader and bot messages](https://github.com/tangyoha/telegram_media_downloader/wiki/Configuration-EN) have their own language setting.

## 4. Come back later

Locking the web console ends the current browser session. With the original configuration, working directory and authorization in place, a restart usually only requires unlocking the web app. If you see another Telegram sign-in prompt, check [session recovery](https://github.com/tangyoha/telegram_media_downloader/wiki/Recovery-EN).

[Batch downloads and filters](https://github.com/tangyoha/telegram_media_downloader/wiki/Download-Guide-EN) · [Bot commands](https://github.com/tangyoha/telegram_media_downloader/wiki/Bot-Guide-EN) · [Storage settings](https://github.com/tangyoha/telegram_media_downloader/wiki/Configuration-EN)
