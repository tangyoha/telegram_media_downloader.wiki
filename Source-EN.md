# Run from source on macOS and Linux

[中文](https://github.com/tangyoha/telegram_media_downloader/wiki/Source) · [Home](https://github.com/tangyoha/telegram_media_downloader/wiki/Home) · [Windows bundle](https://github.com/tangyoha/telegram_media_downloader/wiki/Windows-EN) · [Docker](https://github.com/tangyoha/telegram_media_downloader/wiki/Docker-English) · [Upgrade to 3.0](https://github.com/tangyoha/telegram_media_downloader/wiki/Upgrade-3.0-EN)

If you downloaded a Linux or macOS application archive, follow the [native package guide](https://github.com/tangyoha/telegram_media_downloader/wiki/Native-Packages-EN). The package includes Python and the Rust worker.

This guide runs the downloader in a local Python virtual environment. A regular installation downloads the matching Rust engine and Python dependencies. The project includes built web assets. No Rust or Node.js toolchain is required.

**Already have download history, authorization or settings?** Start with the [upgrade guide](https://github.com/tangyoha/telegram_media_downloader/wiki/Upgrade-3.0-EN). Keep the original working directory and operating system account. Stop the app and back up settings, progress, authorization, keys, sessions and downloads. Keep existing configuration files intact.

## 1. Check the platform and Python version

Use **CPython 3.11–3.15**. Run these commands in a terminal to identify the processor architecture and default interpreter.

```sh
uname -m
python3 -VV
```

| Platform | Requirements for the official engine wheels |
| --- | --- |
| macOS | macOS 11 or later, Intel x86_64 or Apple Silicon arm64. Your chosen Python version must also support your operating system |
| Linux | x86_64 or arm64 (aarch64), glibc 2.28 or later. Check with `getconf GNU_LIBC_VERSION`. The published Linux wheels target glibc |
| Windows | x64 supported. The [portable bundle](https://github.com/tangyoha/telegram_media_downloader/wiki/Windows-EN) is the simplest option. PowerShell instructions for source installations are included below |

If `python3` is outside the supported range, install a supported CPython and use its command to create the environment, for example `python3.12 -m venv .venv`. If Linux reports that `venv` is unavailable, install the virtual environment component matching your distribution's interpreter.

## 2. Choose a source version

**Published v3.0.0.** Run these commands from the parent directory where you want the project. You can also download and extract [the v3.0.0 source](https://github.com/tangyoha/telegram_media_downloader/tree/v3.0.0) and open the project root containing `media_downloader.py` and `requirements.txt`.

```sh
git clone --branch v3.0.0 --depth 1 https://github.com/tangyoha/telegram_media_downloader.git tmd-3.0.0
cd tmd-3.0.0
```

**Later preview.** If you already have the preview source that supports automatic setup, go directly to its project root. The command above fetches only the published v3.0.0, which requires manual configuration.

## 3. Create a virtual environment and check the runtime

Run the following commands one at a time from the selected project root. Create the environment only once. Installation requires access to PyPI and GitHub.

```sh
python3 -m venv .venv
. .venv/bin/activate
python --version
python -m pip install -r requirements.txt
python -m pip check
python media_downloader.py --check-runtime
```

- Once activated, use `python -m pip` to install into the interpreter you will run. You can perform the first check before entering any Telegram credentials.
- `--check-runtime` checks bundled templates, web assets, the Rust worker, IPC and encrypted storage offline in a temporary directory. Look for `"ok": true` and `"network": false`. The check exits without signing in or creating your working configuration.
- [requirements-rust.txt](https://github.com/tangyoha/telegram_media_downloader/blob/v3.0.0/requirements-rust.txt) pins the engine. Version 3.0.0 uses [tmd-grammers 0.7.0](https://pypi.org/project/tmd-grammers/0.7.0/#files). For other revisions, follow the pin in your local checkout. Rust handles user sign-in, message reads and media transfers. The Bot uses a separate Pyrogram session and falls back to pure Python encryption on Python 3.15.

## 4. Prepare the first launch for your version

### Published v3.0.0

For a **fresh installation**, copy both templates in the project root. These commands skip existing files. If you already have progress but cannot find the original configuration, follow [Recovery](https://github.com/tangyoha/telegram_media_downloader/wiki/Recovery-EN) first.

```sh
cp -n examples/config.example.yaml config.yaml
cp -n examples/data.example.yaml data.yaml
```

Edit `config.yaml` to enable local web access as shown below. Replace the placeholder with a unique random password of at least 12 characters. Keep the initial contents of `data.yaml`.

```yaml
chat: []
enable_web: true
web_login_secret: "REPLACE_WITH_A_RANDOM_PRIVATE_PASSWORD"
web_host: 127.0.0.1
web_port: 5000
```

The release template leaves Web off by default. When enabled, omitting `web_host` binds to all IPv4 interfaces. Keep the example's loopback address for local access only.

### Later preview

In a fresh directory without previous settings, progress or sessions, skip copying templates and go directly to step 5. The first normal launch creates `config.yaml` and `data.yaml`, enables Web and generates a random eight-character management password. It binds only to `127.0.0.1` and tries port 5000 first. If that port is busy on first launch, it picks a free port and saves it in `web_port`.

Existing configuration and passwords are preserved. If the app finds previous progress or sessions but no configuration, automatic setup stops. Restore the original configuration before running again. The minimum length for password changes through the web app is eight characters in the preview and 12 in v3.0.0.

## 5. Start the app and download your first file

```sh
python media_downloader.py
```

Keep the terminal open. **For v3.0.0** configured as above, visit [http://127.0.0.1:5000/](http://127.0.0.1:5000/). **The preview source build** prints the actual URL and configuration file path in the terminal. Open that URL manually and look up `web_login_secret` in the working directory's `config.yaml`. The terminal keeps the password private. If you set `TMD_CONFIG_DIR`, follow the displayed path to your configured directory.

1. Unlock the page and open Settings to enter your [Telegram API ID and API Hash](https://my.telegram.org/apps). For a proxy or remote access, read [Networking](https://github.com/tangyoha/telegram_media_downloader/wiki/Network-EN) first. A remote server's `127.0.0.1` refers to that server. Use an SSH tunnel to reach it.
2. Sign in by QR code or phone, following Telegram's verification prompts. See [First download](https://github.com/tangyoha/telegram_media_downloader/wiki/First-Download-EN) and submit a message link you have permission to access. Files default to `downloads/` under the working directory.
3. To stop, press `Ctrl+C` in the terminal and wait for progress to be saved. Run `deactivate` to leave the virtual environment. On subsequent launches, return to the same project root and run the following.

```sh
. .venv/bin/activate
python media_downloader.py
```

For terminal batches only, follow [Configuration](https://github.com/tangyoha/telegram_media_downloader/wiki/Configuration-EN) to enter your API details and `chat` rules and disable Web. Follow the sign-in prompts in the terminal on first use. With both Web and Bot disabled, the process exits when its queue is finished.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| No matching distribution for `tmd-grammers` | In the activated environment, run `python --version` and `python -m pip --version`. Check the platform, architecture and Linux glibc version. Verify that your package index has the pinned wheel |
| The engine version does not match | Run `python -m pip show tmd-grammers` and compare the version with your local `requirements/engine.txt` (`requirements-rust.txt` on v3.0.0). Reinstall from the same checkout and virtual environment to avoid mixing builds |
| Pyrogram installation cannot connect | The dependencies include a pinned GitHub source archive. Check access to both GitHub and PyPI from the installation environment. The Telegram proxy is used at runtime |
| Missing configuration or files cannot be written | Check the current directory, `TMD_CONFIG_DIR`, permissions and existing progress. The release needs two manually prepared YAML files. See [Recovery](https://github.com/tangyoha/telegram_media_downloader/wiki/Recovery-EN) |
| The browser cannot connect | Check whether Web is enabled, the actual port and bind address. Another service may use port 5000 on macOS. For existing configurations, edit the port and restart |

<details>
<summary>Optional command-line installation and Windows source setup</summary>

Install the command-line entry point from the project root in the activated virtual environment.

```sh
python -m pip install .
telegram-media-downloader --check-runtime
```

Run `telegram-media-downloader` from the original working directory to reuse its settings. For a Windows source installation, open PowerShell in the project root and use a supported CPython.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python media_downloader.py --check-runtime
```

Prepare the configuration as described in step 4, then start with `python media_downloader.py`. Automatic browser opening on Windows applies only to the packaged executable.

</details>

<details>
<summary>Developers testing an unpublished engine wheel</summary>

Use a separate, fresh virtual environment. In step 3, use the following approach for the candidate. Download and extract `tmd-wheels` and `tmd-native` from the same reviewed [engine CI run](https://github.com/tangyoha/tmd-grammers/actions/workflows/ci.yml). Select a wheel matching the version pinned by your checkout, operating system and architecture. Verify its filename and SHA-256 against `tmd-native/SHA256SUMS`. Put only that verified wheel in `wheelhouse/`.

```sh
python -m pip install -r requirements/runtime.txt
python -m pip install --only-binary=:all: --no-index --find-links=wheelhouse -r requirements/engine.txt
python media_downloader.py --check-runtime
```

When switching between builds of the same version, remove stale candidates from the wheel directory and add `--no-cache-dir --force-reinstall` to the second install command. For a local Docker image, choose the Linux wheel matching the container architecture and run `docker compose build --build-arg TMD_WHEEL_SOURCE=candidate` from the source root. See [Contributing](https://github.com/tangyoha/telegram_media_downloader/blob/master/.github/CONTRIBUTING.md) for tests and frontend builds.

</details>
