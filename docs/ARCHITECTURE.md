# Architecture — gsm-system 2.1

[English](ARCHITECTURE.md) | [简体中文](ARCHITECTURE.zh-CN.md)

This page describes the runtime components, request flow, cell lifecycle, data
layout and trust boundaries. Exact payloads are in [API.md](API.md); operational
rules are in [RULES.md](RULES.md).

## 1. System context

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
Asterisk and UHD remain native C/C++ components.

## 2. Processes and startup order

`CellProcs` tracks five managed names: `OpenBTS`, `sipauthserve`, `smqueue`,
`asterisk`, `transceiver` (OpenBTS launches `transceiver` from `/OpenBTS`).

| Order on start | Component | Role |
|---|---|---|
| Pre-flight | manager validation, hardware check, NAT helper | Validate parameters, verify SDR presence, idempotently ensure GSM `192.168.99.0/24` MASQUERADE on the selected container interface; failure returns `503` before launch |
| 1 | `sipauthserve` | SIP authentication / subscriber lookup |
| 2 | `smqueue` | SMS queue with local patch set |
| 3 | `asterisk` (`-f -g`) | Voice routing, registry and CDR generation |
| 4 | `OpenBTS` + `transceiver` | GSM radio stack; startup readiness is detected only from the current process output |

Stop order is the reverse: `smqueue → asterisk → sipauthserve → OpenBTS →
transceiver`. Each stop sends TERM before KILL, giving Asterisk time to flush CDR
rows. Stop is idempotent; a start while running or transitioning returns `409`.

## 3. Process-only state

`GET /api/v1/cell` never takes an exclusive SDR probe. It reports:

- `state`: `stopped`, `transitioning`, `degraded`, `running`;
- `ready`: all five managed processes are alive;
- `sms_ready`: required OpenBTS/smqueue state;
- `voice_ready`: required OpenBTS/Asterisk state;
- individual process flags (`openbts`, `transceiver`, `sipauthserve`, `smqueue`,
  `asterisk`) and optional `started_at`.

These values describe process health only. They do not prove RF lock, transmit
power, handset attach, SMS delivery, voice quality or Internet access.

## 4. HTTP surface and middleware

- **Web listener (`:18082`)** serves embedded static assets plus the
  `/api/v1` same-origin API; `GET /web-meta.json` is secret-free UI metadata.
  Unknown paths return real `404` envelopes — no SPA fallback.
- **Standalone API (`:8082`)** is bound to container loopback unless the
  `docker-compose.api.yml` overlay is merged; it exposes only the API.
- Middleware chain: optional Bearer authentication (`GSM_API_TOKEN`),
  request-ID generation and propagation (`X-Request-ID`), content-type and JSON
  shape enforcement, audit logging, and uniform envelopes
  `{"code","message","data","request_id"}`.
- Handlers live in `internal/api` (routing, handlers, presets, helpers);
  `internal/webui` serves embedded assets, origin/Host checks and API
  protection; `internal/contract` contains drift tests tying code to
  `docs/API.md`, `docs/api/openapi.yaml` and Postman.

Browser-facing protections:

- `GSM_WEB_PUBLIC_ORIGIN` selects an exact HTTPS origin when a trusted TLS proxy
  terminates connections; otherwise same-origin requests are enforced.
- Browser tokens are kept in page memory only; static assets and `/web-meta.json`
  never contain the token or native configuration.

## 5. Cell lifecycle and configuration

- A start accepts exactly one form: complete explicit profile (`preset_id`
  absent), `{"preset_id":"<id>"}` resolving a stored preset, or `{}` reusing a
  complete valid `/data/last_start.json`.
- Successful starts save the resulting profile atomically to
  `/data/last_start.json` (`0600`, same-directory temp file, `fsync`, rename).
- Presets are user-editable named profiles stored in `/data/presets.json` (v2).
  A fresh volume seeds five defaults (`"0"`–`"4"`); v1 migration fills only
  missing default IDs; corrupt/unsupported stores fail closed. Preset CRUD has
  no cell side effects.
- `PATCH /config` mutates only eight allowlisted native RF/identity keys while
  stopped. Other native keys read by `GET /config` are read-only through the API.
- Native database paths (`/etc/OpenBTS/*.db`, Asterisk registry) are linked to
  persistent copies under `/data/state/`; `TMSITable.db` remains volatile.

## 6. Networking and NAT

- Compose creates a dedicated bridge (`GSM_BRIDGE_SUBNET`, default
  `172.31.240.0/24`) so the container has one stable uplink interface name:
  `eth0`. The profile's `network` names this container interface, not a host NIC.
- `internal/networkrule` manages one MASQUERADE rule for source
  `192.168.99.0/24` on that interface. Every explicit start checks and repairs
  the rule before launching native services; stopped-state `PUT /network` uses
  the same helper and is idempotent. Command failures surface as `503`.
- `ipv4_forwarding` is read-only; Compose sets `net.ipv4.ip_forward=1` in the
  container namespace. The API does not change sysctl or the host firewall.
- `persisted:false` reflects that the rule is runtime namespace state; container
  recreation requires reapplication (automatic at the next explicit start).

## 7. Logging and persistence

- `internal/logsink` binds `/dev/log` only when it can safely own the socket
  (it never overwrites an active socket or regular file) and splits messages
  into `smqueue.log`, `openbts-syslog.log` and `system.log`, rotated at 16 MiB
  with one `.1` backup, mode `0600`.
- OpenBTS stdout and readiness detection are written to `openbts.log` with the
  same rotation policy.
- `internal/parser` parses native text into structured observations for
  connections, SMS and calls; native databases remain authoritative for
  subscribers and CDR.
- `max_history_bytes` bounds SMS/CDR reads. `GET /sms` scope is bounded to the
  current known cell-start window; log rotation beyond one `.1` yields
  `boundary_lost` rather than reading unrelated history.
- No SQLite file is created for management-plane state; the project adds no
  account database or job queue.

## 8. Deployment and trust boundaries

| Boundary | Reality |
|---|---|
| Host network | Only Web 18082 (or explicit API 8082) is published; native SIP/RTP/CLI/TRX stay inside the container |
| Authentication | Optional shared Bearer token; **empty token means anonymous management access** |
| Transport | Application serves HTTP; use a trusted LAN or an SSH tunnel/TLS proxy for remote access |
| Browser origin | Same-origin checks plus exact-token handling; they do not replace network controls |
| Container privileges | `privileged: true`, `/dev/bus/usb` and `/data` volume are required for existing USB/UHD/NAT behavior; do not co-locate untrusted workloads |
| RF execution | SDR commands run only on the authorized SDR host; development machines never emit RF |

Never expose the container to the Internet. Full security guidance is in
[../SECURITY.md](../SECURITY.md).

## 9. Build, release and verification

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
records from the SDR host.
