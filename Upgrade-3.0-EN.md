# Upgrade to 3.0

[中文](https://github.com/tangyoha/telegram_media_downloader/wiki/Upgrade-3.0) · [Windows](#windows) · [macOS](#macos) · [Linux](#linux) · [Docker](#docker) · [Verify the upgrade](#verify-the-upgrade) · [Roll back](#roll-back)

This guide covers the upgrade from 2.x to the [3.0.0 release](https://github.com/tangyoha/telegram_media_downloader/releases/tag/v3.0.0). You can also use the checklist to move an existing 3.x installation. **Stop the old downloader, make a backup, then work on a copy.** Extract the new version into a separate directory. Never let two instances write to the same data.

| Current setup | Do I need to sign in again? |
| --- | --- |
| You signed in to your personal account through Pyrogram in 2.x | Yes. Version 3.0 uses Rust and cannot import the old user session. Keep your bot session. |
| You're upgrading 3.x on the same machine, with the same OS user account, saved authorization and matching key | Usually no. Keep your authorization, `sessions/` and configuration. |
| You're switching operating systems or Windows user accounts | Sign in separately in the new environment. Never run two clients at once using copies of the same authorization. |

> **Use the migration steps for an existing installation.** The 3.0.0 release still requires you to prepare the configuration files. The later preview can initialize a fresh directory automatically. It cannot transfer your existing passwords, subscriptions or download paths into an empty directory.

## Make a backup you can restore

1. Record the current version, startup command, OS user, working directory and message ID of the last successful download. Pause tasks or let the current file finish. Then exit cleanly with Ctrl+C or stop the service. For Docker, run `docker compose stop` in the original project directory.
2. Copy the items below to a private location **outside the project and any public repository**. Check that you can read the copies. If you use custom storage paths, back up the actual destinations, including hidden files.
3. In the `sessions/` directory of your **migration copy**, move only the following old personal account files to the backup location. Skip any that are missing. Keep `media_downloader_bot.session` and all other bot files. Even one leftover sidecar file from the old user session will prevent 3.0 from starting.

```text
media_downloader.session
media_downloader.session-wal
media_downloader.session-shm
media_downloader.session-journal
```

| What to back up | Files and directories to keep |
| --- | --- |
| Configuration and progress | `config.yaml`, `data.yaml` and, if present, `bot.yaml` and `.env`. Keep `chat`, `last_read_message_id` and `ids_to_retry`. |
| Accounts and tasks | The entire `sessions/` directory, including bot sessions, listener rules, web tasks and the 3.x journal `user-v2.db`. Store the legacy files listed above separately. |
| Downloads and resume data | The actual `save_path` directory (default `downloads/`), `temp/`, hidden `.tdl-*` checkpoints and file digests. Preserve the directory structure. |
| Custom settings | Service definitions, Compose files, mount details, rclone configuration and external storage paths. Keep credentials out of issue reports. |
| Existing 3.x authorization | On Windows, keep `%USERPROFILE%\.telegram_media_downloader\default` and use `grammers.dpapi` under the same Windows account. On macOS and Linux the default directory is `~/.telegram_media_downloader/default`. Secure `grammers.vault` and its matching `profile.key` separately. For custom paths, check `TMD_PROFILE_DIR` and `TMD_KEY_FILE`. See [Docker](#docker) for container paths. |

**If the 3.x journal is already bound to an account but the matching authorization is missing**, the downloader blocks the usual first sign-in. Restore the original authorization and matching key first. If you're switching operating systems or Windows users, use the matching SDK to sign in explicitly to the **same Telegram account** before starting the downloader. For example, run `python -m tmd_grammers.login --config config.yaml` in an environment with the same dependencies installed. Never delete `sessions/user-v2.db` to force a new QR code.

## Migrate your configuration

Edit a copy of your original configuration one setting at a time. Keep your existing file and channel list intact when consulting the examples. In particular, replacing the list with `chat: []` removes your subscriptions. Review forwarding destinations and automated tasks before starting the app. They may run as soon as you sign in.

- **Sign-in credentials.** Keep valid `api_id` and `api_hash` values. For your first sign-in, use your own [Telegram application credentials](https://my.telegram.org/apps). If the file still contains sample values, remove both placeholder fields or replace them with your own values. Set a separate `web_login_secret` when enabling the web interface. A new web password set through the interface must have at least 12 characters in 3.0.0 or 8 in the later preview. Existing passwords continue to work.
- **Local web access.** With 3.0.0 on Windows, from source or in a host-networked container, set `enable_web: true`, `web_host: 127.0.0.1` and `web_port: 5000` for access from the same machine or through an SSH tunnel. The later Docker bridge setup uses a different bind address inside the container. See [Networking](https://github.com/tangyoha/telegram_media_downloader/wiki/Network-EN).
- **Legacy settings.** Change `telegram_schedule: legacy` to `priority` or `single`. Recognized legacy values for `download_engine` and `telegram_backend` can stay. Rust still handles personal accounts. If `proxy` and `py_proxy` conflict, keep only the correct proxy configuration.
- **Local copies.** Version 3.0 keeps local files by default after a successful reupload to Telegram. Set `after_upload_telegram_delete: true` only if you want to remove them. Cloud uploads have a separate cleanup setting. See [Recovery](https://github.com/tangyoha/telegram_media_downloader/wiki/Recovery-EN) for the differences between versions.
- **Background services.** For command-line batches or a bot without the web interface, you can keep `enable_web: false`. Complete the first sign-in in an interactive terminal and verify it before restarting the background service.

## Windows

1. Download the Windows x64 ZIP and `SHA256SUMS` from the [release page](https://github.com/tangyoha/telegram_media_downloader/releases/tag/v3.0.0). Follow the [Windows verification steps](https://github.com/tangyoha/telegram_media_downloader/wiki/Windows-EN), then extract the archive into a new writable directory. Keep the entire `tdl` directory, including `_internal`.
2. Place the migrated configuration files and `sessions/` next to the new `tdl.exe`. Point the app at your original downloads directory or copy the entire download tree. You can also switch to this bundle if you previously ran from source on Windows.
3. Using the original Windows account, open PowerShell in the new `tdl` directory. Run the check first, then start the app.

```powershell
.\tdl.exe --check-runtime
.\tdl.exe
```

4. With the official release, open your configured web address manually. In the later preview, double-clicking `tdl.exe` can open the local web interface automatically. Keep the PowerShell window open if you need to troubleshoot startup. [Verify the upgrade](#verify-the-upgrade) before changing shortcuts or scheduled tasks.

## macOS

**Using a standalone archive?** Follow the [package migration guide](https://github.com/tangyoha/telegram_media_downloader/wiki/Native-Packages-EN#migrate-an-existing-installation) before the first launch. The steps below are for the v3.0.0 source release.

Download the [3.0.0 source archive](https://github.com/tangyoha/telegram_media_downloader/archive/refs/tags/v3.0.0.zip) and extract it into a new directory. Install a compatible CPython version from 3.11 through 3.15 for the current user. Both Apple Silicon and Intel Macs are supported. Place the migration copy alongside `media_downloader.py`. Use the original OS account to run these commands in the new directory.

```sh
python3 --version
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python media_downloader.py --check-runtime
.venv/bin/python media_downloader.py
```

If port 5000 is busy, set `web_port` to an available port and use that port in the browser. If you use launchd, verify the upgrade before updating the startup path, interpreter and working directory. Keep the same user and `HOME`.

## Linux

**Using a standalone archive?** Follow the [package migration guide](https://github.com/tangyoha/telegram_media_downloader/wiki/Native-Packages-EN#migrate-an-existing-installation) before the first launch. The steps below are for the v3.0.0 source release.

Download the same [source archive](https://github.com/tangyoha/telegram_media_downloader/archive/refs/tags/v3.0.0.zip). Supported systems use x86_64 or arm64 with glibc 2.28 or later. Stop the old systemd service, scheduled job or terminal process first. Use the account that runs the service to enter the new directory and put your configuration copies, sessions and download tree in place. Use CPython 3.11 through 3.15 for the virtual environment.

```sh
python3 --version
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python media_downloader.py --check-runtime
.venv/bin/python media_downloader.py
```

If you use systemd, verify the upgrade before updating `User`, `WorkingDirectory`, `ExecStart` and any custom authorization paths. Sign in as the service user from the start. Signing in as root first will leave the normal user without that authorization. For remote administration, open an [SSH tunnel](https://github.com/tangyoha/telegram_media_downloader/wiki/Network-EN) from your own computer.

## Docker

**Check your actual mounts first.** The [2.2.6 example](https://github.com/tangyoha/telegram_media_downloader/blob/v2.2.6/docker-compose.yaml) bind-mounts `./sessions` at `/app/sessions`. The [3.0.0 example](https://github.com/tangyoha/telegram_media_downloader/blob/v3.0.0/docker-compose.yaml) uses a named volume. Replacing the Compose file outright can leave the container unable to see your existing bot session.

1. In the original directory, record the Compose project name, service name, old image tag and actual image ID. Keep the old image for rollback. After stopping the service, back up the host directories and volumes. If the only copy of `/app/bot.yaml` is inside the old container, copy it out of the stopped container before recreating it. Check the file, then place it at `/app/sessions/bot.yaml` for the new version.
2. Merge the [3.0.0 settings](https://github.com/tangyoha/telegram_media_downloader/blob/v3.0.0/docker-compose.yaml) into a copy of your original Compose file. Keep the project name, original directory and custom bind mounts. Add persistent mounts for `state:/state` and `keys:/keys`. Preserve the data source for `/app/sessions`. Declare the named volumes in the top-level `volumes` section. Never run `docker compose down -v`.
3. If you already use `./sessions`, the simplest option is to **keep the existing bind mount** and move aside only the legacy user session files listed above. To switch to a named volume, back up first, choose an empty destination volume and follow the optional copy procedure below. Only one mount can target `/app/sessions`.
4. Version 3.0.0 uses `network_mode: host`. Remove the old `ports` mappings. If you previously opened the web interface on port 8050, you can set `web_port` to 8050. Check that the proxy address works in the new network mode. For Docker Desktop version requirements for host networking, see the [Docker guide](https://github.com/tangyoha/telegram_media_downloader/wiki/Docker-English).
5. Run the following commands one at a time in the original project directory, using the original Compose project name. Pin the image to `tangyoha/telegram_media_downloader:3.0.0`.

```sh
docker compose config --quiet
docker compose pull telegram_media_downloader
docker compose run --rm --no-deps telegram_media_downloader python media_downloader.py --check-runtime
```

<details>
<summary>Copy the cleaned sessions directory to a new, empty volume (optional)</summary>

Use this procedure only if the new configuration mounts `sessions:/app/sessions`, the old directory is still `./sessions` and the old service has stopped. The command mounts the old directory read-only and stops if the destination contains any files. Check the working directory and volume name first. If the command fails, investigate the cause. Never empty the original volume.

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

If you use the web interface, you can now start the service. For terminal-only sign-in, complete the one-time interactive authorization in the [Docker guide](https://github.com/tangyoha/telegram_media_downloader/wiki/Docker-English) first.

```sh
docker compose up -d --no-build --pull never
docker compose ps -a
docker compose logs --tail=50 telegram_media_downloader
```

## Verify the upgrade

- Check that `--check-runtime` returns `"ok": true` and `"network": false`. This is an offline installation check. Your actual configuration and Telegram connection still need verification.
- Confirm that you're signed in to the same Telegram account. You should only have to authorize it once. Check channel read positions, retry lists, download paths and bot permissions. Review any older date filters individually.
- [Download one small attachment from a message you have permission to access](https://github.com/tangyoha/telegram_media_downloader/wiki/First-Download-EN). Check its size and where it was saved. If you use automatic forwarding, check the destination and past deliveries first to avoid sending duplicates.
- Shut down cleanly and restart. You may have to unlock the web interface again. Telegram should remember your sign-in. If it asks you to scan a QR code again, first check the OS user, configuration directory, all three Docker volumes if applicable, and the matching key.

## Roll back

Stop 3.0 and keep its configuration, journal and any new files. Restore a **copy of the pre-upgrade backup** with the matching old application, virtual environment or image. Restore the original directories, legacy personal account session, mounts and service definitions. Keep 2.x away from the new 3.0 database. Check which downloads and outgoing deliveries completed after migration. Reconcile any differences in channel read positions before resuming automated tasks. If the old Telegram authorization has expired, sign in again using a method supported by the old version.

[Troubleshoot recovery](https://github.com/tangyoha/telegram_media_downloader/wiki/Recovery-EN) · [Configuration reference](https://github.com/tangyoha/telegram_media_downloader/wiki/Configuration-EN) · [Back to the index](https://github.com/tangyoha/telegram_media_downloader/wiki/Home)
