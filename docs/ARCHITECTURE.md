# Architecture / 架构 — gsm-system 2.1

This page describes the runtime components, request flow, cell lifecycle, data
layout and trust boundaries. Exact payloads are in [API.md](API.md); operational
rules are in [RULES.md](RULES.md).
本页说明运行时组件、请求流、小区生命周期、数据布局与信任边界；接口字段见
[API.md](API.md)，运行规则见 [RULES.md](RULES.md)。

## 1. System context / 系统上下文

```text
Browser (embedded console)      Postman / API client
        │ Web :18082                    │ standalone :8082 (optional)
        └──────────────┬────────────────┘
                       ▼
            ┌──────────────────────────────────────────┐
            │ Go binary: gsm-system                    │
            │  embedded static UI (go:embed)          │
            │  /api/v1 handlers + middleware           │
            │  cell manager / presets / subscribers    │
            │  native syslog collector (/dev/log)      │
            └───────────────┬──────────────────────────┘
                            │ starts, checks, stops native processes
                            ▼
   ┌────────────────────────────────────────────────────────────────────┐
   │ OpenBTS 5.0 · transceiver · sipauthserve · smqueue · Asterisk      │
   │ SQLite native databases · CDR CSV · logs                           │
   │ container network namespace: eth0 uplink + managed MASQUERADE      │
   └───────────────┬────────────────────────────────────────────────────┘
                   ▼
        USB3 USRP B210 (genuine or BlackSDR-compatible FPGA)
                   │
        external volume docker_gsm-data → /data
```

The Go process owns the management plane and the lifecycle of native processes;
it does not reimplement GSM, SIP or RTP. OpenBTS, sipauthserve, smqueue,
Asterisk and UHD remain native C/C++ components. Go 只负责管理面与原生进程生命周期，
不重写 GSM/SIP/RTP 协议栈；原生组件保持各自实现与上游条款。

## 2. Processes and startup order / 进程与启动顺序

`CellProcs` tracks five managed names: `OpenBTS`, `sipauthserve`, `smqueue`,
`asterisk`, `transceiver` (OpenBTS launches `transceiver` from `/OpenBTS`).
五个托管进程名如下；`transceiver` 由 OpenBTS 以相对路径拉起。

| Order on start / 启动顺序 | Component / 组件 | Role / 职责 |
|---|---|---|
| Pre-flight / 前置 | manager validation, hardware check, NAT helper | Validate parameters, verify SDR presence, idempotently ensure GSM `192.168.99.0/24` MASQUERADE on the selected container interface; failure returns `503` before launch / 校验参数与硬件并补齐 NAT |
| 1 | `sipauthserve` | SIP authentication / subscriber lookup / SIP 鉴权 |
| 2 | `smqueue` | SMS queue with local patch set / 短信队列 |
| 3 | `asterisk` (`-f -g`) | Voice routing, registry and CDR generation / 语音路由与话单 |
| 4 | `OpenBTS` + `transceiver` | GSM radio stack; startup readiness is detected only from the current process output / 无线协议栈与收发器 |

Stop order is the reverse: `smqueue → asterisk → sipauthserve → OpenBTS →
transceiver`. Each stop sends TERM before KILL, giving Asterisk time to flush CDR
rows. Stop is idempotent; a start while running or transitioning returns `409`.
停止顺序相反，先 TERM 后 KILL；启动与停止均受生命周期锁保护，重复启动返回 `409`。

## 3. Process-only state / 仅进程状态

`GET /api/v1/cell` never takes an exclusive SDR probe. It reports:

- `state`: `stopped`, `transitioning`, `degraded`, `running`;
- `ready`: all five managed processes are alive;
- `sms_ready`: required OpenBTS/smqueue state;
- `voice_ready`: required OpenBTS/Asterisk state;
- individual process flags (`openbts`, `transceiver`, `sipauthserve`, `smqueue`,
  `asterisk`) and optional `started_at`.

These values describe process health only. They do not prove RF lock, transmit
power, handset attach, SMS delivery, voice quality or Internet access.
状态仅描述进程是否存活，不代表空口、入网或业务成功。

## 4. HTTP surface and middleware / HTTP 入口与中间件

- **Web listener (`:18082`)** serves embedded static assets plus the
  `/api/v1` same-origin API; `GET /web-meta.json` is secret-free UI metadata.
  Unknown paths return real `404` envelopes — no SPA fallback.
  Web 入口提供内嵌静态资源、同源 `/api/v1` 与无密钥 `web-meta.json`，未知路径返回真实 404。
- **Standalone API (`:8082`)** is bound to container loopback unless the
  `docker-compose.api.yml` overlay is merged; it exposes only the API.
  独立 API 默认仅绑定容器回环，合并 overlay 后才对外发布。
- Middleware chain: optional Bearer authentication (`GSM_API_TOKEN`),
  request-ID generation and propagation (`X-Request-ID`), content-type and JSON
  shape enforcement, audit logging, and uniform envelopes
  `{"code","message","data","request_id"}`.
  中间件负责可选 Bearer 鉴权、请求 ID、JSON 形状校验、审计与统一响应包络。
- Handlers live in `internal/api` (routing, handlers, presets, helpers);
  `internal/webui` serves embedded assets, origin/Host checks and API
  protection; `internal/contract` contains drift tests tying code to
  `docs/API.md`, `docs/api/openapi.yaml` and Postman.
  主要代码位于 `internal/api`、`internal/webui` 与 `internal/contract`。

Browser-facing protections / 浏览器侧保护：

- `GSM_WEB_PUBLIC_ORIGIN` selects an exact HTTPS origin when a trusted TLS proxy
  terminates connections; otherwise same-origin requests are enforced.
  由 `GSM_WEB_PUBLIC_ORIGIN` 确定精确外部 origin，未配置时要求同源。
- Browser tokens are kept in page memory only; static assets and `/web-meta.json`
  never contain the token or native configuration.
  令牌仅保存在页面内存，静态资源不包含令牌。

## 5. Cell lifecycle and configuration / 小区生命周期与配置

- A start accepts exactly one form: complete explicit profile (`preset_id`
  absent), `{"preset_id":"<id>"}` resolving a stored preset, or `{}` reusing a
  complete valid `/data/last_start.json`.
  启动仅接受三种形式之一：完整显式参数、预设 ID 或空对象复用存档。
- Successful starts save the resulting profile atomically to
  `/data/last_start.json` (`0600`, same-directory temp file, `fsync`, rename).
  成功后原子写入最近存档。
- Presets are user-editable named profiles stored in `/data/presets.json` (v2).
  A fresh volume seeds five defaults (`"0"`–`"4"`); v1 migration fills only
  missing default IDs; corrupt/unsupported stores fail closed. Preset CRUD has
  no cell side effects. 预设持久化、可编辑且与小区启停解耦。
- `PATCH /config` mutates only eight allowlisted native RF/identity keys while
  stopped. Other native keys read by `GET /config` are read-only through the API.
  配置写接口只开放八个指定键。
- Native database paths (`/etc/OpenBTS/*.db`, Asterisk registry) are linked to
  persistent copies under `/data/state/`; `TMSITable.db` remains volatile.
  原生数据库映射到 `/data/state/` 持久化。

## 6. Networking and NAT / 网络与 NAT

- Compose creates a dedicated bridge (`GSM_BRIDGE_SUBNET`, default
  `172.31.240.0/24`) so the container has one stable uplink interface name:
  `eth0`. The profile's `network` names this container interface, not a host NIC.
  独立 bridge 固定容器出口名 `eth0`，配置字段指向容器内网卡。
- `internal/networkrule` manages one MASQUERADE rule for source
  `192.168.99.0/24` on that interface. Every explicit start checks and repairs
  the rule before launching native services; stopped-state `PUT /network` uses
  the same helper and is idempotent. Command failures surface as `503`.
  网络规则只管理指定源网段与出口网卡的 MASQUERADE。
- `ipv4_forwarding` is read-only; Compose sets `net.ipv4.ip_forward=1` in the
  container namespace. The API does not change sysctl or the host firewall.
  转发开关只读；API 不修改 sysctl 或宿主防火墙。
- `persisted:false` reflects that the rule is runtime namespace state; container
  recreation requires reapplication (automatic at the next explicit start).
  规则属于运行态，下次显式启动自动补齐。

## 7. Logging and persistence / 日志与持久化

- `internal/logsink` binds `/dev/log` only when it can safely own the socket
  (it never overwrites an active socket or regular file) and splits messages
  into `smqueue.log`, `openbts-syslog.log` and `system.log`, rotated at 16 MiB
  with one `.1` backup, mode `0600`.
  日志采集仅在安全时接管 `/dev/log`，按来源拆分并轮转。
- OpenBTS stdout and readiness detection are written to `openbts.log` with the
  same rotation policy. 启动日志与就绪检测写入 `openbts.log`。
- `internal/parser` parses native text into structured observations for
  connections, SMS and calls; native databases remain authoritative for
  subscribers and CDR. 解析器只生成结构化观察，签约与话单仍以原生库为准。
- `max_history_bytes` bounds SMS/CDR reads. `GET /sms` scope is bounded to the
  current known cell-start window; log rotation beyond one `.1` yields
  `boundary_lost` rather than reading unrelated history.
  历史读取有字节上限；短信范围限定本轮启动窗口。
- No SQLite file is created for management-plane state; the project adds no
  account database or job queue. 项目不维护账号库或任务队列。

## 8. Deployment and trust boundaries / 部署与信任边界

| Boundary / 边界 | Reality / 说明 |
|---|---|
| Host network / 宿主机 | Only Web 18082 (or explicit API 8082) is published; native SIP/RTP/CLI/TRX stay inside the container / 仅发布管理端口 |
| Authentication / 鉴权 | Optional shared Bearer token; **empty token means anonymous management access** / 令牌可为空，空即匿名 |
| Transport / 传输 | Application serves HTTP; use a trusted LAN or an SSH tunnel/TLS proxy for remote access / 应用本身为 HTTP |
| Browser origin / 浏览器 origin | Same-origin checks plus exact-token handling; they do not replace network controls / 同源检查不替代访问控制 |
| Container privileges / 容器权限 | `privileged: true`, `/dev/bus/usb` and `/data` volume are required for existing USB/UHD/NAT behavior; do not co-locate untrusted workloads / 特权与 USB 为现有硬件路径所需 |
| RF execution / 射频执行 | SDR commands run only on the authorized SDR host; development machines never emit RF / 射频仅在授权服务器执行 |

Never expose the container to the Internet. Full security guidance is in
[../SECURITY.md](../SECURITY.md).

## 9. Build, release and verification / 构建、发布与验收

- Development machines edit, run Go tests/vet and cross-compile. Docker builds,
  isolated image suites and RF acceptance run on the SDR host.
- The image is built from `deploy/docker/Dockerfile` with pinned sources under
  `third_party/` (prefetched by `scripts/prefetch_vendor.sh`), local patches in
  `compat/patches/` and firmware in `firmware/uhd/`. `compat/tests/` exercises
  native patches (GMM parsing, GPRS pre-IMSI assignment, UCS-2 SMS decoding, UHD
  RX timeout) against production methods.
- `internal/contract` enforces API documentation, OpenAPI and Postman alignment
  during `go test ./...`; release publication is documented in
  [RELEASING.md](RELEASING.md) and dated acceptance evidence in
  [RELEASE-2.1.md](RELEASE-2.1.md).

Release and acceptance are separate: passing Go/contract/image tests does not
establish RF, handset SMS, voice or Internet acceptance; those require dated
records from the SDR host. 发布与验收分层记录，自动化结果不冒充真机或射频验收。
