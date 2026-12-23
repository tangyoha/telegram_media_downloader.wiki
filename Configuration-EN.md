# Configure the downloader

[中文](https://github.com/tangyoha/telegram_media_downloader/wiki/Configuration) · [Home](https://github.com/tangyoha/telegram_media_downloader/wiki/Home) · [Download tasks](https://github.com/tangyoha/telegram_media_downloader/wiki/Download-Guide-EN) · [Networking](https://github.com/tangyoha/telegram_media_downloader/wiki/Network-EN) · [Recovery](https://github.com/tangyoha/telegram_media_downloader/wiki/Recovery-EN)

For browser downloads, start with step 1. To read a channel automatically on startup, add a rule from step 2. The remaining sections cover optional settings. This guide uses **v3.0.0** as its baseline and calls out changes in later source builds.

## 1. Enable browser sign-in

Check which version you installed. **A fresh installation of the later preview starts without copying templates.** Existing settings, passwords and read positions are preserved. For an upgrade, see [Upgrade to 3.0](https://github.com/tangyoha/telegram_media_downloader/wiki/Upgrade-3.0-EN).

| Version | First launch and management password |
| --- | --- |
| Later preview, fresh installation | On all platforms the first normal launch creates `config.yaml`, `data.yaml` and a random eight-character management password. It enables Web with an empty `chat` list. Password changes through the web app require at least eight characters |
| Published v3.0.0 | For a fresh installation, save the [minimal template](https://github.com/tangyoha/telegram_media_downloader/blob/v3.0.0/examples/config.example.yaml) as `config.yaml` and the [retry template](https://github.com/tangyoha/telegram_media_downloader/blob/v3.0.0/examples/data.example.yaml) as `data.yaml`. The Windows bundle includes both templates. Enable Web manually and set a unique password. Changing it through the web app requires at least 12 characters |

Find the preview's initial password in `web_login_secret` in `config.yaml`. Check the working directory for regular installations or `./settings/config.yaml` on the host for Docker quick setup. Fresh native and source installations bind only to `127.0.0.1`. They try port 5000 first and choose a free port if it is busy. Use the actual startup URL. The [Windows bundle](https://github.com/tangyoha/telegram_media_downloader/wiki/Windows-EN) tries to open your browser on normal startup and stores the configuration next to `tdl.exe` by default. Keep the file and screenshots containing passwords private.

### Edit existing settings

Copy only the settings you need from the [full reference](https://github.com/tangyoha/telegram_media_downloader/blob/v3.0.0/examples/config.full.example.yaml). Keep the generated password and port.

- `config.yaml` stores settings and each channel's read position. `data.yaml` stores retries. Both files must be writable. Setting `TMD_CONFIG_DIR` changes the directory used for these two files.
- Stop the downloader before editing by hand. Use spaces for indentation, declare each key once per section and write booleans as unquoted `true` or `false`. Merge the examples below into your existing configuration by replacing matching keys.
- Web Settings saves only explicit changes. Defaults are not written back automatically. Leave a secret field blank to retain its value. Reload before editing if the configuration changed elsewhere. Restart the downloader when prompted.

### Enable the web app manually on v3.0.0

This example restricts access to the local machine for native installations or **v3.0.0 host networking**. Replace the placeholder with a unique random management password of at least 12 characters. Keep it separate from your Telegram two-step verification password.

```yaml
chat: []
enable_web: true
web_login_secret: "REPLACE_WITH_A_RANDOM_PRIVATE_PASSWORD"
web_host: 127.0.0.1
web_port: 5000
```

The v3.0.0 template leaves Web off by default. When enabled, omitting `web_host` binds to `0.0.0.0`. For the example above, open [http://127.0.0.1:5000/](http://127.0.0.1:5000/) locally, enter your [API ID and API Hash](https://my.telegram.org/apps) in Settings and sign in by QR code or phone. Locking the page ends only the current browser session.

**Docker bridge mode in the later preview** generates `web_host: 0.0.0.0`. If reusing the example above, change the bind address to match. Keep the container's `web_port: 5000` and select the local port with `TMD_WEB_PORT` in the project's `.env`. Compose publishes only to host loopback. The 3.0.0 image does not include this mode. See [Docker](https://github.com/tangyoha/telegram_media_downloader/wiki/Docker-English) and [network settings](https://github.com/tangyoha/telegram_media_downloader/wiki/Network-EN).

| Goal | Settings |
| --- | --- |
| Download only through the browser | Keep `chat: []` and create tasks after signing in. No Bot is required |
| Run terminal batches only | Leave Web off and supply `api_id`, `api_hash` and channel rules. Follow the first sign-in prompts. With Bot also off, the process exits when the queue is finished |
| Pin the account | Set `telegram_user_id` to a positive numeric user ID. The application checks it against the existing account binding |
| Accept links through a Bot | Set `bot_token`, `api_id` and `api_hash`. The signed-in user has access by default. Grant additional users access with the `allowed_user_ids` list |
| Reach Telegram through a proxy | Omit `proxy` or set it to `null` for direct access after checking the legacy `py_proxy` field. Configure `scheme`, `hostname` and `port` for `socks5`, `socks4` or `http` (CONNECT). Add `username` and `password` as needed. SOCKS4 accepts a user ID only |

Sign-in, downloads, reconnections and the [Bot](https://github.com/tangyoha/telegram_media_downloader/wiki/Bot-Guide-EN) share the Telegram proxy. Remote browser access uses separate settings. See [Networking](https://github.com/tangyoha/telegram_media_downloader/wiki/Network-EN) for SSH tunnels, trusted LANs and the HTTPS reverse proxy settings `web_public_origin` and `web_trusted_proxies`.

## 2. Test a batch rule with one message

Replace `chat: []` with the following list. The example reads only [message 354 from MiniOS News](https://t.me/minios_news/354) and downloads documents only. You can substitute a channel and message you have permission to access.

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

| Field in each `chat` entry | How to use it |
| --- | --- |
| `chat_id` | A public username, signed numeric ID or `me` for Saved Messages. List each source once |
| `last_read_message_id` | Inclusive starting ID for this run. The downloader writes the next read position after processing. Avoid resetting it on every run |
| `end_message_id` | Inclusive last ID. Use `0` to read through the latest message |
| `limit` | Maximum history rows to read per run. Use `0` for no count limit. Filters may leave fewer files to download |
| `download_filter` | A [filter expression](https://github.com/tangyoha/telegram_media_downloader/wiki/Download-Guide-EN#write-a-filter) for this channel, such as `"id > 0"` |
| `upload_telegram_chat_id` | Optional Telegram destination. Media is downloaded and reuploaded. Plain text is copied. Check the destination and posting permissions first |

Check the output and saved progress before widening the range. See [Download tasks](https://github.com/tangyoha/telegram_media_downloader/wiki/Download-Guide-EN) for single links, Bot commands and listeners. Read positions and retries are tracked separately, as explained in [Recovery](https://github.com/tangyoha/telegram_media_downloader/wiki/Recovery-EN).

## 3. Select media and formats

Omitting `media_types` enables `audio`, `photo`, `video`, `document`, `voice` and `video_note`. The following rule keeps just three media types and limits their formats.

```yaml
media_types: [audio, video, document]
file_formats:
  audio: [mp3, m4a]
  video: [mp4, mkv]
  document: [pdf, zip]
```

- `file_formats` applies only to `audio`, `video` and `document`. Omitting the formats for an enabled type permits all formats. Provide a nonempty list when specifying formats, or use `[all]` to allow everything. In the web app separate formats with commas or spaces and use `all` on its own.
- Extensions match the original Telegram filename, ignoring case and leading dots. MIME subtypes are also accepted. When a filename has no extension, some common aliases apply, such as `mp3` for `audio/mpeg`. Changing the generated output name does not change format matching.
- The old `animation` setting is outside the six supported types. A GIF sent as a regular file can match `document`. The compatibility field `drop_no_audio_video` does not skip silent videos during downloads or forwarding.
- `enable_download_txt: true` saves plain text messages as UTF-8 files named `messageID.txt`. Media captions do not generate separate text files.

## 4. Choose where files go

```yaml
save_path: ./downloads
file_path_prefix: [chat_title, media_datetime, media_type]
file_name_prefix: [message_id, file_name]
file_name_prefix_split: " - "
date_format: "%Y_%m"
enable_download_txt: false
```

For example, message 42 from the channel `Example` in May 2026 contains `notes.pdf`. These settings save it as `downloads/Example/2026_05/document/42 - notes.pdf`.

| Field | Options and defaults |
| --- | --- |
| `save_path` | Defaults to `downloads` under the working directory. Docker uses `/app/downloads` inside the container. Its mount determines the host location |
| `file_path_prefix` | Creates subdirectories in list order. Defaults to `[chat_title, media_datetime]`. Add `media_type` or use `[]` to save directly under the root |
| `file_name_prefix` | Combine `message_id`, `file_name` and `caption` in order. Defaults to the first two. Missing parts are skipped, with the message ID as a fallback. Voice notes, video notes and text have separate naming rules |
| `file_name_prefix_split` | Defaults to `" - "` between name components |
| `date_format` | Defaults to `"%Y_%m"`. For daily directories, try `"%Y-%m-%d"`. See [Python date formats](https://docs.python.org/3/library/datetime.html#strftime-and-strptime-format-codes) |
| `hide_file_name` | Defaults to `false`. Enable it to hide filenames in progress displays. Saved files still follow the naming rules above |

Keep the channel directory and message ID to reduce collisions across channels. If you have unfinished downloads, review [Recovery](https://github.com/tangyoha/telegram_media_downloader/wiki/Recovery-EN) before changing paths, media or naming rules.

## 5. Understand the queue and connection limits

**One file downloads at a time. Ready tasks take turns by file.** Suppose A downloads locally and B downloads then reuploads. With both ready, you might see `A1 → B1 → A2 → B2`. If B1 is still uploading and B2 is not ready, A can download its next file.

New tasks leave the current file's retry cycle intact. Once a pause takes effect, other tasks get a turn. Resuming puts the task back in the queue. Direct copies and native forwards use no download slot. Album reuploads take turns downloading individual files, then send the assembled album together.

Omit the following legacy limits for automatic scheduling. To reduce the number of queued files and connections, try these settings.

```yaml
telegram_schedule: priority
max_download_task: 2
max_concurrent_transmissions: 4
```

| Field | Effective limit |
| --- | --- |
| `telegram_schedule` | The default `priority` queues up to four files ahead per task. `single` queues at most one ahead |
| `max_download_task` | Files queued ahead per task, excluding the active file. Supply a positive integer. The schedule caps larger values |
| `max_concurrent_transmissions` | Rust engine connections, with a default and maximum of eight. Supply a positive integer. Increasing it does not increase simultaneous file downloads |
| `start_timeout` | Seconds to wait for engine startup. Defaults to 60 and takes a positive integer |

## 6. Configure forwarding, cloud storage and language

- `telegram_forward_mode` defaults to `copy`. Select `forward` for native forwarding. To download and reupload, set `upload_telegram_chat_id` in the corresponding `chat` entry. `forward_limit` defaults to 33 send calls per minute and takes a positive integer.
- Telegram reuploads keep local files by default. Set `after_upload_telegram_delete: true` only if you want cleanup after the send is confirmed and the file identity is verified.
- Cloud storage uses the separate `upload_drive` section. Follow the [rclone guide](https://github.com/tangyoha/telegram_media_downloader/wiki/Rclone) to configure a remote and check `rclone_path`. The alternative `aligo` adapter needs a separate installation. Enable this example only after preparing the remote.

```yaml
upload_drive:
  enable_upload_file: true
  upload_adapter: rclone
  remote_dir: "drive:telegram"
  before_upload_file_zip: false
  after_upload_file_delete: false
```

`before_upload_file_zip` compresses files in a private temporary directory. `after_upload_file_delete` defaults to off. When enabled, cleanup requires a successful cloud upload and an unchanged local file. If rclone cannot verify a file with the same name, the local copy is retained. Enabling cloud uploads disables automatic replay of individual web downloads after restart.

`language` selects downloader and Bot messages from `EN`, `ZH`, `RU` and `UA`, defaulting to `EN`. `log_level` controls file logging and defaults to `INFO`. **Later source builds** add a separate web language selector. Follow the browser or choose Simplified Chinese, English, Russian or Ukrainian. Each browser stores its own preference.
