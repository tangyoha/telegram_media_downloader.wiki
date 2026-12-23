# Resume downloads and diagnose failures

[中文](https://github.com/tangyoha/telegram_media_downloader/wiki/Recovery) · [Home](https://github.com/tangyoha/telegram_media_downloader/wiki/Home) · [Upgrade to 3.0](https://github.com/tangyoha/telegram_media_downloader/wiki/Upgrade-3.0-EN) · [Configuration](https://github.com/tangyoha/telegram_media_downloader/wiki/Configuration-EN) · [Download tasks](https://github.com/tangyoha/telegram_media_downloader/wiki/Download-Guide-EN)

For full platform-specific steps, see [Upgrade to 3.0](https://github.com/tangyoha/telegram_media_downloader/wiki/Upgrade-3.0-EN). This page covers common issues after upgrades, power loss and restarts. Docker bridge instructions apply to 3.0.1. Keep the original network mode and mounts for existing 3.0.0 host deployments.

## Protect what you can recover

Record the task type, error code, original output location and version. Stop the downloader before changing files or restoring backups. **Run one instance per configuration and profile.** Keep the session and retry list intact and check the destination before sending again.

| Keep | Why |
| --- | --- |
| `config.yaml` and `data.yaml` | Channel rules, next read positions and pending message IDs. Check the configured directory if using `TMD_CONFIG_DIR` |
| User authorization and matching key | Continue with the original Windows account. On Unix keep both the profile directory and its key. Docker uses `/state` and `/keys` |
| The entire `sessions/` directory | Bot session, delivery journal, listeners and recoverable web tasks. Docker uses `/app/sessions`. Keep `user-v2.db` and database sidecars |
| Original downloads directory | Completed files, partial downloads and hidden `.tdl-*` files. Docker defaults to `/app/downloads` |
| Compose project and custom mounts | Keep the project name, directory, Compose files and environment settings. Avoid `docker compose down -v`, which deletes project volumes |

Prefer a consistent backup taken while the application was stopped. Restoring an older cursor may cause messages to be read again. If forwarding or reuploading was involved, check what the destination received before restoring an older journal.

## Find the management password or the correct URL

- **Fresh 3.0.1 installation.** On all platforms the first normal launch creates both YAML files and a random eight-character web password. Find `web_login_secret` in the working directory's `config.yaml`, or in `./settings/config.yaml` on the host for Docker quick setup. Web password changes require at least eight characters. Existing passwords remain unchanged.
- **Legacy 3.0.0.** Start with the templates and set a management password manually. Web password changes require at least 12 characters. Keep this password separate from Telegram two-step verification.
- **Browser did not open.** The Windows 3.0.1 bundle tries to open the browser automatically. For manual access, fresh native and source installations use `127.0.0.1` and try port 5000 first. If that port was busy on first launch, check the startup message and `web_port`. For Docker bridge, use the published host port.
- **Existing data but no configuration.** Version 3.0.1 stops automatic setup if it finds previous progress, a Bot configuration or a nonempty session directory. Check the working directory, configuration directory and mounts, then restore the original file from backup. An empty or damaged `config.yaml` will also be left intact. Keep existing data when recovering a password.

## Find a task after restart

| Original task | What to expect |
| --- | --- |
| A single local web download interrupted while running or queued | Start with the same account, session directory and downloads directory. The application reads the message again and Rust verifies existing parts before continuing. Resubmit the link once for older tasks that were never recorded |
| An unfinished single web download paused individually or during a global pause | It returns as individually paused. Select Resume for each item. Stopped and completed tasks stay stopped |
| Cloud uploads enabled | Web downloads are not replayed automatically. Check both the local file and remote destination before retrying |
| A `config.yaml` batch | The downloader uses per-channel read positions and retries from `data.yaml`, as explained below |
| A Bot download, web range task, one-off forward or reupload | These do not follow the single local web download recovery rules. Check existing results and delivery records before resubmitting |
| A persistent listener | Rules and read positions are saved separately. Check the account, permissions, source and destination, filters and possible forwarding cycles |

**Resume, Retry or Remove?** Use Resume for a paused task. If a download failed, address the cause before selecting Retry where available. Remove the record only if you no longer need that task. Removing it leaves downloaded files on disk.

### Automatic recovery was blocked

- `recovery_changed` means the recovery conditions changed. Check the source chat, title, message content, attachment name and size. Then review `save_path`, the actual mount, folder and filename rules, `date_format`, `enable_download_txt`, `media_types`, `file_formats` and the cloud upload switch. Confirm the intended output path before retrying.
- `recovery_limit` means the task list was full at startup. Wait for other tasks to finish, then retry.
- `recovery_storage` means saving recovery state failed. Check available disk space, write permission on the session directory and volume mounts. Keep the original database.

## The cursor moved but a file is missing

`last_read_message_id` is the inclusive start of the next scan. The application saves retries to `data.yaml` before updating read positions in `config.yaml`. **A cursor or a progress bar alone cannot confirm that every file was saved.**

Suppose a channel scan processed messages 100, 101 and 102, but 101 failed to download. The next read position may be 103 while 101 remains in that channel's retry list. These excerpts show how the two files correspond. Keep your existing progress when reviewing them.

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

1. Compare `chat_id` in both files. Check that the source stayed the same and a fresh template did not replace progress. Earlier retry IDs are read separately. The normal scan handles IDs at or beyond the starting position. Avoid resetting the whole channel to zero for one failed message.
2. For a skipped item, check access, whether the message still exists, `media_types`, `file_formats` and that channel's `download_filter`. The `limit` counts history rows, so fewer files may match.
3. For legacy top-level `chat_id`, verify the range, filters, destination and retries before moving them to the matching `chat` entry. A top-level `chat_id` cannot coexist with a nonempty `chat` list. For multiple channels, assign nonempty top-level `ids_to_retry` to the correct channel in `data.yaml`. If the source is uncertain, find the original backup first.

## The destination may already have received a message

| Symptom | What to do |
| --- | --- |
| `operation_payload_mismatch` | The application withheld a repeat send. Check the source, destination, topic, send mode and text for changes. Keep the journal and the local reupload copy |
| A channel rename prevents receipt reuse | Only confirmed deliveries with verifiably identical content can reuse a receipt. If a legacy journal encounters a path conflict, verify and restore the original path before checking the same content and send mode again |
| Unknown send result or interruption | Check the destination for the message, album members and timestamps. If still uncertain, keep the unresolved record and avoid retrying blindly. Do not clear `user-v2.db` to bypass duplicate protection |
| Text or caption too long | Check the actual sender's limits, original text, formatting entities and appended text. A copy or reupload exceeding those limits returns an error |
| A listener pauses after access was revoked and restored | Check for forwarding cycles. Affected rules pause while retaining their read position. For a Bot, remove conflicting rules with `/stop`, then restart or register again. Check older date-based filters against the original text because earlier versions may have rewritten them |

**A file remains after upload.** Starting with 3.0.0, the downloader keeps Telegram reupload copies by default. Older versions could clean up when `after_upload_telegram_delete` was omitted. Set the YAML boolean explicitly to `true` to request cleanup. Even after confirmation, older files without identity evidence are retained. Cloud cleanup uses a separate setting, `upload_drive.after_upload_file_delete`. Rclone also keeps a local copy when it cannot verify a remote file of the same name. See [rclone](https://github.com/tangyoha/telegram_media_downloader/wiki/Rclone).

**The Bot receives an attachment with the same name.** For a file with the same name and size, the application downloads to a private temporary directory and compares the contents in chunks. It skips identical files and reports conflicts while preserving the original.

## Docker persistence and write failures

### Sign-in requested after recreating a container

Check the original Compose project name and all three mounted volumes. The default paths are `/state/profile`, `/keys/profile.key` and `/app/sessions`. Locate the original profile and its matching key. A different directory, project name or volume set may leave the application looking at an empty directory.

### Interrupted YAML writes

Interrupted writes to single-file mounts can leave private `.yaml-*.pending` recovery records in `/state`. The container entrypoint attempts recovery first. For `yaml_recovery_required` or conflicts with manual edits, stop the service, back up both the files and recovery records, and compare the mounts, permissions and changes. Keep the records private and intact.

If you still use two single-file mounts and need atomic replacement, stop the service and move both YAML files into the host's `settings/` directory. Replace the two single-file mounts with `./settings:/app/settings`, retaining the other mounts. Set `TMD_CONFIG_DIR=/app/settings` on the service and pass `--config /app/settings/config.yaml` for terminal sign-in. Quick setups in 3.0.1 already using this directory mount need no further migration.

### A completed download cannot be saved under its final name

Check free space and directory write permissions first. Linux tries an exclusive rename. On unsupported mounts, downloads and checksum files can use hard links within the same directory. If power loss leaves multiple links, stop and verify file identity and checksums before overwriting or resuming writes.

If neither operation works, back up and plan to migrate existing files and checkpoints before using the optional named-volume override. It mounts a separate volume at `/app/downloads`. Existing files do not migrate automatically. For a standalone installation, save the [3.0.1 override](https://raw.githubusercontent.com/tangyoha/telegram_media_downloader/v3.0.1/docker/media.yaml) ([3.0.0 version](https://raw.githubusercontent.com/tangyoha/telegram_media_downloader/v3.0.0/docker-compose.media.yaml)) as `docker-compose.media.yaml` alongside `docker-compose.yaml`. This example only checks the configuration.

```sh
docker compose -f docker-compose.yaml -f docker-compose.media.yaml config --quiet
```

With the full 3.0.1 source, run from the project root and append `-f docker/media.yaml` to the file options for your existing deployment. To check a quick installation, use `docker compose --project-directory . -f docker/quick.yaml -f docker/media.yaml config --quiet`. Keep the same options when managing the service. See the [Docker guide](https://github.com/tangyoha/telegram_media_downloader/wiki/Docker-English).

## Startup or access problems after upgrading

- **Legacy user session detected.** Stop and back up the installation. Move aside the old `media_downloader.session` and its `-wal`, `-shm` and `-journal` sidecars. Retain the Bot session and original journal, then sign in to the user account again. Pin the account with `telegram_user_id` if needed. For `account_mismatch`, check the account, existing binding and configuration.
- **Incompatible configuration.** Recognized legacy `download_engine` and `telegram_backend` values can remain. Rust still performs user operations. Change `telegram_schedule: legacy` to `priority` or `single`. See [Configuration](https://github.com/tangyoha/telegram_media_downloader/wiki/Configuration-EN).
- **HTTP 403 on the management page.** Version 3.0.0 uses host networking. The 3.0.1 image supports bridge networking. Check the local URL, published port and container bind settings. See [Networking](https://github.com/tangyoha/telegram_media_downloader/wiki/Network-EN).
- **Isolating the failure.** `--check-runtime` checks the templates, web assets, Rust worker, IPC and encrypted storage offline in a temporary directory. `/api/health` checks web availability only. Once both pass, check your actual configuration, Telegram sign-in and one small download.

When reporting a problem, include the version, platform, deployment method, error code and a redacted description. Keep real configuration files, verification codes, QR codes, sessions, keys, recovery records and private links out of the report.
