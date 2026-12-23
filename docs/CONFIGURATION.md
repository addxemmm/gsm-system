# Configuration reference — gsm-system 2.1

[English](CONFIGURATION.md) | [简体中文](CONFIGURATION.zh-CN.md)

This page is the single reference for deployment variables, runtime variables,
YAML settings, Compose overlays, ports and stored files. Operational procedures
remain in [DEPLOY.md](DEPLOY.md) and [WEB-CONSOLE.md](WEB-CONSOLE.md).

## 1. Configuration layers

```text
root .env ──(deploy script / docker compose interpolation)──► container environment
container environment ──(GSM_* / TZ overrides)──► Go YAML config (/app/configs/app.yaml)
Go YAML config ──(defaults for unset values)──► running process
```

- Root `.env` is read by Compose/deployment interpolation. It is ignored by Git
  and must never be committed. `.env.example` lists the supported public keys.
- The container sets `GSM_CONFIG=/app/configs/app.yaml`. The YAML loader rejects
  unknown keys and multiple YAML documents; removed 2.0 fields (`default_*`,
  `smqueue_seed_path`, `max_upload_bytes`) must be deleted from copied configs.
- Environment variables take precedence over the YAML values they override. An
  invalid override (bad port, timezone, boolean or origin) fails startup rather
  than falling back silently.

## 2. Deployment variables (`root .env` / Compose)

| Variable | Default | Used by | Meaning |
|---|---|---|---|
| `GSM_API_TOKEN` | empty | container | Empty disables Bearer authentication; non-empty enables it on Web same-origin and standalone API |
| `TZ` | `Asia/Shanghai` | container | IANA zone for container clock display, native/Go logs and API timestamps; invalid names fail startup |
| `GSM_GPRS_DNS` | `1.1.1.1` | container / seeds | Upstream IPv4 DNS seeded into a **new** volume for handset PCO; existing databases are preserved |
| `GSM_BIND_ADDRESS` | `0.0.0.0` | Compose ports | Host address for published Web/API ports; prefer the SDR host's LAN address |
| `GSM_WEB_PORT` | `18082` | Compose ports | Host port mapped to container Web `18082` |
| `GSM_EXPOSE_API` | `false` | deploy script | `true` makes the deployment script merge `docker-compose.api.yml`; not native Compose syntax |
| `GSM_API_PORT` | `8082` | Compose overlay | Host port mapped to container API `8082` when exposed |
| `GSM_WEB_PUBLIC_ORIGIN` | empty | container | Exact external HTTPS origin (`https://host[:port]`, no path/credentials) behind a trusted TLS proxy; leave empty for direct LAN HTTP |
| `GSM_BRIDGE_SUBNET` | `172.31.240.0/24` | Compose network | Dedicated bridge subnet; must not overlap host, LAN, VPN, LTE bridge or GPRS `192.168.99.0/24` |
| `GSM_DATA_VOLUME` | `docker_gsm-data` | Compose volume | External business-data volume name; must already exist |
| `GSM_IMAGE` | `gsm-system:2.1` | deployment | Image reference recorded for deployment; a verified Hub reference uses `--skip-build --skip-cleanup` and matching `GSM_VERSION`/`GSM_REVISION` |
| `GSM_VERSION` | `2.1.0` (build arg / recorded application version) | build / deploy | OCI/binary application version; deployment validates it |
| `GSM_REVISION` | `unknown` in Compose; deployment script fills current revision | build / deploy | 12-character source revision validated against OCI/binary metadata |

`GSM_IMAGE`, `GSM_VERSION` and `GSM_REVISION` are normally set by the release
scripts, not required in `.env`. `GSM_EXPOSE_API` is read by
`scripts/deploy_to_ubuntu.sh`; running `docker compose` directly requires
explicitly adding `deploy/docker/docker-compose.api.yml`.

## 3. Container runtime variables

Set by Compose in `deploy/docker/docker-compose.yml`; override with a private
override only when the effect is understood.

| Variable | Compose default | Meaning |
|---|---|---|
| `GSM_CONFIG` | `/app/configs/app.yaml` | YAML configuration path |
| `GSM_LISTEN` | `127.0.0.1:8082` (API overlay sets `:8082`) | Standalone API listener address inside the container; loopback means it is not reachable through a published port until the API overlay is merged |
| `GSM_WEB_LISTEN` | `:18082` | Web console listener inside the container |
| `GSM_WEB_ENABLED` | `true` | Set `false` for an API-only Go process (no static console or same-origin gateway) |
| `GSM_WEB_PUBLIC_ORIGIN` | empty | Same value as deployment variable |
| `GSM_API_TOKEN` | empty | Same value as deployment variable |
| `GSM_GPRS_DNS` | `1.1.1.1` | Passed to first-volume initialization |
| `TZ` | `Asia/Shanghai` | Same value as deployment variable |
| `GSM_DATA_DIR` | YAML `data_dir` (`/data`) | Overrides the data directory when set |
| `GSM_SYSLOG_SOCKET` | YAML `syslog_socket` (`/dev/log`) | Overrides native syslog socket path |
| `UHD_IMAGES_DIR` | `/usr/share/uhd/images` | UHD FPGA/firmware image directory in the image |

## 4. YAML reference (`/app/configs/app.yaml`)

Defaults come from `configs/app.yaml.example` and Go defaults. Keys shown with
file/command paths are native tool locations inside the container; change them
only if you adapt the image intentionally.

| Key | Default | Purpose |
|---|---|---|
| `listen_addr` | `:8082` | Standalone API bind address (`GSM_LISTEN` overrides) |
| `web_enabled` | `true` | Serve embedded console and same-origin API (`GSM_WEB_ENABLED` overrides) |
| `web_listen` | `:18082` | Web bind address (`GSM_WEB_LISTEN` overrides) |
| `web_public_origin` | `""` | Exact external HTTPS origin for browser origin checks (`GSM_WEB_PUBLIC_ORIGIN` overrides) |
| `timezone` | `Asia/Shanghai` | IANA zone (`TZ` overrides) |
| `data_dir` | `/data` | Persistent root for state, logs and archives (`GSM_DATA_DIR` overrides) |
| `conf_dir` | empty → `<data_dir>/conf` | Config directory when set |
| `log_dir` | empty → `<data_dir>/log` | Log/CDR directory when set |
| `openbts_bin` | `/OpenBTS/OpenBTS` | OpenBTS executable |
| `transceiver_bin` | `transceiver` | UHD transceiver executable |
| `sipauthserve_bin` | `sipauthserve` | SIP authserve executable |
| `smqueue_bin` | `smqueue` | smqueue executable |
| `asterisk_bin` | `asterisk` | Asterisk executable |
| `openbts_cli_bin` | `/OpenBTS/OpenBTSCLI` | OpenBTS CLI |
| `sqlite3_bin` | `sqlite3` | SQLite CLI |
| `uhd_find_bin` | `uhd_find_devices` | Read-only UHD device probe |
| `iptables_bin` | `iptables` | iptables executable for managed NAT |
| `openbts_db_path` | `/etc/OpenBTS/OpenBTS.db` | Native OpenBTS SQLite database |
| `tmsi_table_path` | `/var/run/TMSITable.db` | Volatile TMSI table |
| `asterisk_db_path` | `/var/lib/asterisk/sqlite3dir/sqlite3.db` | Native Asterisk registry |
| `smqueue_log_name` | `smqueue.log` | smqueue observation log name |
| `openbts_log_name` | `openbts.log` | OpenBTS stdout/readiness log name |
| `syslog_socket` | `/dev/log` | Native syslog endpoint captured by Go (`GSM_SYSLOG_SOCKET` overrides) |
| `asterisk_cdr_path` | `/var/log/asterisk/cdr-csv/Master.csv` | Asterisk CDR CSV path mapped under `<data_dir>/log` |
| `max_history_bytes` | `8388608` (8 MiB) | Bound for SMS/CDR reads, `65536..67108864` (64 KiB..64 MiB) |

Native database paths are exposed to OpenBTS/Asterisk through the persistent
state copies under `/data/state/`. `tmsi_table_path` remains volatile on purpose.

## 5. Ports and Compose overlays

| Mode | Command | Published host ports |
|---|---|---|
| Default Web only | `docker compose -f deploy/docker/docker-compose.yml up -d` | `${GSM_BIND_ADDRESS}:${GSM_WEB_PORT:-18082}` → `18082/tcp` |
| Web + standalone API | add `-f deploy/docker/docker-compose.api.yml` (or `GSM_EXPOSE_API=true` with deploy script) | above + `${GSM_BIND_ADDRESS}:${GSM_API_PORT:-8082}` → `8082/tcp` |
| Container internal only | native services | OpenBTS/UHD interfaces and native SIP/RTP/CLI/TRX are not published |

Never publish native SIP (`5060`, `5062`, `5063`, `5064`), CLI (`49300`), TRX
(`5700`) or RTP ranges (`16484–16581`, `20000–22000`).

Related files:

- `deploy/docker/docker-compose.yml` — base service, container
  `gsmsystem-uhd4`, `restart: "no"`, `/dev/bus/usb`, external volume,
  healthcheck, bridge `gsm-bridge`.
- `deploy/docker/docker-compose.api.yml` — optional API port publish and
  `GSM_LISTEN: ":8082"`.
- `configs/app.yaml.example` — YAML template; no real secrets.
- `compat/`, `third_party/`, `firmware/uhd/` — native patches, pinned sources
  and firmware used by the image build; see [../firmware/uhd/README.md](../firmware/uhd/README.md).

## 6. Storage layout and permissions

| Path | Owner/mode | Contents |
|---|---|---|
| `/data/last_start.json` | app, `0600` | Last successful start profile, atomic write |
| `/data/presets.json` | app, `0600` | Persistent v2 presets (five defaults on first init) |
| `/data/state/OpenBTS/*.db` | app, restricted | Native OpenBTS databases |
| `/data/state/asterisk/sqlite3.db` | app, restricted | Native subscriber registry |
| `/data/log/smqueue.log`, `openbts-syslog.log`, `system.log` | app, `0600` | Go-captured native/system logs; 16 MiB + one `.1` |
| `/data/log/openbts.log` | app, `0600` | OpenBTS stdout; 16 MiB + one `.1` |
| `/data/log/asterisk/cdr-csv/Master.csv` | app, restricted | Real CDR rows in UTC |
| `/data/backups/` | operator | Optional pre-upgrade database backups |
| `/var/run/TMSITable.db` | runtime | Volatile TMSI cache |

All files under `/data` live on the external `docker_gsm-data` volume. Deleting
or recreating that volume destroys business state.

## 7. Timezone, DNS and origin behavior

- `TZ` controls container display, Go/native logs and API timestamps; it never
  changes the host clock. CDR values are stored as UTC and converted for output.
  Changing `TZ` requires recreating the container; SMS windows are not relabeled
  retroactively.
- `GSM_GPRS_DNS` seeds a new volume only. It must be an upstream IPv4 resolver
  reachable from the handset path, never a Docker loopback stub (`127.0.0.11`).
  Existing volumes preserve their native databases, including explicit GPRS
  disable or custom DNS. DNS is separate from container DNS.
- `GSM_WEB_PUBLIC_ORIGIN` is for a trusted TLS-terminating proxy. Set the exact
  HTTPS origin without path or credentials. Leave empty for direct LAN HTTP.
  Host/Origin checks are not a replacement for the token or network controls.

## 8. Related references

- Change procedures and gates: [DEPLOY.md](DEPLOY.md)
- Console and API exposure rules: [WEB-CONSOLE.md](WEB-CONSOLE.md)
- API fields and validation: [API.md](API.md)
- Daily operations and evidence: [OPERATIONS.md](OPERATIONS.md)
- Troubleshooting: [TROUBLESHOOTING.md](TROUBLESHOOTING.md)
