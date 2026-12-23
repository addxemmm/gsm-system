# gsm-system 2.1

[English](README.md) | [简体中文](README.zh-CN.md)

![CI](https://github.com/addxemmm/gsm-system/actions/workflows/ci.yml/badge.svg)
[![Release](https://github.com/addxemmm/gsm-system/actions/workflows/release.yml/badge.svg)](https://github.com/addxemmm/gsm-system/actions/workflows/release.yml)
![License](https://img.shields.io/badge/license-MIT-green)
![Go](https://img.shields.io/badge/go-1.22%2B-blue)
![OpenBTS](https://img.shields.io/badge/OpenBTS-5.0-orange)

`gsm-system` is a Go control plane for a USRP B210 GSM laboratory system. One
versioned `/api/v1` REST API orchestrates OpenBTS 5.0, the transceiver,
sipauthserve, smqueue and Asterisk inside a single container with an embedded
bilingual Web console. Release 2.1 keeps only the standardized API and removes
the old root paths and project-owned Python management code.

> **Safety and scope:** Use only owned test SIMs and terminals in a
> shielded room or enclosure, on frequencies you are authorized to use. Keep a
> physical RF kill path and stop the cell before changing RF-sensitive settings.
> Never expose this privileged radio-management container directly to the Internet.

**Language:** Every split document carries a language switch at the top. The
documentation index is [docs/README.md](docs/README.md); quick start in
[docs/QUICKSTART.md](docs/QUICKSTART.md), detailed usage in
[docs/USAGE.md](docs/USAGE.md), troubleshooting in
[docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md).

## Contents

- [Release status](#release-status)
- [Features](#features)
- [Architecture](#architecture)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [Web console](#web-console)
- [API overview](#api-overview)
- [Common workflows](#common-workflows)
- [Data and persistence](#data-and-persistence)
- [Radio constraints](#radio-constraints)
- [Operations and verification](#operations-and-verification)
- [Troubleshooting](#troubleshooting)
- [Documentation](#documentation)
- [Contributing, security and license](#contributing-security-and-license)

## Release status

Release 2.1 keeps the `/api/v1` contract and the single image
`gsm-system:2.1`. Source traceability is recorded in OCI labels and the binary
revision rather than extra image tags. Tagged releases test and publish that one
image to [Docker Hub](https://hub.docker.com/r/addxemmm/gsm-system) and create
bilingual [GitHub Releases](https://github.com/addxemmm/gsm-system/releases).

- Default published entry: Web console and same-origin API on `http://HOST:18082`.
  The standalone API on `8082` is opt-in (`GSM_EXPOSE_API=true`).
- Compose uses `restart: "no"`; containers do not start on boot and cells are
  started explicitly through the API or console. No RF is emitted by deployment.
- Management-plane acceptance and RF/handset acceptance are recorded separately
  in [docs/RELEASE-2.1.md](docs/RELEASE-2.1.md). Process liveness and HTTP health
  never prove RF, attach, SMS delivery, voice quality or Internet access.

## Features

- **Single versioned API.** Go standard-library HTTP control plane with one
  `{"code","message","data","request_id"}` envelope, `X-Request-ID`,
  correct HTTP status codes and OpenAPI 3.0.
- **Embedded bilingual console.** Responsive Chinese/English Web UI ships inside
  the Go binary. No CDN, Node runtime or extra proxy service is required.
- **Explicit resources.** Cell lifecycle, editable user presets, configuration,
  saved profile, volatile connection observations, persistent subscribers and
  number binding, SMS, calls/CDR history, network NAT and health.
- **Native state preserved.** OpenBTS/Asterisk SQLite databases, CDR CSV and
  logs persist on the external `docker_gsm-data` volume; Go captures native
  syslog through `/dev/log`.
- **Operator safeguards.** Optional Bearer token, stopped-state mutation gates,
  idempotent start/stop/network operations, automatic NAT repair before every
  explicit cell start, bounded log rotation and strict validation.
- **Postman and contract tests.** OpenAPI, an organized Postman collection with
  read-only/start/mutation groups, and drift tests keeping code, docs,
  OpenAPI and collection aligned.

## Architecture

```text
Browser / Postman / API client
        │  Web 18082 (console + same-origin /api/v1)
        │  optional standalone API 8082 (GSM_EXPOSE_API=true)
        ▼
┌──────────────────────────── container gsmsystem-uhd4 ────────────────────────────┐
│ Go management binary (/usr/local/bin/gsm-system)                                │
│  embedded console → auth / request-id → /api/v1 handlers → cell manager         │
│                                             │                                   │
│        ┌────────────────────────────────────┴───────────────────────────────┐   │
│        ▼                                                                    ▼   │
│  OpenBTS 5.0 · transceiver · sipauthserve · smqueue · Asterisk     iptables NAT │
│        │ native SQLite databases / Master.csv / /data/log                       │
│        ▼                                                                        │
│  USB B210 (and BlackSDR-compatible FPGA)                                        │
└─────────────────────────────────────────────────────────────────────────────────┘
external volume: docker_gsm-data → /data
```

Native SIP/RTP/CLI/TRX ports (Asterisk SIP 5060, OpenBTS SIP 5062, RTP
16484–16581, smqueue 5063, sipauthserve 5064, OpenBTS CLI 49300, TRX 5700,
Asterisk RTP 20000–22000) stay inside the container and are never published.
See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for details.

## Requirements

| Component | Requirement |
|---|---|
| SDR host | Ubuntu 22.04 x86_64; development machines only edit, test and push |
| Docker | Docker Engine + Compose v2; operator can run Docker without interactive sudo |
| SDR hardware | USB3-connected USRP B210 (genuine or compatible board with matching FPGA); adequate power |
| Antenna | Suitable dual-band antenna connected to TX/RX and RX2 |
| SIM | Dedicated test SIMs provisioned externally (2.1 has no SIM-writer API) |
| Data volume | External `docker_gsm-data` created before deployment |
| Host ports | `18082` free; `8082` free only when standalone API enabled |
| Vendor sources | Pinned `third_party/` cache prepared with `scripts/prefetch_vendor.sh` on the server |
| Development | Go 1.22+ (match `go.mod`), Node only for optional JS tests, PowerShell optional |

## Quick start

Run Docker, SDR and RF commands **only on the SDR host**. Replace `HOST` with
the server address and never commit real tokens, IMSIs, keys or host data.

### 1. Configure environment

```bash
cd ~/gsm-system
cp .env.example .env
# Edit .env privately: leave GSM_API_TOKEN= empty to disable auth, or set a
# random token to require Authorization: Bearer TOKEN on both entry points.
```

See [docs/CONFIGURATION.md](docs/CONFIGURATION.md) for every variable and file.

### 2. Deploy without transmitting

```bash
docker volume inspect docker_gsm-data >/dev/null || docker volume create docker_gsm-data
./scripts/prefetch_vendor.sh                 # first build
./scripts/deploy_to_ubuntu.sh --project-name gsm-system-live
docker exec gsmsystem-uhd4 /usr/local/bin/gsm-system --healthcheck
```

The deploy script applies revision, HTTP and state-aware health gates, then
cleans obsolete GSM objects and unused build cache without deleting the data
volume or LTE objects.

A prebuilt Docker Hub image can be exercised with
`GSM_IMAGE=addxemmm/gsm-system:2.1`, pinned `GSM_VERSION`/`GSM_REVISION` and
`--skip-build --skip-cleanup`; read [docs/DEPLOY.md](docs/DEPLOY.md) first.

### 3. Inspect and start explicitly

```bash
BASE=http://127.0.0.1:18082/api/v1
curl -fsS "$BASE/health"; echo
curl -fsS "$BASE/cell"; echo
curl -fsS "$BASE/presets"; echo

# Start default preset "0" after verifying its band/channel is permitted:
curl -fsS -X POST "$BASE/cell" -H 'Content-Type: application/json' \
  -d '{"preset_id":"0"}'
```

Open `http://HOST:18082` for the Web console. If `GSM_API_TOKEN` is configured,
enter the token in the console (`配置访问令牌`) or add
`Authorization: Bearer TOKEN` to API requests; it is kept in page memory only.

### 4. Stop and after reboot

```bash
curl -fsS -X DELETE "$BASE/cell"; echo    # idempotent
```

After a host or Docker reboot, start the container manually with
`docker start gsmsystem-uhd4`, inspect state, then explicitly start a cell.

## Configuration

Common root `.env` values (see [docs/CONFIGURATION.md](docs/CONFIGURATION.md) for
the full reference):

| Variable | Default | Purpose |
|---|---|---|
| `GSM_API_TOKEN` | empty | Empty disables Bearer auth; nonempty enables it on Web and API |
| `GSM_BIND_ADDRESS` | `0.0.0.0` | Host bind address for published ports; prefer the LAN address |
| `GSM_WEB_PORT` | `18082` | Published Web console port |
| `GSM_EXPOSE_API` | `false` | Deployment-script switch also publishing standalone API |
| `GSM_API_PORT` | `8082` | Standalone API host port when exposed |
| `GSM_WEB_PUBLIC_ORIGIN` | empty | Exact external HTTPS origin behind a trusted TLS proxy |
| `TZ` | `Asia/Shanghai` | Container, native log and API display timezone; CDR storage stays UTC |
| `GSM_GPRS_DNS` | `1.1.1.1` | DNS seeded into a **new** volume for handset PCO |
| `GSM_BRIDGE_SUBNET` | `172.31.240.0/24` | Dedicated bridge subnet; must not overlap host/LAN/LTE/GPRS routes |

`GSM_EXPOSE_API` is interpreted by the deployment script, not native Compose
syntax; direct `docker compose` users must add
`deploy/docker/docker-compose.api.yml` explicitly.

## Web console

The console is served at `http://HOST:18082` with Chinese/English switching and
covers: dashboard and process topology; cell control by preset, complete custom
profile or saved profile; preset CRUD; observed connections versus persistent
subscribers and number binding; SMS submission and current-start observations;
active calls and CDR history; network NAT inspection/application; and a field
guide. It never starts RF by opening a page or polling. See
[docs/USAGE.md](docs/USAGE.md) for the full walkthrough and
[docs/WEB-CONSOLE.md](docs/WEB-CONSOLE.md) for the deployment/console contract.

## API overview

Base URL: `http://HOST:18082/api/v1` (same-origin through Web) or
`http://HOST:8082/api/v1` when the standalone API is exposed. Every response
uses `{"code":0,"message":"ok","data":{},"request_id":"..."}` with `X-Request-ID`;
`code=0` includes HTTP `202`.

| Resource | Methods | Purpose |
|---|---|---|
| `/health` | `GET` | Control-plane health and process state |
| `/cell` | `GET POST DELETE` | Status, explicit start (preset/custom/saved), idempotent stop |
| `/presets`, `/presets/{id}` | `GET POST PUT DELETE` | Editable cell presets |
| `/config` | `GET PATCH` | Read native config; patch allowlisted RF/identity keys while stopped |
| `/profile` | `GET` | Saved last-start profile |
| `/connections` | `GET` | Volatile registration/TMSI observations, not online status |
| `/subscribers`, `/subscribers/{imsi}` | `GET` | Persistent provisioned subscribers |
| `/subscribers/{imsi}/number` | `PUT DELETE` | Bind or unbind a number transactionally |
| `/sms` | `GET POST` | Current-start observations; ASCII submission (HTTP 202) |
| `/calls`, `/calls/history` | `GET` | Active Asterisk channels and real CSV CDR |
| `/network` | `GET PUT` | Inspect/apply managed MASQUERADE rule (PUT stopped-only) |

Full contract: [docs/API.md](docs/API.md), [OpenAPI](docs/api/openapi.yaml),
[Postman collection](postman/gsm-system.postman_collection.json) and
[environment example](postman/gsm-system.postman_environment.example.json)
(usage notes in [postman/README.md](postman/README.md)).

## Common workflows

- **Start with a preset:** `POST /cell {"preset_id":"0"}` after verifying that
  the preset's band/channel is legal and suitable. Prompt: may take up to ~90 s.
- **Start with custom parameters:** submit all nine fields
  (`arfcns`, `c0`, `band`, `mcc`, `mnc`, `lac`, `ci`, `short_name`, `network`);
  partial custom bodies are rejected with `422`.
- **Reuse saved profile:** `POST /cell {}` succeeds only when a complete valid
  `/data/last_start.json` already exists.
- **Bind a test number:** `PUT /subscribers/IMSI/number {"number":"NUMBER"}`.
  Reserved service codes (`101`, `411`, `111`, `112`, `911`, `2600`, `2602`) are
  rejected. Check `tmsi_projection` separately from the persistent commit.
- **Send SMS:** `POST /sms {"imsi":"IMSI","sender":"NUMBER","text":"hello"}`
  returns `202 submitted`; only safe ASCII in the GSM default basic alphabet up
  to 159 bytes is accepted. `202` means submitted, never delivered.
- **Read received SMS:** `GET /sms` returns patched smqueue observations for the
  current cell start with `scope=current_start`; BMP UCS-2 Chinese may be
  decoded, unsupported or malformed text stays `null`, segments are not joined.
- **Test voice:** dial `2600` (echo, 60 s cap, `#` exits) and `2602` (test tone,
  30 s cap) before peer calls; historical CDR comes from
  `/data/log/asterisk/cdr-csv/Master.csv`.
- **Network:** `GET /network?iface=eth0` inspects the managed rule; stopped-state
  `PUT /network {"iface":"eth0"}` applies it idempotently. Every explicit start
  also repairs a missing rule before radio launch.

Detailed operator steps and interpretations: [docs/USAGE.md](docs/USAGE.md),
[docs/OPERATIONS.md](docs/OPERATIONS.md), [docs/SIM.md](docs/SIM.md),
[docs/SMS-UNICODE.md](docs/SMS-UNICODE.md), [docs/VOICE-DIAGNOSTICS.md](docs/VOICE-DIAGNOSTICS.md)
and [docs/GPRS-RECOVERY.md](docs/GPRS-RECOVERY.md).

## Data and persistence

| Data | Location | Persistence |
|---|---|---|
| Last start profile | `/data/last_start.json` | Atomic write, `0600` |
| User and default presets | `/data/presets.json` | Persistent v2, five defaults on first init |
| OpenBTS databases | `/data/state/OpenBTS/` | External volume `docker_gsm-data` |
| Asterisk registry | `/data/state/asterisk/sqlite3.db` | Persistent |
| Volatile TMSI table | `/var/run/TMSITable.db` | Volatile |
| Logs | `/data/log/` | Persistent, 16 MiB rotation with one `.1` |
| Asterisk CDR | `/data/log/asterisk/cdr-csv/Master.csv` | Stored UTC, displayed in `TZ` |

Never run `docker compose down -v` on the GSM project and never delete the
external volume. Back up and restore databases using SQLite `.backup` and
`PRAGMA quick_check`; see [docs/DEPLOY.md](docs/DEPLOY.md).

## Radio constraints

- `arfcns` is exactly `"1"`.
- GSM 900: `c0` is `0..124` or `975..1023`; DCS 1800: `c0` is `512..885`.
- `lac` is `1..65279`; `ci` is `0..65535`.
- `mcc` is 3 digits; `mnc` is 2 or 3 digits; fields are strings.
- `network` names the interface inside the container; under the default Compose
  bridge it is `eth0`, not a host NIC.
- Five editable defaults (`"0"`–`"4"`) exist on a new volume:
  `addx` (`1800/540/001/01`), two `ChinaMobile` (`900/55` and `1800/540`, both
  `460/00`), and two `ChinaUnicom` (`900/70` and `1800/668`, both `460/01`).

## Operations and verification

Development-machine checks:

```bash
go test ./...
go vet ./...
$env:GOOS="linux"; $env:GOARCH="amd64"
go build -o bin/gsm-system-linux-amd64 ./cmd/server
Remove-Item Env:\GOOS; Remove-Item Env:\GOARCH
```

Server image and contract checks:

```bash
sh scripts/tests/test_build_contract.sh
for suite in test_image test_callerid_image test_sms_image test_presets_image; do
  sh "scripts/tests/${suite}.sh" gsm-system:2.1 || exit 1
done
```

Never treat `ready=true` or HTTP health as RF acceptance. Verify in layers:
control-plane health → managed processes → volatile observations versus
persistent subscribers → test-number echo/tone → SMS in both directions with
independent handset reception → calls/CDR → packet data/DNS/Internet.
See [docs/OPERATIONS.md](docs/OPERATIONS.md) and
[docs/DEPLOY.md](docs/DEPLOY.md) for details.

## Troubleshooting

| Symptom | First check |
|---|---|
| Console or API unreachable | `docker ps -a`, `docker logs --tail 150 gsmsystem-uhd4`, host port `18082` and `GSM_BIND_ADDRESS` |
| `40101` | Provide the configured `token` / Bearer header, or leave server token empty |
| `40901` | Stop the cell before config/network/subscriber mutations or repeated start |
| `41201` | Check `sms_ready` / `voice_ready` / native process readiness |
| `42201` | Read `data.errors`; verify ranges, IMSI, number, SMS alphabet, interface |
| `50301` | Inspect native dependency, SDR ownership and stopped-state NAT |
| `--healthcheck` nonzero | Collect logs; `transitioning`/`degraded` are intentionally unhealthy |
| `ip:null` on connections | Not proof of NAT failure; check GPRS/PDP separately |
| SMS accepted but not received | `202` is not delivery; inspect smqueue log and handset |
| No CDR history | Verify CDR module, `Master.csv` path and completed calls |

Full symptom matrix, log locations and safe recovery:
[docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) and
[docs/OPERATIONS.md](docs/OPERATIONS.md).

## Documentation

Complete index: [docs/README.md](docs/README.md).

| Entry | What it covers |
|---|---|
| [QUICKSTART](docs/QUICKSTART.md) | Deploy, inspect, start one legal test cell, SMS/voice/network/stop |
| [USAGE](docs/USAGE.md) | Step-by-step console and API usage, workflows, result interpretation |
| [OPERATIONS](docs/OPERATIONS.md) | Daily order, status semantics, evidence collection, release checklist |
| [CONFIGURATION](docs/CONFIGURATION.md) | Every env variable, YAML key, compose overlay, storage path |
| [ARCHITECTURE](docs/ARCHITECTURE.md) | Components, process lifecycle, ports, data flow, security boundary |
| [TROUBLESHOOTING](docs/TROUBLESHOOTING.md) | Symptoms → checks → safe actions; FAQ |
| [DEPLOY](docs/DEPLOY.md) | Deployment gates, upgrades, backups, cleanup, recovery |
| [WEB-CONSOLE](docs/WEB-CONSOLE.md) | Console listeners, ports, origin/TLS, token handling |
| [API](docs/API.md) · [OpenAPI](docs/api/openapi.yaml) · [Postman](postman/README.md) | Exact API contract and client usage |
| [RULES](docs/RULES.md) | State locations, idempotency, restrictions and change discipline |
| [SIM](docs/SIM.md) | Subscriber/number state model and registration evidence |
| [SMS-UNICODE](docs/SMS-UNICODE.md) · [VOICE-DIAGNOSTICS](docs/VOICE-DIAGNOSTICS.md) | Chinese SMS decoding; 2600/2602 voice diagnostics |
| [GPRS-RECOVERY](docs/GPRS-RECOVERY.md) · [UHD-RX-RECOVERY](docs/UHD-RX-RECOVERY.md) | GPRS identity/NAT notes; bounded UHD receive recovery |
| [SDR](docs/SDR.md) · [firmware/uhd](firmware/uhd/README.md) | Supported radios, constraints and firmware |
| [MIGRATION](docs/MIGRATION.md) · [RELEASING](docs/RELEASING.md) | Old-to-new mapping and release automation |
| [RELEASE-2.1](docs/RELEASE-2.1.md) · [releases/2.1.0](docs/releases/2.1.0.md) | Dated acceptance records and limits |
| [THIRD-PARTY](docs/THIRD-PARTY.md) · [LICENSE](LICENSE) | Third-party terms and project license |

## Contributing, security and license

- Contribution workflow, checks and documentation sync rules:
  [CONTRIBUTING.md](CONTRIBUTING.md); local dev details in [AGENTS.md](AGENTS.md).
- Vulnerability reports, threat model and secret handling: [SECURITY.md](SECURITY.md).
- Project-owned code is MIT ([LICENSE](LICENSE)); bundled native components and
  firmware retain their own terms — see [docs/THIRD-PARTY.md](docs/THIRD-PARTY.md).

Use only where local spectrum rules and lab authorization permit. The authors
accept no liability for unauthorized transmission or data loss.
