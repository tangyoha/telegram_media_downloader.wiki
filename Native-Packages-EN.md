# Portable Linux and macOS packages

[中文](https://github.com/tangyoha/telegram_media_downloader/wiki/Native-Packages) · [Home](https://github.com/tangyoha/telegram_media_downloader/wiki/Home) · [Windows](https://github.com/tangyoha/telegram_media_downloader/wiki/Windows-EN) · [Upgrade and rollback](https://github.com/tangyoha/telegram_media_downloader/wiki/Upgrade-3.0-EN)

Each archive includes Python, the Rust worker and the web app. Run `./tdl` in a terminal and use the downloader in your browser. For an existing installation, read [Migrate an existing installation](#migrate-an-existing-installation) first.

## 1. Choose a package

[Release v3.0.0](https://github.com/tangyoha/telegram_media_downloader/releases/tag/v3.0.0) shipped a standalone package for Windows only. To use that release on macOS or Linux, [run from source](https://github.com/tangyoha/telegram_media_downloader/wiki/Source-EN) or use [Docker](https://github.com/tangyoha/telegram_media_downloader/wiki/Docker-English).

- **Release builds.** Expand Assets on the [release page](https://github.com/tangyoha/telegram_media_downloader/releases). If it lists a matching `.tar.gz` below, download the archive and `SHA256SUMS` from that release. GitHub's automatic `Source code` links contain the source tree.
- **Preview builds.** Sign in to GitHub and select a successful `master` run in [Application CI](https://github.com/tangyoha/telegram_media_downloader/actions/workflows/ci.yml?query=branch%3Amaster). Under Artifacts, download `release-files`. Extract the outer ZIP to find all five packages and a shared checksum file. Branch builds retain artifacts for one day. If the files have expired, choose a newer successful run.

**Check where the files came from.** Preview filenames can also contain `3.0.0`. Always use the archive and checksums from the same build.

| System | Processor | Filename suffix |
| --- | --- | --- |
| Linux | x86_64 | `-linux-x64.tar.gz` |
| Linux | aarch64 or arm64 | `-linux-arm64.tar.gz` |
| macOS | Intel | `-macos-x64.tar.gz` |
| macOS | Apple silicon | `-macos-arm64.tar.gz` |

On Linux, check the architecture with `uname -m` and confirm glibc 2.28 or later with `getconf GNU_LIBC_VERSION`. On a Mac, check the chip in About This Mac. The current macOS archives have no Apple Developer ID signature or notarization. If macOS blocks the launcher, you can [run from source](https://github.com/tangyoha/telegram_media_downloader/wiki/Source-EN).

## 2. Verify, extract and start

Place your archive and the matching `SHA256SUMS` in a new writable directory. Open a terminal there and replace the first line with the actual filename. These commands check just the selected package.

```sh
archive='telegram-media-downloader-VERSION-linux-x64.tar.gz'
if command -v sha256sum >/dev/null; then
  sha256sum "$archive"
else
  shasum -a 256 "$archive"
fi
awk -v file="$archive" '$2 == file {print $1, $2}' SHA256SUMS
```

Expect two lines with identical filenames and 64-character digests. If the entry is missing, duplicated or different, stop and download a matching pair. Check that the destination has no existing `tdl/` folder before extracting.

```sh
tar -xzf "$archive" && cd tdl && ./tdl --check-runtime
```

Look for `"ok": true` and `"network": false` in the offline check. Keep the entire `tdl/` folder together, including `_internal/`, executable permissions and symbolic links. In the same terminal, start the application.

```sh
./tdl
```

## 3. Open the web app

1. Keep the terminal open and visit the address it prints. For a remote server, use an [SSH tunnel](https://github.com/tangyoha/telegram_media_downloader/wiki/Network-EN).
2. On a fresh start the preview creates `config.yaml` and `data.yaml` in the `tdl` directory. Unlock the web app with the random eight-character value of `web_login_secret`. Existing installations keep their password.
3. Follow [First download](https://github.com/tangyoha/telegram_media_downloader/wiki/First-Download-EN) to sign in and create a task. Files go to `tdl/downloads/` by default. To start again, enter the same `tdl` directory and run `./tdl`.

## Migrate an existing installation

Stop the old process and follow the [upgrade checklist](https://github.com/tangyoha/telegram_media_downloader/wiki/Upgrade-3.0-EN) to make a backup. Extract the new archive into a separate directory and run the offline check. Before starting normally, put the migrated configuration, progress files and `sessions/` beside the new executable. Keep the original download tree and hidden checkpoints. Use the same OS account, authorization directory and matching key. Preserve any custom `TMD_CONFIG_DIR`, `TMD_PROFILE_DIR` and `TMD_KEY_FILE` settings.

Verify the account, destination and a small download before changing the executable and working directory in systemd or launchd. Run only one writer per installation. See [Recovery](https://github.com/tangyoha/telegram_media_downloader/wiki/Recovery-EN).
