# Connect to Telegram, open the web console and troubleshoot 403 errors

[Home](https://github.com/tangyoha/telegram_media_downloader/wiki/Home) · [中文](https://github.com/tangyoha/telegram_media_downloader/wiki/Network) · [Docker setup](https://github.com/tangyoha/telegram_media_downloader/wiki/Docker-English)

Start with the step that fails. The browser’s connection to the web console and the downloader’s connection to Telegram have separate settings.

| Symptom | Where to start |
| --- | --- |
| The browser cannot connect or returns 403 | Check the web address, port and access method below |
| The console opens but QR sign-in, login or downloads time out | Check the downloader’s Telegram connection in **Proxy settings** |
| `docker compose pull` or a dependency download during a build fails | Check networking in Docker Desktop, the Docker daemon or the build environment |
| Only rclone uploads fail | Check the rclone remote and process environment. It does not inherit the Telegram proxy |

## Open the console on the downloader host first

`127.0.0.1` refers to the device or container opening the connection. On your phone it points back to your phone. `0.0.0.0` is a listen address. Keep it out of the browser address bar.

| Installation | Browser address and port changes |
| --- | --- |
| Native 3.0.1 on Windows, macOS or Linux | Check the `Web:` line in the startup terminal. A fresh installation allows local access only. If another service already uses port 5000, as can happen on macOS, the first launch selects and saves an available port. Existing configurations keep their own port |
| 3.0.1 Docker bridge, including quick start | Open [http://127.0.0.1:5000/](http://127.0.0.1:5000/) by default. To change it, set `TMD_WEB_PORT=15000` in `.env` in the host project directory, run `up -d --no-build` with the original Compose file and open [http://127.0.0.1:15000/](http://127.0.0.1:15000/). Docker port conflicts require a manual port change |
| Native v3.0.0, Docker host networking in v3.0.0 or existing host setups | Check `enable_web: true` and set a web password. Use `web_host: 127.0.0.1` for local access. After setting `web_port: 15000`, restart the downloader and visit port 15000 |

**Bridge networking allows different host and container ports.** For example, you can publish 15000 on the host while keeping `web_host: 0.0.0.0` and `web_port: 5000` inside the container. For an existing custom internal port, `TMD_WEB_INTERNAL_PORT` in `.env` must match `web_port`. Keep Compose’s host binding on `127.0.0.1` and use an up-to-date Docker Engine. See [Docker port publishing](https://docs.docker.com/engine/network/port-publishing/#publishing-ports).

Append `/api/health` to the correct web address, for example [http://127.0.0.1:5000/api/health](http://127.0.0.1:5000/api/health). A response of `{"ok":true}` confirms access to the web service. Check the console separately for Telegram sign-in status.

## Choose a Telegram proxy address

Choose **Direct** if you can reach Telegram directly. If you need a proxy, open **Proxy settings** on the sign-in page or go to **Settings → Proxy**. Choose the protocol and enter the hostname and actual port separately. Omit prefixes like `http://` from the hostname field. Save and restart if prompted.

| Where the proxy runs | Hostname to enter in the downloader |
| --- | --- |
| Same computer as a native Windows, macOS or Linux downloader | `127.0.0.1` if the proxy listens there |
| Docker Desktop host with the downloader in bridge mode | `host.docker.internal`. See [Docker Desktop host access](https://docs.docker.com/desktop/features/networking/networking-how-tos/#i-want-to-connect-from-a-container-to-a-service-on-the-host) |
| Native Linux host with the downloader in bridge mode | Enable the gateway mapping below, then use `host.docker.internal` |
| Docker host with host networking | Use `127.0.0.1` and the proxy port if the host proxy is reachable there |
| Another proxy container on the same Docker network | Use the proxy service name and its internal port |
| Laptop proxy with the downloader running on a NAS or another server | Use the laptop’s actual LAN IP, such as `192.168.1.20`, and allow connections from that device |

For example, if your Docker Desktop host runs a SOCKS5 proxy on 7897, a bridge container uses `socks5`, host `host.docker.internal` and port `7897`. This port belongs to the proxy and is independent of the web console port.

**On native Linux with bridge networking**, find the following commented line under `telegram_media_downloader` in the Compose file you use. Remove the leading `#` and align it with `environment`.

```yaml
extra_hosts: ["host.docker.internal:host-gateway"]
```

Run `up -d --no-build` with the same Compose file again. Use `docker compose up -d --no-build` for the standalone quick start or `docker compose --project-directory . -f docker/quick.yaml up -d --no-build` from the source tree. The gateway mapping only resolves the name. The proxy must also listen on a host interface the container can reach. Use a firewall to limit the clients that can connect. Keep the proxy off the public internet.

Telegram sign-in, downloads, reconnections and bot commands share the Telegram proxy. Supported schemes are `socks5`, `socks4` and `http` (CONNECT). Re-enter any required credentials after changing servers. SOCKS4 accepts only a user ID. When switching back to a direct connection manually, check both `proxy` and the legacy `py_proxy` to avoid stale or conflicting settings. See [Configuration](https://github.com/tangyoha/telegram_media_downloader/wiki/Configuration-EN).

## Access the web console from another device

### Use an SSH tunnel for a server or NAS

Keep the web console restricted to the server’s loopback interface. If its local address is `http://127.0.0.1:5000/`, run this command on **your own computer**, replacing `user@server` with your SSH username and server address.

```sh
ssh -N -L 127.0.0.1:5000:127.0.0.1:5000 user@server
```

Leave the SSH connection open and visit [http://127.0.0.1:5000/](http://127.0.0.1:5000/) in your computer’s browser. If the server’s local web port is 15000, change both occurrences of 5000 in the command and the browser port to 15000. For bridge mode, use the port published on the host. Changing only one end of the tunnel can trigger a 403.

### Direct access on a trusted LAN

Use a native installation or host networking. Restrict the firewall to trusted devices, set `web_host: 0.0.0.0` and restart. From another device, use the host’s actual private IPv4 address, for example `http://192.168.1.7:5000/`. Direct LAN access over HTTP accepts `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`. Enter a numeric IP address.

**HTTP sends web passwords, login codes and session data in plain text.** Keep the management port off the public internet. Bridge mode in 3.0.1 supports local access only. Use SSH for remote access. For host networking the 3.0.1 source tree includes a standalone `docker/host.yaml` with individual file mounts. Before changing an existing quick installation, back up and review the directory mounts in the [Docker guide](https://github.com/tangyoha/telegram_media_downloader/wiki/Docker-English).

### Use an existing HTTPS reverse proxy

Use a native installation or host networking. This example assumes a proxy on the same machine as the downloader, an IPv4 loopback connection to the upstream, and a domain you control with a working HTTPS certificate. Stop the service, merge these fields into your configuration and keep the web console enabled with a password.

```yaml
web_host: 127.0.0.1
web_port: 5000
web_public_origin: https://downloads.example.org
web_trusted_proxies: ["127.0.0.1/32"]
```

Replace the example domain with your own. Use only `https://`, the host and any non-default port in `web_public_origin`. Omit the path and trailing slash. The proxy must overwrite the upstream `Host` with the same external host and non-default port, and set `X-Forwarded-Proto` to `https`. Trust only the address that actually connects to the downloader. Avoid trusting the whole LAN. After restarting, use that HTTPS address exclusively. Direct HTTP requests will be rejected.

## Troubleshoot a 403

| Symptom | What to check |
| --- | --- |
| v3.0.0 returns `invalid_origin` after mapping container ports | Use that release’s host configuration. It also checks the connection’s loopback address, so matching the ports alone may still fail |
| 3.0.1 bridge returns `invalid_origin` | Use `127.0.0.1` or `localhost` with the published host port in the browser. Check that `TMD_WEB_PUBLISHED_PORT` matches that port. The container needs one private IPv4 default gateway and accepts only loopback or that gateway as the connecting peer. Keep the host binding local and omit HTTPS proxy settings |
| Direct HTTP or HTTPS requests are rejected | Direct HTTP rejects `Forwarded` and `X-Forwarded-*` headers. For HTTPS check the proxy’s actual source address, browser origin, `Host` and `X-Forwarded-Proto` |
| `cross_site` or `csrf` | Open the correct address directly in a new tab, reload and unlock. Avoid reusing sessions across different ports, domains or embedded pages |

Keep origin and CSRF checks enabled. There is no need to reset the Telegram session to troubleshoot web access. For support, provide the version, deployment type, redacted port settings and error code. Remove keys, QR codes, passwords, login codes, tokens and private links.
