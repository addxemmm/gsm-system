# gsm-system 2.1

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

`gsm-system` 是 USRP B210 GSM 实验系统的 Go 管理面，通过单一版本化
`/api/v1` REST API 编排 OpenBTS 5.0、transceiver、sipauthserve、smqueue 与
Asterisk，并与内嵌中英双语 Web 控制台运行在同一容器。2.1 只保留规范化 API，
移除了旧根路径手工接口与自研 Python 管理代码。

> **Safety and scope / 使用范围：** Use only owned test SIMs and terminals in a
> shielded room or enclosure, on frequencies you are authorized to use. Keep a
> physical RF kill path and stop the cell before changing RF-sensitive settings.
> Never expose this privileged radio-management container directly to the Internet.
> 仅限自有测试 SIM、自有终端，在屏蔽室或屏蔽箱内并使用获授权频点；保留硬件断
> 射频手段，修改射频相关配置前先停止小区；禁止把具有射频管理权限的容器直接暴露公网。

**中文导航 / Chinese:** 本文档采用逐段中英双语（英文原句后附中文说明）。完整文档
入口见 [docs/README.md](docs/README.md)；快速开始见
[docs/QUICKSTART.md](docs/QUICKSTART.md)，详细使用说明见
[docs/USAGE.md](docs/USAGE.md)，排障见
[docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md)。

## Contents / 目录

- [Release status / 版本状态](#release-status--版本状态)
- [Features / 主要特性](#features--主要特性)
- [Architecture / 架构](#architecture--架构)
- [Requirements / 环境要求](#requirements--环境要求)
- [Quick start / 快速开始](#quick-start--快速开始)
- [Configuration / 配置](#configuration--配置)
- [Web console / Web 控制台](#web-console--web-控制台)
- [API overview / API 概览](#api-overview--api-概览)
- [Common workflows / 常用操作](#common-workflows--常用操作)
- [Data and persistence / 数据与持久化](#data-and-persistence--数据与持久化)
- [Radio constraints / 射频参数约束](#radio-constraints--射频参数约束)
- [Operations and verification / 运维与验收](#operations-and-verification--运维与验收)
- [Troubleshooting / 故障排查](#troubleshooting--故障排查)
- [Documentation / 文档索引](#documentation--文档索引)
- [Contributing, security and license / 参与、安全与许可](#contributing-security-and-license--参与安全与许可)

## Release status / 版本状态

Release 2.1 keeps the `/api/v1` contract and the single image
`gsm-system:2.1`. Source traceability is recorded in OCI labels and the binary
revision rather than extra image tags. Tagged releases test and publish that one
image to [Docker Hub](https://hub.docker.com/r/addxemmm/gsm-system) and create
bilingual [GitHub Releases](https://github.com/addxemmm/gsm-system/releases).
2.1 保留 `/api/v1` 契约与唯一镜像 `gsm-system:2.1`，源码版本记录在 OCI 标签与二进制
revision 中，不额外维护提交标签；版本标签触发测试、镜像发布与双语 Release。

- Default published entry: Web console and same-origin API on `http://HOST:18082`.
  The standalone API on `8082` is opt-in (`GSM_EXPOSE_API=true`).
  默认仅发布 Web 18082（同源 API）；独立 API 8082 需显式开启。
- Compose uses `restart: "no"`; containers do not start on boot and cells are
  started explicitly through the API or console. No RF is emitted by deployment.
  容器不开机自启，部署不发射射频，小区必须显式启动。
- Management-plane acceptance and RF/handset acceptance are recorded separately
  in [docs/RELEASE-2.1.md](docs/RELEASE-2.1.md). Process liveness and HTTP health
  never prove RF, attach, SMS delivery, voice quality or Internet access.
  管理面验收与真机/射频验收分别记录；进程存活与 HTTP 健康不等于射频、入网、短信
  送达、语音质量或上网成功。

## Features / 主要特性

- **Single versioned API.** Go standard-library HTTP control plane with one
  `{"code","message","data","request_id"}` envelope, `X-Request-ID`,
  correct HTTP status codes and OpenAPI 3.0.
  单一版本化 API：Go 标准库实现，统一响应包络与请求 ID、明确 HTTP 状态码并
  提供 OpenAPI 3.0。
- **Embedded bilingual console.** Responsive Chinese/English Web UI ships inside
  the Go binary. No CDN, Node runtime or extra proxy service is required.
  内嵌中英双语控制台：响应式界面随 Go 二进制发布，无 CDN、Node 或额外代理。
- **Explicit resources.** Cell lifecycle, editable user presets, configuration,
  saved profile, volatile connection observations, persistent subscribers and
  number binding, SMS, calls/CDR history, network NAT and health.
  显式资源模型：小区生命周期、可编辑预设、配置、存档、易失连接观察、持久签约与
  号码绑定、短信、通话/CDR、网络 NAT 与健康。
- **Native state preserved.** OpenBTS/Asterisk SQLite databases, CDR CSV and
  logs persist on the external `docker_gsm-data` volume; Go captures native
  syslog through `/dev/log`.
  保留原生状态：OpenBTS/Asterisk 数据库、CDR CSV 与日志持久化在外部
  `docker_gsm-data` 卷；Go 通过 `/dev/log` 采集原生日志。
- **Operator safeguards.** Optional Bearer token, stopped-state mutation gates,
  idempotent start/stop/network operations, automatic NAT repair before every
  explicit cell start, bounded log rotation and strict validation.
  运维保护：可选 Bearer 令牌、写操作需停止小区、启停与网络幂等、显式启动前自动
  补齐 NAT、受限日志轮转与严格参数校验。
- **Postman and contract tests.** OpenAPI, an organized Postman collection with
  read-only/start/mutation groups, and drift tests keeping code, docs,
  OpenAPI and collection aligned.
  提供 OpenAPI、按只读/启动/写操作分组的 Postman 集合及契约防漂移测试。

## Architecture / 架构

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
原生端口全部保留在容器内部，不向宿主机发布；管理面只发布 Web 18082，或显式
开放独立 API 8082。详见 [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)。

## Requirements / 环境要求

| Component / 组件 | Requirement / 要求 |
|---|---|
| SDR host / SDR 服务器 | Ubuntu 22.04 x86_64; development machines only edit, test and push / 开发机只编辑、测试与推送 |
| Docker | Docker Engine + Compose v2; operator can run Docker without interactive sudo / 操作者可免交互执行 Docker |
| SDR hardware / 射频硬件 | USB3-connected USRP B210 (genuine or compatible board with matching FPGA); adequate power / USB3 B210（正版或匹配 FPGA 的兼容板）与稳定供电 |
| Antenna / 天线 | Suitable dual-band antenna connected to TX/RX and RX2 / 接 TX/RX 与 RX2 的合适天线 |
| SIM / 测试卡 | Dedicated test SIMs provisioned externally (2.1 has no SIM-writer API) / 独立测试 SIM，2.1 不提供写卡接口 |
| Data volume / 数据卷 | External `docker_gsm-data` created before deployment / 部署前创建外部卷 |
| Host ports / 宿主端口 | `18082` free; `8082` free only when standalone API enabled / 18082 空闲；启用独立 API 时 8082 空闲 |
| Vendor sources / 上游源码 | Pinned `third_party/` cache prepared with `scripts/prefetch_vendor.sh` on the server / 首次在服务器执行预取脚本 |
| Development / 开发 | Go 1.22+ (match `go.mod`), Node only for optional JS tests, PowerShell optional / Go 1.22+，Node 仅用于可选 JS 测试 |

## Quick start / 快速开始

Run Docker, SDR and RF commands **only on the SDR host**. Replace `HOST` with
the server address and never commit real tokens, IMSIs, keys or host data.
Docker、SDR 与射频命令仅在 SDR 服务器执行；替换占位符，不提交真实令牌、IMSI、
密钥或现网数据。

### 1. Configure environment / 配置环境变量

```bash
cd ~/gsm-system
cp .env.example .env
# Edit .env privately: leave GSM_API_TOKEN= empty to disable auth, or set a
# random token to require Authorization: Bearer TOKEN on both entry points.
# 按需编辑 .env：令牌留空关闭鉴权，非空启用双入口 Bearer 鉴权。
```

See [docs/CONFIGURATION.md](docs/CONFIGURATION.md) for every variable and file.

### 2. Deploy without transmitting / 部署但不发射

```bash
docker volume inspect docker_gsm-data >/dev/null || docker volume create docker_gsm-data
./scripts/prefetch_vendor.sh                 # first build / 首次构建执行
./scripts/deploy_to_ubuntu.sh --project-name gsm-system-live
docker exec gsmsystem-uhd4 /usr/local/bin/gsm-system --healthcheck
```

The deploy script applies revision, HTTP and state-aware health gates, then
cleans obsolete GSM objects and unused build cache without deleting the data
volume or LTE objects. 部署脚本执行版本、HTTP 与状态探针门禁后才做限定清理，不影响
数据卷与 LTE 对象。

A prebuilt Docker Hub image can be exercised with
`GSM_IMAGE=addxemmm/gsm-system:2.1`, pinned `GSM_VERSION`/`GSM_REVISION` and
`--skip-build --skip-cleanup`; read [docs/DEPLOY.md](docs/DEPLOY.md) first.
使用 Hub 预构建镜像前先阅读部署文档并显式固定版本、revision 与清理边界。

### 3. Inspect and start explicitly / 检查后显式启动

```bash
BASE=http://127.0.0.1:18082/api/v1
curl -fsS "$BASE/health"; echo
curl -fsS "$BASE/cell"; echo
curl -fsS "$BASE/presets"; echo

# Start default preset "0" after verifying its band/channel is permitted:
# 确认频段/信道合法后按默认预设 "0" 启动：
curl -fsS -X POST "$BASE/cell" -H 'Content-Type: application/json' \
  -d '{"preset_id":"0"}'
```

Open `http://HOST:18082` for the Web console. If `GSM_API_TOKEN` is configured,
enter the token in the console (`配置访问令牌`) or add
`Authorization: Bearer TOKEN` to API requests; it is kept in page memory only.
打开 `http://HOST:18082` 使用控制台；配置了令牌时在页面输入或为 API 添加
`Authorization: Bearer TOKEN`，浏览器只在当前页面内存保存令牌。

### 4. Stop and after reboot / 停止与重启后

```bash
curl -fsS -X DELETE "$BASE/cell"; echo    # idempotent / 幂等
```

After a host or Docker reboot, start the container manually with
`docker start gsmsystem-uhd4`, inspect state, then explicitly start a cell.
主机或 Docker 重启后需手动 `docker start gsmsystem-uhd4`，检查状态后再显式启动小区。

## Configuration / 配置

Common root `.env` values (see [docs/CONFIGURATION.md](docs/CONFIGURATION.md) for
the full reference):

| Variable / 变量 | Default / 默认 | Purpose / 用途 |
|---|---|---|
| `GSM_API_TOKEN` | empty / 空 | Empty disables Bearer auth; nonempty enables it on Web and API / 留空关闭鉴权，非空启用 |
| `GSM_BIND_ADDRESS` | `0.0.0.0` | Host bind address for published ports; prefer the LAN address / 发布端口绑定地址，建议填 LAN 地址 |
| `GSM_WEB_PORT` | `18082` | Published Web console port / Web 宿主端口 |
| `GSM_EXPOSE_API` | `false` | Deployment-script switch also publishing standalone API / 部署脚本同时开放独立 API 的开关 |
| `GSM_API_PORT` | `8082` | Standalone API host port when exposed / 开放后的独立 API 宿主端口 |
| `GSM_WEB_PUBLIC_ORIGIN` | empty / 空 | Exact external HTTPS origin behind a trusted TLS proxy / 可信 TLS 代理后的精确 origin |
| `TZ` | `Asia/Shanghai` | Container, native log and API display timezone; CDR storage stays UTC / 展示时区，话单仍存 UTC |
| `GSM_GPRS_DNS` | `1.1.1.1` | DNS seeded into a **new** volume for handset PCO / 仅新卷初始化使用的上游 DNS |
| `GSM_BRIDGE_SUBNET` | `172.31.240.0/24` | Dedicated bridge subnet; must not overlap host/LAN/LTE/GPRS routes / 独立 bridge，不得与其它网段重叠 |

`GSM_EXPOSE_API` is interpreted by the deployment script, not native Compose
syntax; direct `docker compose` users must add
`deploy/docker/docker-compose.api.yml` explicitly. 直接调用 Compose 时必须自行
合并 API overlay。

## Web console / Web 控制台

The console is served at `http://HOST:18082` with Chinese/English switching and
covers: dashboard and process topology; cell control by preset, complete custom
profile or saved profile; preset CRUD; observed connections versus persistent
subscribers and number binding; SMS submission and current-start observations;
active calls and CDR history; network NAT inspection/application; and a field
guide. It never starts RF by opening a page or polling. See
[docs/USAGE.md](docs/USAGE.md) for the full walkthrough and
[docs/WEB-CONSOLE.md](docs/WEB-CONSOLE.md) for the deployment/console contract.

控制台默认中文并支持英文切换，包含仪表盘、小区控制、预设管理、连接与签约、短信、
通话、网络与帮助；打开页面或轮询不会启动射频。完整操作步骤见使用手册。

## API overview / API 概览

Base URL: `http://HOST:18082/api/v1` (same-origin through Web) or
`http://HOST:8082/api/v1` when the standalone API is exposed. Every response
uses `{"code":0,"message":"ok","data":{},"request_id":"..."}` with `X-Request-ID`;
`code=0` includes HTTP `202`. 基地址默认走 Web 同源，独立 API 需显式开放；
所有响应统一包络与请求 ID。

| Resource / 资源 | Methods / 方法 | Purpose / 用途 |
|---|---|---|
| `/health` | `GET` | Control-plane health and process state / 管理面健康与进程状态 |
| `/cell` | `GET POST DELETE` | Status, explicit start (preset/custom/saved), idempotent stop / 状态、显式启动与幂等停止 |
| `/presets`, `/presets/{id}` | `GET POST PUT DELETE` | Editable cell presets / 可编辑小区预设 |
| `/config` | `GET PATCH` | Read native config; patch allowlisted RF/identity keys while stopped / 读原生配置，停止态修改指定键 |
| `/profile` | `GET` | Saved last-start profile / 上次启动存档 |
| `/connections` | `GET` | Volatile registration/TMSI observations, not online status / 易失注册观察，非在线判定 |
| `/subscribers`, `/subscribers/{imsi}` | `GET` | Persistent provisioned subscribers / 持久签约 |
| `/subscribers/{imsi}/number` | `PUT DELETE` | Bind or unbind a number transactionally / 事务式绑定/解绑号码 |
| `/sms` | `GET POST` | Current-start observations; ASCII submission (HTTP 202) / 本轮接收观察与安全 ASCII 提交 |
| `/calls`, `/calls/history` | `GET` | Active Asterisk channels and real CSV CDR / 活动通道与真实 CDR |
| `/network` | `GET PUT` | Inspect/apply managed MASQUERADE rule (PUT stopped-only) / 查询/应用托管 NAT 规则 |

Full contract: [docs/API.md](docs/API.md), [OpenAPI](docs/api/openapi.yaml),
[Postman collection](postman/gsm-system.postman_collection.json) and
[environment example](postman/gsm-system.postman_environment.example.json)
(usage notes in [postman/README.md](postman/README.md)).
完整契约以 API 文档、OpenAPI 与 Postman 使用说明为准。

## Common workflows / 常用操作

- **Start with a preset:** `POST /cell {"preset_id":"0"}` after verifying that
  the preset's band/channel is legal and suitable. Prompt: may take up to ~90 s.
  按预设启动：确认合法频段后提交预设 ID，启动最长等待约 90 秒。
- **Start with custom parameters:** submit all nine fields
  (`arfcns`, `c0`, `band`, `mcc`, `mnc`, `lac`, `ci`, `short_name`, `network`);
  partial custom bodies are rejected with `422`.
  自定义启动必须一次提交完整九个字段，部分参数会被拒绝。
- **Reuse saved profile:** `POST /cell {}` succeeds only when a complete valid
  `/data/last_start.json` already exists.
  复用存档仅在已保存完整有效配置时成功。
- **Bind a test number:** `PUT /subscribers/IMSI/number {"number":"NUMBER"}`.
  Reserved service codes (`101`, `411`, `111`, `112`, `911`, `2600`, `2602`) are
  rejected. Check `tmsi_projection` separately from the persistent commit.
  绑定测试号码时保留服务短码不可绑定；TMSI 投影与持久提交分开判断。
- **Send SMS:** `POST /sms {"imsi":"IMSI","sender":"NUMBER","text":"hello"}`
  returns `202 submitted`; only safe ASCII in the GSM default basic alphabet up
  to 159 bytes is accepted. `202` means submitted, never delivered.
  短信提交仅安全 ASCII（最多 159 字节），`202` 仅表示提交。
- **Read received SMS:** `GET /sms` returns patched smqueue observations for the
  current cell start with `scope=current_start`; BMP UCS-2 Chinese may be
  decoded, unsupported or malformed text stays `null`, segments are not joined.
  `GET /sms` 只覆盖本次小区启动的观察窗口，可解析 BMP UCS-2 中文，不重组长短信。
- **Test voice:** dial `2600` (echo, 60 s cap, `#` exits) and `2602` (test tone,
  30 s cap) before peer calls; historical CDR comes from
  `/data/log/asterisk/cdr-csv/Master.csv`.
  语音先拨测试短码再互拨，话单来自真实 CDR 文件。
- **Network:** `GET /network?iface=eth0` inspects the managed rule; stopped-state
  `PUT /network {"iface":"eth0"}` applies it idempotently. Every explicit start
  also repairs a missing rule before radio launch.
  网络查询/应用 NAT 幂等，每次显式启动前自动补齐缺失规则。

Detailed operator steps and interpretations: [docs/USAGE.md](docs/USAGE.md),
[docs/OPERATIONS.md](docs/OPERATIONS.md), [docs/SIM.md](docs/SIM.md),
[docs/SMS-UNICODE.md](docs/SMS-UNICODE.md), [docs/VOICE-DIAGNOSTICS.md](docs/VOICE-DIAGNOSTICS.md)
and [docs/GPRS-RECOVERY.md](docs/GPRS-RECOVERY.md).

## Data and persistence / 数据与持久化

| Data / 数据 | Location / 位置 | Persistence / 持久性 |
|---|---|---|
| Last start profile / 上次小区参数 | `/data/last_start.json` | Atomic write, `0600` / 原子写入 |
| User and default presets / 用户与默认预设 | `/data/presets.json` | Persistent v2, five defaults on first init / 首次初始化五套默认预设 |
| OpenBTS databases / OpenBTS 数据库 | `/data/state/OpenBTS/` | External volume `docker_gsm-data` / 外部卷 |
| Asterisk registry / Asterisk 签约库 | `/data/state/asterisk/sqlite3.db` | Persistent / 持久 |
| Volatile TMSI table / 当前 TMSI 表 | `/var/run/TMSITable.db` | Volatile / 易失 |
| Logs / 日志 | `/data/log/` | Persistent, 16 MiB rotation with one `.1` / 持久并轮转 |
| Asterisk CDR / 话单 | `/data/log/asterisk/cdr-csv/Master.csv` | Stored UTC, displayed in `TZ` / 以 UTC 存储 |

Never run `docker compose down -v` on the GSM project and never delete the
external volume. Back up and restore databases using SQLite `.backup` and
`PRAGMA quick_check`; see [docs/DEPLOY.md](docs/DEPLOY.md).
禁止对 GSM 项目执行 `down -v` 或删除外部业务卷；备份恢复使用 SQLite 在线备份并校验。

## Radio constraints / 射频参数约束

- `arfcns` is exactly `"1"` / 固定单载频。
- GSM 900: `c0` is `0..124` or `975..1023`; DCS 1800: `c0` is `512..885`.
- `lac` is `1..65279`; `ci` is `0..65535`.
- `mcc` is 3 digits; `mnc` is 2 or 3 digits; fields are strings.
- `network` names the interface inside the container; under the default Compose
  bridge it is `eth0`, not a host NIC.
- Five editable defaults (`"0"`–`"4"`) exist on a new volume:
  `addx` (`1800/540/001/01`), two `ChinaMobile` (`900/55` and `1800/540`, both
  `460/00`), and two `ChinaUnicom` (`900/70` and `1800/668`, both `460/01`).
  新卷包含五套可编辑默认预设；启动前仍须确认频段/信道合法。

## Operations and verification / 运维与验收

Development-machine checks / 开发机检查：

```bash
go test ./...
go vet ./...
$env:GOOS="linux"; $env:GOARCH="amd64"
go build -o bin/gsm-system-linux-amd64 ./cmd/server
Remove-Item Env:\GOOS; Remove-Item Env:\GOARCH
```

Server image and contract checks / 服务器镜像与契约检查：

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
`ready` 与 HTTP 健康不证明射频或真机；按管理面、进程、观察/签约、测试短码、短信
送达、通话话单与分组数据分层验证。详见 [docs/OPERATIONS.md](docs/OPERATIONS.md)
与 [docs/DEPLOY.md](docs/DEPLOY.md)。

## Troubleshooting / 故障排查

| Symptom / 现象 | First check / 先检查 |
|---|---|
| Console or API unreachable / 无法访问 | `docker ps -a`, `docker logs --tail 150 gsmsystem-uhd4`, host port `18082` and `GSM_BIND_ADDRESS` / 容器状态、日志与绑定地址 |
| `40101` | Provide the configured `token` / Bearer header, or leave server token empty / 携带正确令牌或服务端清空令牌 |
| `40901` | Stop the cell before config/network/subscriber mutations or repeated start / 先停止小区再变更 |
| `41201` | Check `sms_ready` / `voice_ready` / native process readiness / 检查服务就绪字段 |
| `42201` | Read `data.errors`; verify ranges, IMSI, number, SMS alphabet, interface / 查看字段错误 |
| `50301` | Inspect native dependency, SDR ownership and stopped-state NAT / 检查原生依赖、SDR 占用与 NAT |
| `--healthcheck` nonzero | Collect logs; `transitioning`/`degraded` are intentionally unhealthy / 收集日志，切换或降级状态非零属预期 |
| `ip:null` on connections | Not proof of NAT failure; check GPRS/PDP separately / 不代表 NAT 故障，单独检查 GPRS/PDP |
| SMS accepted but not received | `202` is not delivery; inspect smqueue log and handset / 提交不等于送达，查日志与手机 |
| No CDR history | Verify CDR module, `Master.csv` path and completed calls / 核对 CDR 模块、路径与已结束通话 |

Full symptom matrix, log locations and safe recovery:
[docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) and
[docs/OPERATIONS.md](docs/OPERATIONS.md).

## Documentation / 文档索引

Complete bilingual index: [docs/README.md](docs/README.md).

| Start / 入口 | What it covers / 内容 |
|---|---|
| [QUICKSTART](docs/QUICKSTART.md) | Deploy, inspect, start one legal test cell, SMS/voice/network/stop / 从部署到测试小区全流程 |
| [USAGE](docs/USAGE.md) | Step-by-step console and API usage, workflows, result interpretation / 控制台与 API 逐步使用说明 |
| [OPERATIONS](docs/OPERATIONS.md) | Daily order, status semantics, evidence collection, release checklist / 日常操作、状态语义与证据 |
| [CONFIGURATION](docs/CONFIGURATION.md) | Every env variable, YAML key, compose overlay, storage path / 配置全表 |
| [ARCHITECTURE](docs/ARCHITECTURE.md) | Components, process lifecycle, ports, data flow, security boundary / 架构与边界 |
| [TROUBLESHOOTING](docs/TROUBLESHOOTING.md) | Symptoms → checks → safe actions; FAQ / 排障与常见问题 |
| [DEPLOY](docs/DEPLOY.md) | Deployment gates, upgrades, backups, cleanup, recovery / 部署、备份、清理与恢复 |
| [WEB-CONSOLE](docs/WEB-CONSOLE.md) | Console listeners, ports, origin/TLS, token handling / 控制台部署契约 |
| [API](docs/API.md) · [OpenAPI](docs/api/openapi.yaml) · [Postman](postman/README.md) | Exact API contract and client usage / API 契约与 Postman 用法 |
| [RULES](docs/RULES.md) | State locations, idempotency, restrictions and change discipline / 运行规则 |
| [SIM](docs/SIM.md) | Subscriber/number state model and registration evidence / 签约与号码语义 |
| [SMS-UNICODE](docs/SMS-UNICODE.md) · [VOICE-DIAGNOSTICS](docs/VOICE-DIAGNOSTICS.md) | Chinese SMS decoding; 2600/2602 voice diagnostics / 中文短信解码与语音诊断 |
| [GPRS-RECOVERY](docs/GPRS-RECOVERY.md) · [UHD-RX-RECOVERY](docs/UHD-RX-RECOVERY.md) | GPRS identity/NAT notes; bounded UHD receive recovery / GPRS 与 UHD 恢复 |
| [SDR](docs/SDR.md) · [firmware/uhd](firmware/uhd/README.md) | Supported radios, constraints and firmware / SDR 与固件说明 |
| [MIGRATION](docs/MIGRATION.md) · [RELEASING](docs/RELEASING.md) | Old-to-new mapping and release automation / 迁移与发布 |
| [RELEASE-2.1](docs/RELEASE-2.1.md) · [releases/2.1.0](docs/releases/2.1.0.md) | Dated acceptance records and limits / 验收记录与边界 |
| [THIRD-PARTY](docs/THIRD-PARTY.md) · [LICENSE](LICENSE) | Third-party terms and project license / 第三方条款与项目许可 |

## Contributing, security and license / 参与、安全与许可

- Contribution workflow, checks and documentation sync rules:
  [CONTRIBUTING.md](CONTRIBUTING.md); local dev details in [AGENTS.md](AGENTS.md).
  提交规范与检查见贡献指南。
- Vulnerability reports, threat model and secret handling: [SECURITY.md](SECURITY.md).
  漏洞报告与威胁模型见安全政策。
- Project-owned code is MIT ([LICENSE](LICENSE)); bundled native components and
  firmware retain their own terms — see [docs/THIRD-PARTY.md](docs/THIRD-PARTY.md).
  项目自有代码为 MIT；原生组件与固件保留各自条款。

Use only where local spectrum rules and lab authorization permit. The authors
accept no liability for unauthorized transmission or data loss.
仅在本地频谱法规与实验授权允许的环境使用；作者不对未授权发射或数据损失负责。
