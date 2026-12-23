# Use the portable Windows x64 bundle

[中文](https://github.com/tangyoha/telegram_media_downloader/wiki/Windows) · [Home](https://github.com/tangyoha/telegram_media_downloader/wiki/Home) · [Install from source](https://github.com/tangyoha/telegram_media_downloader/wiki/Source-EN) · [Upgrade to 3.0](https://github.com/tangyoha/telegram_media_downloader/wiki/Upgrade-3.0-EN)

The bundle includes the Python runtime, Rust download engine and web assets. On 64-bit x86 Windows you can use it without installing Python or Rust separately.

**Already have settings, progress or a saved sign-in?** Stop the downloader and follow the [upgrade guide](https://github.com/tangyoha/telegram_media_downloader/wiki/Upgrade-3.0-EN) to back up your installation. Use the original Windows account. The steps below cover a fresh v3.0.1 installation. For v3.0.0, see the manual setup instructions at the end of this page.

## 1. Download and verify the ZIP

Download the [Windows x64 ZIP](https://github.com/tangyoha/telegram_media_downloader/releases/download/v3.0.1/telegram-media-downloader-3.0.1-windows-x64.zip) and [SHA256SUMS](https://github.com/tangyoha/telegram_media_downloader/releases/download/v3.0.1/SHA256SUMS) from the [v3.0.1 release](https://github.com/tangyoha/telegram_media_downloader/releases/tag/v3.0.1). Save both in one folder. Keep the original filenames and watch for suffixes such as `(1)` or `.txt` added by the browser.

Open PowerShell in that folder. These commands calculate the ZIP's SHA-256 and compare both the digest and filename with the checksum file.

```powershell
$zip = 'telegram-media-downloader-3.0.1-windows-x64.zip'
$hash = (Get-FileHash -LiteralPath $zip -Algorithm SHA256 -ErrorAction Stop).Hash
$entry = @(Get-Content -LiteralPath .\SHA256SUMS -ErrorAction Stop | Where-Object { $_.EndsWith("  $zip") })
if ($entry.Count -eq 1 -and $entry[0] -eq "$hash  $zip") { 'SHA-256 OK' } else { throw 'SHA-256 mismatch' }
```

Wait for `SHA-256 OK` before extracting. If verification fails, check the folder, original filenames and version. If the mismatch persists, leave the archive unopened and download both files again from the v3.0.1 release page.

## 2. Extract the full bundle and check the runtime

In File Explorer select **Extract All** and choose a new folder your account can write to. Open the extracted `tdl` folder. Keep `tdl.exe`, `_internal` and the template files together. Avoid running from inside the ZIP or moving just the executable.

For an optional offline check, open PowerShell in the folder containing `tdl.exe` and run the following command.

```powershell
.\tdl.exe --check-runtime
```

Look for `"ok": true` and `"network": false`. The check verifies templates, web assets, the Rust worker, IPC and encrypted storage in a temporary directory. It neither signs in to Telegram nor creates your working configuration.

## 3. Launch v3.0.1

1. After extracting the entire bundle, double-click `tdl.exe` in the `tdl` folder. The application creates `config.yaml` and `data.yaml` in the same folder, starts the local web service and tries to open the browser automatically.
2. Open `config.yaml` next to `tdl.exe` in a text editor and find `web_login_secret`. Enter the random eight-character password inside the quotes on the management page. The terminal shows the URL and configuration path while keeping the password private.
3. If the browser stays closed, open the URL shown in the terminal manually. A new installation tries `127.0.0.1:5000` first. If the port is busy on first launch, it selects a free port and saves it in `web_port`.

If `config.yaml` already exists, your settings and password are retained. Changing the management password through the web app requires at least eight characters in v3.0.1. If the app finds existing progress or sessions but no configuration, restore the original file and keep the sessions intact.

## 4. Sign in and verify the first download

Select **Set up API credentials** and enter your [Telegram API ID and API Hash](https://my.telegram.org/apps) under **Account & general**. If you use a proxy, check [Networking](https://github.com/tangyoha/telegram_media_downloader/wiki/Network-EN) first. For QR sign-in choose **Settings → Devices → Link Desktop Device** in Telegram on your phone. You can also follow the phone sign-in prompts. Browser downloads work without creating a Bot.

Follow [First download](https://github.com/tangyoha/telegram_media_downloader/wiki/First-Download-EN) to submit a small file link you have permission to access. Downloads default to `downloads` under the working directory. Locking the page or closing the browser leaves the downloader running. To stop, press `Ctrl+C` in its terminal and wait for progress to be saved before closing the window.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| The window closes immediately | Open PowerShell in `tdl`, run `.\tdl.exe` and read the message. Check YAML, write permissions and the contents of `_internal`. With Web and Bot off, batch mode exits normally after finishing its work |
| The web page opens but Telegram cannot connect | The runtime check and web page verify local components only. Check API details, proxy and network access separately |
| The account does not match or the configuration is missing after an update | Check the original Windows account, settings and session directory. Follow [Recovery](https://github.com/tangyoha/telegram_media_downloader/wiki/Recovery-EN) |
| You want to download by channel, date or file type | See [Configuration](https://github.com/tangyoha/telegram_media_downloader/wiki/Configuration-EN) and [Download tasks](https://github.com/tangyoha/telegram_media_downloader/wiki/Download-Guide-EN) |

Include the version, error code and redacted messages in support requests. Keep full configuration files, QR codes, verification codes and session files private.

<details>
<summary>Manual setup for v3.0.0 only</summary>

Download the [Windows x64 ZIP](https://github.com/tangyoha/telegram_media_downloader/releases/download/v3.0.0/telegram-media-downloader-3.0.0-windows-x64.zip) and [SHA256SUMS](https://github.com/tangyoha/telegram_media_downloader/releases/download/v3.0.0/SHA256SUMS) from the [v3.0.0 release](https://github.com/tangyoha/telegram_media_downloader/releases/tag/v3.0.0). Save both in one folder. Keep the original filenames and watch for suffixes such as `(1)` or `.txt` added by the browser.

In step 1, set `$zip` to `telegram-media-downloader-3.0.0-windows-x64.zip`. Verify and extract the archive as in steps 1 and 2, then replace step 3 with the instructions below.

1. In the `tdl` folder, copy `config.example.yaml` and `data.example.yaml`. Name the copies `config.yaml` and `data.yaml`. Show file extensions in Explorer to check for an extra `.txt` suffix. Keep the initial contents of `data.yaml`.
2. Open `config.yaml` in a text editor. For a fresh installation you can replace the template with the example below. Replace the placeholder with a unique random management password of at least 12 characters. Keep it separate from your Telegram two-step verification password. This example allows local connections only and schedules no automatic history downloads.

```yaml
chat: []
enable_web: true
web_login_secret: "REPLACE_WITH_A_RANDOM_PRIVATE_PASSWORD"
web_host: 127.0.0.1
web_port: 5000
```

3. Save the file and start v3.0.0 from PowerShell in the same folder.

```powershell
.\tdl.exe
```

Keep the terminal open. Visit [http://127.0.0.1:5000/](http://127.0.0.1:5000/) manually and unlock the page with the management password you set. If the port is busy, stop the app, change `web_port`, restart and use the same port in the browser. Continue to step 4.

</details>
