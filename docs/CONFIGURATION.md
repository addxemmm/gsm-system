# Configuration reference / 配置参考 — gsm-system 2.1

This page is the single reference for deployment variables, runtime variables,
YAML settings, Compose overlays, ports and stored files. Operational procedures
remain in [DEPLOY.md](DEPLOY.md) and [WEB-CONSOLE.md](WEB-CONSOLE.md).
本页汇总部署环境变量、运行时变量、YAML 配置、Compose overlay、端口与存储文件；
操作流程仍以 [DEPLOY.md](DEPLOY.md) 与 [WEB-CONSOLE.md](WEB-CONSOLE.md) 为准。

## 1. Configuration layers / 配置层次

```text
root .env ──(deploy script / docker compose interpolation)──► container environment
container environment ──(GSM_* / TZ overrides)──► Go YAML config (/app/configs/app.yaml)
Go YAML config ──(defaults for unset values)──► running process
```

- Root `.env` is read by Compose/deployment interpolation. It is ignored by Git
  and must never be committed. `.env.example` lists the supported public keys.
  根 `.env` 由 Compose/部署脚本插值读取，已被 Git 忽略；示例文件列出支持的键。
- The container sets `GSM_CONFIG=/app/configs/app.yaml`. The YAML loader rejects
  unknown keys and multiple YAML documents; removed 2.0 fields (`default_*`,
  `smqueue_seed_path`, `max_upload_bytes`) must be deleted from copied configs.
  容器通过 `GSM_CONFIG` 指向 YAML；加载器拒绝未知键与多文档 YAML，旧字段须删除。
- Environment variables take precedence over the YAML values they override. An
  invalid override (bad port, timezone, boolean or origin) fails startup rather
  than falling back silently.
  环境变量覆盖对应 YAML 值；非法覆盖会导致启动失败，不会静默回退。

## 2. Deployment variables (`root .env` / Compose) / 部署变量

| Variable / 变量 | Default / 默认 | Used by / 使用方 | Meaning / 含义 |
|---|---|---|---|
| `GSM_API_TOKEN` | empty / 空 | container | Empty disables Bearer authentication; non-empty enables it on Web same-origin and standalone API / 留空关闭鉴权，非空启用 |
| `TZ` | `Asia/Shanghai` | container | IANA zone for container clock display, native/Go logs and API timestamps; invalid names fail startup / 展示与日志时区；非法值启动失败 |
| `GSM_GPRS_DNS` | `1.1.1.1` | container / seeds | Upstream IPv4 DNS seeded into a **new** volume for handset PCO; existing databases are preserved / 仅新卷初始化使用 |
| `GSM_BIND_ADDRESS` | `0.0.0.0` | Compose ports | Host address for published Web/API ports; prefer the SDR host's LAN address / 宿主机发布地址 |
| `GSM_WEB_PORT` | `18082` | Compose ports | Host port mapped to container Web `18082` / Web 宿主端口 |
| `GSM_EXPOSE_API` | `false` | deploy script | `true` makes the deployment script merge `docker-compose.api.yml`; not native Compose syntax / 部署脚本开关 |
| `GSM_API_PORT` | `8082` | Compose overlay | Host port mapped to container API `8082` when exposed / 独立 API 宿主端口 |
| `GSM_WEB_PUBLIC_ORIGIN` | empty / 空 | container | Exact external HTTPS origin (`https://host[:port]`, no path/credentials) behind a trusted TLS proxy; leave empty for direct LAN HTTP / 可信 TLS 代理后的精确 origin |
| `GSM_BRIDGE_SUBNET` | `172.31.240.0/24` | Compose network | Dedicated bridge subnet; must not overlap host, LAN, VPN, LTE bridge or GPRS `192.168.99.0/24` / 独立 bridge 网段 |
| `GSM_DATA_VOLUME` | `docker_gsm-data` | Compose volume | External business-data volume name; must already exist / 外部业务数据卷 |
| `GSM_IMAGE` | `gsm-system:2.1` | deployment | Image reference recorded for deployment; a verified Hub reference uses `--skip-build --skip-cleanup` and matching `GSM_VERSION`/`GSM_REVISION` / 已核验镜像的显式覆盖 |
| `GSM_VERSION` | `2.1.0` (build arg / recorded application version) | build / deploy | OCI/binary application version; deployment validates it / 应用版本 |
| `GSM_REVISION` | `unknown` in Compose; deployment script fills current revision | build / deploy | 12-character source revision validated against OCI/binary metadata / 源码 revision |

`GSM_IMAGE`, `GSM_VERSION` and `GSM_REVISION` are normally set by the release
scripts, not required in `.env`. `GSM_EXPOSE_API` is read by
`scripts/deploy_to_ubuntu.sh`; running `docker compose` directly requires
explicitly adding `deploy/docker/docker-compose.api.yml`.
这些变量通常由脚本设置；直接调用 Compose 时需自行合并 API overlay。

## 3. Container runtime variables / 容器运行时变量

Set by Compose in `deploy/docker/docker-compose.yml`; override with a private
override only when the effect is understood. Compose 默认注入，理解影响后再覆盖。

| Variable / 变量 | Compose default / 默认 | Meaning / 含义 |
|---|---|---|
| `GSM_CONFIG` | `/app/configs/app.yaml` | YAML configuration path / YAML 配置文件路径 |
| `GSM_LISTEN` | `127.0.0.1:8082` (API overlay sets `:8082`) | Standalone API listener address inside the container; loopback means it is not reachable through a published port until the API overlay is merged / 容器内独立 API 监听地址 |
| `GSM_WEB_LISTEN` | `:18082` | Web console listener inside the container / 容器内 Web 监听 |
| `GSM_WEB_ENABLED` | `true` | Set `false` for an API-only Go process (no static console or same-origin gateway) / 关闭 Web 入口 |
| `GSM_WEB_PUBLIC_ORIGIN` | empty | Same value as deployment variable / TLS 外部 origin |
| `GSM_API_TOKEN` | empty | Same value as deployment variable / 可选令牌 |
| `GSM_GPRS_DNS` | `1.1.1.1` | Passed to first-volume initialization / 新卷 DNS |
| `TZ` | `Asia/Shanghai` | Same value as deployment variable / 项目时区 |
| `GSM_DATA_DIR` | YAML `data_dir` (`/data`) | Overrides the data directory when set / 覆盖数据目录 |
| `GSM_SYSLOG_SOCKET` | YAML `syslog_socket` (`/dev/log`) | Overrides native syslog socket path / 覆盖 syslog 套接字路径 |
| `UHD_IMAGES_DIR` | `/usr/share/uhd/images` | UHD FPGA/firmware image directory in the image / UHD 镜像目录 |

## 4. YAML reference (`/app/configs/app.yaml`) / YAML 配置

Defaults come from `configs/app.yaml.example` and Go defaults. Keys shown with
file/command paths are native tool locations inside the container; change them
only if you adapt the image intentionally.
默认值见 `configs/app.yaml.example` 与 Go 默认值；路径均为容器内原生工具位置。

| Key / 键 | Default / 默认 | Purpose / 用途 |
|---|---|---|
| `listen_addr` | `:8082` | Standalone API bind address (`GSM_LISTEN` overrides) / 独立 API 监听 |
| `web_enabled` | `true` | Serve embedded console and same-origin API (`GSM_WEB_ENABLED` overrides) / 是否启用 Web |
| `web_listen` | `:18082` | Web bind address (`GSM_WEB_LISTEN` overrides) / Web 监听 |
| `web_public_origin` | `""` | Exact external HTTPS origin for browser origin checks (`GSM_WEB_PUBLIC_ORIGIN` overrides) / 外部 HTTPS origin |
| `timezone` | `Asia/Shanghai` | IANA zone (`TZ` overrides) / 时区 |
| `data_dir` | `/data` | Persistent root for state, logs and archives (`GSM_DATA_DIR` overrides) / 数据根目录 |
| `conf_dir` | empty → `<data_dir>/conf` | Config directory when set / 配置目录 |
| `log_dir` | empty → `<data_dir>/log` | Log/CDR directory when set / 日志目录 |
| `openbts_bin` | `/OpenBTS/OpenBTS` | OpenBTS executable / OpenBTS 程序 |
| `transceiver_bin` | `transceiver` | UHD transceiver executable / 收发器 |
| `sipauthserve_bin` | `sipauthserve` | SIP authserve executable / SIP 鉴权服务 |
| `smqueue_bin` | `smqueue` | smqueue executable / 短信队列 |
| `asterisk_bin` | `asterisk` | Asterisk executable / Asterisk |
| `openbts_cli_bin` | `/OpenBTS/OpenBTSCLI` | OpenBTS CLI / 原生 CLI |
| `sqlite3_bin` | `sqlite3` | SQLite CLI / SQLite 工具 |
| `uhd_find_bin` | `uhd_find_devices` | Read-only UHD device probe / UHD 设备探测 |
| `iptables_bin` | `iptables` | iptables executable for managed NAT / NAT 规则工具 |
| `openbts_db_path` | `/etc/OpenBTS/OpenBTS.db` | Native OpenBTS SQLite database / 原生数据库 |
| `tmsi_table_path` | `/var/run/TMSITable.db` | Volatile TMSI table / 易失 TMSI 表 |
| `asterisk_db_path` | `/var/lib/asterisk/sqlite3dir/sqlite3.db` | Native Asterisk registry / 原生签约库 |
| `smqueue_log_name` | `smqueue.log` | smqueue observation log name / 短信队列日志名 |
| `openbts_log_name` | `openbts.log` | OpenBTS stdout/readiness log name / OpenBTS 启动日志名 |
| `syslog_socket` | `/dev/log` | Native syslog endpoint captured by Go (`GSM_SYSLOG_SOCKET` overrides) / 原生日志套接字 |
| `asterisk_cdr_path` | `/var/log/asterisk/cdr-csv/Master.csv` | Asterisk CDR CSV path mapped under `<data_dir>/log` / 话单路径 |
| `max_history_bytes` | `8388608` (8 MiB) | Bound for SMS/CDR reads, `65536..67108864` (64 KiB..64 MiB) / 历史读取上限 |

Native database paths are exposed to OpenBTS/Asterisk through the persistent
state copies under `/data/state/`. `tmsi_table_path` remains volatile on purpose.
原生数据库通过 `/data/state/` 持久化，TMSI 表刻意保持易失。

## 5. Ports and Compose overlays / 端口与编排

| Mode / 模式 | Command / 命令 | Published host ports / 宿主发布端口 |
|---|---|---|
| Default Web only / 默认仅 Web | `docker compose -f deploy/docker/docker-compose.yml up -d` | `${GSM_BIND_ADDRESS}:${GSM_WEB_PORT:-18082}` → `18082/tcp` |
| Web + standalone API / 双端口 | add `-f deploy/docker/docker-compose.api.yml` (or `GSM_EXPOSE_API=true` with deploy script) | above + `${GSM_BIND_ADDRESS}:${GSM_API_PORT:-8082}` → `8082/tcp` |
| Container internal only / 仅容器内部 | native services | OpenBTS/UHD interfaces and native SIP/RTP/CLI/TRX are not published / 原生端口全部保持内部 |

Never publish native SIP (`5060`, `5062`, `5063`, `5064`), CLI (`49300`), TRX
(`5700`) or RTP ranges (`16484–16581`, `20000–22000`). 禁止发布原生端口。

Related files / 相关文件：

- `deploy/docker/docker-compose.yml` — base service, container
  `gsmsystem-uhd4`, `restart: "no"`, `/dev/bus/usb`, external volume,
  healthcheck, bridge `gsm-bridge`.
- `deploy/docker/docker-compose.api.yml` — optional API port publish and
  `GSM_LISTEN: ":8082"`.
- `configs/app.yaml.example` — YAML template; no real secrets.
- `compat/`, `third_party/`, `firmware/uhd/` — native patches, pinned sources
  and firmware used by the image build; see [../firmware/uhd/README.md](../firmware/uhd/README.md).

## 6. Storage layout and permissions / 存储与权限

| Path / 路径 | Owner/mode / 权限 | Contents / 内容 |
|---|---|---|
| `/data/last_start.json` | app, `0600` | Last successful start profile, atomic write / 上次启动配置 |
| `/data/presets.json` | app, `0600` | Persistent v2 presets (five defaults on first init) / 持久预设 |
| `/data/state/OpenBTS/*.db` | app, restricted | Native OpenBTS databases / 原生数据库 |
| `/data/state/asterisk/sqlite3.db` | app, restricted | Native subscriber registry / 签约库 |
| `/data/log/smqueue.log`, `openbts-syslog.log`, `system.log` | app, `0600` | Go-captured native/system logs; 16 MiB + one `.1` / 轮转日志 |
| `/data/log/openbts.log` | app, `0600` | OpenBTS stdout; 16 MiB + one `.1` / OpenBTS 日志 |
| `/data/log/asterisk/cdr-csv/Master.csv` | app, restricted | Real CDR rows in UTC / 真实话单 |
| `/data/backups/` | operator | Optional pre-upgrade database backups / 升级前数据库备份 |
| `/var/run/TMSITable.db` | runtime | Volatile TMSI cache / 易失缓存 |

All files under `/data` live on the external `docker_gsm-data` volume. Deleting
or recreating that volume destroys business state. `/data` 位于外部卷，删除即丢失
业务数据。

## 7. Timezone, DNS and origin behavior / 时区、DNS 与 Origin

- `TZ` controls container display, Go/native logs and API timestamps; it never
  changes the host clock. CDR values are stored as UTC and converted for output.
  Changing `TZ` requires recreating the container; SMS windows are not relabeled
  retroactively.
  `TZ` 仅影响展示与解析，话单持久化仍为 UTC；修改后重建容器生效。
- `GSM_GPRS_DNS` seeds a new volume only. It must be an upstream IPv4 resolver
  reachable from the handset path, never a Docker loopback stub (`127.0.0.11`).
  Existing volumes preserve their native databases, including explicit GPRS
  disable or custom DNS. DNS is separate from container DNS.
  该 DNS 仅用于新卷且必须是手机可达的上游地址；旧卷设置不被覆盖。
- `GSM_WEB_PUBLIC_ORIGIN` is for a trusted TLS-terminating proxy. Set the exact
  HTTPS origin without path or credentials. Leave empty for direct LAN HTTP.
  Host/Origin checks are not a replacement for the token or network controls.
  仅可信 TLS 代理场景填写精确 origin；Host/Origin 校验不替代鉴权与访问控制。

## 8. Related references / 相关参考

- Change procedures and gates: [DEPLOY.md](DEPLOY.md)
- Console and API exposure rules: [WEB-CONSOLE.md](WEB-CONSOLE.md)
- API fields and validation: [API.md](API.md)
- Daily operations and evidence: [OPERATIONS.md](OPERATIONS.md)
- Troubleshooting: [TROUBLESHOOTING.md](TROUBLESHOOTING.md)
